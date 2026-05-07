---
type: project
parent: [[projects/yanibest/_index]]
tags: [sourcing, log]
created: 2026-04
updated: 2026-05-07
---
# Sourcing 执行日志

> 每日 sourcing 执行记录：找到几家、关键词、Sheet 行号、状态。累计已入库 15 家（2026-05-06 至 2026-05-07）。

## State (累计)
- **总入库：** 15 家
- **已发邮件：** 5 家（2026-05-06 批次）
- **待发送：** 10 家（2026-05-07 批次）
- **回复中：** 0
- **转化中：** 0

## Open Threads
- [ ] 2026-05-07 这 10 家 — 写邮件 + 发送
- [ ] 2026-05-06 这 5 家 — 监控回复（已超 24h 无回复，考虑跟进）

## See Also
- [[sourcing-strategy]]
- [[outreach-tracker]] — 高价值线索单独追踪

---

## Timeline

### 2026-05-07

**搜索过程：**
- 关键词轮换："hair boutique" + city, "natural hair boutique" + city, "hair product boutique" + city
- 覆盖城市：NYC, LA, Chicago, Atlanta, Seattle, Denver, Austin, Philadelphia, Houston, Portland
- 搜索来源：Google Maps + Google Search + 商家官网

**候选池 → 筛选过程：**
| 候选商家 | 保留/筛除 | 原因 |
|---------|----------|------|
| Queen_B_Of_Hair - Brooklyn, NY | ✅ 保留 | 头发接发精品店，有公开 email，评分高 |
| Gloss_Brooklyn - Brooklyn, NY | ✅ 保留 | 发品 boutique + salon，完美匹配 |
| GreenGold_Hair_and_Body - Sandy Springs, GA | ✅ 保留 | 清洁美容精品店，有发品线 |
| In_Style_Boutique_and_Hair - Franklin Square, NY | ✅ 保留 | 头发 boutique，email 公开 |
| Bodhi_Hair_Boutique - Lafayette Hill, PA | ✅ 保留 | 头发 boutique，费城地区 |
| Zara_Jo_Beauty_Supply - Seattle, WA | ✅ 保留 | 黑人民族 beauty supply |
| AFROFAMILIA - Chicago, IL | ✅ 保留 | 发品 boutique，Curl 相关 |
| Legacy_Hair_and_Beauty_Supply - US | ✅ 保留 | beauty supply，覆盖面广 |
| Smart_Hair_Studio - Brooklyn, NY | ✅ 保留 | 有机发品 boutique |
| Blessed_Beauty_Lounge - Denver, CO | ✅ 保留 | salon + boutique |
| *Hair & Beauty by Sheila - Newark, NJ* | ❌ 筛除 | 没有公开 email，官网联系表单 |
| *Top Knot Beauty Supply - Dallas, TX* | ❌ 筛除 | 连锁店，不是小精品店 |
| *Curl Up & Dye - Portland, OR* | ❌ 筛除 | 已有记录（重复） |
| *Lush Hair Bar - Atlanta, GA* | ❌ 筛除 | email 为 noreply@，无法联系 |
| *Mane Attraction - Houston, TX* | ❌ 筛除 | 评分 3.8⭐，未达标准 |

**关键决策：** 用了新策略（精品店），候选池大了很多。筛掉的主要原因是无公开 email 或重复。3.8⭐ 以下直接跳过。

**最终写入：** 10 家 → Sheet rows 644-653，状态=待发送

| 商家 | 城市 | 类型 |
|------|------|------|
| Queen_B_Of_Hair | Brooklyn, NY | Hair extension boutique |
| Gloss_Brooklyn | Brooklyn, NY | Hair boutique + salon |
| GreenGold_Hair_and_Body | Sandy Springs, GA | Clean beauty boutique |
| In_Style_Boutique_and_Hair | Franklin Square, NY | Hair boutique |
| Bodhi_Hair_Boutique | Lafayette Hill, PA | Hair boutique |
| Zara_Jo_Beauty_Supply | Seattle, WA | Beauty supply boutique |
| AFROFAMILIA | Chicago, IL | Hair product boutique |
| Legacy_Hair_and_Beauty_Supply | US | Beauty supply |
| Smart_Hair_Studio | Brooklyn, NY | Organic hair salon + boutique |
| Blessed_Beauty_Lounge | Denver, CO | Hair salon + boutique |

---

### 2026-05-06

**搜索过程：**
- 关键词："curl specialist" + city, "curly hair salon" + city
- 覆盖城市：NYC, Chicago, Milwaukee, New Orleans, Schaumburg
- 来源：Google Maps + 搜索结果

**候选池 → 筛选过程：**
| 候选商家 | 保留/筛除 | 原因 |
|---------|----------|------|
| Roots_Radicals_Salon - Brooklyn, NY | ✅ 保留 | 5.0⭐/735 reviews，完美匹配，email 公开 |
| Curly_Hair_Extraordinaire - Milwaukee, WI | ✅ 保留 | 4.9⭐/37，小众精品，email 公开 |
| CL2_Hair_Studio - River Ridge, LA | ✅ 保留 | 4.8⭐/84，curl 专家，email 公开 |
| Bang!_Salon_Chicago - Chicago, IL | ✅ 保留 | 4.9⭐/450，高评分，email 公开 |
| Christopher_Anthony_Salon - Schaumburg, IL | ✅ 保留 | curl 专家，email 公开 |
| *Devacurl Studio - NYC* | ❌ 筛除 | 已有记录（已联系过） |
| *Curls & Coffee - Austin, TX* | ❌ 筛除 | 没有公开 email |
| *The Curl Bar - LA* | ❌ 筛除 | 已有记录 |

**备注：** 高分 curl specialist salon 资源接近枯竭。当天只搜到 NYC 和 Midwest 区域有少量新增。筛选后只有 5 家达标。
→ 当天汇报后 Bruce 决定扩大范围到精品店 + 头发产品。

**最终写入：** 5 家 → Sheet rows 639-643，状态=已发送邮件，待回复

| 商家 | 城市 | 类型 |
|------|------|------|
| Roots_Radicals_Salon | Brooklyn, NY | Curl specialist salon |
| Curly_Hair_Extraordinaire | Milwaukee, WI | Curl specialist salon |
| CL2_Hair_Studio | River Ridge, LA | Curl specialist salon |
| Bang!_Salon_Chicago | Chicago, IL | Curl specialist salon |
| Christopher_Anthony_Salon | Schaumburg, IL | Curl specialist salon |
