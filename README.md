# 加利福尼亚房价预测

本项目使用 scikit-learn 内置的 California Housing 数据集完成一个回归预测案例，并对比单因子线性回归、多因子线性回归、岭回归和随机森林回归的效果。完整的数据处理、模型训练、评估与可视化过程位于 [`california_housing_prediction.ipynb`](./california_housing_prediction.ipynb)。

## 项目内容

- 使用 `fetch_california_housing` 加载数据集
- 检查缺失值并拆分特征与预测目标
- 按 8:2 划分训练集和测试集，固定 `random_state=42`
- 对线性回归和岭回归使用标准化后的特征
- 使用 MSE、RMSE、MAE 和 R² 评估模型
- 绘制真实值与预测值、残差及随机森林特征重要性图

## 数据集

数据集包含 20,640 条加利福尼亚街区记录。预测目标 `MedHouseVal` 表示街区房屋价值中位数，单位为 10 万美元。

| 字段 | 含义 |
| --- | --- |
| `MedInc` | 街区收入中位数 |
| `HouseAge` | 房屋年龄中位数 |
| `AveRooms` | 每户平均房间数 |
| `AveBedrms` | 每户平均卧室数 |
| `Population` | 街区人口数 |
| `AveOccup` | 每户平均居住人数 |
| `Latitude` | 纬度 |
| `Longitude` | 经度 |
| `MedHouseVal` | 房屋价值中位数（预测目标） |

## 模型表现

以下结果来自 notebook 当前保存的运行输出：

| 模型 | MSE | RMSE | MAE | R² |
| --- | ---: | ---: | ---: | ---: |
| 单因子线性回归（`MedInc`） | 0.7091 | 0.8421 | 0.6299 | 0.4589 |
| 多因子线性回归 | 0.5559 | 0.7456 | 0.5332 | 0.5758 |
| 岭回归（`alpha=1.0`） | 0.5559 | 0.7456 | 0.5332 | 0.5758 |
| 随机森林回归（100 棵树） | **0.2554** | **0.5053** | **0.3275** | **0.8051** |

在当前划分和参数设置下，随机森林的误差最低、R² 最高。其特征重要性结果显示，`MedInc` 是影响预测的首要特征，其后为 `AveOccup`、`Latitude` 和 `Longitude`。

## 环境要求

- Python 3.9+
- Jupyter Notebook 或 JupyterLab
- NumPy
- pandas
- Matplotlib
- scikit-learn

安装依赖：

```bash
pip install jupyter numpy pandas matplotlib scikit-learn
```

## 运行方式

进入项目目录并启动 Jupyter：

```bash
cd california-housing-price-prediction
jupyter notebook california_housing_prediction.ipynb
```

打开 notebook 后按顺序运行全部单元格。首次执行 `fetch_california_housing` 时，scikit-learn 可能需要联网下载数据并缓存到本地。

## 项目结构

```text
california-housing-price-prediction/
├── california_housing_prediction.ipynb  # 数据分析、训练、评估与可视化
└── README.md                             # 项目说明
```

## 说明

- 当前结果基于一次固定的训练集/测试集划分，不能代替交叉验证。
- 线性模型的特征经过标准化；随机森林直接使用原始特征。
- notebook 的中文图表标签在缺少中文字体的环境中可能显示警告或乱码，但不影响模型训练结果。
