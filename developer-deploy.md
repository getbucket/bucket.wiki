## 由 getbucket.gxpack.org 构建(公网)

webhook触发地址：`https://getbucket.gxpack.org/webhook`，引发构建。

## 将 Bucket 编译的版本提交到 getbucket.gxpack.org (内部网络)

> 已弃用

以 `POST` 的形式上传文件至：https://getbucket.gxpack.org/upload/{channel}/{version}

- **source**: 为发布的频道，有效值为：`stable`, `preview`, `dev`
- **version**：为[文件版本(AssemblyFileVersion)](developer/versions) , 该值由CI自动生成

**表单字段**

| 字段 | 描述 |
| ------ | ---- |
| files[] | 上传的文件 |

**必须携带的Header头**

| Header | 描述 |
| ------ | ---- |
| X-Bucket-Commit-Sha | 编译当前版本提交的sha |
| X-Bucket-Pretty-Version | 当前版本的漂亮版本号（产品版本） |
| X-Bucket-Min-Dotnet-Core | 当前版本最低的 dotnet core 版本要求 |
| Content-Type | 固定值 multipart/form-data |
| Authorization | 授权，取决于服务器是否使用，部分服务器绑定CI发布机器ip |

> 完成上传后，需要由开发者(客户端)使用[self-update](command/self-update)对bucket进行更新

默认情况下，CI应该自动将主干版本编译并发布到dev频道，触发通过merge或者daily build

## 关于稳定性(stability)对应频道(channel)

| 稳定性 | 频道 |
| ------ | ---- |
| stable | stable |
| RC | preview |
| patch | preview |
| beta | preview |
| alpha | preview |
| dev(分支版本) | dev |

## 合法的产品版本示例

- 0.2.0-alpha.1+abc1234
- 1.2.0+abc1234
- 1.6.0-beta+abc1234

如无特殊情况所有版本必须携带`+sha(7)`来标记编译的提交号(commit sha)

## master-dev

对于主干的每日编译(或是主干合并编译)我们使用特殊版本`master-dev`来表示，bucket会自动将版本置为0版本。这时它的版本依赖将会低于其他所有更加稳定的版本。