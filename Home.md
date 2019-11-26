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
