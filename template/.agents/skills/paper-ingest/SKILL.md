---
name: paper-ingest
description: 论文摄入工作流:PDF/arXiv/文献管理器条目 → 源卡 + 12 步摘要页 + 概念/主题/实体页。
when_to_use: 用户给出论文(上传 PDF / arXiv 编号 / 文献管理器条目 / 链接 / 放入 Raw/Staging 的文件)。
---

# 论文摄入技能 paper-ingest

## 触发识别(泛化)
- 用户上传 PDF / 发 arXiv 编号(如 2401.01234)/ 文献管理器条目 / 论文链接,并说“读 / 摄入 / 整理 / 入库 / 帮我看看这篇”;
- 用户把文件放进 `Raw/Staging/` 后说“处理”;
- 分工:论文走本技能(12 步);非论文来源走 llm-wiki-ingest。

## 工作流(AGENTS.md §6.1 的论文版)
1. **定位来源**:确认文件/链接;PDF 仅在会话内读取(铁律 2,不落盘到 vault;用 pypdf 提取文本);
@if:zotero   - 用户从 Zotero 拖入 PDF 时:用 `zotero_sync.py locate --query "标题关键词"` 定位库内条目与**原文真实路径**(storage 目录),FileLocation 记真实路径,不记拖拽临时路径;@endif:zotero
2. **元数据**:从 PDF 首页 / arXiv API(scripts/arxiv_fetch.py)/ 文献管理器导出确认:标题、全部作者、年份(至少到月)、venue、DOI、Bibkey;
3. **建源卡** `Raw/Sources/Papers/{bibkey}.md`(模板 source-note.md):必填 `date_published` + `freshness`(按年龄初判:frontier≤@FRONTIER_M@月 / current≤@CURRENT_Y@年 / aging @CURRENT_Y@–@AGING_Y@ / classic);FileLocation 只记地址;
4. **12 步讨论**:按 paper-note 模板与用户讨论 3–5 个要点(问题 → 洞察 → 方法 → 证据 → 局限),其中**方法部分着重展开**(机制讲清、决策树重建、替代方案对比);
5. **建摘要页** `Wiki/Papers/{真实论文标题}.md`:
   - 文件名 = 真实标题(英文论文用英文标题);`bibkey` 写入 frontmatter;
   - §1 作者行:第一、第二作者记英文全名;
   - reading_depth 如实标注(skim/deep/critical);§7 必须建 claim↔证据表(带真实数据);
   - **§5 方法详解为解读重点(硬性要求)**:任何阅读深度都必须展开到“能向他人讲清机制”的程度,不得三句话带过;筛读填 A–D(细节标“待精读”),精读补 B 各模块机制与 E,批判补复现级细节(结构见模板 §5);
   - 与用户确认 importance(A/B/C,拿不准从低);
6. **联动页面**:
   - 概念页按四维创建(concept_type = problem 解决的问题 / method 创新点 / algorithm 算法特点 / limitation 局限性),每页必填“对科研方向选择的意义”;
   - 主题页(hub 成员表)、人物实体页(英文名文件名);
   - venue 页由 venue-check 自动检查(级别+截稿节奏);交叉引用 ≥2 页;
7. **索引与日志**:`wiki_tool.py build`(重生成 index)+ `wiki_tool.py log`(ingest 条目);
8. **门禁与提交**:doctor/build/lint/source-lint/source-scan --update --accept-covered/audit;git 提交。

## 科研优化
- 增量优先:库中已有该论文页 → 更新 + 追加“增量讨论记录”,不重建;
- 批量:一次 >3 篇先估 token,超输出上限 @TOKEN_PCT@ 拆会话;单写者规则;
- 论文原文摘要放源卡 Abstract(原文,非 AI 生成)。

## 解读重点:方法部分着重展开(硬性要求)
- 解读任何论文时,**方法部分是重中之重**:任何阅读深度(skim/deep/critical)都必须把 §5 方法详解展开到“能向他人讲清机制”的程度,不得只写三句话带过;
- 展开内容(模板 §5 A–E):问题形式化与整体架构 → 每个核心模块的机制/设计动机/替代方案与代价 → 必要设计 vs 工程 trick → 与最接近 baseline 的结构差异 → 复杂度/成本与关键超参(精读及以上);
- 机制描述用自己的话讲清“公式在做什么、为什么”,不整段照抄公式;所有细节必须来自原文(公式/算法框/图表),未确认处标“待精读”,禁止臆造(铁律 6);
- **入库关系判定(四态)**:编译入库前按 `Schema/file-relation.md` 判定全新/重复/扩展/矛盾;矛盾必须显式提示用户裁决,不静默覆盖;判定结果写 log 并记 `entry_relation`;
- 旧论文页同步:§5 仍为“待精读/三句话”的已有页面,拿到原文(FileLocation 指向的 PDF,仅会话内读取)即按本节规则补强;正文其他节不必一并精读。

## 边界
- 闲聊提到已入库论文 → observe 追加增量记录,不重建页面;
- 查不到正式 venue/DOI 时:Venue 填“待确认”,不编造;
- 摄入完成后,Staging 中的拖入副本应移除(信息已编译进 wiki,原文保留在原处)。
