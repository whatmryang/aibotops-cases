# 华为2288H V5服务器怎么做RAID5？双RAID组+LVM划分24TB存储全流程实录

发布时间：2026-11-06 · 晋元网络

![配图](https://www.jyops.cn/assets/img/case_raid.webp)

![配图](https://www.jyops.cn/aiimg/huawei-2288h-v5-raid5-lvm-storage.jpg)

## 导读

某企业新购一台华为（超聚变）2288H V5 2U机架服务器，10盘位，插了1块480G SSD系统盘、4块8TB和3块4TB企业级硬盘，要求交付一台openEuler系统的存储服务器：系统独立、大容量存储分组、目录规划清晰。整个交付只用了半天，但涉及三个容易翻车的环节——Legacy模式下RAID配置入口、双RAID5组的创建顺序、以及21.83TB大盘的LVM划分。本文按真实操作顺序记录全过程，命令可直接复用。

![配图](https://www.jyops.cn/assets/sec/65_1.webp)

*现场环境（流程示意图）*

## 一、现场环境

| 项目 | 配置 |
| --- | --- |
| 服务器型号 | 华为（超聚变）2288H V5，2U，3.5寸10盘位 |
| CPU | Intel Xeon Gold 6242 × 2（16核2.8GHz，共32核） |
| 内存 | DDR4 128GB（32G×4） |
| RAID卡 | SR430C 1G缓存（LSI SAS3108，12Gb/s） |
| 磁盘 | Intel SSD 480G×1（系统）+ 8TB×4 + 4TB×3 |
| 电源 | 冗余550W×2 |
| 网卡 | 板载双口千兆 + 双口万兆 |
| 操作系统 | openEuler 24.03 LTS |

交付目标：①网卡eno3配置静态IP；②4块8T盘做RAID5、3块4T盘做RAID5；③系统盘不动；④21.83TB大盘用LVM划分为/system、/data、/backup三个目录。

![配图](https://www.jyops.cn/assets/sec/65_2.webp)

*系统网络配置（nmcli静态IP）（流程示意图）*

## 二、系统网络配置（nmcli静态IP）

openEuler 24.03 使用 NetworkManager 管理网络。现场第一个坑：机器上已存在一个同名的旧DHCP连接，直接nmcli con add再up会激活到旧连接上，表现为「配了静态IP却拿到DHCP地址」。

### 正确做法——先查再删旧配置：

```
nmcli con show
# NAME列有两个eno3：正在使用的旧连接DEVICE列显示eno3，新建的显示--
```

删除旧的DHCP连接，激活新的静态连接：

```
nmcli con delete uuid 
nmcli con up uuid 
```

配置静态IP的完整命令（示例地址按现场网络修改）：

```
nmcli con add type ethernet ifname eno3 con-name eno3 ipv4.method manual ipv4.addresses 192.168.1.100/24 ipv4.gateway 192.168.1.1 ipv4.dns 114.114.114.114
nmcli con up eno3
```

验证：

```
ip addr show eno3   # 出现 inet 192.168.1.100/24 即成功
ip r                # default 行 proto static
ping -c 3 192.168.1.1
```

![配图](https://www.jyops.cn/assets/sec/65_3.webp)

*双RAID5组配置（SR430C / SAS3108）（流程示意图）*

## 三、双RAID5组配置（SR430C / SAS3108）

### 3.1 入口：Legacy模式下F11没有Device Manager

该机器系统以Legacy（传统）模式安装，开机按F11进入的Boot Manager只有启动设备列表，没有UEFI模式的Device Manager入口。此时RAID配置要走LSI卡自己的BIOS界面：开机自检时盯住屏幕，出现LSI SAS3108初始化画面提示时按Ctrl+H（或直接进入SAS3108 BIOS Configuration Utility文本界面）。

### 3.2 规划

| 虚拟磁盘 | 成员盘 | RAID级别 | 可用容量 | 用途 |
| --- | --- | --- | --- | --- |
| Virtual Drive 0 | 480G SSD×1 | RAID 0 | 446G | 系统盘（已存在，不动） |
| Virtual Drive 1 | 8TB×4 | RAID 5 | 约21.8TB | 大容量存储 |
| Virtual Drive 2 | 4TB×3 | RAID 5 | 约7.3TB | 备份存储 |

注：实际交付时将4块8T盘组为一个RAID5虚拟盘（约21.8TiB可用），3块4T盘组为第二个RAID5。RAID5可用容量=（N-1）×单盘容量。

### 3.3 创建步骤（SAS3108文本界面）

1）进入VD Mgmt页面，确认Unconfigured Drives列表中4块7.276TB和3块3.6TB盘状态均为Ready；

2）按F2调出操作菜单，选择Create Virtual Drive；

3）RAID Level选5，在Unconfigured Drives中用空格键勾选4块8T盘（务必按容量区分，绝不能勾到446G的系统VD成员盘）；

4）Accept创建，弹出初始化提示时新盘可选择跳过或Fast Initialization（快速初始化几分钟完成，Full全量初始化需数小时）；

5）重复2-4步，把3块4T盘建成第二个RAID5；

6）确认两个新Virtual Drive状态为Optimal后ESC退出，重启。

## 四、21.8TB大盘LVM划分与挂载

进入openEuler后fdisk -l确认新盘：

```
[root@localhost ~]# fdisk -l
Disk /dev/sdb: 21.83 TiB, 24002999353344 bytes, 46880858112 sectors
磁盘型号: AVAGO
```

规划：/dev/sdb整盘做LVM（不分区的整盘PV是LVM标准做法，扩容更灵活），切三个逻辑卷挂到/system、/data、/backup。

### 4.1 创建PV、VG、LV

```
pvcreate /dev/sdb
vgcreate datavg /dev/sdb
lvcreate -L 10T -n lv_system datavg
lvcreate -L 10T -n lv_data datavg
lvcreate -l 100%FREE -n lv_backup datavg
```

说明：lvcreate的-L单位是TiB；最后一个卷用-l 100%FREE吃掉全部剩余空间。若pvcreate提示Device excluded by a filter，先执行wipefs -a /dev/sdb清除残留签名。

### 4.2 格式化与挂载

```
mkfs.xfs /dev/datavg/lv_system
mkfs.xfs /dev/datavg/lv_data
mkfs.xfs /dev/datavg/lv_backup
mkdir -p /system /data /backup
mount /dev/datavg/lv_system /system
mount /dev/datavg/lv_data /data
mount /dev/datavg/lv_backup /backup
```

### 4.3 开机自动挂载（UUID方式）

fstab用UUID而不是设备路径，防止盘符漂移导致开机挂载失败：

```
echo "UUID=$(blkid -s UUID -o value /dev/datavg/lv_system) /system xfs defaults 0 0" >> /etc/fstab
echo "UUID=$(blkid -s UUID -o value /dev/datavg/lv_data) /data xfs defaults 0 0" >> /etc/fstab
echo "UUID=$(blkid -s UUID -o value /dev/datavg/lv_backup) /backup xfs defaults 0 0" >> /etc/fstab
systemctl daemon-reload
mount -a
```

### 4.4 验证结果

```
[root@localhost ~]# df -lh | grep -E 'system|data|backup'
/dev/mapper/datavg-lv_system   1.9T   36G  1.8T   2% /system
/dev/mapper/datavg-lv_data      10T  197G  9.9T   2% /data
/dev/mapper/datavg-lv_backup    10T  197G  9.9T   2% /backup
```

注：交付过程中曾按需求调整过容量分配（1.9T小分区给/system，10T大分区给/data与/backup）。LVM的调整非常轻量——交换挂载点只需改fstab，重命名逻辑卷用lvrename即可，UUID不变、数据不动：

```
umount /system; umount /backup
# 编辑/etc/fstab交换两行的挂载点后
systemctl daemon-reload; mount -a
lvrename datavg lv_system tmp_swap
lvrename datavg lv_backup lv_system
lvrename datavg tmp_swap lv_backup
lvs   # 验证名字与容量对应
```

## 五、交付结果

| 项目 | 结果 |
| --- | --- |
| 网络 | eno3静态IP生效，重启不变（旧DHCP连接已清理） |
| RAID | 系统RAID0（480G）+ RAID5（4×8T，21.8T可用）+ RAID5（3×4T，7.3T可用），全部Optimal |
| 存储 | LVM三逻辑卷：/system 1.9T、/data 10T、/backup 10T，xfs格式，UUID开机自动挂载 |
| 停机时间 | 全程约4小时（RAID创建+LVM划分+验证） |
| 数据风险 | 零（系统盘全程未触碰，勾盘均按容量二次核对） |

## 六、可复用经验与避坑清单

1）nmcli同名连接陷阱：con add前必须先con show查重。同名时con up按名字激活可能命中旧连接，表现为「配了静态却拿到DHCP」。稳妥做法是用UUID操作。

2）Legacy模式没有Device Manager：UEFI下F11→Device Manager→AVAGO MegaRAID的路径在Legacy机器上不存在，要认LSI初始化画面的Ctrl+H（WebBIOS）或SAS3108 BIOS Configuration Utility文本界面。进不去先看启动模式。

3）勾盘只认容量：多盘位服务器上创建RAID时，成员盘一律按容量+槽位号双重核对，系统盘（通常是容量最特殊的那块）绝对不碰。勾错即数据全无。

4）华为V5服务器BIOS默认密码Admin@9000（V3是Huawei12#$），二手设备密码被改过时可通过iBMC带外管理重置。

5）大容量盘直接整盘做PV：不必先fdisk/parted分区，pvcreate /dev/sdX即可；少一层分区表，后续扩容（lvextend+xfs_growfs）更干净。超过2TB的分区文件系统必须GPT/xfs——本例用LVM+xfs天然规避。

6）fstab写UUID，LV重命名不影响挂载：lvrename改名、交换挂载点都不需要动fstab里的UUID条目，这是LVM+UUID组合最大的运维红利。

7）RAID5初始化选Fast：新盘没有旧数据，快速初始化几分钟写完元数据即可用，后台自动BGI；Full初始化24T盘要跑十几个小时，纯浪费时间。

晋元网络提供服务器上架交付、RAID/LVM存储规划、openEuler/麒麟/统信等国产化系统部署、系统故障排查与运维托管服务。如需技术支持，欢迎通过官网联系我们。

### 官网：www.jyops.cn

---

- 原文出处（完整图文版）：[华为2288H V5服务器怎么做RAID5？双RAID组+LVM划分24TB存储全流程实录 - 晋元网络](https://www.jyops.cn/news/huawei-2288h-v5-raid5-lvm-storage.html)
- 企业 IT 运维外包、服务器排障与数据救援服务：[晋元网络官网](https://www.jyops.cn/ops.html)
- 智能运维监控平台：[AibotOps](https://www.jyops.cn/products/aibotops.html)
