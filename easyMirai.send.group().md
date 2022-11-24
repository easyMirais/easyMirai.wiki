# 关于

## 包含的函数

### 群聊文字消息发送函数

* easyMirai.send.group(target).plain("value")

#### 请求：

| 名字      | 类型     | 可选    | 默认值 | 举例                 | 说明             |
|:-------:|:------:|:-----:|:---:|:------------------:|:--------------:|
| target    | int | false | /   | 12345678 | 发送目标群聊的群号 |
| value    | string | false | /   | "hello world!"             | 发送消息的内容 |

#### 返回
无

### 群聊表情消息发送函数

* easyMirai.send.group(target).face(value)

#### 请求：

| 名字      | 类型     | 可选    | 默认值 | 举例                 | 说明             |
|:-------:|:------:|:-----:|:---:|:------------------:|:--------------:|
| target    | int | false | /   | 12345678 | 发送目标群聊的群号 |
| value    | int | false | /   | 137             | 发送表情的编号 |

#### 返回
无

### 群聊图片消息发送函数

* easyMirai.send.group(target).image(path 或 url)

#### 请求

| 名字      | 类型     | 可选    | 默认值 | 举例                 | 说明             |
|:-------:|:------:|:-----:|:---:|:------------------:|:--------------:|
| target    | int | false | /   | 12345678 | 发送目标群聊的QQ号 |
| path    | int | false | /   | "./send.png"             | 发送图片的文件(相对路径) |
| url    | int | false | /   | "https://github.com/easyMirais/easyMirai/wiki/assets/wiki-logo-s.png"| 发送图片的的网络地址 |

#### 特殊说明

> `path` 和 `url` 二选一即可

#### 返回
无

### 群聊戳一戳消息发送函数集

* easyMirai.send.group(3177045556).poke

#### 包含的函数

* .poke ：戳一戳
* .FangDaZhao: 放大招

> 注意⚠️：有些函数可能失效导致发送消息后出现不显示问题！

#### 返回
无

###  群聊At消息发送函数集

* easyMirai.send.group(target).at(value,display)

#### 请求

| 名字      | 类型     | 可选    | 默认值 | 举例                 | 说明             |
|:-------:|:------:|:-----:|:---:|:------------------:|:--------------:|
| target    | int | false | /   | 12345678 | 发送目标群聊的群号 |
| value    | int | false | /   | 1             | 群员QQ号 |
| display    | string | false | /   | "昵称"             | At时显示的文字，发送消息时无效，自动使用群名片 |

#### 返回
无


###  群聊AtAll消息发送函数集

* easyMirai.send.group(target).atAll

#### 请求

| 名字      | 类型     | 可选    | 默认值 | 举例                 | 说明             |
|:-------:|:------:|:-----:|:---:|:------------------:|:--------------:|
| target    | int | false | /   | 12345678 | 发送目标群聊的群号 |


#### 返回
无
