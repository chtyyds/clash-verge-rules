# Clash Verge Rev 地区分流配置

由 nextin-rules 地区版适配并持续优化，面向较新的 Clash Verge Rev / Mihomo，包含 44 个策略组、细分 AI 策略组、国内常用镜像站与下载 CDN 直连、微软中国与 GitHub/npm 分离，以及 `sniffer` / `tcp-concurrent` / `geo-auto-update` 引擎优化。

## 首次使用

1. 下载 https://raw.githubusercontent.com/chtyyds/clash-verge-rules/main/config.yaml 。
2. 在电脑文本编辑器中打开，找到 `proxy-providers` → `airport` → `url`，将 `https://example.com/REPLACE_WITH_YOUR_CLASH_SUBSCRIPTION` 替换为机场的 Clash / Mihomo 格式订阅地址。保留双引号可避免特殊字符问题。**不要把真实订阅地址提交到公开仓库。**
3. 在 Clash Verge Rev 的「订阅/配置」页面，新建「本地」配置并导入修改后的文件，启用该配置。这里是完整配置，不是节点订阅；客户端里已有的其他订阅不会自动注入本文件。
4. 使用规则模式，开启系统代理或服务模式 + TUN（推荐 Mihomo 原生 `mips` 栈）。端口 `7897` 可能由客户端设置覆盖。
5. 若节点无法下载，先确认订阅地址和格式正确。订阅默认经 `DIRECT` 下载；若直连无法访问，需使用可用网络完成首次下载。

## 更新

机场节点、anti-AD、国内域名/IP 规则集以及 GeoData（`geo-auto-update: true`）均配置为每 24 小时自动更新。节点组每 5 分钟健康检查，延迟容差 100ms，懒检测降低闲置组后台负担。仓库 `config.yaml` 自身更新不会自动合并到你的本地文件；需要重新下载并在本地填回订阅地址，或自行合并变更。

## 节点分组

- **9 个核心地区 × 3 类（27 组）**：香港 HK、日本 JP、美国 US、新加坡 SG、台湾 TW、韩国 KR、阿根廷 AR、土耳其 TR、马来西亚 MY（支持匹配「马来/马来西亚」简称）。每个地区分为「地区节点」「地区1.5倍率」「地区直连」，均为 `url-test` 自动测速。「地区直连」仍是代理节点，不是 `DIRECT`。空组回落 `REJECT`，不跨地区回退。
- **欧洲/其他节点（1 组）**：`url-test` 自动收录除上述 9 个地区与信息节点外的其余地区节点（如英国、俄罗斯等欧洲及其他地区）。
- **基础控制组**：`节点选择`、`手动节点`、`故障切换`。

## 网站分流

- **AI 服务细分（5 组）**：
  - `ChatGPT`：OpenAI / ChatGPT / Sora / LiveKit 语音等
  - `Google AI`：Gemini / AI Studio / NotebookLM / DeepMind / Antigravity / Google Labs / Vertex AI 等
  - `Grok`：xAI / Grok（`grok.com`、`grok.x.com`、`x.ai` 等）
  - `其他AI`：Claude / Perplexity / Copilot / Cursor / Windsurf / Poe / Midjourney / OpenRouter / 海外版字节 AI 等
  - `HuggingFace`：独立策略组（`hf-mirror.com` 已直连）
  - 以上 4 个新 AI 组默认首项为 `美国节点`（美/日/新/台/韩靠前），避免落到香港节点触发地区封锁。
  - 国内 AI 与无大陆封锁的 AI/本地模型工具（如 DeepSeek、豆包、通义、Kimi、Qoder、Ollama、LM Studio、ComfyUI、Dify 等）优先 `DIRECT`。
- **流媒体与游戏**：`YouTube`、`Netflix`、`TikTok`、`其他流媒体`（已修正上海迪士尼与亚马逊中国直连）、`Steam`（商店/社区走策略组，国服及国内下载 CDN 独立 `DIRECT` 避免游戏大流量跑代理）。
- **开发与常规服务**：
  - `GitHub / ghcr / npm` 官方源归入 `节点选择`（Copilot 优先归 `其他AI`）。
  - `微软服务` 默认 `DIRECT`，已将微软中国 / 世纪互联 Azure & Office 365 / 必应中国 / MSN 中国独立前置 `DIRECT`，即便后续将 `微软服务` 切代理也不会误伤国内域名。
  - `Apple服务` 默认 `DIRECT`；`广告与追踪` 默认 `REJECT`（基于 anti-AD）。
- **国内镜像站与直连加速源**：内置常用高校/云软件源镜像（清华/中科大/北外/交大/阿里/腾讯/华为等）、模型/代码镜像（`hf-mirror`、`modelscope`、`cnb.cool`、`gitcode`、`gitee`）、`npmmirror`、`mirrorz`、GitHub/Docker/前端 CDN 加速源及主流国内网盘下载域名 `DIRECT`。

## 引擎与 DNS 特性

- 开启 `sniffer`（HTTP / TLS / QUIC 域名嗅探，跳过 Apple Push 与米家）、`tcp-concurrent: true`、`geo-auto-update: true`。
- DNS 采用 `fake-ip` + `respect-rules: true`，国内域名（`geosite:cn`）走阿里/腾讯 DoH 直连解析，国外域名走代理 DoH（Cloudflare / Google）防污染，并内置常见 STUN / QQ 登录 / 游戏主机 `fake-ip-filter`。

## 验证与来源

已通过 Mihomo v1.19.33 内核 `verge-mihomo -t` 配置解析校验（0 重复规则，0 隐私字段）。
规则来源：MetaCubeX/meta-rules-dat；广告追踪：privacy-protection-tools/anti-AD。
