# query_list：列表、详情与不分组统计

## 用途与对照

仅本人账单。请求限定“某个群里”的红包/转账/净收入，或问谁付了/没付、领取情况，不可转为个人账单查询；尤其不能把“X群”去掉群字后填counterparty_keywords。未指具体群的“群收款记录”才按本人交易类型查询。操作/导出/流水申请也不因含账单关键词而执行本工具。

“外卖花了多少”“打车和外卖总花费”需要一个合计，本工具的 `stat` 即可回答；多个条件仍是一份筛选。“打车和外卖各多少”才转分组比较。“最近最大的一笔”仍是列表详情，不是商家排名。

调用前先有该窗成功的 `load_meta`，再读取本文件；准备好后发送业务请求。参考正文和特征不是统计结果。普通筛选无需额外读规则文件；用户未授权、工具报上限时先处理阻断，不能继续凑查询。

顶层只接受 `time_range`、`filter`、`sort`、`limit`、`use_net_model`；前两项必填。没有 `metrics`、没有 `group_by`；统计字段从回包读取。仅当 `filter.category_ids` 含10078时顶层传 `use_net_model:false`，其余列表查询一律省略，由后台决定口径。

## 默认排序与条数

| 诉求 | 参数 |
| --- | --- |
| 总额/笔数/均值、普通明细、金额区间/大额筛查 | 不传 `limit`；`sort` 缺省即 `SO_TIME_DESC` |
| 最近一次/最新N笔 | `limit:1` 或N，仍按时间倒序 |
| 全局最大/最小一笔 | `SO_AMOUNT_DESC`/`SO_AMOUNT_ASC` 加 `limit:1` |
| 金额最大的N笔 | `SO_AMOUNT_DESC` 加 `limit:N` |

金额条件放在 `filter.min_amount/max_amount`；限条数不是金额筛选。不要为了“展示简洁”截掉用户未要求截断的记录。

具体一笔不机械加 `limit:1`：用户明确说最近/最新，或日期+金额+对手方/备注等条件在当前语境中能唯一锁定且用户明确问单笔时，才用精确筛选+`limit:1`，最终只交付当前结果的一张卡。信息不足、条件可能命中多笔时，先请用户补时间、金额、对手方或备注；澄清前不调 `load_meta/query_*`、不出卡，更不能擅自选月内或同类中某一笔。

最近N月/年只减月份或年份、日号照抄；目标月没有该日号才裁月末，不能折成30N天。**短月裁剪的两步算法：若本轮日期 `D` 是31日，先对月份做日历位移并照抄31；只有目标月不存在31日时，才裁到该月最后一天。绝不因目标日期不存在就放弃日历减法，改按90天等固定天数折算。**窗口对得上后，meta和本查询复制同一份起止；日期“日”与`T`之间不留空格。

## Schema

```json
{
  "type": "function",
  "function": {
    "description": "按筛选条件查询账单明细列表（可排序、限条数），返回明细列表卡与该筛选下的总额/笔数/均值/最大/最小单笔；不分组的纯统计也走它（读回包 stat）；用法详见 SKILL.md。",
    "name": "query_list",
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
        "sort": {
          "description": "排序方式；默认不传（后台缺省即时间倒序 SO_TIME_DESC，用户默认视图），仅“最大/最小一笔、前N笔（金额）”等极值且需截断时才传 SO_AMOUNT_*，详见本文「默认排序与条数」",
          "type": "string",
          "enum": ["SO_DEFAULT", "SO_AMOUNT_DESC", "SO_AMOUNT_ASC", "SO_COUNT_DESC", "SO_COUNT_ASC", "SO_TIME_DESC", "SO_TIME_ASC"]
        },
        "limit": {
          "description": "返回明细条数上限；默认不填=不限(展示全部命中)，仅“最大/最小一笔、最近一次、前N笔”等截断意图才设，详见本文「默认排序与条数」",
          "type": "integer"
        },
        "use_net_model": {
          "description": "查有退款（category_ids 含 10078）须传 false；其他列表查询省略",
          "type": "boolean"
        }
      },
      "required": ["time_range", "filter"]
    }
  }
}
```

## 筛选核对

先用主文件确定时间并取得同窗特征，再逐个填条件。方向、时间、金额不是语义词；同一个语义词只能在分类、标签、对手方中落一次，不同语义词可以形成不同字段的交集。同字段多值命中其一。

| 问法 | 语义落位 |
| --- | --- |
| 美团外卖花费 | 美团对手方 + 外卖标签 + 支出 |
| 给美团的钱退回来多少 | 美团对手方 + 10078退款 + 支出 |
| 扫码餐饮支出 | 10074扫码 + 餐饮标签 + 支出 |
| 运动支出 / 充电支出 | 只用相符标签 + 支出，不重复填同名对手方 |
| 给万家园物业付了多少 | 只用对手方 + 支出，不补物业标签或10075 |
| 宠物/孩子/车相关支出 | 当窗匹配标签，不扩展商家或叠加10075 |

单独泛称“消费/商户消费”用10075+支出；“支出/花了多少”不加10075。已有具体分类、标签或具名对手方时不因“消费”二字再叠10075。标签一个类目只传一个用户原词；“交通”不能扩成出行、打车、停车等词。对手方关键词剥离动词助词，允许名称未在高频特征中但用户明确提及时按原词查询；明显不是商家语义才退化普通消费。备注只在用户明说备注、留言或付款说明时用，不能把人名和分类塞进备注。两者均为子串匹配，回复说“包含X”。

## 支付与卡尾

只用本窗真实 `payment_methods` key；零钱CFT、零钱通LQT不要互相追加。明确指定具体方式（某银行、某卡种）时，必须用特征里真实存在的 key（如 `CFT`、`QMF`、`ICBC_DEBIT`、`ICBC_CREDIT`），不要凭记忆硬拼。**用户说银行名称时，用 `payment_method_keys` 传该行的真实 key（按银行标准缩写匹配前缀）：工商银行→`ICBC` 前缀（`ICBC_DEBIT`/`ICBC_CREDIT`/银行代码 `ICBC`）、招商银行→`CMB` 前缀（如 `CMB_CREDIT`）**；不要改用 `card_tails` 尾号筛选来代替银行 key——用户说的是银行不是尾号，尾号是另一类筛选。特征里 `name` 字段写的是银行全称时同样按该缩写对应。指定银行但不分卡种时，只有该行在特征里至少存在一个借记/信用 key 才填；**匹配不到该行任何 key 时直接说明该时段没有对应记录，不得拿特征里其它银行的卡顶替、也不换通配**。不指定银行时才可用 CREDITCARD、DEBITCARD、BANKCARD 通配；“刷卡”本身不指定哪个渠道。

指定方式或尾号在特征中没有则停止该条件查询，说明没对应记录，不改别的银行/尾号/通配。开放查主力卡应按尾号分组，不是把所有尾号抄进筛选。组合支付下，同时限定渠道和金额时，金额条件及统计针对命中渠道；逐笔账单总额与渠道拆分只能看卡片。充值、提现等中性单付款/收款两侧都能被渠道筛选命中。

亲属卡使用方筛QMF，出资方筛10064且为支出；角色不清的支出分别两次列表，不能把两个条件做交集。明确收入只查QMF，10064不能与收入组合。纯“亲属卡账单”不强限使用方支出；一侧无数据，另一侧仍按原条件查询。

## 中性与手续费

充值10027、提现10025、理财购买10023/赎回10068、信用卡还款10077：没明确收支方向时省略方向，不因为分类叫中性就补 `FD_NEUTRAL`。“还款金额”不自动等于微信账单支出；用户明确要求收入/支出时按其方向，不能静默改口径。理财收益10069是收入类；笼统理财可并列查询购买、赎回、收益。

退款10078是支出类，不当收入。查退款金额/笔数/记录用一次list，显式带 `FD_EXPENSE` 和顶层 `"use_net_model":false`，避免净额模式剔除全额退款单；不补方向分组，不把原交易金额当作实际退款金额。

```json
{"time_range":{"start_time":"<上月起>","end_time":"<上月止>"},"filter":{"fee_direction":"FD_EXPENSE","category_ids":[10078]},"use_net_model":false}
```

- “我提现手续费一共多少”：默认近1年，只列提现账单，不把返回的提现金额说成手续费。

```json
{"time_range":{"start_time":"<近一年起>","end_time":"<今止>"},"filter":{"category_ids":[10025]}}
```

手续费不能单独汇总；有卡时引导查看对应一笔。“这笔提现手续费”沿用已知交易条件，无定位信息时再澄清；不套用上例的一年窗口。

## 金额与时段

金额以元字符串传入，端点含：三百多为300–400，六千多为6000–7000，N左右为N±20%，大额未给数下界1000，小额上界50；金额本身不决定收支。时间筛选仍保留整个外层日期窗，月内号数不作分组。

| 情形 | 放入filter的附加条件 |
| --- | --- |
| 本月100–500元商户消费 | `category_ids:[10075]`、`fee_direction:"FD_EXPENSE"`、`min_amount:"100"`、`max_amount:"500"` |
| 上月三百多支出 | `fee_direction:"FD_EXPENSE"`、`min_amount:"300"`、`max_amount:"400"` |
| 每月15号的支出明细 | 近6个月外窗、`days_of_month:[15]`、支出方向 |
| 每月晚上8点半以后的支出明细 | 近6个月外窗、`time_of_day_ranges:[{"start":"20:30","end":"23:59"}]` |
| 深夜支出记录 | 默认近1月外窗、`time_of_day_ranges:[{"start":"23:00","end":"06:00"}]`，跨午夜不拆两段 |

## 需要补齐的第二步

可收可支分类的总额、笔数、均值、极值未明方向时：先宽口径列表出卡，再读取 `query-group-compare.md` 按相同筛选、`FD_ALL + GD_DIRECTION` 分组；最终报各方向值，不手算混合总额。账单收支汇总也按这两步。纯记录、存在性或单笔定位不追加统计。这里已经给全步骤，不为再确认流程绕读特殊参考。

## 回包

`stat.total_amount/total_count/avg_amount/max_amount/min_amount` 分别是总额、笔数、均值、最大/最小单笔；金额都是元字符串。普通查询有对应分方向净额统计时，以 `expense_stat.expense_amount` / `income_stat.income_amount` 及同侧笔数、均值、极值为准；扣除项取真实 `refund_amount` / `return_amount`，零不列。无对应净额字段才回退 `stat`，不说“已扣退款”。最大一笔读max而不是total；逐笔对方、单号、备注、渠道金额只看卡。

实际交付的 `` 原样输出；二维码辅助查询只用其 `stat` 提示、不出辅助卡，直接查询扫码或明确展开仍照常出卡。引导话术和data不照念。没有卡时不能造卡。主诉未授权先展示本轮授权卡并停止；无命中不说0；空回包最多同参重试一次；具体参数错误只修该错误；显式上限停止，不换工具试探。

## 示例

占位日期须替换为当前问题算出的RFC3339，不能原样发送。无时间默认近1月，“一共”无其他时间默认近1年；最大、最新、分类和商家不改变窗口。

- “上个月给张三转账多少”：

```json
{"time_range":{"start_time":"<上月起>","end_time":"<上月止>"},"filter":{"fee_direction":"FD_EXPENSE","category_ids":[10072],"counterparty_keywords":["张三"]}}
```

- “我给老板发过多少红包”：近1月、10071、支出、对手方包含老板；“5月3号给美团付的那笔”：定位历史最近的该日全天、支出、美团对手方，不补10075。
- “备注房租的那笔转账”：近1月、10072、`note_keywords:["房租"]`；未说方向不强加支出。“我付的备注房租转账”才加支出。
- “今年打车和外卖总花费”：

```json
{"time_range":{"start_time":"<今年起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE","tag_keywords":["打车","外卖"]}}
```

- “我最近最大一笔支出”：

```json
{"time_range":{"start_time":"<近一月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE"},"sort":"SO_AMOUNT_DESC","limit":1}
```

- “我最近一次打车是什么时候”：

```json
{"time_range":{"start_time":"<近一月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE","tag_keywords":["打车"]},"limit":1}
```

- “我一共花了多少钱”：

```json
{"time_range":{"start_time":"<去年同月同日00:00:00>","end_time":"<今天23:59:59>"},"filter":{"fee_direction":"FD_EXPENSE"}}
```

先锁定终点为本轮日期 `D`，再用 `calendar_shift_year(D,-1)` 得到起点；不得把终点延到明年，也不得复制文档中的某个固定日期。只要用户明确今年、本周等范围，就用该范围而不套“一共”的默认窗；meta和业务共用同一份日期。

- “我有没有大额转账”：

```json
{"time_range":{"start_time":"<近一月起>","end_time":"<今止>"},"filter":{"category_ids":[10072],"min_amount":"1000"}}
```

- “上个月还了多少信用卡”：上月外窗、10077、未说方向则省略。“上个月充值提现记录”：同窗分类[10027,10025]、不加支出。“理财通收益多少”：近1月分类10069，金额读回包。
- “我用零钱在美团付了多少”：

```json
{"time_range":{"start_time":"<近一月起>","end_time":"<今止>"},"filter":{"fee_direction":"FD_EXPENSE","counterparty_keywords":["美团"],"payment_method_keys":["CFT"]}}