# Bounty Board H5游戏运营

## 目标/场景/触发/输入/完成标准
- 目标：在 Bounty Board Arcade 上架 H5 小游戏，90% 广告分成赚钱。
- 场景/触发：用户说注册/投稿 Bounty Board、查审核、绑收款时。
- 输入：游戏 zip（index.html 在根目录）或链接、16:9 封面、≥100词英文介绍、操作说明；密码走安全卡。
- 完成标准：注册完成、投稿进审核、审核结果邮件/后台可查。

## 网站与账号
- 网站：https://www.bountyboard.gg/arcade/submit ；注册 https://www.bountyboard.gg/signup
- 账号：Studio 账号 Chaojun Zheng / 1250393285zcj@gmail.com，资料页 https://www.bountyboard.gg/profile/chaojun-zheng
- 当前状态（2026-12-19）：Night Market Arena 已投稿，In review
- MCP 入口（页面提及，未连接未验证）：https://www.bountyboard.gg/api/mcp

## 注册一步步操作
1. 打开 signup，填姓名、邮箱、年龄（必填，按出生日期算）、密码（安全卡）
2. 邮箱 6 位验证码验证
3. 进 Studio 账号核对资料页

## 发布游戏
1. 提交页上传 zip（确认 index.html found）或填链接，上传 16:9 封面
2. 英文介绍≥100词（实测扩到146词），填键盘/触摸操作，选分类 Action/Arcade/Indie/Single-player/Multiplayer，开 Phone & tablet
3. 提交后状态 In review / Pending review，一般 2 个工作日，邮件通知结果
- 已投稿：Night Market Arena https://www.bountyboard.gg/game/night-market-arena
- 上传限制：单文件64MB、总250MB、160个文件；开始不用接 SDK

## 收益/分成/打款
- 符合资格的 studio 拿 90% 已结算广告收入，月结 Stripe，$50 起付
- 中国 Stripe 收款未验证，审核通过后先核实收款再承诺赚钱

## 成功经验
- zip+封面+长介绍一次提交成功进审核

## 失败经验/预防
- 启动检查警告：包加载时抛 1 个未捕获 Script error（疑似 Playgama/GameMonetize SDK 在站外调用），仍可提交但审核员会看是否影响游玩；被拒先修包（去掉站外 SDK 调用）再经用户同意重投
- 新平台流量未知，不要承诺收益

## 未验证项
- 审核结果、Stripe 中国收款、实际广告收入均未验证

## 通用规则
- 只推免费平台：需提前缴费、绑卡试用、自动续费的剔除，不注册不推荐。CrazyGames、Skillshare、Teachable 已排除。
- 需要 Facebook 的平台剔除（用户 2026-12-19 明确要求），不要再推/推进，包括 Facebook Instant Games。
- 只开海外不开国内。不买会员/付费，不交源码/证件除非用户明确授权。
- 密码/验证码走安全卡或用户提供，不记值、不发聊天、不写入技能/仓库。
- 查审核状态要进系统后台核对，不能只查邮箱就下结论；状态没核对不说完成。
- 需要等邮件回复的平台盯着，有回复中英文对照发到 QQ 邮箱 1250393285@qq.com。

## 更新规则
- 后续纠正/新结果先复盘原因再更新本技能，失败进预防章节不混标准流程，并同步 GitHub 仓库。
