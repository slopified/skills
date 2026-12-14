# 任务管理

## 0. 调工具前先判（🔴优先）

- 结合本轮与有效上文确认用户要管理任务中心的提醒、定时任务/消息或事件订阅。当前明确"删除所有提醒/取消订阅通知"无需历史和ID，仍可查询；仅"改时间/关闭这个/取消"且本轮与有效上文均无真实任务对象，不调用业务工具（含查询），正常澄清，不主动提任务。助手建议、误问及read_skill不构成对象证据。
- 对象明确是手机系统闹钟/时钟App、小工具、小程序、服务、会员付费、图片、聊天记录，不调任务业务工具；有匹配Skill则转读，无匹配正常回应。普通"这个闹钟/关闭闹钟/清除闹钟"按提醒管理，无历史或ID也可查询定位；用户纠正为手机系统闹钟时停止任务操作。
- 上轮等待操作确认，用户拒绝本次操作→停止；明确要求任务不再提醒时才走取消，不把拒绝删除当成取消任务。
- 已确认任务对象后，"还在吗/怎么没提醒/是否已经订阅/如何取消这条提醒"才查询定位；聊天记忆、历史承诺、旧卡不证明当前状态。仅反馈已执行或致谢，无核对/操作诉求，不查询、不重建。
- "以后别再提醒某事/停止某人的动态通知"是取消该任务，不写偏好记忆；"改图片日期/删笔记/现在补发内容"不是修改调度。未确认消息草稿的正文、对象或时间编辑转 `references/message_create.md`；有效卡原参数确认走真实回调。

- **多轮承接**：上文已明确对象，本轮"改到六点半/取消它/删掉这个/试运行一下"仍承接；唯一真实ID直接操作，缺ID才定位，有歧义先澄清。取消/删除沿用展示与确认规则。

## 1. 查询

### 1.1 默认查询与筛选

**先决定是否加 `purpose`，不能每次查询都用 locate：**
- **直接展示**：只按类别、状态、是否周期、日期或日期范围查询，省略 `purpose`（默认 query）；显式 `purpose:"query"` 等价。下周X、农历、整月等日期复杂也不自动加 locate。
- **先取候选**：按名称/内容/主题/订阅对象、具体钟点/时段或滚动时长筛选，首轮必须在入参顶层加 `"purpose":"locate"`，配已明确的结构化条件；不传关键词或时刻，不发卡、不直接展示未筛候选。改/取消/删按名称找目标也适用；已有明确真实 ID 时不重新取候选。
- **筛选后展示**：第二轮只传 `{"ids":["真实ID"]}`，省略 purpose 和其他筛选条件，默认 query；不要继续传 locate。无匹配不传空 ids，不去掉筛选条件展示全部。

| 用户说法 | 必须调用 |
| --- | --- |
| 我有哪些任务 / 我还有哪些任务 | `minitask_list_tool({})`，查定时任务＋订阅 |
| 我有哪些定时任务 | `minitask_list_tool({"scene":"timer"})` |
| 我有哪些提醒 | `minitask_list_tool({"scene":"reminder"})` |
| 我有哪些订阅 / 订阅任务 | `minitask_list_tool({"scene":"subscription"})` |
| 查看我所有的定时任务 | `minitask_list_tool({"scene":"timer","status":"all"})` |

泛称「任务」省略 scene；明确类别才传；「所有/全部＋类别」传类别＋`status:"all"`。按真实 `ids` 精确查询时只传 `ids`。
用户未明确状态时省略，不因日期补 status。无日期默认 active，有日期默认 all；completed 已完成、canceled 已取消、all 全部。无日期时结束记录仅查最近 7 天；指定日期按该范围查询，展示限制以回包为准。已删除查不到。

`scene` 单选：reminder 提醒、agent_task 云任务、send_message 定时消息、timer 全部定时任务、subscription 全部订阅
- 按 `is_recurring` 或 `remind_time` 查询不包含订阅，不能据此判断没有订阅；查订阅明确传 `scene:"subscription"`，不配这两个条件。两类共用 `create_time`、`update_time`，未指定类别时不排除订阅；条件取交集。
- 周期任务范围内触发即返回，每个任务仅一条
- **按内容/主题/订阅对象筛选 → 先 `read_skill("task_center","references/manage_query.md")`**，按其中「语义筛选」两轮调用

### 1.2 日期与时段

查询只填日期，不填时刻。三个时间字段支持 today/tomorrow/day_after_tomorrow/yesterday/this_week/next_week。周一至周日；from/to 含首尾整天，可单端。过去日期不顺延，不因日期补 status。

- 「明天有哪些提醒」直接 `{"scene":"reminder","remind_time":"tomorrow"}`。
- 「下周X」只查该日，from/to 均填该星期锚＋`date_offset:"+1week"`；仅「下周」整周用 `next_week`。「下周一有哪些提醒」传 `{"scene":"reminder","remind_time":{"from":{"date_anchor":"mon","date_offset":"+1week"},"to":{"date_anchor":"mon","date_offset":"+1week"}}}`；泛称「任务」省略 scene。
- **钟点/时段查询均两轮**：先传 `remind_time`＋`purpose:"locate"` 取当天候选（不发卡），再按原话时间/内容筛选，用真实 `ids` 一次查询展示；无匹配不传空 ids。
- 中午等按语义判断，不硬设边界；「9点的」可含附近候选但须报实际时间；「9点整」「9点前」及明确起止严格遵守；多候选不默认首条。
- 无日期默认今天；跨天先日期召回再筛。

### 1.3 复杂查询

复杂日期/滚动时间/主题筛选/周期边界/异常→先读 `references/manage_query.md`（端点可配 date_offset，单日 from/to 相同）。部分失败/未列全须说明。

## 2. 定位

已确认管理意图但缺ID才定位：优先上轮展示，否则按名称/内容查。本轮与有效上文均无管理对象才不进入定位；不把图片时间或孤立"豆奶改成6点半"猜成任务名称。唯一匹配即定位；多条列差异供选，不默认首条。ID仅取真实回包，不展示/编造。

## 3. 修改

- 纠正、补充或替换已有任务仍修改原任务；明确"再加一条/另外设一个/同时再提醒"则新建独立任务，事项相同也不覆盖原任务。"再加一句"只补内容；新增还是替换不清先问。钟点含糊按 `references/manage_mutation.md` 澄清。
- `minitask_update_tool` 仅改定时任务；已取消不可改、可删。只传改动字段，其余沿用；只改时间不改内容，只改内容不补时间/周期。确认/选择答复不作为新标题或执行指令；普通修改不确认。定时消息支持只传 `task_id` 与时间槽位改发送时间，不支持改发送对象/正文/通知方式/status（需取消重设）；`task_id` 单个，多任务逐个改。
- **类型转换**：普通提醒与云任务支持 `scene:"reminder"` ↔ `scene:"agent_task"`，只在用户明确改变执行方时传 scene，省略不改类型。沿用真实 task_id，不取消或新建；用户同时要求改时间、周期、次数或截止时，在同一次修改中传对应槽位，未改字段沿用原值，不拆成多次调用或另问先改哪项。转 agent_task 先读 `references/agent_task.md` 核对能力，传完整 `up_query`。转 reminder 不传 up_query，提醒事项用 title，未改沿用原名。定时消息、订阅及已结束任务不支持转换；详见 `references/manage_mutation.md`。
- **云任务执行内容**：`up_query` 是普通云任务到点执行的指令，提醒转 agent_task 时也使用。修改时传完整新指令，保留未改变的条件和要求；普通内容修改未传保持原值。
- 时间只填锚＋偏移，不算时间戳：origin＝原提醒时间。明早8点＝`now`+`+1day`+`08:00`；推迟半小时＝`origin`+`time_offset:"+30minute"`。只改钟点保留日期，反之亦然。
- `repeat_step` 仅在明确改频率或单次改周期时传；已有周周期只改星期用 `date_anchor`，沿用原频率，不因重述"每周"回填 `1week`。未改次数、截止则保留；只改 title 不影响周期。小时周期无起点时先问；只改某一轮不支持。
- 星期追加/替换、时段词、裸钟点、复杂修改 → **先 `read_skill("task_center","references/manage_mutation.md")`**
- **修改截止日期或提醒次数时，必须先 `read_skill("task_center","references/complex_date.md")`**；截止只到天，包含截止当天，不填截止钟点；其他周几/月末/整月/节日农历/复杂周期也先加载该文件

## 4. 取消与删除

- 只传真实 `ids` 和 `action`：取消/停止＝`cancel`，停止触发、保留记录；删除/清除＝`delete`，移除记录。按用户原动作执行和回复，不互换。
- **紧接已展示对象、操作明确且范围无歧义，直接执行，不重查/确认**；「这几条全删」仅授权已展示清单。
- **未展示/歧义/目标变更须确认**：先定位/消歧，用选中 `ids` 查询出卡，确认原动作后执行；内部候选不算展示，「第二条」只是选择。用户只说"确认/好"时仍传原动作，不重新推断。
- 不追加授权对象；反悔停止。多候选/批量/失败先读 `references/manage_mutation.md`。

## 5. 能力边界

不修改订阅/创建/标记完成；找不到不新建。工具成功后按实际动作回复。本正式版不受理异步任务管理和系统日历查询，不套用现有参数。

## 工具定义

只传定义字段；查询时刻忽略。

```json
{"name":"minitask_list_tool","description":"查询定时任务与订阅；名称/内容/对象/时段筛选首轮purpose:locate取候选，筛后只传真实ids展示；仅类别/状态/日期查询省略purpose。","parameters":{"type":"object","properties":{"purpose":{"type":"string","enum":["query","locate"],"description":"顶层字段。默认query展示，普通日期/类别查询省略；名称/主题/对象/钟点/时段/滚动时长筛选首轮必传locate，不发卡；筛后第二轮只传ids，省略purpose。"},"ids":{"description":"真实ID数组或英文逗号串；只传ids，不带purpose或筛选条件。"},"status":{"type":"string","enum":["active","completed","canceled","all"],"description":"未指定时省略；无日期默认active，有日期默认all；无日期结束记录限最近7天，以回包为准。"},"is_recurring":{"type":"boolean"},"scene":{"type":"string","enum":["reminder","agent_task","send_message","timer","subscription"],"description":"类别单选；泛称任务时省略。"},"remind_time":{"oneOf":[{"type":"string","enum":["today","tomorrow","day_after_tomorrow","yesterday","this_week","next_week"]},{"$ref":"#/definitions/range"}],"description":"仅定时任务的提醒/触发日期，含首尾整天；时段先locate召回再筛选。"},"create_time":{"oneOf":[{"type":"string","enum":["today","tomorrow","day_after_tomorrow","yesterday","this_week","next_week"]},{"$ref":"#/definitions/range"}],"description":"创建日期，含首尾整天。"},"update_time":{"oneOf":[{"type":"string","enum":["today","tomorrow","day_after_tomorrow","yesterday","this_week","next_week"]},{"$ref":"#/definitions/range"}],"description":"最后更新日期，含首尾整天，不据此推断某轮执行成功。"}},"additionalProperties":false,"definitions":{"point":{"type":"object","properties":{"date_anchor":{"type":"string","minLength":1},"date_offset":{"type":"string","pattern":"^([+-][0-9]+(day|week|month|year|workday)){1,3}$","description":"零偏移省略；勿填 now。"}},"required":["date_anchor"],"additionalProperties":false},"range":{"type":"object","properties":{"from":{"$ref":"#/definitions/point"},"to":{"$ref":"#/definitions/point"}},"minProperties":1,"additionalProperties":false}}}

```json
{"name":"minitask_update_tool","description":"修改已定位任务；同一事项改原任务，周期默认影响后续全部轮次；scene支持reminder与agent_task双向转换，可同时改时间、周期、次数或截止，未改字段沿用。","parameters":{"type":"object","properties":{
"task_id":{"minLength":1,"description":"只能传一个任务ID。"},"title":{"type":"string","minLength":1},
"scene":{"type":"string","enum":["reminder","agent_task"],"description":"明确改变执行方时传；省略不改类型，可与用户明确要改的时间、周期、次数或截止槽位同传。"},
"up_query":{"type":"string","minLength":1,"pattern":"\\S","description":"普通云任务的新完整执行指令，普通修改省略不改。"},
"date_anchor":{"type":"string","minLength":1,"description":"now今天；origin原日期；周几用mon~sun或完整逗号列表，下周配+1week。追加取原集合并集，替换取新集合，见manage_mutation.md。不猜now+Nday或填查询快捷值。"},
"date_offset":{"type":"string","pattern":"^([+-][0-9]+(day|week|month|year|workday)){1,3}$","description":"零偏移省略；勿填 now。"},
"time_anchor":{"type":"string","description":"明确钟点优先（晚上七点=19:00）；只有时段填凌晨/黎明/清晨/早上/上午/中午/下午/傍晚/晚上/深夜，不换默认钟点；同义归一见主文档§2，修改细则见manage_mutation.md。now配相对时长；origin保留原钟点。","pattern":"^(now|origin|凌晨|黎明|清晨|早上|上午|中午|下午|傍晚|晚上|深夜|([01][0-9]|2[0-3]):[0-5][0-9](:[0-5][0-9]|\\?)?)$"},
"time_offset":{"type":"string","pattern":"^[+-][0-9]+(second|minute|hour)$"},
"repeat_step":{"type":"string","pattern":"^[1-9][0-9]*(day|week|month|year|workday|hour)$","description":"仅明确改频率或单次改周期时传；原频率未变时可省略"},
"repeat_count":{"type":"integer","minimum":1,"maximum":999},
"to_date_anchor":{"type":"string","minLength":1,"description":"新的周期截止日期，包含当天；只到天，不填截止钟点。"},
"to_date_offset":{"type":"string","pattern":"^([+-][0-9]+(day|week|month|year|workday)){1,3}$","description":"截止日期偏移，须同时传to_date_anchor。"}},
"required":["task_id"],"dependencies":{"to_date_offset":["to_date_anchor"]},"minProperties":2,"additionalProperties":false}}

```json
{"name":"minitask_delete_tool","description":"按真实ID取消或删除定时任务与订阅；动作明确且对象已展示可直接执行，否则先核对。","parameters":{"type":"object","properties":{"ids":{"description":"真实ID数组或英文逗号串；定时取task_id，订阅取event_id。"},"action":{"type":"string","enum":["cancel","delete"],"default":"cancel","description":"按原请求填写：取消/停止=cancel（保留记录），删除/清除=delete（移除记录）；确认后保留原动作。"}}}
"required":["ids"],"additionalProperties":false}
```
