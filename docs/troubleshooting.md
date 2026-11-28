# 2026 AI 账号高频报错速查手册

1. **Stripe 拒付 (`Your card has been declined`)**：立即停止连续点击重试（>3 次易锁支付指纹）→ 切纯净美区节点 + 无痕窗口 → 核对账单邮编或改用免密自助直充。详见 [在线排错页](https://ai.wanhe.info/troubleshoot/stripe-card-declined/)。
2. **ChatGPT 登录报错 (`We ran into an issue while signing you in`)**：切代理为全局模式（避开香港/共享节点）→ 无痕清 Cookie → 确认未混用邮箱登录与 Google 快捷登录。详见 [在线排错页](https://ai.wanhe.info/troubleshoot/chatgpt-sign-in-issue/)。
3. **Claude 封号 (`Your account has been disabled`)**：避免在免费共享节点跳区登录；重度开发者建议直接通过统一 API 中转零封号调用 Claude。详见 [在线排错页](https://ai.wanhe.info/troubleshoot/claude-account-disabled/)。
4. **2FA 验证码提示无效 (`Invalid authentication code`)**：先同步本机系统网络时间（误差需 < 30 秒），再核对密钥为纯 Base32（A-Z, 2-7），并在新 30 秒周期开头提交。详见 [在线排错页](https://ai.wanhe.info/troubleshoot/totp-2fa-code-invalid/)。
