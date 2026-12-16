# Investing in Manifest

投资 Manifest

Martin Casado, Yoko Li, Peter Levine, Sean Cai · 2026-12-15

Article ID: a16z-2026-12-15-investing-in-manifest · Revision: 1

Source: a16z

Original URL: https://a16z.com/announcement/investing-in-manifest/

Selected: 2026-12-16

Copyright mode: original\_summary\_only

Rights: summary\_only

Original article © its authors and/or rights holders; original summaries and independent analysis only.

No permission to reproduce the full article is claimed. Vocabulary examples are independently written.

Topics: AI 评估, 开发者工具, 可复现性

Selection / summary: 未在每日精选对话取得当天原始 JSON；根据官方原文独立撰写，关注评估任务复用与版本回归。

## Bilingual reading

### p1 (paragraph, order 0)

The authors argue that teams cannot tell whether a new model or agent configuration helps unless they can run consistent evaluations. When each runner needs its own version of the same task, maintaining the measurement becomes a project in itself.

作者认为，要判断新模型或新的智能体配置有没有改善，团队得先能稳定地做对比。如果每套运行框架都要重写同一个测试任务，维护评估本身就会变成一个项目。

### p2 (paragraph, order 1)

Harbor grew out of the infrastructure built for Terminal-Bench. It gives teams a common format for tasks; Manifest’s Harbor Hub adds a shared place to coordinate runs and inspect results. a16z announced that it is co-leading the seed round.

Harbor 源自 Terminal-Bench 所需的运行基础设施，让团队用共同格式描述任务。Manifest 的 Harbor Hub 再提供一个协同管理运行与查看结果的地方。a16z 宣布共同领投其种子轮。

### p3 (paragraph, order 2)

Portability can remove duplicated setup, but a portable task still needs to measure something users value. The format reduces the cost of repeating an evaluation; it does not settle what counts as a useful result.

任务可移植能减少重复搭建，但它仍须衡量用户真正重视的东西。统一格式降低了重复评估的成本，并不能替团队决定什么结果才有用。

## Analysis

Manifest 的价值主张是把测试任务从专用运行框架里解耦，让团队可以在不同配置上复用任务，再把运行和结果管理集中起来。格式兼容与结果可比是两件事。
- {
  "en": "The Terminal-Bench team had already built machinery to execute its own evaluations. Packaging that machinery for others turned a tool built for one benchmark into a reusable framework.",
  "zh": "Terminal-Bench 团队原本就要为自己的评估搭建运行环境。把这部分做成其他团队也能用的工具，才让单一基准的基础设施变成可复用框架。"
}
- {
  "en": "The article describes enterprise and lab adoption of Harbor Hub, but does not report a controlled comparison of integration time, repeatability, or cost.",
  "zh": "文章提到企业与实验室使用 Harbor Hub，但未公布可对照的接入时长、复现效果或成本。"
}

### discussion

- {
  "en": "A common task format changes the integration burden. Each team can maintain a task definition and runner integration separately, provided both support the same assumptions.",
  "zh": "共同格式改变了集成成本的分布。只要双方支持相同假设，团队可以分别维护任务定义和运行框架的适配，而不是为每一对组合重写。"
}
- {
  "en": "For a product team, saved run histories can make a release decision easier to explain: what improved, what broke, and which results changed only because the environment changed.",
  "zh": "对产品团队来说，保留运行历史能让发布决策更容易解释：哪些能力改善了，哪些退步了，哪些变化其实来自测试环境。"
}
- 先选一小组真实产品任务，固定数据与评分规则，比较同一配置重复运行的波动，再比较新旧版本。如果版本差异还不如重复运行的波动大，先解决测量问题，不急着据此发布。

### limitations

{
  "en": "Runner settings, data versions and trial variability can all shift scores even when the task definition is identical. A shared format alone does not establish equivalence.",
  "zh": "即使任务定义完全相同，运行设置、数据版本和运行波动也会改变分数。格式相同不能证明结果等价。"
}

{
  "en": "The adoption and usage figures come from an investor announcement. They do not measure the accuracy of the tests or how well scores predict production outcomes.",
  "zh": "采用情况与用量数据来自投资公告，不能说明测试有多准确，也不能说明分数能否预测实际生产效果。"
}

### independent judgment

先选一小组真实产品任务，固定数据与评分规则，比较同一配置重复运行的波动，再比较新旧版本。如果版本差异还不如重复运行的波动大，先解决测量问题，不急着据此发布。

## Vocabulary

### reinforcement

/ˌriː.ɪnˈfɔːrs.mənt/ · noun

强化（强化学习中）

ID: up-dd8cf9ef17c471b1ca36e27f · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): Reinforcement learning relies on feedback while a policy is being learned.

强化学习在策略学习过程中依赖反馈。

### assessment

/əˈses.mənt/ · noun

结果评估

ID: up-ec1d9e1ef86b7a332afc817a · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The same assessment was used for both versions.

两个版本使用同一套评估。

### reward

/rɪˈwɔːrd/ · noun

奖励信号

ID: up-2dcfb226dc46f4454117c4ee · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): A reward can miss qualities that users care about.

奖励信号可能遗漏用户看重的质量。

### iterate

/ˈɪt̬.ə.reɪt/ · verb

反复改进

ID: up-19fc226500502eee4e02369d · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The team can iterate without rewriting the test set.

团队不必重写测试集就能迭代。

### harness

/ˈhɑːr.nəs/ · noun

智能体运行框架

ID: up-477990706450e23940b1bcdb · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The new harness changed how the agent received its tools.

新的运行框架改变了智能体获取工具的方式。

### vendor

/ˈven.dɚ/ · noun

供应商

ID: up-bc216f9d8a7a12e8766a399b · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The data vendor delivered an updated test set.

数据供应商交付了更新后的测试集。

### sophisticated

/səˈfɪs.tə.keɪ.t̬ɪd/ · adjective

复杂精密的

ID: up-ef950f88c1805944a628af47 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): Even a sophisticated dashboard can hide missing data.

即使是复杂精密的仪表盘，也可能掩盖数据缺失。

### infrastructure

/ˈɪn.frəˌstrʌk.tʃɚ/ · noun

运行基础设施

ID: up-d1927c42a9d36ca02ab0676b · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): Both teams share the infrastructure for scheduled tests.

两个团队共用定时测试的运行基础设施。

### benchmark

/ˈbentʃ.mɑːrk/ · noun

基准测试

ID: up-d002acbce9f373fc6c305327 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The benchmark covers everyday tasks but not every edge case.

这套基准覆盖常见任务，但没有囊括所有边界情况。

### framework

/ˈfreɪm.wɝːk/ · noun

通用框架

ID: up-f6293c69d8edb9ccf56faca4 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): A shared framework lets teams reuse test definitions.

共用框架让各团队能复用测试定义。

### collaborate

/kəˈlæb.ə.reɪt/ · verb

协作

ID: up-0cd88276c1d27d6d85124cf8 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): Reviewers and developers collaborate on failure triage.

审核人员和开发人员一起归类失败案例。

### rollout

/ˈroʊlˌaʊt/ · noun

智能体执行轨迹

ID: up-7da9e11360cb337f9186350e · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): A single rollout showed where the agent gave up.

一条执行轨迹显示了智能体在哪一步放弃。

## Complete provenance and extensions

```json
{
  "upstream_snapshot": {
    "schema_version": "1.0.0",
    "id": "a16z-2026-12-15-investing-in-manifest",
    "source": {
      "name": "a16z",
      "domain": "a16z.com",
      "language": "en"
    },
    "title": "Investing in Manifest",
    "author": [
      "Martin Casado",
      "Yoko Li",
      "Peter Levine",
      "Sean Cai"
    ],
    "published_at": "2026-12-15",
    "selected_at": "2026-12-16",
    "url": "https://a16z.com/announcement/investing-in-manifest/",
    "topics": [
      "AI 评估",
      "开发者工具",
      "可复现性"
    ],
    "selection_reason": "未在每日精选对话取得当天原始 JSON；根据官方原文独立撰写，关注评估任务复用与版本回归。",
    "segments": [
      {
        "id": "p1",
        "en": "The authors argue that teams cannot tell whether a new model or agent configuration helps unless they can run consistent evaluations. When each runner needs its own version of the same task, maintaining the measurement becomes a project in itself.",
        "zh": "作者认为，要判断新模型或新的智能体配置有没有改善，团队得先能稳定地做对比。如果每套运行框架都要重写同一个测试任务，维护评估本身就会变成一个项目。"
      },
      {
        "id": "p2",
        "en": "Harbor grew out of the infrastructure built for Terminal-Bench. It gives teams a common format for tasks; Manifest’s Harbor Hub adds a shared place to coordinate runs and inspect results. a16z announced that it is co-leading the seed round.",
        "zh": "Harbor 源自 Terminal-Bench 所需的运行基础设施，让团队用共同格式描述任务。Manifest 的 Harbor Hub 再提供一个协同管理运行与查看结果的地方。a16z 宣布共同领投其种子轮。"
      },
      {
        "id": "p3",
        "en": "Portability can remove duplicated setup, but a portable task still needs to measure something users value. The format reduces the cost of repeating an evaluation; it does not settle what counts as a useful result.",
        "zh": "任务可移植能减少重复搭建，但它仍须衡量用户真正重视的东西。统一格式降低了重复评估的成本，并不能替团队决定什么结果才有用。"
      }
    ],
    "analysis": {
      "core_thesis": "Manifest 的价值主张是把测试任务从专用运行框架里解耦，让团队可以在不同配置上复用任务，再把运行和结果管理集中起来。格式兼容与结果可比是两件事。",
      "supporting_evidence": [
        {
          "en": "The Terminal-Bench team had already built machinery to execute its own evaluations. Packaging that machinery for others turned a tool built for one benchmark into a reusable framework.",
          "zh": "Terminal-Bench 团队原本就要为自己的评估搭建运行环境。把这部分做成其他团队也能用的工具，才让单一基准的基础设施变成可复用框架。"
        },
        {
          "en": "The article describes enterprise and lab adoption of Harbor Hub, but does not report a controlled comparison of integration time, repeatability, or cost.",
          "zh": "文章提到企业与实验室使用 Harbor Hub，但未公布可对照的接入时长、复现效果或成本。"
        }
      ],
      "industry_significance": [
        {
          "en": "A common task format changes the integration burden. Each team can maintain a task definition and runner integration separately, provided both support the same assumptions.",
          "zh": "共同格式改变了集成成本的分布。只要双方支持相同假设，团队可以分别维护任务定义和运行框架的适配，而不是为每一对组合重写。"
        },
        {
          "en": "For a product team, saved run histories can make a release decision easier to explain: what improved, what broke, and which results changed only because the environment changed.",
          "zh": "对产品团队来说，保留运行历史能让发布决策更容易解释：哪些能力改善了，哪些退步了，哪些变化其实来自测试环境。"
        }
      ],
      "limitations": [
        {
          "en": "Runner settings, data versions and trial variability can all shift scores even when the task definition is identical. A shared format alone does not establish equivalence.",
          "zh": "即使任务定义完全相同，运行设置、数据版本和运行波动也会改变分数。格式相同不能证明结果等价。"
        },
        {
          "en": "The adoption and usage figures come from an investor announcement. They do not measure the accuracy of the tests or how well scores predict production outcomes.",
          "zh": "采用情况与用量数据来自投资公告，不能说明测试有多准确，也不能说明分数能否预测实际生产效果。"
        }
      ],
      "independent_judgment": "先选一小组真实产品任务，固定数据与评分规则，比较同一配置重复运行的波动，再比较新旧版本。如果版本差异还不如重复运行的波动大，先解决测量问题，不急着据此发布。",
      "judgment_en": "Begin with a small set of real product tasks. Fix the data and scoring rules, then measure variation across repeated runs before comparing versions. If the version difference is smaller than ordinary run-to-run variation, fix the measurement before using it as a release gate."
    },
    "vocabulary": [
      {
        "term": "reinforcement",
        "phonetic": "/ˌriː.ɪnˈfɔːrs.mənt/",
        "part_of_speech": "noun",
        "meaning_zh": "强化（强化学习中）",
        "example_en": "Reinforcement learning relies on feedback while a policy is being learned.",
        "example_zh": "强化学习在策略学习过程中依赖反馈。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/reinforcement"
      },
      {
        "term": "assessment",
        "phonetic": "/əˈses.mənt/",
        "part_of_speech": "noun",
        "meaning_zh": "结果评估",
        "example_en": "The same assessment was used for both versions.",
        "example_zh": "两个版本使用同一套评估。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/assessment"
      },
      {
        "term": "reward",
        "phonetic": "/rɪˈwɔːrd/",
        "part_of_speech": "noun",
        "meaning_zh": "奖励信号",
        "example_en": "A reward can miss qualities that users care about.",
        "example_zh": "奖励信号可能遗漏用户看重的质量。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/reward"
      },
      {
        "term": "iterate",
        "phonetic": "/ˈɪt̬.ə.reɪt/",
        "part_of_speech": "verb",
        "meaning_zh": "反复改进",
        "example_en": "The team can iterate without rewriting the test set.",
        "example_zh": "团队不必重写测试集就能迭代。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/iterate"
      },
      {
        "term": "harness",
        "phonetic": "/ˈhɑːr.nəs/",
        "part_of_speech": "noun",
        "meaning_zh": "智能体运行框架",
        "example_en": "The new harness changed how the agent received its tools.",
        "example_zh": "新的运行框架改变了智能体获取工具的方式。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/harness"
      },
      {
        "term": "vendor",
        "phonetic": "/ˈven.dɚ/",
        "part_of_speech": "noun",
        "meaning_zh": "供应商",
        "example_en": "The data vendor delivered an updated test set.",
        "example_zh": "数据供应商交付了更新后的测试集。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/vendor"
      },
      {
        "term": "sophisticated",
        "phonetic": "/səˈfɪs.tə.keɪ.t̬ɪd/",
        "part_of_speech": "adjective",
        "meaning_zh": "复杂精密的",
        "example_en": "Even a sophisticated dashboard can hide missing data.",
        "example_zh": "即使是复杂精密的仪表盘，也可能掩盖数据缺失。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/sophisticated"
      },
      {
        "term": "infrastructure",
        "phonetic": "/ˈɪn.frəˌstrʌk.tʃɚ/",
        "part_of_speech": "noun",
        "meaning_zh": "运行基础设施",
        "example_en": "Both teams share the infrastructure for scheduled tests.",
        "example_zh": "两个团队共用定时测试的运行基础设施。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/infrastructure"
      },
      {
        "term": "benchmark",
        "phonetic": "/ˈbentʃ.mɑːrk/",
        "part_of_speech": "noun",
        "meaning_zh": "基准测试",
        "example_en": "The benchmark covers everyday tasks but not every edge case.",
        "example_zh": "这套基准覆盖常见任务，但没有囊括所有边界情况。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/benchmark"
      },
      {
        "term": "framework",
        "phonetic": "/ˈfreɪm.wɝːk/",
        "part_of_speech": "noun",
        "meaning_zh": "通用框架",
        "example_en": "A shared framework lets teams reuse test definitions.",
        "example_zh": "共用框架让各团队能复用测试定义。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/framework"
      },
      {
        "term": "collaborate",
        "phonetic": "/kəˈlæb.ə.reɪt/",
        "part_of_speech": "verb",
        "meaning_zh": "协作",
        "example_en": "Reviewers and developers collaborate on failure triage.",
        "example_zh": "审核人员和开发人员一起归类失败案例。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/collaborate"
      },
      {
        "term": "rollout",
        "phonetic": "/ˈroʊlˌaʊt/",
        "part_of_speech": "noun",
        "meaning_zh": "智能体执行轨迹",
        "example_en": "A single rollout showed where the agent gave up.",
        "example_zh": "一条执行轨迹显示了智能体在哪一步放弃。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/rollout"
      }
    ],
    "copyright_mode": "original_summary_only"
  },
  "upstream_title_zh": "投资 Manifest"
}
```
