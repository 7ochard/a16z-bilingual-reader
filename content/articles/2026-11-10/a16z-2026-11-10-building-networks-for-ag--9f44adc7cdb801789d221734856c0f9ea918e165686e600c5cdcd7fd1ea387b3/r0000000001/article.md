# Building networks for agents

构建面向智能体的交易网络

Guy Wuollet · 2026-11-10

Article ID: a16z-2026-11-10-building-networks-for-agents · Revision: 1

Source: a16z Frontier

Original URL: https://a16zfrontier.com/posts/article/building-networks-for-agents/

Selected: 2026-11-29

Copyright mode: original\_summary\_only

Rights: summary\_only

原文版权归原权利人所有。

仅收录独立撰写的双语摘要、分析和自拟例句，不转载原文全文。未取得当天精选 JSON；以上述官方原文为事实来源。

Topics: AI Agents, Marketplaces, Agent Commerce, Network Effects

Selection / summary: 当天精选未见可用原始 JSON，独立选读 a16z Frontier 官方原文。文章把智能体交易的机会从更快地下单，推进到让原本难以协调的交易有机会发生。

## Bilingual reading

### s01 (paragraph, order 0)

Wuollet argues that agents could expand the range of transactions a marketplace can handle. A ride-hailing platform can find a driver for a simple request. When several people need to agree on a restaurant, an agent could combine their constraints and let restaurants respond with options that fit their open tables.

吴勒特认为，智能体可能扩大市场平台能处理的交易范围。叫车平台能为简单请求匹配司机；当几个人要一起约饭时，智能体可以汇总大家的约束，餐厅再根据空桌情况给出可行选项。

### s02 (paragraph, order 1)

The proposed marketplace starts with a desired result rather than a catalog. The author points to intent-based trading as an analogy: buyers specify acceptable terms and competing suppliers work out how to meet them. A dining pilot would have to save groups effort and bring venues bookings they would otherwise miss.

这种市场从想达成的结果出发，而不是从商品目录出发。作者借意图驱动的交易作类比：买方给出可接受的条件，供给方竞争提出可执行的方案。本地餐饮试点既要让组局者少费力，也要给餐厅带来原本拿不到的预订。

### s03 (paragraph, order 2)

The author suggests that a commission or a margin between the buyer's accepted price and the seller's offer might fund the service. But the buyer has to know how the agent earns money and chooses an offer. A booking that can fail without recourse will not earn repeat use, no matter how well the software negotiates.

作者提出，佣金或买方接受价与卖方报价之间的差额，可能为服务提供收入。但买方得知道智能体如何收费、凭什么推荐。再会谈条件的软件，如果订位落空后没有补救办法，也难以让人下次再用。

### s04 (paragraph, order 3)

As software becomes easier to copy, the author sees durable value in the participants and their history of successful transactions. Verifying delegated authority, preserving accepted terms and handling disputes are therefore part of building the marketplace, not details to add after it grows.

当软件更容易被复制，作者认为参与者和成功履约的历史更难复制。核对代理权限、保留双方接受的条件和处理争议，因此是市场的组成部分，不是增长后再补的细节。

## Analysis

智能体网络的价值不只是加快已有订单，而是降低表达需求、找供给与确认履约的成本，使过去协调不划算的交易也能成立。
- 文章用约饭与叫车对比：前者的硬约束分散在多人手里，供方还需要判断可用桌位，因此比单人叫车更能说明协调成本在哪里。约饭是构造案例，不是运营数据。
- 文中以 UniswapX 说明买方可先表达可接受结果，再由供方竞争履约。它说明一种组织方式已存在，不证明餐饮或其他服务能获得同样的成交率或单位经济。

### discussion

- 早期有意义的是局部密度，不是总商家数。试点可在同一街区、相似价位和同一时段看每个合格请求能拿到多少可履约报价，再跟踪实际到店率。
- 报价收入与用户利益可能冲突。记录推荐理由并把总价、取消条件和平台收入分开显示；上线前用相同请求比较纯匹配排序和商业排序，检查高佣金是否挤出更合适的供给。
- 按阶段拆开智能体权限：可以搜集报价、可以暂留、可以作出有费用的确认。分别定义额度、时效和撤回方式，比一个统一的‘允许自动预订’开关更容易验证责任。
- 我会在一个街区只做六至八人的工作日晚餐，先由人工核实供方报价，再让智能体处理搜集约束和对照规则。用同类人工订位作对照，衡量确认耗时、有效报价数、增量到店与取消后的处理成本。只有两侧都重复使用、扣除客服后仍有余量，再考虑扩大范围。

### limitations

文章没有报告餐饮试点、供应商接入成本、成交率或复购数据。局部供给是否密集、报价是否及时，以及人工兜底是否抵消节省的协调时间，都未验证。

空桌预订与标准化撮合不同。预订取消、人数变化和价格条件需要明确补救；流动性类比不能替代服务履约本身。

### independent judgment

我会在一个街区只做六至八人的工作日晚餐，先由人工核实供方报价，再让智能体处理搜集约束和对照规则。用同类人工订位作对照，衡量确认耗时、有效报价数、增量到店与取消后的处理成本。只有两侧都重复使用、扣除客服后仍有余量，再考虑扩大范围。

## Vocabulary

### preference

/ˈpref.ər.əns/ · n.

买方的选择偏好

ID: up-a09f8b880bc2a7bfaa392b54 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The agent ranked refundable offers higher to reflect a stated preference.

智能体把可退款的报价排得更靠前，以体现用户明确表达的偏好。

### supplier

/səˈplaɪ.ɚ/ · n.

提供商品或服务的一方

ID: up-2bc3417d9299c52e20e072cc · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): Each supplier can withdraw an offer before the buyer accepts it.

买家接受之前，各供应商可以撤回报价。

### exchange

/ɪksˈtʃeɪndʒ/ · n.

交换商品或服务的交易

ID: up-63a7a059870b304eebf3d9c8 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The exchange failed because neither side agreed to the delivery window.

双方未能就交付时段达成一致，交易没有完成。

### schedule

/ˈskedʒ.uːl/ · n.

参与者的时间安排

ID: up-bee572bf9b1779e1dd4399c2 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The assistant checked everyone's schedule before sending the request.

助手发出请求前先确认了每个人的时间安排。

### budget

/ˈbʌdʒ.ɪt/ · n.

交易可接受的预算

ID: up-63fec04b2e77fd80bf3239d4 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The budget includes the deposit and any mandatory fees.

预算包含订金和所有必付费用。

### flexible

/ˈflek.sə.bəl/ · adj.

时间或条件可灵活调整

ID: up-68a39d56079f863497ffcfd6 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): Buyers with flexible dates received more viable offers.

日期灵活的买家收到了更多可行报价。

### capacity

/kəˈpæs.ə.t̬i/ · n.

供方可用的接待能力

ID: up-2e1ca07d4ee56dfb443bb50d · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The venue publishes its remaining capacity for each time slot.

场地方公布各时段剩余的接待能力。

### intent

/ɪnˈtent/ · n.

以目标和条件表达的交易意图

ID: up-419c3078e3db6ba2879b3964 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The marketplace forwards the intent without exposing the buyer's notes.

市场平台转发交易意图，但不披露买家的笔记。

### liquidity

/lɪˈkwɪd.ə.t̬i/ · n.

可用于成交的流动性

ID: up-e858400ca8b89af7023a9479 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The provider checked liquidity before quoting a final price.

供方在报出最终价格前检查了可用的流动性。

### negotiate

/nəˈɡoʊ.ʃi.eɪt/ · v.

协商价格或履约条件

ID: up-c5fdab36583fd357a0edbf27 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): The agent can negotiate the pickup window but cannot increase the fee.

智能体可协商取货时段，但无权提高费用。

### delegate

/ˈdel.ə.ɡeɪt/ · v.

把采购决定委托给代理

ID: up-b33493aa2069886dd4cebd99 · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): A buyer may delegate a booking without granting unlimited spending authority.

买家可以委托订位，而不必授予无限支出权限。

### transact

/trænˈzækt/ · v.

在市场平台上进行交易

ID: up-91817cf8ca26ef9dcc16439e · Article-level vocabulary; no inferred segment association

Supplied example (not a source quotation): Vendors are more willing to transact when refund terms are predictable.

退款条件明确时，供应商更愿意在平台上交易。

## Complete provenance and extensions

```json
{
  "upstream_snapshot": {
    "schema_version": "1.0.0",
    "id": "a16z-2026-11-10-building-networks-for-agents",
    "source": {
      "name": "a16z Frontier",
      "domain": "a16zfrontier.com",
      "language": "en"
    },
    "title": "Building networks for agents",
    "author": [
      "Guy Wuollet"
    ],
    "published_at": "2026-11-10",
    "selected_at": "2026-11-29",
    "url": "https://a16zfrontier.com/posts/article/building-networks-for-agents/",
    "topics": [
      "AI Agents",
      "Marketplaces",
      "Agent Commerce",
      "Network Effects"
    ],
    "selection_reason": "当天精选未见可用原始 JSON，独立选读 a16z Frontier 官方原文。文章把智能体交易的机会从更快地下单，推进到让原本难以协调的交易有机会发生。",
    "segments": [
      {
        "id": "s01",
        "en": "Wuollet argues that agents could expand the range of transactions a marketplace can handle. A ride-hailing platform can find a driver for a simple request. When several people need to agree on a restaurant, an agent could combine their constraints and let restaurants respond with options that fit their open tables.",
        "zh": "吴勒特认为，智能体可能扩大市场平台能处理的交易范围。叫车平台能为简单请求匹配司机；当几个人要一起约饭时，智能体可以汇总大家的约束，餐厅再根据空桌情况给出可行选项。"
      },
      {
        "id": "s02",
        "en": "The proposed marketplace starts with a desired result rather than a catalog. The author points to intent-based trading as an analogy: buyers specify acceptable terms and competing suppliers work out how to meet them. A dining pilot would have to save groups effort and bring venues bookings they would otherwise miss.",
        "zh": "这种市场从想达成的结果出发，而不是从商品目录出发。作者借意图驱动的交易作类比：买方给出可接受的条件，供给方竞争提出可执行的方案。本地餐饮试点既要让组局者少费力，也要给餐厅带来原本拿不到的预订。"
      },
      {
        "id": "s03",
        "en": "The author suggests that a commission or a margin between the buyer's accepted price and the seller's offer might fund the service. But the buyer has to know how the agent earns money and chooses an offer. A booking that can fail without recourse will not earn repeat use, no matter how well the software negotiates.",
        "zh": "作者提出，佣金或买方接受价与卖方报价之间的差额，可能为服务提供收入。但买方得知道智能体如何收费、凭什么推荐。再会谈条件的软件，如果订位落空后没有补救办法，也难以让人下次再用。"
      },
      {
        "id": "s04",
        "en": "As software becomes easier to copy, the author sees durable value in the participants and their history of successful transactions. Verifying delegated authority, preserving accepted terms and handling disputes are therefore part of building the marketplace, not details to add after it grows.",
        "zh": "当软件更容易被复制，作者认为参与者和成功履约的历史更难复制。核对代理权限、保留双方接受的条件和处理争议，因此是市场的组成部分，不是增长后再补的细节。"
      }
    ],
    "analysis": {
      "core_thesis": "智能体网络的价值不只是加快已有订单，而是降低表达需求、找供给与确认履约的成本，使过去协调不划算的交易也能成立。",
      "supporting_evidence": [
        "文章用约饭与叫车对比：前者的硬约束分散在多人手里，供方还需要判断可用桌位，因此比单人叫车更能说明协调成本在哪里。约饭是构造案例，不是运营数据。",
        "文中以 UniswapX 说明买方可先表达可接受结果，再由供方竞争履约。它说明一种组织方式已存在，不证明餐饮或其他服务能获得同样的成交率或单位经济。"
      ],
      "industry_significance": [
        "早期有意义的是局部密度，不是总商家数。试点可在同一街区、相似价位和同一时段看每个合格请求能拿到多少可履约报价，再跟踪实际到店率。",
        "报价收入与用户利益可能冲突。记录推荐理由并把总价、取消条件和平台收入分开显示；上线前用相同请求比较纯匹配排序和商业排序，检查高佣金是否挤出更合适的供给。",
        "按阶段拆开智能体权限：可以搜集报价、可以暂留、可以作出有费用的确认。分别定义额度、时效和撤回方式，比一个统一的‘允许自动预订’开关更容易验证责任。"
      ],
      "limitations": [
        "文章没有报告餐饮试点、供应商接入成本、成交率或复购数据。局部供给是否密集、报价是否及时，以及人工兜底是否抵消节省的协调时间，都未验证。",
        "空桌预订与标准化撮合不同。预订取消、人数变化和价格条件需要明确补救；流动性类比不能替代服务履约本身。"
      ],
      "independent_judgment": "我会在一个街区只做六至八人的工作日晚餐，先由人工核实供方报价，再让智能体处理搜集约束和对照规则。用同类人工订位作对照，衡量确认耗时、有效报价数、增量到店与取消后的处理成本。只有两侧都重复使用、扣除客服后仍有余量，再考虑扩大范围。"
    },
    "vocabulary": [
      {
        "term": "preference",
        "phonetic": "/ˈpref.ər.əns/",
        "part_of_speech": "n.",
        "meaning_zh": "买方的选择偏好",
        "example_en": "The agent ranked refundable offers higher to reflect a stated preference.",
        "example_zh": "智能体把可退款的报价排得更靠前，以体现用户明确表达的偏好。"
      },
      {
        "term": "supplier",
        "phonetic": "/səˈplaɪ.ɚ/",
        "part_of_speech": "n.",
        "meaning_zh": "提供商品或服务的一方",
        "example_en": "Each supplier can withdraw an offer before the buyer accepts it.",
        "example_zh": "买家接受之前，各供应商可以撤回报价。"
      },
      {
        "term": "exchange",
        "phonetic": "/ɪksˈtʃeɪndʒ/",
        "part_of_speech": "n.",
        "meaning_zh": "交换商品或服务的交易",
        "example_en": "The exchange failed because neither side agreed to the delivery window.",
        "example_zh": "双方未能就交付时段达成一致，交易没有完成。"
      },
      {
        "term": "schedule",
        "phonetic": "/ˈskedʒ.uːl/",
        "part_of_speech": "n.",
        "meaning_zh": "参与者的时间安排",
        "example_en": "The assistant checked everyone's schedule before sending the request.",
        "example_zh": "助手发出请求前先确认了每个人的时间安排。"
      },
      {
        "term": "budget",
        "phonetic": "/ˈbʌdʒ.ɪt/",
        "part_of_speech": "n.",
        "meaning_zh": "交易可接受的预算",
        "example_en": "The budget includes the deposit and any mandatory fees.",
        "example_zh": "预算包含订金和所有必付费用。"
      },
      {
        "term": "flexible",
        "phonetic": "/ˈflek.sə.bəl/",
        "part_of_speech": "adj.",
        "meaning_zh": "时间或条件可灵活调整",
        "example_en": "Buyers with flexible dates received more viable offers.",
        "example_zh": "日期灵活的买家收到了更多可行报价。"
      },
      {
        "term": "capacity",
        "phonetic": "/kəˈpæs.ə.t̬i/",
        "part_of_speech": "n.",
        "meaning_zh": "供方可用的接待能力",
        "example_en": "The venue publishes its remaining capacity for each time slot.",
        "example_zh": "场地方公布各时段剩余的接待能力。"
      },
      {
        "term": "intent",
        "phonetic": "/ɪnˈtent/",
        "part_of_speech": "n.",
        "meaning_zh": "以目标和条件表达的交易意图",
        "example_en": "The marketplace forwards the intent without exposing the buyer's notes.",
        "example_zh": "市场平台转发交易意图，但不披露买家的笔记。"
      },
      {
        "term": "liquidity",
        "phonetic": "/lɪˈkwɪd.ə.t̬i/",
        "part_of_speech": "n.",
        "meaning_zh": "可用于成交的流动性",
        "example_en": "The provider checked liquidity before quoting a final price.",
        "example_zh": "供方在报出最终价格前检查了可用的流动性。"
      },
      {
        "term": "negotiate",
        "phonetic": "/nəˈɡoʊ.ʃi.eɪt/",
        "part_of_speech": "v.",
        "meaning_zh": "协商价格或履约条件",
        "example_en": "The agent can negotiate the pickup window but cannot increase the fee.",
        "example_zh": "智能体可协商取货时段，但无权提高费用。"
      },
      {
        "term": "delegate",
        "phonetic": "/ˈdel.ə.ɡeɪt/",
        "part_of_speech": "v.",
        "meaning_zh": "把采购决定委托给代理",
        "example_en": "A buyer may delegate a booking without granting unlimited spending authority.",
        "example_zh": "买家可以委托订位，而不必授予无限支出权限。"
      },
      {
        "term": "transact",
        "phonetic": "/trænˈzækt/",
        "part_of_speech": "v.",
        "meaning_zh": "在市场平台上进行交易",
        "example_en": "Vendors are more willing to transact when refund terms are predictable.",
        "example_zh": "退款条件明确时，供应商更愿意在平台上交易。"
      }
    ],
    "copyright_mode": "original_summary_only"
  },
  "upstream_title_zh": "构建面向智能体的交易网络"
}
```
