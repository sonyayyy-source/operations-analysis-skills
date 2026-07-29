# 直播间 GMV 总览看板数据映射说明

本文档说明 Layer1「直播间 GMV = PV × GPM」总览看板的数据结构与模板变量映射。

## 看板定位

这是三层递进诊断的**顶层入口**：
- **Layer 1（本看板）**：判断 GMV 变化的驱动因子——是流量规模（PV）问题还是流量效率（GPM）问题
- **Layer 2**（PV 问题 → 曝光PV下钻）：`exposure_drilldown_template.html`
- **Layer 3**（GPM 问题 → 流量效率诊断）：`dashboard_template.html`

## 核心公式

```
直播间 GMV = 直播间 PV × GPM
```

其中：
- **直播间 PV（流量规模）**：日均 show PV（曝光 PV），代表直播间获得的流量大小
- **GPM（流量效率）**：千次曝光成交额 = GMV / PV × 1000，代表流量的变现效率

## 必需输入字段

```
title: string             # 看板标题
subtitle: string          # 副标题（周期+店铺）

本期数据:
  gmv: number             # 直播间成交额（$或¥）
  pv_daily: number        # 日均直播间PV（show PV）
  gpm: number             # GPM = gmv / pv × 1000

上期数据:（同结构）
  gmv_prev, pv_daily_prev, gpm_prev

竞品数据:（1-3个）
  competitors: [{name, gmv, pv_daily, gpm}]
```

## 模板变量映射

### 三卡片公式区

每个指标使用前缀：`gmv` / `pv` / `gpm`

| 后缀 | 说明 | 示例 |
|------|------|------|
| `_value` | 当前值（格式化带单位） | `"$45.6K"` / `"114.7万"` / `"3.06"` |
| `_class` | 主值颜色 class | `good` / `bad` / `warn` / `core` |
| `_pop` | 环比（带符号） | `"+16.2%"` / `"-5.68%"` |
| `_delta_class` | 环比颜色 | `good` / `bad` |
| `_bench` | 竞品均值 | `"均值 $62K"` |
| `_tag_class` | 标签样式 | `tag-good` / `tag-bad` / `tag-warn` / `tag-core` |
| `_tag_text` | 标签文字 | `"规模增长"` / `"效率下滑·核心瓶颈"` |

### 颜色判断规则

```
IF 环比 > 0 AND 本期 >= 竞品均值:
  class = "good", tag = "tag-good"
ELIF 环比 > 0 AND 本期 < 竞品均值:
  class = "warn", tag = "tag-warn"
ELIF 环比 <= 0 AND 本期 < 竞品均值:
  class = "bad", tag = "tag-bad"
ELIF 环比 <= 0 AND 本期 >= 竞品均值:
  class = "warn", tag = "tag-warn"
```

**核心瓶颈判定**：PV 和 GPM 中，对 GMV 拖累更大（贡献为负且绝对值更大）的标记为 `tag-core`，tag_text 为"核心瓶颈·待提升"。

### 对比卡片区

**本期 vs 上期**：

| 变量 | 说明 |
|------|------|
| `{{pv_prev_value}}` / `{{gpm_prev_value}}` / `{{gmv_prev_value}}` | 上期值 |
| `{{pv_bar_pct}}` / `{{gpm_bar_pct}}` / `{{gmv_bar_pct}}` | 进度条宽度% = min(本期/上期×100, 100) |
| `{{pv_bar_color}}` / `{{gpm_bar_color}}` / `{{gmv_bar_color}}` | 涨绿跌红：`#059669` / `#dc2626` |

**本期 vs 竞品**：

| 变量 | 说明 |
|------|------|
| `{{comp_pv_rows}}` | 竞品 PV 行 HTML，每项一行 `<div class="cc-row">...</div>` |
| `{{comp_gpm_rows}}` | 竞品 GPM 行 HTML |
| `{{comp_gmv_rows}}` | 竞品 GMV 行 HTML |

每行格式：
```html
<div class="cc-row"><span class="cc-name">竞品名</span><span class="cc-val" style="color:#6b7280;">值</span></div>
```

### GMV 环比贡献瀑布图

将 GMV 环比变化按"乘法拆解"归因到 PV 和 GPM 两项：

| 变量 | 类型 | 说明 |
|------|------|------|
| `{{waterfall_cats_json}}` | JSON 数组 | `["PV 贡献","GPM 贡献","= GMV 环比"]` |
| `{{waterfall_vals_json}}` | JSON 数组 | 每项 `{value, itemStyle:{color}}` |
| `{{waterfall_placeholder_json}}` | JSON 数组 | 瀑布图堆叠占位（实现阶梯效果） |

**贡献计算（对数分解）**：
```
gmv_pop = (gmv_cur - gmv_prev) / gmv_prev   # GMV 环比增长率
pv_pop  = (pv_cur - pv_prev) / pv_prev       # PV 环比增长率
gpm_pop = (gpm_cur - gpm_prev) / gpm_prev    # GPM 环比增长率

# 对数拆解
total_log = ln(1 + gmv_pop)
pv_contrib  = ln(1 + pv_pop) / total_log * gmv_pop * 100   # PV 对 GMV 环比的贡献（百分点）
gpm_contrib = ln(1 + gpm_pop) / total_log * gmv_pop * 100  # GPM 对 GMV 环比的贡献（百分点）
```

颜色：正贡献 `#059669`（绿），负贡献 `#dc2626`（红），合计 `#2563eb`（蓝）。

瀑布 placeholder：第1项为0，第2项为 min(pv_contrib,0) 或累加值，第3项为0（合计柱从0开始）。

### 结论与方向

| 变量 | 说明 |
|------|------|
| `{{insight_html}}` | 诊断结论 HTML，使用 `<b>` 高亮关键结论 |
| `{{direction_html}}` | 下钻方向 HTML，指向 Layer2 或 Layer3 |

## 结论生成规则

**判定逻辑**：

1. **PV 贡献为负 且 |PV贡献| > |GPM贡献|**：
   - 结论："**流量规模（PV）是核心瓶颈**"
   - 方向："建议下钻 Layer2 曝光PV拆解 → 判断是勤奋度（开播时长/场次）还是曝光效率问题"

2. **GPM 贡献为负 且 |GPM贡献| > |PV贡献|**：
   - 结论："**流量效率（GPM）是核心瓶颈**"
   - 方向："建议下钻 Layer3 流量效率诊断 → 判断是进房率/CTR/C_O/AOV 哪一环掉了"

3. **两项均为正**：
   - 结论："PV 与 GPM 双轮驱动，GMV 健康增长"
   - 方向：找相对弱项继续优化

4. **两项均为负**：
   - 结论："流量与效率双下滑"
   - 方向：优先修复降幅更大的一侧

**结合竞品对标**：
- 本期 PV < 竞品均值 → 流量规模有提升空间
- 本期 GPM < 竞品均值 → 流量效率有提升空间
- 需在结论中写明与竞品的差距百分比

## 与 Layer2/Layer3 的衔接

| 诊断结论 | 下钻看板 | 模板文件 | 映射文档 |
|----------|----------|----------|----------|
| PV 待提升 | Layer2：曝光PV下钻拆解 | `exposure_drilldown_template.html` | `exposure-drilldown-mapping.md` |
| GPM 待提升 | Layer3：流量效率诊断 | `dashboard_template.html` | `data-mapping.md` |
| 双下滑 | 两个看板都做，优先降幅大的 | — | — |
