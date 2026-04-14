# 部署

Procodile 支持在同一台机器上运行多个彼此独立的 supervisor。

例如，下面这两个 application root 就可以各自运行自己的 supervisor，而不会互相干扰：

* `/apps/foo`
* `/apps/bar`

每个 application root 都有自己独立的 `Procfile`、supervisor PID、control socket、日志和托管进程。

## 一台主机上的多个 Supervisor

运行多个 supervisor 是一种很正常的部署方式。

例如：

```bash
procodile -r /apps/foo start
procodile -r /apps/bar start
```

这代表的是两个独立的 supervisor，而不是一个共享的 supervisor。

## 哪些配置必须保持分离

只要你没有把一些共享路径或端口配置成相同值，不同的 application root 就可以安全共存。

尤其要注意：

* `pid_root`
* `log_path` 和 `log_root`
* `proxy_port` 和 `proxy_address`
* `allocate_port_from`

如果两个应用被配置成使用同一个 PID 目录、日志路径、代理监听地址端口，或者同一段端口分配范围，那么即使它们的 root 不同，仍然可能发生冲突。

## 使用 `/etc/procodile`

全局的 `/etc/procodile` 文件只用于帮助 CLI 判断当前要操作哪个 application root。

它不会创建一个共享的 supervisor。每个配置出来的应用，仍然都是独立运行的 supervisor。

单应用配置可以这样写：

```yaml
root: /apps/foo
```

多应用配置可以这样写：

```yaml
- name: Foo
  root: /apps/foo
- name: Bar
  root: /apps/bar
```

这和你手动使用 `-r /apps/foo` 或 `-r /apps/bar` 执行命令，本质上是一样的。

## 一个实用的部署方式

一种很实用的做法，是为每个应用单独创建一个 Unix 用户，例如 `deployer`，然后把应用放在这个用户的 home 目录下：

```text
/home/deployer/apps/myapp_production
```

这样可以把进程归属、日志、socket、PID 文件以及部署时的权限隔离在每个应用自己的范围内。

如果你部署的是 Ruby 应用，并且依赖 RVM 之类的工具，通常最好通过 `bash -lc "..."` 来启动 Procodile。这样可以确保 shell 启动文件会被加载，Ruby、Bundler、PATH 以及相关环境初始化都能在 Procodile 启动前准备好。

## 用 systemd user service 启动 Procodile

如果你仍然希望由 Procodile 自己来做真正的进程管理，一个比较合理的折中方案是：只用 `systemd --user` 在开机时把 Procodile daemon 启起来。

例如：

```ini
[Unit]
Description=procodile
StartLimitIntervalSec=0

[Service]
LimitCORE=infinity
LimitNOFILE=infinity
LimitNPROC=infinity
Type=oneshot
ExecStart=bash -lc '/usr/local/bin/procodile -r /home/deployer/apps/myapp_production start --clean'
ExecStop=bash -lc '/usr/local/bin/procodile -r /home/deployer/apps/myapp_production stop --stop-supervisor --wait'
RemainAfterExit=yes

[Install]
WantedBy=default.target
```

这个方案里，systemd 只是一个 one-shot 的引导机制，用来启动 Procodile 以及它管理的应用服务。实际的应用进程、重启、日志、定时任务和 runtime issues 仍然由 Procodile 自己管理。

使用 `-r /path/to/app` 通常就足以避免在 systemd unit 里额外设置 `WorkingDirectory`。Procodile 会用 application root 来加载配置，而且它在启动托管进程时，也会先切换到这个 application root 再执行命令。

如果你使用的是 release 目录加 `current` 符号链接的部署方式，那么一定要让 Procodile 指向稳定的 `current` 路径，而不是某个具体的 release 目录。否则，如果 Procodile 最初是从一个具体 release 路径启动的，后续重启时就可能仍然继续使用那个旧 release，而不是新的 `current` 目标。

例如：

```bash
procodile -r /home/deployer/apps/myapp/current start
# not
procodile -r /home/deployer/apps/myapp/releases/20260414-120001 start
```

Procodile 还会通过 `APP_ROOT` 环境变量，把最终解析出来的 application root 提供给托管进程。

## 无需登录也能启动

如果你希望 user service 在用户没有登录的情况下也能启动，就需要为该用户启用 lingering：

```bash
sudo loginctl enable-linger deployer
```

然后以该用户身份安装并启用 user unit，例如：

```bash
systemctl --user daemon-reload
systemctl --user enable procodile.service
systemctl --user start procodile.service
```

## Oneshot 方案的注意点

这个方案是可行的，但有一个重要限制：一旦 `procodile start` 成功退出，systemd 只知道“启动命令执行成功了”，并不会直接继续监督那个长期运行的 Procodile daemon。

这意味着：

* 如果 Procodile supervisor 后续意外退出，user service 仍然可能显示为 active
* 这里的 `Restart=on-failure` 也不会像普通长期运行服务那样工作，因为 `ExecStart` 自己早就已经成功退出了

所以更准确地说，这个方案的角色分工是：

* systemd 负责在开机时启动 Procodile
* Procodile 负责后续应用的实际管理

## 之后如何操作应用

当 user service 把 Procodile daemon 启起来之后，后续对应用的管理仍然是通过普通的 `procodile` 命令来完成。一个常见做法是使用下面两种方式之一：

* 定义一个 shell alias，让 Procodile 总是带着正确的 `-r` application root 运行。例如：

  `alias procodile_myapp="procodile -r /home/deployer/apps/myapp_production"`

有了这个 alias 之后，你可以这样执行命令：

```bash
procodile_myapp status
procodile_myapp reload
procodile_myapp restart
```

* 先进入应用根目录，再直接在里面运行 `procodile`。例如：

```bash
cd /home/deployer/apps/myapp_production
procodile status
```

## 替代方案

如果你希望 systemd 更严格地监督 Procodile 本身，那么可以让 Procodile 在前台运行，并交给 systemd 管：

```ini
ExecStart=bash -lc '/usr/local/bin/procodile start --foreground --clean'
Type=simple
```

这样 systemd 就能真正跟踪一个长期运行的主进程，但这也意味着 systemd 会更直接地接管 Procodile 的生命周期。

如果你的目标是不把 systemd 当成主要的进程管理器，那么前面提到的 user-service bootstrap 方案仍然是一个比较合理的折中。

## 更新部署

一个简单的部署流程通常是：

1. 部署新的 release。
2. 如果只是配置改了，就执行 `procodile reload`。
3. 如果长期运行进程的代码改了，就执行 `procodile restart`。
4. 最后用 `procodile status` 确认新的状态。

命令细节见 [[CLI 参考|ZH-CN-CLI-Reference]]。
