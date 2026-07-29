# 附录：GMV变动归因分析（{{current_period}} vs {{compare_period}}）

<callout icon="bulb" bgc="5">
**说明：** 以下基于店铺绝对值数据，通过推算上期各模块GMV，计算每个模块的变动金额及其对总GMV{{涨幅/跌幅}}的解释百分比（即该模块{{跌/涨}}了多少，占总{{跌幅/涨幅}}的几成）。数据来源为本期店铺实际数据及环比变动率反推。
</callout>

---

## 一、总览

<table header-row="true" header-col="false" col-widths="250,200,200,200">
    <tr>
        <td>**指标**</td>
        <td>**本期**</td>
        <td>**上期（推算）**</td>
        <td>**变动**</td>
    </tr>
    <tr>
        <td>总成交GMV</td>
        <td>{{total_gmv_cur}}</td>
        <td>{{total_gmv_prev}}</td>
        <td><font color="{{total_gmv_color}}">{{total_gmv_delta}} ({{total_gmv_pop}})</font></td>
    </tr>
    <tr>
        <td>成交主订单量</td>
        <td>{{order_cur}}</td>
        <td>{{order_prev}}</td>
        <td><font color="{{order_color}}">{{order_delta}} ({{order_pop}})</font></td>
    </tr>
    <tr>
        <td>成交主单均价</td>
        <td>{{aov_cur}}</td>
        <td>{{aov_prev}}</td>
        <td><font color="{{aov_color}}">{{aov_delta}} ({{aov_pop}})</font></td>
    </tr>
</table>

---

## 二、按内容渠道分解（直播 / 短视频 / 商品卡）

<table header-row="true" header-col="false" col-widths="150,180,180,180,150">
    <tr>
        <td>**模块**</td>
        <td>**本期GMV**</td>
        <td>**上期GMV（推算）**</td>
        <td>**变动额**</td>
        <td>**占总跌幅比例**</td>
    </tr>
    <tr>
        <td>**直播**</td>
        <td>{{live_cur}}</td>
        <td>{{live_prev}}</td>
        <td><font color="{{live_color}}">{{live_delta}}</font></td>
        <td>**{{live_share_highlight}}**</td>
    </tr>
    <tr>
        <td>**短视频**</td>
        <td>{{sv_cur}}</td>
        <td>{{sv_prev}}</td>
        <td><font color="{{sv_color}}">{{sv_delta}}</font></td>
        <td>**{{sv_share}}**</td>
    </tr>
    <tr>
        <td>**商品卡**</td>
        <td>{{card_cur}}</td>
        <td>{{card_prev}}</td>
        <td><font color="{{card_color}}">{{card_delta}}</font></td>
        <td>**{{card_share}}**</td>
    </tr>
    <tr>
        <td>**合计**</td>
        <td>**{{total_cur}}**</td>
        <td>**{{total_prev_content}}**</td>
        <td>**<font color="{{total_color}}">{{total_delta_content}}</font>**</td>
        <td>**100%**</td>
    </tr>
</table>

<callout icon="thought_balloon" bgc="15">
**解读：** {{content_channel_insight}}
</callout>

<callout icon="star" bgc="3">
**补充说明（占比 vs 绝对值）：** {{ratio_vs_absolute_explanation}}
</callout>

### 2.1 直播细分拆解（联盟直播 vs 店铺自播）

<table header-row="true" header-col="false" col-widths="150,150,180,150,120,120">
    <tr>
        <td>**子模块**</td>
        <td>**本期GMV**</td>
        <td>**上期GMV（推算）**</td>
        <td>**变动额**</td>
        <td>**环比变动**</td>
        <td>**占总跌幅**</td>
    </tr>
    <tr>
        <td>**联盟直播**</td>
        <td>{{aff_live_cur}}</td>
        <td>{{aff_live_prev}}</td>
        <td><font color="{{aff_live_color}}">{{aff_live_delta}}</font></td>
        <td><font color="{{aff_live_color}}">{{aff_live_pop}}</font></td>
        <td>**{{aff_live_share_highlight}}**</td>
    </tr>
    <tr>
        <td>**店铺自播**</td>
        <td>{{self_live_cur}}</td>
        <td>{{self_live_prev}}</td>
        <td><font color="{{self_live_color}}">{{self_live_delta}}</font></td>
        <td><font color="{{self_live_color}}">{{self_live_pop}}</font></td>
        <td>{{self_live_share}}</td>
    </tr>
    <tr>
        <td>**直播合计**</td>
        <td>**{{live_total_cur}}**</td>
        <td>**{{live_total_prev}}**</td>
        <td>**<font color="{{live_color}}">{{live_total_delta}}</font>**</td>
        <td>**{{live_total_pop}}**</td>
        <td>**{{live_total_share}}**</td>
    </tr>
</table>

<callout icon="thought_balloon" bgc="15">
**解读：** {{live_breakdown_insight}}
</callout>

### 2.2 短视频细分拆解（联盟短视频 vs 自产短视频）

<table header-row="true" header-col="false" col-widths="150,150,180,150,120,120">
    <tr>
        <td>**子模块**</td>
        <td>**本期GMV**</td>
        <td>**上期GMV（推算）**</td>
        <td>**变动额**</td>
        <td>**环比变动**</td>
        <td>**占总跌幅**</td>
    </tr>
    <tr>
        <td>**联盟短视频**</td>
        <td>{{aff_sv_cur}}</td>
        <td>{{aff_sv_prev}}</td>
        <td><font color="{{aff_sv_color}}">{{aff_sv_delta}}</font></td>
        <td><font color="{{aff_sv_color}}">{{aff_sv_pop}}</font></td>
        <td>**{{aff_sv_share_highlight}}**</td>
    </tr>
    <tr>
        <td>**自产短视频**</td>
        <td>{{self_sv_cur}}</td>
        <td>{{self_sv_prev}}</td>
        <td><font color="{{self_sv_color}}">{{self_sv_delta}}</font></td>
        <td><font color="{{self_sv_color}}">{{self_sv_pop}}</font></td>
        <td>**{{self_sv_share}}**</td>
    </tr>
    <tr>
        <td>**短视频合计**</td>
        <td>**{{sv_total_cur}}**</td>
        <td>**{{sv_total_prev}}**</td>
        <td>**<font color="{{sv_color}}">{{sv_total_delta}}</font>**</td>
        <td>**{{sv_total_pop}}**</td>
        <td>**{{sv_total_share}}**</td>
    </tr>
</table>

<callout icon="thought_balloon" bgc="15">
**解读：** {{sv_breakdown_insight}}
</callout>

### 2.3 全渠道交叉归因汇总

<table header-row="true" header-col="false" col-widths="180,150,150,120,120">
    <tr>
        <td>**渠道 x 来源**</td>
        <td>**本期GMV**</td>
        <td>**变动额**</td>
        <td>**占总跌幅**</td>
        <td>**定性判断**</td>
    </tr>
    {{cross_channel_rows}}
</table>

<htmlbox src="./assets/cross_channel_chart.html" />

<callout icon="star" bgc="3">
**结论：** {{cross_channel_conclusion}}
</callout>

---

## 三、按渠道来源分解（联盟 / 自营）

<table header-row="true" header-col="false" col-widths="150,180,180,180,150">
    <tr>
        <td>**模块**</td>
        <td>**本期GMV**</td>
        <td>**上期GMV（推算）**</td>
        <td>**变动额**</td>
        <td>**占总跌幅比例**</td>
    </tr>
    <tr>
        <td>**联盟**</td>
        <td>{{aff_cur}}</td>
        <td>{{aff_prev}}</td>
        <td><font color="{{aff_color}}">{{aff_delta}}</font></td>
        <td>**{{aff_share_highlight}}**</td>
    </tr>
    <tr>
        <td>**自营**</td>
        <td>{{self_cur}}</td>
        <td>{{self_prev}}</td>
        <td><font color="{{self_color}}">{{self_delta}}</font></td>
        <td>**{{self_share}}**</td>
    </tr>
    <tr>
        <td>**合计**</td>
        <td>**{{total_cur}}**</td>
        <td>**{{total_prev_source}}**</td>
        <td>**<font color="{{total_color}}">{{total_delta_source}}</font>**</td>
        <td>**100%**</td>
    </tr>
</table>

<callout icon="thought_balloon" bgc="15">
**解读：** {{channel_source_insight}}
</callout>

---

## 四、量价分解（订单量 x 客单价）

<table header-row="true" header-col="false" col-widths="250,200,200,200">
    <tr>
        <td>**分解因素**</td>
        <td>**影响金额**</td>
        <td>**占总变动比例**</td>
        <td>**方向**</td>
    </tr>
    <tr>
        <td>订单量{{升/降}}效应（AOV不变时）</td>
        <td>{{volume_effect}}</td>
        <td>{{volume_share}}</td>
        <td><font color="{{volume_color}}">{{volume_direction}}</font></td>
    </tr>
    <tr>
        <td>AOV{{升/降}}效应（订单量不变时）</td>
        <td>{{price_effect}}</td>
        <td>{{price_share}}</td>
        <td><font color="{{price_color}}">{{price_direction}}</font></td>
    </tr>
    <tr>
        <td>**净GMV变动**</td>
        <td>**{{net_delta}}**</td>
        <td>**100%**</td>
        <td>---</td>
    </tr>
</table>

<callout icon="thought_balloon" bgc="15">
**解读：** {{volume_price_insight}}
</callout>

---

## 五、按商品层级分解（Top10 / 非Top10）

<table header-row="true" header-col="false" col-widths="150,180,180,180,150">
    <tr>
        <td>**模块**</td>
        <td>**本期GMV**</td>
        <td>**上期GMV（推算）**</td>
        <td>**变动额**</td>
        <td>**占总跌幅比例**</td>
    </tr>
    <tr>
        <td>**Top10商品**</td>
        <td>{{top10_cur}}</td>
        <td>{{top10_prev}}</td>
        <td><font color="{{top10_color}}">{{top10_delta}}</font></td>
        <td>**{{top10_share}}**</td>
    </tr>
    <tr>
        <td>**非Top10商品**</td>
        <td>{{non_top10_cur}}</td>
        <td>{{non_top10_prev}}</td>
        <td><font color="{{non_top10_color}}">{{non_top10_delta}}</font></td>
        <td>**{{non_top10_share}}**</td>
    </tr>
    <tr>
        <td>**合计**</td>
        <td>**{{total_cur}}**</td>
        <td>**{{total_prev}}**</td>
        <td>**<font color="{{total_color}}">{{total_delta}}</font>**</td>
        <td>**100%**</td>
    </tr>
</table>

<callout icon="thought_balloon" bgc="15">
**解读：** {{product_tier_insight}}
</callout>

---

**六、综合归因小结**

<callout icon="star" bgc="3">
**核心结论：**
1. **"谁{{跌/涨}}的"** --- {{conclusion_who}}
2. **"怎么{{跌/涨}}的"** --- {{conclusion_how}}
3. **"为什么{{跌/涨}}"** --- {{conclusion_why}}
4. **"哪些货{{跌/涨}}了"** --- {{conclusion_what}}
</callout>
