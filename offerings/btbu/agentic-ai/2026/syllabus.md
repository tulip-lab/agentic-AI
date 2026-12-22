# 专题大纲与课程安排

[项目首页](README.md) | [课程介绍](description.md) | [学习目标](learning-outcomes.md) | [专题大纲与安排](syllabus.md) | [实践与工具](lab-map.md) | [学习建议与成果](assessment-map.md)

本系列共 **10 学时，五场专题，合计 450 分钟**，结合原理讲解、案例分析、应用演示与实践。

| 专题 | 主题 |
| --- | --- |
| S01 | 生成式 AI 与智能体：基础、能力边界与商科应用 |
| S02 | AI Engineering：从提示词到智能体系统 |
| S03 | AI赋能课程方案设计与考核对齐 |
| S04 | AI赋能考试设计、审题与复习材料 |
| S05 | AI赋能论文指导与导师评审 |

S01–S05 是本系列的专题编号；M01–M08 是 FLIP 共享技术模块编号。每个专题可结合多个技术模块。下列参考材料中的链接可直接查阅；不带链接的名称用于说明专题实践方向。

## S01 生成式 AI 与智能体：基础、能力边界与商科应用

从生成式 AI 与大语言模型出发，介绍智能体如何结合工具、上下文和反馈完成任务，比较单模型、单智能体和多智能体协作的特点。联系商科教学与科研任务，讨论从文本生成到实际行动的变化，以及可靠性、权限与教师判断的重要性。实践以一门虚构的《数据隐私保护》课程为情境，关注 AI 如何辅助教师备课，而不要求课程中的学生使用 AI。

**主要内容**：大语言模型与智能体；工具调用与 Agent loop；多模态能力；多智能体协作；幻觉与能力边界；教学情境与提示词改进。

**技术模块**：[M01 智能体基础](https://github.com/tulip-lab/agentic-AI/blob/develop/M01-Foundations/README.md)；[M02 提示词与 RAG](https://github.com/tulip-lab/agentic-AI/blob/develop/M02-Prompt-RAG/README.md)中的提示词改进方法；[M06 多智能体与安全](https://github.com/tulip-lab/agentic-AI/blob/develop/M06-Multi-Agent-Safety/README.md)概览。

**Lab 参考**：[M01B 生成式 AI 与智能体基础](https://github.com/tulip-lab/agentic-AI-lab/blob/develop/M01-Foundations/Jupyter/M01B-GenAI-Fundamentals.ipynb)；[M01C 工具调用与 API](https://github.com/tulip-lab/agentic-AI-lab/blob/develop/M01-Foundations/Jupyter/M01C-LLMs-FunctionCalling-APIs.ipynb)。

**专题实践**：围绕虚构公司连续两个月发布的员工人数与平均工资，教师先自行设计一项课堂活动，再比较基础提示词与加入教学背景后的两版 AI 草案，审查并修订活动。重点核对推断所需的额外条件、学生的学习证据与教师的最终判断。

## S02 AI Engineering：从提示词到智能体系统

介绍如何把教学与科研需求转化为清晰任务，组织上下文与知识来源，并通过工具、可复用技能和质量控制提升工作流的可用性。使用一份可视化工作流，逐步观察直接对话、计算、网页搜索、课程文档检索和外部工具调用，再检查多角色起草、审核与有界修订怎样衔接。

**主要内容**：Prompt Engineering 与 Context Engineering；检索增强生成（RAG）；工具与 MCP；智能体协作和执行记录；有界修订、人工审核与工程评价。

**技术模块**：[M02 提示词与 RAG](https://github.com/tulip-lab/agentic-AI/blob/develop/M02-Prompt-RAG/README.md)；[M03 上下文与编排](https://github.com/tulip-lab/agentic-AI/blob/develop/M03-Context-Orchestration/README.md)；[M06 多智能体与安全](https://github.com/tulip-lab/agentic-AI/blob/develop/M06-Multi-Agent-Safety/README.md)；[M08 智能体工程](https://github.com/tulip-lab/agentic-AI/blob/develop/M08-Agent-Engineering/README.md)。

**Lab 参考**：[M03A Flowise 入门](https://github.com/tulip-lab/agentic-AI-lab/blob/develop/M03-Context-Orchestration/Flowise/M03A-Flowise-Interface-First-Chatflow.md)；[M03C 文档检索与来源](https://github.com/tulip-lab/agentic-AI-lab/blob/develop/M03-Context-Orchestration/Flowise/M03C-Flowise-RAG-Public-Unit-Docs.md)；[M03D AgentFlow 与工具](https://github.com/tulip-lab/agentic-AI-lab/blob/develop/M03-Context-Orchestration/Flowise/M03D-Flowise-AgentFlow-Safe-Tools.md)；[M08E 工作流质量控制](https://github.com/tulip-lab/agentic-AI-lab/blob/develop/M08-Agent-Engineering/Jupyter/M08E-Agent-Hooks-WorkflowGuards.ipynb)。

**专题实践**：沿用 S01 的虚构课堂活动，在同一份 Flowise 画布中循序试用对话、计算、搜索、RAG 与 MCP；随后让智能体起草教学活动、独立审核并按反馈限次修订，生成供教师核查的 Markdown 文件。参训教师核对工具轨迹、资料来源和停止条件。

## S03 AI赋能课程方案设计与考核对齐

围绕课程学习目标，探讨 AI 如何协助起草课程大纲，并检查课时内容、作业与考试是否与学习结果一致。以商科课程《商业数据分析》为案例，核查生成内容的准确性、资料来源与教学适切性，并讨论如何迁移到自己的课程；Data Privacy 课程可作为另一选择。

**主要内容**：可观察的学习结果；课时内容与学习结果、作业、考试的对齐；起草与复核的角色分工；来源核查与教师采用决定。

**技术模块**：[M03 上下文与编排](https://github.com/tulip-lab/agentic-AI/blob/develop/M03-Context-Orchestration/README.md)；[M05 知识与状态智能体](https://github.com/tulip-lab/agentic-AI/blob/develop/M05-Knowledge-Agents/README.md)；[M08 智能体工程](https://github.com/tulip-lab/agentic-AI/blob/develop/M08-Agent-Engineering/README.md)。

**Lab 参考**：[M03C Flowise 课程资料检索](https://github.com/tulip-lab/agentic-AI-lab/blob/develop/M03-Context-Orchestration/Flowise/M03C-Flowise-RAG-Public-Unit-Docs.md)；[M05B 课程知识助手](https://github.com/tulip-lab/agentic-AI-lab/blob/develop/M05-Knowledge-Agents/Jupyter/M05B-RAG-CourseMaterials-Assistant.ipynb)；[课程资源贯通实践（L1/L2）](https://github.com/tulip-lab/agentic-AI-lab/tree/develop/M05-Knowledge-Agents/Applications/course-rag)。

**专题实践**：在 Hermes 看板上由起草与复核两个角色协作，为《商业数据分析》课程（客户细分、模型评价、A/B 测试与客户数据隐私）设计十四学时中英文课程方案及学习结果—课时—作业—考试对齐，教师在看板上作采用或再审决定；也可迁移到自己的商科课程单元。

## S04 AI赋能考试设计、审题与复习材料

探讨 AI 如何支持考试蓝图、试题和评价标准的设计，介绍并行拟题与独立复核在改进试题质量中的作用。分析从蓝图、拟题、教师审题到学生复习材料的过程，区分内部评价材料与学生可见内容，重视证据、公平性和教师的最终判断。

**主要内容**：考试蓝图；试题与 Rubric；并行拟题与复核；教师审题；内部评价材料与学生复习材料的边界；预批改（选做）与人工负责。

**技术模块**：[M03 上下文与编排](https://github.com/tulip-lab/agentic-AI/blob/develop/M03-Context-Orchestration/README.md)；[M06 多智能体与安全](https://github.com/tulip-lab/agentic-AI/blob/develop/M06-Multi-Agent-Safety/README.md)；[M08 智能体工程](https://github.com/tulip-lab/agentic-AI/blob/develop/M08-Agent-Engineering/README.md)。

**Lab 参考**：[M03D Flowise AgentFlow 与安全工具](https://github.com/tulip-lab/agentic-AI-lab/blob/develop/M03-Context-Orchestration/Flowise/M03D-Flowise-AgentFlow-Safe-Tools.md)；[M06A 多智能体协作](https://github.com/tulip-lab/agentic-AI-lab/blob/develop/M06-Multi-Agent-Safety/Jupyter/M06A-MultiAgent-Collaboration.ipynb)；[M08A 评价方法](https://github.com/tulip-lab/agentic-AI-lab/blob/develop/M08-Agent-Engineering/Jupyter/M08A-HuggingFace-Evaluation.ipynb)。

**专题实践**：沿用 S03 的课程方案，在 Hermes 看板上完成模拟考试蓝图、并行拟题与复核、教师审题，再生成不泄露试题的复习范围、讲义与 Slidev 课件；合成作业预批改为选做。

## S05 AI赋能论文指导与导师评审

围绕导师对论文的理解、评审与反馈，探讨智能体如何协助综合论文内容、提出有原文依据的意见。分析研究主张与证据的关系，讨论分项评审、意见核验和分歧处理，并由导师在每一阶段决定是否继续。

**主要内容**：先理解论文再评审；分项评审与意见核验；作者声称、证据与建议的区分；批注与作者回应；导师决定与人工负责。

**技术模块**：[M04 智能体编程与工具](https://github.com/tulip-lab/agentic-AI/blob/develop/M04-Agent-Programming/README.md)；[M05 知识与状态智能体](https://github.com/tulip-lab/agentic-AI/blob/develop/M05-Knowledge-Agents/README.md)；[M06 多智能体与安全](https://github.com/tulip-lab/agentic-AI/blob/develop/M06-Multi-Agent-Safety/README.md)；[M08 智能体工程](https://github.com/tulip-lab/agentic-AI/blob/develop/M08-Agent-Engineering/README.md)。

**Lab 参考**：[M04D 研究与写作智能体](https://github.com/tulip-lab/agentic-AI-lab/blob/develop/M04-Agent-Programming/Jupyter/M04D-LeadResearch-WritingAgent.ipynb)；[M05A 检索与证据基础](https://github.com/tulip-lab/agentic-AI-lab/blob/develop/M05-Knowledge-Agents/Jupyter/M05A-Basic-RAG-System.ipynb)；[M06A 多智能体协作](https://github.com/tulip-lab/agentic-AI-lab/blob/develop/M06-Multi-Agent-Safety/Jupyter/M06A-MultiAgent-Collaboration.ipynb)。

**专题实践**：使用可复用的导师评审 Skill，在 Hermes 看板上对本人获准论文或课程提供的合成英文稿件完成论文综合说明、分项评审与核验，并在每一阶段作出导师决定；批注、作者回应与 Bot 往返可课后接续。

想进一步研究隐私推断、原始记录保护与差分隐私机制，可阅读[Data Privacy L1–L3 实验](https://github.com/tulip-lab/agentic-AI-lab/tree/develop/M06-Multi-Agent-Safety/Applications/data-privacy)；它不是完成 S01–S02 教师实践的前置条件。S03 的[课程资源贯通实践](https://github.com/tulip-lab/agentic-AI-lab/tree/develop/M05-Knowledge-Agents/Applications/course-rag)提供教学资源设计路线。工具选择与实践建议见[实践与工具](lab-map.md)。
