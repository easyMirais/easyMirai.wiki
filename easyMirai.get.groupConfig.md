# 关于

## 包含的函数

### 群设置获取函数

* easyMirai.get.groupConfig(target)

#### 请求：

| 名字      | 类型     | 可选    | 默认值 | 举例                 | 说明             |
|:-------:|:------:|:-----:|:---:|:------------------:|:--------------:|
| target    | int | false | /   | 12345678 | 目标群号 |

#### 返回

```json
{
  "name": "群名称",
  "announcement": "群公告",
  "confessTalk": true,
  "allowMemberInvite": true,
  "autoApprove": true,
  "anonymousChat": true
}
```