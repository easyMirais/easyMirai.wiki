# 关于

## 包含的函数

### Bot同意新拉入群请求操作函数

* easyMirai.event(eventId).newBotJoinGroup(target,groupId).yes(value)

#### 请求：

| 名字      | 类型     | 可选    | 默认值 | 举例                 | 说明             |
|:-------:|:------:|:-----:|:---:|:------------------:|:--------------:|
| eventId    | int | false | /   | 1659925849400000 | 目标事件ID号 |
| target    | int | false | /   | 12345678 | 加群用户的QQ号 |
| groupId    | int | false | /   | 12345678 | 目标群聊的群号 |
| value    | int | false | /   | "同意啦啦啦啦啦～" | 打招呼消息文字 |

#### 返回

无

# 关于

## 包含的函数

### Bot拒绝新拉入群请求操作函数

* easyMirai.event(eventId).newBotJoinGroup(target,groupId).no(value)

#### 请求：

| 名字      | 类型     | 可选    | 默认值 | 举例                 | 说明             |
|:-------:|:------:|:-----:|:---:|:------------------:|:--------------:|
| eventId    | int | false | /   | 1659925849400000 | 目标事件ID号 |
| target    | int | false | /   | 12345678 | 目标好友的QQ号 |
| groupId    | int | false | /   | 12345678 | 目标群聊的群号 |
| value    | int | false | /   | "拒绝啦啦啦啦啦～" | 拒绝消息文字 |

#### 返回

无
