# Changelog

## [0.1.1] - 2026-11-28

发布版准备:

- 项目定名 SciKnot,全仓库统一命名(README/CHANGELOG/LICENSE/docs/生成器/模板);
- README 升级为 GitHub 详情页:新增「路径 A:交给智能体」快速开始路径;
- 明确规则加载三选一(宿主原生 AGENTS.md 约定 / 工作区预设注入 / 会话提示),生成库 README 与 AGENTS.md 同步修订;
- customize.example.yaml 的 session_prompt 注释补充自动加载说明。

本文件记录 SciKnot 蓝本自身的版本变化。版本号遵循 SemVer:

- 主版本:机制/目录/占位符契约的不兼容变更;
- 次版本:新增机制、技能、模板、配置项(向后兼容);
- 修订版:文档修正、脚本缺陷修复。

## [0.1.0] - 2026-11-27

首个版本,从真实科研知识库提炼:

- 三层架构(L1 Raw / L2 Wiki / L3 Schema)+ 11 条核心铁律 + 规则分层路由;
- 17 个操作技能(5 核心 + 6 科研 + 1 辅助 + 5 场景),触发词泛化;
- 15 个页面模板(12 步论文框架、概念四维、idea 状态机等);
- 治理机制:时效性分级、重要性分级、文献两级制、三层遗忘阶梯、10-source 覆盖度门槛、
  树形拓扑规则、运行安全协议、规模拐点表、每周体检报告、lint 遗留问题滚动;
- 确定性工具:wiki_tool.py(9 子命令)、arxiv_fetch、zotero_sync、paper_import、
  bibtex_tool、audit_public、git 维护门禁;
- 定制化系统:customize.yaml + bootstrap.py(@TOKEN@ 占位符 + @if 条件块 + 生成文件);
- 文档:README、BLUEPRINT、MAINTENANCE。


