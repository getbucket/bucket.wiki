## 描述

**require** 命令将会安装新的包到当前目录的 **bucket.json** 文件中。如果不存在文件，则将动态创建。

如果您未指定包，则 bucket 将提示您搜索包，并且给定结果，提供要求的匹配列表。

## 概要

```shell
$ bucket require [<package-name>] [version] [<package-name...n>]
$ bucket require [<package-name@version>]
```

## 参数

- **packages**：安装指定的包，允许使用`@`或者`:`区分版本。

## 选项

- **--prefer-source**：强制安装使用源码的方式进行安装
- **--prefer-dist**：强制安装以偏爱发行版本的方式进行安装
- **--dry-run**:演示(模拟)一个包安装的过程，并不会对项目进行任何修改。这对于调试时非常有用。
- **--no-scripts**：安装完成后不执行packge.json中定义的脚本。
- **--no-progress**：取消下载的进度条显示
- **--no-suggest**：取消建议包显示
- **--ignore-platform-reqs**：忽略平台包的约束检查，例如：bucket api 的版本。
- **--update-with-dependencies**：将指定更新包的依赖项加入更新列表（排除在root包中定义的依赖项）。
- **--update-with-all-dependencies**：将指定更新包的依赖项全部加入到更新列表，哪怕指定包的依赖项在root包中也进行了定义。
- **--prefer-stable**：是否偏爱稳定性版本
- **--prefer-lowest**：是否偏爱更低的版本
- **--dev**：将新添加的包加入到`require-dev`中。
- **--no-update**：仅仅更新**bucket.json**，而不进行文件的更新
- **--update-no-dev**: 运行以来安装时使用`--no-dev`选项
- **--sort-packages**：在安装包的同时，对`require`或者`require-dev`进行排序