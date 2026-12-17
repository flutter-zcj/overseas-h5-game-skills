# Poki H5游戏运营

## 目标/场景/触发/输入/完成标准
- 目标：在Poki上架UniApp H5小游戏，免费注册，广告分成收益打PayPal，面向发达国家玩家。
- 场景/触发：用户说注册、绑PayPal、传游戏、查审核/收益、分析该平台时。
- 输入：用户基本资料从`~/USER.md`直接用不反复问；游戏H5 zip包、截图、简介；密码/验证码走安全卡或用户提供验证码，不记密码原文。
- 完成标准：账号状态核对后台、PayPal绑定状态报清、游戏提交后审核状态可查；没核对不说完成。

## 网站与账号
- 网站：https://developers.poki.com
- 账号：1250393285zcj@gmail.com（未开户）
- 当前状态（2026-12-17）：已通过 Submit your game 表单提交两款游戏（Night Market Arena 此前送审；Mountain Trail Tiles 2026-12-17 提交成功，页面 Thank you 回执），未开户，等 Poki 邮件联系
- PayPal：未绑定，需先提交游戏通过后在后台设置
- 广告分成：自带流量100%，Poki来源流量50%（研究结论，签约时核对）

## 注册一步步操作
1. 打开 developers.poki.com，点 Get started / Submit your game
2. Poki无邮箱密码注册，只有Google/Discord/GitHub登录或已有账号magic link
3. Google登录需手机批准（YouTube应用点是并输数字）
4. 登录后提示无账号，跳转游戏提交表单 developers.poki.com/guide/share
5. 表单需公司/工作室、是否注册公司、所在地、团队规模、曾上架平台
6. 还需游戏标题、简介、引擎、可玩链接或玩法视频、3张玩法截图、为什么选Poki、是否已发布、确认指南
7. 未提交，等用户提供游戏素材并明确授权再提交

## 通用规则
- 只推免费平台：需提前缴费、绑卡试用、自动续费的剔除不注册。CrazyGames已排除，不再推不上架；Skillshare、Teachable已排除。
- 只开海外不开国内（TapTap海外版独立于国内版）。不买会员/付费，不交游戏/证件除非用户明确授权。
- 传游戏：用户发H5 zip包后，按平台SDK接入（广告/桥接）、截图简介、提交审核，逐平台确认。
- 收益：广告分成达门槛打PayPal收款邮箱1250393285zcj@gmail.com。

## 成功经验
- 确认Poki是精选制，先有游戏再开户，不要硬注册
- 表单只填姓名邮箱未提交，保留进度

## 失败经验/预防
- 误以为可先注册账号，实际必须先交游戏
- 无截图/视频无法提交
- 状态没核对就报完成是错误；打开后台/邮件计数对上再报。
- 密码不发聊天不记原文，填安全卡；身份证号不写入技能/仓库。

## 未验证项
- 审核通过率、分成合同条款、PayPal门槛未验证
- UniApp H5包是否符合Poki SDK要求未验证
- 后续纠正先复盘原因再更新本技能，失败进预防章节不混标准流程，并同步GitHub仓库。

## 已实测流程：Submit your game 表单（2026-12-17，Mountain Trail Tiles 提交成功）
- 入口：https://developers.poki.com/guide/share （无需登录即可填写；页面标题 Share your game - Poki for Developers；表单提交接口 https://devs-api.poki.io/_game-submission ，成功返回 201，页面变为 "Thank you 🤟 We received your game submission! ... Your submission doesn't unlock Poki for Developers access yet."）。
- 字段全部是 React 受控组件，多数只有 id 没有 name；必须用原生 setter + dispatch input 事件赋值：`Object.getOwnPropertyDescriptor(HTMLInputElement/HTMLTextAreaElement/HTMLSelectElement.prototype,'value').set.call(el,v); el.dispatchEvent(new Event('input',{bubbles:true}));` 下拉再 dispatch change；单选/复选用 el.click()。
- 字段 id 与填写内容（Mountain Trail Tiles）：
  - user_name=Chaojun Zheng，user_email=1250393285zcj@gmail.com，team_name=Chaojun Zheng
  - registered_company 单选 value=true 点击后才会出现 company_type（必填，填 Individual proprietorship 这类简单词，不要加括号）
  - country=CN（按 option 文本 China 找 value），team_size=solo，是否上架过其他平台复选框勾 Web / browser
  - game_title=Mountain Trail Tiles，game_description=685 字符英文简介
  - game_engine=custom（纯 HTML5/canvas），submission_media_type=build（可玩链接，无登录即可打开，用 Playgama 可玩链接 https://playgama.ai/play/7zpllduxwvvque）
  - game_url=可玩链接；poki_fit≈400 字符「为什么适合 Poki」英文说明
  - screenshots 文件框 id=screenshots，用 CDP DOM.setFileInputFiles 注入 3 张玩法截图（1280×720 JPEG 最稳，<5MiB/张，accept png/jpeg/webp），页面显示 "3 of 3 screenshots selected"
  - released_elsewhere 单选 value=true 点击后出现 release_details（必填）：写单行纯文本（如 "Playgama (链接), GameMonetize (in review), Y8 (in review)"）
  - 最后勾选 "I've read the Poki Content & Brand Guidelines" 复选框
- 提交：点文本为 "Submit your game →" 的 button，等 20–40 秒（按钮变 Submitting... 再恢复）。
- 失败经验：第一次提交返回 "We could not send your submission. Please try again."（重试仍失败）。把 release_details 里的换行改成单行逗号分隔、company_type 去掉括号改为简单词后重试 → 201 成功。遇到该提示先改文本字段再重试，不要当成网络抖动无脑重试。
- 提交后状态：仅收到回执页，Poki 无后台、未开户（精选制，等邮件联系）。
- 未验证：Poki 审核周期、是否回复、通过后开户流程。
