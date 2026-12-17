# 合肥项目研判 · v2.3.0

面向合肥招商、科技成果转化和投资研究的中文 Agent Skill。输入商业计划书（BP）、项目介绍或会议纪要，分别评估项目自身价值、合肥落地条件和投资价值。

## 安装

把下面这段话复制给支持 Agent Skills、可以下载和写入文件的 AI 助手。

> 请从 https://github.com/xuanw8683-glitch/hefei-project-review 下载并安装「合肥项目研判」Skill。使用 main 分支的 skills/hefei-project-review 目录，完整保留 SKILL.md、agents/ 和 references/。如果已有同名版本，请先备份本地修改。安装后检查能否读取研判规则和合肥资料索引，告诉我安装版本和调用方式。若当前环境无法安装，请说明原因并提供下载链接。

[打开技能目录](skills/hefei-project-review) · [下载完整 ZIP](https://github.com/xuanw8683-glitch/hefei-project-review/archive/refs/heads/main.zip)

手动安装时，解压 ZIP，将 `skills/hefei-project-review` 整个文件夹放入助手的技能目录。安装后应能看到 `hefei-project-review/SKILL.md`、`agents/openai.yaml` 以及 `references` 下的 8 份资料。按所用助手的要求重新加载技能或开启新会话。

## 使用示例

附上项目资料后，发送以下任意一条指令。

- **完整研判**　请用 `$hefei-project-review` 研判附件项目能否落地合肥，生成三份报告。非公开材料只用于内部分析。
- **单独生成一页纸**　请用合肥项目研判 Skill 把这份 BP 精简成一张 A4 项目介绍，只保留原始资料中的事实。
- **项目复评**　请结合上次报告和这次补充的材料，说明哪些事实和判断发生了变化。

## 默认交付

| 成果 | 内容 |
| --- | --- |
| 合肥落地可行性综合研判报告 · HTML | 产业、客户、技术、工程交付、资金、区位、落地经济性与实施建议 |
| 项目一页纸 · PDF | 原 BP 的客观摘要，保留项目、产品、团队和实际进展，不写推进建议 |
| 投资价值分析报告 · HTML | 竞争壁垒、经营质量、财务与估值、投资风险及尽调重点 |

## 资料与使用边界

[研判规则](skills/hefei-project-review/SKILL.md)覆盖 18 个研究模块。[合肥调查索引](skills/hefei-project-review/references/hefei.md)关联 20 条产业、16 条科研和 15 条资本线索。相关信息使用前应核实最新状态。

完整研判需要宿主助手能读取附件、检索公开资料、生成文件并检查中文 PDF。仓库提供技能说明和研究资料，不包含独立渲染程序或固定视觉模板。请将私有 BP、访谈纪要及报告保存在公开仓库之外。
