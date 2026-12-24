## Index

# fu-pets-workspace 知识库
## 知识库结构

```
docs/
├── knowledge/
│   ├── articles/topic/      业务与技术主题层级
│   ├── articles/entry/      逐入口知识文章
│   ├── articles/document/   画像、领域、流程、规则等统一内容文章
│   ├── sources/             用户投递的原始文档
│   └── index.yaml           可重建知识索引
├── index.md                 本文
└── agents.md                AI Agent 使用指南
```

> 所有人类可读知识统一写入 Knowledge Library v2。机器真源
> （入口 / 画像 / 行为 / 状态机 / 领域）仍在 `.qabirc/artifacts/`。
> `docs/01-07` 与 `docs/inbox` 不再是有效知识路径。
>
> 代码同样分两层：本目录的画像、入口与认知资产描述的是**外层**产品空间
> `repos/<repo>/`（主干检出，只读）；需求阶段的代码改动写在
> `features/<f>/repos/<repo>/` 这个 git worktree 里。`docs/` 自身是 workspace
> 长期知识；feature 会话不直接写入，通过受支持的 Knowledge Library 工具逐次
> 申请授权。feature 的阶段文档写 `features/<f>/docs/`。

| 内容 | 维护者 | 说明 |
|------|--------|------|
| 入口文章 | ai → human | 行为分析后确定性发布 |
| 内容文章 | engine + ai → human | 画像/领域/流程/规则由 artifact 投影 |
| 主题层级 | knowledge agent | 只提交 curation plan，由 applier 落盘 |
| 机器资产 | engine | `.qabirc/artifacts/`，不是知识正文 |
