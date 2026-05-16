# 1 安装之前
从[清华大学开源软件镜像站](https://mirrors.tuna.tsinghua.edu.cn/nixos-images/)或者其他镜像站下载合适的 Graphical 版本镜像。
进入 Live 环境，关闭默认弹出的安装程序。
因为安装系统频繁用到`root`权限，每次打开终端时输入
```bash
sudo -i
```
用终端联网，图形化的联网工具可能失败。
```bash
nmtui
```
回车。用上下键移动至`Activate a connection`，回车，然后移动至目标网络，回车，输入密码，回车。完成后按`Esc`退出，测试网络是否正常。
```bash
ping -c 3 bilibili.com
```
确认开启了 `NTP`。
```bash
timedatectl
```
关注输出里面`NTP service`那一行，如果是`active`则进入下一步，否则输入
```bash
timedatectl set-ntp true
```
# 2 硬盘分区
查看硬盘分区情况。
```bash
lsblk -pf
```
确认你要把系统安装在哪一个硬盘里，如果不确定，可以通过
```bash
cfdisk <硬盘，例如/dev/nvme0n1>
```
来进一步确认。如果出现了`Select label type`，选择 `gpt`。查看里面有没有预留的空闲空间`Free space`，需要特别留意`Size`与`Type`。如果不是你想要的硬盘，通过左右方向键移动到`Quit`的位置，回车，然后重复此流程直到找到你的目标硬盘为止。记住你要使用的硬盘名字，例如`/dev/nvme0n1`。

现在创建分区：通过上下方向键移动到你要使用的空闲空间`Free space`，然后左右方向键移动到`New`，回车，把下方的`Partition size`的大小改为`512M`，回车，左右键移动到`Type`，回车，上下键移动到`EFI System`，回车。然后再次通过上下方向键移动到你要使用的空闲空间`Free space`，然后左右方向键移动到`New`，回车，再次回车。记住这两个新建的分区，例如`/dev/nvme0n1p5`和`/dev/nvme0n1p6`。现在通过左右键移动到`Write`的位置，回车，输入`yes`，回车，然后移动到`Quit`的位置，回车。
现在格式化这两个分区。
```bash
mkfs.fat -F 32 -n boot <你创建的第一个分区>
mkfs.ext4 -L nixos <你创建的第二个分区>
```
挂载。
```bash
mount -m -L boot /mnt/boot
mount -L nixos /mnt
```
# 3 设置代理
```bash
export http_proxy=http://127.0.0.1:7890
export https_proxy=http://127.0.0.1:7890
```
这里注意调整端口。
# 4 安装系统
创建文件夹
```bash
mkdir -p /mnt/etc/nixos
```
生成配置文件。
```bash
nixos-generate-config --root /mnt
```

逐一进入我所有配置文件，查找所有的`TODO`文本，照我的话把所有的事情做一遍，以保证这个配置文件适合你，记得保存，不要错误操作。
提示：你系统的`hardware-configuration.nix`现在在`/mnt/etc/nixos`里。
我推荐读者把`nixos-config/`文件夹放在`/mnt/home/waroku06/`里，如果你刚才在配置文件里把`waroku06`改成别的名字了，就放在`/mnt/home/<你的名字>`里。这样，安装系统之后，你的配置文件就直接在家目录里了。如果你清楚自己在做什么也可以把它放到别的地方，不过记得调整`nh.nix`里设定的路径。
```bash
cd /mnt/home/<你的名字>
```
然后安装系统，如果你把配置文件里的设备名从`nixos06`改成别的了，把下面指令里的`nixos06`也改了。
```bash
sudo --preserve-env=http_proxy,https_proxy nixos-install \
  --flake .#nixos06 \
  --option substituters "https://mirrors.ustc.edu.cn/nix-channels/store https://mirrors.tuna.tsinghua.edu.cn/nix-channels/store https://cache.nixos.org/" \
  --option trusted-public-keys "cache.nixos.org-1:6NCHdD59X431o0gWypbMrAURkbJ16ZPMQFGspcDShjY="
```
安装完成后会要求你设定`root`账户的密码。然后我们还需要设置普通用户密码，
```
nixos-enter --root /mnt -c 'passwd waroku06' # 用户名请自行调整
```
之后重启，进入系统后查看仓库下的`readme.md`，最下面写了一些自用的手动配置。
至此安装完毕。