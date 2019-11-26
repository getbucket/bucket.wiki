# Bucket 依赖包管理器

## 环境需求

- [dotnet core 3.0+](https://dotnet.microsoft.com/download)
- [git 1.7.0+](https://git-scm.com/) (可选，用于源码级部署)

## 基本信息

- [Bucket Schema](bucket-schema) : Bucket包文件结构定义及规则解释
- [Repositories](repositories) : 了解存储库的类型及其工作方式
- [Config](config) : 定义了Bucket的配置参数
- [Plugin](plugin) : Bucket的插件系统，能够对一些行为进行私有定制
- [Environment](environment) : 环境变量及解释
- [Event](event) : 全局事件描述
- [Special File](special-file) : 特殊文件及其对应解析

## 命令

- [validate](command-validate) : 验证**bucket.json**文件的有效性和检查依赖的包关系。
- [install](command-install) : 安装依赖包，从**bucket.lock**文件中优先安装依赖，如果依赖找不到则使用**bucket.json**的配置。
- [update](command-update) : 获取依赖的最新版本,并更新锁定文件。
- [require](command-require): 安装指定的依赖
- [remove](command-remove) : 移除指定的安装包，并且移除对应且没有被引用的依赖包。
- [run-script](command-run-script) : 运行**scripts**区块定义的脚本内容。
- [exec](command-exec) : 运行**bin**区块定义的脚本内容。
- [global](command-global) : 在全局模式下执行操作指令。
- [clean](command-clean) : 清理缓存数据。
- [search](command-search) : 搜索指定的包。
- [plugin](command-plugin) : 列出所有安装的插件包。
- [self-update](command-self-update) : 自动更新以升级bucket程序

## 插件

- [unity installer](#) : 该插件让Bucket支持对于**unity**类型项目的安装。

## 开发者

- [版本命名规范](developer-versions)
- [RSA签名](developer-rsa)
- [分发Bucket到客户端](developer-deploy)
- [下载通知](developer-notification-url)

## 技术限制

- [运行时dll不可以放在子文件夹中](limit-runtimes-dll)

## 引用

- [为什么默认支持英文](https://stackoverflow.com/questions/3971684/c-sharp-console-font/3971750#3971750)
- [为什么不强制使用底层命令开启Console ANSI](https://www.jerriepelser.com/blog/using-ansi-color-codes-in-net-console-apps/)
- [为什么将消息输出到标准错误](appendix-why-output-to-stderr)
- [使用require安装依赖包而不是install](appendix-use-require-not-install)
- [shebang](https://www.in-ulm.de/~mascheck/various/shebang)

## 文献

- [Plugnplay.pdf](#)
- [Fosdem2008-solver.pdf](#)
- [Optimal_Package_InstallUninstall_Manager__1_.pdf](#)
- [What_do_package_dependencies_tell_us_about_semantic_versioning.pdf](#)