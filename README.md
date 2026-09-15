# 因子衰退预警与动态再平衡

因子衰减有两种不同的问题：一个是“能预测多远”，另一个是“到了今天还管不管用”。这个项目处理第二个问题。

程序每天计算截面 IC，跟踪 20、60、120 日窗口，用 CUSUM 找突然变化，再用卡尔曼滤波把观测噪声和潜在有效性分开。最终给出健康度、衰退概率、预警颜色和建议权重系数。

## 输入

支持合并长表：

```text
date,symbol,factor,value,next_return
```

也支持每个因子一个 `[date,symbol,factor_value]` CSV/Parquet，并另传 `[date,symbol,next_return]` 收益文件，与 `skill-factor-evaluate` 的单因子长表约定兼容。

## 快速开始

需要 Python 3.11 或更高版本。

```powershell
python -m pip install -r requirements.txt
python scripts\make_demo_data.py --output data\decay_demo.csv
python scripts\factor_health.py --panel data\decay_demo.csv --output outputs\health
```

输出包括：

- `health_summary.csv`：当前健康度、衰退概率和建议权重
- `health_timeseries.csv`：每日 IC、后验 IC、区间和变点
- `warning_validation.csv`：首次预警与阈值跌破日期
- `report.md`、`state.json`、`health_trends.png`

默认线性降权为 `1 - 衰退概率`。也可以用 `--weighting step`：概率低于 50% 保持权重，50%–80% 减半，80% 以上降到零。

正式启用自动降权前运行：

```powershell
python scripts\robustness_check.py --panel data\factor_panel.parquet --output outputs\robustness
```

该检查会扰动衰退阈值、滤波速度和变点阈值。若 `stable_across_parameters` 为 `false`，只保留看板提示，不自动采用降权建议。

真实传统因子验收结果见[真实验收记录](references/real-validation.md)。

## 验收“提前 5 天”

必须使用至少三个已经确认衰退、且未参与阈值调参的因子。`warning_validation.csv` 会逐因子记录是否达到目标。合成示例只验证流程，不算真实历史证据。

## 验证

```powershell
python -m pytest -q
python -m compileall -q scripts tests
```

详细定义见[方法说明](references/methodology.md)和[数据协议](references/data-contract.md)。预警和降权建议只用于量化研究，不构成投资建议。
