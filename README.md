<div align="center">

![盈路 EarningRouter](assets/banner.svg)

# 盈路 EarningRouter

**找到你的下一条收入路径**

把分散在几十个平台的赚钱机会、公开招募职位与参考模式汇集到一个目录里，
按地区、技能、启动成本、难度筛选，并为每条机会标注商业模式、结算方式与风险提示——
在投入时间和资金之前，先看清全貌。

### 👉 [立即打开盈路 · earningrouter.pages.dev](https://earningrouter.pages.dev)

[![在线体验](https://img.shields.io/badge/在线体验-earningrouter.pages.dev-2ea44f?style=for-the-badge)](https://earningrouter.pages.dev)
[![Cloudflare Pages](https://img.shields.io/badge/部署-Cloudflare%20Pages-f38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://earningrouter.pages.dev)
[![Cloudflare Workers](https://img.shields.io/badge/API-Cloudflare%20Workers-f38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://earningrouter-api.xiyangsuna.workers.dev/api/stats)

</div>

---

## 这是什么

盈路 EarningRouter 是一个探索全球实体与线上赚钱机会的网站：

- **机会信息分散**：资格、地区、收款条件各不相同，逐个核查成本高；
- **收入数字容易误导**：需要把「官方入口」「真实招募」「参考模式」严格分开标注；
- **门槛藏在细节里**：地区、许可、税务与保险门槛，启动前需要风险清单而不是鸡汤。

盈路把这些收进一个可筛选、可对比、可跟进的仪表盘，帮你系统地看机会、算账、防坑。

> ⚠️ 与个人学习聚合平台 LearningRouter 名称仅差一个字母，但为**两个完全不同的项目**：LearningRouter 聚合学习信息，EarningRouter（盈路）探索赚钱机会。

## 在线体验

| 入口 | 地址 |
|---|---|
| 🌐 网站（Cloudflare Pages） | **https://earningrouter.pages.dev** |
| 🔌 后端 API（Cloudflare Workers + D1） | https://earningrouter-api.xiyangsuna.workers.dev/api/stats |

打开即完整应用，无需安装，手机也能用。页面页眉实时显示**实时在线人数**与**历史访问人数**；
前端数据由 Cloudflare Workers API 从 D1 数据库返回（截至 2026-12-30，目录头条目 554 条，
明细分片按需懒加载），不是静态页面。

## 核心功能

- **多维筛选与搜索**：分类（技能接单、数字产品、电商贸易、内容创作、本地服务、实体经营等）、
  线上/线下、启动成本、适用地区、难度、数据来源，关键词搜索、排序与分页；
  筛选条件同步 URL，可复制链接分享。
- **真实项目库**：每张卡都是具体项目——作者/账号、平台、发布时间、原始链接、怎么做步骤、
  收益宣称（作者自述未核验会明确标注）、防骗提示、核验日期；
  覆盖 X / Telegram / YouTube / 小红书 / 抖音 / B站 / 知乎 / 微博 / Reddit / 即刻 /
  Hacker News / Product Hunt / GitHub 等平台。
- **热点与搞钱帖子**：热点榜与实时流、跨平台搞钱帖子聚合，标注更新时间与来源状态。
- **薅羊毛 + AI 搞钱专区**：好价/限免/免费游戏聚合，AI 新产品、可复刻应用、
  开源变现项目与每日情报四栏。
- **全网比价**：输入商品名跨渠道找同款报价，算到手价并推荐最佳渠道、给出证据；
  支持目标价/降价/补货监控。价格为抓取时点价，下单前以平台为准。
- **个人画像匹配**：填技能、地区、预算、每周时间与风险偏好（只存本地浏览器），
  每条机会给出匹配分与人话解释；没填画像不显示假分数。
- **机会对比与回本测算**：勾选 2–3 条并排对比成本、地区、难度、风险、结算与起步步骤；
  自填成本、单价与单量，算保守/中性/乐观三情景回本周期（全是用户假设，非收益承诺）。
- **行动闭环**：详情页起步步骤可打卡；收藏按「感兴趣 → 准备中 → 已申请 → 沟通中 → 已放弃」
  跟进并可写备注；画像、收藏、跟进与备注只存浏览器本地，不上传。
- **防骗与风险标注**：收入证据三档（已验证 / 作者自述 / 未核验）、防骗红旗清单常驻——
  入职付费、押金、代收转账、保证收益、索要验证码，出现任意一条先停下核验。
- **中英双语与深色模式**：整个界面可在中文/English 间切换，深色模式跟随系统或手动切换。

## 适合谁

想系统了解副业 / 自由职业 / 电商 / 内容变现等路径、愿意核验资格与成本再行动的个人。

**不适合**期待「保证赚钱」结论的人：盈路只做信息聚合与风险标注，
不保证录用、订单或任何收入；平台与作者宣传的收入数字不代表实际预期收益，
标注为作者自述的数字未经独立核验。

## 技术栈（网站侧）

- 前端：React + TypeScript + Vite，部署于 **Cloudflare Pages**
- 后端：Hono on **Cloudflare Workers**，数据存 **Cloudflare D1**
- 采集：Python 定时采集公开来源，遵守 robots.txt 与来源限流，不绕过登录/人机验证

## 关于本仓库

本仓库是盈路 EarningRouter 的**公开宣传页**，只放介绍与入口链接；
产品源码仓库为私有，不在此公开。想体验产品，直接打开：

### 👉 https://earningrouter.pages.dev

---

<div align="center">

**盈路 EarningRouter · 找到你的下一条收入路径**

[打开网站](https://earningrouter.pages.dev) · [后端 API 状态](https://earningrouter-api.xiyangsuna.workers.dev/api/stats)

</div>
