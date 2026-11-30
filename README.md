# us-data-proc

用于组织单次及多轮科研数据处理的 Agent Skill，通过统一的结果目录结构保证过程可复现、产物可核对。

## 文件说明

- [`SKILL.md`](SKILL.md)：技能定义与完整执行规范（设置 `disable-model-invocation: true`，仅在手动调用时生效）。

## 使用方式

将本仓库放入你的 Agent 技能目录，在开始科研数据处理前手动调用 `/us-data-proc` 即可。详细步骤与目录规范见 [`SKILL.md`](SKILL.md)。
