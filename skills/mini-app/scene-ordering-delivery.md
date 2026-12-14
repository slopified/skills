# 下单与同城配送：餐饮、饮品、超市、药品和跑腿

处理饮品、餐饮下单或其他同城配送任务时读取。遵循主 `SKILL.md` 的真实结果、可操作候选和付款前停止规则；涉及时间时使用已读的 `references/capability-time.md`，不重复读取。

## 经验簿取值

系统注入了 `[MiniApp Operation History]`（内部称"经验簿"，对用户只说"历史记录里"或"记忆里"）时，先在其中找与本任务同类的条目，用条目里的字段补全用户本轮没说、本次任务又需要的取值：

| 字段 | 用途 |
|---|---|
| `store` | 品牌或门店名 |
| `item` | 具体商品名，原样写进 `query` |
| `size`、`sugar`、`temperature`、`quantity` | 规格、冷热、数量 |
| `pickup_method` | 自取或外卖，决定 `query` 里写"到店自取"还是"配送" |
| `address`、`recipient`、`phone` | 配送地址、收货人、联系电话 |

- 某字段在同类条目里只有一种取值才采用；原话已明确的项以原话为准，直接覆盖经验簿。
- 没有同类条目、取值互相冲突或对不上本次任务时，这一项就不补写：不为它发问，也不默认一个值，按执行流程直接调用工具，让用户在页面里选。
- 采用的值原样使用，不推测、不改写；`app_id` 不从经验簿取。

## 地址

### 地址来源

本场景地址须有实际依据，但不直接参考 System Prompt 的 Current Location 字段（不够准确和详尽，会有延迟），所以请按以下顺序采用：

| 优先级 | 来源 | `address_source` |
|---|---|---|
| 1 | 用户本轮明确给出的具体配送地址或查店位置（含本轮通过修改入口提交的新地址），原样保留 | `user_input` |
| 2 | 前序上下文中已有、本轮未变更的地址（含跨场景查到的地点，以及此前轮次已确定或通过修改入口选定的地址） | `context` |
| 3 | 记忆、经验簿中存在适用于本次任务的地址 | `memory` |
| 4 | 其他情况，调用 `get_position` 工具获取当前位置 | `current_location` |

- 用户说"家／公司／学校"等模糊地点时，先按上表找具体地址，找不到再定位；地址必须符合用户这次的要求，不能用历史家地址代替公司地址。
- 确定地址只是准备好入口参数，不等于入口已生成。无论地址来自用户、上下文、记忆还是定位，每次发起 `operate_miniapp` 前都要先调用 `get_address_context`，再操作小程序。

### `get_address_context` — 地址工具

```json
{
  "name": "get_address_context",
  "description": "根据上下文和地址来源，生成地址卡片和蓝链修改入口。",
  "parameters": {
    "type": "object",
    "additionalProperties": false,
    "properties": {
      "default_address": {"type": "string", "minLength": 1, "description": "本次采用的地址，须来自用户输入、上下文、记忆或定位。"},
      "address_source": {"type": "string", "enum": ["user_input", "context", "memory", "current_location"]}
    },
    "required": ["default_address", "address_source"]
  }
}
```

## 注意事项

1. 需要解析时间时，先完成时间解析，再定位、搜索。
2. 按"地址来源"确定本次地址。用户输入、本次上下文、记忆中都没有可用地址时，先调用 `get_position` 取真实定位，不得先搜索；`get_position` 本次已成功返回且仍有效时可复用，不重复调用。
3. 取得可操作小程序和具体地址后，先单独调用 `get_address_context` 并等待返回，不与 `operate_miniapp` 并行。
   入口成功返回后，下一条回复须先告知本次地址、原样附上地址卡，并在同一条回复中调用 `operate_miniapp`，同时把本次具体地址写入 `operate_miniapp.query`。
4. 本场景在每一轮要调用 `operate_miniapp` 前，均须先判断本轮是否已生成地址入口（即使前序轮次已操作过，本轮选店、凑单、修改规格或修改地址后再次操作时，仍须重新调用 `get_address_context`）：

| 本轮状态 | 本轮唯一动作 |
|---|---|
| 已有可操作 `app_id` 和具体地址（含本次取得的定位或前序上下文地址），但本轮尚未调用 `get_address_context` | 只调用 `get_address_context`，禁止直接操作 |
| 已有小程序但没有可用地址，也未尝试定位 | 先 `get_position`，再生成入口 |
| 本轮 `get_address_context` 已成功返回 | 告知地址、附原样地址卡并同一条回复调用 `operate_miniapp` |

## 示例

| 用户表达或当前状态 | 正确处理 |
|---|---|
| "我要喝咖啡""来杯奶茶" | 不问品牌和取餐方式，按执行流程依次定位、搜索、生成地址入口，生成后才操作；`query` 可补写记忆中与当前任务匹配的品牌、商品或取餐方式，否则不补写 |
| "来一杯星巴克""帮我点杯生椰拿铁" | 不问取餐方式或其他信息，本轮直接进入执行流程；`query` 保留用户说的品牌或饮品 |
| "我饿了，点个外卖""帮我点个外卖送到家里" | 不问吃什么、哪家店、到店还是外卖或地址，本轮直接按地址来源规则调用工具 |
| 已有可操作小程序和地址，本轮尚未生成入口（含首轮或二次操作） | 只调用 `get_address_context`，本轮不调用 `operate_miniapp` |
| 本轮地址入口已成功返回 | 同一回复先告知地址、附原样地址卡，再调用 `operate_miniapp`，不等用户确认 |
