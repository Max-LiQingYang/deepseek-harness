# Agent Note: 生成 SDK 文本使用 raw 提示词段

Status: implemented

[English](2026-08-20-tools-sdk-raw-section.md) | 中文

## 问题

Code Mode 会把每个可见工具 schema 的描述作为 JSDoc 渲染进生成的 `tools:sdk` 提示词段。该段是普通提示词段，因此 `renderPrompt` 的严格插值器会扫描这段生成文本中的 `{{variable}}` 引用。只要某个工具描述包含字面量 `{{…}}` 组——例如一个 `graph` 工具在描述中记录自己的 `{{dotted.state.path}}` 模板语法——整个运行就会在任何模型请求之前失败，报 `malformed prompt variable reference "{{dotted.state.path}}" in section "tools:sdk"`。工具描述是第三方插件文本，不是作者撰写的提示词模板，而段文本没有针对字面量花括号的转义语法。

## 决策

`PromptSection` 增加可选 `raw` 标记：raw 段在渲染时逐字节原样输出——`renderPrompt` 完全跳过对它的插值。Code Mode SDK 段（`tools:sdk`）注册为 `raw: true`；该标记经 `AssembledSection.raw` 随组装流动，因此替换组装结果的 waterfall 监听器仍会携带它。作者撰写的段（persona、工具引导）保持严格：`raw` 是可选加入的，模板的严格性契约不变。

## 考虑过的替代方案

**在代码生成器内部转义 `{{`**（`docLines` 等）。拒绝：只能覆盖描述——特殊属性名以及以带引号 JSON 形式渲染的 enum/const 字符串值仍会形成 `{{…}}` 组并导致失败；对整段文本做后置转义则会破坏合法的生成花括号。

**在 `renderPrompt` 中按段名特判。** 拒绝：`tools:sdk` 只是一般问题类的一个实例——任何嵌入第三方文本的生成段都有同样的风险，名称清单难以维护。

**为段文本引入内联花括号转义语法。** 拒绝：对生成文本毫无帮助（SDK 渲染器仍必须转义每个工具描述），而且 persona 契约明确保持严格。

## 后果

Code Mode 能够承受任意工具描述：描述中的 `{{…}}` 现在成为模型可见的字面量文本，而不是运行失败。现有部署看到逐字节相同的提示词，因为没有 `{{…}}` 时 raw 输出不会改变任何内容。`raw` 是段注册属性，其他生成段可以用同样方式加入。

## 测试

单元测试钉住渲染器契约：raw 段原样输出完整 `{{…}}` 组，raw 段旁边的普通段仍会插值，标记会随组装保留。code-mode spec 注册了一个描述含 `{{dotted.state.path}}` 的工具，并断言 `renderPrompt` 成功且 SDK 段中包含该字面量文本。钉住 SDK 文本的既有 keyless 快照保持绿色——工具集合不变时输出逐字节相同。
