# Ubuntu自动登录且GRUB隐藏时通过命令行重置密码实录

发布时间：2026-12-26 · 晋元网络

![配图](https://www.jyops.cn/aiimg/ubuntu-grub-password-reset-bypass.jpg)

依据案例实录，在Ubuntu 22.04 LTS因GRUB菜单0秒等待无法进入恢复模式时，通过命令行加载内核并附加init=/bin/bash参数，耗时约20分钟即可无旧密码重置密码，实现数据零丢失。

![配图](https://www.jyops.cn/assets/sec/108_1.webp)

*故障现场与常规方法失效分析（流程示意图）*

## 故障现场与常规方法失效分析

该企业戴尔双路机架式服务器运行Ubuntu 22.04 LTS桌面版（内核5.15，GNOME桌面），因开启自动登录且人员更替导致密码遗失。现场发现数据盘data1已写满（可用0字节），且GRUB配置timeout=0使得菜单隐藏，常规按Shift或Esc进入恢复模式的方法完全失效，sudo提权也因需要旧密码陷入死循环。具体操作详见案例实录。

![配图](https://www.jyops.cn/assets/sec/108_2.webp)

*GRUB命令行手动引导破局（流程示意图）*

## GRUB命令行手动引导破局

既然无法拦截GRUB菜单，直接利用grub>提示符的完整引导能力跳过菜单，手动指定内核文件与启动参数进入应急shell。

重启后连续按Esc进入GRUB 2.06命令行，通过ls命令确认系统位于(hd0,gpt2)。随后执行set root=(hd0,gpt2)，并使用linux /boot/vmlinuz rw init=/bin/bash与initrd /boot/initrd.img加载内核。此处利用/boot/下的短软链指向最新内核，避免版本号抄错。

![配图](https://www.jyops.cn/assets/sec/108_3.webp)

*initramfs应急补救操作（流程示意图）*

## initramfs应急补救操作

若linux行遗漏root=参数导致内核找不到根文件系统，会停在(initramfs)提示符，此时无需重启即可就地补救。

在(initramfs)环境下，执行ls /dev/sd*确认系统盘为/dev/sda2。接着运行mount /dev/sda2 /root进行挂载，随后执行chroot /root将提示符切换为root@(none):/#，此时已拥有真实系统内的root权限，可直接执行passwd file与passwd root重置密码，全程无需验证旧密码。

## 安全重启与结果验证

密码修改完成后，必须确保数据完整写入硬盘后再执行重启操作，防止数据丢失。

依次执行exit退出chroot，运行sync将变更刷入硬盘，最后使用reboot -f强制重启。若reboot卡住，可通过echo b > /proc/sysrq-trigger进行内核级重启。最终验证结果显示，普通用户与root新密码登录均通过，总耗时约20分钟，系统数据零丢失。

| 验证项 | 结果 |
| --- | --- |
| 普通用户新密码登录 | 通过 |
| root新密码 | 通过 |
| 耗时 | 约20分钟 |
| 数据影响 | 零丢失 |

## 常见问题

### 掉进initramfs提示符是死机了吗？

不是死机，这是initramfs自带的BusyBox应急shell。只需执行mount /dev/sda2 /root和chroot /root即可就地补救，无需重启。

### 修改密码后可以直接断电重启吗？

切忌未同步直接断电。必须先执行exit退出chroot，然后运行sync将密码变更刷入硬盘，最后使用reboot -f强制重启以确保数据安全。

### 为什么不用CentOS的单用户模式？

Ubuntu没有内置类似CentOS rd.break的救援chroot环境，对应物是GRUB的recovery mode。当菜单被隐藏时，GRUB命令行手动引导是更可靠的路径。

### 接手自动登录机器要注意什么？

自动登录会掩盖密码遗失事实。建议接手此类机器时第一时间确认sudo可用并把密码入档，顺手给root设密码留应急通道，SSH保持默认禁止root密码登录即可。

晋元网络提供服务器运维、系统故障排查、密码应急恢复及等保整改支持，支持远程与现场服务，欢迎访问运维服务了解更多。

---

- 原文出处（完整图文版）：[Ubuntu自动登录且GRUB隐藏时通过命令行重置密码实录 - 晋元网络](https://www.jyops.cn/news/ubuntu-grub-password-reset-bypass.html)
- 企业 IT 运维外包、服务器排障与数据救援服务：[晋元网络官网](https://www.jyops.cn/ops.html)
- 智能运维监控平台：[AibotOps](https://www.jyops.cn/products/aibotops.html)
