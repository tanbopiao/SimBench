---
name: simbench
description: 离线确定性仿真演武场：调度闭环断言＋六引擎能力矩阵，不调外部模型即可回归。
---

# 弈枰 SimBench · 离线仿真演武场

当用户要在不调用外部模型的情况下做调度闭环断言或生成系统能力矩阵时使用。确定性仿真，结果可复现。

## 用法

```bash
python3 simulate.py --workers 5 --tasks 30 --fail-rate 0.1  # 调度仿真
python3 capability_matrix.py snapshot.json    # 能力矩阵
```

## 输出说明

调度闭环断言结果（通过/失败明细）或六引擎能力矩阵表。
