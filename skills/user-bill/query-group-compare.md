# query_group_compare：同窗比较与排名

先确认用户要分组：有限A/B各多少、哪个更多、哪张卡最多、哪个月/周/天最多均用本工具。只有明确要逐月数值对照时才用trend交付各月。多个筛选词的"总花费"不分组，走列表；开放占比走composition；时间先后数值走trend。

顶层只接受 `time_range`、`filter`、`group_by`、`metrics`、`sort`、`top_n`、`use_net_model`。仅明确问扣退款后的排名/对比时传 `use_net_model:true`，读 `groups` 的净额；普通查询省略。分组是对象数组；时间维 `time_dim` 放在数组元素里，不放顶层。

先等同窗 `load_meta` 成功、读本文件，再查询。后续规则与示例已足够普通比较，不为标签、分类或卡尾再读补充文件。双条件还是同一filter，不要分别查完手算。

## Schema

```json
{
  "type": "function",
  "function": {
    "description": "在同一时间窗内按 1~2 个维度分组做排名/对比，返回柱状卡；维度选择与用法详见 SKILL.md。",
    "name": "query_group_compare",
    "parameters": {
  "type": "object",
  "properties": {
    "time_range": {
      "description": "时间窗（必填，RFC3339 含端点、缺省东八区；口径详见 SKILL.md）",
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
    "group_by": {
      "description": "分组维度 1~2 个，第一个是主维(排名/横轴)，第二个是内层维(系列/同列多柱)；每元素只设 group_dim/subset_dim/time_dim 之一、time_dim 至多 1 个。内层维(第二个)仅允许有界维度 GD_DIRECTION/GD_DAY_TYPE/GD_WEEKDAY/SD_CATEGORY，高基数维度请拆成多次请求（详见 SKILL.md）",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "group_dim": {
            "description": "单值维（详见 SKILL.md）",
            "type": "string",
            "enum": ["GD_COUNTERPARTY", "GD_PAYMENT_METHOD", "GD_DIRECTION", "GD_CARD_TAIL", "GD_DAY_TYPE", "GD_WEEKDAY"]
          },
          "subset_dim": {
            "description": "子集维（需对应筛选非空；详见 SKILL.md）",
            "type": "string",
            "enum": ["SD_CATEGORY", "SD_TAG"]
          },
          "time_dim": {
            "description": "时间桶维（详见 SKILL.md）",
            "type": "string",
            "enum": ["TB_MONTH", "TB_WEEK", "TB_DAY"]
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
    "sort": {
      "description": "对分组聚合值(金额/笔数)排序；仅作用于第一个(主)维，并据此挑 top_n 与展示——所有维度(含 time_dim/GD_WEEKDAY/GD_DAY_TYPE)一律按此 sort 排序、不强制自然序（要按时间先后看走势请用 query_trend；详见 SKILL.md）",
      "type": "string",
      "enum": ["SO_DEFAULT", "SO_AMOUNT_DESC", "SO_AMOUNT_ASC", "SO_COUNT_DESC", "SO_COUNT_ASC"]
    },
    "top_n": {
      "description": "取按 sort 排序后的前 N 个主维(第一个)分组；语义：最多/最常/哪个X最→1，前N/最多的N个→N，无明确数量的对比或分布(周末vs工作日、各多少、多分类排序)→不传(0/不填=不限)。只截断主维，内层维不截断",
      "type": "integer"
    },
    "use_net_model": {
      "description": "true 按净额分组和统计；省略按毛额",
      "type": "boolean"
    }
  },
  "required": ["time_range", "filter", "group_by", "metrics"]
    }
  }
}
```

## 分组与排序

必填 `time_range`、`filter`、`group_by`、`metrics`。`group_by` 是1–2个对象的数组，每个对象仅在下列三种键中选一种。

| 维度键 | 可用值 | 使用条件 |
| --- | --- | --- |
| group_dim | GD_COUNTERPARTY / GD_PAYMENT_METHOD / GD_DIRECTION / GD_CARD_TAIL / GD_DAY_TYPE / GD_WEEKDAY | 全部可作主维；普通分组不要求预先逐值筛选 |
| subset_dim | SD_CATEGORY / SD_TAG | 必须在filter给全category_ids或tag_keywords子集 |
| time_dim | TB_MONTH / TB_WEEK / TB_DAY | 只能作主维；用于月/周/日排名或时段内有界组比较 |

次维白名单只有 `GD_DIRECTION/GD_DAY_TYPE/GD_WEEKDAY/SD_CATEGORY`。即使只有两家商户，对手方维仍不能作次维；支付方式、尾号、标签、时间维都不能作次维。`top_n` 和 `sort` 作用在主维，不能拿一个top1当成"每月各自赢家"。

"今年红包、转账每月各多少"和"哪个月最多，其他月份分别多少"要逐月数值，用 `query_trend`。"近半年每月工作日和周末花钱对比"明确比较月内两组，用时间主维+日类型次维；若问二者的逐月走势则用趋势。不要把所有"每月A/B"机械归为同一工具。

纯问"哪个月/周/天最多"用对应 `TB_MONTH/TB_WEEK/TB_DAY` + 按指标降序 + `top_n:1`，照实给赢家、数值和实际返回的卡，不自动追列表。明确要胜出桶明细才加 `query_list`：保留原筛选，窗口取胜出桶与原窗的交集，窗口变了先取新meta，不扩查整个原窗。

| 诉求 | metrics | sort/top_n |
| --- | --- | --- |
| 金额最多/最少 | MT_SUM | AMOUNT_DESC/ASC，单赢家top1 |
| 最常/次数最多 | MT_COUNT | COUNT_DESC，按要求截主维 |
| 各组平均每笔 | MT_AVG | AMOUNT_DESC，不加SUM/COUNT，不截断 |
| 各商户单笔最大/最小 | MT_MAX/MT_MIN | AMOUNT_DESC，展示各组，不截断 |
| 哪个商户的最小一笔最低 | MT_MIN | 沿用原版AMOUNT_DESC + top1，不将组内MIN擅改为金额升序 |
| 有限A/B各多少 | 按所问，默认MT_SUM | AMOUNT_DESC，未要求名次不截断 |

表中排序名实际带 `SO_` 前缀。组间金额排序与组内极值不是同一指标；按原版接口约定请求，不自行声称截出的组就是所有商户单笔值的全局排序，结论只限返回数据可支持的范围。未问次数只金额、问均值只AVG；同时点名金额和次数才两个度量。"哪张卡用得最多"默认金额，"最常用"才次数。同笔可落多个标签桶，不把它们的和当总额；回复说明重叠可能。

`filter`遵循主文件逐语义词落位。标签/具名对方不能无故叠10075；泛"哪些商户/商家"才限定10075。真实支付方式和卡尾以同窗meta为依据，筛选指定尾号必须真实存在；开放尾号排名只筛BANKCARD，不枚举所有尾号。

## 回包

- `groups[]`：`key`、`total_amount`、`total_count`、`avg_amount`、`max_amount`、`min_amount`。
- 双维时 `groups[].sub_groups[]` 结构同上。
- `stat`：总体统计。
- 服务可能返回多张 ``，多 `metrics` 时通常每个 metric 一张卡。已有卡必须逐字输出、文字逐张穿插；服务未返回卡时不生成卡。不能以纯文字排名替代已返回的柱图标记。

## 示例

- "我最常给谁转钱"（按次数排名）：

```json
{"time_range":{"start_time":"<近一月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE","category_ids":[10072]},"group_by":[{"group_dim":"GD_COUNTERPARTY"}],"metrics":["MT_COUNT"],"sort":"SO_COUNT_DESC","top_n":1}
```

- "我转出去金额最多的5个人"（明确支出，按金额排名）：

```json
{"time_range":{"start_time":"<近一月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE","category_ids":[10072]},"group_by":[{"group_dim":"GD_COUNTERPARTY"}],"metrics":["MT_SUM"],"sort":"SO_AMOUNT_DESC","top_n":5}
```

- "我哪个商户花得最多"：

```json
{"time_range":{"start_time":"<近一月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE","category_ids":[10075]},"group_by":[{"group_dim":"GD_COUNTERPARTY"}],"metrics":["MT_SUM"],"sort":"SO_AMOUNT_DESC","top_n":1}
```

- "我哪张卡用得最多 / 银行卡支出主要是哪张卡"：

```json
{"time_range":{"start_time":"<近一月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE","payment_method_keys":["BANKCARD"]},"group_by":[{"group_dim":"GD_CARD_TAIL"}],"metrics":["MT_SUM"],"sort":"SO_AMOUNT_DESC","top_n":1}
```

- "5 月份收入和支出哪个更多"：

```json
{"time_range":{"start_time":"<5月起>","end_time":"<5月止>"},"filter":{"fee_direction":"FD_ALL"},"group_by":[{"group_dim":"GD_DIRECTION"}],"metrics":["MT_SUM"],"sort":"SO_AMOUNT_DESC"}
```

若问"收入和支出各多少/分别多少/构成"，用 `query_composition`；只有明确问"哪个更多/谁高"才用本工具。

- "我周末花得多还是工作日"：

```json
{"time_range":{"start_time":"<近一月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE"},"group_by":[{"group_dim":"GD_DAY_TYPE"}],"metrics":["MT_SUM"],"sort":"SO_AMOUNT_DESC"}
```

- "周末和工作日平均每笔各多少 / 各支付方式平均每笔多少"：只把 `group_dim` 分别换成 `GD_DAY_TYPE` / `GD_PAYMENT_METHOD`，均使用 `metrics:["MT_AVG"] + sort:"SO_AMOUNT_DESC"`，不追加 `MT_SUM/MT_COUNT`，不传 `top_n`。

- "周几花最多"：

```json
{"time_range":{"start_time":"<近一月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE"},"group_by":[{"group_dim":"GD_WEEKDAY"}],"metrics":["MT_SUM"],"sort":"SO_AMOUNT_DESC","top_n":1}
```

- "外卖里美团和饿了么各花多少"：

```json
{"time_range":{"start_time":"<近一月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE","counterparty_keywords":["美团","饿了么"],"tag_keywords":["外卖"]},"group_by":[{"group_dim":"GD_COUNTERPARTY"}],"metrics":["MT_SUM"],"sort":"SO_AMOUNT_DESC"}
```

- "最近半年哪个月花得最多"：

```json
{"time_range":{"start_time":"<近6月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE"},"group_by":[{"time_dim":"TB_MONTH"}],"metrics":["MT_SUM"],"sort":"SO_AMOUNT_DESC","top_n":1}
```

明确要逐月金额对照时才改用 `query_trend`，不另查一次相同窗口的Top1。

主维按 `sort` 排名展示，不按自然时间顺序。要按时间顺序看变化，改用 `query_trend`。

- "近半年每月工作日和周末花钱对比"：

```json
{"time_range":{"start_time":"<近6月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE"},"group_by":[{"time_dim":"TB_MONTH"},{"group_dim":"GD_DAY_TYPE"}],"metrics":["MT_SUM"],"sort":"SO_AMOUNT_DESC"}
```

- "红包和转账各多少"（未给时间，按近1个月；"各多少"决定分组，不决定查询今年）：

```json
{"time_range":{"start_time":"<近一月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_ALL","category_ids":[10071,10072]},"group_by":[{"subset_dim":"SD_CATEGORY"},{"group_dim":"GD_DIRECTION"}],"metrics":["MT_SUM"],"sort":"SO_AMOUNT_DESC"}
```

若明确问"今年红包和转账各多少"，才把窗口换成今年至今，其余参数保持本例口径。

用户未明确收支方向时：若所选分类全是红包、转账、群收款、二维码等可收可支类，补 `GD_DIRECTION`；若同时包含商户消费、退款等天然支出类，为保证各分类口径可比，统一 `fee_direction:"FD_EXPENSE"`，只按 `SD_CATEGORY` 比较，不加方向维；若已有第二维无法再分方向，也默认支出。

## 需要拆请求

"近半年每月在谁身上花得最多"：不能把 `GD_COUNTERPARTY` 放第二维，也不能逐月大量补查。本轮只用 `query_trend` 看每月整体趋势，明确它不包含逐月赢家；用户后续点名某个月，才查该月构成/排名。此计划已确定，无需为确认步骤再读特殊流程。若仍有无法组合的高基数请求，再读特殊参考，不绕过schema限制。