# 运行时问题

Procodile 会跟踪重要的运行时问题，并在问题解决之前持续把它们显示出来。

这些问题会在 CLI 命令执行完成后显示在终端里，这样你就能第一时间看到有哪些问题需要处理，并尽快修复。

它们也会显示在 `procodile status` 的输出中。

当前 Crystal 实现中，运行时问题严格定义为以下四种类型：

* `ProcessFailedPermanently`
* `ScheduledRunFailed`
* `InvalidSchedule`
* `ScheduledRunSkippedRepeatedly`

在实际使用中，更多具体的问题会被归类到这四种类型下面，包括：

* 普通进程启动失败
* 普通进程反复失败，已经不再自动 respawn
* 在自动 respawn 被禁用的情况下，普通进程停止了
* 定时进程启动失败
* 定时进程以非零退出码结束
* 定时进程的 cron 表达式无效
* 因为上一次运行还没结束，定时进程连续多次跳过运行
* `--env-file` 缺失、env 文件格式无效，或者 env key 重复，导致进程启动失败
* 如果普通进程虽然成功退出，但并不像一个 daemon 那样长期运行，Procodile 还会附带一个提示，说明它可能并不适合作为长期运行的 Procfile 进程

## 哪些不属于运行时问题

如果一个进程已经从 `Procfile` 中移除，但它仍然还在运行，这不属于运行时问题。Procodile 会把它作为 supervisor message 或状态信息来报告。

## 运行时问题如何清除

运行时问题在对应的问题被解决后，会自动清除。

常见的清除方式包括：

* 一个失败的普通进程重新成功启动
* 一个定时进程之后某次运行成功完成
* invalid schedule 被修复后，再执行 `reload` 或 `restart -p job`
* 一个持续被跳过的定时任务，后来终于获得了一次正常执行窗口

通常情况下，运行时问题不会阻止 supervisor 启动，也不会阻止它继续运行。

问题修复之后，大多数情况下你只需要重启受影响的 app；像 invalid schedule 这类情况，也可以通过 `reload` 恢复。

例如，如果 `--env-file` 最终解析到的是 `.env`，但你的应用根目录里并不存在 `.env` 文件，那么执行下面这个命令时就会产生一个运行时问题：

```bash
$ bin/procodile start --proxy --env-file
Started Procodile supervisor with PID 1488823
Active issues:
 - Process 'app1' failed to start: The file .env could not be found. Fix it, then run `procodile restart -p app1`.
```

这时你只需要创建好 `.env`，再执行 `procodile restart -p app1` 即可修复。你不需要再次传入 `--proxy` 或 `--env-file`，因为这个运行时问题并没有阻止 supervisor 以这些启动参数成功启动。

# 错误

有些失败不会被当成运行时问题跟踪。相反，Procodile 会立刻抛出错误，当前命令也会立即失败。和运行时问题不同，这类直接错误会马上终止当前命令。

一般来说，这发生在 Procodile 已经无法安全继续的情况下，例如：

* `Procfile` 缺失或为空
* 进程名非法或重复
* options file 引用了一个未知进程
* CLI 用法错误，或者命令和选项的组合不合法
* 某个命令要求 supervisor 正在运行，但实际并没有运行
* 命令试图启动或重启一个在当前配置中已经不存在的进程
* 命令试图停止一个根本没有匹配运行实例的进程
* 启动 supervisor 时，PID 目录不干净
* 在后台启动 supervisor 时，daemonize 失败
* 进程的即时启动准备失败，例如端口无法分配，或者 `network_protocol` 无效
* control server 断开连接，或者显式返回了错误

典型的直接错误消息包括：

* Procfile not found at ...
* Unknown process `app1`. A typo?
* Process `app1` has been removed from the Procfile and cannot be started or restarted. Run `procodile stop -p app1` to stop it.
* Procodile supervisor isn't running
* Control server disconnected. Check procodile.log for details.
