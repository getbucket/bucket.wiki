Mixture类，Mixture可以隐式的在基础类型中转换，这个类型被用于命令行传入的参数进行隐式转换处理会非常方便，下面是Mixture类支持的转换类型：

## 名词解释

- **原始类型**：原始类型是c#赋值给mixture时提供变量的原始类型。

```csharp
var mixture = new Mixture();
mixture = 100;   // 此时原始类型是：Int
mixture = "100"; // 此时原始类型是：String
mixture = new string[]{ "100" }; // 此时原始类型是：String，Array
```

## 类型定义

#### 附加类型

附加类型可以和基础类型混用

- **Array**:表明基础类型是数组。
- **Null**:表明基础类型的值为null。

#### 基础类型

- **String**:表明基础类型是字符串。
- **Char**：表明基础类型是字符。
- **Boolean**：表明基础类型是布尔值。
- **Int**：表明基础类型是32位的数字。
- **Float**：表明基础类型是浮点数。
- **Double**：表明基础类型是双精度浮点数。
- **Object**：表明基础类型是对象。

## 转义规则

- 基础类型可以被隐式的转义为其他类型的基础类型，如果转义失败则引发`InvalidCastException`转换异常。

```csharp
var mixture = new Mixture();
mixture = 100;
string str = mixture; // str = "100";
```

- 非数组类型的基础类型可以被隐式的转换为对应数组类型。

```csharp
var mixture = new Mixture();
mixture = 100;
string[] str = mixture; // str = new string[]{"100"};
```

- 非数组类型的基础类型可以被隐式的转为其他类型对应的对组类型，如果转义失败则引发`InvalidCastException`转换异常。

```csharp
var mixture = new Mixture();
mixture = "100";
int[] value = mixture; // value = new int[]{100};
```

- Mixture对象可以通过`Null`赋予null值，并且通过`==`和`!=`运算和`null`值判空有效。

```csharp
var mixture = new Mixture();
mixture = "100";
mixture = Mixture.Null;
if(mixture == null){} // true
```

- 数组类型的对象不可以被转换为基础类型，如果进行了该操作则引发`InvalidCastException`异常。

```csharp
var mixture = new Mixture();
mixture = new string[]{ "100" };
int value = mixture;// throw InvalidCastException
```
- Mixture中的值如果是Null值，当进行隐式转换到结构体类型时会使用值类型的默认值。

```csharp
var mixture = new Mixture();
int value = mixture; // 0
bool bvalue = mixture; // false
string[] value = mixture; // null
```

- Mixture可以通过构造函数赋值。

```csharp
var mixture = new Mixture(100);
int value = mixture; // 100
```

- Mixture如果是对象，则尝试进行转意到指定的值类型。如果转换失败则引发`InvalidCastException`异常。

> 需要注意的是如果转换为string类型，先尝试用原始类型进行转换，如果失败则使用`ToString()`。

```csharp
var mixture = new Mixture(new Test());
int value = mixture; // throw InvalidCastException
```