# Reusable networks

可复用的网络

Daren Matsuoka · 2026-11-03

Article ID: a16z-2026-11-03-reusable-networks · Revision: 1

Source: a16z Frontier

Original URL: https://a16zfrontier.com/posts/article/reusable-networks-as-moat/

Selected: 2026-11-30

Copyright mode: original\_summary\_only

Rights: summary\_only

原文版权归原权利人所有。

仅收录原创双语摘要、分析及自拟例句，未转载原文全文。当天无可用精选 JSON，材料依据官方原文独立整理。

Topics: AI, Network Effects, Composability, Shared State

Selection / summary: 当天精选没有可用原始 JSON，独立选读未归档的 a16z Frontier 原创文章。它区分可快速复刻的界面与不能靠生成代码重建的市场状态，为评估 AI 产品的护城河提供一个框架。

## Bilingual reading

### s01 (paragraph, order 0)

Matsuoka draws a distinction between composing software out of existing modules and building on economic activity that is already underway. AI can make the first easier. What matters in the second is whether a new application can reach the same participants, assets or orders without starting over.

马祖卡区分了两种复用：用现有模块搭建软件，以及接入已经在运行的经济活动。AI 能降低前者的门槛。后者的关键则是，新应用能否直接接触已有的参与者、资产或订单，而不用从零积累。

### s02 (paragraph, order 1)

Decentralized exchanges provide the author's example: a new interface can draw on existing market depth. But deploying real products on these networks has required skills, time and resources beyond putting together the interface. Faster prototyping may let more people try ideas; it does not make the remaining work disappear.

作者以去中心化交易平台为例：新界面可以利用既有市场深度。但要在这些网络上交付真实产品，投入的专业能力、时间和资源远不止开发界面。做原型更快，意味着更多人有机会试错，而不是剩下的工作自动消失。

### s03 (paragraph, order 2)

Imagine users choosing among several wallet interfaces, or having an agent use a network on their behalf. It is easy to create a different screen; it is much harder to give that screen access to comparable liquidity or established reputations. The essay proposes shared blockchain state as one possible substrate for this kind of reuse.

设想用户可以在多个钱包界面之间切换，甚至让智能体代为调用网络。做一套新界面不难，难的是让它获得同等的流动性，或用上此前累积的可信声誉。文章把区块链共享状态视为这种复用的一种可能基础。

## Analysis

可复制的代码并不等于可复制的交易历史、授权或参与关系。AI 把界面的差异化压薄之后，价值可能更多集中在应用能否复用那些持续运转的网络状态。
- 作者以 Uniswap 为例，说明新应用可以利用已有的流动性。它证明一种复用路径存在，但不是对所有协议接入成本的实证比较。
- 文章用可替换的钱包界面作思想实验，指出界面是否相似，与是否能使用同一批参与者、资产和记录，是两个不同问题。

### discussion

- 产品尽调可拆成两步：让第二个独立客户端接同样的状态，再检查它能否完成同一操作。仅能读取公开记录、却不能经授权使用或追加状态，不应算完整复用。
- 开放的接入层与网络壁垒可以同时存在，但不保证应用开发者能捕获价值。应分别核算界面获客、状态读写限制、供给集中风险，以及底层服务改变规则后的迁移成本。
- 声誉和身份不是简单导出的字段。跨应用采用声誉前，应记录评价来源、申诉和撤销规则，且区分一个场景的良好表现是否适用于另一个场景。
- 我会先做一个双客户端验证：让两个独立实现对同一条非敏感业务记录执行经授权的读取和更新，并测试撤权后第二个客户端是否停止操作。再对比改用普通可导出数据库的接入工时、维护成本及权限可验证性，判断复用收益来自协议还是数据规模。

### limitations

原文未量化 AI 对完整交付成本的影响，也没有证明多数用户在功能接近时会主动换界面。用户信任、分发渠道和客服仍可能决定选择。

共享状态不必然需要公共区块链；可信中心、带可移植记录的数据库或行业标准也可能满足需求。开放读写还会带来垃圾数据、隐私和治理成本。

### independent judgment

我会先做一个双客户端验证：让两个独立实现对同一条非敏感业务记录执行经授权的读取和更新，并测试撤权后第二个客户端是否停止操作。再对比改用普通可导出数据库的接入工时、维护成本及权限可验证性，判断复用收益来自协议还是数据规模。

## Vocabulary

### assemble

/əˈsem.bəl/ · v.

用已有模块组装应用

ID: up-b8e78d9c76ef82493bbc2a43 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): A team can assemble a new dashboard from existing components.

团队可以用现有组件组装一个新看板。

### framework

/ˈfreɪm.wɝːk/ · n.

组织软件开发的框架

ID: up-e6086f2f7adf2637f65dd23a · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The framework standardizes how developers plug in new modules.

该框架统一了开发者接入新模块的方式。

### liquidity

/lɪˈkwɪd.ə.t̬i/ · n.

市场可用的成交能力

ID: up-cddc55e6be1054ec36122e1c · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): Two apps can tap the same liquidity while presenting different interfaces.

两个应用可以使用同一流动性，同时提供不同界面。

### experimentation

/ɪkˌsper.ə.menˈteɪ.ʃən/ · n.

通过反复试验探索方案

ID: up-c14cdc68a20653108bd83f18 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): Cheap previews allow experimentation before a team commits to a design.

低成本预览让团队在敲定设计前可以多做试验。

### expertise

/ˌek.spɝːˈtiːz/ · n.

交付所需的专业能力

ID: up-9e115efc5a7a4f8d681b9257 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): A promising demo still needs security expertise before it can handle money.

有潜力的演示要处理资金，仍需要专业的安全能力。

### prototype

/ˈproʊ.t̬ə.taɪp/ · n.

用于早期验证的原型

ID: up-5b28180d526d4bf5edc91a74 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The prototype tests whether an imported record can be read by a second app.

这个原型验证第二个应用能否读取导入的记录。

### governance

/ˈɡʌv.ɚ.nəns/ · n.

网络规则的治理机制

ID: up-491c701cacf747c0902386b1 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The governance process defines who can change a network rule.

治理流程规定谁能修改网络规则。

### scarce

/skers/ · adj.

难以复制而稀缺的

ID: up-2aeebec52979c810f1735e09 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): Reliable transaction history can remain scarce even when code is plentiful.

即便代码充裕，可信交易历史仍可能稀缺。

### abundant

/əˈbʌn.dənt/ · adj.

供给充足的

ID: up-20b916df3f85f805099d2d1d · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): Templates are abundant, but authentic reviews take time to collect.

模板很充足，真实评价却需要时间积累。

### reputation

/ˌrep.jəˈteɪ.ʃən/ · n.

履约积累的可信声誉

ID: up-b006e75a0fe66ed51fdc6d70 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): A supplier's reputation reflects past deliveries, not the appearance of its profile.

供方的声誉来自以往履约，不取决于资料页的外观。

### settlement

/ˈset̬.əl.mənt/ · n.

交易完成后的资金结算

ID: up-32ef2e4c213d70bc682b7b29 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The order is accepted at noon, but settlement takes place the following day.

订单中午被接受，但资金次日才结算。

### provenance

/ˈprɑː.vən.əns/ · n.

资产的可追溯来源

ID: up-093da0eae891650601748821 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The museum records the provenance of each work before digitizing it.

博物馆在数字化前记录每件作品的来源。

## Complete provenance and extensions

```json
{
  "upstream_snapshot": {
    "schema_version": "1.0.0",
    "id": "a16z-2026-11-03-reusable-networks",
    "source": {
      "name": "a16z Frontier",
      "domain": "a16zfrontier.com",
      "language": "en"
    },
    "title": "Reusable networks",
    "author": [
      "Daren Matsuoka"
    ],
    "published_at": "2026-11-03",
    "selected_at": "2026-11-30",
    "url": "https://a16zfrontier.com/posts/article/reusable-networks-as-moat/",
    "topics": [
      "AI",
      "Network Effects",
      "Composability",
      "Shared State"
    ],
    "selection_reason": "当天精选没有可用原始 JSON，独立选读未归档的 a16z Frontier 原创文章。它区分可快速复刻的界面与不能靠生成代码重建的市场状态，为评估 AI 产品的护城河提供一个框架。",
    "segments": [
      {
        "id": "s01",
        "en": "Matsuoka draws a distinction between composing software out of existing modules and building on economic activity that is already underway. AI can make the first easier. What matters in the second is whether a new application can reach the same participants, assets or orders without starting over.",
        "zh": "马祖卡区分了两种复用：用现有模块搭建软件，以及接入已经在运行的经济活动。AI 能降低前者的门槛。后者的关键则是，新应用能否直接接触已有的参与者、资产或订单，而不用从零积累。"
      },
      {
        "id": "s02",
        "en": "Decentralized exchanges provide the author's example: a new interface can draw on existing market depth. But deploying real products on these networks has required skills, time and resources beyond putting together the interface. Faster prototyping may let more people try ideas; it does not make the remaining work disappear.",
        "zh": "作者以去中心化交易平台为例：新界面可以利用既有市场深度。但要在这些网络上交付真实产品，投入的专业能力、时间和资源远不止开发界面。做原型更快，意味着更多人有机会试错，而不是剩下的工作自动消失。"
      },
      {
        "id": "s03",
        "en": "Imagine users choosing among several wallet interfaces, or having an agent use a network on their behalf. It is easy to create a different screen; it is much harder to give that screen access to comparable liquidity or established reputations. The essay proposes shared blockchain state as one possible substrate for this kind of reuse.",
        "zh": "设想用户可以在多个钱包界面之间切换，甚至让智能体代为调用网络。做一套新界面不难，难的是让它获得同等的流动性，或用上此前累积的可信声誉。文章把区块链共享状态视为这种复用的一种可能基础。"
      }
    ],
    "analysis": {
      "core_thesis": "可复制的代码并不等于可复制的交易历史、授权或参与关系。AI 把界面的差异化压薄之后，价值可能更多集中在应用能否复用那些持续运转的网络状态。",
      "supporting_evidence": [
        "作者以 Uniswap 为例，说明新应用可以利用已有的流动性。它证明一种复用路径存在，但不是对所有协议接入成本的实证比较。",
        "文章用可替换的钱包界面作思想实验，指出界面是否相似，与是否能使用同一批参与者、资产和记录，是两个不同问题。"
      ],
      "industry_significance": [
        "产品尽调可拆成两步：让第二个独立客户端接同样的状态，再检查它能否完成同一操作。仅能读取公开记录、却不能经授权使用或追加状态，不应算完整复用。",
        "开放的接入层与网络壁垒可以同时存在，但不保证应用开发者能捕获价值。应分别核算界面获客、状态读写限制、供给集中风险，以及底层服务改变规则后的迁移成本。",
        "声誉和身份不是简单导出的字段。跨应用采用声誉前，应记录评价来源、申诉和撤销规则，且区分一个场景的良好表现是否适用于另一个场景。"
      ],
      "limitations": [
        "原文未量化 AI 对完整交付成本的影响，也没有证明多数用户在功能接近时会主动换界面。用户信任、分发渠道和客服仍可能决定选择。",
        "共享状态不必然需要公共区块链；可信中心、带可移植记录的数据库或行业标准也可能满足需求。开放读写还会带来垃圾数据、隐私和治理成本。"
      ],
      "independent_judgment": "我会先做一个双客户端验证：让两个独立实现对同一条非敏感业务记录执行经授权的读取和更新，并测试撤权后第二个客户端是否停止操作。再对比改用普通可导出数据库的接入工时、维护成本及权限可验证性，判断复用收益来自协议还是数据规模。"
    },
    "vocabulary": [
      {
        "term": "assemble",
        "phonetic": "/əˈsem.bəl/",
        "part_of_speech": "v.",
        "meaning_zh": "用已有模块组装应用",
        "example_en": "A team can assemble a new dashboard from existing components.",
        "example_zh": "团队可以用现有组件组装一个新看板。"
      },
      {
        "term": "framework",
        "phonetic": "/ˈfreɪm.wɝːk/",
        "part_of_speech": "n.",
        "meaning_zh": "组织软件开发的框架",
        "example_en": "The framework standardizes how developers plug in new modules.",
        "example_zh": "该框架统一了开发者接入新模块的方式。"
      },
      {
        "term": "liquidity",
        "phonetic": "/lɪˈkwɪd.ə.t̬i/",
        "part_of_speech": "n.",
        "meaning_zh": "市场可用的成交能力",
        "example_en": "Two apps can tap the same liquidity while presenting different interfaces.",
        "example_zh": "两个应用可以使用同一流动性，同时提供不同界面。"
      },
      {
        "term": "experimentation",
        "phonetic": "/ɪkˌsper.ə.menˈteɪ.ʃən/",
        "part_of_speech": "n.",
        "meaning_zh": "通过反复试验探索方案",
        "example_en": "Cheap previews allow experimentation before a team commits to a design.",
        "example_zh": "低成本预览让团队在敲定设计前可以多做试验。"
      },
      {
        "term": "expertise",
        "phonetic": "/ˌek.spɝːˈtiːz/",
        "part_of_speech": "n.",
        "meaning_zh": "交付所需的专业能力",
        "example_en": "A promising demo still needs security expertise before it can handle money.",
        "example_zh": "有潜力的演示要处理资金，仍需要专业的安全能力。"
      },
      {
        "term": "prototype",
        "phonetic": "/ˈproʊ.t̬ə.taɪp/",
        "part_of_speech": "n.",
        "meaning_zh": "用于早期验证的原型",
        "example_en": "The prototype tests whether an imported record can be read by a second app.",
        "example_zh": "这个原型验证第二个应用能否读取导入的记录。"
      },
      {
        "term": "governance",
        "phonetic": "/ˈɡʌv.ɚ.nəns/",
        "part_of_speech": "n.",
        "meaning_zh": "网络规则的治理机制",
        "example_en": "The governance process defines who can change a network rule.",
        "example_zh": "治理流程规定谁能修改网络规则。"
      },
      {
        "term": "scarce",
        "phonetic": "/skers/",
        "part_of_speech": "adj.",
        "meaning_zh": "难以复制而稀缺的",
        "example_en": "Reliable transaction history can remain scarce even when code is plentiful.",
        "example_zh": "即便代码充裕，可信交易历史仍可能稀缺。"
      },
      {
        "term": "abundant",
        "phonetic": "/əˈbʌn.dənt/",
        "part_of_speech": "adj.",
        "meaning_zh": "供给充足的",
        "example_en": "Templates are abundant, but authentic reviews take time to collect.",
        "example_zh": "模板很充足，真实评价却需要时间积累。"
      },
      {
        "term": "reputation",
        "phonetic": "/ˌrep.jəˈteɪ.ʃən/",
        "part_of_speech": "n.",
        "meaning_zh": "履约积累的可信声誉",
        "example_en": "A supplier's reputation reflects past deliveries, not the appearance of its profile.",
        "example_zh": "供方的声誉来自以往履约，不取决于资料页的外观。"
      },
      {
        "term": "settlement",
        "phonetic": "/ˈset̬.əl.mənt/",
        "part_of_speech": "n.",
        "meaning_zh": "交易完成后的资金结算",
        "example_en": "The order is accepted at noon, but settlement takes place the following day.",
        "example_zh": "订单中午被接受，但资金次日才结算。"
      },
      {
        "term": "provenance",
        "phonetic": "/ˈprɑː.vən.əns/",
        "part_of_speech": "n.",
        "meaning_zh": "资产的可追溯来源",
        "example_en": "The museum records the provenance of each work before digitizing it.",
        "example_zh": "博物馆在数字化前记录每件作品的来源。"
      }
    ],
    "copyright_mode": "original_summary_only"
  },
  "upstream_title_zh": "可复用的网络"
}
```
