# n8n 运维自动化工作流模板 🔄

> 把传统运维脚本变成可视化工作流，让不会写代码的人也能自动化运维任务。

[![n8n](https://img.shields.io/badge/n8n-latest-orange.svg)](https://n8n.io)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![中文](https://img.shields.io/badge/中文-文档-blue.svg)](./docs/)

---

## 🎯 这是什么？

一套开箱即用的 **n8n 工作流模板**，把常见的运维自动化任务（巡检、告警、备份、报告等）做成可视化工作流，**不需要写代码**就能用。

适合：
- 🏢 中小企业 IT 管理员（不会写脚本但需要自动化）
- 👨‍💻 运维工程师（想从脚本迁移到可视化工作流）
- 🔧 自由职业者（给客户搭建运维自动化方案）

---

## 📦 包含的工作流

| # | 工作流 | 功能 | 难度 | 文件 |
|---|--------|------|------|------|
| 1 | 🖥️ 服务器健康巡检 | 定时检查 CPU/内存/磁盘，异常发通知 | ⭐ | `01-server-health-check.json` |
| 2 | 🔒 SSL 证书到期监控 | 检查证书剩余天数，30天内告警 | ⭐ | `02-ssl-expiry-monitor.json` |
| 3 | 📊 每日运维日报 | 自动采集数据，生成报告发邮箱 | ⭐⭐ | `03-daily-ops-report.json` |
| 4 | 💾 数据库自动备份 | 定时备份 MySQL/PostgreSQL 到云存储 | ⭐⭐ | `04-db-auto-backup.json` |
| 5 | 🚨 服务宕机告警 | 监控 HTTP 端口，挂了立刻通知 | ⭐ | `05-service-down-alert.json` |
| 6 | 📝 日志异常检测 | 分析日志关键词，异常自动告警 | ⭐⭐ | `06-log-anomaly-detect.json` |
| 7 | 🧹 磁盘空间清理 | 磁盘使用率超阈值，自动清理旧文件 | ⭐ | `07-disk-auto-cleanup.json` |
| 8 | 📈 月度运维统计 | 汇总月度数据，生成可视化报告 | ⭐⭐⭐ | `08-monthly-stats.json` |

---

## 🚀 快速开始

### 前提条件
- 一个运行中的 n8n 实例（[安装指南](./docs/install-n8n.md)）
- 目标服务器开启 SSH（部分工作流需要）

### 使用步骤

```bash
# 1. 克隆仓库
git clone https://github.com/15228947433/n8n-ops-templates.git
cd n8n-ops-templates
```

1. 打开 n8n 控制台
2. 点击 **Import from file**
3. 选择 `workflows/` 目录下的 JSON 文件
4. 根据注释修改配置（服务器地址、通知方式等）
5. 激活工作流

### 配置说明

每个工作流开头都有配置注释，只需修改：
- **服务器信息**：IP、端口、SSH 密钥路径
- **通知方式**：企业微信/钉钉/邮件 webhook
- **阈值设置**：CPU 告警阈值、磁盘告警阈值等

---

## 📖 详细文档

- [安装 n8n](./docs/install-n8n.md) — 10 分钟部署你自己的 n8n
- [通知配置](./docs/notification-setup.md) — 对接企业微信/钉钉/邮件
- [从脚本迁移到 n8n](./docs/migrate-from-scripts.md) — 把 Shell/Python 脚本转成工作流
- [常见问题](./docs/faq.md)

---

## 💡 设计理念

**为什么用 n8n 而不是写脚本？**

| 维度 | Shell 脚本 | n8n 工作流 |
|------|-----------|-----------|
| 上手门槛 | 需要会写代码 | 拖拽即可 |
| 可视化 | 无 | 流程图一目了然 |
| 调试 | 加 echo | 节点级调试 |
| 复用 | 复制粘贴 | 导出 JSON 即可 |
| 协作 | 看不懂别人的 | 流程图人人能看 |
| 集成 | 自己写 API 调用 | 内置 400+ 集成 |

**核心价值：** 让运维自动化从"程序员专属"变成"人人都能用"。

---

## 🔗 相关项目

- [ops-scripts](https://github.com/15228947433/ops-scripts) — 传统 Shell/Python 运维脚本工具包
- [docker-compose-templates](https://github.com/15228947433/docker-compose-templates) — Docker Compose 模板集

---

## 📄 许可证

MIT License — 自由使用、修改、分发。

---

## ⭐ Star History

如果这些模板帮到了你，请给个 Star！⭐

_持续更新中 — 欢迎提 Issue 和 PR。_
