# Time-Series-Prediction

本项目提供基于 NeA3L 的时间序列预测实验，包括原始 NeA3L、STL-NeA3L 和 VMD-NeA3L 三组模型。代码采用 Jupyter Notebook 实现。

## 1. 文件说明

| 实验文件 | 说明 | 数据集 |
| --- | --- | --- |
| `VMD/VMD-NeA3L.ipynb` | VMD 分解、模态预测及重构 | `Mumu.csv` |
| `STL/EL-STL-NeA3L.ipynb` | STL 分解增强的电力负荷预测 | `EKPC.csv` |
| `NeA3L/Center.ipynb` | 数据中心 CPU 利用率预测 | `Mumu.csv` |
| `NeA3L/Stock.ipynb` | IBM 股票时序预测 | `IBM Stock Data.csv` |
| `NeA3L/Traffic.ipynb` | 交通速度预测 | `LM169.csv` |
| `NeA3L/Weather.ipynb` | 北京气象时序预测 | `Beijing.csv` |

公共数据集统一存放于 `data/` 目录。

| 数据文件 | 说明 |
| --- | --- |
| `Mumu.csv` | 数据中心节点资源利用率数据，含 CPU、内存及网络等指标 |
| `Center.csv` | 数据中心相关备用数据，当前 Notebook 未直接读取 |
| `IBM Stock Data.csv` | IBM 股票历史数据 |
| `LM169.csv` | 交通流量及速度数据 |
| `Beijing.csv` | 北京气象时序数据 |
| `EKPC.csv` | EKPC 小时级电力负荷数据 |
| `PJMW.csv` | PJM West 小时级电力负荷数据，当前 Notebook 未直接读取 |

## 2. 实验环境

建议使用 Python 3.10 或 3.11、TensorFlow 2.15（Keras 2）及 Jupyter Notebook。安装主要依赖：

```bash
python -m pip install -r requirements.txt
```

如需运行 Notebook 中的网络结构绘图单元（`plot_model`），还需安装系统级 Graphviz，并确保其 `dot` 命令可用。上述依赖为建议配置，未完成整套模型训练验证。

## 3. 实验运行

1. 在项目根目录执行 `jupyter notebook`。
2. 打开 VMD、STL 或 NeA3L 目录下对应的 Notebook。
3. 确保 Notebook 的工作目录为所在模型目录，公共数据路径统一采用 `../data/`。
4. 从头依次运行全部代码单元，完成数据处理、模型训练、预测与评价。
5. 在 Notebook 中查看预测曲线、RMSE、MAE、MAPE、R² 等指标，具体输出以各实验为准。

**说明：** 原 VMD Notebook 的文件名包含 EKPC，但原代码读取的是 `Mumu.csv`。本次整理保留实际实验对象及原始训练逻辑，不将其擅自改为 EKPC 负荷预测。其他数据读取逻辑、样本顺序、模型参数和已保存输出也保持不变。
