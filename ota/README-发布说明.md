# OTA 发布说明（Android）

| 项 | 值 |
|---|---|
| 配置版本 | `20261206.3` |
| 通道 | `stable` |
| 发布时间 | 2026-12-06 18:17:38 |
| 游戏版本 | MCOC 52.x |
| APK | latest=`1.0.0`  min=`1.0.0` |
| 发布目标 | github, gitee |

## 变更点

Android OTA：anchors.zip + ui.json；修 autocrlf 字节一致

## 客户端怎么装

面板 → 高级 → 配置更新 → 检查更新 → 下载并安装（root 必需，写 `/data/local/tmp/mcoc_auto/`）→ 重启挂机生效。

## sha256 清单

| 文件 | 大小 | sha256 |
|---|---|---|
| ota/ui.json | 22131 | `418a7a960f38d393781c0cbd104ca0d6156a9082525257d678b2444e36f379ce` |
| ota/anchors.zip | 1005037 | `f50c076395ede33c14437bba3a9bd83a87193357293b86e0884d137bee19f559` |
| ota/anchors/ 目录摘要 | 16 个文件 | `02075e32ac585a6eb1c62ca7e13eb9ef4cf7a83ddabb76e7b52432a3a47b571f` |
| ota/manifest.json | 9371 | `2eb04bb9982829faa05472717983238f2521dc05c665db85495cea92e09aa358` |

## 锚点文件明细

| 文件 | 大小 | sha256 |
|---|---|---|
| arena_entry.png | 162323 | `1b7340be2a29be28c2ab6d0e7a3cd3e3f44fccc0dcebddf4cc2dbed35e3ab18a` |
| arena_list_tabs.png | 52907 | `0617d84bbd36fb6c26c65915390401b5855984d879633e23931cc2f599de9ffc` |
| arena_menu_title.png | 25605 | `2e19c5ae274396d6719aa7a8cf9750a1ce704757f83a36ff0a5d0bb64bd64df3` |
| champ_select_btn.png | 25040 | `0cf10837c3d905e6edb076dbea65f1063ba1b8a455bfd7df85f038de39632815` |
| defeat.png | 43248 | `7cddd481c55c4e4302a59aeb6cd5864cc1e42ef5d03489c698b95c022cb54c30` |
| fight_hud.png | 8454 | `375551abc8c578d21af1aa22c818c05afe1ee89a89873acaaa4092852e2cae3d` |
| fight_strip.png | 40515 | `e90400e26c3ab86ca2c219925481250d64595aeaacadf4a6f392187de285d19f` |
| home_tab_fight.png | 16835 | `ee201ec23523d0195ef925abafb421cbf664b587dc6e8f5660cad27529a95a63` |
| home_tab_main.png | 16341 | `d11362a9c0465d283587fa6c480978d5d56f697f86e52eefc735b1708dc9821d` |
| lineup.png | 32599 | `24baf88c4ce1e25468510d6f939a6c0a70b88cf015fc1c4de6f85aa4b0e94559` |
| loading_splash.png | 420495 | `892f76ccdfa6c8cfc7def991806675a13bdbb93d1f9cfe32c636d3e922707a6d` |
| reward_bar.png | 47147 | `12b6ef5bcd6ce205049178151f376704818746fa0a062c4f6185160aaa435f73` |
| series_achieve.png | 31716 | `2ed3f70b93114643f532dc4f4a28967fb2b5174ae5b1c622f79f640f078d6958` |
| series_header.png | 40831 | `5b18db84d9ab0ab6331161d48e05d7053830d76de1e05ea35883c6d8ebb0b816` |
| summary.png | 26430 | `979195059655a81886e25add00ddf30ffc12becec521313d266a53410083741c` |
| victory.png | 12595 | `69651eb054c3b5d572855b292bfb57e2ed1fc717d3443581074e70c061099803` |
