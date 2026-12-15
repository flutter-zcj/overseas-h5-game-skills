# H5 Game Publishing Ops
## 1 目标/场景/触发/输入/完成标准
目标:把用户H5小游戏英文适配+广告SDK+上架8个海外免费平台+绑PayPal。触发:用户发game.zip说上架。输入:zip(index.html在game/子目录,截图png)。完成:逐平台报告公开/审核中/卡点,不谎报。
## 2 验证有效的流程
1.解包查title/中文字符串,zip根目录只放index.html。
2.英文适配:提取中文字符串逐条替换(标题/菜单/操作/胜负),保留玩法。
3.广告:局末end()调showAd():Playgama bridge.advertisement.showInterstitial + GameMonetize sdk.showBanner。
4.Playgama:head加bridge v2 stable脚本+bridge.initialize().then(game_ready)+playgama-bridge-config.json({});封面800x800/1080x1920/1920x1080。v1被拒,必须v2.2+。
5.GameMonetize:先建游戏拿GameId,head加SDK_OPTIONS{gameId}+api.gamemonetize.com/sdk.js;封面只jpg 512x384/512x512/512x340;PayPal已绑。
6.Y8:媒体760x570/1280x720/1920x1080/1080x1920+16秒视频;工作室未批也可提交审核;PayPal满$100发发票developers@y8.com不用绑。
7.itch.io:先验证邮箱,HTML类型,zip勾browser可玩,Public免费;PayPal在seller/payment-processors绑。
8.图片用PIL resize生成各尺寸jpg;视频ffmpeg图片loop16秒。
9.PayPal:能绑先绑,不能绑发工单(Playgama)或说明规则(Y8)。
## 3 用户整改
英文适配(海外玩家);广告必须打(赚钱);没绑PayPal都绑;Fiverr定时去掉不用管。最终:英文包+局末广告+逐平台绑/说明。
## 4 错误与预防
-封面png/尺寸不对被拒->预防:先查平台尺寸格式,批量生成jpg。
-Playgama SDK v1太旧->预防:直接v2 stable。
-GameMonetize广告刷不出Request activation禁用->预防:SDK+GameId+开局3秒+局末双调用;仍无填充请用户接管验证,不谎报已提交。
-itch邮箱未验证拦上传->预防:先查邮箱验证。
-中文包先上架->预防:先英文适配再上架。
## 未验证
GameMonetize广告验证未过;Poki/GameDistribution/GamePix/Kongregate/TapTap未上架等审核;Playgama/Y8审核结果未出;Playgama PayPal工单未回复。
## 状态2026-12-15
itch公开 https://chaojunzheng.itch.io/night-market-arena ;Playgama/Y8审核中;GameMonetize NEW卡验证。
