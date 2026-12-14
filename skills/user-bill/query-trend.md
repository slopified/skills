# query_trend：时间序列与多系列

先分清时间窗口和分桶："今年每月各多少"用今年窗口+月桶，"最近一月每天支出"用近一月窗口+日桶。不是月排名，也不为每个桶逐次查询。图表类型由服务决定。

只问"哪个月最多/最高"走group+top1；明确要各月对照才用本工具。按时间列出返回的各月数值；同时问峰值则据同一回包指出，不另发排名查询。明确要胜出月明细且已确定胜出月时，保留原筛选，只查胜出自然月与原窗的交集；新窗先meta，再list。先放实际趋势卡，再放实际明细卡。

文字只解释结构化回包里实际有的事实。例如某月点同时有 `max_amount`，可说"该月有一笔X元的大额支出"；若没有这个字段，不得从卡片或常识猜原因。不说"突然""主要是"等因果判断，除非回包本身已提供对应证据。

窗口单位跟随用户说法，换工具不换口径。把当前消息日期记为 `D`：**"近三个月每天走势"的起点是 `calendar_shift_month(D,-3)`，不是 `D-89天`**；"近90天"才从 `D-89天` 起。TB_DAY只决定日桶，不改外窗。

**"最近半年/最近六个月每月X趋势"的外窗是 `calendar_shift_month(D,-6)` 至 `D`**，不是只减5个月，也不把起点改成月初。TB_MONTH通常因首尾两个部分月而跨越7个日历月桶，这是正常结果。

窗口一旦确定，**meta 必须用同一份起止重新发送**：若此前 `load_meta` 是别的窗口，不能复用。RFC3339 的日期与 `T` 之间不留空格。**绝不把本文任何格式示例当成当前日期；终点永远来自当前用户消息时间戳。**

顶层只接受 `time_range`、`filter`、`time_bucket`、`group_by`、`metrics`、`use_net_model`。明确问净额走势或扣退款后各期金额，才传 `use_net_model:true`，直接读 `series` 的净额；普通趋势省略。分桶只能TB_MONTH/TB_WEEK/TB_DAY；可选group_by为单个对象，group_dim/subset_dim二选一。没有 `time_dim`、`sort`、`top_n`。

先等同窗meta成功、读取本参考，再按现成规则拼参调用。普通标签/多标签不另读规则文件；"超市支出"只标签+支出，不加10075。

---

## 度量与系列

只取用户问的指标：金额SUM、次数COUNT、平均每笔AVG、单笔极值MAX/MIN（实际均带MT_）；未明说默认SUM，不附带COUNT。明确单方向的走势不需方向group_by。

- **无分系列诉求**：省略group_by。
- **普通维度**：对手方/支付方式/方向/卡尾/日类型/星期，均用对应GD_。
- **分类或标签**：subset_dim用SD_CATEGORY/SD_TAG，filter中要给全子集。多个标签不展开同义词；同笔可多桶，不能把桶和当总额。
- **单一可收可支分类（红包/转账/群收款/二维码等任一）未点方向的趋势**：必须 `FD_ALL` + `group_by:{"group_dim":"GD_DIRECTION"}` 两个都传——漏掉 group_by 会退化成单系列、丢失收支拆分，也不要默认成单方向FD_EXPENSE。用户只点名一个分类时 `category_ids` 只传那一个（如转账只传[10072]），不把红包/转账/群收款/扫码四个都带上。多分类SD_CATEGORY无方向：FD_EXPENSE，不能再塞方向维。中性还款等没有明示方向仍省略，不因本规则补成支出。
- **开放银行卡尾号走势**：BANKCARD筛选+GD_CARD_TAIL；只在点名且真实存在某尾号时填card_tails。具体渠道不存在不能换卡继续。
- **"每月在谁身上最多"**受双高基数限制，本轮仅整体趋势，说明未得到逐月赢家；用户点名月份后才查该月排名。不能绕限制逐月大量调用。

---

## Schema

```json
{
  "type": "function",
  "function": {
    "description": "按时间桶（月/周/天）做趋势统计、可选再按一个维度拆成多系列，返回趋势图卡（折线/柱状由后台自动决定）；用法详见 SKILL.md。",
    "name": "query_trend",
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
        "time_bucket": {
          "description": "时间分桶粒度（详见 SKILL.md）",
          "type": "string",
          "enum": ["TB_MONTH", "TB_WEEK", "TB_DAY"]
        },
        "group_by": {
          "description": "可选，再按一个维度拆成多系列，只设 group_dim/subset_dim 之一（详见 SKILL.md）",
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
          "description": "true 时序列金额按净额统计；省略按毛额",
          "type": "boolean"
        }
      },
      "required": ["time_range", "filter", "time_bucket", "metrics"]
    }
  }
}
```

必填 `time_range/filter/time_bucket/metrics`；可选group_by只用一个group_dim或subset_dim。普通group_dim无需先筛选每个值；subset_dim必须给完整子集。多指标可能返回多卡，不凭自己判断指定图形类型。

---

## 回包

- `series[].bucket`：时间桶。
- `series[].total_amount`、`total_count`、`avg_amount`、`max_amount`、`min_amount`。
- 多系列时每个时间点内还有 `series[]`，元素含 `key` 与统计字段。
- 服务可能返回趋势卡；返回的 `` 必须原样输出，不以"走势如上"代替标记。没有卡时说明实际结果，不自拼卡片。

---

## 时间窗口与分桶分别计算

明确的日期范围优先。"今年每月各多少"从当年1月1日起，不被"每月"改成最近6个月；未给范围的"每月"才用近6个月。最近1个月逐日趋势的外窗仍是 `calendar_shift_month(D,-1)` 至 `D`，起点不加1天；近30天才从 `D-29天` 起。将已确定的窗口原样用于 `load_meta` 与本工具，不因日/周/月分桶重算总范围。

---

## 示例

**1. "我每个月花多少钱"**（"每月"默认近 6 个月）：

```json
{"time_range":{"start_time":"<近6月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE"},"time_bucket":"TB_MONTH","metrics":["MT_SUM"]}
```

**2. "我每个月信用卡还款金额多少"**（还款分类为中性，未明确收支，不自加支出）：

```json
{"time_range":{"start_time":"<近6月起>","end_time":"<今止>"},"filter":{"category_ids":[10077]},"time_bucket":"TB_MONTH","metrics":["MT_SUM"]}
```

**3. "我每个周一都花了多少"**（"每周 X"默认近 8 周）：

```json
{"time_range":{"start_time":"<近8周起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE","weekdays":["WD_MON"]},"time_bucket":"TB_DAY","metrics":["MT_SUM"]}
```

**4. "我最近每天支出趋势"**：

```json
{"time_range":{"start_time":"<近一月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE"},"time_bucket":"TB_DAY","metrics":["MT_SUM"]}
```

**5. "我今年转账和商户消费的趋势"**：

```json
{"time_range":{"start_time":"<今年起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE","category_ids":[10072,10075]},"time_bucket":"TB_MONTH","group_by":{"subset_dim":"SD_CATEGORY"},"metrics":["MT_SUM"]}
```

**6. "今年红包、转账、群收款和扫码每月各多少"**：

```json
{"time_range":{"start_time":"<今年起>","end_time":"<今止>"},"filter":{"category_ids":[10071,10072,10073,10074],"fee_direction":"FD_EXPENSE"},"time_bucket":"TB_MONTH","group_by":{"subset_dim":"SD_CATEGORY"},"metrics":["MT_SUM"]}
```

> 四个分类比较不能同时拆收支方向；按原版多分类约定明确填FD_EXPENSE，不省略后退回FD_ALL。用户问金额未问笔数，不附加MT_COUNT；"今年"已明确范围，不改成近6个月。

**7. "我每月收入和支出趋势"**：

```json
{"time_range":{"start_time":"<近6月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_ALL"},"time_bucket":"TB_MONTH","group_by":{"group_dim":"GD_DIRECTION"},"metrics":["MT_SUM"]}
```

**8. "每周工作日和周末支出走势"**：

```json
{"time_range":{"start_time":"<近8周起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE"},"time_bucket":"TB_WEEK","group_by":{"group_dim":"GD_DAY_TYPE"},"metrics":["MT_SUM"]}
```

**9. "最近半年每月红包趋势"**（单一可收可支分类、未点方向，按方向拆系列）：

```json
{"time_range":{"start_time":"<近半年起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_ALL","category_ids":[10071]},"time_bucket":"TB_MONTH","group_by":{"group_dim":"GD_DIRECTION"},"metrics":["MT_SUM"]}
```

"最近半年每月转账趋势"同上，只换分类ID，**两个键缺一不可**：

```json
{"time_range":{"start_time":"<近半年起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_ALL","category_ids":[10072]},"time_bucket":"TB_MONTH","group_by":{"group_dim":"GD_DIRECTION"},"metrics":["MT_SUM"]}
```

群收款/扫码同理（10073/10074）。用户点名多个分类（如"红包和转账每月各多少"）才改用 `SD_CATEGORY` 子集维并按多分类规则默认支出。
