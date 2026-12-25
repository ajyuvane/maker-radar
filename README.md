# MAKER·RADAR — 创意 DIY 小项目雷达

ESP32 / 单机 / PCB / 创客 DIY 开源项目聚合站。暗底终端风，支持标签筛选和关键词搜索。
线上：https://maker-radar.ajyu-jiadan.workers.dev/

参考 [prompt-shelf](https://github.com/ajyuvane/prompt-shelf) 的做法：Astro 纯静态 + Cloudflare Workers assets 托管，无 Worker 脚本入口。

## 数据

- `src/items.json`，每条字段：

| 字段 | 含义 |
| --- | --- |
| `title` | 项目标题（保持原文语言） |
| `channel` | 来源渠道徽章，如 `OSHWHUB` / `GITHUB` |
| `author` | 作者 |
| `time` | 项目发布/最近更新时间（ISO 8601，UTC） |
| `desc` | 一句话中文说明 |
| `url` | 真实链接（收录前必须人工点开核验） |
| `tags` | 标签数组，用于筛选 |

铁律：只收真实项目，每条链接先点开验证再入库；某班次没有新项目就一句话回报，不凑数。

## 频道规划

抓取管线后续班次接入，当前为种子数据班次（2026-12-25，10 条）：

- [ ] X（twitter-cli，搜 DIY / ESP32 相关真人项目推文）
- [ ] GitHub Trending API / GitHub 搜索
- [x] 立创开源广场 oshwhub 项目页（首批种子主要来源，热门工程逐条人工核验）
- [ ] Hackaday RSS：<https://hackaday.com/feed/>
- [ ] r/esp32 RSS：<https://www.reddit.com/r/esp32/.rss>
- [ ] CNX Software RSS：<https://www.cnx-software.com/feed/>

## 本地开发

```bash
npm install        # postinstall 会自动 astro build
npx astro dev      # 本地预览
./node_modules/.bin/astro build   # 构建（PATH 里没有 npm 时用它）
```

## 部署

- `wrangler.jsonc` 只配 assets（`./dist`），无 Worker 脚本入口。
- 首次部署用本机 wrangler OAuth：`npx wrangler deploy`，worker 名 `maker-radar`。
- 若后续在 Cloudflare dash 里把仓库接到 Workers Builds，push main 即自动部署（构建命令留空，靠 `package.json` 的 postinstall）。注意：wrangler OAuth token 没有 Workers Builds 权限，连仓库要去 dash。
- 域名 `diy.ajyu.cc` 由 Alma 侧绑定。
