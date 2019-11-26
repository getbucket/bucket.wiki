## 描述

安装指定的程序包，以及该程序包的依赖项到`vendor`目录下。

如果程序包具备 **bucket.lock** 文件，则根据 **bucket.lock** 文件优先安装依赖项，否则选择 **bucket.json** 文件的配置。

如果依赖项目版本发生依赖范围冲突，则会在标准输出输出一个错误消息，并且进程退出代码为：2。

## 概要

```shell
$ bucket install

aliases: i
```

## 选项

- **--prefer-source**：强制安装使用源码的方式进行安装
- **--prefer-dist**：强制安装以偏爱发行版本的方式进行安装
- **--no-dev**：安装的时候排除`require-dev`中的包
- **--dry-run**:演示(模拟)一个包安装的过程，并不会对项目进行任何修改。这对于调试时非常有用。
- **--no-scripts**：安装完成后不执行packge.json中定义的脚本。
- **--no-progress**：取消下载的进度条显示
- **--no-suggest**：取消建议包显示
- **--ignore-platform-reqs**：忽略平台包的约束检查，例如：bucket api 的版本。