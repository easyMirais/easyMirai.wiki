# 关于
> 注意⚠️:需要目标群允许成员发起临时会话
## 包含的函数

### 群临会话文字消息发送函数

* easyMirai.send.temp(groupId).to(target).plan(value)

#### 请求：

| 名字      | 类型     | 可选    | 默认值 | 举例                 | 说明             |
|:-------:|:------:|:-----:|:---:|:------------------:|:--------------:|
| groupId    | int | false | /   | 12345678 | 发送目标所在的群号 |
| target    | int | false | /   | 87654321 | 发送目标用户的QQ号 |
| value    | string | false | /   | "hello world!"             | 发送消息的内容 |

#### 返回
无

### 群临会话表情消息发送函数

* easyMirai.send.temp(groupId).to(target).face(value)

#### 请求：

| 名字      | 类型     | 可选    | 默认值 | 举例                 | 说明             |
|:-------:|:------:|:-----:|:---:|:------------------:|:--------------:|
| groupId    | int | false | /   | 12345678 | 发送目标所在的群号 |
| target    | int | false | /   | 87654321 | 发送目标用户的QQ号 |
| value    | int | false | /   | 137             | 发送表情的编号 |

#### 返回
无

### 群临会话图片消息发送函数

* easyMirai.send.temp(groupId).to(target).image(path 或 url)

#### 请求

| 名字      | 类型     | 可选    | 默认值 | 举例                 | 说明             |
|:-------:|:------:|:-----:|:---:|:------------------:|:--------------:|
| groupId    | int | false | /   | 12345678 | 发送目标所在的群号 |
| target    | int | false | /   | 87654321 | 发送目标用户的QQ号 |
| path    | int | false | /   | "./send.png"             | 发送图片的文件(相对路径) |
| url    | int | false | /   | "https://github.com/easyMirais/easyMirai/wiki/assets/wiki-logo-s.png"| 发送图片的的网络地址 |

#### 特殊说明

> `path` 和 `url` 二选一即可

#### 返回
无
