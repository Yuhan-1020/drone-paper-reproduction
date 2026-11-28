# 无人机急救配送网络论文复现

复现对象：Lejeune & Ma, "Drone-Delivery Network for Opioid Overdose — Nonlinear Integer Queueing-Optimization Models and Methods"

- 正式发表版：Operations Research 2025, 73(1): 86–108, DOI: 10.1287/opre.2022.0489
- 预印本：arXiv:2206.14340 (v4, 2024-01-26)

复现范围：局部复现 + 可运行代码 + 诚实报告（不强行实现完整外逼近分支切割回调算法）。

## 目标与进度

- [x] 安装 Python / Jupyter 环境（Python 3.14.6，Jupyter 7.5.7）
- [ ] 第 1 周：读懂论文，整理术语表与公式清单，向老师确认范围与数据
- [ ] 第 2 周：复现附录 D 小例子 + 仿真器
- [ ] 第 3 周：一个季度数据 + 启发式 + 100 次仿真
- [ ] 第 4 周：对比表 + 报告 + PPT

## 目录

- `notebooks/`  实验笔记本
- `data/`       数据和数据字典
- `report/`     报告与图表

## 运行环境

- Anaconda（Python 3.14.6），日常使用 Jupyter Notebook 编写和运行代码
- 求解器：优先尝试 Gurobi 学术许可；无许可时使用 SciPy 自带的 HiGHS，并在报告中注明差异

## 关键参数（以正式版 / PDF v4 为准）

- 数据：733 条过量事件，2018Q2–2019Q3，26 个候选无人机基地
- 资源：q=10 个基地，p=11 架无人机，每基地最多 M=2 架
- 无人机速度 27.8 m/s，起降共 10 秒
- 仿真：5 小时预热，每个方案 100 次，服务时间服从 Gamma(shape=4)
- 对照方法：H-OTR、H-DB 启发式与 R-MILP

## 版本说明

以正式期刊版与 arXiv PDF v4 为准（摘要数字：响应时间下降 82%、生存机会提高 273%、每年最多多救 33 人、增加 279 个 QALY）。arXiv 摘要网页栏目仍显示旧数字（78%/432%/34/287），系作者未同步更新网页所致，不作为复现依据。
