## 索引

- [概念](#概念)
- - [包(package)](#包package)
- - [存储库(repository)](#存储库repository)
- [禁用gxpack.org](#禁用gxpackorg)
- [使用私有化的服务器](#使用私有化的服务器)

## 概念

在了解存储库之前我们需要了解一些Bucket内置的一些基本概念，及其术语定义。

### 包(package)

Bucket是一个依赖包管理器，包的本质是一些包含某些内容的目录，它可能是c#动态链接库，也可能是源代码，或者是其他任何东西。一般情况下，一个包会包含：包名称，包版本以及包描述，包名称和包版本用于标识软件包。

在Bucket内部执行的过程中，它会将包的每一个版本都视作一个单独的软件包，尽管在使用的时候您可能无法察觉到它们，但是当您更改包版本时，理解这一概念非常重要。

除了包名称和包版本，还有一些有用的元数据，例如：与安装最为相关的数据是：安装源定义(installation source)，它描述了从何处获取软件包内容, 指向哪些包的内容，安装源定义有两个配置参数：**dist**和**source**。

**Dist** : 描述的包内容是包的发布版本。通常是发行版本，或是稳定版本。

**Source** : 通常用于开发，所以source指向的内容会是源代码存储库，例如：git。当您要修改下载的软件包时，可以通过source来获取。

### 存储库(repository)

存储库是包的源，它列出了包和其对应的版本，Bucket将会从您所定义的所有存储库中查找包。

在默认情况下，只有[gxpack.org](https://gxpack.org)存储库被注册到Bucket，如果你希望添加更多的存储库，您可以通过`bucket.json`中的**repositories**字段来添加它们。

存储库只会在根节点的包中生效，这意味着依赖包中配置的存储库将不会被载入到bucket。

存储库有效的类型有：

- bucket
- vcs (github, gitlab, git)
- package

#### bucket

这是bucket使用的主要存储库，默认的gxpack服务器遵循了这一协议，以gxpack为例，协议具体内容如下：

服务器根节点下的`packages.json`文件为服务器根目录

- https://gxpack.org/packages.json

```json
{
    "notify-batch": "http://gxpack.org/downloads/",
    "providers-url": "/p/%package%$%hash%.json",
    "search": "/search.json?q=%query%&type=%type%",
    "provider-includes": {
        "p/provider-latest$%hash%.json": {
            "sha256": "da9f9dc68c35e22e6c62b3bbba5877262ee1928ecc5709f10f6052fd051b77cf"
        }
    }
}
```

###### notify-batch

`notify-batch`字段允许您指定每次用户安装软件包时都会调用的URL。URL可以是绝对路径（将使用与存储库相同的域）或完全限定的URL，这在统计数据时非常有用。

```json
{
    "notify-batch": "http://gxpack.org/downloads/"
}
```

以下请求将会以`POST`的方式提交到notify-batch指向的地址：

```json
{
    "downloads": [
        {"name": "foo/bar", "version": "1.2.0.0"}
    ]
}
```

###### search

`search`字段允许您对存储库进行搜索，允许使用**%query%**占位符和**%type%**来替换搜索的关键字以及包的类型(type)。

```json
{
    "search": "/search.json?q=%query%&type=%type%",
}
```

可以是相对地址，或者是一个绝对地址，搜索的结果应该返回如下：

```json
{
    "results": [{
        "name": "foobar",
        "description": "This is decription.",
        "virtual": false
    }],
    "total": 1,
    "next": "https://example.org/search.json?q=foo&page=2"
}
```

`virtual` : 表示是否是虚拟的包，虚拟的包不会显示在搜索结果内

`total`：表示了搜索到的总数量

`next` : 为一个绝对地址，指向了下一页搜索结果(如果服务器存在分页的话)

###### provider-includes 和 providers-url

`provider-includes`字段允许您列出一组文件，这些文件列出了此存储库提供的软件包名称。在这种情况下，哈希应为文件的**sha256**, 允许使用占位符**%hash%**，来替代哈希值。

`providers-url`描述提供的文件是在服务器哪个位置上。这是从存储库根目录开始的绝对路径。它必须包含占位符 **%package%**和**%hash%**。

```json
{
    "providers-url": "/p/%package%$%hash%.json",
    "provider-includes": {
        "p/provider-latest$%hash%.json": {
            "sha256": "da9f9dc68c35e22e6c62b3bbba5877262ee1928ecc5709f10f6052fd051b77cf"
        }
    }
}
```

bucket 通过上述`provider-includes`的配置信息得到此存储库提供的软件包名称：

- https://gxpack.org/p/provider-latest$da9f9dc68c35e22e6c62b3bbba5877262ee1928ecc5709f10f6052fd051b77cf.json

```json
{
    "providers": {
        "test/foo": {
            "sha256": "7626eab51a20c7f20306fe62b992fa2cfc796fa81ca96c54c7bbe1ec735d0fc7"
        },
        "test/bar": {
            "sha256": "e61ab30828afe4449915b2229958f75f18689f6ea3378c21573ce6e091a8e037"
        }
    }
}
```

> 这些占位符是可选的，自定义的存储库可能不需要

然后bucket通过`providers-url`和上述加载的信息来得到某个包的详细信息：

- https://gxpack.org/p/test/foo$7626eab51a20c7f20306fe62b992fa2cfc796fa81ca96c54c7bbe1ec735d0fc7.json

```json
{
    "packages": {
        "test/foo": {
            "1.0.0": {
                "uid": 25,
                "name": "test/foo",
                "description": "This is the test project with the bucket.",
                "keywords": ["foo", "test"],
                "homepage": "http://docs.ztgame.com/test-foo",
                "version": "1.0.0",
                "version_normalized": "1.0.0.0",
                "license": ["MIT"],
                "authors": [{
                    "name": "Meng han Yu",
                    "email": "menghanyu1994@gmail.com"
                }],
                "source": {
                    "type": "git",
                    "url": "http://gitlab.ztgame.com/candycat/foo",
                    "reference": "7ed16cfeb8c180108e62be0f54571b802317cee0"
                },
                "dist": null,
                "type": "library",
                "release-date": "2019-09-05T04:02:19+00:00",
                "suggest": {
                    "test/gui": "Required to use the %target% to get the gui support."
                }
            }
        }
    }
}
```

###### uid

uid字段标识了包的唯一标识符，这个值应该由服务器生成。


> 您的私有服务器只要遵循了上述协议，那么就可以和bucket进行适配。


#### vcs


vcs 表示版本控制系统，这通常包括：git，svn等，bucket支持从这些存储库中安装包。

**从vcs库中加载包**

您可以从vcs存储库中加载没有注册到gxpack.org中的包，这些包可能是您自行分支的包，例如您为项目使用某个库，并且决定更改该库中的某些内容，则将希望您的项目使用已修补的版本。

```json
{
    "repositories": [
        {
            "type": "vcs",
            "url": "https://github.com/bar/baz"
        }
    ]
}
```

**建立私有存储库**

使用完全相同的方案，您也可以将其视作为私有存储库，而您只需为您的git设定ssh秘钥：

```json
{
    "repositories": [
        {
            "type": "vcs",
            "url": "git@github.com:bar/baz.git"
        }
    ]
}
```

请注意，除非您确实打算从长期来看要分支项目，并且完全分离原始包，否则不要重命名该包。由于自定义存储库的优先级高于gxpack，因此bucket会正确选择您的软件包而不是原始软件包。

**git的替代品**

Git并不是VCS存储库支持的唯一版本控制系统，在未来我们将会支持多种不同的存储库。

- git
- svn (尚未支持)

bucket会根据url自动识别使用的类型，但您可以手动指定，下面是有效值：

- git
- github
- gitlab
- vcs

如果您需要bucket自动识别url，那么您必须将type设定为vcs

#### packages

类型`packages`，用于直接来包含所依赖的包，这通常在测试模式下会非常有用：

```json
{
    "repositories": [
        {
            "type": "package",
            "name": "foo/bar",
            "version": "3.1.7",
            "dist": {
                "url": "https://foo.com/bar/baz-3.1.7.zip",
                "type": "zip"
            },
            "source": {
                "url": "http://foo.com/svn/",
                "type": "svn",
                "reference": "tags/baz_3_1_7/distribution/"
            }
        }
    ]
}
```

## 禁用gxpack.org

bucket 允许您通过下面配置来禁用默认的存储库：

```json
{
    "repositories": [
        {
            "gxpack.org": false,
        }
    ]
}
```

除此之外，如果您为您的存储库设定了`name`那么你也可以通过同样的方式来禁止：

```json
{
    "repositories": [
        {
            "name": "bar/baz",
            "type": "vcs",
            "url": "git@github.com:bar/baz.git"
        },
        {
            "bar/baz": false
        }
    ]
}
```

## 使用私有化的服务器

如果您的服务器遵循了[bucket存储库协议](#bucket)，那么您可以通过根节点的`bucket.json`(或是全局的)进行下面配置来替换，并使用私有化服务器：

```json
{
    "repositories": [
        { "type": "bucket", "url": "https://repo.privatization.com/" },
        { "gxpack.org": false }
    ],
    "require": {
        "privatization/foo": "^1.2",
        "privatization/bar": "^2.0"
    }
}
```