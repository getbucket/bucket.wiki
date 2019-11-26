## 下载通知

Bucket在下载包时会通过bucket.json属性：`notification-url`指向的地址来通知服务器，客户端已经下载了指定的包。以便于服务器进行数据统计。

## 协议格式

- 传输方法(Method)：`POST`
- 内容类型(Content-Type)：`application/json`
- 授权(Authorization)(可选)：`Basic base64(用户名:密码)`

请求的包体内容为：

```json
{
    "downloads": [
        { "name": "test/foo", "version": "1.0.0" },
        { "name": "test/var", "version": "1.2.0" }
    ]
}
```
