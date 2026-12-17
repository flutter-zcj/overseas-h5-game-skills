# Y8 H5游戏运营

## 目标/场景/触发/输入/完成标准
- 目标：在Y8上架UniApp H5小游戏，免费注册，广告分成收益打PayPal，面向发达国家玩家。
- 场景/触发：用户说注册、绑PayPal、传游戏、查审核/收益、分析该平台时。
- 输入：用户基本资料从`~/USER.md`直接用不反复问；游戏H5 zip包、截图、简介；密码/验证码走安全卡或用户提供验证码，不记密码原文。
- 完成标准：账号状态核对后台、PayPal绑定状态报清、游戏提交后审核状态可查；没核对不说完成。

## 网站与账号
- 网站：https://developer.y8.com
- 账号：chaojunzheng / 1250393285zcj@gmail.com
- 当前状态（2026-12-17）：已注册，工作室 State: Requested（Waiting for Approval），但未批准也能新建游戏并提交审核
- PayPal：满 $100 发发票到 developers@y8.com（无需绑定）
- 广告分成：合格广告收入50%，非独占
- 已提交游戏：Night Market Arena（In review）；Mountain Trail Tiles（In review，2026-12-17，slug mountain_trail_tiles，App ID 6b23a02cff7611d0e3559401，Game ID 302403）

## 已实测上架流程（2026-12-17 Mountain Trail Tiles）
1. 站点/账号站/上传站间歇 503 `upstream connect error ... connection timeout`；遇到 503 重试导航即可（同一次会话内多试几次通常能过）。
2. 登录：首页点 Log in（button），弹 iframe 登录窗（account.y8.com/oauth/authorize），用户接管输入账号。登录后进 /games。
3. 新建游戏：`Add New Game` 链接是 `data-turbo-frame="modal"`，直接导航 /games/new 会被 302 回 /games。必须点击该链接打开 turbo-frame#modal 弹窗，填 `#create_game_name`（输入后 dispatch input 事件，Submit 按钮才解 disabled），点 Submit，跳转 /games/<slug>/edit。
4. SDK 凭据：编辑页点 `SDK Initialization` 选项卡（锚点 #sdk-initialization，内容 JS 懒显示），读 `App ID` / `Game ID` 及初始化片段。脚本：`<script src="https://cdn.y8.com/minimal-sdk/2-0/y8.min.js" async></script>`，`var y8Sdk`（要挂到 window 供广告函数用），y8sdk.ready 里 `y8Sdk = y8.sdk(); y8Sdk.init({appId,autoLogin:true},{gameId,preloadAdBreaks:"on",sound:"on"});`，并保留 `if (window.y8 && window.y8.emitReadyEvent) window.y8.emitReadyEvent()`。
5. 构建 Y8 专用包：游戏里只能有 Y8 SDK 广告（第三方广告网络被禁止）→ 去掉 Playgama bridge / GameMonetize 脚本；局末调用 `y8Sdk.showAd({type:"next", name:"...", beforeAd:()=>dispatchEvent(new Event("blur")), afterAd:()=>dispatchEvent(new Event("focus")), adBreakDone})`.catch(...)（本游戏用 blur/focus 事件暂停与静音）。zip 根目录 index.html。
6. Basic Info：Description / Instructions 写英文；Supported Platforms 勾 Mobile（`#platform_mobile` 无 name 不提交，实际提交的是其下 radio `#platform_reach_android`(Android only) / `#platform_reach_ios`(Android & iOS)；Desktop 恒为支持且 disabled）；Game Features 按实际不勾；AI Declaration 勾 `#ai_assisted_game`（AI 辅助开发）。点 `button[form=new_item]` 的 Save Changes 保存，等跳转回 `#basic-info`。
7. Builds 选项卡：上传是跨域 iframe `https://upload.y8.com/framed-s3`（也常 503，重设 iframe.src 刷新重试）。
   - 取 frameId → `Page.createIsolatedWorld` → `Runtime.evaluate` 拿 `input[type=file]` objectId → `DOM.setFileInputFiles(files=[zip])`；上传约 5-10 秒后父页 `#item_build_url` 被写入 `https://item-cdn.y8.com/<user>/html5/<slug>/<ts>-<hash>/index.html`。
   - **页面刷新/跳走会清空 #item_build_url，必须在同一次页面会话里上传后立刻提交表单**。
   - Game scaling 选 `#item_build_scaling_mode_fit_ratio`（Scales to fit a set aspect ratio）→ 触发 change 后选 `#item_build_aspect_ratio` = 9:16（竖屏用）；填 `#item_build_dev_version`、`#item_build_patch_note`；点 `#upload-game input[type=submit][value="Add draft build"]`，提示 "Draft build saved."，Build History 出现 Build 001 Draft。
8. Media 选项卡（各槽位即传即存，显示 Draft 徽标，刷新后仍在）：
   - 必需槽与尺寸：Standard Screenshot 760×570（≤6，≤2MB）、Widescreen Screenshot 1280×720（≤6，≤5MB）、Landscape Promo 1920×1080、Portrait Promo 1080×1920、Game Card Promo 760×570、Gameplay Video 16:9 且 ≥1280×720、≥15 秒、MP4/MOV、≤50MB、连续无剪辑、从第 1 秒就是实机玩法。
   - 竖屏游戏：按官方示例从 1080×1920 实机截图裁 4:3（1080×810→760×570）和 16:9（1080×608→1280×720），不加黑边；视频同样裁剪取中段玩法（1080×608→1280×720）。本次素材在 overseas/media/y8/。
   - 上传：隐藏 input 用 CDP `DOM.setFileInputFiles`：`#media-slot-thumb-input`、`#media-slot-widescreen-input`、`#media-slot-promo-landscape-input`、`#media-slot-promo-portrait-input`、`#media-slot-promo-card-input`、`#media-gameplay-video-input`（pick 后自动 fetch 上传到 /games/<slug>/media_images）。传完等槽位文字不再有 Uploading。
9. 提审：页面 `a` 文本 `Request Review`（data-turbo-frame=modal）→ 弹窗选择 Build 001 → Submit → flash "Your game is in review. New uploads join the review..." → /games 列表 STATE 变 In review。QA 选项卡目前显示的是模板占位文字（Build 004 等），不是真实检查结果，别当证据。
10. 上传后可用 curl 校验 CDN 的 index.html 与本地 dist-y8/index.html sha256 一致、含 y8.min.js/appId/gameId。

## 注册一步步操作
1. 打开 developer.y8.com 注册弹窗
2. 第1步Nickname chaojunzheng，First name Chaojun
3. 第2步邮箱，密码安全卡设置
4. 第3步性别Male，第4步出生年月1994年3月，Finish
5. 跳转Create Studio，填Studio Name Chaojun Zheng
6. About填Solo developer building HTML5 casual puzzle and arcade games with UniApp
7. Link填https://chaojunzheng.itch.io/，同意条款提交
8. Studio Settings显示Waiting for Approval / State: Requested

## 通用规则
- 只推免费平台：需提前缴费、绑卡试用、自动续费的剔除不注册。CrazyGames已排除，不再推不上架；Skillshare、Teachable已排除。
- 只开海外不开国内（TapTap海外版独立于国内版）。不买会员/付费，不交游戏/证件除非用户明确授权。
- 传游戏：用户发H5 zip包后，按平台SDK接入（广告/桥接）、截图简介、提交审核，逐平台确认。
- 收益：广告分成达门槛打PayPal收款邮箱1250393285zcj@gmail.com。

## 成功经验
- 分步表单性别生日提前准备
- 工作室资料用itch.io主页

## 失败经验/预防
- 性别生日未提供会卡住
- 「未批准不能发游戏」已被推翻：工作室 Requested 状态下也能建游戏、传包并提交审核（2026-12-17 实测）。
- 直接打开 /games/new 被 302 回 /games，以为建不了游戏 → 必须点 Add New Game 链接走 turbo-frame modal 弹窗。
- /games/new 拿到 503 upstream connect error 是 Y8 上行超时，不是页面下线 → 重试。
- 上传 iframe（upload.y8.com/framed-s3）常返回 upstream error，或提示 Login → 重新设 iframe.src 刷新；上传成功后别刷新父页面，否则 `#item_build_url` 清空要重传。
- 状态没核对就报完成是错误；打开后台/邮件计数对上再报。
- 密码不发聊天不记原文，填安全卡；身份证号不写入技能/仓库。

## 未验证项
- 工作室批准、PayPal绑定/发票、分成未验证
- 2026-12-17 两游戏审核结果未出；竖屏裁剪媒体是否被接受未验证
- 后续纠正先复盘原因再更新本技能，失败进预防章节不混标准流程，并同步GitHub仓库。