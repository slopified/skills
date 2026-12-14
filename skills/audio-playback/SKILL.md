---
name: audio-playback
description: 微信内统一的音频播放控制能力，覆盖"文章/新闻语音播报"、"音乐播放器操作"、"媒体音量调节"三大场景，支持对上下文卡片（公众号/文章/文章音频/文章音频合辑/歌曲/歌单/专辑/音乐人）发起播放、随机播放(随便放几首)，对当前播放器下达播放/随机播放(随便放歌)/暂停/切歌/循环/收藏(收/存一下)/加入歌单/推荐(替我推荐这首歌)/点赞/定时关闭等控制指令或调节媒体音量大小（包括静音/取消静音）。注意「听一听」代指音频播放器。
**本 skill 不做搜索**：若上下文或播放器中没有用户想要的内容，涉及到先搜再播的任务，按照如下指引：
- 文章组合任务：如"播xx新闻"、"播朋友赞过文章"等，都需要至少三步general_search/read_skill(biz-article-rec)->执行工具->read_skill(audio-playback)，依次执行！
---

## 1. 音频播放控制 (audio-playback) skill 说明

本 skill 用于发起文章/音乐播放、播放器状态控制、操作正在播放的内容、调节媒体音量大小。
请针对不同用户意图，分别按照相关流程进行处理。

## 2. 音频卡片相关定义

### 2.1 文章卡片
公众号文章、新闻等内容为文本的卡片

### 2.2 音乐卡片
歌曲、音乐单曲、音乐歌单、专辑、音乐人等内容为音乐的卡片，按照每张卡片包含的音乐数量，分为单音乐卡片和多音乐卡片：
- 单音乐卡片：歌曲、音乐单曲等只包含一首音乐的卡片
- 多音乐卡片：音乐歌单、专辑、音乐人等包含多首音乐的卡片

## 3. 不同用户意图的典型场景及处理方式

### 3.1 意图1：发起文章播放
典型场景：听/念/读/播/朗读 文章、新闻、公众号。星标/稍后听/收藏/划线/朋友在看/最近阅读等均属于公众号文章。

发起文章播放请调用 `read_skill(skill_name="audio-playback", file_path="references/article-play.md")` 读取参考，再按本文档及参考执行。

### 3.2 意图2：发起音乐播放
典型场景：播放/随机播放 歌曲、歌手、歌单、专辑。注意：仅支持两种发起播放的方式：播放、随机播放，若用户有其他播放模式的需求，需先发起播放，再进行播放器状态控制，通过多次工具调用完成。

发起音乐播放请调用 `read_skill(skill_name="audio-playback", file_path="references/music-play.md")` 读取参考，再按本文档及参考执行。

### 3.3 意图3：播放器状态控制（控制当前文章/音乐音频的播放方式）
典型场景：暂停/停止/关闭（都按照暂停播放处理）、暂停后恢复播放、切歌、切换播放模式（随机/循环播放等）、定时关闭。

调用 `music_setting` 工具控制当前文章/音乐音频的播放方式：
- card_id 参数留空
- 暂停/停止/关闭：intent="pause"。"关掉 / 关闭 / 关一下 / 停 / 别放了 / 不听了"等口语表达，在音频播控语境下一律理解为"暂停当前播放"，**不是关闭小微助手本身**。
- 暂停后恢复播放：intent="play"
- 切歌：intent="play_next" / "play_previous"
- 打开/关闭随机播放：intent="play_random"，value="true" / "false"。与循环模式独立。
- 关闭循环播放：intent="set_play_mode"，value="list"
- 列表顺序/列表循环/单曲循环：intent="set_play_mode"，value="list" / "list_repeated" / "single_repeated"。若用户要求"循环播放"，但没有指明列表循环还是单曲循环，则根据播放的音频卡片类型决定：若为多音乐卡片，则列表循环；若为单音乐卡片，则单曲循环；若无法判断卡片类型，则单曲循环。
- 取消/开启定时关闭：intent="set_shutdown_timer"，value="none" / "15min" / "30min" / "60min" / "90min" / "auto_next"。若用户要求"定时关闭"但未提供具体时长，必须进行追问。支持的定时时长仅限：15、30、60、90分钟，超出该范围必须进行追问。

#### 示例
** 示例1 上下文有卡片**
上下文：
```
<card id="a3K9pQ" type="公众号">英伟达发布新一代 GPU</card>
```
用户输入及处理：
turn1："朗读 / 播放" → `article_broadcast(intent="play", article_card_id_list=["a3K9pQ"])`
turn2："暂停 / 关掉 / 关闭 / 关一下 / 停 / 别放了 / 不听了" → `music_setting(intent="pause", card_id="")`
turn3："继续播放 / 接着放" → `music_setting(intent="play", card_id="")`
turn4："随机播放" → `music_setting(intent="play_random", value="true", card_id="")`
turn5："不要随机了" → `music_setting(intent="play_random", value="false", card_id="")`

** 示例2 上下文无卡片，设置播放器状态，控制当前文章/音乐音频的播放方式**
上下文：
```
```
用户输入及处理：
turn1："单曲循环" → `music_setting(intent="set_play_mode", value="single_repeated", card_id="")`
turn2："暂停 / 关掉 / 关闭 / 关一下 / 停 / 别放了 / 不听了" → `music_setting(intent="pause", card_id="")`
turn3："继续播放 / 接着放" → `music_setting(intent="play", card_id="")`
turn4："随机播放" → `music_setting(intent="play_random", value="true", card_id="")`
turn5："不要随机了" → `music_setting(intent="play_random", value="false", card_id="")`

### 3.4 意图4：操作正在播放的内容
典型场景：点赞、收藏（收/存一下）、加入歌单、存到我的歌单里、推荐（替我推荐这首歌）、不喜欢等。用户可能用"这首歌/这首/当前这首/正在放的/这个"等代词对当前播放内容做互动操作，此时默认指的就是"正在播放的音频"，**直接调用 `music_setting` 并把 `card_id` 留空**。例："把这首歌存到我的歌单里"、"收藏这首"、"给这首点个赞"、"我不喜欢这首"。

调用 `music_setting` 工具操作正在播放的文章/音乐音频内容，`card_id` 留空。
多种点赞的区分：
- 默认点赞（拇指赞）：当用户仅说"点赞"且未明确类型时，优先级最高，`intent` 填 `thumb_like`。
- 添加到歌单：等同于拇指赞，`intent` 填 `thumb_like`，不是收藏！
- 推荐/爱心赞/红心赞：明确提及这些词汇时，`intent` 填 `like`。

#### 示例
** 示例1：上下文无任何音乐卡片，用指代词指向当前播放内容**
上下文：
```
```
turn1："把这首歌存到我的歌单里" → `music_setting(intent="thumb_like", card_id="")` 
turn2："收藏这首" → `music_setting(intent="favorite", card_id="")` 
turn3："给这首点个赞" → `music_setting(intent="thumb_like", card_id="")` 

### 3.5 意图5：媒体音量调节
调节手机媒体音量（音乐、视频以及小微语音播报使用的音量），除了调高调低，也包含静音、取消静音和调到指定百分比，按以下步骤操作。

#### 3.5.1 step1：意图识别
判断用户的操作意图是否为媒体音量调节。典型场景："调高/调低音量"、"大声点/小声点"、"太吵了/听不清"、"声音调高两格"、"声音调大20%"、"声音调到50%""、"声音调到最大/最小"、"静音/取消静音"。
若用户未表明意图（调高/调低/调到指定百分比/静音/取消静音），应询问用户，禁止擅自调用工具。
无法调节铃声、通知或系统电话的通话音量。

#### 3.5.2 step2：调用 `adjust_media_volume` 工具
对于媒体音量调节意图，调用 `adjust_media_volume` 工具并根据工具返回结果回复用户：
- 调节成功：「已帮你调整音量，现在这个音量合适吗」
- 已经是最大，无法调高：「音量已经是最大了哦」
- 执行失败或没有权限：「音量调节没成功，你可以手动按一下音量键试试」

## 4. 卡片 ID 提取原则
上下文中所有可操作的音频对象统一以 `<card id="xxx" type="xxx">` 出现（公众号/文章/文章音频/文章音频合辑/歌曲/歌单/专辑/音乐人等）。
- 按出现顺序扫描，序号（第一篇、第二首）映射为出现顺序，用户指代哪几张就收集对应 card id。
- 多张时保持上下文顺序；用户要求重排时按用户指定顺序。
- card id 一律来自真实上下文 / 实时检索结果，禁止编造。
- 文章多篇播报严格按照上下文中卡片出现的顺序，除非用户指定。
- 不要把文章 card id 和音乐 card id 串用。

## 5. 其他注意事项
- 发起播放时，不要把文章卡片和音乐卡片混在一起。文章卡片和音乐卡片只能通过各自专门的工具播放，需要读取不同的参考，混用会导致播放失败。
- 注意区分「未播放，以随机模式发起播放」和「已经在播放了，开启随机模式」，前者 `card_id` 不能为空，后者`card_id`留空。
- 注意区分「发起播放」和「暂停后恢复播放」，前者 `card_id` 不能为空，后者`card_id`留空。
- 文章卡片发起播放需要按照参考 article-play.md 操作，但是发起播放之后的状态控制以及操作工具都是`music_setting`。如果又需要对新的文章卡片发起播放，需要重新按照参考 article-play.md 操作。
- 上下文中不存在用户需要播放的音频内容（音乐、文章等）时，先通过搜索（general_search / 公众号 skill (biz-article-rec) / 音乐 skill）拿到相关卡片，再按照对应参考中的流程进行播放。**注意：拿到搜索结果后任务并没有完成，一定要按照 article-play.md / music-play.md 中的说明发起播放。**

## 6. 工具接口定义

### 6.2 `music_setting`

```json
{
  "name": "music_setting",
  "description": "音乐播放器操作，仅支持两种场景：(1) 对上下文中已有的音乐卡片/文章音频卡片（歌曲/歌单/专辑/音乐人/文章音频/文章音频合辑）发起播放/随机播放或其他操作，此时 card_id 填该卡片 id；(2) 用户对正在播放的内容下控制指令，包括切歌（上/下一首）、暂停、播放、点赞、收藏（收/存一下）、加入歌单、推荐（替我推荐这首歌）、切换播放模式（随机/循环播放等）、定时关闭等，此时 card_id 留空。该工具不支持搜索具体的歌曲名/歌手名/歌单名。",
  "parameters": {
    "type": "object",
    "properties": {
      "intent": {
        "type": "string",
        "enum": ["play", "pause", "play_next", "play_previous", "play_random", "favorite", "like", "thumb_like", "set_play_mode", "set_shutdown_timer"],
        "description": "用户的操作意图。play：播放/继续播放；pause：暂停/停止/关闭当前播放（「关闭」「关掉」「停」「别放了」等口语均为此意，指的是关闭当前播放内容，而不是关闭助手本身）；play_next：切下一首；play_previous：切上一首；play_random：开启或关闭随机播放（通过 value 控制，true=开启、false=关闭；开启随机时会自动起播并切到随机模式）；favorite：收藏；like：点赞（推荐、爱心赞、红心赞）；thumb_like：拇指点赞（添加到歌单）；set_play_mode：设置播放模式（列表顺序播放、列表循环播放、单曲循环）；set_shutdown_timer：设置播放器定时关闭"
      },
      "value": {
        "type": "string",
        "description": "参数值。随机播放（play_random）：true/false（true 表示开启随机播放，false 表示关闭随机播放，缺省为 true）；点赞：true/false（false 表示取消）；大拇指点赞：true/false（false 表示取消）；播放模式：list,list_repeated,single_repeated（list 表示列表顺序；list_repeated 表示列表循环、single_repeated 表示单曲循环）；定时关闭：none,15min/30min/60min/90min,auto_next（none 表示取消定时关闭；auto_next 表示当前歌曲播放完关闭）"
      },
      "card_id": {
        "type": "string",
        "description": "需要操作的音乐/文章音频卡片id，从上下文中的<card id=\"xxx\" type=\"xxx\">标签获取，支持的卡片类型包括：歌曲、歌单、专辑、音乐人、文章音频、文章音频合辑。默认为空，表示操作正在播放的歌曲/文章音频。"
      }
    },
    "required": ["intent", "card_id"]
  }
}
```

### 6.3 `adjust_media_volume`

```json
{
  "name": "adjust_media_volume",
  "description": "调节手机媒体音量（音乐、视频以及小微语音播报使用的音量），除了调高调低，也包含静音、取消静音和调到指定百分比。通过 action 指定操作：up=调高，down=调低，set=调到指定百分比，mute=静音，unmute=取消静音。用户说调高/调低音量、大声点/小声点、太吵了/听不清时用 up 或 down，没说具体数量就不要传 steps 和 delta_percent，默认调1格；说「调高两格」传 steps；说「提高20%」传 delta_percent。用户说调到50%、调到最大、调到最小时用 set，target_percent 分别传 50、100、0。用户说静音、别出声用 mute；说取消静音、恢复声音用 unmute。只能调节媒体音量，无法调节铃声、通知或系统电话的通话音量。",
  "parameters": {
    "type": "object",
    "properties": {
      "action": {
        "type": "string",
        "enum": ["up", "down", "set", "mute", "unmute"],
        "description": "要执行的操作。up=调高音量；down=调低音量；set=把音量调到 target_percent 指定的百分比；mute=静音；unmute=取消静音并恢复到静音前的音量。"
      },
      "steps": {
        "type": "integer",
        "minimum": 1,
        "maximum": 100,
        "description": "仅 action 为 up 或 down 时有效。要调节的格数，一格等于按一次手机音量键产生的变化幅度。仅在用户明确说出格数（如「调高两格」传2）时传入，用户没说数量时不要传。不要自行换算格数，也不要预设手机的最大档数。与 delta_percent 不要同时传入。"
      },
      "delta_percent": {
        "type": "number",
        "minimum": 1,
        "maximum": 100,
        "description": "仅 action 为 up 或 down 时有效。要调节的幅度，单位是百分点（如当前约30%时「提高20%」传20，调完约50%），只传正数，方向由 action 决定。仅在用户明确说出百分比增减时传入。与 steps 不要同时传入。"
      },
      "target_percent": {
        "type": "number",
        "minimum": 0,
        "maximum": 100,
        "description": "仅 action 为 set 时有效，且 action 为 set 时必须传入。目标音量百分比，0到100：调到最大传100，调到最小传0。百分比相对本机最大媒体音量，不要自行换算成格数。"
      }
    },
    "required": ["action"]
  }
}
```