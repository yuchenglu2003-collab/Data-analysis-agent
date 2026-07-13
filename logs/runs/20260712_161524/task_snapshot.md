---
task_id: eda_wordcloud
goal: 对评论数据做清洗与探索性分析，输出分布图、时序趋势、关键词词云与初步结论
deliverables:
  - clean_data
acceptance:
  min_non_null_rate: 0.95
  figures_required: True
params:
  positive_threshold: 4.0
  drop_duplicates: True
report:
  title: 评论数据探索性分析报告
---

# 任务：对评论数据做清洗与探索性分析，输出分布图、时序趋势、关键词词云与初步结论

## 目标
对评论数据做清洗与探索性分析，输出分布图、时序趋势、关键词词云与初步结论

## 期望产出
- clean_data

## 验收标准
- min_non_null_rate: 0.95
- figures_required: True