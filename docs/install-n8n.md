# 安装 n8n

> 10 分钟部署你自己的 n8n 自动化平台

---

## 方式一：Docker 部署（推荐）

最简单的方式，一条命令搞定：

```bash
docker run -d \
  --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  --restart always \
  n8nio/n8n
```

访问 `http://你的IP:5678` 即可使用。

### Docker Compose 方式

```yaml
version: '3'
services:
  n8n:
    image: n8nio/n8n
    container_name: n8n
    ports:
      - "5678:5678"
    volumes:
      - n8n_data:/home/node/.n8n
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=admin
      - N8N_BASIC_AUTH_PASSWORD=你的密码
      - GENERIC_TIMEZONE=Asia/Shanghai
    restart: always

volumes:
  n8n_data:
```

保存为 `docker-compose.yml`，然后运行：

```bash
docker-compose up -d
```

---

## 方式二：npm 安装

```bash
# 安装 Node.js 18+
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# 安装 n8n
sudo npm install -g n8n

# 启动
n8n start
```

---

## 方式三：阿里云一键部署

阿里云有 n8n 预装镜像，直接创建轻量应用服务器即可：

1. 进入阿里云轻量应用服务器控制台
2. 选择应用镜像 → 搜索 n8n
3. 创建实例
4. 访问 `http://IP:5678`

---

## 初始配置

### 1. 创建管理员账号

首次访问会提示创建账号，填写邮箱和密码。

### 2. 配置环境变量

在 n8n 中设置环境变量（Settings → Variables）：

| 变量名 | 说明 | 示例 |
|--------|------|------|
| `WEBHOOK_URL` | 企业微信/钉钉 webhook | `https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=xxx` |
| `SERVER_IP` | 监控目标服务器 IP | `192.168.1.100` |
| `SSH_KEY_PATH` | SSH 密钥路径 | `/home/n8n/.ssh/id_rsa` |

### 3. 导入工作流模板

1. 点击左侧 **Workflows**
2. 点击右上角 **Import from file**
3. 选择本仓库 `workflows/` 目录下的 JSON 文件
4. 根据注释修改配置
5. 点击 **Activate** 启用

---

## 安全建议

- ⚠️ 生产环境务必配置 HTTPS（用 Nginx 反代 + Let's Encrypt）
- ⚠️ 修改默认端口，不要用 5678
- ⚠️ 设置防火墙，只允许信任 IP 访问
- ⚠️ 定期备份 n8n 数据（`/home/node/.n8n` 目录）

---

## 遇到问题？

查看 [常见问题](./faq.md) 或提 [Issue](https://github.com/15228947433/n8n-ops-templates/issues)。
