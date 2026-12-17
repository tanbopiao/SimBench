# Agent 自装手册（agent-setup）

给智能体/Agent 看的接入手册：按顺序执行以下步骤，即可完成 弈枰 SimBench 的安装、接入与验证，无需人工干预。

## 第 0 步 · 确认环境

- Python ≥ 3.8
- 可选：`pip` 可用（用于安装）

```bash
python3 --version
```

## 第 1 步 · 安装

```bash
pip install simbench
```

或从源码运行（克隆本仓后进入目录即可）。

## 第 2 步 · 验证安装

按 `README.md` 的「快速开始」节运行演示；能正常输出即为接入成功。

## 第 3 步 · 接入使用

## 最小用法

```python
from simbench import run_simulation, run_matrix

# 1. Scheduler simulation — 5 workers, 30 tasks, ~10% failures
report = run_simulation(n_workers=5, n_tasks=30,
                        fail_rate_fn=lambda: random.random() < 0.1)
assert report["assertions"] == "ALL_PASSED"
print(report["success_rate"])        # e.g. 90.0

# 2. Capability matrix — pass YOUR system snapshot
state = {"truths": 32765, "nodes": 6, "sla_api": 100.0, "gpu": True, ...}
verdict = run_matrix(state)
print(verdict["verdict"])            # ALL_SUPPORTED / GAPS_FOUND
print(verdict["pass_rate"])          # 100.0
```

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 安装后找不到命令入口 | 确认 `python3` 在 PATH 中；或从源码运行 |
| 验证脚本报错 | 按报错信息检查依赖；组件本体零第三方依赖的仓直接重跑 |
