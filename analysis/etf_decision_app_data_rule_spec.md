# ETF 决策监控 App 数据规格、规则细则与异常状态

## 1. 文档定位

这份文档补充 `etf_decision_app_final_prd.md`，用于把 PRD 里的产品能力落到工程实现层。

它回答五个问题：

1. **数据规格**：系统要存哪些数据，字段名、类型、单位、更新频率是什么。
2. **规则细则**：右侧分、左侧分、资金持续性、风险否决怎么计算。
3. **动作优先级**：多个动作同时触发时，最终应该输出哪一个。
4. **对象模型**：前端本地版需要哪些 TypeScript 对象和本地表。
5. **异常状态**：数据缺失、接口失败、AI 识别不确定、规则冲突时怎么展示和降级。

核心原则：

- 规则引擎负责计算，不让 AI 黑箱决定买卖。
- AI 负责截图识别、研报摘要、主题归类、解释生成和复盘归因。
- 所有动作必须可解释。
- 风险否决优先级高于评分。
- 左侧机会仓位必须小于右侧趋势仓位。

## 2. 通用数据约定

### 2.1 时间与日期

| 字段类型 | 格式 | 说明 |
|---|---|---|
| 交易日 | `YYYY-MM-DD` | 例如 `2026-06-20` |
| 时间戳 | ISO 8601 | 例如 `2026-06-20T10:30:00+08:00` |
| 时区 | `Asia/Shanghai` | A 股和用户本地展示统一按北京时间 |

### 2.2 数值单位

| 数据 | 单位 | 示例 | 说明 |
|---|---|---:|---|
| 价格 | 元 | `1.236` | ETF 价格 |
| 金额 | 元 | `10512.35` | 市值、成本、成交额、资金流 |
| 百分比 | 百分点 | `4.04` | 表示 `4.04%`，不是 `0.0404` |
| 比率 | 倍数 | `1.35` | 量比、成交额倍数 |
| 排名 | 正整数 | `1` | 数字越小越靠前 |
| 分数 | 0-100 | `82` | 右侧分、左侧分、风险分 |

### 2.3 ETF 代码格式

第一版统一存 6 位代码：

```text
512760
159915
588000
```

如果后续需要交易所后缀，再派生：

```text
512760.SH
159915.SZ
```

推荐字段设计：

| 字段 | 示例 | 说明 |
|---|---|---|
| `etf_code` | `512760` | 业务主键 |
| `exchange` | `SH` | 可选：`SH`、`SZ`、`BJ`、`HK` |
| `symbol` | `512760.SH` | 后端或数据源需要时使用 |

### 2.4 空值处理

| 值 | 含义 | 规则 |
|---|---|---|
| `null` | 数据缺失 | 不参与加分，进入异常提示 |
| `0` | 确认数值为 0 | 可以参与计算 |
| `unknown` | AI 或数据源无法判断 | 需要人工确认 |
| `stale` | 数据过期 | 可以展示，但不能给强买入/加仓 |

### 2.5 数据可信度

所有非用户确认数据都建议带可信度。

| 字段 | 类型 | 说明 |
|---|---|---|
| `source` | string | 数据来源，例如 `manual`、`ai_ocr`、`akshare`、`csv_import` |
| `confidence` | number | 0-1，AI 或匹配规则的置信度 |
| `confirmed_by_user` | boolean | 是否经过用户确认 |
| `updated_at` | datetime | 更新时间 |

## 3. 数据规格

### 3.1 ETF 基础信息 `EtfMaster`

用于描述一只 ETF 的静态信息。

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `etf_code` | string | 是 | 6 位 ETF 代码 |
| `etf_name` | string | 是 | ETF 名称 |
| `exchange` | enum | 否 | `SH`、`SZ`、`BJ`、`HK` |
| `fund_type` | enum | 否 | `broad_index`、`sector`、`theme`、`bond`、`commodity`、`qdii`、`other` |
| `tracking_index` | string | 否 | 跟踪指数 |
| `primary_theme_id` | string | 否 | 主主题 ID |
| `theme_axis` | enum | 否 | `tech_growth`、`big_finance`、`resource_cycle`、`repair_defense`、`broad_market`、`other` |
| `enabled` | boolean | 是 | 是否启用 |
| `created_at` | datetime | 是 | 创建时间 |
| `updated_at` | datetime | 是 | 更新时间 |

示例：

```json
{
  "etf_code": "512760",
  "etf_name": "半导体ETF",
  "exchange": "SH",
  "fund_type": "theme",
  "tracking_index": "中证全指半导体产品与设备指数",
  "primary_theme_id": "semiconductor",
  "theme_axis": "tech_growth",
  "enabled": true,
  "created_at": "2026-06-20T10:00:00+08:00",
  "updated_at": "2026-06-20T10:00:00+08:00"
}
```

### 3.2 ETF 主题映射 `EtfThemeMapping`

用于把 ETF 和板块资金、研报资讯、产业链关键词连接起来。

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `mapping_id` | string | 是 | 映射 ID |
| `etf_code` | string | 是 | ETF 代码 |
| `primary_theme_id` | string | 是 | 主主题 |
| `primary_theme_name` | string | 是 | 主主题名称 |
| `theme_axis` | enum | 是 | 轮动轴 |
| `related_theme_ids` | string[] | 否 | 相关主题 |
| `sector_keywords` | string[] | 是 | 板块资金匹配关键词 |
| `report_keywords` | string[] | 是 | 研报匹配关键词 |
| `negative_keywords` | string[] | 否 | 排除关键词 |
| `source` | enum | 是 | `manual`、`ai`、`imported` |
| `confidence` | number | 是 | 0-1 |
| `confirmed_by_user` | boolean | 是 | 是否人工确认 |

示例：

```json
{
  "mapping_id": "map_512760_semiconductor",
  "etf_code": "512760",
  "primary_theme_id": "semiconductor",
  "primary_theme_name": "半导体",
  "theme_axis": "tech_growth",
  "related_theme_ids": ["chip", "ai_compute", "domestic_substitution"],
  "sector_keywords": ["半导体", "芯片", "集成电路", "设备", "材料"],
  "report_keywords": ["半导体设备", "晶圆代工", "国产替代", "先进封装"],
  "negative_keywords": ["港股半导体"],
  "source": "manual",
  "confidence": 1,
  "confirmed_by_user": true
}
```

### 3.3 ETF 行情快照 `EtfQuoteSnapshot`

用于计算量价、盈亏、技术位置。

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `etf_code` | string | 是 | ETF 代码 |
| `trade_date` | date | 是 | 交易日 |
| `quote_time` | datetime | 否 | 行情时间 |
| `open` | number | 否 | 开盘价 |
| `high` | number | 否 | 最高价 |
| `low` | number | 否 | 最低价 |
| `close` | number | 是 | 当前价或收盘价 |
| `prev_close` | number | 否 | 昨收 |
| `change_pct` | number | 否 | 涨跌幅，百分点 |
| `volume` | number | 否 | 成交量 |
| `amount` | number | 否 | 成交额，元 |
| `turnover_rate` | number | 否 | 换手率，百分点 |
| `volume_ratio` | number | 否 | 当前成交量 / 20 日均量 |
| `amount_ratio` | number | 否 | 当前成交额 / 20 日均成交额 |
| `ma5` | number | 否 | 5 日均线 |
| `ma20` | number | 否 | 20 日均线 |
| `ma60` | number | 否 | 60 日均线 |
| `price_percentile_250d` | number | 否 | 近 250 日价格分位，0-100 |
| `drawdown_from_250d_high` | number | 否 | 距近 250 日高点回撤，百分点 |
| `source` | string | 是 | 数据源 |
| `stale` | boolean | 是 | 是否过期 |

### 3.4 板块资金快照 `SectorFlowSnapshot`

用于判断主线、轮动、一日游风险。

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `sector_id` | string | 是 | 板块 ID |
| `sector_name` | string | 是 | 板块名称 |
| `sector_type` | enum | 是 | `industry`、`concept`、`theme_axis` |
| `trade_date` | date | 是 | 交易日 |
| `flow_today` | number | 否 | 今日净流入，元 |
| `flow_3d` | number | 否 | 3 日净流入，元 |
| `flow_5d` | number | 否 | 5 日净流入，元 |
| `flow_10d` | number | 否 | 10 日净流入，元 |
| `rank_today` | number | 否 | 今日资金排名 |
| `rank_3d` | number | 否 | 3 日资金排名 |
| `rank_5d` | number | 否 | 5 日资金排名 |
| `rank_10d` | number | 否 | 10 日资金排名 |
| `continuity_score` | number | 否 | 资金持续性分，0-100 |
| `continuity_label` | enum | 否 | `new_start`、`mainline_continue`、`high_level_diverge`、`ebb`、`one_day_risk`、`unknown` |
| `source` | string | 是 | 数据源 |
| `stale` | boolean | 是 | 是否过期 |

### 3.5 研报资讯 `ResearchReport`

用于业绩支撑、催化验证和风险提示。

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `report_id` | string | 是 | 研报 ID |
| `title` | string | 是 | 标题 |
| `org_name` | string | 否 | 机构名称 |
| `publish_date` | date | 是 | 发布日期 |
| `source_url` | string | 否 | 来源链接 |
| `raw_text_available` | boolean | 是 | 是否有正文 |
| `summary` | string | 否 | AI 摘要 |
| `core_view` | string | 否 | 核心观点 |
| `performance_evidence` | string[] | 否 | 业绩支撑证据 |
| `catalysts` | string[] | 否 | 催化因素 |
| `risk_points` | string[] | 否 | 风险提示 |
| `related_theme_ids` | string[] | 否 | 关联主题 |
| `related_etf_codes` | string[] | 否 | 关联 ETF |
| `ai_confidence` | number | 否 | AI 关联置信度 |
| `confirmed_by_user` | boolean | 是 | 是否人工确认 |

### 3.6 持仓对象 `Holding`

用于用户真实持仓监控。

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `holding_id` | string | 是 | 持仓 ID |
| `account_id` | string | 否 | 账户 ID |
| `etf_code` | string | 是 | ETF 代码 |
| `etf_name` | string | 是 | ETF 名称 |
| `cost_price` | number | 是 | 成本价 |
| `shares` | number | 是 | 持仓份额 |
| `buy_date` | date | 否 | 买入日期 |
| `target_weight` | number | 否 | 目标仓位，百分点 |
| `stop_loss_price` | number | 否 | 止损价 |
| `stop_loss_pct` | number | 否 | 止损比例，百分点 |
| `strategy_type` | enum | 否 | `right_side`、`left_side`、`unknown` |
| `note` | string | 否 | 买入理由 |
| `source` | enum | 是 | `manual`、`ai_screenshot`、`csv_import` |
| `confirmed_by_user` | boolean | 是 | 是否人工确认 |
| `created_at` | datetime | 是 | 创建时间 |
| `updated_at` | datetime | 是 | 更新时间 |

### 3.7 截图识别任务 `ScreenshotImportJob`

用于管理 AI 截图识别流程。

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `job_id` | string | 是 | 任务 ID |
| `image_id` | string | 是 | 图片 ID |
| `status` | enum | 是 | `pending`、`recognizing`、`needs_review`、`confirmed`、`failed` |
| `model_provider` | string | 否 | 模型供应商 |
| `model_name` | string | 否 | 模型名称 |
| `raw_ai_response` | string | 否 | 原始响应，可按隐私设置关闭保存 |
| `parsed_positions` | object[] | 否 | 识别后的持仓 |
| `warnings` | string[] | 否 | 识别警告 |
| `error_message` | string | 否 | 错误信息 |
| `created_at` | datetime | 是 | 创建时间 |
| `updated_at` | datetime | 是 | 更新时间 |

### 3.8 ETF 信号对象 `EtfDecisionSignal`

用于保存系统对某只 ETF 在某个交易日的判断。

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `signal_id` | string | 是 | 信号 ID |
| `etf_code` | string | 是 | ETF 代码 |
| `trade_date` | date | 是 | 交易日 |
| `right_score` | number | 是 | 右侧分 |
| `left_score` | number | 是 | 左侧分 |
| `fund_flow_score` | number | 是 | 资金分 |
| `volume_price_score` | number | 是 | 量价分 |
| `mainline_score` | number | 是 | 主线分 |
| `performance_score` | number | 是 | 业绩支撑分 |
| `risk_score` | number | 是 | 风险控制分 |
| `risk_flags` | string[] | 是 | 风险标签 |
| `action` | enum | 是 | 最终动作 |
| `action_priority` | number | 是 | 动作优先级 |
| `explanation` | string | 是 | 解释摘要 |
| `data_quality` | enum | 是 | `complete`、`partial`、`stale`、`insufficient` |
| `created_at` | datetime | 是 | 创建时间 |

### 3.9 自动分析任务 `AnalysisRun`

用于记录每一次定时分析。一次 `AnalysisRun` 会生成多只 ETF 的 `EtfDecisionSignal`，并更新今日驾驶舱、持仓监控和 ETF 选基榜。

每一次成功完成的 `AnalysisRun` 本身就是一条复盘快照，不需要用户再点击保存。

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `run_id` | string | 是 | 分析任务 ID |
| `trade_date` | date | 是 | 交易日 |
| `run_time` | datetime | 是 | 分析时间 |
| `run_type` | enum | 是 | `scheduled`、`manual_refresh`、`post_close`、`backfill` |
| `schedule_slot` | enum | 否 | `open_0935`、`am_1030`、`am_close_1130`、`pm_1330`、`pm_1430`、`close_1505` |
| `status` | enum | 是 | `pending`、`fetching`、`analyzing`、`completed`、`partial_failed`、`failed` |
| `data_sources` | string[] | 是 | 本次使用的数据源 |
| `fetched_etf_count` | number | 是 | 拉取到的 ETF 数 |
| `analyzed_etf_count` | number | 是 | 成功分析的 ETF 数 |
| `signal_count` | number | 是 | 生成信号数量 |
| `market_state` | enum | 否 | `attack`、`cautious`、`defense`、`unknown` |
| `mainline_themes` | string[] | 否 | 本次识别的主线主题 |
| `risk_etf_codes` | string[] | 否 | 本次识别的风险 ETF |
| `watch_etf_codes` | string[] | 否 | 本次重点观察 ETF |
| `data_quality` | enum | 是 | `complete`、`partial`、`stale`、`insufficient` |
| `review_verification_status` | enum | 是 | `pending_t1`、`pending_t3`、`pending_t5`、`completed`、`not_required` |
| `error_summary` | string | 否 | 异常摘要 |
| `created_at` | datetime | 是 | 创建时间 |
| `completed_at` | datetime | 否 | 完成时间 |

### 3.10 用户复盘备注 `ReviewNote`

用户复盘备注不保存系统快照，因为系统快照已经由 `AnalysisRun` 自动保存。它只记录用户对某一次分析结果的实际操作、备注和偏离原因。

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `note_id` | string | 是 | 备注 ID |
| `trade_date` | date | 是 | 交易日 |
| `run_id` | string | 是 | 关联的自动分析任务 ID |
| `user_actions` | object[] | 否 | 用户实际操作 |
| `user_note` | string | 否 | 用户备注 |
| `followed_system` | boolean | 否 | 是否跟随系统建议 |
| `deviation_reason` | enum | 否 | `manual_judgement`、`temporary_news`、`risk_preference`、`position_need`、`other` |
| `created_at` | datetime | 是 | 创建时间 |

## 4. 规则细则

### 4.1 资金持续性规则

先把排名转换成分数。

| 排名 | 排名分 |
|---:|---:|
| 1-5 | 100 |
| 6-10 | 80 |
| 11-20 | 60 |
| 21-30 | 40 |
| 31-50 | 20 |
| 50 以后或缺失 | 0 |

资金持续性：

```text
continuity_score =
rank_score_today * 0.30
+ rank_score_5d * 0.40
+ rank_score_10d * 0.30
```

标签：

| 条件 | 标签 | 说明 |
|---|---|---|
| 今日排名 <= 5 且 5 日排名 > 20 且 10 日排名 > 20 | `one_day_risk` | 一日游风险 |
| 今日排名 <= 10 且 5 日排名 <= 10 且 10 日排名 <= 20 | `mainline_continue` | 主线延续 |
| 今日排名 <= 10 且 5 日排名 <= 20 且 10 日排名 > 20 | `new_start` | 新启动 |
| 今日排名 > 20 且 5 日排名 <= 10 且 10 日排名 <= 10 | `high_level_diverge` | 高位分化 |
| 今日排名 > 30 且 5 日排名 > 30 且 10 日排名 > 30 | `ebb` | 退潮 |
| 数据不足 | `unknown` | 无法判断 |

### 4.2 右侧趋势评分细则

总分 100。

#### 资金关注，25 分

| 条件 | 分数 |
|---|---:|
| 资金持续性 `mainline_continue` | +15 |
| 资金持续性 `new_start` | +10 |
| 今日资金排名 <= 5 | +5 |
| 5 日资金排名 <= 10 | +3 |
| 10 日资金排名 <= 20 | +2 |

上限 25 分。

#### 量价齐升，30 分

| 条件 | 分数 |
|---|---:|
| ETF 涨幅 > 1.5% | +6 |
| 成交量比 20 日均量 > 1.3 | +7 |
| 成交额比 20 日均成交额 > 1.3 | +7 |
| 收盘价 > 20 日均线 | +5 |
| 20 日均线向上 | +5 |

上限 30 分。

#### 主线强度，20 分

| 条件 | 分数 |
|---|---:|
| 所属主题近 5 个交易日至少 3 天进入资金前 10 | +10 |
| 所属主题不触发一日游风险 | +5 |
| 所属主题属于当前轮动轴强势方向 | +5 |

上限 20 分。

#### 业绩支撑，15 分

| 条件 | 分数 |
|---|---:|
| 30 日内有 3 篇以上正向研报 | +5 |
| AI 摘要显示行业景气改善或业绩改善 | +5 |
| 有明确政策、价格、订单或产业催化 | +3 |
| 无明显负面研报风险 | +2 |

上限 15 分。

#### 风险控制，10 分

| 条件 | 分数 |
|---|---:|
| 未触发高位冲高回落 | +3 |
| 未触发资金连续流出 | +3 |
| 未触发仓位过重 | +2 |
| 未触发一日游风险 | +2 |

上限 10 分。

### 4.3 左侧潜伏评分细则

总分 100。

#### 业绩支撑，30 分

| 条件 | 分数 |
|---|---:|
| 30 日内有 3 篇以上正向研报 | +10 |
| 行业景气或业绩没有明显恶化 | +8 |
| 有政策或产业催化 | +6 |
| 研报风险可控 | +6 |

上限 30 分。

#### 低位位置，25 分

| 条件 | 分数 |
|---|---:|
| 250 日价格分位 <= 35 | +10 |
| 距 250 日高点回撤 >= 20% | +6 |
| 接近重要支撑位 | +5 |
| 价格不再创新低 | +4 |

上限 25 分。

#### 资金止跌回流，20 分

| 条件 | 分数 |
|---|---:|
| 资金流出速度放缓 | +6 |
| 今日资金排名 <= 20 | +5 |
| 5 日排名较前 5 日改善 | +5 |
| ETF 成交额温和放大 | +4 |

上限 20 分。

#### 研报/政策催化，15 分

| 条件 | 分数 |
|---|---:|
| 有明确政策催化 | +5 |
| 有产业链景气催化 | +5 |
| 有估值修复或困境反转逻辑 | +5 |

上限 15 分。

#### 左侧风控，10 分

| 条件 | 分数 |
|---|---:|
| 单 ETF 仓位 <= 5% | +4 |
| 有止损计划 | +3 |
| 未触发基本面恶化 | +3 |

上限 10 分。

### 4.4 风险否决细则

风险否决不是扣分，而是改变最终动作。

| 风险 | 条件 | 影响 | 展示文案 |
|---|---|---|---|
| 高位冲高回落 | `price_percentile_250d >= 80 && intraday_reversal_pct >= 2` | 禁止买入/加仓 | 高位冲高回落，不建议追买 |
| 一日游风险 | `rank_today <= 5 && rank_5d > 20 && rank_10d > 20` | 降级观察 | 今日资金强，但中期资金不强，疑似一日游 |
| 资金连续流出 | `sector_flow_3d < 0 && etf_flow_3d < 0` | 建议减仓 | 板块和 ETF 资金连续流出 |
| 仓位过重 | `single_etf_weight > 25` | 禁止加仓 | 单只 ETF 仓位过重 |
| 左侧重仓 | `strategy_type == left_side && single_etf_weight > 8` | 禁止加仓 | 左侧机会只能小仓试错 |
| 跌破止损 | `current_price <= stop_loss_price` 或 `profit_loss_pct <= -stop_loss_pct` | 止损提醒 | 已触发用户设置的止损条件 |
| 数据过期 | `data_quality == stale` | 禁止强买入 | 数据已过期，只能观察 |
| AI 未确认 | `source == ai_screenshot && confirmed_by_user == false` | 禁止入库/禁止参与计算 | AI 识别结果未确认 |

## 5. 动作优先级

### 5.1 动作枚举

| 动作 | 枚举 | 含义 |
|---|---|---|
| 清仓避险 | `clear_position` | 强风险触发，需要退出或强提醒 |
| 止损 | `stop_loss` | 达到用户止损条件 |
| 减仓 | `reduce_position` | 风险升高或仓位过重 |
| 禁止加仓 | `ban_add` | 可以持有，但不能继续买 |
| 持有 | `hold` | 持仓继续观察 |
| 回踩加仓 | `pullback_add` | 右侧趋势中回踩不破 |
| 右侧买入 | `right_side_buy` | 趋势确认且无风险 |
| 左侧小仓试仓 | `left_side_trial` | 左侧分高但趋势未确认 |
| 左侧观察 | `left_side_watch` | 有潜伏逻辑但未满足试仓 |
| 观察 | `watch` | 没有明确动作 |
| 不参与 | `avoid` | 分数低或数据不足 |

### 5.2 优先级顺序

数字越小，优先级越高。

| 优先级 | 动作 | 触发逻辑 |
|---:|---|---|
| 1 | `clear_position` | 强风险 + 主线退潮 + 资金连续流出 |
| 2 | `stop_loss` | 触发用户止损条件 |
| 3 | `reduce_position` | 资金连续流出、仓位过重、高位分化 |
| 4 | `ban_add` | 仓位过重、高位冲高回落、左侧仓位过高 |
| 5 | `hold` | 已持有且趋势未破坏 |
| 6 | `pullback_add` | 右侧分 >= 70 且回踩不破 |
| 7 | `right_side_buy` | 未持有，右侧分 >= 80，无风险否决 |
| 8 | `left_side_trial` | 左侧分 >= 70，仓位 <= 5%，无强风险 |
| 9 | `left_side_watch` | 左侧分 50-69 |
| 10 | `watch` | 分数中性或证据不足 |
| 11 | `avoid` | 分数低或数据严重不足 |

### 5.3 动作合成规则

当多个动作同时触发时：

1. 先看风险否决。
2. 再看用户是否已持有。
3. 再看仓位是否超限。
4. 再比较右侧分和左侧分。
5. 最后生成动作和解释。

伪代码：

```text
if unconfirmed_ai_data:
  action = avoid
elif stop_loss_triggered:
  action = stop_loss
elif strong_risk_exit:
  action = clear_position
elif reduce_risk_triggered:
  action = reduce_position
elif ban_add_triggered and holding_exists:
  action = hold
elif ban_add_triggered and not holding_exists:
  action = watch
elif holding_exists and right_score >= 70:
  action = hold
elif holding_exists and right_score < 50 and left_score < 50:
  action = reduce_position
elif not holding_exists and right_score >= 80:
  action = right_side_buy
elif pullback_not_broken and right_score >= 70:
  action = pullback_add
elif left_score >= 70 and single_etf_weight <= 5:
  action = left_side_trial
elif left_score >= 50:
  action = left_side_watch
else:
  action = watch
```

## 5.4 自动复盘快照逻辑

系统不再提供“保存今日复盘”按钮。每一次数据拉取和规则分析完成后，都会自动保存一条 `AnalysisRun`，这条记录就是复盘快照。

自动保存流程：

1. 调度任务开始，创建 `AnalysisRun`，状态为 `pending`。
2. 拉取 AkShare 或其他数据源，状态更新为 `fetching`。
3. 标准化行情、板块资金、研报和持仓数据。
4. 运行右侧模型、左侧模型、风险否决和动作合成。
5. 写入 `EtfDecisionSignal`。
6. 回填 `AnalysisRun` 的市场状态、主线主题、风险 ETF、关注 ETF、数据质量。
7. 将 `AnalysisRun.status` 更新为 `completed` 或 `partial_failed`。
8. 该 `AnalysisRun` 自动出现在复盘记录页。
9. 系统后续按 T+1、T+3、T+5 对这条 `AnalysisRun` 进行验证。

用户可以做的事：

- 查看某个时间点的自动分析快照。
- 给某个 `AnalysisRun` 添加 `ReviewNote`。
- 记录实际买入、加仓、减仓、清仓或未操作。
- 标记是否跟随系统建议。
- 查看后续验证结果。

禁止行为：

- 用户备注不能覆盖原始 `AnalysisRun`。
- 用户备注不能改变当时生成的 `EtfDecisionSignal`。
- 失败的 `AnalysisRun` 可以展示为异常记录，但不能生成强买入/加仓建议。

## 6. 对象模型

### 6.1 本地表设计

纯前端 MVP 使用 IndexedDB，建议表：

| 表名 | 主键 | 用途 |
|---|---|---|
| `etf_master` | `etf_code` | ETF 基础信息 |
| `theme_mappings` | `mapping_id` | ETF 主题映射 |
| `holdings` | `holding_id` | 用户持仓 |
| `quote_snapshots` | `etf_code + trade_date` | ETF 行情快照 |
| `sector_flows` | `sector_id + trade_date` | 板块资金快照 |
| `research_reports` | `report_id` | 研报摘要 |
| `decision_signals` | `signal_id` | ETF 决策信号 |
| `analysis_runs` | `run_id` | 定时分析任务 |
| `review_notes` | `note_id` | 用户对自动分析快照的备注和实际操作 |
| `screenshot_jobs` | `job_id` | 截图识别任务 |
| `ai_configs` | `provider` | AI 配置 |
| `app_events` | `event_id` | 用户操作和异常事件 |

### 6.2 TypeScript 类型草案

```ts
export type TradeAction =
  | "clear_position"
  | "stop_loss"
  | "reduce_position"
  | "ban_add"
  | "hold"
  | "pullback_add"
  | "right_side_buy"
  | "left_side_trial"
  | "left_side_watch"
  | "watch"
  | "avoid";

export type DataQuality =
  | "complete"
  | "partial"
  | "stale"
  | "insufficient";

export interface Holding {
  holdingId: string;
  etfCode: string;
  etfName: string;
  costPrice: number;
  shares: number;
  buyDate?: string;
  targetWeight?: number;
  stopLossPrice?: number;
  stopLossPct?: number;
  strategyType?: "right_side" | "left_side" | "unknown";
  source: "manual" | "ai_screenshot" | "csv_import";
  confirmedByUser: boolean;
  createdAt: string;
  updatedAt: string;
}

export interface EtfDecisionSignal {
  signalId: string;
  etfCode: string;
  tradeDate: string;
  rightScore: number;
  leftScore: number;
  fundFlowScore: number;
  volumePriceScore: number;
  mainlineScore: number;
  performanceScore: number;
  riskScore: number;
  riskFlags: string[];
  action: TradeAction;
  actionPriority: number;
  explanation: string;
  dataQuality: DataQuality;
  createdAt: string;
}
```

## 7. 异常状态

### 7.1 数据异常

| 异常 | 判断条件 | 页面状态 | 规则降级 |
|---|---|---|---|
| 行情缺失 | 没有当前价 | 显示“行情缺失” | 不计算盈亏，不输出买入/加仓 |
| 行情过期 | 更新时间超过阈值 | 显示“数据过期” | 只允许观察/持有 |
| 板块资金缺失 | 无 5 日或 10 日资金 | 显示“资金持续性不足” | 禁止主线确认 |
| 研报缺失 | 没有研报数据 | 显示“暂无研报证据” | 业绩支撑不加分，但不自动扣分 |
| ETF 映射缺失 | ETF 无主题映射 | 显示“待配置主题” | 不参与选基榜，只能管理持仓 |
| 成本价缺失 | 持仓无成本价 | 显示“请补成本价” | 不计算盈亏和止损 |

### 7.2 调度异常

| 异常 | 判断条件 | 页面状态 | 处理方式 |
|---|---|---|---|
| 定时任务未运行 | 超过计划时间仍无 `AnalysisRun` | 显示“本时段未分析” | 允许手动刷新 |
| 数据拉取失败 | `AnalysisRun.status == failed` 且失败在 fetching | 显示“数据拉取失败” | 保留上一轮信号，标记过期 |
| 部分数据失败 | `AnalysisRun.status == partial_failed` | 显示“部分数据缺失” | 对缺失 ETF/板块降级为观察 |
| 分析失败 | 拉取成功但规则计算失败 | 显示“分析失败” | 记录错误，允许重试 |
| 收盘快照缺失 | 15:05 后没有 `post_close` run | 显示“收盘复盘基准缺失” | 允许选择最近一轮快照作为复盘 |
| 前端定时中断 | 页面关闭或浏览器休眠 | 显示“本地刷新已暂停” | 提示使用本地任务服务或手动刷新 |

### 7.3 AI 异常

| 异常 | 判断条件 | 页面状态 | 处理方式 |
|---|---|---|---|
| API Key 未配置 | 没有可用 Key | 提示配置 AI | 禁用截图识别和 AI 摘要 |
| 模型不支持图片 | 视觉模型测试失败 | 提示更换模型 | 禁用截图识别 |
| JSON 解析失败 | AI 输出不是合法 JSON | 展示原始文本 | 允许用户手动录入 |
| 识别置信度低 | `confidence < 0.7` | 标黄并要求确认 | 不允许直接保存 |
| 字段冲突 | 成本价/市值/份额计算不一致 | 标红 | 要求用户修正 |
| 请求失败 | 网络或模型错误 | 显示失败原因 | 支持重试 |

### 7.4 规则异常

| 异常 | 判断条件 | 页面状态 | 处理方式 |
|---|---|---|---|
| 规则冲突 | 同时触发买入和减仓 | 显示最终动作和被覆盖动作 | 按动作优先级处理 |
| 分数缺项 | 某因子数据不足 | 显示部分评分 | 分数标记为 `partial` |
| 风险优先 | 高分但触发风险否决 | 显示“高分被风险否决” | 执行风险动作 |
| 左右侧冲突 | 右侧分高、左侧分也高 | 以右侧路径为主 | 左侧作为辅助说明 |
| 左侧仓位过高 | 左侧信号但仓位超限 | 禁止加仓 | 展示左侧仓位规则 |

### 7.5 用户操作异常

| 异常 | 判断条件 | 页面状态 | 处理方式 |
|---|---|---|---|
| 重复持仓 | 同账户同 ETF 已存在 | 提示合并或新增批次 | 用户选择 |
| 成本价异常 | 成本价 <= 0 | 输入错误 | 禁止保存 |
| 份额异常 | 份额 <= 0 | 输入错误 | 禁止保存 |
| 买入日期晚于今天 | 日期非法 | 输入错误 | 禁止保存 |
| 仓位超过 100% | 总仓位非法 | 红色提示 | 禁止保存目标仓位 |

## 8. 页面状态枚举

### 8.1 持仓卡片状态

| 状态 | 展示 |
|---|---|
| `normal` | 正常展示 |
| `need_review` | 识别结果待确认 |
| `data_missing` | 关键数据缺失 |
| `risk_alert` | 触发风险 |
| `action_required` | 需要用户处理 |
| `stale` | 数据过期 |

### 8.2 ETF 信号状态

| 状态 | 展示 |
|---|---|
| `right_side_candidate` | 右侧候选 |
| `left_side_candidate` | 左侧候选 |
| `watch_only` | 只观察 |
| `risk_vetoed` | 被风险否决 |
| `insufficient_data` | 数据不足 |

### 8.3 截图识别状态

| 状态 | 展示 |
|---|---|
| `idle` | 等待上传 |
| `uploading` | 上传中 |
| `recognizing` | AI 识别中 |
| `needs_review` | 待用户确认 |
| `confirmed` | 已确认 |
| `failed` | 识别失败 |

## 9. 验收补充

### 9.1 数据规格验收

- 所有金额以元存储。
- 所有百分比以百分点存储。
- 所有交易日使用 `YYYY-MM-DD`。
- 所有 AI 数据必须带 `source`、`confidence`、`confirmed_by_user`。
- 未确认 AI 截图结果不得进入持仓计算。

### 9.2 规则验收

- 右侧分、左侧分可拆解到因子。
- 每个因子可展示具体加分项。
- 风险否决优先级高于评分。
- 数据过期时不能输出强买入。
- 左侧信号不能输出重仓加仓。

### 9.3 动作验收

- 多个动作同时触发时，必须按优先级输出最终动作。
- 被覆盖的动作需要在详情里展示。
- 持仓和未持仓的动作逻辑要区分。
- 风险动作必须展示明确原因。

### 9.4 异常验收

- 行情缺失时不能计算盈亏。
- 主题映射缺失时不能进入选基榜。
- AI JSON 解析失败时不能静默失败。
- 规则冲突时不能输出两个相互矛盾的主动作。
- 所有异常都要能恢复：重试、手动修改、重新导入或跳过。

## 10. 开发优先级

P0：

- `Holding`
- `EtfThemeMapping`
- `EtfQuoteSnapshot`
- `SectorFlowSnapshot`
- `EtfDecisionSignal`
- 右侧评分。
- 左侧评分。
- 风险否决。
- 动作优先级。
- 截图识别任务和确认状态。

P1：

- `ResearchReport`
- AI 摘要。
- AI 主题归类。
- 复盘快照。
- 规则可视化编辑。

P2：

- 多账户。
- 后端同步。
- 自动数据采集。
- 回测。
- 提醒。
