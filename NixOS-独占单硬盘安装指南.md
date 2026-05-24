本仓库未来将使用[`disko`](https://github.com/nix-community/disko)进行声明式硬盘分区，并借助[`preservation`](https://github.com/nix-community/preservation)使 NixOS 系统维持“无记忆”状态。除了一些显然的好处之外，同时有助于简化 NixOS 在独占单块硬盘场合下的安装。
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
回车。用上下键移动至`Activate a connection`，回车，然后移动至目标网络，回车，输入密码，回车。完成后按两次`Esc`退出。如有必要，请设置代理。
```bash
export http_proxy=http://127.0.0.1:7890
export https_proxy=http://127.0.0.1:7890
```
这里注意调整端口。
# 2 调整配置
查看硬盘分区情况。
```bash
lsblk -pf
```
确认你要把系统安装在哪一个硬盘里，如果不确定，可以通过
```bash
cfdisk <硬盘，例如/dev/nvme0n1>
```
来进一步确认。如果出现了`Select label type`，选择`gpt`。查看里面有没有预留的空闲空间`Free space`，需要特别留意`Size`与`Type`。如果不是你想要的硬盘，通过左右方向键移动到`Quit`的位置，回车，然后重复此流程直到找到你的目标硬盘为止。记住你要使用的硬盘名字，例如`/dev/nvme0n1`。

To be continued...