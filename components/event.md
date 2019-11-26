## 标准定义

- API接口见`Bucket.Console`项目中`Event/IEventDispatcher.cs`接口

## 实现定义

- 允许事件通过`*`通配符进行泛匹配（可以通过GameBox核心库的`Str`类支持这个功能）。
- 需要实现调用优先级顺序(通过GameBox核心库的`SortSet`有序集实现优先级)。
- 同一个事件不允许同一个`Listeners`监听两次及以上。
- 事件名不允许为`null`或者`string.Empty`以及纯粹的`空格`。
- 注意对于泛匹配的优化。