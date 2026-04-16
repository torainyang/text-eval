# 输出格式模板 (Output Templates)

评分完成后，同时输出 JSON 结构化数据和 Markdown 可读报告。

---

## JSON 输出 Schema

```json
{
  "meta": {
    "doc_title": "文档标题",
    "original_url": "原文链接",
    "cleaned_url": "清洗稿链接",
    "content_type": "1v1深度访谈 | 圆桌讨论 | 演讲速记 | 会议纪要",
    "original_word_count": 7718,
    "cleaned_word_count": 7200,
    "compression_rate": 0.93,
    "scored_at": "2026-04-16T10:00:00Z"
  },
  "scores": {
    "total": 76,
    "grade": "C+",
    "dimensions": {
      "style_fidelity": {
        "weight": 0.25,
        "score": 19,
        "max": 25,
        "items": {
          "personal_language": { "score": 4, "max": 5, "weight": 0.08, "comment": "比喻和金句保留完整，个别处被书面化" },
          "dialogue_rhythm": { "score": 4, "max": 5, "weight": 0.08, "comment": "节奏自然，语气保持好" },
          "multi_role_balance": { "score": 3, "max": 5, "weight": 0.05, "comment": "提问者风格被过度精简" },
          "minimal_editing": { "score": 4, "max": 5, "weight": 0.04, "comment": "编辑克制，基本遵循最小必要原则" }
        }
      },
      "noise_removal": {
        "weight": 0.25,
        "score": 21,
        "max": 25,
        "items": {
          "filler_words": { "score": 5, "max": 5, "weight": 0.06, "comment": "赘词清理干净" },
          "irrelevant_content": { "score": 4, "max": 5, "weight": 0.05, "comment": "闲谈过滤到位" },
          "asr_correction": { "score": 3, "max": 5, "weight": 0.06, "comment": "部分ASR错误未修正" },
          "grammar_fix": { "score": 4, "max": 5, "weight": 0.04, "comment": "语法基本通顺" },
          "timestamp_cleanup": { "score": 5, "max": 5, "weight": 0.04, "comment": "时间戳完全清理" }
        }
      },
      "structural_org": {
        "weight": 0.20,
        "score": 13,
        "max": 20,
        "items": {
          "chapter_division": { "score": 4, "max": 5, "weight": 0.07, "comment": "章节划分合理" },
          "fragment_consolidation": { "score": 3, "max": 5, "weight": 0.07, "comment": "碎片观点归位不足" },
          "transition_flow": { "score": 3, "max": 5, "weight": 0.06, "comment": "部分过渡生硬" }
        }
      },
      "info_integrity": {
        "weight": 0.15,
        "score": 11,
        "max": 15,
        "items": {
          "key_info_retention": { "score": 4, "max": 5, "weight": 0.08, "comment": "核心信息完整" },
          "compression_rate": { "score": 3, "max": 5, "weight": 0.07, "comment": "保留率93%偏高" }
        }
      },
      "compliance_metadata": {
        "weight": 0.10,
        "score": 8,
        "max": 10,
        "items": {
          "metadata_completeness": { "score": 5, "max": 5, "weight": 0.04, "comment": "元信息完整" },
          "pending_items": { "score": 3, "max": 5, "weight": 0.03, "comment": "待确认项列表有但正文未同步" },
          "format_consistency": { "score": 4, "max": 5, "weight": 0.03, "comment": "格式基本一致" }
        }
      },
      "readability": {
        "weight": 0.05,
        "score": 4,
        "max": 5,
        "items": {
          "fluency": { "score": 4, "max": 5, "weight": 0.03, "comment": "整体流畅" },
          "info_density": { "score": 4, "max": 5, "weight": 0.02, "comment": "信息密度适中" }
        }
      }
    }
  },
  "issues": [
    {
      "severity": "major",
      "dimension": "noise_removal",
      "item": "asr_correction",
      "description": "「阿芙」应统一为「阿福」，已识别但未在正文修正",
      "location": "第三节"
    },
    {
      "severity": "minor",
      "dimension": "info_integrity",
      "item": "compression_rate",
      "description": "保留率93%超出70%-90%标准区间",
      "location": "全文"
    }
  ],
  "recommendations": [
    "将保留率降至85%左右，精简口语过渡和重复表述",
    "已识别的ASR错误应在正文中直接修正或加注",
    "补充章节间过渡语，特别是第一节和第二节之间"
  ]
}
```

---

## Markdown 输出模板

```markdown
# 文档清洗评分报告

## 基本信息
| 项目 | 内容 |
|------|------|
| 文档标题 | {doc_title} |
| 内容类型 | {content_type} |
| 原文字数 | {original_word_count} |
| 清洗字数 | {cleaned_word_count} |
| 保留率 | {compression_rate} |
| 评分时间 | {scored_at} |

## 总评
**总分：{total} / 100 — 等级：{grade}**

{一句话总评}

## 分维度评分

### 一、风格还原 ({style_score}/{style_max})
| 子项 | 得分 | 满分 | 评语 |
|------|------|------|------|
| 个人语言特征保留 | {score}/5 | {weight}% | {comment} |
| 对话节奏与语气 | {score}/5 | {weight}% | {comment} |
| 多角色风格平衡 | {score}/5 | {weight}% | {comment} |
| 最小必要编辑 | {score}/5 | {weight}% | {comment} |

### 二、准确去噪 ({noise_score}/{noise_max})
| 子项 | 得分 | 满分 | 评语 |
|------|------|------|------|
| 口语赘词清理 | {score}/5 | {weight}% | {comment} |
| 闲谈/无关内容过滤 | {score}/5 | {weight}% | {comment} |
| ASR纠错质量 | {score}/5 | {weight}% | {comment} |
| 语法修正 | {score}/5 | {weight}% | {comment} |
| 时间戳清理 | {score}/5 | {weight}% | {comment} |

### 三、结构化处理 ({struct_score}/{struct_max})
| 子项 | 得分 | 满分 | 评语 |
|------|------|------|------|
| 章节划分合理性 | {score}/5 | {weight}% | {comment} |
| 碎片观点逻辑归位 | {score}/5 | {weight}% | {comment} |
| 段落过渡与衔接 | {score}/5 | {weight}% | {comment} |

### 四、信息完整性 ({info_score}/{info_max})
| 子项 | 得分 | 满分 | 评语 |
|------|------|------|------|
| 关键信息保留 | {score}/5 | {weight}% | {comment} |
| 保留率合理性 | {score}/5 | {weight}% | {comment} |

### 五、规范性与元信息 ({comp_score}/{comp_max})
| 子项 | 得分 | 满分 | 评语 |
|------|------|------|------|
| 元信息完整度 | {score}/5 | {weight}% | {comment} |
| 待确认项处理 | {score}/5 | {weight}% | {comment} |
| 格式一致性 | {score}/5 | {weight}% | {comment} |

### 六、可读性 ({read_score}/{read_max})
| 子项 | 得分 | 满分 | 评语 |
|------|------|------|------|
| 整体流畅度 | {score}/5 | {weight}% | {comment} |
| 信息密度适当性 | {score}/5 | {weight}% | {comment} |

## 主要问题
{按严重程度列出具体问题，标注位置}

## 改进建议
{按优先级列出可操作的改进建议}
```

---

## 输出规则

1. **始终同时输出 JSON 和 Markdown**，JSON 在前，Markdown 在后
2. JSON 用代码块包裹，方便程序解析
3. Markdown 报告用于人工阅读和沟通
4. issues 数组中的 severity 分为：`critical`（严重，影响内容准确性）、`major`（重要，影响阅读体验）、`minor`（次要，可优化）
5. recommendations 按优先级排序，最多5条
6. 每个子项的 comment 控制在20字以内，简洁有力
