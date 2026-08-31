# ETF 超级轮回四象轮动稳健策略 — Code Wiki

> 本文档是对 `ETF超级轮回四象轮动稳健策略` 项目的结构化代码 Wiki，涵盖项目整体架构、主要模块职责、关键类与函数说明、依赖关系以及项目运行方式等关键信息。

---

## 一、项目概述

### 1.1 项目定位

本项目是一个**基于动量的 ETF 轮动策略回测系统**。系统通过计算 ETF 的动量指标（年化收益 × R²），选择动量最强的若干只 ETF 进行投资，并叠加风险控制（标准差 / 变异系数减半仓）与止损机制，以提升策略的稳定性与收益风险比。

### 1.2 核心能力

| 能力 | 说明 |
|------|------|
| ETF 数据下载 | 通过 Tushare API 获取 ETF 历史日线数据与复权因子，并生成前复权价格 |
| 动量指标计算 | 计算动量得分（年化收益 × R²）、标准差 score、变异系数 CV |
| 策略回测 | 实现动量轮动、调仓周期、风险减半仓、止损、现金利息等逻辑 |
| 结果分析 | 输出每日净值、净值曲线、回测指标、调仓记录 |

### 1.3 关键回测指标（实际产出）

来源：`output/ETF轮动回测结果/backtest_metrics.csv`

| 指标 | 值 |
|------|------|
| 初始资金 | 100,000 |
| 期末净值 | 351,082.73 |
| 总收益率 | 251.07% |
| 年化收益率 | 23.37% |
| 年化波动率 | 12.77% |
| 夏普比率（无风险利率=0，252 日） | 1.71 |
| 最大回撤 | -11.18% |
| 调仓次数 | 168 |
| 止损次数 | 16 |
| 风险减半仓次数 | 79 |
| 回测区间（交易日） | 1508 |
| ETF 持有数量 | 4 |
| 止损率 | 0.07 |
| 调仓周期（交易日） | 10 |
| 标准差风险阈值 | 0.03 |
| 变异系数风险阈值 | 0.5 |

---

## 二、项目整体架构

### 2.1 架构总览

项目采用**三段式流水线架构**，三个脚本顺序执行，前一个脚本的输出作为后一个脚本的输入，形成完整的"数据 → 因子 → 回测"数据流：

```
┌──────────────────────┐      ┌────────────────────────┐      ┌──────────────────────────┐
│  1ETF数据下载.py      │ ──▶  │  2动量指标计算.py        │ ──▶  │  3ETF轮动策略_回测.py      │
│  Tushare API → 宽表   │      │  宽表 → 因子宽表         │      │  因子宽表 → 回测结果       │
└──────────────────────┘      └────────────────────────┘      └──────────────────────────┘
        │                              │                              │
        ▼                              ▼                              ▼
  ETF日线宽表.csv            ETF日线宽表_因子添加.csv         output/ETF轮动回测结果/
  close_picture/*.png                                         ├── backtest_daily_nav.csv
                                                              ├── backtest_metrics.csv
                                                              ├── rebalance_records.csv
                                                              └── backtest_equity_curve.png
```

### 2.2 数据流详解

1. **数据采集层**（`1ETF数据下载.py`）
   - 读取 `.env` 中的 `ETF_POOL` 配置
   - 调用 Tushare `fund_daily` 与 `fund_adj` 接口
   - 计算**前复权价格**（原始价 × 复权因子）
   - 拼接为宽表，并为每个 ETF 绘制收盘价图

2. **因子计算层**（`2动量指标计算.py`）
   - 读取 `output/ETF日线宽表.csv`
   - 按 `ts_code` 分组，分别计算三类因子
   - 拼接新增列后输出 `ETF日线宽表_因子添加.csv`

3. **回测引擎层**（`3ETF轮动策略_回测.py`）
   - 读取因子宽表，构造 `trade_date × ts_code` 的价格/因子透视表
   - 按交易日逐日遍历，执行：风险减半仓 → 止损 → 调仓 → 现金利息 → 净值计算
   - 汇总输出回测指标、每日净值、调仓记录与净值曲线

### 2.3 策略架构

回测引擎内部按交易日循环执行以下逻辑链：

```
每个交易日 t：
 ┌──────────────────────────────────────────────────────────┐
 │ 1. 风险减半仓检测：std > 0.03 或 CV > 0.5 → 卖出一半     │
 │    （每个标的仅触发一次，用 risk_half_triggered 跟踪）   │
 ├──────────────────────────────────────────────────────────┤
 │ 2. 止损检测：(current_price - buy_price)/buy_price      │
 │    <= -STOP_LOSS_RATE → 全部卖出并清除标记               │
 ├──────────────────────────────────────────────────────────┤
 │ 3. 调仓（仅在 rebalance_dates 中执行）：                  │
 │    - 卖出不在新名单的标的                                 │
 │    - 买入新名单标的（超阈值则只买一半）                   │
 ├──────────────────────────────────────────────────────────┤
 │ 4. 现金利息：cash * (0.01/365)                           │
 ├──────────────────────────────────────────────────────────┤
 │ 5. 当日净值 = cash + Σ(持仓 × 当日收盘价)               │
 └──────────────────────────────────────────────────────────┘
```

**成交规则**：T 日收盘后按动量选股，T+1 日以 OHLC4（开高低收均价）成交；佣金万 5，单笔最低 5 元。

---

## 三、项目目录结构

```
ETF超级轮回四象轮动稳健策略/
├── 1ETF数据下载.py              # 模块1：ETF 数据下载与复权处理
├── 2动量指标计算.py              # 模块2：动量与风险因子计算
├── 3ETF轮动策略_回测.py          # 模块3：策略回测引擎
├── README.md                     # 项目说明
├── CODE_WIKI.md                  # 本代码 Wiki 文档
├── .env                          # 环境配置（Token、ETF池、策略参数）
├── __pycache__/
│   └── 2动量指标计算.cpython-39.pyc
├── close_picture/                # ETF 收盘价图表目录
│   ├── 159915_SZ_close.png
│   ├── 159985_SZ_close.png
│   ├── 510300_SH_close.png
│   ├── 511580_SH_close.png
│   ├── 512890_SH_close.png
│   ├── 513300_SH_close.png
│   ├── 518880_SH_close.png
│   └── 561360_SH_close.png
└── output/                       # 输出目录
    ├── ETF日线宽表.csv            # 模块1产物：原始+复权日线宽表
    ├── ETF日线宽表_因子添加.csv   # 模块2产物：含因子宽表
    └── ETF轮动回测结果/          # 模块3产物：回测结果
        ├── backtest_daily_nav.csv      # 每日净值
        ├── backtest_equity_curve.png   # 净值曲线图
        ├── backtest_metrics.csv        # 回测指标
        └── rebalance_records.csv       # 调仓记录
```

### 3.1 关键数据文件字段说明

#### `ETF日线宽表.csv`（模块1输出 / 模块2输入）

| 字段 | 含义 |
|------|------|
| ts_code | ETF 代码（如 `510300.SH`） |
| trade_date | 交易日期（`YYYYMMDD` 字符串） |
| open / high / low / close | **复权后**的开高低收价格 |
| vol | 成交量 |
| amount | 成交额（未复权） |
| adj_factor | 复权因子 |

#### `ETF日线宽表_因子添加.csv`（模块2输出 / 模块3输入）

在上述基础上增加：

| 字段 | 含义 |
|------|------|
| 动量 | 年化收益 × R²，衡量趋势强度与稳定性 |
| 标准差_score | (20日收益率标准差 + 5日收益率标准差) / 2 |
| 变异系数_CV | 20日成交额标准差 / 20日成交额均值 |
| amount_adj | 复权后成交额 = amount × adj_factor |

#### `backtest_daily_nav.csv`（模块3输出）

| 字段 | 含义 |
|------|------|
| trade_date | 交易日期 |
| nav | 当日组合净值 |
| holdings | 持仓标的列表（逗号分隔） |
| cash_ratio | 现金占比 |
| holding_ratios | 各标的持仓占比（`code:ratio` 格式） |
| return | 当日收益率 |

#### `rebalance_records.csv`（模块3输出）

记录每一笔交易，字段包括 `exec_date`、`signal_date`、`sell_code`、`buy_code`、`sell_price_ohlc4`、`buy_price_ohlc4`、`sell_commission`、`buy_commission`、`cash_before_trade`、`nav_after_trade_eod`、`action`（调仓买入/调仓卖出/止损/风险减半仓）、`holdings`、`cash_ratio`、`holding_ratios`。

---

## 四、主要模块职责

### 4.1 模块职责矩阵

| 模块文件 | 职责 | 输入 | 输出 |
|----------|------|------|------|
| `1ETF数据下载.py` | 从 Tushare 拉取 ETF 日线与复权因子，生成复权宽表与收盘价图 | `.env`（ETF_POOL） | `output/ETF日线宽表.csv` + `close_picture/*.png` |
| `2动量指标计算.py` | 计算动量、标准差、变异系数三类因子 | `output/ETF日线宽表.csv` | `output/ETF日线宽表_因子添加.csv` |
| `3ETF轮动策略_回测.py` | 执行动量轮动回测，含风控/止损/调仓 | `output/ETF日线宽表_因子添加.csv` + `.env` | `output/ETF轮动回测结果/*` |

### 4.2 模块间依赖

三个模块构成严格的线性数据管道，**必须按顺序执行**，且不可跳过任意一步（后续模块依赖前序模块的 CSV 产物）：

```
1ETF数据下载.py ──必须先于──▶ 2动量指标计算.py ──必须先于──▶ 3ETF轮动策略_回测.py
```

### 4.3 外部依赖

- **数据源**：Tushare Pro API（`fund_basic` / `fund_daily` / `fund_adj`）
- **配置**：`.env` 文件（Token、ETF 池、策略参数）

---

## 五、关键类与函数说明

本项目为**函数式风格**，无自定义类，所有逻辑以函数 + 顶层常量组织。

### 5.1 模块1：`1ETF数据下载.py`

#### 常量 / 配置

| 名称 | 类型 | 说明 |
|------|------|------|
| `start_date` | str | 数据起始日期 `20160101`（硬编码于函数内） |
| `end_date` | str | 数据结束日期 `20190601`（硬编码，注释中含当日版本） |
| `fields` | str | 拉取字段：`ts_code,trade_date,open,high,low,close,vol,amount` |

#### 函数清单

##### `load_env_file()`
- **职责**：从同目录 `.env` 读取环境变量（不覆盖系统同名变量）。
- **实现要点**：逐行解析，跳过空行/注释/无 `=` 行；去除值两侧引号；仅当 key 不在 `os.environ` 中时写入。
- **注意**：模块1中此函数定义但未在主流程中调用（Token 被硬编码）。

##### `get_tushare_client()`
- **职责**：返回 Tushare `pro_api` 客户端。
- **实现要点**：直接调用 `ts.set_token(<硬编码token>)` 后 `ts.pro_api()`。
- **⚠️ 安全提示**：源码中 token 硬编码，注释掉了从环境变量读取的逻辑，存在泄露风险，建议改回 `os.getenv("TUSHARE_TOKEN")`。

##### `download_etf_basic()`
- **职责**：下载 ETF 基础信息并保存到 `output/ETF基础信息.csv`。
- **注意**：主流程未调用，作为工具方法保留。

##### `download_fund_daily_wide()`（主入口）
- **职责**：下载多个 ETF 日线 + 复权因子，生成复权价格后上下拼接保存，并绘制收盘价图。
- **流程**：
  1. 用正则从 `.env` 提取 `ETF_POOL` JSON
  2. 按代码前缀（`5`→SH，`1`→SZ）添加交易所后缀
  3. 逐个 ETF 调用 `fund_daily` + `fund_adj`
  4. 合并复权因子，`ffill().bfill().fillna(1.0)` 处理缺失
  5. 计算**前复权价格** = 原始价 × adj_factor
  6. 拼接为宽表，统一日期格式输出
  7. 为每个 ETF 绘制收盘价折线图（含复权日红点标记），保存到 `close_picture/`
- **入口**：`if __name__ == "__main__": download_fund_daily_wide()`

### 5.2 模块2：`2动量指标计算.py`

#### 常量 / 配置

| 名称 | 值 | 说明 |
|------|------|------|
| `LOOKBACK_DAYS` | 20 | 动量计算回溯窗口 |
| `INPUT_PATH` | `output/ETF日线宽表.csv` | 输入路径 |
| `OUTPUT_PATH` | `output/ETF日线宽表_因子添加.csv` | 输出路径 |

#### 函数清单

##### `calc_momentum_score(close_series) -> pd.Series`
- **职责**：计算核心动量指标 = 年化收益 × R²。
- **算法**：
  1. 取 `LOOKBACK_DAYS + 1` 长度窗口
  2. 对收盘价取对数 `y = log(window)`
  3. 构造线性权重 `weights = linspace(1, 2, len)`（近期权重更高）
  4. 加权线性回归 `np.polyfit(x, y, 1, w=weights)` 得 slope、intercept
  5. 年化收益 = `exp(slope × 250) - 1`
  6. 加权 R² = `1 - ss_res/ss_tot`（ss_res、ss_tot 均加权）
  7. 动量 = 年化收益 × R²
- **边界**：窗口含 ≤0 或 NaN 值则跳过；`ss_tot=0` 时 R²=0。

##### `calc_std_score(close_series) -> pd.Series`
- **职责**：计算 `(20日收益率标准差 + 5日收益率标准差) / 2`。
- **实现**：`pct_change()` 后两段 rolling std 平均。

##### `calc_cv_score(amount_series) -> pd.Series`
- **职责**：计算变异系数 CV = `20日成交额标准差 / 20日成交额均值`。
- **实现**：rolling mean 与 std 作商。

#### 主流程（顶层脚本）
1. 读取宽表，转 `trade_date` 为 datetime，按 `ts_code, trade_date` 排序
2. 按 `ts_code` 分组 apply 三个因子函数
3. 额外计算 `amount_adj = amount × adj_factor`
4. `dropna()` 后写入输出 CSV

### 5.3 模块3：`3ETF轮动策略_回测.py`

#### 常量 / 配置

| 名称 | 值 | 说明 |
|------|------|------|
| `INPUT_PATH` | `output/ETF日线宽表_因子添加.csv` | 因子宽表输入 |
| `OUTPUT_DIR` | `output` | 输出根目录 |
| `BACKTEST_DIR` | `output/ETF轮动回测结果` | 回测结果目录 |
| `INITIAL_CAPITAL` | 100000 | 初始资金 |
| `COMMISSION_RATE` | 0.0005 | 佣金率（万5） |
| `COMMISSION_MIN` | 5.0 | 单笔最低佣金（元） |
| `RISK_CONTROL_STD_THRESHOLD` | 0.03 | 标准差风控阈值 |
| `RISK_CONTROL_CV_THRESHOLD` | 0.5 | 变异系数风控阈值 |

#### 函数清单

##### `load_env_file()`
- **职责**：从 `.env` 读取环境变量（不覆盖系统同名变量）。
- **实现要点**：与模块1类似，额外支持去除值内 `#` 注释部分。

##### `get_env_params() -> tuple[int, float, int]`
- **职责**：从环境变量读取 `ETF_HOLD_NUM`、`STOP_LOSS_RATE`、`HOLD_TIME`。
- **默认值**：分别为 `4`、`0.1`、`5`（解析失败时回退）。
- **返回**：`(etf_hold_num, stop_loss_rate, hold_time)`。

##### `commission(notional: float) -> float`
- **职责**：计算佣金 = `max(notional × 0.0005, 5.0)`。
- **边界**：`notional <= 0` 返回 0。

##### `cash_after_buy(cash, price) -> tuple[float, float, float]`
- **职责**：用全部现金按价买入，返回 `(股数, 佣金, 剩余现金)`。
- **算法**：**二分法**（64 次迭代）求解满足 `股数×价格 + 佣金 ≤ 现金` 的最大股数，处理佣金反向影响可买股数的非线性问题。
- **边界**：现金/价格 ≤ 0 或非有限值返回 `(0, 0, cash)`。

##### `proceeds_after_sell(shares, price) -> float`
- **职责**：卖出后实际到账现金 = `股数×价格 - 佣金`。
- **边界**：股数/价格 ≤ 0 或非有限值返回 0。

##### `winners_on(d) -> list[str]`（闭包，定义于 `main` 内）
- **职责**：返回日期 `d` 收盘后选出的动量前 N 名 ETF 代码列表。
- **逻辑**：
  1. 取次日 `nxt = dates[idx+1]`
  2. 筛选当日有动量值且次日有有效 OHLC4 价格的标的
  3. `sub.nlargest(etf_hold_num, "动量")` 取动量最大的 N 只
- **边界**：无次日或无有效标的返回 `[]`。

##### `main()`（主入口）
- **职责**：执行完整回测并输出结果。
- **主要流程**：
  1. 创建输出目录，打印回测参数
  2. 读取因子宽表，构造 OHLC4 = `(open+high+low+close)/4`
  3. 构造 `trade_date × ts_code` 透视表：`ohlc4_raw`、`close_raw`、`std_raw`、`cv_raw`，并 `reindex(dates).ffill()` 统一日历
  4. 逐日生成调仓信号 `winners_list`，按 `i % hold_time == 0` 确定调仓日 `rebalance_dates`（执行日为次日）
  5. 仅当 `winners != prev_winners` 时记录为调仓事件 `events`
  6. 初始化 `cash`、`holdings`、`buy_prices`、`risk_half_triggered`
  7. **逐日循环**：风险减半仓 → 止损 → 调仓 → 现金利息 → 净值计算
  8. 汇总指标：总收益、年化收益、年化波动、夏普、最大回撤、各类交易次数
  9. 输出 `metrics.csv`、`daily_nav.csv`、`rebalance_records.csv`、`equity_curve.png`
- **入口**：`if __name__ == "__main__": main()`

#### 关键状态变量

| 变量 | 类型 | 说明 |
|------|------|------|
| `cash` | float | 当前现金，每日累加利息 |
| `holdings` | dict[code, shares] | 当前持仓 |
| `buy_prices` | dict[code, price] | 各标的买入价（用于止损判断） |
| `risk_half_triggered` | dict[code, bool] | 标的是否已触发过风险减半（每标的仅触发一次） |
| `records` | list[dict] | 全部交易记录 |
| `nav_rows` | list[dict] | 每日净值行 |

---

## 六、依赖关系

### 6.1 Python 第三方库依赖

| 库 | 用途 | 使用模块 |
|----|------|----------|
| `pandas` | 数据处理、透视表、CSV 读写、rolling 计算 | 模块1/2/3 |
| `numpy` | 数值计算、polyfit 回归、isfinite 判断 | 模块2/3 |
| `matplotlib` | 绘制收盘价图、净值曲线 | 模块1/3 |
| `tushare` | Tushare Pro API 客户端 | 模块1 |
| `math` | `exp` 计算年化收益 | 模块2 |
| `os` / `json` / `re` / `pathlib` / `datetime` | 标准库：环境变量、JSON 解析、正则、路径、日期 | 模块1/3 |

### 6.2 模块间数据依赖

```
1ETF数据下载.py
   │ 产出: output/ETF日线宽表.csv
   ▼
2动量指标计算.py
   │ 读取: output/ETF日线宽表.csv
   │ 产出: output/ETF日线宽表_因子添加.csv
   ▼
3ETF轮动策略_回测.py
   │ 读取: output/ETF日线宽表_因子添加.csv + .env
   │ 产出: output/ETF轮动回测结果/*
   ▼
（终端用户）
```

### 6.3 配置依赖

- `.env` 文件需位于三个脚本的同级目录
- 模块1依赖 `.env` 中的 `ETF_POOL`（正则提取 JSON）
- 模块3依赖 `.env` 中的 `ETF_HOLD_NUM`、`STOP_LOSS_RATE`、`HOLD_TIME`
- 模块1的 Tushare Token 当前**硬编码于源码**（非从 `.env` 读取）

---

## 七、项目运行方式

### 7.1 环境准备

#### 环境要求
- Python 3.6+
- 依赖库：`pandas`、`numpy`、`matplotlib`、`tushare`

#### 安装依赖

```bash
pip install pandas numpy matplotlib tushare
```

### 7.2 配置准备

在项目根目录创建 `.env` 文件：

```ini
# Tushare API Token
TUSHARE_TOKEN=your_token_here

# ETF 池配置
ETF_POOL=[
  {"code": "510050", "name": "上证50"},
  {"code": "510880", "name": "红利ETF"},
  {"code": "512800", "name": "银行ETF"},
  {"code": "512880", "name": "证券ETF"},
  {"code": "513300", "name": "纳指ETF"},
  {"code": "513310", "name": "标普500"},
  {"code": "518880", "name": "黄金ETF"},
  {"code": "588000", "name": "科创50"}
]

# 策略参数
ETF_HOLD_NUM=4       # 持有ETF数量
STOP_LOSS_RATE=0.1   # 止损率
HOLD_TIME=5          # 调仓周期（交易日）
```

> 实际产出回测使用的参数为 `ETF_HOLD_NUM=4`、`STOP_LOSS_RATE=0.07`、`HOLD_TIME=10`（见 `backtest_metrics.csv`）。

### 7.3 执行步骤

**必须按顺序执行三个脚本**：

#### 步骤1：下载 ETF 数据

```bash
python 1ETF数据下载.py
```

产出：
- `output/ETF日线宽表.csv`（复权后日线宽表）
- `close_picture/<code>_close.png`（各 ETF 收盘价图）

#### 步骤2：计算动量指标

```bash
python 2动量指标计算.py
```

产出：
- `output/ETF日线宽表_因子添加.csv`（含动量、标准差、变异系数）

#### 步骤3：运行策略回测

```bash
python 3ETF轮动策略_回测.py
```

产出（位于 `output/ETF轮动回测结果/`）：
- `backtest_daily_nav.csv`：每日净值
- `backtest_metrics.csv`：回测指标
- `rebalance_records.csv`：调仓记录
- `backtest_equity_curve.png`：净值曲线图

### 7.4 自定义配置

通过修改 `.env` 可调整：

| 参数 | 说明 |
|------|------|
| `ETF_POOL` | ETF 池，可增删标的 |
| `ETF_HOLD_NUM` | 持有 ETF 数量 |
| `STOP_LOSS_RATE` | 止损率 |
| `HOLD_TIME` | 调仓周期（交易日） |

> 注：模块1中 `start_date`、`end_date` 硬编码于 `download_fund_daily_wide` 函数内，修改回测区间需直接编辑源码（当前为 `20160101` ~ `20190601`）。

---

## 八、策略与算法说明

### 8.1 动量指标

```
动量 = 年化收益 × R²
```

- **年化收益**：基于对数收益率的加权线性回归斜率，年化后 `exp(slope × 250) - 1`
- **R²**：加权决定系数，衡量价格走势稳定性
- **权重**：`np.linspace(1, 2, window)`，近期权重更高
- **窗口**：`LOOKBACK_DAYS + 1 = 21` 个交易日

### 8.2 风险指标

| 指标 | 公式 | 阈值 | 触发动作 |
|------|------|------|----------|
| 标准差_score | `(20日收益率std + 5日收益率std) / 2` | > 0.03 | 减半仓 |
| 变异系数_CV | `20日成交额std / 20日成交额mean` | > 0.5 | 减半仓 |

> 注：`README.md` 中标注的 CV 阈值为 0.7，但源码常量 `RISK_CONTROL_CV_THRESHOLD = 0.5`，以源码为准。实际产出 `backtest_metrics.csv` 亦为 0.5。

### 8.3 风控与止损机制

1. **风险减半仓**：持仓中标的触发风控阈值 → 卖出一半，并标记 `risk_half_triggered[code]=True`，**每标的仅触发一次**
2. **止损**：`(current_price - buy_price) / buy_price <= -STOP_LOSS_RATE` → 全部卖出，并清除该标的的风控标记
3. **调仓减半**：调仓买入时，若标的超阈值，`risk_adjustment = 0.5`，只买原本金额的一半

### 8.4 成交与费用

- **成交价**：T 日选股，T+1 日以 OHLC4 = `(open+high+low+close)/4` 成交
- **佣金**：`max(成交额 × 0.0005, 5.0)`
- **现金利息**：年化 1%，按日计息 `cash × 0.01 / 365`

### 8.5 估值与统计

- **净值**：`cash + Σ(持仓股数 × 当日收盘价)`
- **年化收益**：`(end_nav / start_nav)^(1/years) - 1`，`years = 交易日数 / 252`
- **年化波动**：`日收益std × sqrt(252)`
- **夏普**：`sqrt(252) × 日收益均值 / 日收益std`（无风险利率=0）
- **最大回撤**：`min(nav / cummax(nav) - 1)`

---

## 九、已知问题与改进建议

### 9.1 已知问题

1. **Token 硬编码**：`1ETF数据下载.py` 中 Tushare Token 直接硬编码于源码（且注释掉了环境变量读取逻辑），存在安全风险。
2. **日期范围硬编码**：`start_date`/`end_date` 写死在 `download_fund_daily_wide` 函数内，无法通过配置调整。
3. **阈值文档不一致**：`README.md` 标注 CV 阈值 0.7，源码常量为 0.5，文档与代码不同步。
4. **模块2 无函数封装**：`2动量指标计算.py` 主流程为顶层脚本，无 `main()` 函数与 `if __name__` 守卫，导入即执行。
5. **`download_etf_basic` 未使用**：模块1中定义但主流程未调用。
6. **重复读取 `.env`**：`download_fund_daily_wide` 函数内两次读取并解析 `.env`（一次取池，一次取名称映射），可合并。

### 9.2 改进建议

- 将 Token、日期范围统一迁入 `.env`，恢复环境变量读取
- 同步 README 与源码中的阈值常量
- 为模块2封装 `main()` 并加 `if __name__ == "__main__"` 守卫
- 抽取公共 `.env` 解析为共享工具模块
- 增加滑点、流动性约束以更贴近实盘

---

## 十、许可与声明

- 本项目采用 **MIT 许可证**
- 本策略仅供回测参考，**不构成投资建议**
- 实际投资需考虑交易滑点、流动性等因素
- 建议定期更新 ETF 数据以保证策略有效性

---

*本文档基于项目源码静态分析生成，反映代码当前状态。*
