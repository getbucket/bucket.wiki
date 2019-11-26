## 命令事件

下面的事件会在执行过程中触发：

> - 注意，您的脚本所必须的依赖项不应该是依赖于bucket进行版本管理的。因为bucket在执行之前不会对其进行任何依赖项检查。因此你需要保证在您的脚本执行时，他们所必须的依赖项都处于您的根(root)包中。
> - 注意，bucket只执行根(root)包的package.json中定义的命令事件。
> - 插件程序将会自动接收这些命令事件，而无需在package.json定义这些事件。

#### 命令行事件

- `pre-install-cmd`:在安装指令执行之前触发(如果是不存在 bucket.lock 将会触发pre-update-cmd，而不是这个事件)。
- `post-install-cmd`:在安装指令执行完成之后触发。
- `pre-update-cmd`:当更新指令执行之前触发。
- `post-update-cmd`:当更新指令执行完成之后触发。

#### 包处理事件

- `pre-package-install`:在安装之前执行的脚本。
- `post-package-install`:在安装之后执行的脚本。
- `pre-package-update`:在程序包更新之前执行的脚本。
- `post-package-update`:在程序包更新完成之后执行的脚本。
- `pre-package-uninstall`:在包程序移除安装之前执行的脚本。
- `post-package-uninstall`:在包程序移除之后执行的脚本。在这个过程其余所有的文件全部已经被删除。

#### 安装事件

- `pre-dependencies-solving`:当开始包依赖关系处理之前。
- `post-dependencies-solving`:当所有的依赖关系解决之后。

#### 插件事件

- `init`: 在bucket实例初始化完成后触发。
- `pre-command-run`: 在命令被执行之前触发，可以访问命令的标准输入和标准输出
- `command`: 在bucket命令执行之前触发（子命令不会触发）。

#### 事件时序

> 因为执行命令不同，部分事件可能不会被触发，`**`部分可能因为循环会重复触发。

```tree
- init
- - pre-command-run
- - pre-install/update-cmd
- - pre-dependencies-solving
- - - **pre-package-install/update/uninstall**
- - - **pre-command-run**
- - - **pre-file-download**
- - - **post-package-install/update/uninstall**
- - post-dependencies-solving
- - post-install/update-cmd
```