# To B SaaS 配图玩法源（DSH Images）

面向企业软件（SaaS）市场与产品同事的 DSH Images 玩法（recipe）订阅源：
公众号封面、功能发布卡、活动海报、客户案例、招聘海报、流程图解、PPT 章节页。

## 订阅

DSH → Images 面板 → 玩法 → **订阅源** → 粘贴本仓库地址：
`https://github.com/8shhsn5skm-glitch/dsh-recipes-tob`

## 玩法就是 issue

- **每个开着的 issue 就是一个玩法**：正文带一段 ```json 配方块（见下），**第一张本仓库图片是封面**，👍 是投票，评论是作品墙。
- 开 issue 即上架；编辑即更新；关闭即下架。无需审核，团队成员可直接投稿。

## 配方 JSON 格式

```json
{
  "id": "kebab-case-id",
  "title": { "zh": "中文名", "en": "English name" },
  "summary": { "zh": "一句话简介", "en": "one-line summary" },
  "category": "editorial",
  "tags": ["tob", "saas"],
  "slots": [{ "name": "title", "label": { "zh": "主标题", "en": "Headline" }, "default": "示例" }],
  "params": { "size": "1536x1024" },
  "prompt": "提示词模板，用 {{slot名}} 挖空；要求渲染的文字写明 rendered exactly"
}
```

category 取 photo / handdrawn / editorial / infographic / 3d / sticker / illustration / product / comic 之一；
size 取 1024x1024 / 1536x1024 / 1024x1536；动图加 "frames": 4|6|9|16。
