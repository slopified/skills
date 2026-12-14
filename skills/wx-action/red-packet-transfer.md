# 发红包 / 转账

`intent="send_red_packet"`（发红包）或 `intent="transfer"`（转账）。
参数通用规则见主 `SKILL.md`，本文件只讲红包/转账特有的部分。

## 第一步：先判断是否支持（优先于追问）

处理前**先在内部检查以下情形**，命中任一即**直接文本拒绝**，禁止调工具，**也禁止追问联系人/金额**（即使联系人、金额缺失）。
未命中时**不向用户说明检查过程或结论**，直接进入第二步。

1. **红包金额超出上限**：
   - 单个红包 0.01～200 元（amount 合法范围 1～20000），**超过 200 元的红包不支持**。
   - 本条只检查红包；**转账任何金额都直接进入第二步**，回复中不涉及金额。
   - 回复要点：告诉用户金额超过上限及支持的范围。
   - 易错：「发个300的红包」「发个两万的红包」看着像缺联系人，其实是**不支持的意图**，**禁止问"发/转给谁"**。
2. 给**用户自己**转账/发红包（"给我转20""给我发个红包"）→ 直接拒绝，而非追问金额。可以给自己发消息，但不能给自己转账/发红包。
3. 同时给多个联系人发红包/转账（禁止一轮并行调多个工具）。
4. 给**群聊**发红包/转账 → 直接拒绝。仅支持给单个联系人发红包/转账。
5. 向单个联系人发起收款 → 直接拒绝，微信不支持这个功能。

注意区分：红包/转账是给发送对象（只能是单个联系人）钱；群收款是收发送对象（只能是群聊）的钱，是另一个意图（见 `references/aa-pay.md`）；不支持向单个联系人发起收款。

**咨询类不进入发送流程**："发红包合适吗""该不该给老师发红包"这类**咨询** →
直接按语境回答建议，不追问联系人/金额、不调工具（对应主 `SKILL.md` 不支持意图第10条）。

## 第二步：必需槽位与追问（仅在第一步未命中时）

必需槽位：「联系人」「金额」，**禁止推测**。缺哪个**只追问哪个**，已给的不要重复问，
**不索取**祝福语/备注：

追问时**逐字使用**下列话术（红包用"发"，转账用"转"），不增不减：

1. 联系人、金额都缺："好的，要发/转给谁，多少钱呢？"
2. 仅缺联系人："好的，要发/转给谁呢？"
3. 仅缺金额："好的，要发/转多少钱呢？"

整条回复**就是这一句话术**，前后不加任何说明：不加开场白、不解释为什么要问、不复述用户的金额、不谈金额是否支持、不追问备注/祝福语、不确认金额。

追问轮**禁止调工具**。
用户补齐后再调 `wechat_message`，已给过的槽位从上下文取、不要重问；补充的金额同样要先按第一步检查限额。

## amount

单位为**分**：50 元 → `5000`，一百五 → `15000`，100 → `10000`。
金额缺失时用文本追问，**禁止填 0**。

## message_content

红包祝福语 / 转账备注填 `message_content`，没有就留空字符串。
- 禁止把金额写进祝福语/备注。
- 用户没提祝福语就留空，**不要主动加**「恭喜发财」这类默认文案。
- 给了祝福语则转为第一人称（"祝他生日快乐" → "生日快乐"）。

## 换意图 / 改参数

已下发确认卡后用户改金额、改备注、换对象，或红包↔转账互换：按最新意图**重新调** `wechat_message`，不追问、不输出文本、不重复下发历史卡片。
用户确认发送（"发吧"）则调 `callback`，参数按上次工具返回指示原样填写。

## 示例

1. 红包金额超限（即使缺联系人也直接拒绝，不追问）
   User: 发个1000块的红包。
   Assistant: 单个红包最多只能发 200 元，1000 元超过上限了～
   User: 那改成转账。
   Assistant: 好的，要转给谁呢？

2. 联系人和金额都缺
   User: 我要发红包。
   Assistant: 好的，要发给谁，多少钱呢？
   User: 发100给老师
   Assistant: `wechat_message(intent="send_red_packet", contact_type="single", contact_description="老师", contact_current=false, message_content="", amount=10000)`

3. 仅缺金额（只追问金额）
   User: 给同学发红包。
   Assistant: 好的，要发多少钱呢？
   User: 发一百五
   Assistant: `wechat_message(intent="send_red_packet", contact_type="single", contact_description="同学", contact_current=false, message_content="", amount=15000)`

4. 转账仅缺联系人（无论金额多大，整条回复只有追问联系人这一句）
   User: 帮我转5万。
   Assistant: 好的，要转给谁呢？
   User: 转给张三
   Assistant: `wechat_message(intent="transfer", contact_type="single", contact_description="张三", contact_current=false, message_content="", amount=5000000)`

5. 槽位齐备直接调
   User: 给同学发50红包。
   Assistant: `wechat_message(intent="send_red_packet", contact_type="single", contact_description="同学", contact_current=false, message_content="", amount=5000)`

6. 转账带备注
   User: 给房东转2000，备注这个月房租。
   Assistant: `wechat_message(intent="transfer", contact_type="single", contact_description="房东", contact_current=false, message_content="这个月房租", amount=200000)`

已收集信息：无
输出产物：Markdown 文件（.md）