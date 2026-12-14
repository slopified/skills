---
name: chat-history-search-single
description: 查询/检索用户与当前联系人的聊天记录。仅在以下两类明确意图下触发：(1) 对单聊记录的总结——用户要求汇总/概括一段聊天内容（如"总结一下我和他昨天的聊天""汇总下我俩这周聊了啥"）；(2) 对单聊记录的查询——用户要确认与对方是否聊过/提到过某个具体话题（如"他有没有跟我聊过XX""我俩有没有提到过XX"）。与get_memory的区别：凡涉及检索单聊记录用本skill；查询用户与助手自身的对话用get_memory。发消息、打电话等操作用wx-action skill。
---

# 单聊聊天记录查询

查询用户与当前微信联系人的聊天记录，用 `search_message_edge`（关键词检索）或 `list_message_edge`（消息流列表）两个工具。触发本 skill 后，是否真正调用工具仍需先判断上下文。

## 最高原则：上文优先

无论总结类还是查询类意图，**第一步永远是看上文**：上文已有的当前单聊记录能否回答用户问题？

- **能** → 直接基于上文回答，**不调工具**。如泛问"总结一下我和他有关旅行的聊天""他重点想说啥""聊天有什么新进展"，上文已含相关聊天且足够时，直接归纳。
- **不能**（无相关记录 / 时段或内容不够 / 上文是别人的聊天） → 才调工具补齐。

> 决定是否调工具的是"上文有没有能回答的聊天"，而非问题措辞。
> 例：上文有昨天的聊天，问"总结我和他昨天的聊天" → 不调工具；上文没有 → 调工具。

## 何时调工具、调哪个

确认上文不足后，按意图选工具：

1. **明确查询某话题** → `search_message_edge`，`query` 传话题（"他有没有跟我聊过XX""我俩提到过搬家吗"→ `query="搬家"`）。**前提是用户问句里有实义主题词**；只问某个时间段"聊了啥"而没有主题词的，不走 search（见第 2 点）。
2. **总结 / 罗列某时间段聊了啥 / 主动要求拉取更多 / 跨时段** → `list_message_edge`（"上个月我俩聊了啥""再往前翻翻""还有更早的吗"）。
   - **【必走 list，最易错点】"某时间段和他聊了啥"这类无主题的时间段泛问，一律走 `list_message_edge`，绝不走 search**。典型：
     - "这几天我俩聊了啥" → `list_message_edge`，begin_time=前几天、end_time=今天
     - "昨天我和他聊了啥" → `list_message_edge`，begin_time=end_time=昨天
     - "昨天之前我俩聊了啥" / "前天聊了啥" → `list_message_edge`，end_time=昨天/更早（往更早翻）
     - 判别口诀：**问句只有"时间段 + 聊了啥/说了啥/有啥"，没有可检索的实义主题词 → list**；有主题词（"聊过XX""关于XX"）→ search。
3. **追问补充**：上一轮已基于上文回答，用户表示"还有""再看看"，说明上文不够，即便上轮没调工具这轮也要调——带具体话题走 search，无话题走 list。
   - 例：上一轮已答过"他发过的 AI 公众号"，用户追加"还有一些吧，你再帮我看看" → 视为上文不足，调 `search_message_edge`（query="AI", original_type="article"）。
   - **翻页时间**：无话题的"还有吗/再看看"走 list 时，若上文已有聊天记录，**只把 `end_time` 设为上文中最早一条消息时间的前一天**（不设 `begin_time`），从该点往更早翻，避免重复拿到上文已展示的那批记录。

**罗列 / 总结类调 `list_message_edge` 前，先做上下文三步检查**：

1. 上文是否已有形如"这是和 XX 的聊天"的记录片段？
2. 该片段对应的联系人，正是当前问题所指的对象吗？
3. 用户是否明确要"更早的 / 上个月的 / 某天的"等超出上文覆盖的时段？

条件 1、2 满足且 3 不满足 → 不调 list，直接基于上文归纳；否则调 list。

## 消息类型（`original_type`）

公众号 / 视频号 / 图片属于**消息类型**，用 `original_type` 表达（公众号=`article`、视频号=`video`、图片=`image`，普通聊天默认 `all`），**绝不写进 query**：

- **无主题（只说了类型词，没有实义主题）→ 必须走 `list_message_edge` + 对应 `original_type`，绝不能走 search**。
  "公众号""视频号""图片"本身**不是**可搜索的主题词，把它们当 query 传给 search 是错误的。
  - "他给我上个月发过什么公众号" → `list_message_edge`，`original_type="article"`、`begin_time/end_time`=上月区间；**不是** search(query="公众号")
  - "他发过什么视频号 / 图片" → `list_message_edge`，`original_type="video"` / `"image"`
- 带主题（类型词 + 实义主题，如"他发过关于 xxx 的公众号"）→ 走 search，`query` 只传主题（如"旅游""孩子""AI"，**不含"公众号"**）、`original_type` 传类型

## 工具定义

### search_message_edge — 基于倒排索引的关键词精确检索

```json
{
  "name": "search_message_edge",
  "parameters": {
    "type": "object",
    "properties": {
      "original_type": {
        "type": "string",
        "enum": ["image", "video", "article", "all"],
        "description": "消息类型：image=图片、video=视频号、article=公众号、all=所有（含普通聊天）；用户点明某类内容才传，否则默认 all",
        "default": "all"
      },
      "query": {
        "type": "string",
        "description": "搜索关键词，必须是用户问题中的实义主题词。消息类型词（公众号/视频号/图片）不是主题、绝不写进此处。【重要】若用户只说了类型词、没有实义主题（如'上个月发过什么公众号'），不要调用本工具、更不要把'公众号'当 query——这类应改用 list_message_edge + original_type。【同样重要】若用户只是问某个时间段'聊了啥/说了啥/有啥'（如'这几天我俩聊了啥''昨天和他聊了啥''昨天之前聊了啥'）而没有具体主题词，不要调用本工具——这类是无主题的时间段罗列，应改用 list_message_edge + begin_time/end_time。"
      },
      "begin_time": { "type": "string", "description": "起始时间 YYYY-MM-DD。仅当用户指定了有明确起点的区间时才传（如'昨天''上个月''最近'）。若用户说的是'X个月前/X周前/两周前/X天前/多久前'这类从今天往前倒推到某个过去时点的问法，【不要传 begin_time】，只传 end_time。用户没提时间也不传。" },
      "end_time": { "type": "string", "description": "结束时间 YYYY-MM-DD。'X个月前/X周前/两周前/X天前/多久前'→设为今天往前倒推到的那个过去时点（不要用今天），且不传 begin_time；明确区间（昨天/上个月/最近）→设为区间结束日。用户没提时间则不传。" }
    },
    "required": ["original_type", "query"]
  }
}
```

### list_message_edge — 按时间范围列出完整消息流

```json
{
  "name": "list_message_edge",
  "parameters": {
    "type": "object",
    "properties": {
      "original_type": {
        "type": "string",
        "enum": ["image", "video", "article", "all"],
        "description": "消息类型：image=图片、video=视频号、article=公众号、all=所有（含普通聊天）；用户点明某类内容才传，否则默认 all",
        "default": "all"
      },
      "begin_time": { "type": "string", "description": "起始时间 YYYY-MM-DD。仅当用户指定了有明确起点的区间时才传（如'昨天''上个月''最近'）。若用户说的是'X个月前/X周前/两周前/X天前/多久前'这类从今天往前倒推到某个过去时点的问法，【不要传 begin_time】，只传 end_time。用户没提时间也不传。" },
      "end_time": { "type": "string", "description": "结束时间 YYYY-MM-DD。'X个月前/X周前/两周前/X天前/多久前'→设为今天往前倒推到的那个过去时点（不要用今天），且不传 begin_time；明确区间（昨天/上个月/最近）→设为区间结束日；翻页'还有吗/再看看'→设为上文最早一条消息的前一天。用户没提时间则不传。" },
      "limit": { "type": "integer", "description": "返回最大消息数量，默认50；用户指定数量时按需调整", "default": 50 }
    },
    "required": ["limit"]
  }
}
```

**时间参数怎么给（今天以 2026-04-20 为例）：**
- **两端都给（`begin_time` + `end_time`）**——当用户指定的是一段有明确起止的区间：
  - "我和他昨天聊了啥"→ 两字段都填昨天（begin_time=end_time=2026-04-19）
  - "我和他上个月聊了啥"→ 上月第一天到最后一天（begin_time=2026-03-01, end_time=2026-03-31）
  - "我和他最近聊了啥"→ 最近三个月（begin_time=2026-01-20, end_time=2026-04-20）
- **只给 `end_time`、不给 `begin_time`**——当用户说的是"从今天往前倒推到某个过去时点"的问法（"X个月前/X周前/两周前/X天前/多久前"）：`end_time` 设为那个倒推时点（不要用今天），从该点往更早查。
  - "我和他一个月前聊过啥"→ end_time=2026-03-20，不传 begin_time
  - "我和他两周前聊过啥"→ end_time=2026-04-06，不传 begin_time
- 用户完全没提时间 → 两个都不传。

## 示例

假设当前日期为 2026-04-20：

| 用户问题 | 上下文状态 | 工具 | 关键参数 |
|---------|-----------|------|---------|
| 他跟我聊过王者荣耀吗？ | - | `search_message_edge` | query="王者荣耀" |
| 我俩有没有提到过搬家？ | - | `search_message_edge` | query="搬家" |
| 他发过关于旅游的公众号吗？ | - | `search_message_edge` | query="旅游", original_type="article" |
| 这几天我俩聊了啥？ | 上文无相关聊天（无主题时间段泛问，**走 list 不走 search**） | `list_message_edge` | begin_time=前几天, end_time=2026-04-20 |
| 这几天我俩聊了啥？ | 上文**已含**这几天的单聊且足够回答 | **不调工具** | 基于上文归纳（上文够就不调 list） |
| 昨天我和他聊了啥？ | 上文无昨天的聊天（无主题时间段泛问，**走 list 不走 search**） | `list_message_edge` | begin_time=end_time=2026-04-19 |
| 昨天我和他聊了啥？ | 上文**已含**昨天的单聊且足够回答 | **不调工具** | 基于上文归纳（上文够就不调 list） |
| 昨天之前我俩聊了啥？ | 上文不足（无主题时间段泛问，**走 list 不走 search**） | `list_message_edge` | end_time=2026-04-19（往更早翻），不传 begin_time |
| 昨天之前我俩聊了啥？ | 上文**已含**昨天之前的单聊且足够回答 | **不调工具** | 基于上文归纳（上文够就不调 list） |
| 他发过什么公众号？ | 上文无相关聊天 | `list_message_edge` | original_type="article", limit=50 |
| 他给我上个月发过什么公众号？ | 上文无相关聊天 | `list_message_edge` | original_type="article", begin_time=2026-03-01, end_time=2026-03-31（**不是** search(query="公众号")） |
| 总结一下我和他昨天的聊天 | 上文**没有**昨天的聊天 | `list_message_edge` | begin_time/end_time=昨天 |
| 总结一下我和他昨天的聊天 | 上文**已含**昨天的单聊 | **不调工具** | 基于上文归纳 |
| 他重点想说啥？ | 上文已含当前单聊 | **不调工具** | 基于上文归纳 |
| 聊天有什么新进展？ | 上文已含相关单聊 | **不调工具** | 基于上文归纳 |
| 聊天有什么新进展？ | 上文无相关单聊 | `list_message_edge` | limit=50 |
| 还有一些 AI 公众号，你再帮我看看 | 上一轮已基于上文回答 | `search_message_edge` | query="AI", original_type="article" |
| 还有吗，你再看看 | 上文已有聊天记录（最早一条为 04-10） | `list_message_edge` | end_time=2026-04-09（上文最早一条的前一天，避免重复），不传 begin_time，往更早翻 |
| 上个月我俩都聊了啥？ | 上文含今天的单聊 | `list_message_edge` | begin_time=2026-03-01, end_time=2026-03-31 |
| 我和他一个月前 / 两周前都聊过啥？ | 上文含今天的单聊 | `list_message_edge` | 只传 end_time（一个月前=2026-03-20 / 两周前=2026-04-06），不传 begin_time |

## 注意事项

- **调用 `search_message_edge` / `list_message_edge` 前不要输出解释、说明或过渡文本**（如"好的，我帮你查一下""正在为你搜索和他的聊天记录…"）。判断需要调工具时，**直接发起工具调用即可**。
- **查询单聊天记录、聊天里的图片 / 公众号 / 视频号，一律按本 skill 的逻辑走，不调用记忆工具 `get_memory`**（`get_memory` 只用于查用户与助手自身的对话）。
- 回答基于工具返回或上文中的真实数据，不编造；工具无结果时如实告知。
- 用代词（"他""她"）时结合上文推断指代对象。
- 分析类问题（对方情绪、重点、态度）基于返回消息归纳分析。
- **不要在工具参数中填联系人名**：两个工具已默认锁定当前会话对象，`query` 只传主题关键词。

## 触发条件（满足其一才触发本 skill）

- **明确查询**：确认与对方是否聊过/提到过某具体话题（"他有没有跟我聊过XX""我俩提到过XX吗"）。
- **总结 / 主动拉取**：要求汇总一段单聊，或获取更多、看更早/其他时段的记录。
- **追问补充**：上一轮已基于上文回答，用户表示上文不够、要更多。

## 不触发（或触发后不调工具）

- **泛问且上文已足够**：如"总结我和他有关旅行的聊天""他重点想说啥""有什么新进展"，上文足够时直接基于上下文回答，不调工具。
- 查询与助手自身的对话（"我和你聊过什么"）→ get_memory。
- 发消息、打电话、打视频等操作 → wx-action skill。

输出产物：Markdown 文件（.md）