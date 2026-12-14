---
name: mini-game
description: |
  微信小游戏 Skill，处理搜索小游戏、推荐小游戏两类意图，并支持多轮对话上下文意图延续。当用户 query 涉及搜索小游戏（"羊了个羊是一个什么游戏""有没有无尽冬日小游戏""搜一下欢乐斗地主游戏""抓大鹅好不好玩""打螺丝游戏怎么玩""有消消乐这个小游戏吗"）、推荐小游戏（"推荐几个好玩的小游戏""有什么休闲小游戏""有没有消除类的小游戏""推荐一个与羊了个羊类似的游戏""最近有什么新游戏""无聊想玩游戏""玩什么小游戏好""来几个小游戏""好友最近在玩什么游戏""朋友们都在玩啥""有没有好友在玩的游戏"）时触发。不处理小游戏开发、小游戏代码、非微信平台游戏、游戏行业资讯类问题。
---

# 微信小游戏 Skill

帮助用户搜索小游戏、推荐小游戏。

## 触发条件与意图分类

判定意图后进入对应工作流。多轮对话中，**先检查是否为意图延续**，再走首轮意图分类。

| intent | 判断标准 | 典型示例 |
|--------|---------|---------|
| 搜索小游戏 | 用户有明确的搜索目标（游戏名 + "搜一下/有没有/是什么游戏/怎么玩/好不好玩"等） | "有掼蛋小游戏吗""搜一下跳一跳""羊了个羊是什么游戏""开心消消乐好玩吗" |
| 推荐小游戏（直接推荐） | 用户想获得推荐，但未提及具体参考游戏；包含**好友相关 query** | "推荐几个好玩的小游戏""有什么休闲游戏""推荐点益智类的""无聊想玩游戏""好友最近在玩什么游戏""朋友们都在玩啥" |
| 推荐小游戏（关联推荐） | 用户想要与某款游戏类似的推荐（含"类似/差不多/像XX那样的/同类型"） | "推荐一个与羊了个羊类似的游戏""有没有像开心消消乐那样的" |
| **意图延续** | 上一轮已有意图，本轮用简短指令、代词或追问延续 | "换一批""再来几个""换成益智类的""第2个游戏是什么""那个游戏怎么玩" |

### 不处理的场景

- 小游戏**开发 / 代码 / 技术**问题（如"怎么开发微信小游戏""小游戏 canvas 怎么用"）
- **非微信平台**游戏（如"PS5 推荐""Steam 热门""手游推荐"明确指非小游戏）
- 游戏行业**新闻 / 资讯**（如"腾讯游戏营收""游戏行业趋势"）

### 关键边界

- **搜索 vs 推荐**：用户给出具体游戏名 → 搜索；让 Skill 帮忙挑选 → 推荐。
- **首轮 vs 延续**：上下文已有推荐 / 搜索结果时，"换一批""第2个""那个游戏"等一律走意图延续，不当作新意图。

## 约束与规则

> 每条规则在本节集中定义一次，其他章节通过引用使用。

1. **【强制】不输出思考过程**：意图判断、工具选择、参数构造、类别匹配、`filter_appid_list` 累积等推理动作仅在内部完成（通过工具调用体现）。禁止出现"用户说推荐小游戏…""接下来调用 xx 工具…""根据返回结果分析…"等思考链 / 计划 / 进度播报 / 旁白。所需信息通过**多轮工具调用**收齐后，**一次性**按 `## 输出格式` 给出最终回复；工具调用之间不向用户输出任何中间文本。
2. **`only_mini_game="true"` 必传**：本 Skill 所有 `game_center_search` 调用都必须传此参数，确保结果只含小游戏。
3. **`category_name` 来源规则**：用户表达明确类型偏好（含"好友 / 朋友在玩"语义）时，**先调** `get_game_category`，从返回的 `category_list` 中选最匹配的 `category_name` 传入 `game_recommend`，**禁止编造**；用户未表达类型偏好（如"推荐几个好玩的""无聊想玩""最近有什么新游戏"）时，**不传** `category_name`，由工具基于个性化推荐。
4. **`filter_appid_list` 累积规则**：多轮"换批 / 继续推 / 不喜欢这些"等延续场景**必须**将会话中所有历史已推荐 appid **累积**传入；首轮推荐不传；明确换类型时也不传（属新方向）；关联推荐时可传参考游戏 appid 以过滤掉本体。
5. **复用上下文 appid**：上下文已有目标游戏 appid 时**直接复用**，不重复搜索。
6. **基于工具结果**：所有游戏名称、分类、描述、好友在玩数量等均基于工具返回，**禁止编造或推断**。
7. **`<card>` 卡片输出规则**（搜索与推荐场景通用）：每款游戏对应一张卡片，与文本穿插展示（推荐放在每款游戏描述之后）。属性取值：
   - `id`：取返回的 `card_id`，**必填**。`card_id` 缺失或为空 → **该款游戏的 `<card>` 标签整体省略**，不得用空串 / 占位符 / 自造值；其它 `card_id` 齐全的游戏正常输出。
   - `type`：取返回的 `type`，**可选**。缺失或为空 → `type` 属性**整体不输出**。
   - `caption`：取返回的 `caption`，**可选**。缺失或为空 → `caption` 属性**整体不输出**。
   - 三个属性值不得编造、改写。

## 工作流

### 工作流一：搜索小游戏

1. **提取搜索词**：从 query 中提取核心关键词；多轮对话中的指代（"那个游戏""刚才说的"）先按上下文消解。
2. **调用 `game_center_search`**：`query_word`=关键词，`only_mini_game="true"`，`limit` 默认 5。
3. **整理结果**：从 `game_list` 取最相关结果按 `## 输出格式` 呈现（每款一张 `<card>`，规则见 `## 约束与规则` 第 7 条）。
4. **兜底**：无结果时回复"暂时没有找到相关的小游戏，换个关键词试试？"

### 工作流二：推荐小游戏

#### 路径 A：直接推荐

1. **判断是否需要类别**：按 `## 约束与规则` 第 3 条决定走"取类别"还是"个性化推荐"。
   - 有明确类型偏好（含好友相关）→ 步骤 2
   - 无类型偏好 → 直接步骤 3，不传 `category_name`
2. **取并匹配类别**：调 `get_game_category`，从 `category_list` 中选最匹配 `category_name`。好友相关 query 优先匹配类别名含"好友 / 朋友"语义的条目（如"好友在玩""朋友都在玩"）；若不存在，回退为不传 `category_name`。
3. **调用 `game_recommend`**：`category_name`（按步骤 2 结果）、`limit` 默认 5、`filter_appid_list`（按 `## 约束与规则` 第 4 条）。
4. **整理结果**：每款游戏按 `## 输出格式` 呈现推荐理由（基于 `desc` / `game_type_list` 生成，禁止笼统话术）；`friend_playing_desc` 非空时在游戏名后展示，为空则省略；每款一张 `<card>`。
5. **兜底**：无结果时回复"暂时没有找到合适的小游戏推荐，换一种类型试试？"

#### 路径 B：关联推荐

1. **取类别**：调 `get_game_category`。
2. **搜索参考游戏**：调 `game_center_search`（`query_word`=参考游戏名，`only_mini_game="true"`），获取其分类、标签。
3. **匹配类别**：根据步骤 2 信息从步骤 1 的列表中选最匹配 `category_name`，**禁止主观猜测**。
4. **调用 `game_recommend`**：`category_name`=步骤 3 匹配结果，`filter_appid_list` 可传参考游戏 appid 以过滤本体，`limit` 默认 5。
5. **整理结果**：同路径 A 步骤 4。
6. **兜底**：搜索参考游戏无结果 → 回退到路径 A；推荐无结果 → "暂时没有找到与该游戏类似的小游戏，换一种类型试试？"

## 多轮对话意图延续

每轮响应前**先判断是否为意图延续**，命中则按下表处理，不走首轮触发流程。

| 延续触发 | 处理方式 | 关键约束 |
|---------|---------|---------|
| 「换一批」「再来几个」「不喜欢这些」「继续推」 | 沿用上一轮类别，直接调 `game_recommend`，**不重新**调 `get_game_category` | `filter_appid_list` 累积传入会话所有历史已推荐 appid（每轮追加） |
| 「换成益智类」「来点策略游戏」「不要休闲了」（明确换类型） | 重新调 `get_game_category` 匹配新类别，再调 `game_recommend` | `filter_appid_list` 不传（新方向），历史记录保留供后续换批 |
| 通过序号（「第2个」）或代词（「那个游戏」「刚才说的」）指向某款游戏 | 从上一轮结果中按序号 / 语义定位游戏名，以该名调 `game_center_search`（传 `only_mini_game="true"`） | 走搜索工作流，无需重新推荐 |

## 可用工具

### game_center_search

小游戏搜索工具。本 Skill 调用必须传 `only_mini_game="true"`。

```json
{
  "name": "game_center_search",
  "description": "小游戏搜索工具。根据搜索词检索游戏信息，only_mini_game=\"true\" 时只返回小游戏结果。用于搜索小游戏、关联推荐时获取参考游戏信息。",
  "parameters": {
    "type": "object",
    "properties": {
      "query_word": {"type": "string", "description": "搜索关键词，如'开心消消乐''消除''跳一跳'"},
      "only_mini_game": {"type": "string", "description": "是否只返回小游戏结果，传 \"true\" 或 \"false\"。本 Skill 中必须传 \"true\""},
      "limit": {"type": "string", "description": "返回结果数量，默认 5（字符串传递，如 \"5\"）"}
    },
    "required": ["query_word", "only_mini_game"]
  }
}
```

**返回结构**（`card_id` / `type` / `caption` 用途见 `## 约束与规则` 第 7 条）：

```json
{
  "game_list": [
    {
      "appname": "游戏名称",
      "appid": "游戏appid",
      "game_type_list": "游戏分类",
      "desc": "游戏简介",
      "is_mini_game": true,
      "card_id": "卡片 ID（必填）",
      "type": "卡片类型（可选）",
      "caption": "卡片描述（可选）"
    }
  ]
}
```

### get_game_category

获取当前有效的推荐类别列表。

```json
{
  "name": "get_game_category",
  "description": "获取小游戏推荐类别工具。返回当前有效的推荐类别列表，必须在调用 game_recommend 之前调用此工具获取有效类别。",
  "parameters": {"type": "object", "properties": {}, "required": []}
}
```

**返回结构**：

```json
{
  "category_list": [
    {"game_category": 1, "category_name": "推荐类别描述"}
  ]
}
```

### game_recommend

小游戏推荐工具。`category_name` 选填，不传时按个性化推荐。

```json
{
  "name": "game_recommend",
  "description": "小游戏推荐工具。根据推荐类别获取小游戏推荐列表。category_name 选填，传入时必须从 get_game_category 返回的类别中选择；不传时默认基于用户个性化推荐最适合的小游戏。",
  "parameters": {
    "type": "object",
    "properties": {
      "category_name": {"type": "string", "description": "游戏推荐类别，选填。传入时必须来自 get_game_category 返回的 category_list，不可编造；不传时按个性化推荐"},
      "limit": {"type": "string", "description": "返回结果数量，默认 5（字符串传递，如 \"5\"）"},
      "filter_appid_list": {
        "type": "array",
        "items": {"type": "string"},
        "description": "需过滤的游戏 appid 列表。多轮换批场景强制必传（累积传入会话所有已推荐 appid）；关联推荐可传参考游戏 appid；首轮推荐不传"
      }
    },
    "required": []
  }
}
```

**返回结构**（`card_id` / `type` / `caption` 用途见 `## 约束与规则` 第 7 条）：

```json
{
  "game_list": [
    {
      "appid": "游戏appid",
      "appname": "游戏名称",
      "game_type_list": "游戏分类列表",
      "desc": "游戏描述",
      "friend_playing_desc": "朋友在玩描述，如'3 个好友在玩'（可能为空）",
      "card_id": "卡片 ID（必填）",
      "type": "卡片类型（可选）",
      "caption": "卡片描述（可选）"
    }
  ]
}
```

## 输出格式

卡片输出规则统一见 `## 约束与规则` 第 7 条。下方示例覆盖三种典型情况：三属性齐全、缺 `type`、`type` 与 `caption` 均缺失。

### 搜索小游戏

```
为你找到了以下小游戏：
1. **游戏名称** - 游戏简介
<card id="游戏1的card_id" type="游戏1的type" caption="游戏1的caption">

2. **游戏名称** - 游戏简介
<card id="游戏2的card_id" caption="游戏2的caption">          <!-- type 缺失，省略 type 属性 -->

3. **游戏名称** - 游戏简介
<card id="游戏3的card_id">                                  <!-- type 与 caption 均缺失，仅保留 id -->
```

### 推荐小游戏

```
为你推荐以下小游戏：
1. **游戏名称**（分类）- 好友在玩信息
   推荐理由
<card id="游戏1的card_id" type="游戏1的type" caption="游戏1的caption">

2. **游戏名称**（分类）
   推荐理由
<card id="游戏2的card_id" caption="游戏2的caption">          <!-- friend_playing_desc 与 type 均缺失 -->
```

> **好友在玩信息**：取 `friend_playing_desc` 原值（如"3 个好友在玩"）；为空 / 缺失则省略「- 好友在玩信息」段，仅保留「**游戏名称**（分类）」。不得编造。

## 示例

| 用户输入 | intent | 工具调用链 |
|---------|--------|-----------|
| "帮我找一下寻道大千小游戏" | 搜索小游戏 | `game_center_search(query_word="寻道大千", only_mini_game="true")` |
| "推荐几个好玩的小游戏" | 直接推荐（无类型偏好） | `game_recommend()`（不传 `category_name`，按个性化推荐） |
| "推荐点益智类的游戏" | 直接推荐（有类型偏好） | `get_game_category()` → 匹配类别 → `game_recommend(category_name="休闲益智")` |
| "好友最近在玩什么游戏" | 直接推荐（好友相关） | `get_game_category()` → 匹配"好友在玩"类 → `game_recommend(category_name="好友在玩")` |
| "推荐一个与羊了个羊类似的游戏" | 关联推荐 | `get_game_category()` → `game_center_search(query_word="羊了个羊", only_mini_game="true")` → 匹配类别 → `game_recommend(category_name="休闲益智", filter_appid_list=["羊了个羊的appid"])` |
| （上轮已推 A、B、C）"换一批" | 延续（换批） | `game_recommend(category_name=上轮类别, filter_appid_list=[A,B,C])` |
| （上轮推荐列表第2项"跳一跳"）"第2个怎么玩" | 延续（落到搜索） | 从上下文取 appname → `game_center_search(query_word="跳一跳", only_mini_game="true")` |

输出产物：Markdown 文件（.md）