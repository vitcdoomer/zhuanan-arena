# OTA 发布说明

| 项 | 值 |
|---|---|
| 版本 | `20261206.2` |
| 通道 | `stable` |
| 发布时间 | 2026-12-06 18:03:41 |
| 游戏版本 | MCOC 52.x |
| 客户端 | latest=`1.0.0`  min=`1.0.0` |
| 发布目标 | github, oss |

## 变更点

冒烟测试版：修 autocrlf sha256；带客户端整包 + client_paths

## sha256 清单

| 文件 | 大小 | sha256 |
|---|---|---|
| ota/ui.json | 22131 | `418a7a960f38d393781c0cbd104ca0d6156a9082525257d678b2444e36f379ce` |
| ota/anchors/ (目录摘要) | 16 个文件 | `02075e32ac585a6eb1c62ca7e13eb9ef4cf7a83ddabb76e7b52432a3a47b571f` |
| ota/manifest.json | 8333 | `3c1d21a9d363d09117b3991a6e6149294791dd88f00715bc53c9b7026cff25ba` |
| ota/dist/zhuanan-client-20261206.2.zip | 39062117 | `0db1cc495f71b53b4108b7a6371f4aad16f850a4c7e6c3b1454d492de7078423` |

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

## 下载地址

- https://raw.githubusercontent.com/vitcdoomer/zhuanan-arena/main/ota/dist/zhuanan-client-20261206.2.zip
- https://ghfast.top/https://raw.githubusercontent.com/vitcdoomer/zhuanan-arena/main/ota/dist/zhuanan-client-20261206.2.zip

## 客户端使用

1. 下载 `zhuanan-client-20261206.2.zip`，解压到任意目录
2. 双击 `zhuanan-client.exe`（不需要装 Python）
3. 『设备』页填模拟器 adb 地址（如 `127.0.0.1:5555`）→ connect → 一键连通性自检
4. 『更新』页点『探测全部源』→『检查更新』

> 私有库注意：`raw.githubusercontent.com` 对匿名请求 404。要分发给别人必须同时推 gitee 或 OSS，
> 否则其他人只能自带 token 走 github-api 源。
