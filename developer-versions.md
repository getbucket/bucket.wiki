## 版本命名规范

bucket 采用根据日期自动命名文件版本的规则，会自动从您的产品版本中提取相应版本数据：

```csharp
[AssemblyVersion("1.0")]
[AssemblyFileVersion("1.0.3120.1242")]
[AssemblyInformationalVersion("1.0-alpha1+fb2824ed")]
```

- **AssemblyVersion**: 该属性只更新主要版本，次要版本永远为0，这意味着只有主要版本发生变化时，该属性才会更新。
- **AssemblyFileVersion**：该属性更新主要版本和次要版本，Build和Revision则按照日历记录(UTC时间)，该属性可以求解发布日期，该属性参与计算:
- - **Build**: 自 2000.1.1 以来的天数 (操作系统规定该值不能超过65535)
- - **Revision**: 自午夜0点以来的秒数除以2 (操作系统规定该值不能超过65535)
- **AssemblyInformationalVersion**：该属性记录的是人类可读的版本(通常是release tag版本)，如果是快照版本使用`+{sha(7)}`来表示快照的commit sha值以便于进行追述. 该字段必须符合semver版本标准，并且可以被GameBox.Semver解析

下面是 [powershell 版本生成](https://github.com/getbucket/bucket/blob/master/build.ps1) 的示例：

```powershell
.\build.ps1 -version 0.3.0-alpha.1+abc123
```

生成一个`0.3.0-alpha.1`的版本，它的sha号是`abc123`，这也意味着该版本是通过CI每日编译或者合并编译发出的版本。

```powershell
.\build.ps1 -version 0.3.0-alpha.1
```

生成一个`0.3.0-alpha.1`的版本，意味着它是发布的preview版本

```powershell
.\build.ps1 -version 0.3.0
```
生成一个`0.3.0-stable`的版本，一般无需添加后缀(编译程序会自动添加)，通常是release tags的版本号，意味着是一个稳定版本。

