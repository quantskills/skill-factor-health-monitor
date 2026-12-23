<!-- LIANGSHUYUAN:BADGE:START -->
<div align="center">

[![量枢院](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2&message=Quant+Pivot+Academy&color=0f172a&style=for-the-badge)](https://lsy.quant789.com/)
[![期次](https://img.shields.io/static/v1?label=%E6%9C%9F%E6%AC%A1&message=%E9%87%8F%E6%9E%A2%E9%99%A2%E4%B8%89%E6%9C%9F&color=0e6ba8&style=for-the-badge)](https://github.com/quantskills/LiangShuYuan)
[![成员](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2%E6%88%90%E5%91%98&message=Duzey&color=d97706&style=for-the-badge)](https://lsy.quant789.com/honors)

**🏛️ 量枢院（Quant Pivot Academy）共创成果** · **量枢院三期（2026年8月）** · 编号 `TS-LSY03-008` · 作者：**Duzey**

量枢院是 PandaAI 生态中的 AI 量化研究共建社区 · [🏛️ 量枢院官网](https://lsy.quant789.com/) · [🏆 公开荣誉榜](https://lsy.quant789.com/honors) · [📚 全部往期成果](https://github.com/quantskills/LiangShuYuan) · [🌐 三平台策略展厅](https://quantskills.github.io/LiangShuYuan/)

</div>

---
<!-- LIANGSHUYUAN:BADGE:END -->

简体中文 | [English](README.en.md)

# 因子衰退预警与动态再平衡

这个项目持续观察因子在日历时间上的有效性。它每天计算截面 IC，跟踪 20、60 和 120 日窗口，并结合 CUSUM 与卡尔曼滤波判断因子是否开始衰退。

输出包括健康度、衰退概率、绿黄红预警和建议权重系数。红灯表示近期数据支持降权检查，不能直接证明因子永久失效。

## 输入格式

合并长表需要这些字段。

```text
date,symbol,factor,value,next_return
```

也可以按因子分别保存文件。每个文件包含 `date`、`symbol` 和 `factor_value`，再提供一张含有 `date`、`symbol` 和 `next_return` 的收益表。详细约定见[数据协议](references/data-contract.md)。

收益必须来自下一交易期。历史回看时，程序只使用当时已经可见的数据。

## 安装

需要 Python 3.11 或更高版本。

```powershell
python -m pip install -r requirements.txt
```

## 生成健康报告

```powershell
python scripts\factor_health.py `
  --panel data\factor_panel.parquet `
  --output outputs\health
```

默认采用连续降权。衰退概率越高，建议权重系数越低。若偏好分档处理，可添加 `--weighting step`，分别对应保持、减半和归零。

## 检查参数稳定性

正式使用自动降权前，建议运行敏感性分析。

```powershell
python scripts\robustness_check.py `
  --panel data\factor_panel.parquet `
  --output outputs\robustness
```

这项检查会改变衰退阈值、滤波速度和变点阈值。`stable_across_parameters` 为 `false` 时，保留看板提示，不自动采用建议权重。

## 从收盘价生成基础因子

```powershell
python scripts\prepare_traditional_factors.py `
  --source data\adjusted_close.parquet `
  --output data\traditional_factors.parquet
```

输入至少包含 `date`、`symbol` 和 `close`。脚本会生成五个常见量价因子，并统一滞后一交易日。

## 输出文件

- `health_summary.csv` 保存当前健康度、衰退概率和建议权重
- `health_timeseries.csv` 保存每日 IC、后验 IC、区间和变点
- `warning_validation.csv` 保存预警日期与阈值跌破日期
- `report.md` 提供适合阅读的健康报告
- `state.json` 便于下一次运行或其他程序接入
- `health_trends.png` 展示各因子的变化过程

验证提前量时，需要使用带有确认失效日期的历史因子。普通因子数据可以生成健康报告，但不能据此宣称预警准确率。真实传统因子测试记录见[验收记录](references/real-validation.md)。

## 开发检查

```powershell
python -m pytest -q
python -m compileall -q scripts tests
```

本项目采用 GPL-3.0 许可证。输出用于量化研究，不构成投资建议。

## 风险边界、社区声明与开源协议

- **数据来源**：Caller-provided long-format cross-sectional factor and forward-return panels (`references/data-contract.md`); synthetic demo generator included.
- **核心假设**：Cross-sectional rank IC sequences exhibit locally smooth mean shifts detectable via Kalman state dynamics and CUSUM statistics.
- **关键参数**：Rolling IC windows (20/60/120 trading days), CUSUM drift/threshold settings, Kalman process/observation noise, and alert cutoffs.
- **适用限制**：A red alert indicates statistical evidence favoring temporary down-weighting review, not mathematical proof of permanent alpha extinction.
- **风险边界**：Monitoring signals do not directly execute portfolio trades; false alarms during cyclical factor drawdowns can cause whipsaw if automated blindly.
- **非投资建议声明**：本仓库内容仅用于量化研究与教育学习，**不构成任何投资建议**、交易要约或收益承诺；历史回测与样本研究不代表未来表现。
- **社区项目状态**：本项目由量枢院（PandaAI 生态下的 AI 量化研究共创社区，非 QuantSkills 下属机构）成员 **Duzey** 共创贡献，属于 QuantSkills 社区项目（Community Project），未宣称获得 QuantSkills 官方认证或背书。
- **开源协议**：本项目采用 [GNU GPL-3.0-only](LICENSE) 开源协议。
