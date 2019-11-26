## 获取变量：{$variable-name}

所有的配置文件支持以`{$变量名}`的方式来动态获取一个变量。

## 索引

- [home](#home)
- [cache-dir](#cache-dir)
- [cache-repo-dir](#cache-repo-dir)
- [cache-vcs-dir](#cache-vcs-dir)
- [cache-files-dir](#cache-files-dir)
- [vendor-dir](#vendor-dir)
- [backup-dir](#backup-dir)
- [bin-dir](#bin-dir)
- [bin-compat](#bin-compat)
- [secure-http](#secure-http)
- [github-protocols](#github-protocols)
- [github-domains](#github-domains)
- [gitlab-domains](#gitlab-domains)
- [store-auth](#store-auth)
- [github-oauth](#github-oauth)
- [gitlab-oauth](#gitlab-oauth)
- [gitlab-token](#gitlab-token)
- [http-basic](#http-basic)
- [discard-changes](#discard-changes)
- [preferred-install](#preferred-install)
- [cache-ttl](#cache-ttl)
- [cache-files-ttl](#cache-files-ttl)
- [cache-files-maxsize](#cache-files-maxsize)
- [sort-packages](#sort-packages)

## home

Home目录，值取自`USERPROFILE`或者`HOME`环境变量。

如果用户在配置文件中定义了`home`参数，并且为相对路径，那么该路径会附加在环境变量之后。

- **windows**: `C:\Users\<user>\AppData\Roaming\Bucket`
- **macOS**: `/Users/<user>/.bucket`
- **linux**: `/home/<user>/.bucket`

> 该值自动设定，无需配置

## cache-dir

表示所有缓存的根目录，默认情况下为：`{$home}/cache`。

```json
{
  "config": {
    "cache-dir" : "foo/bar"
  }
}
```

该参数只允许为**string**类型.

> 如果处于windows下，并且LOCALAPPDATA环境变量存在，则路径会定位到`LOCALAPPDATA/Bucket`下

## cache-repo-dir

表示存储库缓存目录，存储bucket类型的元数据，以及存储库类型为github的数据。

默认值为：`{$cache-dir}/repo`

该参数只允许为**string**类型.

```json
{
  "config": {
    "cache-repo-dir" : "{$cache-dir}/repo/bar"
  }
}
```

## cache-vcs-dir

表示vcs缓存目录，存储通过SCM Git clone的元数据，以便于加速安装，默认值为：`{$cache-dir}/vcs`

该参数只允许为**string**类型.

```json
{
  "config": {
    "cache-vcs-dir" : "{$cache-dir}/vcs/bar"
  }
}
```

## cache-files-dir

表示发布包(dist)的缓存目录，以便于加速安装，默认值为：`{$cache-dir}/files`

该参数只允许为**string**类型.

```json
{
  "config": {
    "cache-files-dir" : "{$cache-dir}/files/bar"
  }
}
```

## vendor-dir

默认值为：`vendor`。如果需要，可以将依赖项安装到其他目​​录中。在`vendor-dir`中可以使用 **$HOME** 或者 **~** 替换为你的home文件夹路径。

该参数允许使用**string**类型。

```json
{
  "config": {
    "vendor-dir" : "vendor"
  }
}
```

## backup-dir

默认值为：`{$home}/backup`。如果需要，可以备份到其他目​​录中。

该参数允许使用**string**类型。

```json
{
  "config": {
    "backup-dir" : "{$home}/backup"
  }
}
```

## bin-dir

默认值为：`vendor/bin`。如果项目包含二进制文件，将会被符号链接到这个目录下。

该参数允许使用**string**类型。

```json
{
  "config": {
    "vendor-dir" : "vendor/bin"
  }
}
```

## bin-compat

默认为：`auto`。该配置确定要安装的二进制文件的兼容性。如果是 **auto** 则Bucket仅在Windows上安装 **.bat** 代理文件。如果设置为 **full** 则将为每个二进制文件安装Windows的.bat文件和基于Unix操作系统的脚本。如果您在Linux VM(例如：cygwin)中运行Bucket但仍希望.bat代理可用于Windows操作系统，则此功能非常有用。

参数值必须为： **auto**, **full** 其中之一.

该参数只允许为**string**类型.

```json
{
  "config": {
    "bin-compat" : "auto"
  }
}
```

## secure-http

表示是否只允许使用加密的方式来传输数据，默认值为:`true`。

如果给定为`false`,当遇到非加密传输时，bucket会抛出一个警告消息，否则直接引发异常。

该参数只允许为**boolean**类型.

```json
{
  "config": {
    "secure-http" : true
  }
}
```

## github-protocols

表示在访问公共Github时(github.com)允许使用的协议。这些协议将会被bucket自动选择。

默认值为：`[https, ssh, git]`

该参数只允许为**array**类型，且内部数据为**string**.

```json
{
  "config": {
    "github-protocols" : [ "https", "ssh", "git" ]
  }
}
```

## github-domains

表示github可用的域名，私有的github可以加在这个列表中。

默认值为：`[github.com]`

该参数只允许为**array**类型，且内部数据为**string**.

```json
{
  "config": {
    "github-domains" : [ "github.com" ]
  }
}
```

## gitlab-domains

表示gitlab可用的域名，私有的gitlab可以加在这个列表中。

默认值为：`[gitlab.com]`

该参数只允许为**array**类型，且内部数据为**string**.

```json
{
  "config": {
    "gitlab-domains" : [ "gitlab.com" ]
  }
}
```

## store-auth

表示是否存储授权信息，在通过OAuth授权后，Bucket将根据这个值决定是否存储授权信息。

默认值为: `prompt`.
有效值为：`prompt`, `true`, `false`

该参数允许使用**boolean**或**string**类型。

```json
{
  "config": {
    "store-auth" : "prompt"
  }
}
```

## github-oauth

域名和oauth键值列表。使用OAuth Token访问github上的私有存储库，并绕过其API的基于IP的低速率限制。[创建GitHub的OAuth令牌](https://github.com/settings/tokens)。

该参数只允许使用**object**类型,值为**string**类型。

```json
{
  "config": {
    "github-oauth" : {
        "github.com" : "o-auth token"
    }
  }
}
```

## gitlab-oauth

域名和oauth键值列表。使用OAuth Token访问gitlab上的私有存储库。

该参数只允许使用**object**类型,值为**string**类型。

```json
{
  "config": {
    "gitlab-oauth" : {
        "gitlab.com" : "o-auth token"
    }
  }
}
```

## gitlab-token

域名和私人令牌列表。使用private token可以访问gitlab上的私有存储库。

该参数只允许使用**object**类型,值为**string**类型。

```json
{
  "config": {
    "gitlab-token" : {
        "gitlab.com" : "private token"
    }
  }
}
```

## http-basic

用于对其进行身份验证的域名和用户名/密码列表。例如，使用 `{"example.org": {"username": "alice", "password": "foo"}}` 此选项的值将使Bucket对[example.org](https://example.org)进行身份验证。

该参数允许使用**object**类型,值为**object**类型，需要满足`username`和`password`。

```json
{
  "config": {
    "http-basic" : {
        "example.org" : {
            "username" : "foo",
            "password" : "bar"
        }
    }
  }
}
```

## discard-changes

默认值是`false`,可以使用`"stash"`,`true`,`false`中的任意一个值,此选项允许您在非交互模式下设定Bucket对于脏更新的默认行为。

- **true**：始终丢弃内容的修改。
- **false**：遇到脏更新，终止bucket运行，并返回错误。
- **"stash"**：将尝试暂存并在更新完成后重新应用，如果您倾向修改包内容，请设置这个值。

该参数允许使用**boolean**类型和**string**类型。

```json
{
  "config": {
    "discard-changes" : "stash"
  }
}
```

## preferred-install

默认值为`auto`,可以使用`auto`,`dist`,`source`中的任意一个值，该选项告知了bucket在安装包时的偏好。

除此之外您还可以使用一个对象(object)来进行精细粒度的控制，您可以使用`*`为包名进行通配。

该参数允许使用**string**类型和**object**类型。

```json
{
  "config": {
    "preferred-install" : "source"
  }
}
```

```json
{
  "config": {
    "preferred-install" : {
        "my-vendor/foo" : "dist",
        "my-vendor/*" : "source"
    }
  }
}
```

> 注意，在精细粒度下，完整命名匹配总是优先的，通配匹配总是会在完整命名匹配之后进行。同等情况下顺序是没有意义的，因为这是一个字典结构。

## cache-ttl

默认值为：`15552000`(6个月)，该配置用于配置所有缓存数据的超时时间,以**秒**为单位(第三方插件应该遵守该配置)

```json
{
  "config": {
    "cache-ttl": 86400
  }
}
```

## cache-files-ttl

Bucket会缓存其下载的所有**dist**(zip，tar，..)软件包。通过此选项如果没有配置，则自动从**cache-ttl**中获取值

```json
{
  "config": {
    "cache-files-ttl": 3600
  }
}
```

## cache-files-maxsize

默认为:`300MiB`。 Bucket会缓存其下载的所有dist(zip，tar，..)软件包。 定期运行垃圾回收时，这是缓存将能够使用的最大大小。 较旧的文件将首先被删除，直到缓存符合该值范围内为止。

可以使用**kib(k|kb)**, **mib(m|mb)**, **gib(g|gb)** 来表示单位大小。

```json
{
  "config": {
    "cache-files-maxsize": "500mb"
  }
}
```

## sort-packages

默认值为：`false`, 如果为`true`则在通过`require`命令添加新包时对包列表按照名称排序。

```json
{
  "config": {
    "sort-packages": true
  }
}
```