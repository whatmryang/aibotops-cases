# rd.break失效进不了单用户？openEuler 22.03定制内核服务器root密码重置实录

发布时间：2026-12-14 · 晋元网络

![配图](https://www.jyops.cn/assets/img/case_openeuler.webp)

一台视频监控综合管理平台的服务器，root 密码遗失，平台服务异常需要登录排查，SSH 和控制台两条路全部进不去。按 CentOS 的老经验走 GRUB 单用户模式，rd.break、init=/bin/bash、精简参数加 init=/bin/sh 连续三种改法全部失效——不是操作错，而是厂商定制内核的 initramfs 做过安全加固，救援钩子被吃掉了。最终靠一个 5 分钟的对照实验锁定根因，换 GRUB 菜单里的标准内核项完成重置。全程约 1.5 小时（其中约 40 分钟耗在定制内核的三种失败尝试上），没有重装系统，没有动任何业务数据。

![配图](https://www.jyops.cn/assets/sec/92_1.webp)

*现场与环境（流程示意图）*

### 一、现场与环境

| 项目 | 现场情况 |
| --- | --- |
| 设备类型 | 视频监控综合管理平台一体机（厂商深度定制系统） |
| 操作系统 | openEuler 22.03（内核 5.10.90 定制版 + 5.10.0-274 标准版双内核） |
| 文件系统 | XFS on LVM |
| 启动参数特征 | 串口控制台 console=ttyS0、多路 video 输出、selinux=0 写死在 cmdline |
| 故障现象 | root 密码遗失，SSH 与控制台均无法登录，平台服务待修 |
| 可用通道 | 现场人员 + 显示器键盘，远程逐步指挥（每步等结果再继续） |

这类平台一体机厂商出于安全合规会对系统做加固。本例事后确认：定制内核的 initramfs 把 rd.break / init= 这类单用户救援钩子全部屏蔽，常规教程在这台机器上一条都走不通。

![配图](https://www.jyops.cn/assets/sec/92_2.webp)

*三次失败与一个对照实验（定位过程）（流程示意图）*

### 二、三次失败与一个对照实验（定位过程）

![配图](https://www.jyops.cn/assets/sec/92_3.webp)

*失败 1：行尾加 rd.break（流程示意图）*

### 失败 1：行尾加 rd.break

按标准流程在 GRUB 的 linux 行尾追加 rd.break，Ctrl+X 启动——没有停在 switch_root 提示符，直接正常进了登录界面。改动像没发生过一样。

### 失败 2：行尾加 init=/bin/bash

屏幕停在 systemd-journald Received SIGTERM 一行，无提示符。盲敲 echo 测试无回显，Ctrl+Alt+F1/F2/F3 切虚拟终端也全部无反应。

### 失败 3：精简启动参数 + init=/bin/sh

参考 openEuler 社区实测帖，把 ro 改 rw、删光定制参数只留 root= 和 rd.lvm.lv，再加 console=tty0 init=/bin/sh——仍然无效。

### 对照实验：GRUB 菜单第 2 项（标准内核）什么都不改，直接启动

结果正常进入系统。这一步只用了几分钟，却直接锁定了根因：GRUB 没问题、磁盘没问题、编辑方法没问题——问题只在第 1 项定制内核的 initramfs 加固层。继续在定制项上换参数是死路。

【有依据】openEuler 社区 2026-08 实测帖明确记载：22.03 做过 dracut/systemd 安全加固，rd.break 钩子经常失效，加了参数也会直接正常进系统（openeuler.csdn.net/6a8eb1e110ee7a33f29efa6d.html）。与本次现象完全吻合。

### 三、正解：标准内核项救援改密（四条命令）

原理一句话：密码存在磁盘的 /etc/shadow 里，两个内核共用同一个根分区——用没有加固的标准内核进救援改密码，改完默认定制内核照样生效。

### 第 1 步：GRUB 菜单选第 2 项（标准内核 5.10.0-274），按 e 编辑

找到 linux 开头那行（比定制项短得多，没有那堆 video 参数），两处改动：把 ro 改成 rw；按 Ctrl+E 跳到整行真正的末尾（折行长行别用 End，可能只跳到屏幕行末），加空格输入 init=/bin/sh，Ctrl+X 启动。

### 第 2 步：落到 sh-5.1# 提示符后，改密码

```
passwd root
# 成功标志：passwd: all authentication tokens updated successfully
# 若报 Authentication token manipulation error（根分区仍只读）：
mount -o remount,rw /
passwd root
```

openEuler 有密码强度要求，用大小写字母+数字+符号、8 位以上。

### 第 3 步：SELinux 重标记保险（不能省）

```
touch /.autorelabel
```

社区实测反馈：跳过这条，密码改对了也可能登录失败（SELinux 上下文问题）。本机 cmdline 虽写着 selinux=0，仍建议保留这步保险。

### 第 4 步：正常引导进系统（别用 reboot，更别断电）

```
exec /sbin/init
```

救援环境里 reboot 可能不干净。exec /sbin/init 让系统继续正常启动；若出现 SELinux 全盘重标记进度页，屏幕长时间不动属正常，完成后自动重启。

### 四、结果

| 项目 | 处置前 | 处置后 |
| --- | --- | --- |
| root 登录 | SSH/控制台均无法登录 | 新密码登录成功（默认定制内核下生效） |
| 尝试路径 | 定制内核 3 种改法全部失效 | 标准内核 1 次成功 |
| 业务数据 | — | 未重装、未格式化，零改动 |
| 总耗时 | — | 约 1.5 小时（含约 40 分钟失败尝试与查证） |

登录恢复后按平台排查手册继续处理服务（资源三件套 → 服务进程 → 端口链路）。截至发稿，平台服务修复仍在进行中，服务恢复结论待确认后更新，本文只记录已验证完成的密码重置部分。

### 五、可复用经验（避坑清单）

1）rd.break 加了没反应、直接进登录界面 = initramfs 加固吃掉了钩子，不是手误。别再换参数死磕，先做对照实验。

2）GRUB 菜单里有标准内核项的，先裸启动它试一次：能进系统就把问题锁定在定制内核加固层，5 分钟省 1 小时。

3）双内核共用根分区，/etc/shadow 改一次两边生效——救援不必非用默认内核。

4）GRUB 编辑折行长行用 Ctrl+E 跳逻辑行尾，End 可能只到屏幕行末，参数会插错位置；Ctrl+K 可删光标到行尾。

5）改完密码 touch /.autorelabel 别省，openEuler 论坛有“密码对了也登录失败”的实测教训；收尾用 exec /sbin/init，不要 reboot/断电。

6）厂商定制平台（安防一体机等）普遍有加固层，CentOS 老经验不能照搬：这台连 linux16 行都没有（GRUB2 用 linux），rhgb quiet 也不存在。

晋元网络提供服务器故障急救、系统密码重置、平台服务修复、数据库救援与企业 IT 运维外包服务，全球远程交付，7×24 应急响应。

官网：www.jyops.cn

---

- 原文出处（完整图文版）：[rd.break失效进不了单用户？openEuler 22.03定制内核服务器root密码重置实录 - 晋元网络](https://www.jyops.cn/news/openeuler-custom-kernel-root-password-reset-case.html)
- 企业 IT 运维外包、服务器排障与数据救援服务：[晋元网络官网](https://www.jyops.cn/ops.html)
- 智能运维监控平台：[AibotOps](https://www.jyops.cn/products/aibotops.html)
