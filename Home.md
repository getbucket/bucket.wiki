# Bucket 依赖包管理系统 [![build status](http://gitlab.ztgame.com/tech/Client/Foundation/Bucket/badges/master/build.svg)](http://gitlab.ztgame.com/tech/Client/Foundation/Bucket/commits/master) [![coverage report](http://gitlab.ztgame.com/tech/Client/Foundation/Bucket/badges/master/coverage.svg)](http://gitlab.ztgame.com/tech/Client/Foundation/Bucket/commits/master)

> **Assets:** 
> - [bucket-cli-master-dev.zip](http://gitlab.ztgame.com/tech/Client/Foundation/Bucket/-/jobs/artifacts/master/download?job=publish_master) : (daily-build) 该版本为master分支的每日(合并)编译版本
> - [bucket-installer-0.3.0-dev.msi](/uploads/092184d74483ca258c0df36b3bb2fa31/bucket-installer.msi)

## 基本信息

- [Bucket Schema](definition/schema) : Bucket包文件结构定义及规则解释
- [存储库](definition/repositories) : 了解存储库的类型及其工作方式
- [配置参数](definition/global-config) : 定义了Bucket的配置参数
- [插件系统](definition/plugin) : Bucket的插件系统，能够对一些行为进行私有定制
- [环境变量](definition/environment) : 环境变量及解释
- [环境需求](definition/requirement) : 要使用bucket必须具备的环境
- [异常定义](definition/exception) : 异常定义及解释
- [全局事件](definition/event) : 全局可以使用的事件
- [特殊文件](definition/magic) : 特殊文件及其对应解析

## 命令

- [validate](command/validate) : 验证**bucket.json**文件的有效性和检查依赖的包关系。
- [install](command/install) : 安装依赖包，从**bucket.lock**文件中优先安装依赖，如果依赖找不到则使用**bucket.json**的配置。
- [update](command/update) : 获取依赖的最新版本,并更新锁定文件。
- [require](command/require): 安装指定的依赖
- [remove](command/remove) : 移除指定的安装包，并且移除对应且没有被引用的依赖包。
- [run-script](command/run-script) : 运行**scripts**区块定义的脚本内容。
- [exec](command/exec) : 运行**bin**区块定义的脚本内容。
- [global](command/global) : 在全局模式下执行操作指令。
- [clean](command/clean) : 清理缓存数据。
- [search](command/search) : 搜索指定的包。
- [plugin](command/plugin) : 列出所有安装的插件包。
- [self-update](command/self-update) : 自动更新以升级bucket程序

## 插件

- [unity installer](#) : 该插件让Bucket支持对于**unity**类型项目的安装。

## 开发者

- [版本命名规范](developer/versions)
- [RSA签名](developer/rsa)
- [分发Bucket到客户端](developer/deploy)
- [下载通知](developer/notification-url)

## 技术限制

- [运行时dll不可以放在子文件夹中](limit/runtimes-dll)

## 引用

- [为什么默认支持英文](https://stackoverflow.com/questions/3971684/c-sharp-console-font/3971750#3971750)
- [为什么不强制使用底层命令开启Console ANSI](https://www.jerriepelser.com/blog/using-ansi-color-codes-in-net-console-apps/)
- [为什么将消息输出到标准错误](appendix/why-output-to-stderr)
- [使用require安装依赖包而不是install](appendix/use-require-not-install)
- [shebang](https://www.in-ulm.de/~mascheck/various/shebang)

## 附件

- [bucket-introduction.pptx](/uploads/4769b42c389505a72541bf129c78b056/bucket-introduction.pptx)
- [bucket-feature.pptx](/uploads/e5626932d5190dc4dbbb2c5e853134f0/bucket-feature.pptx)

## 文献

- [Plugnplay.pdf](/uploads/cda6688c223b21851c7da6cf1f6f76f6/Plugnplay.pdf)
- [Fosdem2008-solver.pdf](/uploads/1de4c51602ce7d6ea042976fd86c2439/Fosdem2008-solver.pdf)
- [Optimal_Package_InstallUninstall_Manager__1_.pdf](/uploads/86cfe38f42dfa3b07e95288413cb16eb/Optimal_Package_InstallUninstall_Manager__1_.pdf)
- [What_do_package_dependencies_tell_us_about_semantic_versioning.pdf](/uploads/7a8a9f1b875f31ac60d589a72f10baec/What_do_package_dependencies_tell_us_about_semantic_versioning.pdf)