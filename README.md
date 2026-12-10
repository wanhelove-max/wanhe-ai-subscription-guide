<div align="center">

# 2026 国内 AI 会员订阅、美服云端 Claude、KYC 认证与防风控完全开源手册

**由 WANHE AI 持续维护 · 覆盖 Claude · ChatGPT/Codex · Gemini · SuperGrok · KYC · 多模型 API 中转 · 跨境防封**  
**明码透明全系比价 · Stripe 拒付排错 · 社媒 72 小时养号 SOP · 配套 10+ 零上传开源工具**

[![实测核对](https://img.shields.io/badge/实测核对-2026--12-10B981?style=flat-square)](#七2026-持续更新日志)
[![覆盖平台](https://img.shields.io/badge/覆盖-Claude%20%7C%20ChatGPT%20%7C%20Gemini%20%7C%20Grok%20%7C%20KYC-09090B?style=flat-square)](#一2026-12-全系-ai-订阅与-kyc-透明参考矩阵)
[![AI 订阅商城](https://img.shields.io/badge/全品类商城-ai.wanhe.info-09090B?style=flat-square)](https://ai.wanhe.info/subscriptions/)
[![AI 订阅独立专站](https://img.shields.io/badge/品牌独立专站-sub.wanhe.info-C2410C?style=flat-square)](https://sub.wanhe.info/)
[![ClaudeGuard v2.1](https://img.shields.io/badge/ClaudeGuard-v2.1%20三端开源-10B981?style=flat-square)](https://github.com/wanhelove-max/wanhe-claude-guard)
[![离线 2FA](https://img.shields.io/badge/离线%202FA-0%20网络请求-0284C7?style=flat-square)](https://wanhelove-max.github.io/wanhe-offline-2fa-vault/)
[![License: MIT](https://img.shields.io/badge/License-MIT-09090B?style=flat-square)](LICENSE)

</div>

---

> **2026 年 12 月核心选型速览**
> - **日常全能办公与 Codex**：优先选 **ChatGPT / Codex Plus 免密直充（¥178/月）** 或 **1 年一次性到账年卡（¥1,880/年）**，保留原号记录、不索要密码；重度科研/Codex 可直接上 Pro 100（¥880）/ Pro 200（¥1,680）/ Pro 500（¥4,080）；
> - **Claude 稳用与彻底防封**：独享订阅 **¥399/月**（质保 30 天）｜**Claude + 纯净网络 ¥699/月（写明质保封号、封号退款）**｜**含 44 美元美服私人云端空间 ¥999/月（零本地代理网页直连）**｜**1 对 1 Claude 防封网络环境配置 ¥2,000/次（含网络）**；
> - **KYC 身份与风控认证**：明码分区定价——**东南亚 KYC ¥180/次** · **美国 KYC ¥350/次**，未通过 **100% 全额退款**；
> - **长文本/多模态性价比与实时热点**：**Gemini Pro ¥219/月**（Ultra 5x ¥899 / 20x ¥1,599）与 **SuperGrok Plus ¥99/月**（Premium ¥269 / Heavy ¥869 / Ultra ¥1,599）；
> - **轻中度调用 &amp; 0 封号**：优先选 **[多模型统一 API 中转 (`models.wanhe.info`)](https://models.wanhe.info/)**，余额永不过期，站内附 CC Switch / Magpie / Claude Code / Codex / Cursor / Cherry Studio 6 大客户端保姆级图解。

---

## 目录

1. [2026-12 全系 AI 订阅与 KYC 透明参考矩阵](#一2026-12-全系-ai-订阅与-kyc-透明参考矩阵)
2. [怎么选才不花冤枉钱？一图看懂选型决策树（Mermaid）](#二一图看懂选型决策树)
3. [高频翻车痛点与报错速查表（6 大根因 + 一键排错入口）](#三高频翻车痛点与报错速查表)
4. [网页订阅 vs 统一 API 中转：省钱拐点测算](#四网页订阅-vs-统一-api-中转省钱拐点测算)
5. [海外社媒老号与 2FA 首登 72 小时防封 SOP](#五海外社媒老号与-2fa-首登-72-小时防封-sop)
6. [本仓库完整实操文档导航与配套开源工具安装](#六本仓库完整实操文档导航与配套开源工具安装)
7. [高频排错 FAQ（10 题）](#七高频排错-faq10-题)
8. [WANHE AI 八大独立官网矩阵、Star History 与开源协议](#八wanhe-ai-八大独立官网矩阵star-history-与开源协议)

---

## 一、2026-12 全系 AI 订阅与 KYC 透明参考矩阵

| 品牌 / 服务 | 2026-12 主流透明档位 | 风控敏感度 | 核心推荐路径 | 直达入口 |
| :--- | :--- | :---: | :--- | :--- |
| **Claude 全栈稳用** | 独享 ¥399/月（30天质保）<br/>含纯净网 **¥699/月（封号退款）**<br/>美服云端空间 **¥999/月（含 44 美元美服）**<br/>1对1 防封环境配置 **¥2,000/次（含网）** | **极高** | 不折腾直接上 ¥999 美服云端；本地开发用 ¥699 含网档 + 开源 `ClaudeGuard v2.1` | [商城页](https://ai.wanhe.info/subscriptions/?q=Claude) · [专站](https://sub.wanhe.info/claude/) |
| **KYC 身份与风控认证** | 东南亚 KYC **¥180/次**<br/>美国 KYC **¥350/次** | 高 | 先核对弹窗区域再办理，**未通过 100% 全额退款** | [商城页](https://ai.wanhe.info/subscriptions/?q=KYC) · [专页](https://sub.wanhe.info/kyc/) |
| **ChatGPT / Codex** | Go ¥70 · Plus **¥178/月**<br/>Plus 1年 **¥1,880**（按月续 ¥2,080）<br/>Pro 100 ¥880 · Pro 200 ¥1,680 · Pro 500 ¥4,080 | 中 | 个人老号选免密直充保留记忆；重度 Codex 选 Pro 100/200 | [商城页](https://ai.wanhe.info/subscriptions/?q=ChatGPT) · [专站](https://sub.wanhe.info/chatgpt/) |
| **Google Gemini** | Pro **¥219/月** · Ultra 5x **¥899/月** · Ultra 20x **¥1,599/月** | 中低 | 长上下文、视频/PDF 分析、NotebookLM Plus 与 Veo 刚需 | [商城页](https://ai.wanhe.info/subscriptions/?q=Gemini) · [专站](https://sub.wanhe.info/gemini/) |
| **xAI SuperGrok** | Plus **¥99/月** · Premium **¥269/月** · Heavy **¥869/月** · Ultra **¥1,599/月** | 中低 | X 实时热点检索、深度推理与图像视频生成 | [商城页](https://ai.wanhe.info/subscriptions/?q=Grok) · [专站](https://sub.wanhe.info/grok/) |
| **多模型统一 API 中转** | 按实际 Token 计费 · **余额永不过期** | **极低（0 封号）** | 轻中度用户或需在 CC Switch / Cursor / Cherry Studio 自由切全模型 | [模型专站](https://models.wanhe.info/) |

---

## 二、一图看懂选型决策树

```mermaid
flowchart TD
    START["我的核心 AI 使用需求"] --> A["主力写代码 / Claude Code"]
    START --> B["全能日常办公 / 写作 / Codex"]
    START --> C["百万长文本 / 视频 PDF / 科研"]
    START --> D["电商主图 / 模特试穿 / 短视频带货"]
    A --> A1{"本地有无纯净住宅网？"}
    A1 -->|"不想折腾代理"| A2["¥999 美服云端 Claude 空间<br/>(含 44 美元美国独享服务器)"]
    A1 -->|"要封号退款兜底"| A3["¥699 Claude + 纯净网络<br/>+ 开源 ClaudeGuard v2.1"]
    A1 -->|"轻度调用怕封号"| API["models.wanhe.info 统一 API 中转"]
    B --> B1["ChatGPT Plus ¥178/月<br/>或年卡 ¥1,880/年（重度选 Pro 100/200）"]
    C --> C1["Gemini Pro ¥219/月 或 Ultra 5x ¥899/月"]
    D --> D1["WANHE Studio (wanhe.info)<br/>¥9.9 起按量 + studio.wanhe.info 5大免费工具"]
```

---

## 三、高频翻车痛点与报错速查表

| 报错特征 / 症状 | 最常见根因 | 官方实操排错直链 |
| :--- | :--- | :--- |
| `Your card has been declined` | 共享机房 IP 欺诈分高 / 虚拟卡 BIN 拉黑 / 账单邮编冲突 | [`docs/troubleshooting.md`](docs/troubleshooting.md) · [在线指南](https://ai.wanhe.info/troubleshoot/stripe-card-declined/) |
| `Your account has been disabled`（Claude） | 共享机场连坐 / 香港节点直连 / 代理闪断漏国内 IP | [Claude 封号排查](https://ai.wanhe.info/troubleshoot/claude-account-disabled/) · [ClaudeGuard v2.1](https://github.com/wanhelove-max/wanhe-claude-guard) |
| `We ran into an issue while signing you in` | 代理分流把鉴权域与主站拆到不同国家 / 浏览器 Cookie 脏 | [ChatGPT 登录修复](https://ai.wanhe.info/troubleshoot/chatgpt-sign-in-issue/) · [39 站分流规则](https://net.wanhe.info/rules/) |
| `Phone number already linked` / 拒接虚拟号 | 使用免费 VoIP 接码号段或号码绑定超限 | [实体卡接码排查](https://ai.wanhe.info/troubleshoot/openai-phone-verification-failed/) |
| `Account locked` / 社媒首登即限流 | 首登 5 分钟内秒改密改资料、多号共用同一指纹与出口 | [`docs/social-antiban-sop.md`](docs/social-antiban-sop.md) · [72h 养号清单](https://ai.wanhe.info/troubleshoot/social-account-locked-first-login/) |
| `Invalid authentication code` (2FA) | 电脑系统时钟偏差 > 30 秒 / 密钥混入空格或误贴备用码 | [2FA 无效排查](https://ai.wanhe.info/troubleshoot/totp-2fa-code-invalid/) · [离线 2FA 工具](https://wanhelove-max.github.io/wanhe-offline-2fa-vault/) |

---

## 四、网页订阅 vs 统一 API 中转：省钱拐点测算

- **轻度用户（日均提问 `< 15` 轮 / 翻译插件 / 偶尔代码）**：按标准单轮 2k Input + 1k Output 估算，月耗仅数美元，直接用 **[多模型统一 API 中转](https://models.wanhe.info/)** 比买包月省 60%–80%，且余额永不过期；
- **中高频用户（日均深度对话 `> 35` 轮 / 全职用 Claude Code 或 Codex）**：包月封顶性价比碾压按量 Token，推荐使用本系列开源测算工具亲自跑账：
  - ChatGPT 测算 CLI：[`chatgpt-plus-pro-daichong-2026`](https://github.com/wanhelove-max/chatgpt-plus-pro-daichong-2026)（`python scripts/gpt_plan_cost_calc.py --daily-turns 35`）
  - Claude 测算 CLI：[`claude-pro-max-daichong-2026`](https://github.com/wanhelove-max/claude-pro-max-daichong-2026)（`python scripts/claude_env_doctor.py --daily-hours 4`）

---

## 五、海外社媒老号与 2FA 首登 72 小时防封 SOP

1. **物理与网络隔离**：一号一纯净固定国家节点 + 独立浏览器 Profile，上号前先去 **[net.wanhe.info](https://net.wanhe.info/)** 验明出口纯净分 ≥ 90 且 WebRTC 0 泄露；
2. **纯本地离线取 2FA 码**：拿到 `账号----密码----邮箱----2FA密钥` 凭证，使用零网络请求的 **[WANHE Offline 2FA Vault](https://wanhelove-max.github.io/wanhe-offline-2fa-vault/)** 拆行并本地算码，绝不把密钥交给陌生网站；
3. **严格遵守 72 小时静默期**：首登前 3 天只正常浏览、轻度搜索与自然交互，**严禁首登立刻改密、换绑邮箱、改头像或群发私信**（完整清单见 [`docs/social-antiban-sop.md`](docs/social-antiban-sop.md)）。

---

## 六、本仓库完整实操文档导航与配套开源工具安装

```text
wanhe-ai-subscription-guide/
├── docs/
│   ├── chatgpt-plus-guide.md      # ChatGPT Plus / Pro 国内 4 路径开通与避坑详表
│   ├── social-antiban-sop.md      # 海外社媒老号 & 2FA 首登 72 小时养号防封 SOP
│   └── troubleshooting.md         # Stripe 拒付 / 登录异常 / Claude 封号 / 2FA 排错全集
├── README.md                      # 2026-12 全景总览手册
└── LICENSE                        # MIT License
```

```bash
# 克隆本开源手册到本地离线查阅
git clone https://github.com/wanhelove-max/wanhe-ai-subscription-guide.git
```

---

## 七、高频排错 FAQ（10 题）

1. **为什么现在很多低价拼车/黑卡号用两天就封？** 低价共享号多人同账号高并发触发风控，黑卡代充则会被支付通道拒付回滚连坐封号；核心工作账号务必选一人一号独立通道与明文质保。
2. **免密直充安全吗？会不会留存我的账号权限？** 免密直充全程不索要账号密码，一次性结账链接用完即失效，保留全部历史对话。
3. **Claude 触发 KYC 时怎么区分东南亚 ¥180 和美国 ¥350？** 联系微信顾问发送弹窗截图，先免费确认归属地区再按区办理，未通过 100% 原路退款。
4. **为什么上 Claude 前要先用 `net.wanhe.info` 验 IP？** 因为机房 ASN、香港/中国禁区路由和 WebRTC 泄露是 Claude 封号头号元凶，花 5 秒免费测一次能省下数百元封号损失。
5. **Windows / macOS / Linux 用 Claude 桌面端或 CLI 怎么防断网裸奔？** 安装免费开源的 **[WANHE-ClaudeGuard v2.1](https://github.com/wanhelove-max/wanhe-claude-guard)**。
6. **不会在 CC Switch / Magpie / Claude Code / Cherry Studio 里填中转 API 怎么学？** 去 **[models.wanhe.info](https://models.wanhe.info/)** 直接跟着红框界面截图 3 分钟配通，或微信备注 **`Models`** 领保姆级图文手册。
7. **2026-12 最新更新日志记录了哪些变化？** 同步更新 Claude 四档稳用（¥399/¥699/¥999/¥2,000）、KYC 双区明码价（¥180/¥350）、ChatGPT 6 档对齐价、WANHE-ClaudeGuard v2.1 三端发行及 `isp.wanhe.info` 企业纯净网络独立官网上线。
8. **个人没有海外信用卡怎么办理这些订阅？** 所有业务均可在 **[ai.wanhe.info/subscriptions/](https://ai.wanhe.info/subscriptions/)** 查看全规格后，直接扫码加微信人工 1 对 1 极速办理（08:00–24:00 人工在线，失败 100% 全额退）。
9. **跨境团队需要同时配齐「企业广告户 + 防封软路由 + 视觉画布 + 社媒矩阵」怎么办？** 直接访问下方 WANHE 八大独立官网矩阵，或加微信一键定制全链路组合。
10. **发现新的平台风控规则变化可以贡献 PR 吗？** 非常欢迎提交 Issue 或 Pull Request 共同维护这份开源避坑手册！

---

## 八、WANHE AI 八大独立官网矩阵、Star History 与开源协议

| 独立官网 | 域名 | 核心定位 |
| :--- | :--- | :--- |
| **WANHE AI 旗舰总站** | [ai.wanhe.info](https://ai.wanhe.info/) | 全品类 AI 订阅商城（`/subscriptions/`）、排错百科与全生态总控 |
| **WANHE Sub（AI 订阅专站）** | [sub.wanhe.info](https://sub.wanhe.info/) | Claude / ChatGPT / Gemini / Grok / KYC 独立品牌专页 |
| **WANHE Studio（视觉云官网 + 画布）** | [studio.wanhe.info](https://studio.wanhe.info/) · [wanhe.info](https://wanhe.info) | 5 大免登免费视觉工具 + 26+ 电商与短剧 AI 创作画布（¥9.9 起） |
| **WANHE Net（IP 诊断实验室）** | [net.wanhe.info](https://net.wanhe.info/) | 7 路由免费 IP/WebRTC/测速体检 + 39 站分流规则一键复制 |
| **WANHE ISP（企业纯净网络官网）** | [isp.wanhe.info](https://isp.wanhe.info/) | 6 国原生独享双 ISP 家宽、预调多 WiFi 硬件软路由与 99.95% SLA |
| **WANHE Ads（广告开户与合规）** | [ads.wanhe.info](https://ads.wanhe.info/) | Meta/TikTok/Google 1–2 日极速企业户 + 130+ 违禁词柔化雷达 |
| **WANHE Models（模型与中转）** | [models.wanhe.info](https://models.wanhe.info/) | 6 大客户端保姆级 API 接入向导 + 离线 2FA 取码 |
| **WANHE Growth（50+ 社媒增长）** | [growth.wanhe.info](https://growth.wanhe.info/) | 6 平台规范与 9:16 安全区预览 + 30 天归因与 7 阶段 CRM |

### Star History

[![Star History Chart](https://api.star-history.com/svg?repos=wanhelove-max/wanhe-ai-subscription-guide&type=Date)](https://star-history.com/#wanhelove-max/wanhe-ai-subscription-guide&Date)

### 开源协议
- 基于 **[MIT License](LICENSE)** 开源 © 2026 [WANHE AI](https://ai.wanhe.info/)。
