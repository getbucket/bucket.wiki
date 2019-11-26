> **Assets:** 
> - [bucket-schema.json](http://gitlab.ztgame.com/tech/Client/Foundation/Bucket/blob/master/src/Bucket/Assets/Schema/bucket-schema.json) : 完整的验证文件

## 索引

- [最简示例](#最简示例)
- [必须的字段](#必须的字段)
- - [name](#name)
- - [version](#version)
- [包链接](#包链接)
- - [require](#require)
- - [require-dev (root only)](#require-devroot-only)
- - [replace](#replace)
- - [provide](#provide)
- - [conflict](#conflict)
- [基础字段](#基础字段)
- - [type](#type)
- - [release-date](#release-date)
- - [keywords](#keywords)
- - [homepage](#homepage)
- - [description](#description)
- - [license](#license)
- - [authors](#authors)
- - [support](#support)
- - [suggest](#suggest)
- - [archive](#archive)
- - [extra](#extra)
- - [bin](#bin)
- - [scripts (root only)](#scriptsroot-only)
- - [deprecated](#deprecated)
- - [minimum-stability (root only)](#minimum-stabilityroot-only)
- - [prefer-stable (root only)](#prefer-stableroot-only)
- - [platform (root only)](#platform-root-only)
- [特殊字段](#特殊字段)
- - [config (root only)](#configroot-only)
- - [repositories (root only)](#repositoriesroot-only)
- [保留字段](#保留字段)
- - [dist](#dist)
- - [source](#source)
- - [version_normalized](#version_normalized)
- - [installation_source](#installation_source)
- [完整的示例](#完整的示例)

## 最简示例

Bucket的包管理配置文件，需要命名为: `bucket.json`，并放置在项目根目录内。

```json
{
	"name": "foo",
	"version": "1.0.0",
}
```

## 必须的字段

#### name

包的名字，包名需要在全局唯一, 包名不区分大小写，格式为：`供应商/包名`。

包名的最大长度为128个字符.

使用`/`可以区分供应商(provider)：

- provider-1/package-1
- provider-1/package-2

同一个供应商的包将会被优先安装到一起。

供应商名只允许为：字母开头(`a-z`)，之后可以追随`a-z0-9_-`，并通过`/`区分包名。  
包名允许的格式为：字母开头(`a-z`)，之后可以追随`a-z0-9_-.`。

**保留包名**

您不能将包名命名为保留包名，因为这些保留包名在内部被使用。

- bucket-plugin-api
- bucket
- bin
- nothing
- lock
- mirror
- dummy
- \_\_root\_\_ (不可发布，但可用于根包)

**示例：**

```json
{
  "name" : "foo"
}
```

---

#### version

包的版本，必须遵循的格式为 `x.x.x`后者`vX.Y.Z`以及衔接一个可选的后缀`-dev`,`-patch(-p)`,`-alpha(-a)`,`-beta(-b)`,`-RC`。

**-patch**, **-alpha**, **-beta**和**-RC**后缀之后也可以后跟一个数字。

下面列举除了一些常见的格式：

- 1.0.0
- 1.0.2
- 1.1.0
- 0.2.5
- 1.0.0-dev
- 1.0.0-alpha3
- 1.0.0-beta2
- 1.0.0-RC5
- v2.0.4-p1

> 关于更多版本相关知识请了解：http://docs.ztgame.com/gamebox-semver/

**示例：**

```json
{
  "version" : "1.0.0"
}
```

---

## 包链接

包链接(Link)对象通过通过版本约束(IConstraint)将包名称映射到包的版本。所有链接字段都是可选字段，并且都支持下面的约束关系。

例如：
```json
{
 "require":{
    "foo" : "1.0.*"
  }
}
```

它们支持下面格式的设定：

- 有效运算符为：=，>，> =，<或<=。
- 通过`||`来描述多个条件，他们的关系是`或`关系，如果是`与`关系则只需要一个空格
- `~1.2.3`对应的格式为`>=1.2.3 <1.3.0`
- `~1.2`对应的格式为`>=1.2.0 <1.3.0`
- `~1`对应的格式为`>=1.0.0 <2.0.0`
- `^1.2.3`对应的格式为`>=1.2.3 <2.0.0`

> 更多详情，请了解：[http://docs.ztgame.com/gamebox-semver/v0/semantic-version.html](http://docs.ztgame.com/gamebox-semver/v0/semantic-version.html)

```json
{
 "require":{
    "foo":">=1.2.3 <1.3.0 || =1.3.2"
  }
}
```

```json
{
 "require":{
    "foo":"^1.2"
  }
}
```

**require**和**require-dev**支持附加一个精确的引用(reference)来指定更新的版本,通过`#<ref>`来精确确定一个版本，只有当包是开发者版本并且是根节点包时这个功能才会生效。

```json
{
 "require":{
    "foo":"dev-master#abc123"
  }
}
```

> 此功能有严格的技术限制，因为它仍将从您指定的分支中读取bucket.json元数据（而非reference的提交中）。因此，在开发过程中，您仅应将此作为临时解决方案来进行补救性开发，直到可以切换到带标签的发行版为止。Bucket不积极支持此功能，并且不接受与此功能相关的错误报告。

---

#### require

`require`表示当前包的依赖包列表，只有当全部依赖包都正确安装后才会安装当前包。

```json
{
 "require":{
    "foo" : "1.0.*"
  }
}
```

`require` 支持稳定性标志(minimumStability)(仅限root包)。这些允许您进一步限制依赖包的稳定性，超出最小稳定性设置的范围将不会被安装。如果要允许不稳定的依赖包，则可以将他们定义为空约束。

```json
{
 "require":{
    "foo" : "1.0.*@beta",
    "bar" : "^1.2"
  }
}
```

---

#### require-dev(root only)

`require-dev` 是开发者模式下依赖的包列表，该字段内容是否安装不会影响发布运行，只有在**Root Package**中该字段才会生效，例如：测试程序依赖的包可以放在开发者依赖下，这样在发布时将不会下载这些包。

`require-dev`支持稳定性标志(minimumStability)(仅限root包)。

```json
{
 "require-dev":{
    "foo" : "1.0.*@beta",
    "bar" : "^1.2"
  }
}
```

在**install**和**update**时允许通过`--no-dev`选项，来避免安装**require-dev**下的依赖包。

---

#### replace

replace字段描述了当前的包是可以作为哪些包的替代品。这些替代品(包)不会被重复安装。

> 例如：您的包:**a**，从包**source**处fork，您的包仅在source的基础上添加了一些新的特性，所以完全可以替代source包，所以这时您可以设定replace字段，这样在有其他包安装source包时，bucket就会忽略这次安装（因为您的包可以替代source包）。

**演示**

- 当前包作为指定版本的：GameBox.Core的替代品。

```json
{
 "replace":{
    "GameBox.Core" : "1.2.3"
  }
}
```

一般来说我们建议明确替代指定版本，以防止替换了其他不应该被替换的版本。

如果在安装的过程中其他包需求了一个超出当前包定义的约束范围的source包，那么会引发依赖关系处理错误。因为bucket不允许安装2个可以被互相替换的包，这会导致命名空间，类冲突。

> 根节点 replace 会影响到依赖包的对象，这意味着可以通过这个方案来替换一些特定包，例如：项目中安装了litjson指定的A版本，但是依赖包也依赖于litjson特定版本，这样我们可以设定根包的replace是其满足依赖包的特定的litjson版本，这样bucket就不会重复安装litjson。

---

#### provide

当前包提供的其他程序包的列表，这对于通用接口非常有用。例如：当前包实现了Logger记录器接口，那么我们可以将其列入provide，这样当其他包依赖当前包时就会知道到当前包支持了记录器接口，这样就不会重复的安装。

```json
{
 "provide":{
    "GameBox.ILogger" : "1.0.0"
  }
}
```

---

#### conflict

当前包的冲突包，这些包将不允许和您的包安装到一起。如果出现了，会引发依赖关系处理错误。

**演示**

- 标记指定版本的包为冲突包

```json
{
 "conflict":{
    "foo" : "1.2.0"
  }
}
```


## 基础字段

#### type

包的类型，默认值为：`library`。

包类型用于自定义安装逻辑，默认情况下Bucket支持下面3种类型：

- **library** : 默认值，仅仅将文件复制到**vendor**目录下
- **metapackage** ：表示一个元数据包，元数据包是一个空包，它不会被真实安装，元数据包包含依赖关系。
- **bucket-plugin** ：表示这是一个bucket的插件库

除此之外您还可以自定义类型，以供自定义的安装器使用。

> 更多元数据包的知识请了解：http://gitlab.ztgame.com/tech/Client/Foundation/Bucket/issues/105

**示例：**

```json
{
  "type" : "library"
}
```

---

#### release-date

发布当前包版本时的时间，格式必须为：
- YYYY-MM-DD
- YYYY-MM-DD HH:MM:SS

最大长度为19个字符。

**示例**

```json
{
  "release-date" : "2019-02-15 12:14:20"
}
```

---

#### keywords

关于这个包的关键词，这个值将会被用于搜索和分类。

**示例：**

```json
{
  "keywords" : [ "foo" , "bar" ]
}
```

---

#### homepage

描述当前包项目的网站地址

**示例：**

```json
{
  "homepage" : "http://github.com/foo/bar"
}
```

---

#### description

针对于当前库简短的描述。通常来说就是一行话，这个值将会被用于进行搜索。

最大长度为256个字符。

**示例：**

```json
{
  "description" : "The description for package."
}
```

---

#### license

当前包的授权信息，这个字段将会被用于显示用途，不区分大小写，如果有多个授权可以使用数组表示。

有效值为：

- Apache-2.0
- BSD-2-Clause
- BSD-3-Clause
- BSD-4-Clause
- GPL-2.0-or-later
- GPL-3.0-or-later
- LGPL-2.1-or-later
- LGPL-3.0-or-later
- MIT
- \<file-path\>

> \<file-path\>总是以当前包为根目录

**示例**

```json
{
  "license" : "mit"
}
```

```json
{
  "license" : [ "mit", "apache-2.0" ]
}
```

---

#### authors

当前包的作者信息，这个值是一个数组对象，数组对象中可以使用下面这些属性:

- **name**:作者的名字
- **email**:作者的email地址(可选参数)
- **homepage**:作者网站首页的地址(可选参数)，建议为github或gitlab仓库的首页
- **role**:作者在这个包项目中担任的角色(可选参数),建议的值有：onwer，master，developer，reporter

**示例**

```json
{
  "authors": [
    { 
      "name" : "yumenghan",
      "email" : "yumenghan@ztgame.com",
      "role" : "owner"
    }
  ]
}
```

---

#### support

当前库的支持信息，下面是可用的属性，这些属性都是可选的：

- **email**:邮件地址
- **issues**:问题跟踪器的地址
- **forum**:包论坛地址
- **source**:项目源码地址
- **docs**:包的文档地址
- **wiki**:wiki地址

**示例：**

```json
{
  "support" : {
    "email" : "support@foo.com",
    "issues" : "https://github.com/foo/bar/issues"
  }
}
```

---

#### suggest

建议安装的包，虽然这些包对于你的程序不是必须的，但是安装可以增强你程序包的功能。当前包中不包含建议的包时，会输出提示。

**使用下面变量可以对内容进行替换**

- **%source%**：表示当前包的名字
- **%target%**：表示当前建议包的名字

**演示**

```json
{
 "suggest":{
    "foo": "Install %target% get gui support."
  }
}
```

---

#### archive

当前区块中定义的内容将会被 `bucket archive` 指令打包，该列表允许使用glob模式的正则表达式。

**演示**

```json
{
  "archive" : [
     "release/*.dll",
     "release/*.pdb"
  ]
}
```

---

#### extra

`extra`区块可以存放一些额外的数据，以供其他内容使用(也许是脚本，也许是插件，总之可以是任何内容)。

##### 内置的数据支持

- **plugin**: 当类型(type)为 plugin 时可以使用该数据，允许为一个字符串或者数组字符串(支持`*`号通配)，表示要加载的插件库。

**演示**

```json
{
  "extra" : {
     "plugin" : "foo/bar.dll",
     "foo" : "bar"
  }
}
```

---

#### bin

一个二进制文件数组，会被符号链接到[bin-dir](http://gitlab.ztgame.com/tech/Client/Foundation/Bucket/wikis/definition/global-config#bin-dir)中。

二进制文件是可以被执行的，如果程序包包含程序包用户不需要的其他脚本（如构建或编译脚本），则该代码不应列为供应商二进制文件。

二进制文件会被自动创建兼容性文件以适应windows和unix(例如：cygwin代理)

**演示**

```json
{
  "bin" : [
    "foo/bar"
  ]
}
```

---

#### scripts(root only)

Bucket允许您通过脚本事件来挂钩到不同的[安装事件](http://gitlab.ztgame.com/tech/Client/Foundation/Bucket/wikis/definition/event)或执行脚本。

```json
{
  "scripts":{
    "foo" : "echo foo",
    "init" : "echo bucket inited"
  }
}
```

---

#### deprecated

表示包已经被遗弃，不应该再继续使用，如果存在替代包可以使用字符串来指示替代包。

**演示**

```json
{
    "deprecated" : true
}
```

给定一个替代包，来告知开发者使用替代包替代：

```json
{
    "deprecated" : "instead/package"
}
```

---

#### minimum-stability(root only)

表示所使用依赖包的最低稳定性标记，有效值有：`dev`, `alpha`, `beta`, `RC`(大小写敏感), `stable`，默认值为：`stable`

如果您在包中内联设定了包的稳定性版本，那么该设定将会覆盖当前设定。

**演示**

```json
{
    "minimum-stability" : "beta"
}
```

---

#### prefer-stable(root only)

默认值为：`true`，启用此功能后，如果可以找到稳定包，Bucket将优先选择比不稳定包更稳定的包。如果您需要一个开发版本或者只有一个包可用于alpha，那么仍然会选择那些允许最小稳定性允许的包。

**演示**

```json
{
    "prefer-stable" : true
}
```

---

#### platform (root only)

一个字典，表示手动配置的平台包数据。

**演示**

```json
{
    "platform" : {
        "foo" : "2018.1",
        "bar" : "1.0.0"
    }
}
```

---

## 特殊字段

#### config(root only)

一组配置，它仅仅应用于项目，允许在这个字段中覆盖环境变量，关于配置的详细信息请了解：[配置参数](./global-config)

> config配置的值在脚本执行时可以通过`{$variable-name}`获取

**演示**

```json
{
    "config" : {
        "secure-http" : true
    }
}
```

---

#### repositories(root only)

通过配置`repositories`字段来自定义存储库,该字段要求为一个数组，数组顺序为优先级顺序：

```json
{
  "repositories" : [
    {
      "type" : "bucket",
      "url" : "https://repo.gxpack.org"
    },
    {
      "type" : "git",
      "url" : "https://github.com/bar/baz"
    },
    {
      "type" : "package",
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

> 更多细节见：http://gitlab.ztgame.com/tech/Client/Foundation/Bucket/wikis/definition/repositories

## 保留字段

#### dist

该字段为保留字段，请不要在 **bucket.json** 中使用，字段由 **bucket.lock** 和 **installed.json** 文件使用。

#### source

该字段为保留字段，请不要在 **bucket.json** 中使用，字段由 **bucket.lock** 和 **installed.json** 文件使用。

#### version_normalized

该字段为保留字段，请不要在 **bucket.json** 中使用，字段由 **installed.json** 文件使用。用于缓存标准化后的版本，以加速bucket运行，该字段不是必须的丢失不会影响到bucket运行。

#### installation_source

该字段为保留字段，请不要在 **bucket.json** 中使用，字段由 **installed.json** 文件使用。用于保存安装的源。

---

## 完整的示例

```json
{
	"name": "fooBar",
	"version": "1.0.0",
	"description": "This is foobar's description.",
	"keywords": [ "foo", "bar", "foobar" ],
	"homepage": "https://github.com/foo/bar",
	"release-date": "2019-07-09",
	"type": "library",
	"notification-url": "http://github.com/notification",
	"require": {
		"foo": "^1.0",
		"bar": "~2.2"
	},
	"require-dev": {
		"foo-dev": "^1.0",
		"bar-dev": "~2.2"
	},
	"replace": {
		"foo-replace": "1.6"
	},
	"provide": {
		"foo-provide": "1.2"
	},
	"conflict": {
		"bar-conflict": "2.7"
	},
	"suggest": {
		"bar": "bar-suggest"
	},
	"support": {
		"issues": "https://github.com/foo/bar/issues",
		"email": "foo@support.com"
	},
	"authors": [ "foo" ],
	"license": [ "mit" ],
	"deprecated": false,
	"archive": [ "release/" ],
	"bin": [ "bin/" ],
	"config": {
		"secure-http": true
	},
	"repositories": [
		{
			"type": "bucket",
			"url": "https://repo.gxpack.org"
		},
		{
			"type": "git",
			"url": "https://github.com/bar/baz"
		},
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