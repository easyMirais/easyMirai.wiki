# 关于

## 包含的函数

### Bot资料获取函数

* easyMirai.get.proFile.bot

#### 请求：

无

#### 返回

```json
{
  "nickname": "nickname",
  "email": "email",
  "age": 18,
  "level": 1,
  "sign": "mirai",
  "sex": "UNKNOWN"
}
```

### 好友资料获取函数

* easyMirai.send.friend(target).plan(value)

#### 请求：

| 名字      | 类型     | 可选    | 默认值 | 举例                 | 说明             |
|:-------:|:------:|:-----:|:---:|:------------------:|:--------------:|
| target    | int | false | /   | 12345678 | 目标好友的QQ号 |

#### 返回

```json
{
  "nickname": "nickname",
  "email": "email",
  "age": 18,
  "level": 1,
  "sign": "mirai",
  "sex": "UNKNOWN"
}
```

### 群员资料获取函数

* easyMirai.get.proFile.member(value, target)

#### 请求

| 名字      | 类型     | 可选    | 默认值 | 举例                 | 说明             |
|:-------:|:------:|:-----:|:---:|:------------------:|:--------------:|
| target    | int | false | /   | 12345678 | 目标群聊的群号 |
| value    | int | false | /   | 1             | 群员QQ号 |

#### 返回

```json
{
  "nickname": "nickname",
  "email": "email",
  "age": 18,
  "level": 1,
  "sign": "mirai",
  "sex": "UNKNOWN"
}
```

### 用户资料获取函数

* easyMirai.get.proFile.user(target)

#### 请求：

| 名字      | 类型     | 可选    | 默认值 | 举例                 | 说明             |
|:-------:|:------:|:-----:|:---:|:------------------:|:--------------:|
| target    | int | false | /   | 12345678 | 目标用户的QQ号 |

#### 返回

```json
{
  "nickname": "nickname",
  "email": "email",
  "age": 18,
  "level": 1,
  "sign": "mirai",
  "sex": "UNKNOWN"
}
```

