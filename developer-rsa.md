## RSA 签名

bucket使用 rsa 公钥对 bucket 自动更新程序下载的更新包(用于更新bucket程序) 进行签名校验，以保证bucket的安全性。

公钥为 pem 格式，默认情况下会嵌入在项目的 `Assets/Signature` 文件夹下，运行 bucket 时首先会自动将公钥释放到 **home** 目录，然后读取 home 目录中被释放的公钥。

bucket 的公钥分为2类：**开发者公钥** 和 **正式版本公钥**，开发者公钥以`.dev.pem`结尾，正式版本公钥以`.tags.pem` 结尾

## 验证机制

bucket 会从下载更新包的路径中通过添加`.sig`扩展名来检索服务器的签名，例如从服务器请求一个更新包：

```shell
https://getbucket.gxpack.org/releases/1.2.0/bucket.zip
```

那么对应的签名数据为：

```shell
https://getbucket.gxpack.org/releases/1.2.0/bucket.zip.sig
```

```json
{
  "sha384": "签名值"
}
```

> 当前版本的bucket是使用`sha384`来摘要更新包文件的。

当更新包文件下载完成后，bucket读取签名文件，并从json中解析出签名值，然后bucket使用**sha384**来对下载的文件进行哈希摘要，摘要的值通过本地对应的公钥(取决于下载的版本是开发者还是正式版)进行rsa验证。

> 您还可以查看 [服务器签名程序(go示例)](https://gist.github.com/yb199478/a1efe26236ef31eb77a8e07b0c5eee74) 来了解服务器程序该如何对文件进行签名.

## 公钥被弃用

由于RSA秘钥可能发生更改，当出现校验失败是您需要检查您`home`目录下的公钥是否已经被弃用，如果公钥被弃用，您需要通过命令`bucket selfupdate --update-keys`来对公钥进行更新。

## 生成新的秘钥

如果您的私钥被泄漏，那么您需要 [生成新的秘钥](https://gist.github.com/yb199478/f669a22c49328187c3cd64945b1ea217)，然后通过服务器分发(必须是https)的方式将公钥发布到客户端。在分发新的公钥后，服务器旧的签名全部将会无效，您需要使用新的私钥为所服务器所有的更新包进行重新签名。
