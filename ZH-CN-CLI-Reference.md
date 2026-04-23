`procodile` 命令行工具是和你的应用交互的主要方式。它可以启动和停止进程、重新加载配置、查看状态，也可以管理定时任务。
本页会概述所有可用命令，以及它们支持的附加选项。

所有命令都支持：

`--root`（或 `-r`），用于指定 application root。它可以是绝对路径，也可以是相对路径。
`--procfile PATH`，用于指定 Procfile 路径。它可以是绝对路径、相对路径，或者当前目录下的另一个文件名。

`--root` 决定 application root 以及其他基于 root 的路径，例如 `pid_root`、默认 `log_path`、`sock_path`、子进程 `chdir` 以及其他基于 root 的相对路径。
`--procfile` 决定读取哪个 Procfile。对应的 options 文件总是基于 Procfile 路径派生。

如果这两个选项都省略，Procodile 会使用当前工作目录和 `Procfile`。

这两个选项可以一起使用。下面的例子展示了几种常见情况下最终使用的路径。

示例：仅指定 `--root`

* `procodile -r /my_app1`
* application root：`/my_app1`
* Procfile 路径：`/my_app1/Procfile`
* options 路径：`/my_app1/Procfile.options`
* local options 路径：`/my_app1/Procfile.local`

示例：仅指定 `--procfile`

* `procodile --procfile PFile`
* Procfile 路径：`<current-working-directory>/PFile`
* application root：`<current-working-directory>`
* options 路径：`<current-working-directory>/PFile.options`
* local options 路径：`<current-working-directory>/PFile.local`

示例：同时指定 `--root` 和 `--procfile`

* `procodile -r /my_app1 --procfile /my_app2/PFile`
* application root：`/my_app1`
* Procfile 路径：`/my_app2/PFile`
* options 路径：`/my_app2/PFile.options`
* local options 路径：`/my_app2/PFile.local`
换句话说，`--root` 和 `--procfile` 可以指向不同目录。Procodile 允许这样做，但通常让它们保持一致会更清晰。

## `start` 命令

`procodile start` 会按当前配置启动进程。如果 supervisor 尚未运行，它会先把 supervisor 启动起来。
Supervisor 进程本来就设计成长期驻留，因此通常不需要你额外操心这一点。

* `-d`, `--dev` — 等价于同时指定 `--foreground`、`--no-respawn`、`--proxy` 和 `--stop-when-none`。它非常适合开发时在前台运行应用，因为出现问题的进程不会被盲目地继续拉起。
* `-p` 或 `--processes` — 默认会启动所有进程类型。如果你只想启动部分进程，可以在这里传一个列表，例如 `web,worker,cron`。
* `-t`, `--tag TAGNAME` — 给新启动的进程打上 tag。见 [[进程标签|ZH-CN-Process-Tagging]]。
* `--ports PROCESS:PORT,...` — 在启动进程时为它们分配明确的端口。例如：`--ports=web:3001,websocket:3002`。

如果要指定目标进程，请使用 `-p/--processes`。像 `procodile start app1` 这样的额外位置参数会直接报错。

以下选项只有在 supervisor 本身被启动时才会生效：

* `-f`, `--foreground` — 让 Procodile 保持在前台运行，而不是放到后台。按 `CTRL+C` 会停止 supervisor 以及所有被管理的进程。
* `--clean` — 启动前先清理 PID 目录，避免 supervisor 错把旧进程接管过来。
* `--no-respawn` — 禁用 Procodile 对所有托管进程的自动拉起。进程挂掉之后，会一直保持停止状态，直到你手动再次启动。
* `--no-supervisor` — 如果 supervisor 尚未运行，就不要启动它。
* `--no-processes` — 只启动 supervisor，不启动任何进程。
* `--stop-when-none` — 当没有进程被监控时，停止 supervisor。
* `-x`, `--proxy` — 开启代理模式。见 [[端口与代理|ZH-CN-Ports-&-Proxy]]。
* `--env-file [ENV_FILE]` — 从 env 文件加载并覆盖 supervisor 的环境变量。如果不提供文件名，就默认使用 `.env`。见 [[环境文件|ZH-CN-Environment-Files]]。

### `start` 与定时进程

定时进程不会因为 `start` 而立刻执行。执行 `start` 只会启用它们的 schedule，让它们在下次匹配到 cron 时间时运行。

如果你执行 `start -p some_scheduled_job`，这个 job 会被重新启用，但仍然不会马上执行。

## `stop` 命令

`procodile stop` 会停止正在运行的进程。默认情况下，supervisor 会继续在后台运行。

* `-p`, `--processes a,b,c` — 默认会停止所有进程类型。如果你只想停止部分进程，可以传一个列表。你既可以按进程类型停止，也可以按实例停止。例如 `web.2,worker` 会停止 `web.2` 这个实例，以及所有 `worker` 进程。
* `-s`, `--stop-supervisor` — 在所有托管进程都停掉之后，再把 supervisor 一起停掉。
* `--wait` — 等到 supervisor 真正停止之后再返回。这个选项通常和 `--stop-supervisor` 一起使用。

如果要指定目标进程，请使用 `-p/--processes`。像 `procodile stop app1` 这样的额外位置参数会直接报错。

### 停止定时进程

对于定时进程：

- `job` 表示这个定时任务本身，
- `job.3` 表示一个当前正在运行的具体实例。实例名可以通过 `procodile status` 获取。
  停止当前正在运行的定时实例，例如 `procodile stop -p job.3`，也会关闭这个定时任务后续的运行。

### `stop` 与已从 Procfile 中移除的进程

如果一个进程已经从 `Procfile` 中移除，但它还在运行，那么 `stop -p process_name` 仍然是允许的。这也是停止这种“已移除但仍在运行”的进程的标准方式。

## `restart` 命令

`procodile restart` 会重启配置中的进程，同时也会确保运行中的实例数量和当前配置一致。

默认情况下，Procodile 会发送 `TERM`，等待进程停止，然后再启动一个新的替代实例。这是默认且最安全的重启模式。其他模式则可以帮助你支持零停机部署。见 [[重启模式|ZH-CN-Restart-Modes]]。

* `-p`, `--processes a,b,c` — 默认会重启所有进程类型。如果你只想重启部分进程，可以传一个列表。你既可以按进程类型重启，也可以按实例重启。例如 `web.2,worker` 会重启 `web.2` 这个实例，以及所有 `worker` 进程。
* `-t`, `--tag TAGNAME` — 给新启动的进程打上 tag。更多说明见 [[进程标签|ZH-CN-Process-Tagging]]。

如果要指定目标进程，请使用 `-p/--processes`。像 `procodile restart app1` 这样的额外位置参数会直接报错。

### `restart` 与定时进程

定时进程的处理方式不同：

* `restart -p scheduled_job` 不会立刻执行这个 job。
* 它只会重新加载并重新启用这个 job 的 schedule。
* `restart -p scheduled_job.3` 会重启当前正在运行的实例，如果之前被禁用，也会重新开启后续调度。
* 完整的 `restart` 会整体跳过定时进程。它们不会像普通长期运行进程那样被重启。

### `restart` 与已从 Procfile 中移除的进程

`restart` 只作用于当前配置里仍然存在的进程名。

如果某个进程已经从 `Procfile` 中移除，那么 `restart -p that_process` 会失败，并提示你该进程已被移除、现在只能被停止。

在完整的 `restart` 过程中，那些“已从 Procfile 中移除但仍在运行”的进程会被跳过，并在命令输出中明确标出来。

## `status` 命令

`procodile status` 会打印 supervisor 以及所有已知进程的当前状态。

其中包括：

* 进程配置详情
* 实例状态、PID 和 respawn 次数
* 环境信息
* supervisor 信息
* 运行时问题（如果有）

`procodile status --simple` 会打印一行更简洁的摘要：

* `OK`
* `Runtime Issues`
* `Issues`
* `NotRunning`

额外的输出格式：

* `--json` — 机器可读的 JSON
* `--json-pretty` — 美化后的 JSON 输出

### `status` 与定时进程

定时进程会显示一些调度相关的字段，例如：

* `Schedule`
* `Last Started At`
* `Last Finished At`
* `Last Exit Status`
* `Last Run Duration`

它们不会显示像 quantity 或 restart mode 这类只适用于 daemon 的字段。

### `status` 与代理信息

`status` 输出中会包含 supervisor 级别的代理状态，以及进程级别的代理监听配置：

* `Proxy Enabled` — supervisor 是否是以 proxy 模式启动的
* `Proxy Listener` — 某个进程配置的代理地址和端口

### `status` 与已从 Procfile 中移除的进程

如果某个进程已经从 `Procfile` 中移除，但仍然还在运行，`status` 会明确显示这一点。

## `check_concurrency` 命令

`procodile check_concurrency` 会对比当前运行中的进程数量和配置中的 quantity，并在需要时启动或停止普通的长期运行进程。

它不会驱动定时进程。

* `--no-reload` — 检查之前不要重新加载配置。

## `log` 命令

默认情况下，`procodile log` 会显示 Procodile 主日志；如果提供了 `--process`，则会显示指定进程的日志。

* `-f` — 跟随日志，并在有新内容写入时立即打印出来。
* `-n LINES` — 显示最后 `LINES` 行。
* `-p`, `--process PROCESS` — 显示给定进程的日志，而不是主 Procodile 日志。

## `reload` 命令

`procodile reload` 会把 `Procfile` 和 options files 重新加载到正在运行的 supervisor 中。

当前行为如下：

* 命令改动会在后续的 start 和 restart 时生效
* 如果 supervisor 已经以 proxy 模式运行，进程级别的 proxy listener 改动会立即生效
* env-file 和配置中的 env 值改动，会在后续的进程 start 和 restart 时生效
* restart mode 的改动会在下一次 restart 时生效
* 定时进程相关改动会立即生效
* 修复 invalid schedule 之后，可以通过 `reload` 恢复它

如果某个进程已经从 `Procfile` 中移除，Procodile 会把它标记为 removed。只要它还在运行，就会继续出现在 status 输出中，直到它被停止。

关于环境变量优先级和 reload 行为，见 [[环境文件|ZH-CN-Environment-Files]]。

关于代理行为，见 [[端口与代理|ZH-CN-Ports-&-Proxy]]。

## `kill` 命令

`procodile kill` 是一个紧急命令。它会读取 `pids` 目录中的 PID，并向这些进程发送 `KILL`。因此，确保这个目录里只包含由 Procodile 管理的进程 PID 非常重要。

## `run` 或 `exec` 命令

`procodile run` 会在已经加载配置环境的情况下执行一次性命令。`run` 和 `exec` 是等价的。

```bash
procodile run -- bundle exec rake test
procodile exec -- bundle exec rake db:migrate
```

## `console` 命令

`procodile console` 会在应用环境已经加载好的情况下执行你配置的 `console_command`。详情见 [[配置|ZH-CN-Configuration]]。
