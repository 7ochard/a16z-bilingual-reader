# Whose Revenue Is It? Tokens, Credits and Revenue Recognition in the Age of AI

营收是谁的？AI 时代的 Token、积分与营收确认

Ivan Makarov, David Borecky · 2026-12-09

Article ID: a16z-whose-revenue-is-it-tokens-credits-and-revenue-recognition-in-the-age-of-ai · Revision: 1

Source: a16z

Original URL: https://a16z.com/whose-revenue-is-it-tokens-credits-and-revenue-recognition-in-the-age-of-ai/

Selected: 2026-12-10

Copyright mode: original\_summary\_only

Rights: summary\_only

Original article © its authors and/or rights holders; original summaries and independent analysis only.

No permission to reproduce the full article is claimed. Vocabulary examples are independently written.

Topics: AI monetization, Revenue recognition, Usage-based pricing

Selection / summary: 同样的客户付款额不一定对应同样的营收。本文用分销、模型转售和预付点数三个场景，解释 AI 产品设计如何改变营收数字的含义。

## Bilingual reading

### p1 (paragraph, order 0)

An AI company’s cash receipts are not a reliable guide to the size of its business. A company may collect the full payment from a user while keeping only a fee, or it may sell and stand behind a complete service that incorporates an outside model. The authors ask readers to distinguish these possibilities before comparing reported revenue.

AI 公司收到了多少钱，不等于它的业务规模有多大。公司可能代收用户的全款、只赚服务费，也可能把外部模型作为投入，向用户交付并负责一项完整服务。作者建议，在比较营收之前，先分清公司卖的是什么。

### p2 (paragraph, order 1)

Distribution makes the distinction concrete. A marketplace can handle the billing while the software company still sells to the end user. A reseller, by contrast, may buy from the software company and negotiate a separate deal with its own customer. In the latter case, the downstream price is not the software company’s selling price.

分销是一个直观例子。交易平台可以代收款，但软件公司仍可能直接向最终用户销售。经销商则可能先向软件公司采购，再自行与客户谈价签约。后一种情况下，经销商卖给用户的价格并不是软件公司的售价。

### p3 (paragraph, order 2)

Credits create a product-level unit that need not match the model supplier’s token meter. That gives a product team more freedom to change suppliers or decide what an action should cost. But collecting money upfront, using up a credit, and providing the service are different events. The timing question turns on the promise made to the customer rather than the name of the billing unit.

产品积分不必与模型供应商的 token 计量一一对应，因此团队更容易切换模型，也能独立给某个操作定价。但预收款、扣积分和交付服务是三件事。何时确认营收，取决于公司承诺提供什么，而不是计费单位叫什么。

### p4 (paragraph, order 3)

The article recommends making the composition of revenue visible to investors. A recurring access fee, a committed amount of usage, optional consumption, and a one-off charge tell different stories about how reliably sales will repeat. Changing how those figures are combined can make growth appear stronger without changing the customer relationship.

作者建议让投资人看见营收构成。固定订阅费、客户承诺的用量、没有承诺的临时消耗和一次性收费，对未来收入能否持续的解释各不相同。换一种加总方式就可能让增长看起来更强，却没有改变客户关系。

## Analysis

AI 营收要回答三件不同的事：企业交付什么、其中多少属于自己、何时履约。收款路径、套餐名称和计费界面都不能替代这三项判断。
- {
  "en": "The article places a managed product and a model menu at opposite ends: the first company can replace the underlying input and remedies failures itself, while the second mainly connects buyers to named providers. Pricing discretion alone does not settle the distinction.",
  "zh": "文章把托管产品和模型菜单放在光谱两端：前者可替换底层投入并承担故障补救；后者主要帮买家找到指定供应商。仅凭能不能定价，还不能判断企业控制了哪一项服务。"
}
- {
  "en": "A prepaid credit pack illustrates the gap between billing and delivery. The size of a balance does not show whether the customer bought continuing access or specific units of output. An expiration date introduces an additional question about unused credits.",
  "zh": "预付点数包显示了收费与履约的间隔。余额大小不能说明客户买的是持续可用的服务，还是特定数量的输出；有到期日时，还要单独看未使用点数。"
}

### discussion

- {
  "en": "Usage revenue is partly an instrumentation question. The product team has to distinguish payment, entitlement, and fulfilled usage in its records; a ledger that stores only ‘credits remaining’ is too coarse to explain shifts in margins or customer behavior.",
  "zh": "按量营收不只是财务问题，也是产品计量问题。产品团队需要区分付款、可用额度和实际交付。只保存「还剩多少点」的系统，既难解释毛利变化，也难识别用户行为。"
}
- 我会先用「一次失败请求」检验产品边界：谁接单、谁能换模型、谁负责退款或重做？这能暴露合同、客服与系统记录之间的矛盾，但不能替代会计判断。做业务分析时，再分别看收款、交付与扣除模型成本后的贡献；三条曲线比一个放大的营收数字更有解释力。

### limitations

{
  "en": "This is a venture-finance essay built around illustrative contracts, not comparative evidence that gross reporting improves business outcomes. The authors write as investors and explicitly do not offer accounting advice. Bundled promises and unused balances require contract-specific judgments under applicable standards.",
  "zh": "这是一篇用假设合同讲解概念的风投财务文章，没有比较研究证明总额列报会改善业务结果。作者从投资方出发，也明确不提供会计建议。捆绑承诺和未使用余额应结合具体合同及适用准则判断。"
}

### independent judgment

我会先用「一次失败请求」检验产品边界：谁接单、谁能换模型、谁负责退款或重做？这能暴露合同、客服与系统记录之间的矛盾，但不能替代会计判断。做业务分析时，再分别看收款、交付与扣除模型成本后的贡献；三条曲线比一个放大的营收数字更有解释力。

## Vocabulary

### revenue

/ˈrev.ə.nuː/ · noun

营收

ID: up-1a9d407f6defd4bfc7c02af4 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): Annual revenue grew more slowly than cash receipts.

年度营收的增幅低于收款额。

### monetize

/ˈmɑːn.ə.taɪz/ · verb

将服务变现

ID: up-9fe119e5a907771f80d3bc97 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The startup monetizes its workspace by charging for completed exports.

这家初创公司按完成的导出次数收费，让工作台变现。

### inference

/ˈɪn.fɚ.əns/ · noun

模型推理

ID: up-6501c9f22db80c7a7c663cac · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The team tracked inference costs for every generated image.

团队按生成图片逐张追踪模型推理成本。

### existential

/ˌeɡ.zɪˈsten.ʃəl/ · adjective

关乎存续的

ID: up-5b90f2d219e6673ef5a8feff · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): A sudden jump in supplier costs became an existential risk for the studio.

供应商成本暴涨，威胁到工作室的存续。

### audit

/ˈɑː.dɪt/ · noun

财务审计

ID: up-a3dfb3b6e1c93b861cde96da · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The audit showed that two teams had counted the same payment.

审计发现两个团队重复计算了同一笔款项。

### principal

/ˈprɪn.sə.pəl/ · noun

主要责任方

ID: up-02e0ae3377fbd9a4932c8534 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): As the principal, the platform is responsible for delivering the promised service.

平台是主要责任方，要对承诺的服务交付负责。

### reseller

/ˈriːˌsel.ɚ/ · noun

经销商

ID: up-a3e66df4b863f021770029b0 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The reseller bought seats in bulk and set its own retail price.

经销商批量购买席位，自行制定零售价。

### discretion

/dɪˈskreʃ.ən/ · noun

自主裁量权

ID: up-82416973ee875c57c1320960 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The contract gives the partner discretion over retail pricing.

合同把零售价的决定权交给了合作方。

### commission

/kəˈmɪʃ.ən/ · noun

交易佣金

ID: up-facc84477c150d473b7774df · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The marketplace earns a commission when a booking is completed.

每完成一笔预订，交易平台就赚取一笔佣金。

### integration

/ˌɪn.t̬əˈɡreɪ.ʃən/ · noun

整合为一体

ID: up-25c8ccba4b434251ca07b212 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The integration of translation into the editor made a separate tool unnecessary.

翻译能力整合进编辑器后，就不再需要单独的工具了。

### provision

/prəˈvɪʒ.ən/ · verb

为用户开通额度

ID: up-cffd1128fd123d845b4d8556 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The billing system provisions extra usage after the customer upgrades.

客户升级后，计费系统为其开通额外用量。

### overage

/ˌoʊ.vɚˈeɪdʒ/ · noun

超额用量

ID: up-c4bdedcd0c895f67c2fcb91e · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The statement lists each overage separately from the monthly fee.

账单把每笔超额用量单列，不并入月费。

### restate

/ˌriːˈsteɪt/ · verb

重述财务报表

ID: up-ebfc13347f1182aebc4cd95a · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The company had to restate last year’s figures after discovering a reporting error.

公司发现列报错误后，不得不重述去年的财务数字。

## Complete provenance and extensions

```json
{
  "upstream_snapshot": {
    "schema_version": "1.0.0",
    "id": "a16z-whose-revenue-is-it-tokens-credits-and-revenue-recognition-in-the-age-of-ai",
    "source": {
      "name": "a16z",
      "domain": "a16z.com",
      "language": "en"
    },
    "title": "Whose Revenue Is It? Tokens, Credits and Revenue Recognition in the Age of AI",
    "author": [
      "Ivan Makarov",
      "David Borecky"
    ],
    "published_at": "2026-12-09",
    "selected_at": "2026-12-10",
    "url": "https://a16z.com/whose-revenue-is-it-tokens-credits-and-revenue-recognition-in-the-age-of-ai/",
    "topics": [
      "AI monetization",
      "Revenue recognition",
      "Usage-based pricing"
    ],
    "selection_reason": "同样的客户付款额不一定对应同样的营收。本文用分销、模型转售和预付点数三个场景，解释 AI 产品设计如何改变营收数字的含义。",
    "segments": [
      {
        "id": "p1",
        "en": "An AI company’s cash receipts are not a reliable guide to the size of its business. A company may collect the full payment from a user while keeping only a fee, or it may sell and stand behind a complete service that incorporates an outside model. The authors ask readers to distinguish these possibilities before comparing reported revenue.",
        "zh": "AI 公司收到了多少钱，不等于它的业务规模有多大。公司可能代收用户的全款、只赚服务费，也可能把外部模型作为投入，向用户交付并负责一项完整服务。作者建议，在比较营收之前，先分清公司卖的是什么。"
      },
      {
        "id": "p2",
        "en": "Distribution makes the distinction concrete. A marketplace can handle the billing while the software company still sells to the end user. A reseller, by contrast, may buy from the software company and negotiate a separate deal with its own customer. In the latter case, the downstream price is not the software company’s selling price.",
        "zh": "分销是一个直观例子。交易平台可以代收款，但软件公司仍可能直接向最终用户销售。经销商则可能先向软件公司采购，再自行与客户谈价签约。后一种情况下，经销商卖给用户的价格并不是软件公司的售价。"
      },
      {
        "id": "p3",
        "en": "Credits create a product-level unit that need not match the model supplier’s token meter. That gives a product team more freedom to change suppliers or decide what an action should cost. But collecting money upfront, using up a credit, and providing the service are different events. The timing question turns on the promise made to the customer rather than the name of the billing unit.",
        "zh": "产品积分不必与模型供应商的 token 计量一一对应，因此团队更容易切换模型，也能独立给某个操作定价。但预收款、扣积分和交付服务是三件事。何时确认营收，取决于公司承诺提供什么，而不是计费单位叫什么。"
      },
      {
        "id": "p4",
        "en": "The article recommends making the composition of revenue visible to investors. A recurring access fee, a committed amount of usage, optional consumption, and a one-off charge tell different stories about how reliably sales will repeat. Changing how those figures are combined can make growth appear stronger without changing the customer relationship.",
        "zh": "作者建议让投资人看见营收构成。固定订阅费、客户承诺的用量、没有承诺的临时消耗和一次性收费，对未来收入能否持续的解释各不相同。换一种加总方式就可能让增长看起来更强，却没有改变客户关系。"
      }
    ],
    "analysis": {
      "core_thesis": "AI 营收要回答三件不同的事：企业交付什么、其中多少属于自己、何时履约。收款路径、套餐名称和计费界面都不能替代这三项判断。",
      "supporting_evidence": [
        {
          "en": "The article places a managed product and a model menu at opposite ends: the first company can replace the underlying input and remedies failures itself, while the second mainly connects buyers to named providers. Pricing discretion alone does not settle the distinction.",
          "zh": "文章把托管产品和模型菜单放在光谱两端：前者可替换底层投入并承担故障补救；后者主要帮买家找到指定供应商。仅凭能不能定价，还不能判断企业控制了哪一项服务。"
        },
        {
          "en": "A prepaid credit pack illustrates the gap between billing and delivery. The size of a balance does not show whether the customer bought continuing access or specific units of output. An expiration date introduces an additional question about unused credits.",
          "zh": "预付点数包显示了收费与履约的间隔。余额大小不能说明客户买的是持续可用的服务，还是特定数量的输出；有到期日时，还要单独看未使用点数。"
        }
      ],
      "industry_significance": [
        {
          "en": "Usage revenue is partly an instrumentation question. The product team has to distinguish payment, entitlement, and fulfilled usage in its records; a ledger that stores only ‘credits remaining’ is too coarse to explain shifts in margins or customer behavior.",
          "zh": "按量营收不只是财务问题，也是产品计量问题。产品团队需要区分付款、可用额度和实际交付。只保存「还剩多少点」的系统，既难解释毛利变化，也难识别用户行为。"
        }
      ],
      "limitations": [
        {
          "en": "This is a venture-finance essay built around illustrative contracts, not comparative evidence that gross reporting improves business outcomes. The authors write as investors and explicitly do not offer accounting advice. Bundled promises and unused balances require contract-specific judgments under applicable standards.",
          "zh": "这是一篇用假设合同讲解概念的风投财务文章，没有比较研究证明总额列报会改善业务结果。作者从投资方出发，也明确不提供会计建议。捆绑承诺和未使用余额应结合具体合同及适用准则判断。"
        }
      ],
      "independent_judgment": "我会先用「一次失败请求」检验产品边界：谁接单、谁能换模型、谁负责退款或重做？这能暴露合同、客服与系统记录之间的矛盾，但不能替代会计判断。做业务分析时，再分别看收款、交付与扣除模型成本后的贡献；三条曲线比一个放大的营收数字更有解释力。",
      "judgment_en": "I would use a single failed request to inspect the product boundary: who accepted it, who can switch providers, and who owes a refund or a rerun? That exposes gaps between contracts, operations, and product records without pretending to decide the accounting. For business analysis I would plot cash receipts, delivered usage, and contribution after model costs separately."
    },
    "vocabulary": [
      {
        "term": "revenue",
        "phonetic": "/ˈrev.ə.nuː/",
        "part_of_speech": "noun",
        "meaning_zh": "营收",
        "example_en": "Annual revenue grew more slowly than cash receipts.",
        "example_zh": "年度营收的增幅低于收款额。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/revenue"
      },
      {
        "term": "monetize",
        "phonetic": "/ˈmɑːn.ə.taɪz/",
        "part_of_speech": "verb",
        "meaning_zh": "将服务变现",
        "example_en": "The startup monetizes its workspace by charging for completed exports.",
        "example_zh": "这家初创公司按完成的导出次数收费，让工作台变现。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/monetize"
      },
      {
        "term": "inference",
        "phonetic": "/ˈɪn.fɚ.əns/",
        "part_of_speech": "noun",
        "meaning_zh": "模型推理",
        "example_en": "The team tracked inference costs for every generated image.",
        "example_zh": "团队按生成图片逐张追踪模型推理成本。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/inference"
      },
      {
        "term": "existential",
        "phonetic": "/ˌeɡ.zɪˈsten.ʃəl/",
        "part_of_speech": "adjective",
        "meaning_zh": "关乎存续的",
        "example_en": "A sudden jump in supplier costs became an existential risk for the studio.",
        "example_zh": "供应商成本暴涨，威胁到工作室的存续。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/existential"
      },
      {
        "term": "audit",
        "phonetic": "/ˈɑː.dɪt/",
        "part_of_speech": "noun",
        "meaning_zh": "财务审计",
        "example_en": "The audit showed that two teams had counted the same payment.",
        "example_zh": "审计发现两个团队重复计算了同一笔款项。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/audit"
      },
      {
        "term": "principal",
        "phonetic": "/ˈprɪn.sə.pəl/",
        "part_of_speech": "noun",
        "meaning_zh": "主要责任方",
        "example_en": "As the principal, the platform is responsible for delivering the promised service.",
        "example_zh": "平台是主要责任方，要对承诺的服务交付负责。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/principal"
      },
      {
        "term": "reseller",
        "phonetic": "/ˈriːˌsel.ɚ/",
        "part_of_speech": "noun",
        "meaning_zh": "经销商",
        "example_en": "The reseller bought seats in bulk and set its own retail price.",
        "example_zh": "经销商批量购买席位，自行制定零售价。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/reseller"
      },
      {
        "term": "discretion",
        "phonetic": "/dɪˈskreʃ.ən/",
        "part_of_speech": "noun",
        "meaning_zh": "自主裁量权",
        "example_en": "The contract gives the partner discretion over retail pricing.",
        "example_zh": "合同把零售价的决定权交给了合作方。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/discretion"
      },
      {
        "term": "commission",
        "phonetic": "/kəˈmɪʃ.ən/",
        "part_of_speech": "noun",
        "meaning_zh": "交易佣金",
        "example_en": "The marketplace earns a commission when a booking is completed.",
        "example_zh": "每完成一笔预订，交易平台就赚取一笔佣金。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/commission"
      },
      {
        "term": "integration",
        "phonetic": "/ˌɪn.t̬əˈɡreɪ.ʃən/",
        "part_of_speech": "noun",
        "meaning_zh": "整合为一体",
        "example_en": "The integration of translation into the editor made a separate tool unnecessary.",
        "example_zh": "翻译能力整合进编辑器后，就不再需要单独的工具了。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/integration"
      },
      {
        "term": "provision",
        "phonetic": "/prəˈvɪʒ.ən/",
        "part_of_speech": "verb",
        "meaning_zh": "为用户开通额度",
        "example_en": "The billing system provisions extra usage after the customer upgrades.",
        "example_zh": "客户升级后，计费系统为其开通额外用量。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/provision"
      },
      {
        "term": "overage",
        "phonetic": "/ˌoʊ.vɚˈeɪdʒ/",
        "part_of_speech": "noun",
        "meaning_zh": "超额用量",
        "example_en": "The statement lists each overage separately from the monthly fee.",
        "example_zh": "账单把每笔超额用量单列，不并入月费。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/overage"
      },
      {
        "term": "restate",
        "phonetic": "/ˌriːˈsteɪt/",
        "part_of_speech": "verb",
        "meaning_zh": "重述财务报表",
        "example_en": "The company had to restate last year’s figures after discovering a reporting error.",
        "example_zh": "公司发现列报错误后，不得不重述去年的财务数字。",
        "pronunciation_source": "https://dictionary.cambridge.org/us/dictionary/english/restate"
      }
    ],
    "copyright_mode": "original_summary_only"
  },
  "upstream_title_zh": "营收是谁的？AI 时代的 Token、积分与营收确认"
}
```
