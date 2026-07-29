# 运营分析 Skills 合集

本仓库沉淀了电商运营分析类 AIME Skill，供团队成员克隆后安装、使用与协作迭代。

## Skill 清单

| Skill 目录 | 版本 | 输入 → 输出 | 触发关键词 |
|-----------|------|------------|-----------|
| `live-diagnosis-dashboard` | v2.1 | 自播经营数据 → 三层递进诊断看板（Layer1 GMV 总览 / Layer2 曝光 PV 下钻 / Layer3 流量效率诊断） | 自播三层递进诊断、直播间经营诊断、GPM 分析、曝光 PV 下钻 |
| `gmv-attribution-analysis` | v1.1 | 店铺周期数据 → GMV 变动归因附录（6 维度） | GMV 归因、复盘附录 |

## 如何安装使用（每位成员各自执行一次）

前提：你已在自己的 AIME 环境 / 项目空间中，且有 `aime` 命令。

```bash
# 1. 克隆本仓库
git clone https://github.com/sonyayyy-source/operations-analysis-skills.git
cd operations-analysis-skills

# 2. 逐个上传安装（<技能目录绝对路径> 指向含 SKILL.md 的目录）
aime skill upload "$(pwd)/live-diagnosis-dashboard"
aime skill upload "$(pwd)/gmv-attribution-analysis"

# 3. 启用
aime skill enable live-diagnosis-dashboard
aime skill enable gmv-attribution-analysis
```

安装成功后，在对话中提到对应触发关键词即可调用；`aime skill upload` 会自动校验目录、打包、上传到你当前所在的空间。

> 说明：`aime skill upload` 默认为个人可见（`--scope user`）。如果你是空间管理员、希望空间内所有人可见，可加 `--scope space`（是否默认全员开启由管理员用 `--enable-by-default=true` 控制）。

## 目录结构

每个 Skill 均为标准 AIME Skill 包，包含：

- `SKILL.md` — 能力说明与使用规范（核心文件）
- `assets/` — HTML 看板模板 / 文档模板（均为占位符模板，不含真实经营数据）
- `references/` — 变量映射、计算公式等详细说明

## 迭代与协作

- 修改对应 Skill 目录下的文件后提交推送即可完成版本迭代。
- 建议在提交信息中标注版本号与变更点。
- ⚠️ 提交前请勿在模板 / 示例中写入可识别到具体客户的真实经营数据，示例一律用占位符或脱敏的「示例店铺」。
