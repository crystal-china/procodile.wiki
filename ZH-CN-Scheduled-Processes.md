# 定时进程

除了普通的长期运行进程，Procodile 也支持定时进程。

定时进程适合那些按计划周期性执行、而不是需要持续常驻运行的任务。

## 定义定时进程

你可以通过两种方式定义定时进程。

### 在 `Procfile` 中定义

使用 `__AT__` 连接进程名和 cron 表达式：

```yaml
"cleanup__AT__*/10 * * * * *": bundle exec rake cleanup
```

规则如下：

* `__AT__` 中的 `AT` 必须大写，左右两边都必须恰好有两个下划线。
* cron 表达式使用传统的五字段 crontab 格式，并额外支持在最前面增加第六个可选字段 `second`。
  * second（可选）
  * minute
  * hour
  * day
  * month
  * weekday

### 在 Options Files 中定义

```yaml
processes:
  cleanup:
    at: "*/10 * * * * *"
```

这和上面的 `Procfile` 示例是等价的。

如果 `Procfile` 和 options files 同时为同一个进程定义了 schedule，则以 options files 中的定义为准。

在这种情况下，通常建议给进程名加上 `cron_` 前缀，例如 `cron_cleanup`。
这样更容易一眼看出这是一个定时任务，而不是普通的长期运行服务。

## 运行时行为

定时进程和普通 daemon 风格进程的行为不同。

### 它不会一直保持运行

每次触发时，Procodile 都会创建一个进程，等待它结束，记录结果，然后移除这个实例。

### 它不会在 `start` 时立刻运行

`procodile start` 只会启用这个 schedule，不会立刻执行这个 job。

### 它不会在 `restart` 时立刻运行

`procodile restart -p job` 会重新加载并重新启用该 schedule，但不会立刻执行这个 job。

### `reload` 会立即应用 schedule 改动

如果你修改了 schedule，然后执行：

```bash
procodile reload
```

新的 schedule 会立即开始生效。

## 增加随机延迟

Procodile 也支持在 options files 里为定时进程配置 `random_delay`。这个值的单位是秒，并且只会向后延迟执行。

例如：

```yaml
processes:
  cleanup:
    at: "*/10 * * * * *"
    random_delay: 600
```

它大致等价于在真正执行命令前，先做一次类似 `sleep $((RANDOM % 600))` 的随机等待。

如果你想手动实现，最简单的做法是自己包一层命令。

例如：

```yaml
"cleanup__AT__*/10 * * * * *": bash -lc 'sleep $((RANDOM % 600)); exec bundle exec rake cleanup'
```

这样不会改变 schedule 本身，只会把真正执行工作的时间随机延后若干秒。

这种写法依赖 `bash`，因为 `$RANDOM` 是 Bash 提供的特性。

## 重叠运行行为

Procodile 不允许同一个定时进程的运行相互重叠。

如果上一次运行还没结束，而下一次调度时间已经到了：

* 新的一次运行会被跳过
* 当前正在运行的这一轮会继续执行

如果这种情况连续发生多次，Procodile 会产生一个 runtime issue，让它在 CLI 输出和 status 中可见。

## 停止定时进程

对于定时进程:

- `job` 表示这个定时任务自身，
- `job.3` 表示一个当前正在运行的具体实例。`stop -p job` 会关闭后续调度，不管当前这一轮是否正在运行，都不会额外去停止它。

停止定时任务自身仅会关闭后续调度

```bash
procodile stop -p job
```

停止正在运行的定时实例，也会同时关闭这个 job 后续的调度。

```bash
procodile stop -p job.3
```

## 重启定时进程

```bash
procodile restart -p cleanup
```

这会重新加载 schedule 并重新启用它，但不会强制立刻执行一次。

如果你只想重启当前正在运行的某个定时实例，可以显式指定那个实例：

```bash
procodile restart -p cleanup.3
```

这会重启当前这个正在运行的实例，如果调度之前被禁用，也会重新开启后续调度。

## Status 输出

定时进程会显示一些和调度相关的状态字段：

* `Schedule`
* `Last Started At`
* `Last Finished At`
* `Last Exit Status`
* `Last Run Duration`
* `Random Delay`（如果配置了，会显示最大延迟）

它们不会显示像 quantity 或 restart mode 这类只适用于 daemon 的字段。

## Invalid Schedule 错误

如果 cron 表达式无效，Procodile 会记录一个 runtime issue，并说明它期待的格式。

例如：

```text
Scheduled process 'cleanup' has invalid cron schedule '...'
```

修好 schedule 之后，可以执行下面任意一个命令来恢复：

```bash
procodile reload
```

或者：

```bash
procodile restart -p cleanup
```
