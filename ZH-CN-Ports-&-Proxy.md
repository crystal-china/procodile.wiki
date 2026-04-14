Procodile 可以为你的进程分配端口。启用之后，Procodile 会在进程启动时为它设置一个 `PORT` 环境变量。你也可以在启动进程时使用 `--ports` 为它们指定固定端口。默认情况下，不会自动分配端口（除非启用了代理，见下文）。

端口分配同时支持 `tcp` 和 `udp`，通过 `network_protocol` 进程选项控制。这只影响 Procodile 在分配端口前如何检查某个端口是否可用。

如果要显式指定端口，可以在执行 `procodile start` 时传入 `PROCESS:PORT` 形式的 `--ports` 参数。例如：`--ports=web:3001,websocket:3002`。每一项都必须显式包含端口号。

## 代理

Procodile 内置了一个仅供开发环境使用的代理，可以把流量转发到你的进程实例上（和你在生产环境里可能会做的事情类似）。这个代理只适合开发环境，不适合承载生产流量——生产环境应使用 nginx 或 HAProxy 之类的工具。

当你为某个进程启用代理后，Procodile 会在你指定的 TCP 端口上监听，并把这个端口收到的数据转发给该进程实例实际监听的端口。

Procodile 内置代理只支持 TCP，不代理 UDP 流量。

Procodile 会通过 `PORT` 环境变量把实际监听端口提供给你的进程。

### 为什么要这样做？

很多应用默认都监听同一个端口。在开发环境中，如果你想同时运行多个应用，这会很烦，因为你往往需要先停掉一个才能启动另一个。使用代理之后，你可以在配置里（例如 `Procfile.local`）选择自己想对外使用的端口，再让系统自动给实际运行中的进程分配内部端口。

### 怎么配置？

要启用代理，你需要在启动 supervisor 时加上 `--proxy`（短选项是 `-x`），并在 [[配置|ZH-CN-Configuration]] 中为进程设置 `proxy_port`。完成之后，先把现有内容停掉，再重新启动——这时你应该就能看到代理已经在新的端口上监听了。如果 proxy 模式已经开启，后续再修改进程级别的 proxy 设置时，可以通过 `procodile reload` 让它们生效。

```bash
$ procodile stop --stop-supervisor
$ procodile start --proxy
```

你也可以通过 `procodile status` 查看更多相关信息。
