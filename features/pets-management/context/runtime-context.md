# Runtime Context

## Workspace & Boundary Guidelines

- **Current Workspace**: fu-pets-workspace (Path: /Users/zwli/projects/fu-pets/fu-pets-workspace)
- **Current Feature**: pets-management (Stage: acceptance)
- **Feature Dimension**: this feature's writeable scope is `features/pets-management/**`; a workspace-dimension session reads it read-only.

> [!IMPORTANT]
> **KNOWLEDGE BOUNDARY RULES**:
> 1. You are operating in the **Feature Dimension** for `pets-management`.
> 2. All designs, task lists, code changes, decisions, and risks MUST stay under `features/pets-management/`.
> 3. Code changes go into this feature's git worktrees at `features/pets-management/repos/<repo>/` (branch `feat/pets-management`) — that path IS writable. The outer product-space `repos/` (trunk checkout) stays read-only.
> 4. Do **NOT** modify the workspace-root `docs/**` (Knowledge Library v2 under `docs/knowledge/`) or `.qabirc/` directly; write stage documents to `features/pets-management/docs/` instead.
> 5. Syncing verified knowledge back to workspace root happens during **Feature Close**.
> 6. Feature-local verification assets (`templates/` `scripts/` `data/`) are part of this feature — manage them freely under `features/pets-management/` (see each directory's README).

---

- Generated At: 2026-12-24T08:30:06.862Z
- Objective: 管理宠物及其社交

### CDR Assets — Ship Stage

| Category | Count |
|----------|-------|
| Domains | 0 |
| Cross-Repo | 1 file(s) |
| Capability Map | not composed |
| Docs Portal | not generated |

**Hint**: Run cdr.domain.compose to group behaviors into domains.
**Hint**: Run cdr.capability.map.synth to generate a capability map from domains.
**Hint**: Run cdr.doc.generate to produce the documentation portal.

## Mounted repos (worktrees)
- pets-community → features/pets-management/repos/pets-community
- pets-management-service → features/pets-management/repos/pets-management-service

# Cognitive Behavior Summary

- .qabirc/artifacts/behavior/auth-fetch-profile.yaml
- .qabirc/artifacts/behavior/auth-login.yaml
- .qabirc/artifacts/behavior/item-create-item.yaml
- .qabirc/artifacts/behavior/item-delete-item.yaml
- .qabirc/artifacts/behavior/item-get-items.yaml
- .qabirc/artifacts/behavior/item-update-item.yaml
- .qabirc/artifacts/behavior/storage-get.yaml
- .qabirc/artifacts/behavior/todo-controller-create.yaml
- .qabirc/artifacts/behavior/todo-controller-delete.yaml
- .qabirc/artifacts/behavior/todo-controller-find-all.yaml
- .qabirc/artifacts/behavior/todo-controller-find-by-id.yaml
- .qabirc/artifacts/behavior/todo-controller-update.yaml

# State Machine Summary

- .qabirc/artifacts/state-machines/Item.yaml
- .qabirc/artifacts/state-machines/pets-management-service.yaml
- .qabirc/artifacts/state-machines/用户登录会话.yaml

# Workspace repos
- pets-community
- pets-management-service

## Knowledge Index

> 导航索引：文件**内容不内联在本文件**。需要时打开对应路径按需读取。

### Context

| Path | Summary | Updated |
|------|---------|---------|
| `features/pets-management/context/external/宠物管理-PRD.md` | 这是一个**宠物社交软件**的一部分，本次规划的是**宠物管理**模块：让养宠用户维护自己宠物的档案（种类、昵称、年龄、照片、爱好等），并围绕宠物进行社交——… | today |
| `features/pets-management/context/feature-context.md` | （空 / 待补充） | today |
| `features/pets-management/context/research/向业务方确认约遛邀约的完整生命周期异常闭环取消撤回过期爽约组局后履约.md` | 约遛是本轮四大功能之一。PRD 4.5 只写了「邀约 + 报名 + 确认」的正向路径，反向与异常分支此前隐含未定义。本轮已向业务方确认，补齐取消/撤回/过期/… | today |
| `features/pets-management/context/research/当前两个代码库的权限登录.md` | 摸清 pets-community（前端，Vue 3）与 pets-management-service（后端，Spring Boot 4）两个代码库在「权限… | today |

### Stage Docs

| Path | Summary | Updated |
|------|---------|---------|
| `features/pets-management/docs/03-business-design.md` | **方案速览** | today |
| `features/pets-management/docs/04-technical-design.md` | 1. 把业务方案中的六大能力——宠物档案、分享日常、关注与信息流、约遛、举报拉黑、后台管理——落成 10 条需求（REQ-1～REQ-10）、46 条验收标准… | today |
| `features/pets-management/docs/05-runtime-topology.md` | **标题**：pets-management | today |
| `features/pets-management/docs/05-technical-requirements.md` | 1. 把六大业务能力——宠物档案、分享日常、关注与信息流、约遛、举报拉黑、后台管理——落成可逐条判定的技术需求（TREQ）与非功能需求（NFR），覆盖 10 … | today |
| `features/pets-management/docs/06-acceptance.md` | （空 / 待补充） | today |
| `features/pets-management/docs/07-qa-plan.md` | 验证六大能力——宠物档案、分享日常、关注与信息流、约遛、举报拉黑、后台管理——的正确性、完整性与安全性，确保达到业务方案「验收口径」：完整闭环可走通、访客不可… | today |

### Memory

| Path | Summary | Updated |
|------|---------|---------|
| `features/pets-management/memory/decisions.md` | 已审阅「业务方案」(features/pets-management/docs/03-business-design.md) | today |
| `features/pets-management/memory/notes.md` | （空 / 待补充） | today |
| `features/pets-management/memory/questions.md` | （空 / 待补充） | today |
| `features/pets-management/memory/risks.md` | （空 / 待补充） | today |
| `features/pets-management/memory/tradeoff.md` | （空 / 待补充） | today |
