<!-- qabirc:generated capability-pack id=fabriq.stage version=1 -->

# Capability Pack · 阶段推进

## When to use

当前阶段交付完成，准备从调研进入设计、开发、验证或关闭阶段时加载。

## Tools

- `fabriq.proposeAdvance`：提出阶段推进请求并等待人工确认。
- `fabriq.advanceStage`：在 `autoAdvance: true` 且门禁通过时执行推进。

## Rules

- 不手改 `feature.yaml` 的 stage。
- 未启用 `autoAdvance` 时使用 `proposeAdvance`，不要尝试绕过确认点。
- 门禁 blocking 项未通过时不得推进；warn 的处理仍可要求人工理由。
- 推进前确认当前阶段文档、任务产物和证据已经收口。
