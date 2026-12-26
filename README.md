# Ocean Knowledge Hub · 海洋知识星球

<p>
  <img src="https://img.shields.io/badge/PIPELINE-AUTOMATED_INGEST-0E7490?style=flat-square&labelColor=0B1324" alt="Automated Ingest" />
  <img src="https://img.shields.io/badge/CURATION-DUAL_STAGE_AI-0369A1?style=flat-square&labelColor=0B1324" alt="Dual-Stage AI" />
  <img src="https://img.shields.io/badge/STACK-PYTHON_3.11_%2B_NODE_24_%2B_PG17-047857?style=flat-square&labelColor=0B1324" alt="Stack" />
  <a href="https://pelagos-ocean-atlas.pages.dev"><img src="https://img.shields.io/badge/POWERS-PELAGOS_3D_ATLAS-4338CA?style=flat-square&labelColor=0B1324" alt="PELAGOS" /></a>
</p>

> **English Executive Overview** — An automated open-source marine research intelligence hub indexing **222+ curated institutional, journal, and expedition records** via scheduled GitHub Actions (every 6 hours). Ships two decoupled tiers:
> 1. **Zero-API Reading Hub (`site/`)**: Python 3.11+ crawler & local reader with rule-based taxonomy, full-text search, RSS/OPML export, and explicit source-sufficiency provenance labels (zero hallucinated extrapolation).
> 2. **Full Dual-Stage AI Hotspot Engine (`engine/`)**: Customized Node 24 + PostgreSQL 17 scoring, event clustering, and editorial synthesis engine tailored across 6 interdisciplinary ocean domains, directly feeding the [PELAGOS 3D Ocean Atlas](https://pelagos-ocean-atlas.pages.dev).

---

## 中文完整说明

把海洋机构、期刊与科研团队的公开更新，收进一个能自己保存、能继续改造的海洋阅读站。本版使用你提供的独立公开仓库 [ocean-pool](https://github.com/liutianbabushuijue-web/ocean-pool)：GitHub 保存代码和公开来源资料，本机浏览器负责阅读，不依赖 stepx。

这个仓库交付两部分：

**10月25日更新：** `engine/` 已按“海洋知识星球”的科研突破、生态、中国发展、实际应用和公众服务定位重新定制。新增六个跨学科专题与一条实测中文自动来源。完整热点站的本机预览入口是 http://127.0.0.1:3000/；8765仍是资料阅读页。两者能力、运行条件、评分边界和待站长决定事项见 [热点站定制说明](docs/HOTSPOT_CUSTOMIZATION.md)。

| 部分 | 你能得到什么 | 需要什么 |
| --- | --- | --- |
| 中文阅读站：site/ | 中文标题与整理段落、原文链接、规则分类、搜索和本机收藏；输出中文 RSS 与原始来源 OPML | Python 3.11+；采集更新时需要网络，无模型密钥 |
| 完整引擎：engine/ | 继承并定制的 AIHOT 完整源码：后台、两次评分、中文写作、事件归组、热点和刊物 | Node >=24.22.1、PostgreSQL 17、模型服务与持续运行环境 |

**本轮已由聊天中的 AI 助手完成中文整理。** 当前222条资料都有中文标题与一段概括：44条依据论文摘要，67条依据来源节选，111条只有标题，已明确标注资料不足。采集器和阅读页不调用外部模型 API；这批中文结果不等于 AIHOT 的两次选稿评分或科学事实核验。新增或内容变化的资料进入待整理队列，不会自动翻译，详见 [中文整理怎么运行](docs/CHINESE_READING.md)。

## 先在自己电脑上看

1. 安装 Python 3.11 或更新版本。
2. 解压完整仓库，双击根目录的 **打开海洋阅读.cmd**。
3. 浏览器打开本机阅读站。窗口运行期间可阅读，关闭时在窗口按 Ctrl+C。

入口脚本立即打开已有资料，启动只监听本机的 http://127.0.0.1:8765/；重复打开会复用当前项目的阅读窗口。不是登录后台，也没有购买或付款步骤。想收取新资料时，双击 **更新订阅.cmd**，结束后刷新阅读页。如果某些来源暂时失败，页面保留能用的旧资料，并展示上次成功时间。不要直接双击 site/index.html：浏览器通常不允许它从本地文件读取 data.json。

## 保存到自己的 GitHub

目标仓库为 [liutianbabushuijue-web/ocean-pool](https://github.com/liutianbabushuijue-web/ocean-pool)，已核对为 **Public**，按你最新选择使用公开仓库。完整项目已上传，首轮 [GitHub 更新流程](https://github.com/liutianbabushuijue-web/ocean-pool/actions/runs/40107030865) 已实际通过测试、采集及资料写回；后续更新见 [GitHub 日常使用](docs/GITHUB_GUIDE.md)。本机文件夹名 ocean-knowledge-hub 可以保留，不影响远端仓库名称。

- 打开仓库的 **Actions → Refresh ocean sources → Run workflow**，可手动刷新。
- 首次上传及默认分支上的采集脚本、信源配置、测试或更新流程变更，也会触发一次更新；生成资料的写回不会循环触发。
- 更新流程保存到默认分支后，计划每6小时的第27分钟尝试运行；对应北京时间约 02:27、08:27、14:27、20:27。
- 生成的数据会由同一个官方 github-actions[bot] 提交回仓库，而不是随着临时运行机器消失。
- 当前阅读入口仍在本机，Pages 发布流程默认关闭；公开仓库不会自动发布阅读网站。后续需要网页分享时，再单独启用发布。

GitHub 的定时任务可能排队、延迟或被丢弃；公开仓库60天无活动还可能停用计划任务。它适合定期阅读资料，不承诺实时更新。[官方调度说明](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)

代码上传和首轮 Actions 更新已经验收；Pages 发布任务按预期跳过，当前没有发布在线阅读网站。阅读仍从本机入口打开，后续定时运行以实际 Actions 记录为准。

## RSS 在哪里

把 [海洋中文 RSS 订阅](https://raw.githubusercontent.com/liutianbabushuijue-web/ocean-pool/main/site/feed.xml) 加入自己的 RSS 阅读器，就能读取本项目已整理的中文资料；不需要先发布阅读网站。也可以把 OPML 文件导入阅读器，直接订阅各原始来源。

RSS 既是输入，也可以是输出：

- **输入**：机构或期刊提供 RSS/Atom，本项目定期读取；Crossref 则是另一类接口输入。
- **输出**：site/feed.xml 把已完成中文整理的资料输出为一个中文订阅流，最多保留最新200条；待整理原文不会混入。
- **来源打包**：site/ocean-sources.opml 是来源目录，阅读器导入后可以直接订阅其中的 RSS 来源。OPML 本身不是新闻流，Crossref 和外部脚本源不会伪装成 RSS。

中文 RSS 通过公开仓库的原始 XML 文件提供，项目主页指向本仓库；它是可订阅的数据文件，不是已经发布的阅读网站。GitHub 更新资料并写回文件后，阅读器可以取得更新；新增资料仍需完成中文整理才会进入中文RSS。详见 [RSS、信源与资料边界](docs/SOURCES_AND_RSS.md)。

## 卡兹克的 AIHOT，海洋版保留了什么

AIHOT 不是单纯“抓 RSS 再展示”。它的核心是采集之后的一整套编辑流程：预筛、独立评分两次、中文写作、归组为事件、按独立来源计算热点，再编排日报。每一步对应的源码、提示词和本版的调整，见 [从原版到海洋版的代码地图](docs/AIHOT_MAP.md)。

海洋定制已包含31个信源配置、8个领域类别、29份提示词。**配置数量不等于抓取成功数量**：其中5个中文 external 来源需要另外的采集任务。当前精选门槛仍是未校准起点，不能据此承诺选稿准确率。

上游是 [KKKKhazix/AIHOT](https://github.com/KKKKhazix/AIHOT)。上游开源的是引擎和18个公开示例来源，不包含原站真实信源名单、运营数据库或所有私有运营功能。engine/ 是继承的海洋定制快照，不声称与上游某一提交逐字相同。

## 文件怎么找

| 位置 | 用途 |
| --- | --- |
| [入门说明](docs/START_HERE.md) | 不懂代码也能看明白两种运行方式 |
| [GitHub 日常使用](docs/GITHUB_GUIDE.md) | 手动更新、定时流程、发布与常见故障 |
| [AIHOT 代码地图](docs/AIHOT_MAP.md) | 完整编辑流程及海洋定制位置 |
| [信源与 RSS](docs/SOURCES_AND_RSS.md) | 资料从哪里来、如何导入导出 |
| [中文整理怎么运行](docs/CHINESE_READING.md) | 依据类型、提示词、中文结果和新增资料队列 |
| [本轮交付与验收](docs/ACCEPTANCE.md) | 实际资料、测试结果及尚未开启的功能 |
| config/sources.json | 轻量版信源与站点设置 |
| scripts/refresh.py | 无第三方依赖的轻量更新器 |
| site/ | 直接部署的静态阅读站和生成资料 |
| engine/ | 完整的海洋定制 AIHOT 源码 |
| ocean-pack/、tools/ | 先前海洋扩展、运维工具与操作记录 |

代码沿用 MIT 许可证，并保留原作者版权。资讯、摘要、图片和机构标识仍按各自来源的条件使用；代码开源不等于可以任意再分发原文。[许可证与来源说明](NOTICE)

