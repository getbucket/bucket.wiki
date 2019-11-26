## 描述

验证`package.json`文件的有效性，检查字段是否已经过时，检查依赖的包关系。

## 概要

```shell
$ bucket validate [<file>]
```

## 参数

- **file**：可选值， bucket.json 的文件路径，默认情况是执行命令路径下的`./bucket.json`（如果设定了[环境变量](http://gitlab.ztgame.com/tech/Client/Foundation/Bucket/wikis/definition/environment)`BUCKET`,那么使用环境变量的配置值）

## 选项
- **--no-check-publish**：不检查发布相关的字段，如果你不在gxpack中发布，设定该参数将不会引发因为没有配置发布相关的字段而产生的错误。
- **--no-check-lock**：不检查锁定文件是否新鲜
- **--with-dependencies**：检查所有已经安装的依赖包中的package.json文件。
- **--strict**：严格检查，视警告如同错误。

## 进程退出代码

- **64**：验证警告(warnings)视同错误，只有当**--strict**给与时并且包含警告才会返回这个错误码
- **65**：验证出现错误(errors)
- **66**：文件不可读或者文件丢失