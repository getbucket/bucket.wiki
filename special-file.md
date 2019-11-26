## 特殊文件

特殊文件用于满足一些特定功能而指定的一些特殊文件名，例如：全局配置，授权信息等。

## 全局配置

`config.json`是全局配置文件，它存放在`{$home}/config.json`目录下。

全局配置文件中的配置信息对全部项目有效(包括global命令)。

```json
{
    "config":{
        "secure-http": false
    }
}
```

## 授权文件

`auth.json`是授权文件，一般存放不便于提交到 vcs 中的机密信息。

授权文件可以放在`{$home}/auth.json` 作为全局授权使用，或是`项目路径/auth.json`作为项目授权使用。

授权文件应该被vcs忽略。

```json
{
    "github-oauth" : {
        "github.com" : "o-auth token"
    }
}
```

## 全局 bucket.json

它存放在`{$home}/bucket.json`目录下, 全局 bucket.json 只有当使用了`global`命令时才会生效。这意味着如果您在全局bucket.json中配置的config只会对global模式下的命令生效，而不会在本地项目中生效。