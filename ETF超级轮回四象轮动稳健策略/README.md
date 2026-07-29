# ETF轮动策略

## 项目介绍

本项目是一个基于动量的ETF轮动策略回测系统，通过计算ETF的动量指标，选择动量最强的ETF进行投资，并添加了风险控制和止损机制，以提高策略的稳定性和收益风险比。

### 核心功能

1. **ETF数据下载**：通过Tushare API获取ETF历史数据，包括价格和复权因子
2. **动量指标计算**：计算ETF的动量得分、标准差和变异系数
3. **策略回测**：实现基于动量的ETF轮动策略，包括风险控制和止损逻辑
4. **结果分析**：生成回测报告、净值曲线和调仓记录

## 项目结构

```
ETF轮动策略/
├── 1ETF数据下载.py        # 下载ETF数据
├── 2动量指标计算.py        # 计算动量指标
├── 3ETF轮动策略_回测.py    # 策略回测
├── .env                  # 环境配置文件
├── close_picture/        # ETF收盘价图表
└── output/               # 输出文件
    ├── ETF日线宽表.csv         # ETF日线数据
    ├── ETF日线宽表_因子添加.csv  # 添加因子后的ETF数据
    └── ETF轮动回测结果/        # 回测结果
        ├── backtest_daily_nav.csv    # 每日净值
        ├── backtest_equity_curve.png # 净值曲线
        ├── backtest_metrics.csv      # 回测指标
        └── rebalance_records.csv     # 调仓记录
```

## 安装与配置

### 环境要求

- Python 3.6+
- 依赖库：pandas, numpy, matplotlib, tushare

### 安装依赖

```bash
pip install pandas numpy matplotlib tushare
```

### 配置Tushare Token

1. 注册[Tushare](https://tushare.pro/register?reg=438146)账号并获取API Token
2. 在项目根目录创建`.env`文件，添加以下内容：

```
# Tushare API Token
TUSHARE_TOKEN=your_token_here

# ETF池配置
ETF_POOL=[
  {"code": "510050", "name": "上证50"},
  {"code": "510880", "name": "红利ETF"},
  {"code": "512800", "name": "银行ETF"},
  {"code": "512880", "name": "证券ETF"},
  {"code": "513300", "name": "纳指ETF"},
  {"code": "513310", "name": "标普500"},
  {"code": "518880", "name": "黄金ETF"},
  {"code": "588000", "name": "科创50"},

]

# 策略参数
ETF_HOLD_NUM=4       # 持有ETF数量
STOP_LOSS_RATE=0.1   # 止损率
HOLD_TIME=5          # 调仓周期（交易日）
```

## 使用方法

### 1. 下载ETF数据

```bash
python 1ETF数据下载.py
```

此脚本会：
- 从Tushare API下载ETF历史数据
- 计算复权价格
- 生成ETF日线宽表
- 绘制每个ETF的收盘价图表

### 2. 计算动量指标

```bash
python 2动量指标计算.py
```

此脚本会：
- 读取ETF日线宽表
- 计算动量得分、标准差和变异系数
- 生成添加因子后的ETF日线宽表

### 3. 运行策略回测

```bash
python 3ETF轮动策略_回测.py
```

此脚本会：
- 读取添加因子后的ETF日线宽表
- 运行ETF轮动策略回测
- 生成回测报告、净值曲线和调仓记录

## 策略说明

### 核心策略

1. **动量选股**：每日按动量排名，选择动量最大的N只ETF
2. **调仓周期**：每HOLD_TIME个交易日调仓一次
3. **风险控制**：
   - 如果标准差_score > 0.03或变异系数_CV > 0.7，自动减半仓
   - 每次调仓时，如果标准差或变异系数超过阈值，只买入原本金额的一半
4. **止损机制**：当ETF价格下跌超过止损率时，卖出该ETF
5. **交易成本**：佣金万5，单笔最低5元

### 动量指标计算

动量指标采用以下公式计算：

```
动量 = 年化收益 * R²
```

其中：
- 年化收益：基于对数收益率的线性回归斜率，年化后的值
- R²：线性回归的决定系数，衡量价格走势的稳定性

### 风险指标

1. **标准差_score**：(20日收益率标准差 + 5日收益率标准差) / 2
2. **变异系数_CV**：20日成交额标准差 / 20日成交额均值

## 回测结果

回测结果将保存在`output/ETF轮动回测结果/`目录下，包括：

1. **backtest_daily_nav.csv**：每日净值数据
2. **backtest_equity_curve.png**：净值曲线图表
3. **backtest_metrics.csv**：回测指标，包括总收益率、年化收益率、夏普比率等
4. **rebalance_records.csv**：调仓记录，包括买入卖出的ETF、价格和时间

## 自定义配置

您可以通过修改`.env`文件来自定义策略参数：

- `ETF_POOL`：ETF池，可添加或删除ETF
- `ETF_HOLD_NUM`：持有ETF数量
- `STOP_LOSS_RATE`：止损率
- `HOLD_TIME`：调仓周期（交易日）

## 注意事项

1. 使用本策略前，请确保您已获取Tushare API Token
2. 本策略仅供回测参考，不构成投资建议
3. 实际投资中，还需考虑交易滑点、流动性等因素
4. 建议定期更新ETF数据，以保证策略的有效性

## 技术实现

- **数据获取**：使用Tushare API获取ETF历史数据
- **数据处理**：使用pandas进行数据处理和分析
- **指标计算**：使用numpy进行动量和风险指标计算
- **回测引擎**：自定义回测引擎，支持调仓、止损和风险控制
- **结果可视化**：使用matplotlib绘制净值曲线和ETF收盘价图表

## 许可证

本项目采用MIT许可证。
