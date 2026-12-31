# rex-modules（蔡大爷自用 Rex 模块源）

个人自用 Rex 模块仓库。原作者署名保留，代码来源见下。

## 目录

- `upstream/makka-ultime-1.4.0.js` — MakkaPakka「终极聚合」原版 1.4.0 原样存档（取自 rex.778477.xyz 模块 raw）。原仓库：https://github.com/MakkaPakka518/FW
- `patched/ultime-patched-1.4.12.js` — q1azq1a/catpaw 角标补丁版 1.4.12 原样存档。来源：https://github.com/q1azq1a/catpaw
- `modules/ultime.js` — 自用正式版（基于补丁版 1.4.12，改动见文件头注释），模块 id `super_ultime_media_hub_makka`（与首页引用一致）
- `source.rex` — Rex 订阅清单，模块地址指向自有域名分发

## 订阅

在 Rex 里用订阅链接添加：

```
https://rex.700005.xyz/source.rex
```

备用（GitHub raw，国内较慢）：

```
https://raw.githubusercontent.com/CHH-8/rex-modules/main/source.rex
```

## 说明

- 终极聚合是榜单模块（TMDB/Bangumi/B站/IMDb/烂番茄/Trakt/豆瓣/FlixPatrol），不读取 Emby 影视库；能否播放由 Rex 拿 TMDB ID 匹配本地库决定。
- 更新流程：改 `modules/` 后推送到 GitHub，Cloudflare Pages 自动部署到 rex.700005.xyz，Rex 里刷新模块即可。
