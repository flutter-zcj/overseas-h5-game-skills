# H5 Game Publishing Ops
## 1 目标/场景/触发/输入/完成标准
目标:把用户H5小游戏英文适配+广告SDK+上架8个海外免费平台+绑PayPal。触发:用户发game.zip说上架。输入:zip(index.html在game/子目录,截图png)。完成:逐平台报告公开/审核中/卡点,不谎报。
## 2 验证有效的流程
1.解包查title/中文字符串,zip根目录只放index.html。
2.英文适配:提取中文字符串逐条替换(标题/菜单/操作/胜负),保留玩法。
3.广告:局末end()调showAd():Playgama bridge.advertisement.showInterstitial + GameMonetize sdk.showBanner。
4.Playgama:head加bridge v2 stable脚本+bridge.initialize().then(game_ready)+playgama-bridge-config.json({});封面800x800/1080x1920/1920x1080。v1被拒,必须v2.2+。
5.GameMonetize:先建游戏拿GameId,head加SDK_OPTIONS{gameId}+api.gamemonetize.com/sdk.js;封面只jpg 512x384/512x512/512x340;PayPal已绑。验证:Verify Game完整看完SDK广告后Request activation才启用,点击后状态IN REVIEW/按钮Cancel review。
6.Y8:媒体760x570/1280x720/1920x1080/1080x1920/760x570游戏卡+16:9≥1280x720且≥15秒视频(竖屏游戏从1080x1920截图/视频裁4:3、16:9,不加黑边);工作室未批(Requested)也可建游戏提交审核;游戏内只能接Y8 SDK(y8.min.js+appId/gameId,局末y8Sdk.showAd type next),要去掉Playgama/GameMonetize;新建游戏必须点Add New Game的turbo modal(直接开/games/new会302);上传iframe upload.y8.com/framed-s3常503要刷新重试,上传后别刷新父页马上提交draft build(fit_ratio 9:16);提审点Request Review→选Build→Submit;站点间歇upstream 503重试即可;PayPal满$100发发票developers@y8.com不用绑。
7.itch.io:先验证邮箱,HTML类型,zip勾browser可玩,Public免费;PayPal在seller/payment-processors绑。
8.Poki:无单独注册/无开发者账号时Google/magic link登录会报找不到邮箱;走developers.poki.com/guide/share的Submit your game表单:公司/团队/简介/引擎/可试玩链接(itch链接)+3张截图+why fit+guidelines,提交后审核通过才解锁后台。
9.Kongregate:先提交Step1 Developer Application(游戏名/开发者/支持邮箱/简介/浏览器可玩/Freemium ads/AI声明/商店链接),无上传位,审核通过后后续步骤再上传游戏包。
10.图片用PIL resize生成各尺寸jpg;视频ffmpeg图片loop16秒。
11.PayPal:能绑先绑,不能绑发工单(Playgama)或说明规则(Y8)。
## 3 用户整改
英文适配(海外玩家);广告必须打(赚钱);没绑PayPal都绑;Fiverr定时去掉不用管;能自己默默干就自己干,确需接管一个一个来并把链接/卡片真正发给他;GameDistribution/GamePix/TapTap审核邮件到Gmail后转发QQ邮箱。最终:英文包+局末广告+逐平台绑/说明。
## 4 错误与预防
-封面png/尺寸不对被拒->预防:先查平台尺寸格式,批量生成jpg。
-Playgama SDK v1太旧->预防:直接v2 stable。
-GameMonetize广告刷不出Request activation禁用->根因实查:SDK脚本根本没插进index.html(grep gamemonetize=0),不是网络无填充。预防:打包后grep校验SDK_OPTIONS/gameId/sdk.js都在zip内index.html,再上传;修复后Verify完整看完6秒广告即启用提交。开局3秒+局末双调用保留。
-itch邮箱未验证拦上传->预防:先查邮箱验证。
-中文包先上架->预防:先英文适配再上架。
-Poki反复点Google登录无跳转->根因:尚无开发者账号。预防:先走Submit your game送审,不要反复登录。
## 未验证
Playgama/Y8/Kongregate/GameMonetize/Poki审核结果未出;GameDistribution/GamePix/TapTap账号审核未过未上架;Playgama PayPal工单未回复。
## 状态2026-12-15晚
Night Market Arena:itch已公开 https://chaojunzheng.itch.io/night-market-arena (英文版,PayPal已绑);Playgama审核中(Publishing);Y8审核中(Build002英文,In review);Kongregate开发者申请已提交审核;GameMonetize已送审IN REVIEW(id=97142,广告验证通过,PayPal已绑);Poki已通过Submit your game送审(页面Thank you,未解锁后台);GameDistribution/GamePix/TapTap海外等账号审核,未上架。

## 状态2026-12-17
Mountain Trail Tiles(英文名):Playgama Qualification(可玩链接 https://playgama.ai/play/7zpllduxwvvque,后台 id cmxr9abx3255nli0hfnb8g1ic);GameMonetize NEW(id=97660,Game ID m87cxcf8uj6rm2v2i11o1gqo395m6axy,已上传英文包/资料/封面,卡在Verify Game看广告——云主机 imasdk.googleapis.com 超时);Y8 In review(slug mountain_trail_tiles,App ID 6b23a02cff7611d0e3559401,Game ID 302403,Build 001英文包,已传6类媒体,2026-12-17提审)。