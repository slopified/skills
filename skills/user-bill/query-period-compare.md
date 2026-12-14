# query_period_compare：两个时间窗的对照

比较今年/去年、本月/上月或两段指定日期；同窗商家、方式、工作日周末对比用group_compare，不要混淆。

顶层必填 `target_time_range`、`base_time_range`、`filter`、`metrics`。仅明确问两期净额对比时，另传可选 `use_net_model:true`，以 `compare` 给的两期净额和增幅为准。没有 `time_range`、`group_by`、`sort`、`top_n`。较近时间放target，较早放base；两个窗口各不超过一年、各自先load_meta，参考只读一次。两份特征成功后才调期间工具。

## 调用前逐窗核对

将target窗口完整复制为第一个load_meta的time_range，将base窗口完整复制为第二个load_meta的time_range。必须实际拿到这两个不同窗口的特征，不能用两窗并集、最近一年或只本期的一份特征代替。若本期已成功，只补基期，不重发已成功的本期。两窗特征返回后再发一次period，不和首次meta放同批。

例如"今年比去年同期"：第一个meta是今年1月1日到今天，第二个meta是去年1月1日到去年同日。将完全相同的两份起止分别放入target和base；不在拼业务参数时另算一套日期。

## 两端一起确定

- 同期：本期起止分别平移；今年同期比较为今年1月1日至今天，对去年1月1日至去年今日，不补去年全年。
- 没说同期：上月、去年分别为完整自然月/年。比较两月先定位年份，较近的月放target。
- 用户明确的两个区间保留各自长短，不擅自补齐；一窗超过一年不发送，改为合法分窗展示或请用户选范围，不手算跨窗增长。
- 相同filter同时用于两窗；渠道key按真实特征，不替换缺失渠道。派生日期筛选如周末仍放filter，不改窄到某一个周末。

## 指标与方向

只传所问的MT_SUM/COUNT/AVG/MAX/MIN；没有明确指标默认SUM，同时问金额和次数才两项。用户明示收入/支出先尊重；可收可支总量没说方向时默认支出并告知口径，不报混合增长。中性分类没有明示方向沿用省略规则，不补FD_NEUTRAL，也不把还款/充值金额自动改成支出。

本文件已给完整普通同期口径；不要为"今年比去年同期"再读一圈其他参考。复杂节日或无法定位年份的日期才先读时间参考，确定后继续业务。

## 与其他查询任务组合

`query_period_compare` 只回答两段时间的整体指标对照。用户在同一句里还明确要求明细、构成、分组排名或时间走势时，期间对比不能代替第二项任务：先完成期间对比，再按第二项任务加载对应 `query-*.md` 并继续调用。

- "本月和上月支出对比，再看本月明细" → `query_period_compare` 后对本月调用 `query_list`。
- "今年和去年同期对比，再看今年支付方式构成" → 期间工具后对今年窗口调用 `query_composition`。
- "本月和上月对比，再看本月工作日和周末哪个多" → 期间工具后对本月调用 `query_group_compare`。
- "今年和去年同期对比，再看今年逐月走势" → 期间工具后对今年窗口调用 `query_trend`。

如果用户明确要求两段时间各自的明细、构成或走势，则两段分别调用对应工具；只要求较近一段时不要擅自查询基期详情。两窗已有成功 `load_meta` 可复用，同一窗口不重复加载；新增工具参考仍须读取。每一步结果和卡片分别忠实展示，不从期间增量反推明细，也不把不同卡片的数字手算成新结论。

## Schema

```json
{
  "type": "function",
  "function": {
    "description": "对两段时间窗（本期 vs 基期）做对位整体统计，返回两期数字+增长额/率+双柱对比卡；用法详见 SKILL.md。",
    "name": "query_period_compare",
    "parameters": {
  "type": "object",
  "properties": {
    "target_time_range": {
      "description": "本期时间窗（必填）",
      "type": "object",
      "properties": {
        "start_time": {
          "description": "起始时间(含)，RFC3339，日期必须取自本轮计算",
          "type": "string"
        },
        "end_time": {
          "description": "结束时间(含)，RFC3339，日期必须取自本轮计算",
          "type": "string"
        }
      },
      "required": ["start_time", "end_time"]
    },
    "base_time_range": {
      "description": "基期时间窗（必填；增长额/率为本期相对基期）",
      "type": "object",
      "properties": {
        "start_time": {
          "description": "起始时间(含)，RFC3339，日期必须取自本轮计算",
          "type": "string"
        },
        "end_time": {
          "description": "结束时间(含)，RFC3339，日期必须取自本轮计算",
          "type": "string"
        }
      },
      "required": ["start_time", "end_time"]
    },
    "filter": {
      "description": "离散筛选条件（不含时间；各字段规则/示例详见 SKILL.md）",
      "type": "object",
      "properties": {
        "fee_direction": {
          "description": "收支方向（详见 SKILL.md）",
          "type": "string",
          "enum": ["FD_ALL", "FD_INCOME", "FD_EXPENSE", "FD_NEUTRAL"]
        },
        "category_ids": {
          "description": "分类id列表（命中其一；名称→ID 见 SKILL.md 分类规则表）",
          "type": "array",
          "items": { "type": "integer" }
        },
        "tag_keywords": {
          "description": "标签关键词（子串匹配、命中其一；用法见 SKILL.md）",
          "type": "array",
          "items": { "type": "string" }
        },
        "payment_method_keys": {
          "description": "支付方式key（命中其一；取值与通配/组合支付规则见 SKILL.md 支付方式规则）",
          "type": "array",
          "items": { "type": "string" }
        },
        "card_tails": {
          "description": "银行卡尾号（命中其一）",
          "type": "array",
          "items": { "type": "string" }
        },
        "counterparty_keywords": {
          "description": "对手方关键词（子串匹配、命中其一）",
          "type": "array",
          "items": { "type": "string" }
        },
        "note_keywords": {
          "description": "备注关键词（子串匹配付款/收款备注、命中其一）",
          "type": "array",
          "items": { "type": "string" }
        },
        "min_amount": {
          "description": "金额下界（元，含），如 \"30\"、\"100.50\"",
          "type": "string"
        },
        "max_amount": {
          "description": "金额上界（元，含），如 \"80\"、\"500\"",
          "type": "string"
        },
        "day_types": {
          "description": "日期类型（派生、命中其一、空=不限；详见 SKILL.md）",
          "type": "array",
          "items": {
            "type": "string",
            "enum": ["DAYT_WEEKDAY", "DAYT_WEEKEND"]
          }
        },
        "days_of_month": {
          "description": "月内号数 1~31（命中其一、仅筛选）",
          "type": "array",
          "items": { "type": "integer" }
        },
        "weekdays": {
          "description": "星期几（命中其一、空=不限；与 day_types 正交，详见 SKILL.md）",
          "type": "array",
          "items": {
            "type": "string",
            "enum": ["WD_MON", "WD_TUE", "WD_WED", "WD_THU", "WD_FRI", "WD_SAT", "WD_SUN"]
          }
        },
        "time_of_day_ranges": {
          "description": "一天内时段（可多段、命中其一、空=不限；每段 {start,end} 为 24h 制 HH:MM 含端点；start>end 表示跨午夜，如 23:00~06:00；详见 SKILL.md）",
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "start": { "type": "string" },
              "end": { "type": "string" }
            },
            "required": ["start", "end"]
          }
        }
      }
    },
    "metrics": {
      "description": "统计度量，可多选；按用户诉求选，未点明只出 [MT_SUM]，点名笔数/次数加 MT_COUNT、平均加 MT_AVG、最大加 MT_MAX、最小加 MT_MIN（详见 SKILL.md）",
      "type": "array",
      "items": {
        "type": "string",
        "enum": ["MT_SUM", "MT_COUNT", "MT_AVG", "MT_MAX", "MT_MIN"]
      }
    },
    "use_net_model": {
      "description": "true 时两期均按净额比较；省略按毛额",
      "type": "boolean"
    }
  },
  "required": ["target_time_range", "base_time_range", "filter", "metrics"]
    }
  }
}
```

必填：`target_time_range`、`base_time_range`、`filter`、`metrics`。

`metrics` 可取：`MT_SUM`、`MT_COUNT`、`MT_AVG`、`MT_MAX`、`MT_MIN`。

## 回包

`compare` 包含：

- `target`：本期 `StatView`。
- `base`：基期 `StatView`。
- `delta_amount`：本期相对基期的金额增长额。
- `amount_growth_rate`：本期相对基期的金额增长率。
- `delta_count`：本期相对基期的笔数增长。
- `count_growth_rate`：本期相对基期的笔数增长率。

基期为 0 时增长率为空串，回复要说"基期没有记录，无法计算增长率"，不要编造百分比。返回的 `` 必须原样展示，不只写本期/基期数字；没有返回卡片时不能自己生成卡片。

## 示例

- "今年和去年同期比花得多还是少"：

```json
{"target_time_range":{"start_time":"<今年1月1日>","end_time":"<今天>"},"base_time_range":{"start_time":"<去年1月1日>","end_time":"<去年同日>"},"filter":{"fee_direction":"FD_EXPENSE"},"metrics":["MT_SUM"]}
```

- "今年 5 月和去年 5 月比"：

```json
{"target_time_range":{"start_time":"<今年5月起>","end_time":"<今年5月止>"},"base_time_range":{"start_time":"<去年5月起>","end_time":"<去年5月止>"},"filter":{"fee_direction":"FD_EXPENSE"},"metrics":["MT_SUM"]}
```

- "今年周末比去年同期周末花得多吗"：

```json
{"target_time_range":{"start_time":"<今年起>","end_time":"<今止>"},"base_time_range":{"start_time":"<去年同期起>","end_time":"<去年同期止>"},"filter":{"fee_direction":"FD_EXPENSE","day_types":["DAYT_WEEKEND"]},"metrics":["MT_SUM"]}
```

- "这个月外卖比上个月多还是少"：

```json
{"target_time_range":{"start_time":"<本月起>","end_time":"<今止>"},"base_time_range":{"start_time":"<上月起>","end_time":"<上月止>"},"filter":{"fee_direction":"FD_EXPENSE","tag_keywords":["外卖"]},"metrics":["MT_SUM"]}
```

- "本周比上周支出多了多少"：

```json
{"target_time_range":{"start_time":"<本周一>","end_time":"<今止>"},"base_time_range":{"start_time":"<上周一>","end_time":"<上周日>"},"filter":{"fee_direction":"FD_EXPENSE"},"metrics":["MT_SUM"]}
```

- "3 月和 5 月哪个月花得多"：

```json
{"target_time_range":{"start_time":"<5月起>","end_time":"<5月止>"},"base_time_range":{"start_time":"<3月起>","end_time":"<3月止>"},"filter":{"fee_direction":"FD_EXPENSE"},"metrics":["MT_SUM"]}
```

回复时明确哪段是 5 月、哪段是 3 月，不要机械说"本期/基期"。