## 环境变量

环境变量可以被`package.json`中`config`区块的值覆盖。

> 在package.json所有涉及到脚本的部分都支持通过`$<variable-name>`获取环境变量。

#### 优先级关系

`项目配置` > `环境变量` > `全局配置`

## 索引

- [BUCKET](#bucket)
- [BUCKET_HOME](#bucket_home)
- [BUCKET_CACHE_DIR](#bucket_cache_dir)
- [BUCKET_CACHE_REPO_DIR](#bucket_cache_repo_dir)
- [BUCKET_CACHE_VCS_DIR](#bucket_cache_vcs_dir)
- [BUCKET_BIN_DIR](#bucket_bin_dir)
- [BUCKET_VENDOR_DIR](#bucket_vendor_dir)
- [BUCKET_AUTH](#bucket_auth)
- [BUCKET_DISCARD_CHANGES](#bucket_discard_changes)
- [BUCKET_BIN_COMPAT](#bucket_bin_compat)
- [BUCKET_SCRIPT_SHELL](#bucket_script_shell)
- [BUCKET_PROCESS_TIMEOUT](#bucket_process_timeout)
- [BUCKET_DEV_MODE](#bucket_dev_mode)

#### BUCKET

通过设定BUCKET环境变量允许变更默认的`package.json`配置文件名,变更后锁文件也会随之变更，例如：

- package-other.json
- package-other.lock

#### BUCKET_HOME

这是一个允许被所有的用户访问，共享的全局目录。在不同操作系统中它们的位置为：

- **windows**: `C:\Users\<user>\AppData\Roaming\Bucket`
- **macOS**: `/Users/<user>/.bucket`
- **linux**: `/home/<user>/.bucket`

**$BUCKET_HOME/config.json**会在每次运行前自动和**项目路径/package.json**文件合并，当运行指令时，如果存在相同的配置选项，项目中的配置文件将会拥有更高的优先级。

#### BUCKET_CACHE_DIR

该目录为BUCKET的缓存文件目录。

- **windows**: `C:\Users\<user>\AppData\Local\Bucket`
- **macOS**: `$BUCKET_HOME/cache`
- **linux**: `$BUCKET_HOME/cache`

该环境变量可以通过配置：[cache-dir](./global-config#cache-dir) 修改。

#### BUCKET_CACHE_REPO_DIR

表示存储库缓存目录，存储bucket类型的元数据，以及存储库类型为github的数据。

该环境变量可以通过配置：[cache-repo-dir](./global-config#cache-repo-dir) 修改。

#### BUCKET_CACHE_VCS_DIR

表示vcs缓存目录，存储通过SCM Git clone的元数据，以便于加速安装。

该环境变量可以通过配置：[cache-vcs-dir](./global-config#cache-vcs-dir) 修改。

#### BUCKET_BIN_DIR

通过修改BUCKET_BIN_DIR您可以将二进制文件安装到到`vendor/bin`以外的目录中（该变量指定的目录中）。

该环境变量可以通过配置：[bin-dir](./global-config#bin-dir) 修改。

#### BUCKET_VENDOR_DIR

通过设置BUCKET_VENDOR_DIR环境变量，您可以将bucket的依赖安装到`vendor`以外的其它目录中（该变量指定的目录中）。

该环境变量可以通过配置：[vendor-dir](./global-config#vendor-dir) 修改。

#### BUCKET_AUTH

`BUCKET_AUTH`环境变量允许您设置了身份验证的环境变量。变量的值应该是一个JSON格式的对象，包含http-basic，github-oauth, gitlab-oauth.

```json
{
  "github-oauth" : {
     "github.com": "oauth-token"
  }
}
```

#### BUCKET_DISCARD_CHANGES

该环境变量可以控制[discard-changes](definition/global-config#discard-changes)参数。

该变量值应该是下面值之一：`stash`,`true`,`false`,`1`,`0`

#### BUCKET_BIN_COMPAT

该环境变量可以控制[bin-compat](definition/global-config#bin-compat)参数。

该变量值应该是下面值之一：`auto`,`full`

#### BUCKET_SCRIPT_SHELL

bucket在执行命令时使用的shell程序。

下面是在各个操作系统下他们的默认值：

- **unix**: /bin/sh
- **windows**: cmd.exe

#### BUCKET_PROCESS_TIMEOUT

表示bucket在执行外部进程时的超时时间，单位为毫秒，如果超时命令执行将会终止并引发异常。

默认值为：-1 (无限等待)

#### BUCKET_DEV_MODE

表示当前安装器安装是否安装dev的包，这个环境变量会在安装器安装时自动添加到环境中(如果不运行脚本不会添加)，如果不安装dev包，则此变量将设置为：0，否则将设置为：1。
