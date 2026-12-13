# Charts of the Week: Agents Pay In Cache

每周图表：AI 智能体靠缓存降成本

Moses Sternstein · 2026-12-11

Article ID: a16z-charts-of-the-week-agents-pay-in-cache · Revision: 1

Source: a16z

Original URL: https://www.a16z.news/p/charts-of-the-week-agents-take-cache

Selected: 2026-12-13

Copyright mode: original\_summary\_only

Rights: summary\_only

Original article © its author and/or rights holders; original summaries and independent analysis only.

No permission to reproduce the full article is claimed. Vocabulary examples are independently written.

Topics: AI economics, Prompt caching, Labor markets

Selection / summary: 通过缓存、营收和就业三组图表，练习区分总量、单价与结果，以及样本关联与因果结论。

## Bilingual reading

### p1 (paragraph, order 0)

The issue argues that cheap repeated input, not simply cheaper models, makes long-running agents more practical. In OpenRouter’s sample, keys classified as agentic use far more tokens than human-classified keys. They also retrieve a much larger portion of their input from cache, allowing token volume to rise faster than the share of spending.

本期认为，让长流程智能体更可行的，不只是模型降价，还有可低价重用的输入。在 OpenRouter 的样本中，被归为智能体的 API 密钥消耗更多 token，输入也更常来自缓存。因此，用量占比可以上升得比支出占比更快。

### p2 (paragraph, order 1)

The newsletter also discusses a JPMorganChase small-business study. Revenue rose faster among observed AI adopters than in the comparison group, but expenses also rose. The later-adopting cohort showed a larger lift in the reported window, without establishing why.

周报也讨论了摩根大通的一项小企业研究。样本中，AI 采用者比对照组营收增长更快，支出也有所上升。较晚采用的一批企业在观察期内涨幅更明显，但原因尚不能从数据中确定。

### p3 (paragraph, order 2)

The labor sections distinguish difficulty getting a first job from unemployment across the economy. The author considers whether a flood of AI-assisted applications makes conventional signals less informative, and notes that slow hiring can coexist with low unemployment when departures and workforce growth are also low.

就业部分区分了首份工作的求职难度与整体失业率。作者讨论了大量 AI 辅助申请是否削弱传统筛选信号，也指出离职较少、劳动力增长较慢时，招聘清淡与低失业率可以同时出现。

## Analysis

同一个总量趋势可能由不同机制推动。智能体 token 增长，既要看缓存如何改变单次任务成本，也要看任务是否真的完成；采用 AI 的营收提升或招聘指标变化，同样不能脱离样本和口径。
- {
  "en": "The newsletter reports OpenRouter's estimates of roughly 93% cache reads for agentic input tokens and roughly 28% for human input tokens. These are input-token proportions within that dataset, not hit rates per request or a census of all models.",
  "zh": "周报转述 OpenRouter 的估计：智能体输入 token 约 93% 来自缓存，人类输入约 28%。分母是该样本的输入 token，不是请求次数，也不是全行业普查。"
}
- {
  "en": "The small-business comparison shows why revenue is an incomplete measure: expenses rose too. The recruitment discussion likewise offers a possible mechanism, not a way to isolate AI from changes in vacancies, screening policy, or workforce turnover.",
  "zh": "小企业对比说明，仅看营收会漏掉支出同步增长。招聘段落也只是提供一个机制假说，不能把 AI 的影响与岗位减少、筛选规则变化或人员流动下降分离开来。"
}

### discussion

- {
  "en": "Cheaper cached input can expand which workflows are affordable even while pulling down the blended price per token. Changing the mix of workloads can therefore make the aggregate price fall without implying a loss of demand for every service.",
  "zh": "缓存输入更便宜，可能让原本太贵的流程变得可负担，同时拉低混合 token 均价。工作负载结构变化就能压低总均价，不必然意味着每一类服务的需求都变弱。"
}
- 我更关心每个验收通过的任务花了多少钱。对比两组相同任务时，会把新输入、缓存输入、输出和重试分开计费，再检查完成率。否则平均 token 变便宜，可能只是重复输入变多，无法回答产品是否更划算。

### limitations

{
  "en": "OpenRouter's key classification and traffic are not representative of every deployment. GPU rental snapshots and token prices measure different things; the newsletter itself cautions against treating their ratio as a market-wide conclusion. The business and labor sections discuss separate datasets, not a shared causal experiment.",
  "zh": "OpenRouter 的密钥分类和流量不能代表所有部署。GPU 租赁报价与 token 价格衡量的是不同事物；作者也提醒，不应凭两者的对比推断整个市场。小企业和就业段落使用的是不同数据，不属于同一个因果试验。"
}

### independent judgment

我更关心每个验收通过的任务花了多少钱。对比两组相同任务时，会把新输入、缓存输入、输出和重试分开计费，再检查完成率。否则平均 token 变便宜，可能只是重复输入变多，无法回答产品是否更划算。

## Vocabulary

### representative

/ˌrep.rɪˈzen.t̬ə.t̬ɪv/ · adjective

具有代表性的

ID: up-015bfdfa016cfba28148dbad · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The beta group was not representative of paying customers.

内测人群不能代表付费客户。

### salient

/ˈseɪ.li.ənt/ · adjective

最值得注意的

ID: up-0ee3dfac09588abe830106a8 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The salient change was a drop in retries.

最值得注意的是重试减少了。

### inflection

/ɪnˈflek.ʃən/ · noun

趋势转折

ID: up-0a102b9f9830d65cca97acb5 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The launch marked an inflection in weekly traffic.

这次上线标志着每周流量的转折。

### determinant

/dɪˈtɝː.mɪ.nənt/ · noun

决定因素

ID: up-8f82fd73772848cf6a388e33 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): Delivery speed was the main determinant of repeat orders.

配送速度是复购的主要决定因素。

### feasible

/ˈfiː.zə.bəl/ · adjective

经济上可行的

ID: up-1a68c3f1cc2ba00deb24bafe · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): Sharing the tool made the trial financially feasible.

共用这套工具让试验在成本上可行。

### enduring

/ɪnˈdʊr.ɪŋ/ · adjective

持久的

ID: up-591a9aaf0e27e26f74548687 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): Clear documentation proved to be an enduring advantage.

清晰的文档成了长期优势。

### prohibitively

/proʊˈhɪb.ə.t̬ɪv.li/ · adverb

高到难以承担地

ID: up-9acebbf37758ce21bcffb764 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): Rendering every preview anew was prohibitively expensive.

每次都重新渲染预览，成本高到难以承担。

### cache

/kæʃ/ · noun

缓存

ID: up-447369984276c4eb2ca5d841 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The app reads the thumbnails from a local cache.

应用从本地缓存读取缩略图。

### commensurate

/kəˈmen.sjɚ.ət/ · adjective

相称的

ID: up-9e179e2f45f599ac2d44ae33 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): Higher spending did not produce a commensurate gain in quality.

支出增加了，但质量没有相称地提高。

### attributable

/əˈtrɪb.jə.t̬ə.bəl/ · adjective

可归因于的

ID: up-c2c28f234e1576b90d865269 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): Part of the savings was attributable to fewer manual checks.

部分节省可归因于人工复核次数减少。

### adoption

/əˈdɑːp.ʃən/ · noun

采用

ID: up-d9b3a004d28bda641a1bf67a · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): Adoption increased after setup took less time.

设置时间缩短后，采用率提高了。

### cumulative

/ˈkjuː.mjə.lə.t̬ɪv/ · adjective

累计的

ID: up-f0cc3a5d5abe1f0eb261ac4c · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The report tracked cumulative savings over six months.

报告跟踪了六个月的累计节省。

### cohort

/ˈkoʊ.hɔːrt/ · noun

同批观察组

ID: up-322a3fc358a7c2b166a527ee · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The July cohort renewed less often than the June cohort.

七月这一批用户的续订频率低于六月那一批。

### malaise

/məlˈeɪz/ · noun

持续低迷

ID: up-fb23ffc41f642b45e21bee4e · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The hiring malaise was most visible in junior roles.

招聘低迷在初级岗位上最明显。

## Complete provenance and extensions

```json
{
  "upstream_snapshot": {
    "schema_version": "1.0.0",
    "id": "a16z-charts-of-the-week-agents-pay-in-cache",
    "source": {
      "name": "a16z",
      "domain": "www.a16z.news",
      "language": "en"
    },
    "title": "Charts of the Week: Agents Pay In Cache",
    "author": [
      "Moses Sternstein"
    ],
    "published_at": "2026-12-11",
    "selected_at": "2026-12-13",
    "url": "https://www.a16z.news/p/charts-of-the-week-agents-take-cache",
    "topics": [
      "AI economics",
      "Prompt caching",
      "Labor markets"
    ],
    "selection_reason": "通过缓存、营收和就业三组图表，练习区分总量、单价与结果，以及样本关联与因果结论。",
    "segments": [
      {
        "id": "p1",
        "en": "The issue argues that cheap repeated input, not simply cheaper models, makes long-running agents more practical. In OpenRouter’s sample, keys classified as agentic use far more tokens than human-classified keys. They also retrieve a much larger portion of their input from cache, allowing token volume to rise faster than the share of spending.",
        "zh": "本期认为，让长流程智能体更可行的，不只是模型降价，还有可低价重用的输入。在 OpenRouter 的样本中，被归为智能体的 API 密钥消耗更多 token，输入也更常来自缓存。因此，用量占比可以上升得比支出占比更快。"
      },
      {
        "id": "p2",
        "en": "The newsletter also discusses a JPMorganChase small-business study. Revenue rose faster among observed AI adopters than in the comparison group, but expenses also rose. The later-adopting cohort showed a larger lift in the reported window, without establishing why.",
        "zh": "周报也讨论了摩根大通的一项小企业研究。样本中，AI 采用者比对照组营收增长更快，支出也有所上升。较晚采用的一批企业在观察期内涨幅更明显，但原因尚不能从数据中确定。"
      },
      {
        "id": "p3",
        "en": "The labor sections distinguish difficulty getting a first job from unemployment across the economy. The author considers whether a flood of AI-assisted applications makes conventional signals less informative, and notes that slow hiring can coexist with low unemployment when departures and workforce growth are also low.",
        "zh": "就业部分区分了首份工作的求职难度与整体失业率。作者讨论了大量 AI 辅助申请是否削弱传统筛选信号，也指出离职较少、劳动力增长较慢时，招聘清淡与低失业率可以同时出现。"
      }
    ],
    "analysis": {
      "core_thesis": "同一个总量趋势可能由不同机制推动。智能体 token 增长，既要看缓存如何改变单次任务成本，也要看任务是否真的完成；采用 AI 的营收提升或招聘指标变化，同样不能脱离样本和口径。",
      "supporting_evidence": [
        {
          "en": "The newsletter reports OpenRouter's estimates of roughly 93% cache reads for agentic input tokens and roughly 28% for human input tokens. These are input-token proportions within that dataset, not hit rates per request or a census of all models.",
          "zh": "周报转述 OpenRouter 的估计：智能体输入 token 约 93% 来自缓存，人类输入约 28%。分母是该样本的输入 token，不是请求次数，也不是全行业普查。"
        },
        {
          "en": "The small-business comparison shows why revenue is an incomplete measure: expenses rose too. The recruitment discussion likewise offers a possible mechanism, not a way to isolate AI from changes in vacancies, screening policy, or workforce turnover.",
          "zh": "小企业对比说明，仅看营收会漏掉支出同步增长。招聘段落也只是提供一个机制假说，不能把 AI 的影响与岗位减少、筛选规则变化或人员流动下降分离开来。"
        }
      ],
      "industry_significance": [
        {
          "en": "Cheaper cached input can expand which workflows are affordable even while pulling down the blended price per token. Changing the mix of workloads can therefore make the aggregate price fall without implying a loss of demand for every service.",
          "zh": "缓存输入更便宜，可能让原本太贵的流程变得可负担，同时拉低混合 token 均价。工作负载结构变化就能压低总均价，不必然意味着每一类服务的需求都变弱。"
        }
      ],
      "limitations": [
        {
          "en": "OpenRouter's key classification and traffic are not representative of every deployment. GPU rental snapshots and token prices measure different things; the newsletter itself cautions against treating their ratio as a market-wide conclusion. The business and labor sections discuss separate datasets, not a shared causal experiment.",
          "zh": "OpenRouter 的密钥分类和流量不能代表所有部署。GPU 租赁报价与 token 价格衡量的是不同事物；作者也提醒，不应凭两者的对比推断整个市场。小企业和就业段落使用的是不同数据，不属于同一个因果试验。"
        }
      ],
      "independent_judgment": "我更关心每个验收通过的任务花了多少钱。对比两组相同任务时，会把新输入、缓存输入、输出和重试分开计费，再检查完成率。否则平均 token 变便宜，可能只是重复输入变多，无法回答产品是否更划算。",
      "judgment_en": "I would track cost per accepted outcome. For the same set of tasks, separate fresh input, cached input, output, and retries, then compare completion rates. Otherwise a lower blended price may only tell you that more input was repeated."
    },
    "vocabulary": [
      {
        "term": "representative",
        "phonetic": "/ˌrep.rɪˈzen.t̬ə.t̬ɪv/",
        "part_of_speech": "adjective",
        "meaning_zh": "具有代表性的",
        "example_en": "The beta group was not representative of paying customers.",
        "example_zh": "内测人群不能代表付费客户。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/representative"
      },
      {
        "term": "salient",
        "phonetic": "/ˈseɪ.li.ənt/",
        "part_of_speech": "adjective",
        "meaning_zh": "最值得注意的",
        "example_en": "The salient change was a drop in retries.",
        "example_zh": "最值得注意的是重试减少了。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/salient"
      },
      {
        "term": "inflection",
        "phonetic": "/ɪnˈflek.ʃən/",
        "part_of_speech": "noun",
        "meaning_zh": "趋势转折",
        "example_en": "The launch marked an inflection in weekly traffic.",
        "example_zh": "这次上线标志着每周流量的转折。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/inflection"
      },
      {
        "term": "determinant",
        "phonetic": "/dɪˈtɝː.mɪ.nənt/",
        "part_of_speech": "noun",
        "meaning_zh": "决定因素",
        "example_en": "Delivery speed was the main determinant of repeat orders.",
        "example_zh": "配送速度是复购的主要决定因素。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/determinant"
      },
      {
        "term": "feasible",
        "phonetic": "/ˈfiː.zə.bəl/",
        "part_of_speech": "adjective",
        "meaning_zh": "经济上可行的",
        "example_en": "Sharing the tool made the trial financially feasible.",
        "example_zh": "共用这套工具让试验在成本上可行。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/feasible"
      },
      {
        "term": "enduring",
        "phonetic": "/ɪnˈdʊr.ɪŋ/",
        "part_of_speech": "adjective",
        "meaning_zh": "持久的",
        "example_en": "Clear documentation proved to be an enduring advantage.",
        "example_zh": "清晰的文档成了长期优势。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/enduring"
      },
      {
        "term": "prohibitively",
        "phonetic": "/proʊˈhɪb.ə.t̬ɪv.li/",
        "part_of_speech": "adverb",
        "meaning_zh": "高到难以承担地",
        "example_en": "Rendering every preview anew was prohibitively expensive.",
        "example_zh": "每次都重新渲染预览，成本高到难以承担。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/prohibitively"
      },
      {
        "term": "cache",
        "phonetic": "/kæʃ/",
        "part_of_speech": "noun",
        "meaning_zh": "缓存",
        "example_en": "The app reads the thumbnails from a local cache.",
        "example_zh": "应用从本地缓存读取缩略图。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/cache"
      },
      {
        "term": "commensurate",
        "phonetic": "/kəˈmen.sjɚ.ət/",
        "part_of_speech": "adjective",
        "meaning_zh": "相称的",
        "example_en": "Higher spending did not produce a commensurate gain in quality.",
        "example_zh": "支出增加了，但质量没有相称地提高。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/commensurate"
      },
      {
        "term": "attributable",
        "phonetic": "/əˈtrɪb.jə.t̬ə.bəl/",
        "part_of_speech": "adjective",
        "meaning_zh": "可归因于的",
        "example_en": "Part of the savings was attributable to fewer manual checks.",
        "example_zh": "部分节省可归因于人工复核次数减少。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/attributable"
      },
      {
        "term": "adoption",
        "phonetic": "/əˈdɑːp.ʃən/",
        "part_of_speech": "noun",
        "meaning_zh": "采用",
        "example_en": "Adoption increased after setup took less time.",
        "example_zh": "设置时间缩短后，采用率提高了。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/adoption"
      },
      {
        "term": "cumulative",
        "phonetic": "/ˈkjuː.mjə.lə.t̬ɪv/",
        "part_of_speech": "adjective",
        "meaning_zh": "累计的",
        "example_en": "The report tracked cumulative savings over six months.",
        "example_zh": "报告跟踪了六个月的累计节省。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/cumulative"
      },
      {
        "term": "cohort",
        "phonetic": "/ˈkoʊ.hɔːrt/",
        "part_of_speech": "noun",
        "meaning_zh": "同批观察组",
        "example_en": "The July cohort renewed less often than the June cohort.",
        "example_zh": "七月这一批用户的续订频率低于六月那一批。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/cohort"
      },
      {
        "term": "malaise",
        "phonetic": "/məlˈeɪz/",
        "part_of_speech": "noun",
        "meaning_zh": "持续低迷",
        "example_en": "The hiring malaise was most visible in junior roles.",
        "example_zh": "招聘低迷在初级岗位上最明显。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/malaise"
      }
    ],
    "copyright_mode": "original_summary_only"
  },
  "upstream_title_zh": "每周图表：AI 智能体靠缓存降成本"
}
```
