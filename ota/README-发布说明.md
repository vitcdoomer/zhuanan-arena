# OTA 发布说明（Android）

| 项 | 值 |
|---|---|
| 配置版本 | `20261206.4` |
| 通道 | `stable` |
| 发布时间 | 2026-12-06 23:11:05 |
| 游戏版本 | MCOC 52.x |
| APK | latest=`1.0.0`  min=`1.0.0` |
| 发布目标 | github |

## 变更点

新增 ko_overlay/btn_skip/arrow_up/arrow_down/claim_btn_achieve/btn_reroll_opponent/gem_icon 锚点；战斗节奏 120ms/18刀；SP3 优先；星币点位级拦截

## 客户端怎么装

面板 → 高级 → 配置更新 → 检查更新 → 下载并安装（root 必需，写 `/data/local/tmp/mcoc_auto/`）→ 重启挂机生效。

## sha256 清单

| 文件 | 大小 | sha256 |
|---|---|---|
| ota/ui.json | 25527 | `ca0cf6c72b972324422bdf2f1c0c9257bbec1e3453acde225c9d15b91ab19ed1` |
| ota/anchors.zip | 1524787 | `d3b69ec9f1be806a18c1f799da2cc9abeb0d24d36ff5d91c3467784ce12802a4` |
| ota/anchors/ 目录摘要 | 26 个文件 | `38b0e58527f6b9f04a4816150432e7a06b91914593aa221d53fcddb65357eb8b` |
| ota/manifest.json | 14376 | `0820df08de3e3b76e91c227e7ccf75be2a37134a3851273d08971dee71f80b31` |

## 锚点文件明细

| 文件 | 大小 | sha256 |
|---|---|---|
| arena_entry.png | 162323 | `1b7340be2a29be28c2ab6d0e7a3cd3e3f44fccc0dcebddf4cc2dbed35e3ab18a` |
| arena_list_tabs.png | 52907 | `0617d84bbd36fb6c26c65915390401b5855984d879633e23931cc2f599de9ffc` |
| arena_menu_title.png | 25605 | `2e19c5ae274396d6719aa7a8cf9750a1ce704757f83a36ff0a5d0bb64bd64df3` |
| arrow_down.png | 8365 | `52b09940ef50618a374bc8802a63937d5b4fd0a0e2038b69ab1ded33aa524bf8` |
| arrow_up.png | 8238 | `eb4fb4166b9e5bdf076d4f508791b85d81228614b3e525054a82ef8632045400` |
| btn_continue_series.png | 67894 | `464725101e4bb1acaeba81f4ded8c06f20a4ecc64cff910dfb79345c42b7e1fc` |
| btn_reroll_opponent.png | 85812 | `88c26eab0ba415ac547c51ee2ae2a9ab8706acba4f84d6e679b4ac4d37096321` |
| btn_skip.png | 7347 | `4a902b1fb1e9f3876aa06a864b73aa59e52ce2bee2a848d2c74f8ef3b20edbed` |
| champ_select_btn.png | 25040 | `0cf10837c3d905e6edb076dbea65f1063ba1b8a455bfd7df85f038de39632815` |
| claim_btn.png | 20184 | `78da627d20a59fb8e2219e5c3bd5c5aed0ed672eb7203e670479713e8a5d85f4` |
| claim_btn_achieve.png | 38840 | `ab8aadb343edf90da28502f18a811a36c9edf127421f0785755b3e0528bf122b` |
| defeat.png | 43248 | `7cddd481c55c4e4302a59aeb6cd5864cc1e42ef5d03489c698b95c022cb54c30` |
| fight_hud.png | 8454 | `375551abc8c578d21af1aa22c818c05afe1ee89a89873acaaa4092852e2cae3d` |
| fight_strip.png | 40515 | `e90400e26c3ab86ca2c219925481250d64595aeaacadf4a6f392187de285d19f` |
| gem_icon.png | 10416 | `42d18d37362d12102abea8e7ec60529eab32e82ffad9ed1ba515fb29249d4c20` |
| home_tab_fight.png | 16835 | `ee201ec23523d0195ef925abafb421cbf664b587dc6e8f5660cad27529a95a63` |
| home_tab_main.png | 16341 | `d11362a9c0465d283587fa6c480978d5d56f697f86e52eefc735b1708dc9821d` |
| ko_overlay.png | 135908 | `afced026949d03cfa9bd0c2cc1782a42f30fb6581c7082ad5e85aa093d941e58` |
| lineup.png | 32599 | `24baf88c4ce1e25468510d6f939a6c0a70b88cf015fc1c4de6f85aa4b0e94559` |
| loading_next.png | 135476 | `616334e1e4cadf1638dfafc162be2dc7994bb5e6bf84f3bdc8a876c0e9183b97` |
| loading_splash.png | 420495 | `892f76ccdfa6c8cfc7def991806675a13bdbb93d1f9cfe32c636d3e922707a6d` |
| reward_bar.png | 47147 | `12b6ef5bcd6ce205049178151f376704818746fa0a062c4f6185160aaa435f73` |
| series_achieve.png | 31716 | `2ed3f70b93114643f532dc4f4a28967fb2b5174ae5b1c622f79f640f078d6958` |
| series_header.png | 40831 | `5b18db84d9ab0ab6331161d48e05d7053830d76de1e05ea35883c6d8ebb0b816` |
| summary.png | 26430 | `979195059655a81886e25add00ddf30ffc12becec521313d266a53410083741c` |
| victory.png | 12595 | `69651eb054c3b5d572855b292bfb57e2ed1fc717d3443581074e70c061099803` |
