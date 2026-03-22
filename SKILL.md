---
name: a-stock-orchestrator
description: A股投研指挥官 - 编排调度多个股票分析Skill，串联成完整投研流水线。支持四种模式：板块扫描、板块分析、个股深度分析、持仓体检。最终输出结构化投资简报并自动存档飞书。
---

# A股投研指挥官

编排调度 8 个子 Skill，串联成完整投研流水线。不自己抓数据，只做**调度 + 整合 + 输出**。

## 🎯 四种运行模式

### 模式一：板块扫描（"今天有什么机会？"）

**触发词**：今日机会、扫描市场、找机会、今天买什么、热点

**流程**：
```
Step 1 - 热点扫描
  调用 a-stock-trading-assistant（fetch_stock.py --hot-sectors）
  → 获取当日涨幅前列板块 + 资金流向

Step 2 - 龙头识别
  对 Top 3-5 热点板块，调用 a-stock-leader-identification
  → 每个板块锁定 1-2 只龙头候选

Step 3 - 基本面排雷
  对候选个股，调用 a-stock-fundamental-screening
  → 排除 ST、亏损、减持等风险标的

Step 4 - 量价验证
  对通过排雷的个股，调用 a-stock-volume-price
  → 确认走势真实性，排除诱多

Step 5 - 深度分析（Top 2-3）
  默认：stock-research-engine
  辅助（如有 Token）：tradingagents-analysis
  → 输出完整研报

Step 6 - 汇总输出投资简报
```

### 模式二：板块分析（"帮我分析 XX 板块"）

**触发词**：分析XX板块、XX行业怎么样、板块摸底

**流程**：
```
Step 1 - 板块概况
  调用 akshare-stock 获取板块行情数据
    → stock_board_industry_name_em() 或 stock_board_concept_name_em()
  调用 a-stock-trading-assistant 获取板块实时数据

Step 2 - 热点新闻与资金流向
  调用 akshare-stock 获取板块资金流向数据
  用 web_search 搜索板块近期热点新闻（最近3天）
  → 整理板块驱动因素

Step 3 - 龙头识别
  调用 a-stock-leader-identification
  → 板块内找真龙 + 跟风股对比

Step 4 - 成分股扫描与排雷
  调用 akshare-stock 获取板块成分股列表
    → stock_board_industry_cons_em(symbol="板块名")
  调用 a-stock-fundamental-screening 对主要成分股排雷
  → 输出风险标的清单

Step 5 - 量价验证（Top 3）
  调用 a-stock-volume-price
  → 确认龙头走势

Step 6 - 深度分析（龙头股）
  默认：stock-research-engine
  辅助（如有 Token）：tradingagents-analysis

Step 7 - 输出板块分析报告
```

### 模式三：个股深度分析（"帮我看看 600519"）

**触发词**：分析XX、看看XX、XX怎么样、帮我看看这个票、股票代码

**流程**：
```
Step 1 - 实时行情
  调用 a-stock-trading-assistant（fetch_stock.py --code XXX）
  → 当前价、涨跌幅、成交量、技术指标

Step 2 - 历史数据
  调用 tushare 获取 K 线 + 财务数据
  → 近30日K线、PE/PB/ROE等

Step 3 - 基本面排雷
  调用 a-stock-fundamental-screening
  → 排雷检查

Step 4 - 量价验证
  调用 a-stock-volume-price
  → 量价关系判断

Step 5 - 深度研报
  主力：stock-research-engine（按其分析框架执行完整6步）
  辅助（如有 Token）：tradingagents-analysis → 多智能体交叉验证

Step 6 - 输出个股投资简报
```

### 模式四：持仓体检（"看看我的持仓"）

**触发词**：持仓、我的股票、体检、盈亏

**流程**：
```
Step 1 - 持仓汇总
  调用 a-stock-portfolio-monitor（portfolio.py analyze）
  → 总盈亏、各股盈亏

Step 2 - 逐股体检
  对每只持仓股执行模式三的 Step 1-5
  → 止损止盈建议

Step 3 - 调仓建议
  综合所有持仓分析，输出：
  - 建议卖出（触及止损/基本面恶化）
  - 建议减仓（涨幅达标）
  - 建议持有（趋势完好）
  - 建议加仓（回调到位/基本面改善）

Step 4 - 输出持仓体检报告
```

---

## 📋 子 Skill 调度清单

| 子 Skill | 用途 | 调用方式 |
|----------|------|----------|
| akshare-stock | 历史数据/财务/板块/资金流向 | 读取 SKILL.md 获取 API 调用方法，用 exec 执行 Python |
| a-stock-trading-assistant | 实时行情/热点板块 | exec 执行 scripts/fetch_stock.py |
| stock-research-engine | 深度研报（主力） | 读取 SKILL.md + references/analysis-framework.md，按框架执行 |
| tradingagents-analysis | 多智能体分析（辅助） | 需 TRADINGAGENTS_TOKEN，exec 调用 API |
| a-stock-fundamental-screening | 基本面排雷 | 读取 SKILL.md 获取筛选规则 |
| a-stock-leader-identification | 龙头股识别 | 读取 SKILL.md 获取识别规则 |
| a-stock-volume-price | 量价关系验证 | 读取 SKILL.md 获取验证规则 |
| a-stock-portfolio-monitor | 持仓管理 | exec 执行 scripts/portfolio.py |

### 数据源分工

| 场景 | 主数据源 | 说明 |
|------|----------|------|
| 实时行情 | a-stock-trading-assistant | 腾讯财经/东方财富实时数据 |
| 历史 K 线 | tushare | `pro.daily()` |
| 财务指标 | tushare | `pro.fina_indicator()` |
| 板块成分股 | tushare / akshare | `pro.ths_member()` 或 `stock_board_industry_cons_em()` |
| 资金流向 | tushare | `pro.moneyflow()` |
| 资讯新闻 | tushare | `pro.news()` |

> **注意**：akshare 从海外服务器直连国内数据源可能受限，tushare Pro 支持海外访问，优先使用。

---

## 📤 输出规范

### 投资简报模板（每次分析必输出）

```markdown
# [模式] 投资简报

> 生成时间：YYYY-MM-DD HH:MM | 数据截至：YYYY-MM-DD

## 📌 结论先行
一句话核心判断（看多/看空/中性 + 理由）

## 📊 核心数据
### 行情概览
| 指标 | 数值 |
|------|------|
| 当前价 | XX.XX |
| 涨跌幅 | +X.XX% |
| 成交额 | XX.XX 亿 |
| PE(TTM) | XX.X |
| ... | ... |

### 基本面
- ROE: XX%
- 营收增速: XX%
- ...

### 技术面
- 均线系统: ...
- 量价关系: ...
- ...

## ⚠️ 风险提示
1. **[高/中/低]** 风险描述
2. ...

## 💡 操作建议
- **方向**: 做多/观望/回避
- **入场区间**: XX.XX - XX.XX 元
- **止损位**: XX.XX 元
- **止盈位**: XX.XX 元
- **仓位**: XX%
- **核心理由**: ...

## 📎 深度研报
[stock-research-engine 完整输出]

## 🤖 多智能体辅助（如有）
[tradingagents-analysis 关键结论摘要]
```

### 板块分析报告额外包含
```markdown
## 🏭 板块概况
- 板块名称 / 概念
- 板块涨跌幅 / 资金净流入
- 近期热点新闻（3条以内）

## 🏆 龙头股
| 排名 | 股票 | 代码 | 涨幅 | 理由 |
|------|------|------|------|------|

## ⛔ 风险标的（排雷结果）
| 股票 | 代码 | 风险类型 | 原因 |
|------|------|----------|------|
```

### 持仓体检报告额外包含
```markdown
## 💼 持仓汇总
| 股票 | 成本 | 现价 | 盈亏 | 盈亏% |
|------|------|------|------|-------|
| **总计** | | | **+XX元** | **+X.X%** |

## 🔄 调仓建议
| 操作 | 股票 | 理由 |
|------|------|------|
```

---

## 📁 飞书存档（可选）

每次分析完成后，可自动创建飞书文档存档。

- **父节点**: 通过配置设置飞书 Wiki 节点 ID
- **文档命名规则**:
  - 个股分析: `[日期] 个股分析 - 股票名称(代码)`
  - 板块扫描: `[日期] 每日板块扫描`
  - 板块分析: `[日期] 板块分析 - 板块名称`
  - 持仓体检: `[日期] 持仓体检`
- **工具**: 使用 feishu_create_doc 创建，将投资简报 Markdown 作为内容

---

## ⚙️ 依赖与配置

### 必需
- Python 3.10+
- tushare (`pip install tushare`) — 需注册 https://tushare.pro 获取 Token

### 数据源配置

创建 `config/tushare-tokens.json`（不要提交到 Git）：
```json
{
  "primary": "你的tushare token（主力，≥120积分）",
  "news": "资讯专用token（可选）",
  "backup": "备用token（可选）"
}
```

```python
import tushare as ts
ts.set_token("从配置文件读取")
pro = ts.pro_api()

# 日K线
pro.daily(ts_code='002460.SZ', start_date='20260101', end_date='20260322')
# 财务指标（需2000积分）
pro.fina_indicator(ts_code='002460.SZ')
# 资金流向（需5000积分）
pro.moneyflow(ts_code='002460.SZ')
# 板块成分股
pro.ths_member(ts_code='885756.TI')
# 资讯新闻
pro.news(ts_code='002460.SZ', src='sina', start_date='20260320', end_date='20260322')
```

备用数据源：a-stock-trading-assistant（腾讯财经，用于实时行情补充）

### 可选依赖

| 依赖 | 用途 | 说明 |
|------|------|------|
| TRADINGAGENTS_TOKEN | 多智能体分析 | 格式 `ta-sk-*`，获取: https://app.510168.xyz |
| akshare | 补充数据源 | 海外服务器可能受限 |
| feishu 工具 | 飞书存档 | 需要 OpenClaw 飞书插件 |

### 环境变量
```bash
# 可选，多智能体分析
export TRADINGAGENTS_TOKEN="ta-sk-xxx"

# 可选，自托管后端
# export TRADINGAGENTS_API_URL="https://your-server:8000"
```

---

## 🧩 依赖的子 Skill

使用前需安装以下 Skill（通过 ClawHub）：

```bash
clawhub install akshare-stock
clawhub install a-stock-trading-assistant
clawhub install stock-research-engine
clawhub install tradingagents-analysis
clawhub install a-stock-fundamental-screening
clawhub install a-stock-leader-identification
clawhub install a-stock-volume-price
clawhub install a-stock-portfolio-monitor
```

---

## ⚠️ 免责声明

- 所有分析仅供个人研究参考，不构成投资建议
- 数据来源于公开市场信息，可能存在延迟
- 投资有风险，入市需谨慎
- 最终决策权在用户手中
