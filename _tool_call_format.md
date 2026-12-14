# 微信 AI 工具调用的原始输出格式说明

本文档完整记录微信 AI 工具调用的原始输出格式，包括函数调用块（Tool/Function Call Block）的写法说明，确保格式完整、不被截断，便于后续解析与复现。

---

## 1. 整体输出结构

微信 AI 工具调用的原始输出通常由以下部分组成，按顺序排列：

1. **系统指令/角色前缀（可选）**：标注当前执行环境或模型角色，如 `assistant`、`user`、`system`。
2. **思考过程（可选）**：模型在决定调用工具前的推理文本，通常以自然语言段落呈现，不以结构化标记开头。
3. **函数调用块（Tool Call Block）**：一个或多个结构化的工具调用描述，是输出的核心。
4. **工具返回结果（可选）**：若为完整对话回合，会包含被调用工具返回的内容（通常以独立块呈现，如 `tool_result`、`observation`）。
5. **结束标记（可选）**：如 `[/TOOL_CALLS]`、`[DONE]` 或空行，表示本次调用序列结束。

完整输出示例（含思考与单次调用）：

```
assistant

嗯，我需要先查一下今天的汇率，再计算一下金额。

<tool_call>

{"name": "read_skill", "arguments": {"skill_name": "open-search"}}

</tool_call>

[TOOL_RESULT]
技能已加载：open-search，可用于搜索公众号文章、公开网页或图片，并核实汇率、价格、日期、新闻等实时最新信息。

[DONE]
```

---

## 2. 函数调用块的写法说明

### 2.1 界定标记

函数调用块以成对的 XML 风格标签包裹：

- 开始标记：`<tool_call>` 或 `<<tool_call>>`
- 结束标记：`</tool_call>` 或 `</</tool_call>>`

两种写法均被支持，但同一输出流内应保持风格一致。推荐使用 `<tool_call>` / `</tool_call>`（用于纯思考）与 `<<tool_call>>` / `</</tool_call>>` 之外的 `<tool_call>` / `</tool_call>` 配对；若仅表达工具调用，则使用 `<tool_call>` 与 `</tool_call>` 的闭合对 `<tool_call> ... </tool_call>`。

### 2.2 内部内容格式

在界定标记内部，内容必须为合法的 JSON 对象（最外层为 `{ ... }`），字段固定为：

- `name`（字符串，必填）：被调用工具/函数的名称，与可用技能或函数注册表中的名称完全一致，区分大小写。
- `arguments`（对象，必填）：调用参数，以键值对形式呈现。键为参数名，值为字符串、数字、布尔值、数组或嵌套对象，须符合该工具的参数定义。

示例：

```json
<tool_call>

{"name": "search_webpage", "arguments": {"query": "2026年12月人民币汇率", "limit": 5}}

</tool_call>
```

多参数示例：

```json
<tool_call>

{"name": "calculate", "arguments": {"template": "weighted-mean", "args": ["85", "90", "78", "0.3", "0.5", "0.2"]}}

</tool_call>
```

嵌套对象示例：

```json
<tool_call>

{"name": "write", "arguments": {"path": "/workspace/outputs/report.txt", "content": "汇总数据如下"}}

</tool_call>
```

### 2.3 多工具连续调用

当需要依次调用多个工具时，每个调用块独立成对，按执行顺序依次排列，中间可空行分隔：

```
<tool_call>

{"name": "read", "arguments": {"path": "/data/sales.csv"}}

</tool_call>

<tool_call>

{"name": "calculate", "arguments": {"expression": "sum(A2:A10)"}}

</tool_call>
```

注意：每个 `<tool_call> ... </tool_call>` 块必须自包含完整的 JSON，不得将多个调用合并到同一对标签内，也不得把 JSON 拆到结束标记之后。

### 2.4 可选字段与扩展

部分平台允许在 JSON 顶层附加非必填字段，如：

- `id`：调用标识，用于在结果中匹配请求与响应（如 `"id": "call_001"`）。
- `type`：调用类型，固定为 `"function"` 或 `"tool"`（可省略，默认按 name 推断）。

带 id 的完整示例：

```json
<tool_call>

{
  "id": "call_20261214_01",
  "type": "function",
  "name": "search_doc",
  "arguments": {"query": "微信AI使用指南", "limit": 3}
}

</tool_call>
```

### 2.5 错误与异常写法

若工具调用格式有误（如 JSON 不合法、name 未注册、arguments 缺失必填项），解析器会返回错误块，常见形式：

```
[TOOL_ERROR]
解析失败：JSON 语法错误，第 3 行缺少闭合引号。
```

或

```
<tool_call>

{"name": "不存在的工具", "arguments": {}}

</tool_call>

[TOOL_ERROR]
未找到名称为“不存在的工具”的函数。
```

编写原始输出时应避免此类错误；如需表达调用失败，应在结果块中说明，而非在调用块内写非 JSON 文本。

### 2.6 特殊字符与转义

JSON 内部若包含双引号、反斜杠、换行符，须按标准 JSON 转义：

- 双引号：`\"`
- 反斜杠：`\\`
- 换行符：`\n`
- 制表符：`\t`

示例（content 含引号和换行）：

```json
<tool_call>

{
  "name": "write",
  "arguments": {
    "path": "/workspace/outputs/quote.txt",
    "content": "他说：\"已完成第一项。\n请继续第二项。\""
  }
}

</tool_call>
```

---

## 3. 完整原始输出示例（多轮、含结果）

下面给出一个不被截断的完整原始输出样例，涵盖思考、单次调用、结果返回与二次调用：

```
assistant

我需要先确认北京今天的天气，再决定出行建议。

<tool_call>

{"name": "search_webpage", "arguments": {"query": "北京 2026年12月14日 天气", "limit": 3}}

</tool_call>

[TOOL_RESULT]
标题：北京今日天气
链接：https://weather.example.com/beijing-20261214
片段：多云转晴，气温 -2℃～6℃，北风 3 级，空气质量良。

根据天气情况，建议出行时穿厚外套并佩戴口罩。

<tool_call>

{"name": "write", "arguments": {"path": "/workspace/outputs/advisory.txt", "content": "北京今日（2026-12-14）天气：多云转晴，-2℃～6℃，北风3级，空气质量良。建议穿厚外套，外出佩戴口罩。"}}

</tool_call>

[TOOL_RESULT]
文件已写入：/workspace/outputs/advisory.txt

[DONE]
```

---

## 4. 格式校验要点（防止截断与解析失败）

1. **成对闭合**：每个 `<tool_call>` 必须有对应的 `</tool_call>` 闭合标签，不得半途结束。
2. **JSON 完整**：标签内必须为独立、完整的 JSON 对象，不得包含 Markdown 代码围栏（如 ```json）或额外前后缀。
3. **编码统一**：使用 UTF-8 编码，避免 BOM 与全角标点混入 JSON 键名。
4. **缩进可选**：JSON 内部可换行缩进以提高可读性，但不得破坏语法；紧凑单行写法同样有效。
5. **避免截断**：在持久化原始输出时，应整体落盘，不因长度而省略结束标签或结果块；如需分页，应在结果块内说明，而非删掉调用块尾部。
6. **名称精确匹配**：`name` 字段必须与注册工具名完全一致（含连字符、下划线与大小写）。

---

## 5. 与微信 AI 平台对接时的常见变体

- 部分微信 AI 封装使用 `<function_call>` / `</function_call>` 代替 `<tool_call>` / `</tool_call>`，语义等价。
- 若平台返回流式增量，原始输出可能是多次追补的片段，最终拼合后仍应符合上述成对与 JSON 完整的要求。
- 在多轮对话中，历史消息里的调用块与结果块应一并保留，以维持上下文可追溯。

---

本文档即为微信 AI 工具调用原始输出格式的完整记录，可直接用于生成、校验或解析函数调用块。