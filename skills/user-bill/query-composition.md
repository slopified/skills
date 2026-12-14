# query_composition 工具参考

`query_composition` 用于开放分布和占比构成，返回饼图。`group_by` 是单个 `GD_*` 字符串，不是数组也不是对象。分类/标签不能作为分组维，但可以放进 `filter` 后再看对手方等单值维度的构成。

"外卖都花在哪些对方"用 `filter.tag_keywords:["外卖"]` 和 `group_by:"GD_COUNTERPARTY"`，不加10075。"都通过哪些方式"按 `GD_PAYMENT_METHOD`；不是问哪个最多，不改排名。本参考和同窗 `load_meta` 已返回即可查询，不为普通筛选再读其他参考。

顶层只接受 `time_range`、`filter`、`group_by`、`metrics`、`use_net_model`。明确问扣退款后的构成才传 `use_net_model:true`，金额和占比直接读 `groups`，普通构成省略。**没有 `sort`、没有 `top_n`**：要排名取 TopN 请改用 `query_group_compare`。

## Schema

```json
{
  "type": "function",
  "function": {
    "description": "按单个单值维度做占比构成，返回饼图卡；适用维度与约束（如按支付方式/卡尾号占比须指定收支方向）详见 SKILL.md。",
    "name": "query_composition",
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
      "description": "单个单值分组维（详见 SKILL.md）",
      "type": "string",
      "enum": ["GD_COUNTERPARTY", "GD_PAYMENT_METHOD", "GD_DIRECTION", "GD_CARD_TAIL", "GD_DAY_TYPE", "GD_WEEKDAY"]
    },
    "metrics": {
      "description": "占比度量，可多选；仅支持可加和度量（MT_SUM 金额占比 / MT_COUNT 笔数占比），按用户诉求选，未点明只出金额占比 [MT_SUM]（单张金额饼），仅当用户点名笔数/次数时才加/改 MT_COUNT（详见 SKILL.md）",
      "type": "array",
      "items": {
        "type": "string",
        "enum": ["MT_SUM", "MT_COUNT"]
      }
    },
    "use_net_model": {
      "description": "true 时扇区金额和占比按净额统计；省略按毛额",
      "type": "boolean"
    }
  },
  "required": ["time_range", "filter", "group_by"]
    }
  }
}
```

## 构成参数决策

必填 `time_range`、`filter`、`group_by`。`group_by` 是一个枚举字符串，不是对象/数组；可取对手方GD_COUNTERPARTY、支付方式GD_PAYMENT_METHOD、方向GD_DIRECTION、卡尾GD_CARD_TAIL、日类型GD_DAY_TYPE、星期GD_WEEKDAY。

只支持 `MT_SUM/MT_COUNT`。未明说次数默认只SUM；只问次数只COUNT；两者同时点名才两张图。不得传AVG/MAX/MIN、sort、top_n，也不能用饼图代替"谁最多"的排名。

| 用户意图 | 本工具筛选与分组 |
| --- | --- |
| 钱都花在哪 | 支出 + 对手方，不强加10075 |
| 哪些商户/商家构成 | 支出 + 10075 + 对手方 |
| 外卖都花在哪些对方 | 外卖标签 + 支出 + 对手方，不加10075 |
| 收入支出构成、分别多少 | FD_ALL + GD_DIRECTION；不是group_compare |
| 支出/收入都通过哪些方式 | 明确支出/收入 + GD_PAYMENT_METHOD |
| 银行卡支出尾号占比 | 真实通配BANKCARD + 支出 + GD_CARD_TAIL |

标签、分类可以作为筛选，不能作为构成分组；一笔多类会使占比不成立。GD_PAYMENT_METHOD/GD_CARD_TAIL必须限定EXPENSE或INCOME，避免中性单双侧渠道重复。指定某渠道/尾号要先有真实meta依据；用户没指定时不要抄所有key/尾号进filter。

"打车和外卖各多少""哪个对手方最多""主力银行卡"不属开放构成，转分组工具。需要两窗变化则转期间对比；不得先查构成再从饼图自行推导排名或同期增长。

先等同窗meta和本参考返回，再发本工具；基础筛选已经在主文，不为普通构成再读其他规则。

## 回包

- `groups[].key`：分组名。
- `groups[].total_amount`：分组金额。
- `groups[].ratio`：占比百分比字符串。
- 服务可能返回一张或多张饼图卡；已有卡必须原样逐张输出，多个 `metrics` 时文字逐张穿插。没有卡时不能编造，有卡时不能只报百分比却省略标记。

## 示例

- "我的收入和支出构成 / 收支各占多少"（按收支方向出占比饼图，用 `FD_ALL` + `GD_DIRECTION`，不要用 `query_group_compare`、不要单方向）：

```json
{"time_range":{"start_time":"<近一月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_ALL"},"group_by":"GD_DIRECTION","metrics":["MT_SUM"]}
```

- "我的钱都花在哪了"：

```json
{"time_range":{"start_time":"<近一月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE"},"group_by":"GD_COUNTERPARTY","metrics":["MT_SUM"]}
```

这是泛支出口径，不强加商户消费分类，避免漏掉红包、转账等非商户支出。

- "今年我的钱都花在哪些商户了"：

```json
{"time_range":{"start_time":"<今年起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE","category_ids":[10075]},"group_by":"GD_COUNTERPARTY","metrics":["MT_SUM"]}
```

用户明确问"商户 / 商家 / 哪些商户 / 商户构成"时，必须补商户消费分类 `category_ids:[10075]`。

- "我的支出都花在哪、各占多少笔"：

```json
{"time_range":{"start_time":"<近一月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE"},"group_by":"GD_COUNTERPARTY","metrics":["MT_SUM","MT_COUNT"]}
```

返回金额占比、笔数占比两张卡，回复要逐张穿插，不要把卡片堆到末尾。

- "我打车都用了哪些 App"（开放构成，未点名次数，默认按金额）：

```json
{"time_range":{"start_time":"<近一月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE","tag_keywords":["打车"]},"group_by":"GD_COUNTERPARTY","metrics":["MT_SUM"]}
```

- "我打车各 App 的次数占比是多少"（明确次数，才用笔数度量）：

```json
{"time_range":{"start_time":"<近一月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE","tag_keywords":["打车"]},"group_by":"GD_COUNTERPARTY","metrics":["MT_COUNT"]}
```

- "我和老王之间的红包收支构成"（明确方向构成，不是泛指来往记录）：

```json
{"time_range":{"start_time":"<近一月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_ALL","category_ids":[10071],"counterparty_keywords":["老王"]},"group_by":"GD_DIRECTION","metrics":["MT_SUM"]}
```

- "我支出都用了哪些支付方式"：

```json
{"time_range":{"start_time":"<近一月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE"},"group_by":"GD_PAYMENT_METHOD","metrics":["MT_SUM"]}
```

- "我收入都收到了哪些方式"：

```json
{"time_range":{"start_time":"<近一月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_INCOME"},"group_by":"GD_PAYMENT_METHOD","metrics":["MT_SUM"]}