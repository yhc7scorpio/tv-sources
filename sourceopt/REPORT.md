# 源择优报告

生成时间：2027-01-02T00:46:00+00:00

## 当前生效

- **电影聚合**：`qist/tvbox` / `0825.json` — 分数 0.981
- **网络直播**：`vbskycn/iptv` / `tv/iptv4.m3u` — 分数 0.922

## 本次排名

### 电影聚合

| # | 仓库 | 详情 | 分数 |
|---|---|---|---|
| 1 | `qist/tvbox` | sites=135 spider_ok=1.00 form=single | 0.981 |
| 2 | `Lightconer/tvbox-ysc-config` | sites=48 spider_ok=0.50 form=multi | 0.854 |
| 3 | `mrgaoshuiquan/tvbox-config` | sites=52 spider_ok=1.00 form=single | 0.693 |
| 4 | `gaotianliuyun/gao` | sites=135 spider_ok=1.00 form=single | 0.617 |

> ✅ 已切换：同一源，刷新内容

### 网络直播

| # | 仓库 | 详情 | 分数 |
|---|---|---|---|
| 1 | `Supprise0901/TVBox_live` | channels=780 alive=1.0(8抽样) | 0.926 |
| 2 | `vbskycn/iptv` | channels=309 alive=0.875(8抽样) | 0.884 |
| 3 | `CCSH/IPTV` | channels=4697 alive=0.75(8抽样) | 0.836 |
| 4 | `fanmingming/live` | channels=94 alive=None(0抽样) | 0.664 |
| 5 | `YanG-1989/m3u` | channels=123 alive=0.375(8抽样) | 0.550 |
| 6 | `ngo5/IPTV` | channels=158 alive=0.0(8抽样) | 0.409 |

> ⏸ 保持不动：保持现有（新 0.926 需超过 1.060 才换）

### 本轮不可用

- `FanchangWang/tvbox_config` — dist/tvbox.json@main: 多仓 7 个子仓全部拉不到内容; dist/my.json@main: 多仓 10 个子仓全部拉不到内容
- `hkuc/tvbox-config` — url.json@main: 不是对象
- `Guovin/iptv-api` — output/result.m3u@master: 拉取失败; output/ipv4/result.m3u@master: 拉取失败; output/ipv6/result.m3u@master: 拉取失败