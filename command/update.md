## 描述

获取依赖的最新版本，并且更新 package.lock 文件。 可以指定包进行更新，或者使用通配符来通配一组包进行更新。

## 概要

```shell
$ bucket update [<package-name>] [<package-name...n>]
$ bucket update [<vendor>/*]

aliases: u, upgrade
```

## 参数

- **packages**：指定包进行更新，如果没有指定那么更新全部包，允许使用*号进行通配。

## 选项

- **--prefer-source**：强制安装使用源码的方式进行安装
- **--prefer-dist**：强制安装以偏爱发行版本的方式进行安装
- **--no-dev**：安装的时候排除`require-dev`中的包
- **--dry-run**:演示(模拟)一个包安装的过程，并不会对项目进行任何修改。这对于调试时非常有用。
- **--no-scripts**：安装完成后不执行packge.json中定义的脚本。
- **--no-progress**：取消下载的进度条显示
- **--no-suggest**：取消建议包显示
- **--ignore-platform-reqs**：忽略平台包的约束检查，例如：bucket api 的版本。
- **--lock**：更新锁定文件的content hash，以取消过时的锁文件警告。
- **--with-dependencies**：将指定更新包的依赖项加入更新列表（排除在root包中定义的依赖项）。
- **--with-all-dependencies**：将指定更新包的依赖项全部加入到更新列表，哪怕指定包的依赖项在root包中也进行了定义。
- **--prefer-stable**：是否偏爱稳定性版本
- **--prefer-lowest**：是否偏爱更低的版本
- **--root-requires**：是否只处理在root中定义的包。