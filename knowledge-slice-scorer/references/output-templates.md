# 输出格式模板 (Output Templates)

评分完成后，同时输出 JSON 结构化数据和 Markdown 可读报告。

---

## JSON 输出 Schema

### 单切片评分

```json
{
  "meta": {
    "source_doc": "清洗稿标题或链接",
    "content_type": "领导力访谈 | 绩效面谈工作坊 | 战略会议 | 技术分享 | 圆桌讨论",
    "total_chunks": 16,
    "scored_at": "2026-04-16T10:00:00Z"
  },
  "chunk_scores": [
    {
      "chunk_id": "C001",
      "title": "当 AI 技术突变时，如何快速 mobilize 团队",
      "word_count": 650,
      "total_score": 85,
      "grade": "B+",
      "dimensions": {
        "independence": {
          "weight": 0.25,
          "score": 22,
          "max": 25,
          "items": {
            "context_independence": { "score": 5, "max": 5, "weight": 0.10, "comment": "完全独立，无上下文依赖" },
            "semantic_completeness": { "score": 4, "max": 5, "weight": 0.08, "comment": "逻辑完整，论据充分" },
            "granularity": { "score": 4, "max": 5, "weight": 0.07, "comment": "聚焦1个核心观点" }
          }
        },
        "style_fidelity": {
          "weight": 0.20,
          "score": 18,
          "max": 20,
          "items": {
            "original_tone": { "score": 5, "max": 5, "weight": 0.08, "comment": "现场感强" },
            "metaphor_retention": { "score": 4, "max": 5, "weight": 0.06, "comment": "金句保留完整" },
            "ai_smell_check": { "score": 4, "max": 5, "weight": 0.06, "comment": "无AI味" }
          }
        },
        "info_density": {
          "weight": 0.20,
          "score": 17,
          "max": 20,
          "items": {
            "high_value_ratio": { "score": 4, "max": 5, "weight": 0.08, "comment": "高价值信息占比90%" },
            "reusability": { "score": 4, "max": 5, "weight": 0.07, "comment": "可复用的决策逻辑" },
            "noise_removal": { "score": 5, "max": 5, "weight": 0.05, "comment": "去噪干净" }
          }
        },
        "structural_packaging": {
          "weight": 0.20,
          "score": 16,
          "max": 20,
          "items": {
            "title_quality": { "score": 4, "max": 5, "weight": 0.06, "comment": "问题导向格式" },
            "tags_keywords": { "score": 4, "max": 5, "weight": 0.06, "comment": "标签精准" },
            "reason_quality": { "score": 4, "max": 5, "weight": 0.04, "comment": "适用场景明确" },
            "source_info": { "score": 4, "max": 5, "weight": 0.04, "comment": "信息完整" }
          }
        },
        "length_compliance": {
          "weight": 0.10,
          "score": 9,
          "max": 10,
          "items": {
            "word_count_range": { "score": 5, "max": 5, "weight": 0.06, "comment": "650字，在目标区间" },
            "word_count_label": { "score": 4, "max": 5, "weight": 0.04, "comment": "已标注字数" }
          }
        },
        "slicing_strategy": {
          "weight": 0.05,
          "score": 4,
          "max": 5,
          "items": {
            "coverage": { "score": 4, "max": 5, "weight": 0.03, "comment": "覆盖度95%" },
            "no_redundancy": { "score": 4, "max": 5, "weight": 0.02, "comment": "切片间无重复" }
          }
        }
      },
      "issues": [
        {
          "severity": "minor",
          "dimension": "structural_packaging",
          "item": "title_quality",
          "description": "标题可更精准地采用问题导向格式"
        }
      ]
    }
  ],
  "batch_summary": {
    "average_score": 83,
    "grade_distribution": { "A+": 0, "A": 2, "B+": 5, "B": 6, "C+": 2, "C": 1, "D": 0, "F": 0 },
    "total_chunks": 16,
    "word_count_stats": { "min": 320, "max": 950, "avg": 620, "in_target_range": 12, "in_elastic_range": 3, "out_of_range": 1 },
    "top_issues": [
      { "issue": "上下文依赖词未完全替换", "affected_chunks": ["C003", "C007"], "count": 2 },
      { "issue": "reason字段过于笼统", "affected_chunks": ["C005", "C009", "C012"], "count": 3 }
    ],
    "recommendations": [
      "C003、C007 的上下文依赖词需替换为具体指代",
      "C005、C009、C012 的 reason 字段需补充具体适用场景",
      "C014 字数超出弹性区间，建议拆分"
    ]
  }
}
```

---

## Markdown 输出模板

```markdown
# 知识切片评分报告

## 基本信息
| 项目 | 内容 |
|------|------|
| 来源文档 | {source_doc} |
| 内容类型 | {content_type} |
| 切片总数 | {total_chunks} |
| 评分时间 | {scored_at} |

## 整体概览
**平均分：{average_score} / 100**

| 等级 | 数量 | 占比 |
|------|------|------|
| A+ (95-100) | {count} | {pct}% |
| A (90-94) | {count} | {pct}% |
| B+ (85-89) | {count} | {pct}% |
| B (80-84) | {count} | {pct}% |
| C+ (75-79) | {count} | {pct}% |
| C (70-74) | {count} | {pct}% |
| D (60-69) | {count} | {pct}% |
| F (<60) | {count} | {pct}% |

字数统计：最小 {min} 字 / 最大 {max} 字 / 平均 {avg} 字
目标区间命中率：{in_target_pct}%

## 逐切片评分

### {chunk_id}: {title}
**得分：{total_score} / 100 — 等级：{grade} — 字数：{word_count}**

| 维度 | 得分 | 满分 | 关键评语 |
|------|------|------|----------|
| 独立性与完整性 | {score} | {max} | {comment} |
| 风格保真 | {score} | {max} | {comment} |
| 信息密度与价值 | {score} | {max} | {comment} |
| 结构化封装质量 | {score} | {max} | {comment} |
| 长度合规 | {score} | {max} | {comment} |
| 切分策略 | {score} | {max} | {comment} |

问题：{issues_list}

---
（重复以上结构，每个切片一节）

## 共性问题 Top 3
1. {issue_description} — 影响切片：{chunk_ids}
2. ...
3. ...

## 改进建议
1. {recommendation}
2. ...
3. ...
```

---

## 输出规则

1. **始终同时输出 JSON 和 Markdown**，JSON 在前，Markdown 在后
2. JSON 用代码块包裹，方便程序解析
3. 当切片数量 >10 时，Markdown 报告中只展示得分最低的5个切片的详细评分，其余用汇总表
4. issues 中的 severity 分为：`critical`（影响切片可用性）、`major`（影响切片质量）、`minor`（可优化）
5. batch_summary.recommendations 按优先级排序，最多5条
6. 每个子项的 comment 控制在15字以内
7. 维度六（切分策略）在整组层面评估一次，分数统一应用到每个切片
