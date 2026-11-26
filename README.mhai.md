# 民航消费者事务中心AI助手

本项目是基于 Open WebUI 的定制分支，由本项目维护者独立维护。上游基线为 Open WebUI 0.13.5，提交 `926f826eaef6179c092a936eede6c7363e425975`。版权和许可条件见 `LICENSE`、`LICENSE_HISTORY`。

## 运行离线部署包

将对应服务器架构的镜像包、`compose.mhai.yaml` 和 `mhai.env.example` 放在同一目录。以下示例适用于 Linux/amd64。

```sh
sha256sum -c SHA256SUMS
docker load -i mhai-0.13.5-linux-amd64.tar.gz
cp mhai.env.example .env.mhai
openssl rand -hex 32
```

将生成的密钥写入 `.env.mhai` 中的 `MHAI_SECRET_KEY`，并将 `MHAI_OPENAI_URL` 配置为容器可访问的内网 OpenAI 兼容服务地址。使用内网 Ollama 时，可改用 `MHAI_ENABLE_OLLAMA=true` 和 `MHAI_OLLAMA_URL`，并按需关闭 OpenAI 接口。模型和推理服务独立部署。

```sh
docker compose --env-file .env.mhai -f compose.mhai.yaml up -d --no-build --pull never
```

默认监听本机的 3000 端口。团队使用时，可通过已有内网 HTTPS 反向代理访问，并把 `MHAI_URL` 设为浏览器访问的地址。首次登录创建管理员，账号和会话保存在 Docker 数据卷。管理员连接模型后，在模型设置中给相应用户或组授予读取权限，普通用户即可选择该模型。镜像采用 Slim 变体，部署包配置适用于基础聊天。

## 从源码构建

在有网络的 Docker 构建机上运行。构建产物可用 `docker save` 导出，也可以从本仓库的 **Build mhAI offline image** 工作流下载 Linux/amd64 构建包。

```sh
docker build --build-arg USE_SLIM=true -t mhai:0.13.5 .
docker save mhai:0.13.5 | gzip -1 > mhai-0.13.5-linux-amd64.tar.gz
sha256sum mhai-0.13.5-linux-amd64.tar.gz > SHA256SUMS
```

显示名称来自 `backend/open_webui/branding.json`。当前「航」字图标是部署标识，可用中心提供的正式素材替换。离线配置关闭上游更新检查、更新弹窗和社区分享。对已有实例，社区分享以管理后台已保存的配置为准。
