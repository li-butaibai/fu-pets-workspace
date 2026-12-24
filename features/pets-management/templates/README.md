# Templates — 模板资产（渲染源）

> 本目录存放本 feature 的模板文件，供服务层确定性渲染生成实际文件。
> 模板语法：`{{varName}}` 占位符（与内置 @qabirc/templates 一致；无逻辑、无表达式）。
> 模板文件以 `.hbs` 结尾，渲染后去掉 `.hbs` 后缀。

## 目录结构

| 子目录 | 内容 | 渲染产物 |
| ------ | ---- | -------- |
| `cases/` | 测试用例模板（`<id>.yaml.hbs`） | `tests/cases/<id>.yaml` |
| `docs/` | 文档模板（`<slug>.md.hbs`） | `docs/<slug>.md`（覆盖内置模板） |
| `mocks/` | mock 响应模板（`<name>.yaml.hbs`） | `data/mock/<name>.yaml` |

## 约定

- 文件名 kebab-case，源文件带 `.hbs` 后缀
- 变量缺失时不静默替换（渲染报 `TEMPLATE_VAR_MISSING`）
- 本目录只放模板源，不存放渲染结果

> 当前为骨架。需要自定义用例/文档/mock 模板时在此添加。