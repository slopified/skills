# 发起文章播放
典型场景：听/念/读/播/朗读 文章、新闻、公众号。星标/稍后听/收藏/划线/朋友在看/最近阅读等均属于公众号文章。

发起文章播放请按以下步骤处理：

## step0: 搜索获取卡片
仅在上下文中缺少满足用户需求的卡片时执行，若上下文中已有满足用户需求的卡片则跳过该步骤。

不同搜索工具适用的场景：
general_search：泛新闻、指定公众号/作者/主题
公众号 skill (biz-article-rec)：我的星标/稍后听/互动/收藏/划线/最近阅读/朋友在看

注意：当用户提出了发起播放的需求，但是没有指定具体的内容，且上下文中没有文章卡片时，需要执行搜索获取卡片、调用 `article_broadcast` 工具发起文章播放两步完成需求。

## step1: 调用 `article_broadcast` 工具发起文章播放

intent 参数填 play；article_card_id_list 参数填需要播报的文章卡片id列表，列表中卡片的顺序决定了实际播报的顺序，不能为空。

## 示例

** 示例1：直接播放文章**
上下文：
```
<card id="a3K9pQ" type="公众号">英伟达发布新一代 GPU</card>
<card id="Zb7XmL" type="公众号">AI 裁员潮</card>
```
用户输入及处理：
turn2："顺序朗读这两篇" → `article_broadcast(intent="play", article_card_id_list=["a3K9pQ", "Zb7XmL"])`
turn3："听一下第二篇" → `article_broadcast(intent="play", article_card_id_list=["Zb7XmL"])`

## 工具接口定义

### `article_broadcast`

```json
{
  "name": "article_broadcast",
  "description": "首次发起公众号文章/新闻语音播报，按列表顺序自动组卡播报单篇或多篇文章。播报启动后会下发一张音乐卡片作为播报载体，之后的播放控制（暂停/继续/上下篇/点赞/定时停止）请改用 music_setting，除非用户重新指定文章播报。",
  "parameters": {
    "type": "object",
    "properties": {
      "intent": {
        "type": "string",
        "enum": ["play"],
        "description": "用户意图，play=播报听原文。"
      },
      "article_card_id_list": {
        "type": "array",
        "items": {
          "type": "string"
        },
        "description": "需要播报的公众号文章卡片id列表，按数组顺序播放，第0个为外显首篇。id必须来自上下文中的<card id=\"xxx\">标签或检索/公众号 skill 实时返回的结果，禁止编造。"
      }
    },
    "required": ["intent", "article_card_id_list"]
  }
}
```