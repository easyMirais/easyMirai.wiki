# 关于

## 包含的函数

### 好友列表获取函数

* easyMirai.get.list.friend

#### 请求：

无

#### 返回

```json
{
  "code": 0,
  "msg": "",
  "data": [
    {
      "id": 123456789,
      "nickname": "",
      "remark": ""
    },
    {
      "id": 987654321,
      "nickname": "",
      "remark": ""
    }
  ]
}
```

### 群聊列表获取函数

* easyMirai.get.list.group

#### 请求：

无

#### 返回

```json
{
  "code": 0,
  "msg": "",
  "data": [
    {
      "id": 123456789,
      "name": "群名1",
      "permission": "MEMBER"
    },
    {
      "id": 987654321,
      "name": "群名2",
      "permission": "MEMBER"
    }
  ]
}
```

### 群成员列表获取函数

* easyMirai.get.list.member(target)

#### 请求：

| 名字      | 类型     | 可选    | 默认值 | 举例                 | 说明             |
|:-------:|:------:|:-----:|:---:|:------------------:|:--------------:|
| target    | int | false | /   | 12345678 | 获取目标群号 |

#### 返回

```json
{
  "code": 0,
  "msg": "",
  "data": [
    {
      "id": 1234567890,
      "memberName": "",
      "permission": "MEMBER",
      "specialTitle": "群头衔",
      "joinTimestamp": 12345678,
      "lastSpeakTimestamp": 8765432,
      "muteTimeRemaining": 0,
      "group": {
        "id": 12345,
        "name": "群名1",
        "permission": "MEMBER"
      }
    },
    {
      "id": 9876543210,
      "memberName": "",
      "specialTitle": "群头衔",
      "permission": "OWNER",
      "joinTimestamp": 12345678,
      "lastSpeakTimestamp": 8765432,
      "muteTimeRemaining": 0,
      "group": {
        "id": 54321,
        "name": "群名2",
        "permission": "MEMBER"
      }
    }
  ]
}
```