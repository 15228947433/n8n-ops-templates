# 通知配置指南

> 配置企业微信、钉钉、邮件等通知方式

---

## 企业微信机器人

### 1. 创建机器人

1. 打开企业微信 → 群聊 → 群设置 → 群机器人 → 添加机器人
2. 给机器人起个名字（如"运维告警"）
3. 复制 Webhook 地址

### 2. 在 n8n 中使用

Webhook 地址格式：`https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=YOUR_KEY`

工作流中 HTTP Request 节点配置：
- Method: `POST`
- URL: 上面的 webhook 地址
- Body (JSON):

```json
{
  "msgtype": "text",
  "text": {
    "content": "告警内容"
  }
}
```

---

## 钉钉机器人

### 1. 创建机器人

1. 打开钉钉 → 群聊 → 群设置 → 智能群助手 → 添加机器人
2. 选择"自定义"
3. 安全设置选择"自定义关键词"（填"告警"或"运维"）
4. 复制 Webhook 地址

### 2. 在 n8n 中使用

Webhook 地址格式：`https://oapi.dingtalk.com/robot/send?access_token=YOUR_TOKEN`

Body (JSON):
```json
{
  "msgtype": "text",
  "text": {
    "content": "告警内容"
  }
}
```

---

## 邮件通知

### 在 n8n 中配置 SMTP

1. n8n 左侧 → Credentials → Add Credential
2. 选择 **SMTP**
3. 填写：

| 字段 | QQ邮箱 | 163邮箱 | 阿里企业邮箱 |
|------|--------|--------|------------|
| Host | smtp.qq.com | smtp.163.com | smtp.qiye.aliyun.com |
| Port | 465 | 465 | 465 |
| SSL | 是 | 是 | 是 |
| User | 你的QQ号@qq.com | 你的邮箱 | 你的邮箱 |
| Password | 授权码 | 授权码 | 密码 |

> ⚠️ QQ邮箱和163邮箱需要在设置中开启SMTP并获取授权码，不是登录密码。

---

## 飞书机器人

### 1. 创建机器人

1. 飞书 → 群聊 → 设置 → 群机器人 → 添加机器人
2. 选择"自定义机器人"
3. 复制 Webhook 地址

### 2. 在 n8n 中使用

Body (JSON):
```json
{
  "msg_type": "text",
  "content": {
    "text": "告警内容"
  }
}
```

---

## Telegram Bot

### 1. 创建 Bot

1. 在 Telegram 搜索 `@BotFather`
2. 发送 `/newbot`，按提示创建
3. 获取 Bot Token
4. 获取你的 Chat ID（给 Bot 发消息后访问 `https://api.telegram.org/bot<TOKEN>/getUpdates`）

### 2. 在 n8n 中使用

URL: `https://api.telegram.org/bot<TOKEN>/sendMessage`

Body (JSON):
```json
{
  "chat_id": "YOUR_CHAT_ID",
  "text": "告警内容"
}
```

---

## 环境变量统一管理

建议在 n8n 的 Settings → Variables 中统一管理 webhook 地址：

| 变量名 | 值 |
|--------|-----|
| `WEBHOOK_URL` | 你常用的 webhook 地址 |

然后在工作流中引用：`={{$env.WEBHOOK_URL}}`

这样换通知渠道时只需改一处。
