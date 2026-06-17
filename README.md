# WeChat Article Visual Pipeline

一个面向微信公众号文章的视觉生产线 Skill。

它的第一版重点不是直接“出图”，而是把公众号文章视觉生产中最容易反复消耗精力的两件事固化下来：

1. **前置内容策划**：读完一篇文章后，判断封面应该表达什么、正文哪里需要配图、每张图应该解释什么。
2. **品牌记忆**：沉淀可复用的公众号视觉规则，让后续文章不必每次重新定义风格。

这个 Skill 适合用于：

- 微信公众号封面策划
- 公众号 `21:9` 主封面和 `1:1` 分享封面的视觉 brief
- 正文配图 shot list
- 文章视觉隐喻设计
- 公众号品牌视觉规则沉淀
- 后续接入图片生成或 HTML/CSS 渲染工作流

## 核心思路

这个 Skill 参考了两个已有 Skill 的核心方法：

- `guizang-social-card-skill`：把内容转成清晰的视觉论证，而不是把文字硬塞进图里。
- `liangkeban-xiaoxiaoke-illustrations`：优先选择文章里的“认知锚点”，用图解释结构、状态、转折和隐喻，而不是平均配图。

当前 Skill 的定位是微信公众号视觉生产的**上游规划层**：

```text
文章 / 草稿 / Markdown
        ↓
文章理解与视觉拆解
        ↓
封面策略 + 正文配图 shot list
        ↓
品牌记忆沉淀
        ↓
后续再接图片生成 / HTML 渲染 / 多平台分发
```

## 目录结构

```text
wechat-article-visual-pipeline/
  SKILL.md
  README.md
  agents/
    openai.yaml
  references/
    article-visual-planning.md
    brand-memory.md
    wechat-output-specs.md
```

## 文件说明

### `SKILL.md`

Skill 主入口，定义触发场景、核心工作流和质量标准。

### `references/article-visual-planning.md`

用于文章拆解和配图策略：

- 提炼核心观点
- 判断哪些段落值得配图
- 规划封面语义隐喻
- 生成正文配图 shot list
- 输出 `visual-brief.md` 结构

### `references/brand-memory.md`

用于沉淀微信公众号视觉品牌记忆：

- 默认视觉模式
- 配色和字体方向
- 封面规则
- 正文配图规则
- 禁用风格和反模式

### `references/wechat-output-specs.md`

用于约束公众号视觉资产的输出：

- `21:9` 主封面
- `1:1` 分享封面
- `16:9` 正文配图
- 推荐文件命名和目录结构

### `agents/openai.yaml`

Codex / Agent UI 元数据。

## 推荐使用方式

给一篇公众号文章或 Markdown 草稿，然后请求：

```text
用 wechat-article-visual-pipeline 帮我规划这篇公众号文章的封面和正文配图。
先不要生成图片，只输出 visual brief、shot list 和 brand memory。
```

第一轮建议只做策略，不急着生成图片。确认策略有效后，再进入封面生成、正文配图生成或 HTML/CSS 渲染。

## 默认输出

第一版默认输出：

```text
visual-brief.md
brand-memory.md
```

其中 `visual-brief.md` 通常包含：

- 文章核心判断
- 读者承诺
- 视觉节奏
- `21:9` 封面策略
- `1:1` 分享封面策略
- 正文配图 shot list
- 可复用品牌规则

## 当前版本边界

当前版本主要固化“策划”和“品牌记忆”，还没有内置完整的自动出图脚本。

暂不负责：

- 小红书图文卡片生成
- PPT / Slide Deck
- 视频生成
- 完整 HTML/CSS 公众号封面渲染模板
- 自动批量图片生成

这些能力可以在后续版本中逐步接入。

## 后续计划

可以逐步补充：

- 公众号封面 HTML/CSS 模板
- `21:9 + 1:1` 封面渲染脚本
- 正文配图 prompt 模板
- 小小克风格适配模式
- 品牌记忆持久化样例
- 真实文章测试案例
- 自动 QA 检查清单

## 版本状态

当前是 `v0.1` 初始版本，用于真实文章试跑和迭代。
