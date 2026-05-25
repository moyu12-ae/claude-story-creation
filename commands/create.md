---
name: story-create
description: 启动故事创作工程化管道：前期设计 → 中期写作 → 验收评审
---

请按照 story-creation skill 的管道流程执行故事创作。

## 使用方式

```
/story-create [你的故事需求]
```

例如：
- /story-create 写一个父子十年未见后重逢的故事
- /story-create 一个侦探在调查失踪案时发现自己才是嫌疑人
- /story-create 帮忙写一个3000字的爱情短篇，要有反转

## 管道启动后

系统将自动执行三阶段：
1. **story-designer** Agent 进行前期设计，产出设计概要
2. **story-writer** Agent 根据设计概要完成写作
3. **story-reviewer** Agent 对稿本进行结构化验收

如果验收不通过，将自动打回修改。
