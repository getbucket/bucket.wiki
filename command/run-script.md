## 描述

执行当前项目package.json中`scripts`区块中定义的内容。脚本执行总是从程序包的根路径执行的。

在不同的操作系统中会使用下面命令行工具：

- unix: /bin/sh
- windows: cmd.exe

如果您定义了[BUCKET_SCRIPT_SHELL](definition/environment#bucket_script_shell )环境变量，那么会使用[BUCKET_SCRIPT_SHELL](definition/environment#bucket_script_shell )中提供的脚本程序

## 概要

```shell
$ bucket run-script [<options>] [<script>] [<args>]

aliases: run
```

## 参数

- **script**：脚本执行的名字，这是一个必须的字段
- **args**：需要传递给脚本的参数，允许为一个数组。

## 选项

- **--timeout**:设定脚本执行的超时时间（秒），默认情况下会使用[BUCKET_PROCESS_TIMEOUT](definition/environment#bucket_process_timeout)定义的值(如果没有定义则为-1无限时长)，设定为 -1 可以不限制脚本执行时间。所有依赖项的脚本共享超时时间。
- **--dev**: 设定脚本执行的模式为开发者模式
- **--no-dev**：设定脚本执行的模式为非开发者模式
- **--list**：列出出所有可以用的脚本清单