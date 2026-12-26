# 常见问题速查（FAQ）

整理了 Muse 老号、Muse 助力以及配套 AI 账号使用中最常被问到的问题。

---

### Q1：Muse 注册或登录时一直收不到验证码（OTP）怎么办？
1. 先检查邮箱的「垃圾邮件 / 推广邮件」分类；
2. 避免使用容易被上游拦截的临时邮箱或小众域名邮箱，优先使用主流海外邮箱（如 Gmail / Outlook）；
3. 若短时间点击发送次数过多触发限频，建议间隔 15～30 分钟更换干净节点重试。
- 详细排查步骤见：[Muse 注册收不到验证码解决指南](https://aihaogui.com/guides/muse-register-otp?utm_source=github&utm_medium=guide&utm_campaign=muse-ai-account-guide&utm_content=faq)。

### Q2：Muse 邀请助力显示完成，但额度没到账？
常见原因有三种：
- 系统存在几分钟延迟，建议退出重登或强制刷新；
- 参与助力的账号环境（IP / 设备指纹）与主号高度重叠，被风控判定无效；
- 奖励需要手动在 **48 小时内** 点击兑换，未点击前不会自动计入可用余额。

### Q3：刚买的 Muse 老号能立刻改邮箱和密码吗？
不建议一登录就在陌生 IP 下连续修改多项安全设置。更稳妥的做法是：在固定节点下正常登录并留存一段时间，确认环境稳定后再按规范分步修改密码和绑定邮箱。

### Q4：除了 Muse，ChatGPT Plus 订阅或 OpenAI 接码失败怎么排查？
ChatGPT 支付被拒（Payment Declined）通常和发卡行风控、账单地址不匹配、节点纯净度有关；OpenAI / Codex 短信验证失败则多半是因为使用了被拉黑的虚拟号段。
- 更多相关排查文档已汇总在 [AI号柜教程中心](https://aihaogui.com/guides?utm_source=github&utm_medium=guide&utm_campaign=muse-ai-account-guide&utm_content=faq)。

### Q5：2FA（两步验证）验证码怎么方便管理？
配置 Gmail、OpenAI 或其他海外账号的 2FA 时，务必妥善保存初始密钥（Secret Key），防止换手机丢失验证器。平时调试或临时获取 TOTP 验证码时，也可使用在线工具页（如 [AI号柜 2FA 工具](https://aihaogui.com/2fa?utm_source=github&utm_medium=guide&utm_campaign=muse-ai-account-guide&utm_content=faq)）辅助核对。

---

返回首页：[README.md](../README.md)
