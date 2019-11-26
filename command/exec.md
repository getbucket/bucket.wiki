## 描述

执行提供的的二进制文件或脚本，使用`exec`将确保在程序运行之前将Bucket [bin-dir](http://gitlab.ztgame.com/tech/Client/Foundation/Bucket/wikis/definition/global-config#bin-dir)存入PATH环境变量。

## 概要

```shell
$ bucket exec <binary> <[args]>
```

## 参数

- **binary**：要执行的二进制文件，脚本。
- **args**：传递给二进制文件，脚本的参数。

## 选项

- **--list (-l)**: 列出所有可用的执行文件(脚本)名称