# 账号搭建项目包

![avatar](assets/generic-avatar.png)

这是一个可复用的账号搭建项目包。把整个仓库发给你的 AI 助手（例如 Muse），
填好 `config.example.yaml` 里的用户名、姓名和生日，助手照着 `PLAYBOOK.md`
就能自动完成整套账号搭建：邮箱、代码托管、技术社区和社交账号。
你只需要做两件事：在安全保险库密码卡上生成密码，亲自保存恢复码。

> English summary: A reusable account-setup kit. Hand this repo to your AI assistant,
> fill in the config, and it follows PLAYBOOK.md to set up the full account stack.
> You only generate passwords in the secure vault and keep recovery codes offline.

第一篇记录是 2026-12-26 的一次完整链路测试：先注册一个 Tuta Mail 邮箱，再用这个邮箱注册 GitHub，并完成邮箱验证。

> English summary: Notes from setting up a Tuta Mail mailbox and a GitHub account in an isolated browser profile, with passwords kept in a secure vault and recovery codes kept offline by the account owner.

## 结果

- Tuta Mail：免费版邮箱，收件匣登录已验证
- GitHub：免费个人账号 `lowlight-notes`，邮箱已验证，登录已验证，验证器 App 双重验证已启用
- Reddit：账号 `lowlight-notes`，邮箱已验证，登录已验证
- 两个账号都在同一个隔离浏览器分身中创建和管理，不与主账号环境混用
- 没有使用付费方案、试用转付费、付款卡或手机号

## 过程

### 1. 先准备隔离环境

注册前先确定边界：

- 一个项目/账号上下文使用一个隔离浏览器分身，cookie、缓存和登录状态不与主环境混在一起
- 只注册账号主人本人的一个账号，使用真实信息，不编造生日或身份
- 密码通过安全保险库设置和保存
- 恢复码由账号主人亲自离线保存，不存到日常使用的电脑上

### 2. 注册 Tuta Mail

选择 Tuta 的原因：免费版不需要手机号，适合作为后续账号的验证邮箱；代价是免费版容量和功能有限，六个月不登录可能被删除，而且不支持 IMAP，只能用 Tuta 自己的网页/应用。

实际步骤：

1. 选择 Free 方案
2. 用户名使用自己选定的名称，免费域名使用 `tutamail.com`
3. 确认没有其他 Tuta 免费账号，并接受服务条款
4. 通过安全保险库设置密码
5. 在恢复码画面暂停，由账号主人亲自保存恢复码
6. 进入收件匣，确认欢迎信到达、登录状态正常
7. 页面没有显示寄信审批等待通知；当时没有实际寄出测试信

踩到的一个小坑：Tuta 注册页的用户名框只接受 `@` 前面的部分。如果把完整邮箱填进用户名框，页面会提示邮件地址不正确。保存登录信息时要分清：注册页只填用户名部分，以后登录时使用完整邮箱地址。

### 3. 用 Tuta 邮箱注册 GitHub

1. 邮箱填写刚注册好的 Tuta 地址
2. 用户名填写自己选定的名称，页面显示可用
3. Country/Region 由账号主人本人选择
4. 营销邮件保持未勾选
5. 通过安全保险库设置 GitHub 密码
6. GitHub 验证信约一分钟内抵达 Tuta 收件匣
7. 在同一个隔离分身里读取验证信并完成验证
8. 打开 GitHub 个人主页确认登录状态；没有关注任何人、没有建仓库、没有发文

## 安全原则

- **密码和恢复码分开保管**：密码在安全保险库，恢复码由主人离线保存。两把钥匙不要放在同一台电脑的普通文件里。
- **验证码只用一次**：从收件匣直接填回注册页，不抄录、不截图、不进仓库。
- **不批量开号**：同一出口短时间连续注册多个大站，关联性强，容易触发风控。一个账号做完、验证完，再决定下一步节奏。
- **不用假身份**：生日、国家/地区等身份字段由账号主人确认，不按“矩阵”编造。假信息在找回账号时通常过不了验证。
- **对外动作要批准**：发帖、关注、私信都以账号主人名义发生，只执行明确批准的内容。

## 文档目录

- [01 · Tuta Mail 邮箱](docs/01-tuta-mail.md)
- [02 · GitHub 账号](docs/02-github-account.md)
- [03 · 个人资料与隐私](docs/03-profile-privacy.md)
- [04 · 双重验证（2FA）](docs/04-two-factor-auth.md)
- [05 · 安全清单](docs/05-security-checklist.md)
- [06 · Reddit 账号](docs/06-reddit.md)
- [07 · Google 账号（未完成）](docs/07-google-account.md)
- [08 · Outlook 账号（未完成）](docs/08-outlook.md)
- [09 · Proton Mail 邮箱](docs/09-proton-mail.md)
- [10 · Hacker News 账号](docs/10-hacker-news.md)
- [11 · Mastodon 账号](docs/11-mastodon.md)
- [12 · Bluesky 账号](docs/12-bluesky.md)
- [13 · Discord 账号（未完成）](docs/13-discord.md)
- [14 · Aster Mail 邮箱](docs/14-aster-mail.md)
- [变更记录](CHANGELOG.md)

## 还没做的事

- [ ] 后续研究项目
