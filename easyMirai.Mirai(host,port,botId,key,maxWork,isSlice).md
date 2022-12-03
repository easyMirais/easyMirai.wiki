## 关于

### 请求：
| 名字      | 类型     | 可选    | 默认值 | 举例                 | 说明             |
|:-------:|:------:|:-----:|:---:|:------------------:|:--------------:|
| host    | string | false | /   | "http://127.0.0.1" | MiraiHTTPAPI地址 |
| port    | string | false | /   | "8080"             | MiraiHTTPAPI端口 |
| botId   | string | false | /   | "12345678"         | Bot账号号码        |
| key     | string | false | /   | "jscbkdhvbdkfjvbh" | API对接密钥        |
| maxWork | int    | true  | 8   | 8                  | 开启线程池容量(默认即可)  |
| isSlice | bool   | true  | 8   | False              | 开启控制台日志输出(开发时True，实际使用默认即可)  |


### 响应：

无