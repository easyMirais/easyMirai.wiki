# 关于

## 包含的函数

### 好友文字消息发送函数

* easyMirai.send.friend(target).plan(value)

#### 请求：

| 名字      | 类型     | 可选    | 默认值 | 举例                 | 说明             |
|:-------:|:------:|:-----:|:---:|:------------------:|:--------------:|
| target    | int | false | /   | 12345678 | 发送目标好友的QQ号 |
| value    | string | false | /   | "hello world!"             | 发送消息的内容 |

#### 返回
无

### 好友表情消息发送函数

* easyMirai.send.friend(target).face(value)

#### 请求：

| 名字      | 类型     | 可选    | 默认值 | 举例                 | 说明             |
|:-------:|:------:|:-----:|:---:|:------------------:|:--------------:|
| target    | int | false | /   | 12345678 | 发送目标好友的QQ号 |
| value    | int | false | /   | 137             | 发送表情的编号 |

#### 返回
无

### 好友图片消息发送函数

* easyMirai.send.friend(target).image(path 或 url)

#### 请求

| 名字      | 类型     | 可选    | 默认值 | 举例                 | 说明             |
|:-------:|:------:|:-----:|:---:|:------------------:|:--------------:|
| target    | int | false | /   | 12345678 | 发送目标好友的QQ号 |
| path    | int | false | /   | "./send.png"             | 发送图片的文件(相对路径) |
| url    | int | false | /   | "https://github.com/easyMirais/easyMirai/wiki/assets/wiki-logo-s.png"| 发送图片的的网络地址 |

#### 特殊说明

> `path` 和 `url` 二选一即可

#### 返回
无

### 好友戳一戳消息发送函数集

* easyMirai.send.friend(target).poke

#### 包含的函数

* .poke ：戳一戳
* .FangDaZhao: 放大招

> 注意⚠️：有些函数可能失效导致发送消息后出现不显示问题！

#### 请求 
| 名字      | 类型     | 可选    | 默认值 | 举例                 | 说明             |
|:-------:|:------:|:-----:|:---:|:------------------:|:--------------:|
| target    | int | false | /   | 12345678 | 发送目标好友的QQ号 |

#### 返回
无

### 好友骰子消息发送函数集

* easyMirai.send.friend(target).dice(value)

#### 请求

| 名字      | 类型     | 可选    | 默认值 | 举例                 | 说明             |
|:-------:|:------:|:-----:|:---:|:------------------:|:--------------:|
| target    | int | false | /   | 12345678 | 发送目标好友的QQ号 |
| value    | int | false | /   | 1             | 发送骰子的点数 |

#### 返回
无