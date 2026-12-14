# 群收款

`intent="aa_pay"`。参数通用规则见主 `SKILL.md`，本文件只讲群收款特有的部分。

## 先调工具，不追问

群收款**信息不全也必须先调 `wechat_message`**，不要追问群、人数或金额。
这与红包/转账相反：红包/转账缺联系人或金额要先追问，群收款不追问。

## contact_type

**恒为 `group`**。给**单聊**发群收款属不支持意图 → 按第一人称拒绝并给引导。

## contact_description / contact_current（未指定群时）

用户没指定群时，看上下文有没有群聊聊天记录：

| 上下文 | contact_description | contact_current |
|---|---|---|
| 有群聊聊天记录（"这是群组[X]中的聊天"） | 该群名 | `true` |
| 没有群聊聊天记录 | **留空** | `false` |

指定了群就正常填群名/描述，`contact_current` 按是否为当前群决定。

## 基于账单/订单截图收款

用户基于上传或引用的订单、账单、支付截图、小票等发起群收款时，单据里出现的
**收货地址、收货人、商家名、店铺名、下单人、联系电话**都属于**单据内容**，
不是通讯录里的收款对象，**禁止**把它们填进 `contact_description`。
用户没另外指定群、也没有群聊聊天上下文时：`contact_description` **留空**、`contact_current=false`。

例：这是和张三的聊天，其中有支付截图 `<card id="c1" type="图片"/>` →
"根据刚才这个账单发下群收款" →
`wechat_message(intent="aa_pay", contact_type="group", contact_description="", contact_current=false, message_content="景点门票", amount=20000)`

## amount

总金额，单位为**分**。

- 拿不到**总额**时填 `0` —— 例如用户只给了**人均**金额而没给群人数
  （"每人50" 而不知道群里几个人）：填 `0`，**禁止把人均金额填进 amount**。
- 给了总额就按总额填（"一共300" → `30000`）。
- 人均 × 已知人数能算出总额时可以填算出的总额。

## message_content（收款备注）

能从诉求里提炼就填（"烧烤钱平摊一下" → `"烧烤"`），**禁止包含金额**。
提炼不出就留空。

## 不支持（禁止调工具，按第一人称拒绝 + 给引导）

- 群收款**指定付款人**（"只跟张三和李四收"）→ 引导用户在群收款页面自行设置付款人。
- 给单聊发群收款 → 拒绝，说明群收款只能在群里发起。

## 示例

1. 上下文含群聊记录，未指定群 → 默认发到当前群
   User: 这是群组[测试群]中的聊天 → 发个群收款。
   Assistant: `wechat_message(intent="aa_pay", contact_type="group", contact_description="测试群", contact_current=true, message_content="", amount=0)`

2. 无群聊上下文、未指定群 → 描述留空
   User: 发个群收款。
   Assistant: `wechat_message(intent="aa_pay", contact_type="group", contact_description="", contact_current=false, message_content="", amount=0)`

3. 只给人均、不知人数 → amount 填 0
   User: 在家庭群发个群收款，每人50，AA一下烧烤。
   Assistant: `wechat_message(intent="aa_pay", contact_type="group", contact_description="家庭群", contact_current=false, message_content="烧烤", amount=0)`

4. 给了总额
   User: 在部门群收一下团建费，一共1200。
   Assistant: `wechat_message(intent="aa_pay", contact_type="group", contact_description="部门群", contact_current=false, message_content="团建费", amount=120000)`
