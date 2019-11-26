## 关于

您可能需要为Bucket定义一些私有的行为，而这些行为可能不太适用于大多数用户，或者这个行为是针对一些特殊平台的，那么您可以考虑添加一个插件来完成特定的逻辑。

## 官方插件

- [unity installer](../unity-installer.html) : 该插件让Bucket支持对于**unity**类型项目的支持。

## 创建插件

插件包是一个常规的bucket包，它将作为代码包的一部分，也可能依赖于其他包。

插件包的内容同其他包文件相同，但是**bucket.json**文件具备以下一些需求：

- 包属性`type`必须是`bucket-plugin`
- 包属性`extra`中必须包含`plugin`字段(可以是字符串或者字符串数组)来描述一个具体的插件动态链接库.
- 包属性`require`中必须定义一个`bucket-plugin-api`来约束插件包API的兼容版本

> **bucket-plugin-api**的版本规则与普通包相同，当前的版本是：0.1.0

**示例**

```json
{
    "name": "plugin-package",
    "type": "bucket-plugin",
    "require": {
        "bucket-plugin-api": "^0.1"
    },
    "extra": {
        "plugin": "foo/plugin-assembly.dll"
    }
}
```

### 插件类

每个插件类都必须实现`IPlugin`接口(命名空间在**Bucket.Plugin**)。插件接口函数接收**Bucket**和**IIO**实例，通过这两个实例可以读取所有配置，以及操作内部对象及状态。

- **Name** : 表示插件的名字，会被用于显示。
- **Activate** : 在插件加载后被调用。
- **Deactivate** : 在插件失活前被调用。
- **Uninstall** : 在插件被卸载前调用，该事件总是在**Deactivate**之后调用。

```csharp
public class PluginFoo : IPlugin
{
    public string Name => "foo";

    public void Activate(Bucket bucket, IIO io)
    {
    }

    public void Deactivate(Bucket bucket, IIO io)
    {
    }

    public void Uninstall(Bucket bucetk, IIO io)
    {
    }
}
```

### 事件处理程序

插件类还可以实现`IEventSubscriber`接口，以便于在加载插件时自动订阅事件。

```csharp
public class PluginFoo : IPlugin, IEventSubscriber
{
    public IDictionary<string, EventHandler> GetSubscribedEvents()
    {
    }
}
```

订阅返回一个字典，key表示了需要订阅事件的名字，value则为事件处理器，bucket的事件处理程序使用的是微软协约事件。

### 功能插件

Bucket定义了一组可以由插件实现的标准功能，其目的是为了明确插件功能的扩展点，使插件生态系统更加稳定，因为它减少了混乱的内部状态。

功能插件必须实现自`ICapable`接口(命名空间是**Bucket.Plugin**)，并在接口需求函数中声明他们的功能，返回的是一个允许迭代的对象，对象依次返回功能实现(功能实现必须是**ICapability**类型)。

```csharp
public class PluginFoo : IPlugin, ICapable
{
    public IEnumerable<Type> GetCapabilities()
    {
        return new[] { typeof(CommandProvider) }
    }
}
```

##### 命令提供者

使用`ICommandProvider`功能接口(命名空间是**Bucket.Plugin.Capability**)允许为bucket注册插件命令。

```csharp
public class CommandProvider : ICommandProvider
{
    public IEnumerable<BaseCommand> GetCommands()
    {
    }
}
```

返回的是一个`BaseCommand`的可迭代对象，以获取插件提供的命令，这样插件就具备了为bucket添加新命令的能力了。