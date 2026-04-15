欢迎来到 Procodile Wiki。

Procodile 是一个基于 `Procfile` 的 **进程管理器** ，适合管理长期运行的应用。
- 它既可以在前台运行，也可以在后台运行；
- 可以启动、停止、重启和监控多个进程；
- 可以管理日志和 PID 文件；
- 可以自动拉起失败的进程；
- 支持端口分配和代理配置；

除了上面这些功能，这份文档也会介绍当前 Crystal 实现新增的功能，包括：定时进程、运行时问题、改进后的 reload 语义、环境文件（`.env`）支持、以及当前 CLI 命令的具体行为。

当前实现还修复了原始 Ruby 版本中的很多问题，对各种边界情况的处理也更仔细，因此整体上更稳健。

如果你是第一次使用 Procodile，建议先从 [[快速开始|ZH-CN-Getting-Started]] 开始。

## 核心指南

* [[快速开始|ZH-CN-Getting-Started]]
* [[配置|ZH-CN-Configuration]]
* [[CLI 参考|ZH-CN-CLI-Reference]]
* [[定时进程|ZH-CN-Scheduled-Processes]]
* [[运行时问题与错误|ZH-CN-Runtime-Issues-And-Errors]]
* [[环境文件|ZH-CN-Environment-Files]]
* [[部署|ZH-CN-Deployments]]
* [[常见问题|ZH-CN-Questions]]

## 其他页面

* [[重启模式|ZH-CN-Restart-Modes]]
* [[PID 文件管理|ZH-CN-PID-Files]]
* [[端口与代理|ZH-CN-Ports-&-Proxy]]
* [[进程标签|ZH-CN-Process-Tagging]]
