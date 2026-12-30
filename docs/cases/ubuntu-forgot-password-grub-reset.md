# Ubuntu忘记密码进不了恢复模式怎么办？GRUB命令行重置root密码实录

发布时间：2026-12-24 · 晋元网络

![配图](https://www.jyops.cn/assets/img/ubuntu-forgot-password-grub-reset.webp)

客户一台机架式服务器装着Ubuntu桌面版，设了自动登录，开机直接进桌面——看起来一切正常，但没人记得登录密码。想改密码？sudo要输旧密码；想进恢复模式？GRUB菜单等待时间是0秒，Shift、Esc全试了，手速根本拼不过，每次都直接滑进桌面。本文记录我们如何在GRUB命令行里手敲引导参数绕过隐藏菜单，中途掉进initramfs也不重启、就地补救，全程约20分钟完成密码重置，数据零丢失。

![配图](https://www.jyops.cn/assets/sec/106_1.webp)

*现场情况（流程示意图）*

### 一、现场情况

| 项目 | 情况 |
| --- | --- |
| 设备 | 某企业戴尔双路机架式服务器（带RAID卡） |
| 系统 | Ubuntu 22.04 LTS 桌面版（内核5.15，GNOME桌面） |
| 故障 | 登录密码遗失；开机自动登录进桌面，无任何密码提示 |
| 限制 | GRUB菜单隐藏（timeout=0）；sudo需要旧密码；现场只能手敲命令 |
| 附带发现 | 数据盘data1已写满（可用0字节），桌面持续弹磁盘告警 |

这类"自动登录+密码遗失"的组合在长期无人值守的文件服务器上很常见：装机时图省事开了自动登录，几年后人员更替，密码没人记得。桌面能进，但一切需要提权的操作（改密码、装软件、改配置）全部卡死。

![配图](https://www.jyops.cn/assets/sec/106_2.webp)

*为什么常规办法全部失效（流程示意图）*

### 为什么常规办法全部失效

1）桌面里 passwd 改自己的密码——要先验旧密码，不知道旧密码，死循环。

2）sudo passwd——sudo要验当前用户密码，同样死循环。

3）重启按Shift/Esc进GRUB菜单选recovery mode——本机GRUB配置了0秒等待，菜单一闪而过直接开机；实测反复按Esc能进GRUB命令行，但输入normal后菜单加载瞬间即被跳过，"回车后立刻按Esc拦截""先按住Shift再回车"两种手法实测均未拦住。

![配图](https://www.jyops.cn/assets/sec/106_3.webp)

*破局思路：不抢菜单，直接手敲引导（流程示意图）*

### 二、破局思路：不抢菜单，直接手敲引导

GRUB命令行（grub>提示符）本身具备完整的引导能力：找到内核文件、指定启动参数、手动boot。既然菜单抢不到，就跳过菜单，直接命令内核以 init=/bin/bash 启动——这是Linux通用的应急入口：不跑正常启动流程，直接给一个root权限的shell，改密码不需要任何旧密码。

与CentOS的rd.break流程不同，Ubuntu没有内置的救援chroot环境，需要自己指定内核、initrd和根分区，本文命令全部在Ubuntu 22.04（GRUB 2.06）现场验证通过。

### 三、实施过程（全部命令现场实测）

### 第1步：进入GRUB命令行

重启，自检画面结束后连续按Esc，出现 grub> 提示符（本机GRUB 2.06）。注意：此时不要输入normal——那等于正常开机，会直接进桌面。

### 第2步：找到系统分区

```
ls
```

→ 输出：(proc) (memdisk) (hd0) (hd0,gpt2) (hd0,gpt1) (hd1)。gpt1是EFI引导小分区，系统在gpt2。再看内核文件：

```
ls (hd0,gpt2)/boot/
```

→ 列出 vmlinuz-5.15.0-139-generic、initrd.img-5.15.0-139-generic 等文件。技巧：目录里有不带版本号的 vmlinuz 和 initrd.img 软链（指向最新内核），直接用短名可以少敲几十个字符，也避免版本号抄错。

### 第3步：手动加载内核并启动

```
set root=(hd0,gpt2)
linux /boot/vmlinuz rw init=/bin/bash
initrd /boot/initrd.img
boot
```

→ 前三条无输出即成功；boot后屏幕滚动内核启动日志。敲文件名时按Tab可自动补全，防手误。

### 第4步（本机实际走的弯路）：掉进initramfs，就地补救

上面的linux行少写了一个关键参数 root=（根分区设备），内核启动到一半找不到根文件系统，停在了 (initramfs) 提示符——这是initramfs自带的BusyBox应急shell，不是死机，无需重启。在这里把系统盘挂上、chroot进去，效果完全一样：

```
ls /dev/sd*
mount /dev/sda2 /root
chroot /root
```

→ ls确认系统盘是/dev/sda2（与GRUB的hd0,gpt2对应）；mount无报错即挂载成功；chroot后提示符变为 root@(none):/#，此时已在真实系统内、拥有root权限。

更顺的写法是第3步的linux行直接带上根分区参数：linux /boot/vmlinuz rw root=/dev/sda2 init=/bin/bash，可一步到位跳过initramfs。

### 第5步：重置密码（不需要旧密码）

```
passwd file
passwd root
```

→ 各输两遍新密码（输入时屏幕完全不回显，属正常）。看到 password updated successfully 即成功。root改任何用户的密码都不验证旧密码，这正是应急入口的意义。

### 第6步：安全重启

```
exit
sync
reboot -f
```

→ exit退出chroot回到initramfs；sync把密码变更刷进硬盘（关键，别省）；reboot -f强制重启。若reboot卡住，可用 echo b > /proc/sysrq-trigger 内核级重启——sync已做过，数据是安全的。切忌未sync直接断电。

### 四、结果验证

| 验证项 | 结果 |
| --- | --- |
| 普通用户新密码登录 | 通过（客户现场确认） |
| root新密码 | 通过（passwd返回success） |
| 耗时 | 约20分钟（含试错菜单拦截的时间） |
| 数据影响 | 零丢失，未动任何分区与数据 |
| 系统改动 | 仅密码文件；GRUB配置未改，重启后行为如常 |

### 五、可复用经验与避坑清单

1）Ubuntu没有CentOS式"单用户模式"选项，对应物是GRUB里的recovery mode；但菜单被隐藏（timeout=0）时，GRUB命令行手动引导是更可靠的路，不依赖按键时机。

2）GRUB命令行里normal=正常启动。密码遗失场景下输normal只会再次进系统，要引导应急shell必须自己写linux/initrd/boot三件套。

3）linux行必须带 root=/dev/sdXN 指定根分区，否则内核找不到根文件系统，停在(initramfs)。掉进去也不用慌：mount系统分区到/root再chroot /root，就地补救，不必重来。

4）/boot/下的vmlinuz、initrd.img短软链指向最新内核，手敲场景优先用短名+Tab补全，比抄完整版本号快且不易错。

5）改完密码必须sync再重启。init=/bin/bash环境没有正常的关机流程，直接断电有概率丢写入；sync之后reboot -f或sysrq重启都是安全的。

6）自动登录不是免死金牌但也不是好事：它掩盖了"没人知道密码"的事实，建议接手此类机器时第一时间确认sudo可用并把密码入档；顺手给root设密码留一条应急通道（SSH保持默认禁止root密码登录即可）。

晋元网络提供服务器运维、系统故障排查、密码应急恢复、数据恢复与等保整改支持，支持远程与现场服务。本文所有命令均在真实环境验证通过。

官网：www.jyops.cn

---

- 原文出处（完整图文版）：[Ubuntu忘记密码进不了恢复模式怎么办？GRUB命令行重置root密码实录 - 晋元网络](https://www.jyops.cn/news/ubuntu-forgot-password-grub-reset.html)
- 企业 IT 运维外包、服务器排障与数据救援服务：[晋元网络官网](https://www.jyops.cn/ops.html)
- 智能运维监控平台：[AibotOps](https://www.jyops.cn/products/aibotops.html)
