# 新机器部署 OpenMAIC（AI 讲课 portal）

上游 THU-MAIC/OpenMAIC；本 fork 补部署说明。
核心配置（.env.local / openmaic.yml）不在 git 里，按第 3 节现写。

## 1. 前提

- Ubuntu 22.04+，x86_64 / arm64
- Node >= 24、pnpm 10
- 2C4G 起；构建建议 >= 6G 内存或开 swap
- 零费用路线：模型与 TTS 全部指向本机端点（见第 3 节），不配付费 key

## 2. 拉代码

```bash
git clone https://github.com/bfliujinlong/OpenMAIC.git /data/apps/openmaic
cd /data/apps/openmaic && git log -1 --oneline
```

## 3. 配置（不入 git，权限 600）

`.env.local`：

```
OWNER_SINGLE_USER=true
OWNER_SINGLE_USER_ID=local
ALLOW_LOCAL_NETWORKS=true
NEXT_PUBLIC_WORKBENCH_ENABLED=true
```

最后一项不设，教材库（Knowledge base）里看不到已上传的教材。

`openmaic.yml`：

```yaml
allowUserKeys: true

providers:
  local:                      # 本机 LiteLLM :4000 或任意 OpenAI 兼容端点
    preset: openai-compatible
    baseUrl: http://127.0.0.1:4000/v1
    apiKey: sk-local
    models: [deepseek-v4.1-flash, qwen3.8-flash]

  localtts:                   # 本机 edge-tts 包装 :5055（OpenAI 兼容 /audio/speech）
    preset: openai-tts
    baseUrl: http://127.0.0.1:5055/v1
    apiKey: sk-local
    models: [tts-1, gpt-4o-mini-tts]

slots:
  llm: local:deepseek-v4.1-flash
  tts: localtts:tts-1
```

坑：数据目录 `~/.openmaic` 必须是真目录，不能是软链 —— launcher 会校验 realpath，
软链会报 `Local database records do not match` 起不来；要放到别的盘就用 bind mount
（`mount --bind` + `/etc/fstab` 一行 + unit 里 `RequiresMountsFor=`）。

## 4. 安装 + 构建

```bash
pnpm install
NODE_OPTIONS=--max-old-space-size=6144 pnpm build
```

内存小的机器不加 NODE_OPTIONS 容易 OOM（exit 137）。

## 5. 起服务（只绑 127.0.0.1:3000）

```bash
pnpm start
curl -sI http://127.0.0.1:3000/ | head -1
```

systemd user unit 参考：

```ini
[Unit]
Description=OpenMAIC on 127.0.0.1:3000
After=network-online.target

[Service]
Type=simple
WorkingDirectory=/data/apps/openmaic
Environment=NODE_OPTIONS=--max-old-space-size=2560
Environment=NEXT_TELEMETRY_DISABLED=1
ExecStart=/usr/bin/pnpm start
Restart=on-failure
RestartSec=5

[Install]
WantedBy=default.target
```

## 6. 教材

教材 PDF 与页图有版权，不入公开仓库；放在私有仓库 `bfliujinlong/livebook-textbooks`
的 Release `textbooks-v1`，步骤见该仓库 `DEPLOY.md`。
两套 portal 共用同一份资产：`/data/livebook-pdf`、`/data/livebook-pages`。
上传进 OpenMAIC 教材库：`POST /api/v1/materials`（配额 2GB / 100 本）。

## 7. 公网入口

只走 Cloudflare Tunnel 转发到 `127.0.0.1:3000`；安全组不开 80/443，服务只绑回环。

## 8. 自检

```bash
curl -s 'http://127.0.0.1:3000/api/v1/materials?limit=200' | head -c 200
```
