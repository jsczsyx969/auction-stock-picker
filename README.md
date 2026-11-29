# A 股选股系统 · GitHub Actions 自动版

> 三仓合一版本（2026-11-29）：以本仓为基座，合并 `jingjia-auto`、`jingjia-stock-selector` 的策略逻辑，清理冗余文件。
> 仅供个人量化研究，不构成投资建议。

## 自动流程

| 流程 | 触发（北京时间） | 工作流 |
|---|---|---|
| 竞价选股 v3 | 交易日 **9:26** | `.github/workflows/auction.yml` |
| 形态选股 + 广度择时 | 交易日 **19:15** | `.github/workflows/shape.yml` |

结果均归档到 `results/` 目录，由 workflow 自动 commit 回仓库永久留存。

## 目录结构

```
.
├── auction_stock_picker.py    # v1 数据底座（v3 依赖，勿删）
├── auction_top3_v3.py         # ★ v3 竞价选股（当前默认）
├── stock_shape_selector.py    # ★ 形态选股 + 广度择时
├── wechat_push.py             # 微信推送底层模块
├── daily_push.py              # 本地定时任务入口
├── push_from_results.py       # 云端 Actions 推送入口
├── v6/                        # ★ v6 免费竞价策略（合并自 jingjia-auto）
│   ├── strategy_v6.py         #   评分核心（纯数据输入输出）
│   ├── free_data.py           #   免费数据源（腾讯+东财）
│   ├── run_daily.py           #   每日选股入口
│   ├── run_backtest_v6.py     #   回测
│   └── notify.py              #   推送
├── archive/
│   └── auction_v5_tushare.py  # v5 归档（需 Tushare Token，方法论参考）
├── docs/
│   └── STRATEGIES.md          # ★ 策略全集（原4份文档合并）
└── results/                   # 选股结果归档
```

## 策略矩阵

| 脚本 | 策略 | 数据源 | 状态 |
|---|---|---|---|
| `auction_top3_v3.py` | v3：情绪开关+稳健评分+双区Top3 | 东财/腾讯/DEMO | **默认运行** |
| `stock_shape_selector.py` | 六形态突破+广度择时 | 新浪日K+腾讯 | 盘后运行 |
| `v6/run_daily.py` | v6：免费竞价+板块热度修复 | 腾讯+东财免费源 | 手动/可选 |
| `auction_stock_picker.py` | v1：6约束+9维评分 | 东财/腾讯/DEMO | 数据底座 |
| `archive/auction_v5_tushare.py` | v5：情绪+连板接力 | Tushare Pro（需Token） | 归档参考 |

> 完整策略说明见 [`docs/STRATEGIES.md`](docs/STRATEGIES.md)。

## 核心逻辑速览

- **v3**：融合 4 类方法——市场情绪开关（退潮空仓）、竞价三因子解耦、稳健评分（0.6 加权+0.4 最差维度）、双区输出+开盘确认清单。硬过滤：科创板/股价<15元/ST/一字板。
- **形态选股**：两层漏斗——先用中性宽基样本判市场广度（≥62% 满仓 / 48-62% 轻仓 / <48% 空仓），再对强势股池识别 6 种形态。广度样本与选股池分开，避免幸存者偏差。
- **v6**：修复 v5 板块热度写死漏洞（真实统计同板块涨停家数）、新增量价匹配校验（高开无量重罚）、开盘点校准（4-7% 黄金区）。

## 工作原理

- **触发**：cron 用 UTC。竞价 `26 1 * * 1-5` = 北京 9:26；形态 `15 11 * * 1-5` = 北京 19:15。支持 Actions 手动触发。
- **数据源**：竞价用东财→腾讯→DEMO 三级降级；形态用新浪日 K+腾讯，失败跳过该股不中断。
- **推送**：Server酱 Turbo，推送失败不影响归档。

## GitHub 使用

1. **Settings → Actions → General → Workflow permissions** 勾选 **Read and write**。
2. **Settings → Secrets and variables → Actions** 添加 `SERVERCHAN_SENDKEY`。
3. **Actions** 标签页可手动 "Run workflow" 测试。
4. 交易日 9:26 竞价、19:15 形态自动运行，结果推送微信并归档。

> **时区**：GitHub Actions cron 用 UTC，北京时间 = UTC + 8。

## 本地运行

```bash
pip install -r requirements.txt

# v3 竞价选股（默认）
python auction_top3_v3.py --source eastmoney --no-chart

# 形态选股 + 广度择时
python stock_shape_selector.py --top 15
python stock_shape_selector.py --top 12 --no-chart
python stock_shape_selector.py --demo

# v6 免费竞价（需 cd v6）
cd v6 && python run_daily.py && python run_backtest_v6.py

# v5 归档版（需 Tushare Token）
export TUSHARE_TOKEN=你的token
python archive/auction_v5_tushare.py
```

## 本次整理说明（2026-11-29）

| 变更 | 说明 |
|---|---|
| 删除 `auction_stock_picker_v2.py` | v2 旧策略，零引用 |
| 归档 `auction_v5_tushare.py` → `archive/` | 需 Token，保留方法论参考 |
| 合并 `jingjia-auto` 的 v6 策略 → `v6/` | 板块热度修复+量价匹配校验 |
| 4 份策略文档合并 → `docs/STRATEGIES.md` | 去重精简 |
| 三仓合一 | 以本仓为唯一主仓 |

## 免责声明

本系统仅供个人研究、策略复盘和数据分析，不构成任何投资建议。竞价、打板、短线交易风险高，形态选股存在假突破风险，请独立判断、自负盈亏。
