---
name: llm-wiki-maintain
description: 维护操作:文献升降级、时效性复核、归档、索引重建、失败恢复。
when_to_use: 人类确认 lint 建议后;或说“归档/降级/升级/清理/同步”。
---

# 维护技能 llm-wiki-maintain

## 触发识别(泛化)
“把这篇归档 / 这篇不活跃了 / 降级(升级)X / 整理索引 / 同步目录 / 清理一下” → 本技能。

## 工作流
1. **文献降级**(须人类确认后):摘要页移入 `Wiki/Papers/archive/`(activity=inactive)
   → `inactive-index.md` 增一行概述 → 更新 index/log → 门禁 → 提交;
2. **文献升级**:从 archive/ 恢复完整页 → 删除 inactive-index 对应行 → 补 importance/last_used → 更新 index/log → 门禁;
3. **时效性复核**(建议@FRESH_SCHEDULE@):对 freshness 与年龄不符的源卡,逐一与用户确认新级别;
   发现已过时结论 → 在引用它的页面更新或标注 `> [!warning]`;
   季度复核同时执行**文件关系全量复查**(见 file-relation.md):被新来源推翻未标注、矛盾悬置、重复累积 → 输出季度矛盾清单交用户裁决;
4. **索引重建**:doctor → build → source-scan --update --accept-covered → source-lint;启用语义索引时同步刷新 `.local/index/`(见 embedding-index.md);
5. **失败恢复**:log 末尾是 ingest 但对应 sources 页缺失/不完整 → 写 `!failure` 并恢复或回滚;
6. **hook 失败**:post-save hook 失败 → 写 `!failure` 日志,防止“静默腐烂”。
7. **软遗忘执行(legacy)**:人类确认后 → 概念页 `status: legacy` → build(自动淡出 index 主线)→ 更新 index/log → 门禁;恢复:status 改回 active;
8. **硬遗忘执行(superseded)**:人类确认后 → 页面 `status: superseded` + 正文顶部 `> [!superseded]` callout(被谁推翻+日期)+ 相关断言 `confidence: low` → 更新 index/log → 门禁;不删除、不移动页面,撤销同样须人类确认;
9. **项目级归档**:project 页 `status: done` 时,联动提示复核相关概念/论文页活跃性(方向漂移触发,见 importance-grading 五);
10. **矛盾裁决执行**(见 file-relation.md 第 3 节):用户裁决后 → 采信新:旧页 `status: superseded` + 降置信;保留旧:新内容标注争议;悬置:保持 contradiction 标注入 lint 跟踪;执行后解除标注并更新 log(conflict 条目);

11. **规则路由维护**:新规则按 `Schema/rule-routing.md` 落盘,更新 decisions.md 与交叉引用;
   AGENTS.md 超限(铁律 >@MAX_LAWS@ 条或全文 >@MAX_LINES@ 行)时执行 Schema 瘦身:细则外移,铁律只留一句+引用。

## 规则
- 绝不删除页面,只归档/标注 deprecated/legacy/superseded;
- 绝不自动降级/升级、绝不自动变更 legacy/superseded,必须人类确认;
- 遗忘操作可逆:任何归档/标注都有恢复路径;
- 每次维护后更新 index/log 并跑门禁。
