本指南分为**图形化安装**与**手动安装**两部分。图形化安装也许更简单；如果想要让 NixOS 独占一块硬盘，个人强烈建议采用手动安装。
# 图形化安装
从[清华大学开源软件镜像站](https://mirrors.tuna.tsinghua.edu.cn/nixos-images/)或者其他镜像站下载合适的 Graphical 版本镜像。
进入 Live 环境，选择 GNOME(LTS)，使用安装程序安装 NixOS。这种安装方法会保持默认配置，如果需要我的配置则需要在安装系统之后。由于安装程序对国内网络不友好，可以事先打开终端运行这段命令再安装。
```bash
sudo sed -i 's|https://cache.nixos.org|https://mirrors.tuna.tsinghua.edu.cn/nix-channels/store https://cache.nixos.org|g' /etc/nix/nix.conf
```
安装完成后重启。

如果要应用我的配置，则需要逐一进入我所有配置文件，查找所有的`TODO`文本，照我的话把所有的事情做一遍，以保证这个配置文件适合你，记得保存，不要错误操作。**你需要禁用[`disko`](https://github.com/nix-community/disko)与[`preservation`](https://github.com/nix-community/preservation)，请按指示注释掉相关内容**。

提示：你系统的`hardware-configuration.nix`在`/etc/nixos`里。

我推荐读者把`nixos-config/`文件夹放在`/home/waroku06/`里，如果你刚才在配置文件里把`waroku06`改成别的名字了，就放在`/home/<你的名字>`里。如果你清楚自己在做什么也可以把它放到别的地方，不过记得调整`/modules/features/programs/nh.nix`里设定的路径。
```bash
cd /home/waroku06/nixos-config # 用户名请自行调整
```
然后重建系统。我的配置里有两套配置，分别是`nixos06`和`mini06`，前者是我的完整配置，后者只保留了少部分配置。如果你把配置文件里的设备名改成别的了，下面指令里的`nixos06`也需要调整。
如有必要，请事先设置代理。然后在终端输入
```bash
export http_proxy=http://127.0.0.1:7890
export https_proxy=http://127.0.0.1:7890
```
这里注意调整端口。
```bash
sudo -E nixos-rebuild boot --flake .#nixos06 --option substituters "https://mirrors.tuna.tsinghua.edu.cn/nix-channels/store https://cache.nixos.org/"
```
之后重启即可。之后可以查看仓库下的`readme.md`，最下面写了一些自用的手动配置。
# 手动安装
本仓库使用[`disko`](https://github.com/nix-community/disko)进行声明式硬盘分区，并借助[`preservation`](https://github.com/nix-community/preservation)使 NixOS 系统维持“无记忆”状态。**这种安装方式会擦除整个硬盘的数据**。如果需要默认方式手动安装，请参考 [NixOS 原安装指南](https://github.com/Waroku06/nixos-config/wiki/NixOS-%E5%8E%9F%E5%AE%89%E8%A3%85%E6%8C%87%E5%8D%97)。
## 安装之前
从[清华大学开源软件镜像站](https://mirrors.tuna.tsinghua.edu.cn/nixos-images/)或者其他镜像站下载合适的 Graphical 版本镜像。
进入 Live 环境，选择 GNOME(LTS)，关闭默认弹出的安装程序。
因为安装系统频繁用到`root`权限，每次打开终端时输入
```bash
sudo su
```
进入 root 环境，之后所有命令都默认在此环境进行。
如果你进入了 Plasma 桌面，需要用终端联网，图形化的联网工具可能失败。
```bash
nmtui
```
回车。用上下键移动至`Activate a connection`，回车，然后移动至目标网络，回车，输入密码，回车。完成后按两次`Esc`退出。
如有必要，请设置代理。
```bash
export http_proxy=http://127.0.0.1:7890
export https_proxy=http://127.0.0.1:7890
```
这里注意调整端口。
## 正式安装
查看硬盘分区情况。
```bash
lsblk -pf
```
确认你要把系统安装在哪一个硬盘里，如果不确定，可以通过
```bash
cfdisk <硬盘，例如/dev/nvme0n1>
```
来进一步确认。如果出现了`Select label type`，选择`gpt`。需要特别留意`Size`与`Type`。如果不是你想要的硬盘，通过左右方向键移动到`Quit`的位置，回车，然后重复此流程直到找到你的目标硬盘为止。记住你要使用的硬盘名字，例如`/dev/nvme0n1`。
克隆我的配置仓库。然后创建另一个文件夹，进入里面生成配置文件。
```bash
mkdir nixos && cd nixos && nixos-generate-config --no-filesystems --dir .
```
需要把生成的`hardware-configuration.nix`内容调整到我的配置文件的`/module/hosts/nixos06/hard.nix`里。逐一进入我所有配置文件，查找所有的`TODO`文本，照我的话把所有的事情做一遍，以保证这个配置文件适合你，记得保存，不要错误操作。
我的配置里有两套配置，分别是`nixos06`和`mini06`。我们将要使用`disko-install`进行系统安装与硬盘格式化。它会先把配置声明的文件下载到内存中，构建好系统后再格式化硬盘，把所有文件移动到目标硬盘里。所以如果安装失败则不会对硬盘造成影响，同时除非你的电脑内存**非常非常大**，都必须先应用`mini06`的配置，之后再换到`nixos06`。**以下命令将安装系统并且清空目标硬盘数据，请再三确认后执行**。
```bash
NIX_CONFIG="substituters = https://mirrors.tuna.tsinghua.edu.cn/nix-channels/store https://cache.nixos.org" nix --extra-experimental-features "nix-command flakes" \
  run 'github:nix-community/disko/latest#disko-install' -- \
  --flake .#mini06 \
  --disk main /dev/<目标硬盘，例如nvme0n1> \
```
然后需要把配置文件复制进系统里，并且设置用户密码，**必须设置密码，否则无法登录**。以我的配置为例，将`persist`子卷挂载到`/mnt`，
```bash
mount -o subvol=persist /dev/nvme0n1p4 /mnt
```
复制配置文件。
```bash
cp -r ~/nixos-config/* /mnt/etc/nixos
```
如果有需要，也把别的需要保存的文件放在这里面。
设置密码，密码将会保存到`/persist/passwd`中。由于这是加密的，你仍需记住密码。
```bash
mkpasswd -m yescrypt > /mnt/passwd
```
之后重启，进入系统后查看仓库下的`readme.md`，最下面写了一些自用的手动配置。 如果你没有禁用`preservation`模块，需要根据自己的需要在`/module/features/system/preservation.nix`里声明文件夹与文件，不在`/boot`或`/nix`或`/persist`下且未被声明的文件会在系统重启之后消失。至此安装完毕。