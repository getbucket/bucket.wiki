## 描述

移除指定的安装包，并且移除对应且没有被引用的依赖包。

## 概要

```shell
$ bucket remove [<vendor>/]<package-name>

aliases: uninstall
```

## 参数

- **packages**：表示需要被移除的包，可以使用`*`通配符通配

## 选项

- **--dev**: 从require-dev区块移除依赖包。
- **--no-progress**：不显示进度条。
- **--no-update**：仅从bucket.json中移除而不更新文件。
- **--no-scripts**：移除完成后不执行packge.json中定义的脚本。
- **--update-no-dev**: 运行更新模式以**--np-dev**模式进行。
- **--no-update-with-dependencies**: 对依赖项目的改动不进行更新。