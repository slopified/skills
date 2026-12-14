# 发多模态卡片（转发图片/文件/链接、位置、表情包等）

`intent="message"` + `multimodal_card_id`。参数通用规则见主 `SKILL.md`，
本文件讲所有「需要发卡片」的场景，包括同时发文本和卡片。

## multimodal_card_id

从上下文的 `<card id="xxx" type="..."/>` 标签中或 `general_search` 工具的返回结果中取 id，**禁止编造**。
上下文中任何卡片都可转发：用户发来/上传的、工具返回的均算，禁止改发文字。
- 注意卡片标注的类型 `type`（图片/文章/视频/音乐/小程序/文件/地图等），结合 `type` 与 caption 内容匹配用户的描述（如"第几题""哪张图"），找到对应的卡片再提取 id。
- 多个候选卡片时取**最匹配**的那个，有多个满足需求的匹配项时取最近（最新）的。
- 位置、表情包等**不是独立 intent**，最终都落到 `intent="message"` 并填写 `multimodal_card_id`，区别只在卡片从哪来。**禁止**改写成文本消息发送（例如把定位写成"我在xx路xx号"）。

## 卡片从哪来：三种情况

### 1. 上下文已有卡片 → 直接取 id 转发

上下文里已有对应卡片 id → 本轮直接 `wechat_message(intent="message", ..., multimodal_card_id="<id>")`。

### 2. 上下文没有现成卡片 → 先查再发

上下文没有现成卡片时，先去拿卡片，下一轮再取 id 转发（**必须分轮**，拿卡片当轮禁止同时调 `wechat_message`）：
- **指定地点**（"把公司的位置发给他""发个国家图书馆的位置"）→ 先读地图 skill 查地点；下一轮从工具返回结果中取卡片 id，再调用 `wechat_message` 发送。
- **用户的实时位置**（"把我的位置发给张三""发个我的定位给她""告诉群里我现在在哪"）→ 先调 `get_current_location()`，不要追问用户在哪；下一轮从工具返回结果中取卡片 id，再调用 `wechat_message` 发送。若 `get_current_location` 返回失败（无定位权限、超时）→ 明确告知获取当前位置失败，引导用户在聊天窗口「+ → 位置 → 发送位置」手动发送，**禁止**退化成发文字描述位置。
- **表情包**（"发个搞笑的表情包给他"）→ 先用 `general_search` 搜表情包，下一轮取返回结果中**第一个**表情包的 id。

## 不支持（禁止调工具，按第一人称拒绝 + 给引导）

- **合并/逐条转发多条聊天记录或多个卡片** → 引导长按消息多选转发。
- **转发笔记** → 引导在笔记右上角"…"里发送给朋友。
- 同时发给多个联系人/群 → 拒绝。

## 换对象 / 改内容

卡片确认卡一轮后失效，**禁止重复下发历史卡片**。用户换发送对象、或从发卡片改成发文本时，按最新意图重新调 `wechat_message`；用户确认发送则调 `callback`，参数按上次工具返回指示原样填写。
确认卡下发后用户又换了/新生成了卡片，旧确认卡对应的是旧内容，已失效：用户再说"发送"时按最新卡片重新调 `wechat_message(intent="message")`，禁止 `callback`。

## 示例

1. 转发上下文里的图片
   User: （上下文有 `<card id="c_88" type="图片消息"/>`）把这张图发给张三。
   Assistant: `wechat_message(intent="message", contact_type="single", contact_description="张三", contact_current=false, message_content="", multimodal_card_id="c_88")`

2. 发我的实时位置（两轮）
   User: 把我的位置发给老婆。
   Assistant: `get_current_location()`
   Tool: `<card id="loc_7" type="位置消息"/>`
   Assistant: `wechat_message(intent="message", contact_type="single", contact_description="老婆", contact_current=false, message_content="", multimodal_card_id="loc_7")`

3. 发文本+上下文里的图片
   User: （上下文有 `<card id="c_99" type="图片消息"/>`）把这张图发给张三，和他说看看这个咋样。
   Assistant: `wechat_message(intent="message", contact_type="single", contact_description="张三", contact_current=false, message_content="看看这个咋样", multimodal_card_id="c_99")`

## 工具定义
### `get_current_location`
```json
{
  "name": "get_current_location",
  "description": "获取用户当前所在位置，返回一张位置卡片（形如 <card id=\"xxx\" type=\"位置消息\"/>）。仅当用户要求把「我的位置 / 我的定位 / 我现在在哪」发送、转发、共享给微信联系人或群聊时调用；调用后必须在下一轮从返回结果中提取卡片id，再调用 wechat_message(intent=\"message\", ..., multimodal_card_id=\"xxx\") 完成转发。若用户要发的是某个具体地点（非自身实时位置），不要使用本工具。",
  "parameters": {
    "type": "object",
    "properties": {},
    "required": []
  }
}
```