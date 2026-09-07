[`den`](https://github.com/denful/den) 看上去非常抽象，但它只是设置了太多可选项导致看起来很繁杂而已。为了力求**简明**，本笔记会抛弃很多自由度，比如本笔记会一直使用 `flakes` 与 `home-manager`，即使它们对于 `den` 都不是必需的。另外，我默认读者已经了解 [`Nix` 语言](https://nixos-cn.org/tutorials/lang/)并且知道 [`NixOS & Flakes`](https://nixos-and-flakes.thiscute.world/zh/) 相关的基本知识，不知道的话直接点击跳转然后阅读即可。
# 迁移至 `den`
我们创建一个新的配置文件夹，例如取名 `nix6`，然后进去下载 `den` 的模板：
```shell
mkdir nix6 && cd nix6
nix flake init -t github:denful/den#default
nix flake update den
```
编辑 `./modules/default.nix`，把 `stateVersion` 调整成自己目前的版本并删除
```nix
den.aspects.tux.nixos = {
    boot.loader.grub.enable = false;
    fileSystems."/".device = "/dev/fake";
    fileSystems."/".fsType = "auto";
};
```
编辑 `./modules/hosts.nix`，自由地声明自己的主机名称以及用户名：
```nix
{
	# rabbithouse 主机 (host)，其中有个用户 (user) chino
	# 我们的模板默认用 home-manager 管理用户配置
	den.hosts.x86_64-linux.rabbithouse.users.chino = { };
	
	# 可以不声明用户
	den.hosts.x86_64-linux.amausaan = { };
	
	# 单独使用 home-manager
	# 这样声明的用户 (home) 和上面的用户 (user) 的地位不一样
	# user 寄宿在 host 里，而 home 和 host 平级
	den.homes.x86_64-linux.cocoa = { };
	
	# 可以分别管理主机和用户配置（home-manager 的重建速度比 nixos 快）
	# brightbunny 主机，其中有用户 (user) fuyu
	den.hosts.x86_64-linux.brightbunny.users.fuyu = { };
	# 绑定在 brightbunny 的用户 (home) fuyu
	# 只能在名为 brightbunny 的主机里使用
	den.homes.x86_64-linux."fuyu@brightbunny" = { };
	
	# 支持 darwin / wsl, 用户可重复使用，可添加多个用户
	# 如果真的需要 darwin / wsl，必须添加相应的 flakes
	# 这个模板提供了 flake-file 工具，所以
	# 我们不再需要返回最外面的 flake.nix 添加，直接在这就行
	# 每次修改 inputs 之后，需要运行 `nix run .#write-flake`
	# 来重新生成 flake.nix 文件
	# 本笔记不介绍 darwin / wsl 相关内容
	# flake-file.inputs = {
		# darwin = {
	    #   url = "github:nix-darwin/nix-darwin";
	    #   inputs.nixpkgs.follows = "nixpkgs";
	    # };
	
	    # these stable inputs are for wsl
	    # nixpkgs-stable.url = "github:nixos/nixpkgs/release-25.05";
	    # home-manager-stable.url = "github:nix-community/home-manager/release-25.05";
	    # home-manager-stable.inputs.nixpkgs.follows = "nixpkgs-stable";
	
	    # nixos-wsl = {
	    #   url = "github:nix-community/nixos-wsl";
	    #   inputs.nixpkgs.follows = "nixpkgs-stable";
	    #   inputs.flake-compat.follows = "";
	    # };
	# };
	
	# den.hosts.aarch64-darwin.fleurdulapin.users.syaro = { };
	den.homes.x86_64-linux.chino = { };
	den.hosts.x86_64-linux.royalcats = {
		# wsl = { };
		users.chino = { };
		users.maya = { };
		users.megu = { };
		users.elu = { };
		users.natsume = { };
	};
}
```
模板给出的主机名和用户名是 `igloo` 与 `tux`, 所以各自的配置放在了 `igloo.nix` 与 `tux.nix` 里。你可以自由地对这些文件重命名（只要文件名不以 `_` 开头），或者进一步创建文件夹随意安排它们的位置（只要它们在 `./modules` 里并且所在的文件夹不以 `_` 开头）。

为了方便叙述，我们假设我们声明了
```nix
den.hosts.x86_64-linux.rabbithouse.users.chino = { };
```
主机 `rabbithouse` 的配置就是 `den.aspects.rabbithouse.nixos` 加上 `den.aspects.chino.nixos` 的内容，你可以在 `./modules` 里的任何地方（只要它们所在的文件夹不以 `_` 开头）的任何 `.nix` 文件（只要文件名不以 `_` 开头）写 `den.aspects.<name>.nixos = ...` 来声明具体内容，并且可以在很多地方声明一个 `<name>`，只要里面写的东西不冲突。用户 `chino` 的配置就是 `den.aspects.chino.homeManager`（无论是 `user` 还是 `home`）。

当然了，这不是严格的定义。不过现在，就可以把系统配置与 `home-manager` 配置搬到这个“新家”里面了，如果不想使用 `home-manager` 也完全没关系。
系统配置写在 `den.aspects.<name>.nixos` 里，`home-manager`的配置写在 `den.aspects.<name>.homeManager` 里，例如
```nix
den.aspects.rabbithouse = {
	nixos = {
		time.timeZone = "Asia/Shanghai";
	};
};
```
`home-manager` 这块，则是
```nix
den.aspects.chino = {
	nixos = {
		programs.steam.enable = true;
	};
	homeManager = {
		programs.fastfetch.enable = true;
	};
};
```
由于我们可以在很多个文件里声明 `den.aspects.chino.nixos` 之类的东西，所以我们可以随便把配置分成多个文件，省下了我们写 `imports` 的时间并且不需要考虑文件位置。

把我们原先的配置文件直接放进 `./modules` 里是会报错的。这里有一个技巧，如果暂时不想把自己原先的配置文件爆改成 `den` 的格式，又想搬进来，可以这样做：比如说我原来有个 `old.nix` 记录自己一些系统配置，我可以改成 `_old.nix` 然后放进来，这样它不会被检测到，然后在同一个目录下新建一个 `new.nix`，写入
```nix
{
	den.aspects.chino.nixos = {
		imports = [ ./_old.nix ];
	};
}
```
这样就可以了。

`den` 能做的远远不止这些。我们如果需要设计多个主机或者多个用户的配置，那么往往会遇到多个主机使用一样的配置的情况。比起把同一段代码写两遍甚至好几遍，我们更希望把它们压缩成几个字母，然后把几个字母重复几遍，这就是所谓的模块化。在原始的 NixOS 配置中，模块就是 `imports = [ ./_old.nix ]` 里的 `./_old.nix`，在 `den` 里，这一概念就是 `aspects`. 我们接下来细说关于 `aspects` 的事情。
# `aspects`
我们本来不能把 `nixos` 的配置与 `home-manager` 的配置写在同一个模块里（这是显然的），但 `den` 的目标就是：一个 `aspect`. 所有平台。为了解释清楚 `den` 到底是如何运作并实现这一点的，我们需要先给一些定义。

我们把 `host / user / home` 统称为 **`entity`**；`entity` 的类型 `nixos / homeManager / darwin / hjem / ...` 统称为 **`class`**. 

**`aspects`** 定义为一类属性集：一个 `aspect` 的结构如下面的代码所示。
```nix
# 为了叙述方便，假设这个 aspect 是 den.aspects.mama
den.aspects.mama = {
	# 第一类属性：class，值为该 class 的配置选项
	nixos = { ... }: { };
	# darwin = { ... }: { };
	homeManager = { ... }: { };
	
	# 第二类属性：includes，值为其他 aspects 组成的列表
	includes = [
		den.aspects.chiya
		# 也可以不取名字，原地写一个 aspect, 它是没有名字的
		# { nixos.programs.vim.enable = true; }
	];
	
	# 第三类属性：子 aspects
	# 与普通的 aspects 没有区别，唯一区别是它写在了一个 aspect 里
	# 子 aspect 是独立的，和 den.aspects.mama 没有关系
	# 可以放进 den.aspects.mama.includes
	# 在 includes 里，可以简写成 den.aspects.mama.gpu
	_.gpu.nixos.hardware.nvidia.enable = true;
	
	# 其他属性：本笔记不使用其他属性，如果感兴趣可在这里自行查看
	# https://den.denful.dev/reference/aspects/#aspect-structure
};
```

与上一节一样，你可以在任何 `.nix` 文件（只要文件名不以 `_` 开头）声明你想要的`aspects`（只要它们在 `./modules` 里并且所在的文件夹不以 `_` 开头）来声明具体内容，并且可以在很多地方声明同一个 `aspect`，只要里面写的东西不冲突。这样声明：
```nix
# 一个名为 rize 的 aspect
den.aspects.rize = {
	nixos = {
		programs.zsh.enable = true; # nixos 的配置选项
	};
	homeManager = { }; # homeManager 的配置选项
	# rize 的名为 yura 的子 aspect
	_.yura = {
		darwin = { };
	};
};
# 一个姓 blue 名 mountain 的 aspect
# 这种写法因为比较少见，本笔记在后文不常使用
# 但是它和第一种写法是完全一致的
# den.aspects.* 适用的对 denful.*.* 同样适用
den.ful.blue.mountain = {
	nixos = { };
	darwin = { };
	homeManager = { };
	includes = [ den.aspects.rize.yura ];
	# blue mountain 的名为 rin 的 aspect
	_.rin = { };
};
```
*`den.ful` 的姓 (`namespace`) 可以当作 `flakes`，这很有助于共享配置，如果感兴趣可以看看 [`namespace`](https://den.denful.dev/guides/namespaces/).*

若干 `aspects` 的**全集**定义为 `g [ aspects ]`，其中函数 `g` 的定义是
```shell
nix-repl> g = let g = x: builtins.concatMap (y: [y] ++ g (y.includes or [])) x; in g
```
其中 `builtins.concatMap f x`（`f` 必须返回一个列表）的意思是对列表 `x` 中每个元素，比如 `x1, x2, x3`，经过 `f` 运算之后生成新的列表 `(f x1)++(f x2)++(f x3)`. 例如
```shell
nix-repl> builtins.concatMap (x: [ x (x*2+1) ]) [ 1 9 1 ]
# => [ 1 3 9 19 1 3 ]
```
`g [ aspects ]` 意为这些 `aspects` 以及它们的第二类属性里所有 `aspects` 以及再之后的第二类属性以及……组成的列表。举个例子：
```nix
den.aspects.cocoa = {
    includes = [
      den.aspects.rabbithouse
    ];
};
den.aspects.rabbithouse = {
	includes = [
	  den.aspects.chino
	];
};
den.aspects.chino = {
	# includes 不写则默认是 [ ]
};
```
此例 `den.aspects.cocoa` 的全集如下：
```shell
# nix-repl 调试项目方法见 https://den.denful.dev/guides/debug
nix-repl> map (x: x.name) (g [den.aspects.cocoa])
# => [ "cocoa" "rabbithouse" "chino" ]
```
*写给需要用 `nix-repl` 调试的人：`den.aspects.cocoa.includes` 虽然我们是这么写的，但是 `den` 会悄悄复制一份 `includes` 里的 `aspects` 并对某些其他属性做修改，作为最终的 `includes`，这会导致*
```shell
nix-repl> den.aspects.cocoa.includes == [ den.aspects.rabbithouse ]
# => false
```
 
若干 `aspects` 的 **`class` 解析**，定义为这 `aspects` 的全集中的每一个 `aspect` 的 `class` 的值的合并。例如
```nix
den.aspects.tippy = {
	nixos = {
		programs.steam.enable = true;
	};
	homeManager = {
		programs.fastfetch.enable = true;
	};
};
den.aspects.anko = {
	nixos.programs.starship.enable = true;
};
```
则 `den.aspects.tippy` 与 `den.aspects.anko` 的 `nixos` 解析就是
```nix
{
	programs.steam.enable = true;
	programs.starship.enable = true;
}
```
`homeManager` 解析就是
```nix
{
	programs.fastfetch.enable = true;
}
```

称某 `aspects` 是某 `entities` 的**配置**，当且仅当对这 `entities` 的所有 `class`，都有这 `entities` 的配置**包含**这 `aspects` 的该 `entity` 的 `class` 解析。

这些定义会在后文用到，希望读者不要忘记。

断言：在只引入 `aspects` 的第一、二、三类属性，其他属性始终保持默认的情况下，`den` 会遵循**配置规则**为 `entities` 生成对应的配置，默认的配置规则如下：

*`den.aspects.<host.name>` 与所有的 `den.aspects.<user.name>`（ `user` 是这个 `host` 下的 `user`），是由 `den` 声明的 `host` 的配置。*

*`den.aspects.<userName>` 是由 `den` 声明的 `user` 或者 `home` 的配置。*

`den` 的真实行为比我定义的解析要复杂很多，但是就结果而言，我的断言是对的。

为了使得 `aspects` 不依赖个别 `entity` 的特定属性（比如当配置需要用到 `entity` 的名字时），它的配置选项比默认 NixOS 配置多出来一个特性。它的第一个属性可以是这样的：
```nix
den.aspects.mom = {
	nixos = { user, host, ... }: { };
	# darwin = { ... }: { };
	homeManager = { home, ... }: { };
};
```
或者是这样的：
```nix
den.aspects.mom = { user, host }: {
	nixos = { ... }: { };
	# darwin = { ... }: { };
};
```
也就是可以把 `entity` 写进参数属性集里，不过这是什么意思呢？如果 `den` 在用 `den.aspects.mom` 生成配置时对应的 `entity` 有 `rabbithouse (host)` 和 `chino (user)`，那么它就可以把 `rabbithouse` 与 `chino` 的属性以 `host.<?>` 与 `user.<?>` 的形式传给对应的 `nixos` 里；否则，`den.aspects.mom.nixos` 不会生效。第二种写法就相当于给这里面所有的 `classes` 都套上这种东西，就是一种简写。我们举个例子：
```nix
den.aspects.mum = {
	# 如果 rabbithouse 引用它，则 networking.hostName = rabbithouse
	nixos = { host, config, ... }: {
		networking.hostName = host.name; # => rabbithouse
	};	
	# 如果 user chino 引用它，则 home.username = chino
	# 如果 home chino 引用它，则因为未检测到 user 而不会生效
	homeManager = { user, config, ... }: {
		home.username = user.name; # => chino
	};
	# 还可以按需使用 home.name, host.system, home.system 等等
	# 所有选项见 https://den.denful.dev/reference/schema/
};
```
**注意**，这个特性只适用于 `entity`, 并且如果采用 `nixos = { user, host, ... }: { };` 的写法，不要丢掉那个省略号。如果搞不明白的话，就全加上省略号得了，不犯毛病。

`den` 给每一个 `den.aspects.<entity.name>` 预定了特殊的子 `aspects`, 我们可以把它们当作普通的子 `aspects`，没问题。但是它们自身有额外的配置规则，分俩情况来看：

**情况 1.** `entity` 是 `host`. 此时
`den.aspects.<host.name>._.to-users` 是该主机上所有用户的配置；
`den.aspects.<host.name>._.<user.name>` 是该主机上特定用户 `<user.name>` 的配置。

**情况 2.** `entity` 是 `user`. 此时
`den.aspects.<entity.name>._.to-hosts` 是该用户所在的所有主机的配置；
`den.aspects.<entity.name>._.<host.name>` 是该用户所在特定主机 `<host.name>` 的配置。

这里没有 `home` 的事，因为独立的 `home-manager` 是读不到 `host` 的。

**配置规则辨析**：依旧按照之前的例子，`den.aspects.chino` 与 `den.aspects.chino._.to-hosts` 都是 `rabbithouse` 的配置。但是，`den.aspects.rabbithouse` 却不是 `chino` 的配置，明明 `den.aspects.rabbithouse._.to-users` 是 `chino` 的配置。可以这样理解：`user` 是寄宿在 `host` 里的，地位不一样。所以 `user` 的东西都是 `host` 的，而 `host` 的东西不是 `user` 的，除非 `host` 自己把它给了 `user`（就是 `to-users`）或者 `user` 自己声称 `host` 的东西是它的（下一节会说）。
举个例子：
```nix
{ den, ... }: {
  den.hosts.x86_64-linux.rabbithouse.users.chino = { };
  den.homes.x86_64-linux."chino@rabbithouse" = { };
  den.homes.x86_64-linux.cocoa = { };
  # host aspect
  den.aspects.rabbithouse = {
    nixos =
      { pkgs, ... }:
      {
        environment.systemPackages = [ pkgs.hello ];
      };
    homeManager =
      { pkgs, ... }:
      {
        programs.starship.enable = true;
      };
    _.to-users.homeManager =
      { pkgs, ... }:
      {
        programs.fastfetch.enable = true;
      };
  };
  # user aspect
  den.aspects.chino = {
    homeManager =
      { pkgs, ... }:
      {
	    home.username = "chino";
        home.homeDirectory = "/home/chino";
        programs.nh.enable = true;
      };
    nixos = {
      programs.zsh.enable = true;
    };
    _.to-hosts.nixos = { pkgs, ... }: {
      programs.steam.enable = true;
    };
  };
  den.aspects.cocoa = {
    includes = [
      den.aspects.rabbithouse
    ];
    homeManager = {
        home.username = "cocoa";
        home.homeDirectory = "/home/cocoa";
    };
  };
}
```
由此生成的配置是
```shell
nix-repl> nixosConfigurations.rabbithouse.config.programs.zsh.enable
# => true
nix-repl> nixosConfigurations.rabbithouse.config.programs.steam.enable
# => true
nix-repl> nixosConfigurations.rabbithouse.config.home-manager.users.chino.programs.starship.enable
# => false
nix-repl> nixosConfigurations.rabbithouse.config.home-manager.users.chino.programs.fastfetch.enable
# => true
nix-repl> homeConfigurations."chino@rabbithouse".config.programs.starship.enable
# => false
nix-repl> homeConfigurations."chino@rabbithouse".config.programs.fastfetch.enable
# => false
nix-repl> homeConfigurations.cocoa.config.programs.starship.enable
# => true
nix-repl> homeConfigurations.cocoa.config.programs.fastfetch.enable
# => false
nix-repl> homeConfigurations.cocoa.config.programs.nh.enable
# => false
```

为了压缩 `aspects` 的长度与编写难度，`den` 提供了很多的语法糖。语法糖（syntactic sugar）是对语言功能没有影响，但更方便使用的一种语法。了解这些语法糖不会让我们太烧脑，但是很能简化我们的工作。
# 语法糖
三个简单的语法糖：

一，`den.aspects.<user.name>.user` 是 `den.aspects.<user.name>.<nixos / darwin>.users.users.<user.name>` 的简写；

二，可以用
```nix
den.aspects.mamaa = {
	os = { #A };
};
```
代替
```nix
den.aspects.mamaa = {
	nixos = { #A };
	darwin = { #A };
};
```
三，`den.default` 是一个特殊的 `aspect`，有额外的配置规则：它是所有 `entities` 的配置。例如，
```nix
den.default.nixos.system.stateVersion = "26.05";
den.default.homeManager.home.stateVersion = "26.05";
```
就意味着所有的 `hosts` 与 `homes` 的 `stateVersion` 都是 `26.05`.
## `batteries`
我们不需要从零开始编写所有的 `aspects`. 可以使用 `den` 内置的 `aspects`，它们有个特殊的名字叫作 `batteries`. 我们可以把直接它们——具体来说是 `den.batteries.<???>` 放在 `aspects` 的第二类属性里。这样有些常用的 `aspects` 就不用我们特意去写。
`den.batteries.<???>` 可以简写成 `den._.<???>`.

现在给出几个常用的 `batteries`.

`den._.define-user`：基本的用户声明。

如果检测到 `host, user`，那么它是
```nix
{ host, user }:
    {
      nixos.users.users.${user.userName} = {
        name = user.userName;
        home = homeDir host user;
        isNormalUser = true;
      };
      darwin.users.users.${user.userName} = {
        name = user.userName;
        home = homeDir host user;
      };
      homeManager = {
        home.username = user.userName;
        home.homeDirectory = homeDir host user;
      };
    };
```
其中 `user.userName` 默认是 `user.name`，除非你改了。`homeDir` 就是 `/Users/${user.userName} (darwin)` 或 `/home/${user.userName} (linux)`, 系统类型会自动检测。

如果检测到 `home`, 那么它是上面这一堆，但是把 `host, user` 全都改成 `home`.

`den._.hostname`：主机名声明。

它是
```nix
lib.optionalAttrs (host ? class) {
	  # host.class = "nixos" or "darwin"
      ${host.class}.networking.hostName = host.hostName;
    };
```
`lib.optionalAttrs (host ? class)` 意思是仅对有 `host.class` 的 `host` 生效。

`den._.primary-user`：声明自己是有实权的用户。

它是
```nix
{ user, host }:
{
	darwin.system.primaryUser = user.userName;
	wsl.defaultUser = user.userName;
	nixos.users.users.${user.userName} = {
	    isNormalUser = true;
	    extraGroups = [
	      "wheel"
	      "networkmanager"
	    ];
	};
};
```

`(den._.user-shell "fish")`：声明自己是默认 `shell` 为 `fish` 的用户。

可以把它改成 `zsh` 等等。

如果检测到 `host, user`，那么它是
```nix
nixos =
    { pkgs, ... }:
    {
        programs.${shell}.enable = true;
        users.users.${user.userName}.shell = pkgs.${shell};
	};
darwin =
    { pkgs, ... }:
    {
        programs.${shell}.enable = true;
        users.users.${user.userName}.shell = pkgs.${shell};
	};
homeManager.programs.${shell}.enable = true;
```
如果检测到 `home`，那么它是上面这一堆，但是把 `user` 全都改成 `home`.

`den._.host-aspects`：如果检测到 `user` 并且 `den.aspects.<user.name>` 的全集包含这个 `battery`，则 `den.aspects.<host.name>`（其中 `host` 是 `user` 所在的 `host`）是这个 `user` 的配置。

**注意**：上面这个是一个特殊的 `battery`，特殊在它**不是** `aspect`，这与最开始说的矛盾了。这是 `den` 文档的问题，不是我应该解决的。实际上，它是一个 **`policy`**——一种配置规则，它可以放在 `aspects` 的 `includes` 里。如果 `den` 的配置规则涉及到的 `aspects` 的全集里存在 `policies`，那么这 `policies` 成为额外的配置规则。`policies` 本身的具体用法比较复杂，本笔记不谈。

使用例：
```nix
den.aspects.mocha = {
	includes = [
		den._.primary-user
		(den._.user-shell "fish")
		{ nixos.security.sudo.wheelNeedsPassword = false; }
	];
};
den.default.includes = [
	den._.define-user
	den._.hostname
	den._.host-aspects
];
```
## 尖括号语法
`den.aspects.xxx, den._.yyy, den.ful.zz.zzz` 在 `includes` 里反复写起来会很累，我们不妨写入
```nix
{ den, ... }: {
	_module.args.__findFile = den.lib.__findFile;
}
```
来引进尖括号语法。

在任何需要使用尖括号语法的文件中，将 `__findfile` 添加到参数属性集：
```
{ den, __findFile, ... }: {
  # ...
}
```
在这种环境下，在 `aspects` 的第二类属性里：

`den.batteries.xxx` 或 `den._.xxx` 可以简写为 `<den/xxx>`.

`den.aspects.yyy` 可以简写为 `<yyy>`.

`den.aspects.yyy._.zzz` 可以简写为 `<yyy/zzz>`.

`den.ful.aaa.bbb` 可以简写为 `<aaa/bbb>`. 

`den.ful.aaa.bbb.ccc` 可以简写为 `<aaa/bbb/ccc>`（姓 `aaa` 名 `bbb` 的 `aspect` 的子 `aspect`）。

如果你喜欢，简写里所有的 `/` 都可以改成 `.`，如 `<yyy.zzz>`.

注意：如果同时存在 `den.aspects.yyy` 与 `den.ful.yyy.rrr`，那么 `<yyy/rrr>` 不会指向 `den.ful.yyy.rrr`，而是指向了 `den.aspects.yyy._.rrr`. 如果此时 `yyy` 这个 `aspect` 没有 `rrr` 这个子 `aspect`，则会报错。

使用例：
```nix
# 原写法
den.aspects.brightbunny.includes = [
  den.aspects.tenchou.meido
  den.aspects.fuyu.chess
  den._.primary-user
  (den._.user-shell "fish")
  den.ful.qwe.rty
];

# 尖括号语法
den.aspects.brightbunny.includes = [
  <tenchou/meido>
  <fuyu.chess>
  <den/primary-user>
  (<den/user-shell> "fish")
  <qwe.rty>
];
```

# 参考其他人的 `den`
[在 Github 搜索其他人如何使用 `den`](https://github.com/search?q=denful%2Fden+language%3ANix&type=code). 看不懂的文件直接不看，不需要有负担。
# 系统的测试与重建
我们的模板提供了虚拟机，不需要提前安装，可以方便地测试我们新写的配置的效果如何，我们先编辑 `./modules/vm.nix`：
```nix
{ inputs, den, ... }:
{
	# 这一行的意思是启动 igloo 主机后 TTY1 自动登录 tux 用户，
	# 可以改成别的名字
	# 这种配置不建议应用到真机
	den.aspects.igloo.includes = [ (den.batteries.tty-autologin "tux") ];
	
	# 下面这一堆的意思是提供一个叫作 vm 的虚拟机，其中系统采用 igloo 主机配置，可以把下面的 igloo 改成别的名字
	perSystem =
	    { pkgs, ... }:
	    {
	      packages.vm = pkgs.writeShellApplication {
	        name = "vm";
	        text =
	          let
	            host = inputs.self.nixosConfigurations.igloo.config;
	          in
	          ''
	            ${host.system.build.vm}/bin/run-${host.networking.hostName}-vm "$@"
	          '';
	      };
	    };
}
```
然后输入以下命令直接运行：
```shell
nix run .#vm
```
我们的模板提供了 `nh` 这一工具（见 `nh.nix`），使得我们能够更方便地构建并切换到 `den` 声明的 `hosts` 与 `homes`.
```shell
nix run .#rabbithouse
# 相当于 nh os build . -H rabbithouse
nix run .#rabbithouse -- switch -a
# 相当于 nh os switch . -a -H rabbithouse
nix run .#chino
# 相当于 nh home build . -c chino
nix run .#chino -- switch -a
# 相当于 nh home switch . -a -c chino
```