# 常见问题 ❓

---

## Q1: n8n 支持哪些系统？

n8n 支持：
- Linux（推荐 Ubuntu 20.04+）
- macOS
- Windows（通过 Docker）
- Docker（推荐）

最低配置：1核 CPU、512MB 内存、1GB 磁盘。

---

## Q2: 导入工作流后报错怎么办？

常见原因：
1. **节点版本不匹配** — 更新 n8n 到最新版
2. **缺少凭据** — 在 Settings → Credentials 中添加对应的凭据
3. **API 变更** — 检查第三方 API 是否更新了接口

具体步骤：
1. 打开出错的节点
2. 查看错误信息
3. 检查配置是否正确

---

## Q3: 工作流怎么定时执行？

1. 打开工作流
2. 点击 Schedule Trigger 节点
3. 设置时间（每天、每小时、自定义 cron）
4. 点击右上角的 Active 开关激活

激活后会自动按计划执行。

---

## Q4: 怎么对接企业微信/钉钉通知？

参考 [通知配置指南](./notification-setup.md)。

简单说：
1. 在企业微信/钉钉创建一个机器人
2. 拿到 Webhook URL
3. 在 n8n 工作流中用 HTTP Request 节点 POST 到这个 URL

---

## Q5: 数据安全吗？

自建 n8n 的数据存储在你自己的服务器上：
- 默认用 SQLite（`~/.n8n` 目录）
- 生产环境建议用 PostgreSQL
- 定期备份 `~/.n8n` 目录

---

## Q6: 可以同时跑多个工作流吗？

可以。n8n 支持多个工作流并行执行。
建议至少 2核 CPU、2GB 内存。

---

## Q7: 工作流执行失败了怎么排查？

1. 打开 n8n → Executions
2. 找到失败的执行记录
3. 点击查看，会显示哪个节点出错、错误信息
4. 修复后重新执行

---

## Q8: 怎么备份 n8n？

```bash
# 停止 n8n
docker stop n8n

# 备份数据目录
tar czf n8n-backup-$(date +%Y%m%d).tar.gz ~/.n8n

# 启动 n8n
docker start n8n
```

建议每天备份一次，加到 crontab 里。

---

## Q9: 可以用中文吗？

n8n 界面目前只支持英文，但：
- 节点名称可以用中文
- 工作流名称可以用中文
- 数据内容不限语言

---

## Q10: 怎么升级 n8n？

```bash
docker pull docker.m.daocloud.io/n8nio/n8n:latest
docker stop n8n
docker rm n8n
# 用原来的 docker-compose.yml 重新启动
cd /path/to/n8n && docker compose up -d
```

数据不会丢失（在 volume 里）。
