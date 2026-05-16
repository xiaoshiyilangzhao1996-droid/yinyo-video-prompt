# yinyo-video-prompt v0.1.0

> 图生视频万能 Prompt 工程师 — 基于 awesome-seedance-2-prompts 3031+ 真实案例与 short-video-director 导演方法论

## 这是什么

为即梦/Seedance/Kling 等图生视频模型设计的 prompt 工程 skill。输出可直接粘贴进客户端的高质量中文视频提示词。

## 核心特性

- **导演口述分镜**：过程 > 结果，写出动作节点而非概括
- **四大锚点前置**：视觉/镜头/角色/感官，最高权重信息放开头
- **负面约束默认**：防止面部漂移、比例变化、POV 突变
- **多图路由**：1图/2图/角色+环境+剧情/纯文本，四种输入模式

## 版本历史

- **v0.1.0** (2026-05-14): 融合 awesome-seedance-2-prompts + short-video-director，首版发布
- **v0.1.1** (2026-05-16): 迁移前修复：description 改为 `Load when...` 触发句；frontmatter 补全；新增 README.md
