# 环境文件

Procodile 在启动 supervisor 时可以加载 env 文件：

```bash
procodile start --env-file
procodile start --env-file .env.production
```

如果没有提供文件名，Procodile 默认使用 `.env`。

## 路径解析

相对路径会以 application root 为基准来解析。

例如：

```bash
procodile start -r /srv/myapp --env-file
```

Procodile 实际读取的是：

```text
/srv/myapp/.env
```

## 优先级

环境变量的应用顺序如下，优先级从低到高：

1. `Procfile.options` 中的全局 `env`
2. `Procfile.local` 中的全局 `env`
3. 通过 `--env-file` 加载的 env 文件
4. `Procfile.options` 中 `processes.<process_name>.env`
5. `Procfile.local` 中 `processes.<process_name>.env`

实际效果是：

* env 文件会覆盖全局环境变量
* 按进程定义的环境变量会覆盖 env 文件
* `PROC_NAME`、`PID_FILE`、`APP_ROOT` 和 `PORT` 由 Procodile 管理，不能被用户自定义的值覆盖

## 变量名

环境变量名按大小写不敏感的方式处理，因此在统一转成大写后必须保持唯一。

例如：

```dotenv
foo=foo
Foo=foo
```

这会产生类似下面这样的 runtime issue：

```text
Duplicate key FOO found in .env
```

## 变量展开

同一个 env 文件中，后面定义的变量可以引用前面定义的变量。

例如：

```dotenv
ENV1=foo
ENV2=${ENV1}
```

这是合法的，`ENV2` 最终会解析为 `foo`。

## `LUCKY_ENV`

env 文件是通过 Crystal shard [lucky_env](https://github.com/luckyframework/lucky_env) 来加载的，因此也支持 `LUCKY_ENV`。

如果设置了 `LUCKY_ENV`，LuckyEnv 会优先查找对应环境专用的文件：

* `LUCKY_ENV=development` → `.env.development`
* `LUCKY_ENV=test` → `.env.test`
* `LUCKY_ENV=production` → `.env.production`

如果没有找到匹配文件，或者没有设置 `LUCKY_ENV`，就会回退到 `.env`。

## Reload 与 Restart

修改 env 文件不会直接更新已经在运行的进程环境。

新的 env 值会在进程下一次启动或重启时生效。

例如，如果你修改了 `.env`，然后执行：

```bash
procodile restart -p app1
```

那么 `app1` 会读取更新后的 env 文件，而 `app2` 仍然会继续使用旧环境，直到它之后被重新启动或重启。

同样，`procodile reload` 会重新加载 Procodile 配置，但它不会为了让 env 文件改动生效而重启正在运行的进程。

对于 options files 中配置的 env 也是一样：`reload` 会立刻更新 Procodile 内存中的配置，但已运行中的进程仍然会继续使用旧环境，直到它们被重新启动或重启。

## 示例

假设有如下配置：

```yaml
# Procfile.options
env:
  APP_MODE: production
  LOG_LEVEL: info

processes:
  web:
    env:
      LOG_LEVEL: debug
```

以及：

```dotenv
# .env
APP_MODE=staging
API_HOST=api.internal
```

那么最终结果是：

* `APP_MODE` 会变成 `staging`
* `API_HOST` 来自 env 文件
* 全局的 `LOG_LEVEL` 仍然是 `info`
* 对 `web` 来说，`LOG_LEVEL` 仍然是 `debug`

这就是预期中的优先级：

```text
process env > env file > global env
```
