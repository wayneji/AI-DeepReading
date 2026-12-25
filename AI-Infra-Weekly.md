# AI Infra 周报

> 聚焦中国与海外 Cloud AI Infrastructure、Neocloud 与 AI-native Infra。最新一期始终置于顶部；事实优先采用公司公告、监管文件和官方财报，分析判断不等同于公司指引或 Gartner 官方结论。

---

## 2026-12-25｜火山按企业预算卖 Agent，Claude 升级模型、Codex 升级执行：Inference 开始按任务核算

> **观察区间：** 2026 年 12 月 19—25 日。上周动作用作比较基线，不计作本周新增。“已确认”指官方发布或公开文档确认的产品、条款与公告；厂商自测另标“公司口径”；尚无公开验证的商业结果标为“待验证”。竞争分层为本刊分析，非 Gartner 排名。

### 一、核心结论

1. **火山引擎把上周的入口整合推进到了采购和结算。** 方舟 Agent Plan 企业版 12 月 23 日新增豆包 Seed 2.2 Turbo、Coze 2.2 Turbo 与 Kimi K3.2 Flash，模型和部分工具服务共用 AFP 积分预算，可启用超额后付费。此前豆包工作、TRAE、飞书统一账号和订阅解决的是「谁能用」；方舟企业套餐真正要验证的是「用什么、怎么付、超额后能否持续跑任务」。两套额度不能据此认定已经互通。
2. **阿里百炼、腾讯 TokenHub、百度千帆不是在做同一种套餐。** 阿里让单账号或席位管理多个 Key，但仍限定 Token Plan 的交互使用范围；腾讯以不同套餐和保障型资源区分开发与生产；百度搭子与 Comate 已有企业席位衔接，千帆另有生产 API。接入同一工具不等于交付相同的 SLA。
3. **Claude Code 和 Codex 本周的变化分别发生在模型与执行层。** Anthropic 推出 Opus、Sonnet 5.6，维持各自前代的每 Token 价格；Codex CLI 更新推理强度控制、审批配置和长时 MCP 任务追踪。买方更值得比较的是「通过验证的任务成本」，而非模型榜单或单独的输出 Token 单价。
4. **海外 Neocloud 的竞争逐步分成供给交付和生产服务。** CoreWeave 加强部分机房的安全建设，Lambda 补强数据中心工程与验收执行，Nebius 推进推理效率，Crusoe 按计划迁移托管模型版本。本周这些信号不等于新增装机或长约。SenseCore 可优先把可验收的国产推理能力卖给多入口客户，而不是补贴长尾 API 或提前押注新增 GPU。

### 二、关键动态及影响

**字节跳动｜从统一订阅到可持续调用。** [12 月 16 日 FORCE 官方综述](https://docs.volcengine.com/docs/force/02-efficiency-growth-agent-foundation?lang=zh)已确认豆包工作、TRAE、飞书打通账号与订阅，并推出火山 Managed Agents；这是上周基线。**本周已确认：**[方舟企业套餐说明，12 月 23 日](https://console.volcengine.com/ark/region%3Acn-beijing/docs/agent-plan-enterprise-plan-overview)列出四档团队套餐、滚动或周期额度、用量明细与可选超额计费；[12 月 24 日模型上线记录](https://console.volcengine.com/ark/region%3Acn-beijing/docs/agent-plan-enterprise-model-release)确认三款模型于 23 日纳入。语言模型可支持办公、代码或高频流程的不同负载；套餐还覆盖部分图像、视频、向量和工具能力，并兼容 Claude Code 等外部客户端。飞书内 AI 额度与方舟 AFP 分见两套规则；对企业 GTM 的实质证据是跨场景共同销售、更多可结算的下游消耗，而不是统一所有 API 账单或承诺底层专属 GPU。

**阿里｜把客户端扩展与生产权利分开。** [百炼更新日志](https://help.aliyun.com/zh/model-studio/token-plan-product-updates)确认 12 月 23 日个人账号、团队单席位最多可建 5 个 API Key；上周已纳入兼顾推理、视觉理解和文本生成的 Qwen4-35B-A3B。本周新增的是凭据管理，而非模型或生产并发。[12 月 24 日 FAQ](https://help.aliyun.com/zh/model-studio/token-plan-faq)明确团队版有 SSO 和用量分析，Token Plan 可供 Qwen Code、Qoder、Claude Code 等交互使用，不能替代服务端非交互及批量调用。组合上，Qwen/Qoder、钉钉和阿里云企业渠道、百炼 MaaS、[PAI 灵骏 GPU 资源及 EAS](https://help.aliyun.com/zh/pai/overview-of-ai-computing-resources)对应不同客户需求。本周没看到钉钉与这些产品共用企业推理采购合同的硬证据。**影响：**多 Key 可降低跨客户端配置与轮换摩擦，不代表每个 Key 有独立配额或可用于生产。

**腾讯｜用价格、流量保障与部署权利分层。** [TokenHub 产品页](https://cloud.tencent.com/product/tokenhub)把混元及第三方模型、按量、保障型资源、专属部署并列；[Coding Plan](https://cloud.tencent.com.cn/document/product/1823/130092)兼容 CodeBuddy Code、Claude Code 等，同时将企业级开发需求导向模型服务。混元 Hy4/Hy4 flash 分别面向更复杂与高频负载，底层有 [HCC](https://cloud.tencent.com/product/hcc)；[价格页](https://cloud.tencent.com/document/product/1823/130055)显示 Hy4 的半价为截至 12 月 31 日的限时安排，部分 DeepSeek 模型适用不同的峰谷规则。**待验证：**折扣到期后的实际成交价、订阅转生产 API 的比率，以及企业微信、腾讯会议与 TokenHub 是否出现可核验的统一预算与共同签单；不把潜在入口当作已实现需求。

**百度｜办公到研发有席位桥梁，千帆还有独立生产面。** 官方[百度搭子—Comate 指南](https://aca.bce.baidu.com/doc/Dumate/s/Zmxk31edz)显示，指定企业席位能登录 Comate AI IDE 并从办公入口打开代码工作区；[Comate 企业版](https://comate.baidu.com/zh/enterprise?track=pinzhuan2026news)提供组织知识库和成员级控制。与[千帆](https://intl.cloud.baidu.com/zh/product/qianfan)的文心及第三方 MaaS、[BCC GPU 实例](https://intl.cloud.baidu.com/zh/doc/BCC/s/amx4mzok1)对照，百度已有协作入口、代码入口和异构推理的产品组合。千帆 12 月 24 日更新的[API 文档](https://cloud.baidu.com/doc/qianfan-api/s/nmwbl4vtt?tab=guide)将旧助手对话接口标作将下线，目录保留 Responses、Messages、前缀缓存与批量推理；未核实具体切换比例。席位互通不代表千帆的 Token 额度或 GPU 合约已经合并。

**全球 Coding Agent｜基座模型升级与 Harness 升级是两种竞争。** **已确认：**[Anthropic 12 月 21 日公告](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)发布 Opus/Sonnet 5.6，保持各自前代的单位 Token 定价，并向 Claude Code 等产品分发。公司测试显示 Opus 在 Agentic Coding 和视觉空间任务进步；Sonnet 在部分编码测试进步，并非每个指标都改善。厂商测试使用不同推理强度，不据此给跨平台绝对排名。[Codex CLI 0.180.0，12 月 23 日](https://github.com/openai/codex/releases/tag/rust-v0.180.0)则补充可控推理强度、审批设置和长时 MCP 任务进度；同日[模型发布说明](https://help.openai.com/en/articles/9624314-model-release-notes)还确认部分 ChatGPT Work/Codex 用户旧 Sol/Terra 型号退出，OpenAI API 不受该次变更影响。**影响：**Claude 把新一代模型能力装进已有入口，Codex 加强长任务的执行控制。TRAE、Qoder、CodeBuddy、Comate 可借企业身份与工作流竞争；具体应对照同一仓库、权限和测试预算下的合并率、人工返工和耗时，而非用客户端版本号代替模型能力。

**海外 Neocloud｜四种生产能力，不是四条新增产能。**

| 玩家 | 本周已确认事实 | 影响与边界 |
|---|---|---|
| CoreWeave | [12 月 22 日](https://investors.coreweave.com/news/news-details/2026/CoreWeave-Expands-Data-Center-Security-With-Wireless-Intrusion-Detection/default.aspx)宣布与 Bastille 在部分数据中心部署无线入侵检测。 | 增强敏感训练和推理场景的机房安全能力；没有披露覆盖全部站点或新增 GPU。本周不重复计算上周融资。 |
| Lambda | [12 月 23 日](https://lambda.com/blog/ozzy-morales-joins-lambda)宣布引入数据中心工程负责人，覆盖电力、建设与投运验收。 | 供电与交付能力仍是 GPU Cloud 的硬约束；人事是执行信号，不是投产或订单。 |
| Nebius | [12 月 23 日 Token Factory 工程文章](https://nebius.com/blog)解释低精度量化的软硬件协同；12 月 21 日还提出用每次验证修复的推理成本衡量 Coding Agent。 | 效率与质量可成为托管优势；工程文章不能据此推出全模型的价格或利润。上周的实时 GPU 定价是渐进推出，并非本周已全面替换固定价。 |
| Crusoe | 据[官方变更日志](https://docs.crusoe.ai/updates/2026/)，GLM-5.3 计划于 12 月 24 日退出 Serverless Inference，流量自动改路由至 GLM-5.4，过渡 90 天。 | 变更显示托管平台掌握版本迁移与分发；生产用户仍需对时延、输出和价格回归验证。未独立核验实际切换量。 |

本期不把未能验证的融资、订单或芯片装机传闻作为基线。值得补入观察的模型方是月之暗面与智谱：第三方型号分别成为方舟套餐的新选择和 Crusoe 的迁移目标，但上架与默认迁移都不是付费份额或收入披露。

### 三、竞争格局变化

- **入口型全栈 Cloud：**字节更擅长把飞书组织上下文、豆包办公、TRAE 和方舟带进同一销售流程；阿里同时覆盖开放开发者生态、百炼和 PAI 项目；腾讯以混元、多模型 TokenHub 和 HCC 提供用量到专属资源的选择；百度以搭子／Comate 和千帆切入研发与行业生产。要判断哪家真正闭环，优先看默认路由、预算归集、生产条款和续约，而不是罗列 SKU。
- **国产全栈和独立生产池：**[华为云](https://www.huawei.com/en/news/2026/9/hc-agentic-infra-industry-ai)仍以 Agentic Infra、ModelArts 和 AgentArts 为参照，供给侧有昇腾生态；公告所述境外 AgentArts 商用时间是 12 月 30 日，截至本期仍是计划。SenseCore、并行科技和无问芯穹在中型 Multi-vendor 客户上可针对不同交付需求竞争，但不以缺少同口径数据的装机、Token 或收入做总排名。
- **软件及异构效率层：**清程极智继续归入 **AI Infra基础软件／异构算力效率层**。 [赤兔开源项目](https://github.com/thu-pacman/chitu)和[八卦炉产品](https://www.qc-ai.cn/products/bagualu)分别对应跨芯片 Serving 与集群训推优化；无问芯穹还经营面向用户的[异构 Cloud 与模型服务](https://docs.infini-ai.com/)，基流科技按集群工程与运营产品观察。三者可在模型移植、调度和集群验收上比较，不能拿适配清单或合作发布折算成 Cloud 份额。本期未找到改变清程极智分类的可验证收入、在营可售算力规模或长期容量合同。

### 四、对 GPUaaS 与 Inference／Token 的影响（未来 3—12 个月）

**GPUaaS。** 未来一季，企业入口聚合后的稳定基荷有利于预留集群；Agent 并发、促销和批处理产生的突发需求则更适合弹性或可中断池。到 6—12 个月，Cloud 除了卡型和小时价，还要按供电交付日、可预留并发、网络/存储和验收条款竞争。若上层平台把低波动负载留在自有 GPU 池、把尖峰外包，独立 Neocloud 会承受闲置与交付两端风险。只接 Overflow 又不给保底，很难支撑新建重资产。

**Inference／Token。** 区分三层价格：每百万 Token 刊例价、套餐或合同中的实际结算价、每个验收任务的全成本。以方舟 120 元／40,000 AFP 的档位作情景示例，若只用掉一半额度，每千个已消耗 AFP 的月费分摊是 6 元，而不是用满时的 3 元；这不是 Token 价格，也不含超额费。相同模型下仍要计输入/输出、缓存、推理强度、并发、工具费用及失败重试。通用 Token 可能受挤压，但有时延、可用性、数据驻留和版本稳定要求的服务可单独定价；单位价格便宜不代表独立平台毛利或客户总成本更好。

**大模型公司与 Token Hub。** 有办公、研发或行业入口的模型方更容易保留客户关系；无入口的厂商可通过多 Cloud 上架换规模，但面临 Flash/旗舰替换、迁移规则及批发折扣。Token Hub 的防御应由模型数量转向版本兼容、预算与用量审计、故障切换以及专属吞吐。反面情景是企业坚持多模型、多云隔离并自有路由：届时中立 Hub 的路由优势更有价值，而入口厂商的锁定效果更弱。

### 五、对 SenseCore 商汤大装置的具体传导

1. **卖生产保底，按场景分池。** 对独立模型公司、Token Hub 和企业 Agent 供应商报价「预留基荷＋弹性峰值」，按模型版本、并发、P95 首 Token 时延和故障恢复写清验收条件。对大厂优先争取国产适配、特定地域和灾备，而非假定能够拿到主供应商席位。
2. **用同任务实测决定是否转卡。** 选一个有深度上下文的研发流程和一个高频行业问答，在同版本、同质量门槛、同负载分布下比较现有池与国产池。用「GPU 折旧/租赁、电力、网络、存储、运维与第三方费用 ÷ 达标任务数」作为采购比较口径，附上有效 Token/GPU 小时、失败率和峰值 95 分位时延。赤兔、八卦炉或其他软件合作应以客户可复现结果和运维成本验收，而不是芯片已适配即算交付。
3. **保留客户可迁移性和供给纪律。** 对接多入口时保留独立用量账单、稳定模型 ID、灰度与回滚机制，把模型迁移作为可收费生产服务。增配前以 Take-or-pay、预付款或客户自有设备运营覆盖下行；[12 月 9 日昆明国产智算集群签约](https://sensetime.com/cn/news/sensecore-kunming-computing-cluster-20261209-1036)看实际通电、调度、验收和付费负载，不能把签约规划写成已运营容量。

### 六、未来观察指标及风险

| 要验证的判断 | 观察指标／风险 |
|---|---|
| 统一入口能形成复购 | 飞书、豆包工作、TRAE 与方舟的共同签约及跨产品利用率；观察付费用量、超额率、续约和第三方模型份额，区分飞书额度与 AFP。 |
| 国内 Cloud 能把试用变成生产 | 百炼交互订阅转生产 API 的比率；腾讯限时折扣结束后的实际价格与保障资源签单；百度搭子到 Comate、千帆的转化；华为境外计划的实交付。 |
| Agent 能降低实质成本 | 固定任务集比较通过验证的单任务成本、P95 完成时间、返工与人工审批；警惕长上下文、失败重试、模型自动迁移放大预算。 |
| Neocloud 与 SenseCore 能兑现产能 | 已通电、已验收、已签约、已计费四层分别跟踪；盯预留利用率、回款和承诺覆盖。GPU 换代、电力延迟及单客户集中会放大风险。 |
| 清程极智跨过软件商业化门槛 | 跟踪赤兔/八卦炉版本、国产芯片与主流模型兼容、同 SLO 下 Token 产出和调度效率、开源贡献、融资与联合交付、标杆客户复购、可核验订单及标准化交付比例。只有确认 Cloud 收入、可售算力规模或长期容量合同之一，再重评 GPU Cloud 归类。 |

---

## 2026-12-18｜豆包统一办公与Coding订阅，Nebius改卖实时Capacity：AI Infra进入入口＋市场化调度阶段

> **观察区间：** 2026年12月12日—12月18日  
> **口径说明：** “已确认事实”指公司公告、官方产品文档、监管文件或财报；“可信报道”指有明确消息源但尚未由相关公司完整确认的信息；“公司口径”保留企业自报ARR、Token量、性能与Benchmark，不直接等同于审计Revenue、第三方复现结果或可持续Gross Margin；“分析判断”是本周报对未来3—12个月的推演。

### 一、核心结论

1. **字节跳动第一次把模型、办公、Coding Agent与企业协作做成可统一采购的AI Portfolio。** 火山引擎确认豆包工作、TRAE与飞书已打通统一账号和统一订阅；飞书AI额度又覆盖豆包工作、TRAE、AI同事、火山Managed Agents等产品。竞争单位由单个模型API或单个席位，升级为“企业身份、权限、上下文、Agent执行与Token额度”的整套合同。

2. **豆包的规模口径显示，模型入口已经成为真实的Cloud需求池，但不能把ARR直接当作火山引擎AI Cloud收入。** 公司披露豆包大模型日均调用超过400万亿Token、字节大模型业务ARR突破500亿元，豆包工作和飞书合计ARR超过65亿元；这些是公司口径，可能包含订阅、模型、应用与关联业务，不能与GPUaaS Revenue或审计收入直接横比。

3. **海外Neocloud正在同时金融化和市场化。** CoreWeave以投资级客户长约为基础完成43亿美元非追索融资；Nebius宣布以实时市场价格、定期集群、闲置Capacity返还和折扣替代固定PAYG GPU价格；Crusoe取得四年B300承诺并把Dedicated Cluster、Managed Inference和API分发放进同一客户关系。竞争不再只是卡型与小时单价，而是合同质量、交付速度、定价机制和Production Stack。

4. **Coding Agent正在从“一个模型＋一个IDE”变成可组合的Agent Team与多入口分发。** TRAE上线Agent Team，阿里Qwen Code同时接入Token Plan、Coding Plan和按量API；腾讯Hy Token Plan兼容Claude Code、Codex CLI等工具。Codex和Claude Code仍是全球Harness标杆，但Cloud厂商正在把模型、额度与第三方Harness解耦，以跨入口分发争夺持续Token消耗。

5. **SenseCore的机会不是复制豆包的应用入口，而是成为多入口背后的中立Production Capacity。** 应把企业订阅、Token Hub、Coding Agent和模型公司的波动需求，转成Reserved Inference、Dedicated Pool和结果SLA；同时建立更细的期限与价格机制，避免只用统一卡时价出售不同价值的Capacity。

### 二、关键动态及影响

#### 1. 字节跳动：从“模型＋三个产品”升级为统一企业AI合同

**已确认事实。** 12月16日火山引擎FORCE大会官方综述披露：

- 豆包大模型日均Token调用量超过400万亿，同比公司口径增长6倍；截至11月底，字节跳动大模型业务ARR突破500亿元；
- 上年度累计使用超过1万亿Token的火山引擎企业客户由2025年的100家增至500多家；豆包工作8月发布以来，通过豆包工作和飞书累计使用超过1万亿Token的企业超过100家；
- 豆包工作上线不足4个月，日活用户超过1200万；飞书与豆包工作合计ARR突破65亿元；
- 豆包工作与飞书共用企业账号和权限体系，豆包工作、TRAE与飞书打通统一账号和统一订阅；
- 火山引擎发布全托管Agent服务火山Managed Agents、知识引擎veKnow，并升级Agent-Native Cloud与AI Trust。

来源：[火山引擎FORCE大会官方综述，2026-12-16](https://docs.volcengine.com/docs/force/02-efficiency-growth-agent-foundation?lang=zh)、[豆包工作＋飞书官方演讲材料](https://docs.volcengine.com/docs/force/03-personal-to-enterprise-value?lang=zh)。

**已确认事实。** 飞书最新AI版本规则显示，统一AI额度可消耗豆包工作、TRAE、AI同事、火山Managed Agents、多维表格AI、CodeM等能力；Managed Agents按任务实际用量计费，底层模型调用按火山官方价格计算。这意味着统一订阅不是简单Bundle，而是带有权限、计量、额度和任务执行的FinOps入口。[飞书AI版本权益与额度规则](https://www.feishu.cn/hc/zh-CN/articles/629644238181-%E9%A3%9E%E4%B9%A6-ai-%E7%89%88%E6%9C%AC%E6%9D%83%E7%9B%8A%E4%B8%8E%E9%A2%9D%E5%BA%A6%E6%B6%88%E8%80%97%E8%A7%84%E5%88%99%E8%AF%B4%E6%98%8E)。

**分析判断。** 字节的闭环已经从“豆包模型—火山方舟”扩展为：

> 豆包／飞书企业入口 → 统一身份与业务上下文 → TRAE／AI同事／Managed Agents执行 → 统一额度 → 火山模型与Cloud结算。

它对阿里、腾讯、百度形成的压力，不只是模型Benchmark或API价格，而是谁能同时控制企业账号、开发者入口、业务上下文、Agent运行时和账单。未来3—12个月，Cloud AI Infrastructure的增量将越来越由上层订阅产生，再由平台内部决定使用自研模型、第三方模型或自有GPU池。

#### 2. 模型Portfolio：GenMedia和世界模型扩大Token与GPU需求的形态

**已确认事实。** 火山引擎同时发布Seedance 2.6、Seed3D 3.0、Seed 2.2 turbo，并预览Seed-World 1.0。后者强调可交互世界、物理规律、长时一致性与状态记忆。其影响并非只增加视频Token，而是把负载从短时API请求扩展到长时间、状态化、需要GPU与存储协同的生成和模拟任务。

**公司口径／待验证。** 火山引擎称多款GenMedia模型达到SOTA，但本期没有独立第三方复现足以统一比较其质量、延迟与单位成本。对AI Infra更关键的待验证指标是：每秒生成成本、并发下P95延迟、缓存与状态存储成本，以及是否形成可持续企业Revenue。

#### 3. 阿里、腾讯、百度、华为：入口策略继续分化

**已确认事实。** 阿里百炼12月15日更新Qwen Code接入，允许开发者在同一CLI、桌面版和IDE插件中选择Token Plan、Coding Plan或标准按量API；Qoder Cloud Agents也在与Alibaba Cloud Agent Sandbox做BYOC集成。阿里的路径是“Qwen/Qoder入口＋百炼多计费层＋云端Sandbox”。[Qwen Code接入文档](https://help.aliyun.com/zh/model-studio/qwen-code)、[Alibaba Cloud社区更新](https://www.alibabacloud.com/blog/)。

**已确认事实。** 腾讯TokenHub的Hy Token Plan面向Agent工作负载，兼容Claude Code、Codex CLI、OpenCode、Cline等工具，并使用统一积分额度；平台同时提供按量、保障型资源和专属部署。腾讯的差异化在于微信／企业微信／腾讯会议等入口潜力，但本周未见与字节统一订阅同等粒度的新合同证据。[腾讯云Hy Token Plan](https://cloud.tencent.com/document/product/1823/130060)、[TokenHub产品页](https://cloud.tencent.com/product/tokenhub)。

**已确认事实。** 百度千帆继续以Agent引擎、MCP工具、模型服务和企业服务为核心，强调OpenAI兼容API与高性能推理；华为云继续推进Agentic Infra、ModelArts Next和AgentArts。**本周没有发现足以改变竞争排序的新规模披露或大额Capacity合同**，因此不机械放大常规更新。[百度千帆](https://intl.cloud.baidu.com/zh/product/qianfan.html)、[华为云Agentic Infra](https://www.huawei.com/en/news/2026/9/hc-agentic-infra-industry-ai)。

#### 4. Coding Agent：Agent Team把推理负载从会话变成并行任务

**已确认事实。** TRAE于12月14日上线Agent Team，允许按项目组建多个专业Agent，并通过Agent Flow在云端持续协作。相比单一对话式Coding Agent，多Agent并发会提高任务时长、上下文读写、工具调用和失败重试，推动需求从低延迟单请求转向“并发任务＋长时运行＋可恢复状态”。[TRAE Agent Team公告](https://forum.trae.cn/t/topic/612674)。

**分析判断。** Codex、Claude Code、TRAE、Qwen Code和其他Harness会越来越像可替换的客户端；真正难迁移的是企业代码权限、Sandbox、模型路由、预算控制、任务历史和生产部署。模型公司若只提供API而缺少Harness与Cloud集成，会被Token Hub压缩议价权；Token Hub若没有企业身份和工作流入口，又会被飞书／豆包工作、Qoder等上层产品截流。

#### 5. 海外Neocloud：融资、定价与训推一体化同时变化

**已确认事实。** CoreWeave 12月14日完成43亿美元延迟提款贷款，利率为SOFR＋300bp、期限至2032年，融资主体获得A-/Baa1/A(low)评级，并以投资级客户长期合同现金流偿还。公司称其加权平均债务成本已从2025年IPO时的12.2%降至2026年三季度末的7.9%。这表明优质客户长约正在把Neocloud项目融资推向基础设施资产融资，而不是依赖母公司信用。[CoreWeave公告](https://investors.coreweave.com/news/news-details/2026/CoreWeave-Closes-4-3-Billion-Investment-Grade-Financing-Facility-Further-Capitalizing-on-the-Strength-of-its-Contracted-Customer-Demand/)。

**已确认事实。** Nebius 12月17日宣布用Capacity marketplace替代固定GPU PAYG价：Instances按市场价格，Clusters按明确期限采购，并允许未使用GPU获得Capacity rebate或释放。12月15日推出Echo Builder mode，可由Agent规划Inference集群，并通过MCP Gateway连接Claude与Codex。[Nebius平台更新](https://nebius.com/blog)。

**已确认事实。** Crusoe与Epochal签订四年合作，提供B300 Dedicated Cluster、训练、Inference驱动的数据生成、存储与Managed Inference；此前Crusoe在12天内交付H200集群，Epochal在90天内上线Time Portal。Crusoe还计划把Epochal API上架Managed Inference。[Crusoe与Epochal公告](https://www.crusoe.ai/resources/newsroom/crusoe-epochal-ai-partnership)。

**分析判断。** CoreWeave代表“客户合同证券化”，Nebius代表“GPU Capacity市场化”，Crusoe代表“客户生命周期一体化”。三者共同压缩只卖固定价GPU小时的中间商空间。

### 三、竞争格局变化

| 层级 | 本周领先动作 | 竞争含义 |
|---|---|---|
| 企业入口＋协作 | 字节：豆包工作、TRAE、飞书统一账号、订阅和额度 | 把办公、Coding、Agent与Cloud采购合并，Token需求在内部闭环 |
| 模型＋开发平台 | 阿里：Qwen Code／Qoder＋百炼多计费层；腾讯：TokenHub兼容多Harness | 通过模型路由和套餐覆盖Codex、Claude Code等入口 |
| Hyperscaler / Agentic Cloud | 华为、百度继续强化Agent平台和全栈AI Cloud | 有政企交付与国产算力优势，但需更强入口和可验证Token经济数据 |
| 海外Neocloud | CoreWeave融资；Nebius市场定价；Crusoe训推长约 | 从GPU库存竞争进入资金成本、期限管理和Production Stack竞争 |
| 中国独立AI Cloud | SenseCore、并行科技、无问芯穹 | 中型Multi-vendor客户仍是主战场；需用SLA、国产化和Inference效率摆脱卡时同质化 |
| AI Infra基础软件／异构效率 | 清程极智、无问芯穹软件栈、基流科技等 | 以训练／推理效率和集群工程创造价值，不应与Cloud Revenue混排 |

**清程极智观察。** 本周未发现清程极智新披露的可验证Cloud收入、可调度算力规模、长期Capacity合同或重大新融资。其官网仍将赤兔定位为生产级推理引擎、八卦炉定位为训练与异构算力软件栈；相关性能提升主要为公司口径，缺少本周新增的独立复现与商业规模证据。因此继续归入“AI Infra基础软件／异构算力效率层”，不进入Neocloud或GPU Cloud排名。[清程极智官网](https://www.qc-ai.cn/)。

### 四、对GPUaaS与Inference／Token的影响

#### 1. GPUaaS：统一卡时价将被期限、优先级和可释放性拆开

Nebius的Capacity marketplace提供了一个值得中国市场关注的定价样本：

- 临时、可中断任务用市场价或Spot；
- 确定期限的训练用Cluster合同；
- 稳定Inference用Reserved Capacity；
- 未使用容量可返还、释放或跨池调度；
- 高SLA、低延迟和最新GPU收取溢价。

**分析判断。** 未来3—12个月，GPUaaS刊例价的重要性下降，真正决定Gross Margin的是期限、预付款、优先级、可中断性、网络／存储绑定和SLA。中国独立AI Cloud若继续只报“某型号每卡时多少钱”，会同时被Hyperscaler的Portfolio折扣和聚合商的低价库存挤压。

#### 2. Inference／Token：应用订阅将成为需求聚合器

豆包工作、飞书和TRAE的统一订阅，把Token需求从开发者逐次API采购转为企业共享额度和任务消费。其直接后果是：

- 终端企业更关心每席位／每任务预算，而不是单模型每百万Token价格；
- 平台获得跨用户、跨模型平滑峰谷的能力，可提高GPU利用率；
- 模型供应商需要接受平台路由、组合折扣和更低的单位Token结算价；
- 利润池向身份权限、上下文、Agent Runtime、Sandbox、治理和结果SLA迁移。

**分析判断。** 公开Token单价仍会下降，但稳定生产负载的Gross Profit未必同步下降。能把多个入口汇聚到共享Inference Pool，并以缓存、Batching、模型路由、Speculative Decoding和异构调度降低有效Token成本的平台，仍可能扩大利润额。

#### 3. 大模型公司与Token Hub

大模型公司的议价能力将分化：拥有强消费者或企业入口者可以直接形成需求池；缺少入口者更依赖阿里百炼、腾讯TokenHub、火山方舟、硅基流动等分发。Token Hub则面临双向压力：上游模型持续降价，下游企业入口把持预算。其可持续壁垒必须从模型聚合转向路由质量、账单治理、企业SLA与多Cloud Capacity采购。

### 五、对SenseCore的具体传导

1. **把SenseCore定位为“中立的Production Capacity”，而不是另一个应用入口。** 与其复制飞书／豆包工作，不如成为模型公司、Token Hub、企业Agent平台和Coding Agent背后的Dedicated Inference与Overflow Pool。

2. **建立四档Capacity产品。** 至少拆分On-demand、Spot、Reserved Inference和Dedicated Cluster，并对期限、预付款、优先级、可中断性、SLA和闲置返还分别定价。借鉴Nebius的是市场机制，不是简单降价。

3. **以结果指标争取Multi-vendor客户的Primary Production Pool。** 合同应从GPU卡时升级为有效Token成本、P95／P99延迟、任务成功率、可用性、恢复时间和最低消费；让并行科技更偏弹性池、无问芯穹更偏异构迁移池，而SenseCore掌握核心生产池。

4. **把国产算力做成可验证的经济产品。** 与清程极智、无问芯穹、芯片厂商合作时，应统一公布同模型、同精度、同SLO下的Token/GPU/天、功耗、故障率和运维成本。软件优化可以采购或合作，但客户合同、调度数据和续约权必须留在SenseCore。

5. **用Anchor合同支持新增产能融资。** CoreWeave的非追索融资与Crusoe的四年B300合同说明，新增GPU和AIDC资本开支应尽量由投资级客户、Take-or-pay、预付款或客户共同出资承接，而非先买卡再寻找流量。

6. **把昆明等国产智算项目与真实负载绑定。** 12月9日商汤大装置与昆明市呈贡区签约建设万P国产智算集群是供给侧进展；下一步需要披露芯片构成、上线节奏、Anchor客户、利用率、Token产出与合同期限，才能判断其是否形成可盈利的有效Capacity。[商汤大装置公告](https://sensetime.com/cn/news/sensecore-kunming-computing-cluster-20261209-1036)。

### 六、未来观察指标及风险

1. **字节Portfolio兑现：** 统一订阅的企业数、付费渗透、AI额度消耗、豆包工作／TRAE／飞书交叉使用率，以及500亿元ARR的可比口径。
2. **Agent经济性：** 每任务Token、任务成功率、平均执行时长、重试率、Sandbox与存储成本；避免用调用量替代商业价值。
3. **GPU市场定价：** Nebius实时价格、Capacity rebate和集群期限结构是否改善利用率与Gross Margin，是否被其他Neocloud复制。
4. **融资质量：** CoreWeave融资对应的客户集中度、项目验收、提款节奏和自偿覆盖倍数；长约不等于已交付Revenue。
5. **训推一体化：** Crusoe－Epochal四年B300合同的实际部署规模、Managed Inference占比和API分发收入。
6. **中国大厂对照：** 阿里是否把Qoder、Qwen Code、百炼和钉钉进一步统一采购；腾讯是否把TokenHub与企业微信／腾讯会议打通；百度和华为是否披露可比的Agent Token量与生产合同。
7. **SenseCore：** 昆明万P集群的芯片、上线进度与客户承诺；日均Token量、有效Token成本、Reserved Inference占比与国产GPU利用率。
8. **清程极智：** 赤兔／八卦炉的新版本、国产芯片与主流模型适配、开源活跃度、可复现Benchmark、标杆客户、标准化软件收入与长期合同。未出现Cloud收入或可调度Capacity证据前，不调整分类。
9. **风险：** 公司自报ARR和Token量口径不透明；Agent多步调用可能造成Token膨胀而非价值增长；GPU市场价波动可能降低收入可预测性；长约与债务会在交付延迟、客户集中或技术换代时放大资产负债表风险。

---

## 2026-12-11｜CoreWeave为Backlog锁定95亿美元，Token结算进入分钟级：AI Infra转向资金＋控制平面竞争

> **观察区间：** 2026年12月5日—12月11日  
> **口径说明：** “已确认事实”指公司公告、官方产品文档、监管文件或财报；“可信报道”指有明确消息源但尚未由相关公司完整确认的信息；“公司口径”保留企业自报规模、性能与Benchmark，不直接等同于审计Revenue、第三方复现结果或可持续Gross Margin；“分析判断”是本周报对未来3—12个月的推演。

### 一、核心结论

1. **Neocloud竞争从“谁有最大Backlog”进入“谁能把Backlog融资、部署并验收”。** CoreWeave本周披露超过95亿美元新增母公司及资产层资本，包括30亿美元股权、43亿美元延迟提款贷款、约6.5亿美元ATM融资及超过15亿美元新增客户预付款，并称这些安排将满足现有Backlog至2027年的剩余母公司资本需求。客户合同只有被股权、贷款、预付款和项目交付共同承接，才会成为可兑现的Capacity。

2. **海外AI Cloud正在快速补齐Hyperscaler的Production Control Plane。** Nebius与Cloudflare将AI Cloud连接全球Edge、安全和低时延交付；Crusoe同时上线Managed Post-training、MLflow和低延迟Inference档位。Neocloud不再满足于裸GPU，而是在训练、评估、推理、安全、网络和可观测性之间建立完整生产闭环。

3. **Token Hub的竞争从模型数量和刊例价进入分钟级结算、额度隔离与使用政策。** 腾讯TokenHub把生文模型按量计费由小时聚合升级为一分钟聚合，调用约5分钟扣费、约20分钟出账；阿里明确Token Plan、Coding Plan和按量API使用不同Key、Base URL与配额，并限制交互订阅用于生产自动化。平台开始像Cloud FinOps系统一样管理Token，而不只是API目录。

4. **Coding Agent的商业单位正在分裂为“席位／调用／Token／Harness”四种计费层。** Codex与Claude Code继续高频迭代，但国内Cloud正在把同一模型接入TRAE、CodeArts、Claude Code、Codex、OpenCode等多个Harness，并通过独立订阅Key、团队席位、Credits和Production API划分成本责任。未来不能再用单一每百万Token价格比较Coding产品。

5. **SenseCore应把融资能力、实时计量和Production Control Plane纳入核心产品，而不是只证明GPU规模。** 对中型Multi-vendor客户和Token Hub，应以预付款／Take-or-pay支持新增Capacity，以分钟级成本、有效Token和SLA管理推理池，并把安全、路由、模型版本和结算做成客户可见的控制面。清程极智本周没有新增可验证Cloud Revenue、可调度算力规模或长期Capacity合同，继续归入AI Infra基础软件／异构算力效率层。

### 二、关键动态及影响

#### 1. CoreWeave：95亿美元资金组合把合同Backlog转成可交付Capacity

**已确认事实。** CoreWeave 12月7日披露一组总额超过95亿美元的母公司及资产层资本交易：

- 30亿美元股权发行，包括普通股与预融资认股权证；
- 2026年第四季度通过ATM计划已获得约6.5亿美元；
- 预计从一名新客户获得超过15亿美元新增预付款；
- 另行完成43亿美元Delayed Draw Term Loan融资安排；
- 公司称这些资金预计可满足现有Backlog至2027年的剩余母公司资本需求。

公司同时表示，结合Q3业绩时披露的客户预付款与保证金，Q3电话会后三个月预计收取的客户预付款与保证金合计超过105亿美元。[CoreWeave融资公告，2026-12-7](https://investors.coreweave.com/news/news-details/2026/CoreWeave-Advances-Financing-Strategy-to-Fund-Existing-Backlog-Through-2027/)

CoreWeave 12月10日还宣布计划在佛罗里达州Indiantown建设192.5MW AI数据中心园区；该项目处于规划阶段，不能视为已经上线Capacity。[CoreWeave佛州项目公告，2026-12-10](https://investors.coreweave.com/news/news-details/2026/CoreWeave-Joins-Fontainebleau-Digital-and-Warfield-18-on-Planned-Development-in-Indiantown-Florida/default.aspx)

**分析判断。** 这组交易验证了AI Infra的项目融资链条：

| 环节 | 资产／合同 | 主要风险承担者 |
|---|---|---|
| 客户需求 | 长期合同、预付款、保证金 | 客户承担部分需求与取消风险 |
| 母公司资本 | 普通股、ATM、认股权证 | 股东承担稀释与早期建设风险 |
| 项目／资产融资 | DDTL、GPU／数据中心抵押融资 | 债权人承担交付与抵押物回收风险 |
| 建设与上线 | 电力、机房、GPU、网络、软件 | Neocloud承担延迟、超支与验收风险 |
| Revenue兑现 | Capacity交付、运行、客户验收 | 客户与供应商共同承担SLA和利用率风险 |

因此，Backlog质量不能只看名义金额，还要看预付款比例、取消条款、客户集中度、设施送电、融资成本和验收节奏。CoreWeave的优势是能同时调动客户资本、股权和资产融资；代价是股权稀释、利息负担以及高强度交付要求。

#### 2. Nebius×Cloudflare：AI Cloud与Edge、安全和流量入口合并

**已确认事实。** Nebius与Cloudflare 12月8日宣布合作，把Nebius AI Cloud与Cloudflare全球Edge网络和安全平台结合，为企业AI应用提供低时延交付、扩缩容和访问保护。[Nebius与Cloudflare公告，2026-12-8](https://nebius.com/newsroom/cloudflare-and-nebius-partner-to-simplify-and-secure-ai-production-for-enterprises)

**分析判断。** 这项合作补上了Neocloud相对Hyperscaler的三个短板：

- 全球用户到模型端点的网络与低时延入口；
- API、Agent和模型端点的安全防护；
- Enterprise现有网络与安全采购渠道。

对Inference而言，GPU只决定后端计算的一部分；用户实际体验还受Edge路由、TLS、缓存、连接复用、流量清洗和跨区域故障切换影响。Nebius如果能把这些能力与Token Factory统一计量，就能从“GPU供应商”向“AI应用生产平台”上移。

但双方尚未披露客户、Revenue、定价和最低承诺，不能将合作公告直接折算为Backlog或Gross Margin改善。

#### 3. Crusoe：补齐Post-training、模型生命周期与低延迟Inference

**已确认事实。** Crusoe 12月8日发布三项Managed AI能力：

- Managed Post-training：用户可在本地编写强化学习或Fine-tuning循环，由Crusoe托管GPU执行，目前为Private Preview；
- Managed MLflow：提供实验追踪、LLM Trace和模型评估，Public Preview期间免费；
- Serverless Inference Fast Tier：按请求选择低延迟档位，面向交互式推理和多轮Agent。

来源：[Crusoe Cloud更新日志，2026-12-8](https://docs.crusoe.ai/resources/changelog/index.html)

**分析判断。** Crusoe正在把原本分散给GPU Cloud、训练平台、MLOps和Inference Cloud的收入层合并。其潜在闭环是：

> 基础设施Capacity → Post-training → 实验与评估 → Serverless Inference → Fast Tier溢价。

如果客户的模型、评估数据和生产端点都留在同一平台，迁移成本和Revenue质量会高于单纯GPU租赁。但Private／Public Preview不等于成熟商业化；需要继续验证付费转换、模型兼容、任务成功率和Fast Tier毛利。

#### 4. 腾讯TokenHub：分钟级结算使Token进入实时FinOps

**已确认事实。** 腾讯云宣布自12月10日起逐步把TokenHub生文模型后付费资源的结算从自然小时聚合改为一分钟聚合，预计调用结束约5分钟完成扣费、约20分钟完成出账，并计划12月31日前完全生效；模型单价与计费规则不变。[腾讯云TokenHub结算调整，2026-12-10](https://cloud.tencent.com/announce/detail/2608)

**分析判断。** 这次更新没有降低模型价格，却比一次促销更接近企业生产需求：

- Agent团队可以更快发现异常调用与Token泄漏；
- 财务与工程团队可以把成本对应到分钟级任务、模型或流量峰值；
- Token Hub可以更精确地做额度、预算、预警和停服；
- 推理平台更容易用实时成本数据调度不同模型和Capacity。

当Agent从单轮问答变成长任务、自动触发和多Agent协作后，小时级账单可能在发现异常时已经产生大量费用。分钟级结算把Token Hub从模型API市场推向实时计量与FinOps控制层。

#### 5. 阿里Token Plan：交互订阅与Production API正式分离

**已确认事实。** 阿里云更新的Token Plan文档明确：

- Token Plan、Coding Plan和按量付费分别使用不同API Key与Base URL；
- Team Edition按席位订阅，提供成员用量分析与SSO等能力；
- Token Plan仅用于Coding和Agent工具的交互调用，不允许用于自动化脚本、应用后端或非交互批量任务；
- 本周Team Edition增加Kimi K3.1 Pro，个人版与团队版增加视频模型happywan；此前已支持GLM-5.4和decision-model。

来源：[阿里云Token Plan FAQ，更新于2026-12-9](https://www.alibabacloud.com/help/en/model-studio/token-plan-faq)；[Token Plan产品动态，2026-12-8](https://help.aliyun.com/zh/model-studio/token-plan-product-updates)

**分析判断。** 这表明Cloud正在主动划分三种收入：

| 产品 | 计量单位 | 典型负载 | 平台风险 |
|---|---|---|---|
| Coding／Token订阅 | 席位、调用或Credits | 人机交互、开发者Agent | 高峰公平使用、滥用和转售 |
| 按量API | 输入／输出Token、任务 | 应用后端、自动化与生产Inference | 流量波动、SLA与单位成本 |
| Reserved Capacity | GPU、吞吐、SLO或最低消费 | 稳定大客户和Token Hub | 利用率、交付和客户集中 |

订阅套餐看似更便宜，但不能简单用订阅价推算生产Token价格；生产自动化被引导回按量API或Reserved Capacity，平台借此保护Gross Margin与服务稳定性。

#### 6. 字节、华为及全球Coding Agent：本周是产品化推进，不是排序重置

**已确认事实。** 飞书当前AI产品图谱已把豆包工作、TRAE、CodeM、Managed Agents、多维表格AI、企业治理和协作产品纳入同一入口；火山引擎12月活动商品同时覆盖Coding Plan、Agent Plan、豆包模型、TRAE企业版与AI统一节省计划。[飞书AI产品说明](https://www.feishu.cn/hc/zh-CN/articles/257240089464-%E5%BF%AB%E9%80%9F%E4%BA%86%E8%A7%A3%E9%A3%9E%E4%B9%A6-ai)；[火山引擎AI普惠季规则](https://docs.volcengine.com/docs/acitvity-rule/mega-sale?lang=zh)

华为CodeArts近期更新跨仓知识、Skill按需加载、项目空间和团队套餐；OpenAI Codex于12月9日发布0.175.0，Claude Code继续进行CLI、插件与Gateway迭代。[CodeArts更新日志](https://codearts.huaweicloud.com/changelog.html)；[Codex Releases](https://github.com/openai/codex/releases)；[Claude Code Releases](https://github.com/anthropics/claude-code/releases)

**分析判断。** 本周没有足以重置Codex、Claude Code与国内产品排序的新旗舰模型或大型客户数据。真正持续发生的变化是：

- Harness与模型解耦，同一工具可切换多个模型和Token Plan；
- Cloud通过Key、Base URL、席位和使用政策重新掌握结算；
- 企业知识、MCP、技能和项目空间成为迁移壁垒；
- Coding Agent越来越像Cloud消耗入口，而非独立IDE功能。

### 三、竞争格局变化

#### 1. Neocloud排序新增“资本闭环”和“Production Control Plane”两条轴

| 玩家 | 本周变化 | 竞争含义 |
|---|---|---|
| CoreWeave | 超过95亿美元资金组合，佛州192.5MW规划 | 继续领先合同融资与大规模交付，但财务杠杆和稀释风险上升 |
| Nebius | 与Cloudflare连接Edge和安全 | 加速进入Enterprise Production，需验证商业转化 |
| Crusoe | Post-training、MLflow、Fast Inference | 从AI Factory向模型全生命周期平台延伸 |
| Lambda | 本周无改变排序的新披露 | 继续观察长期Capacity融资、设施交付和客户验收 |

这四家公司不再只比GPU型号与卡时价格。未来领先者必须同时具备：客户Backlog、融资、站点交付、模型生命周期、Inference、网络安全和企业GTM。

#### 2. 中国大厂：模型更开放，结算和企业身份更封闭

阿里Token Plan、腾讯TokenHub、火山Agent Plan都在快速接入外部模型，降低客户对单一模型的依赖；但API Key、Credits、席位、账单、企业知识和工具连接沉淀在平台内部。

因此大厂新的锁定方式不是“只能用我的模型”，而是：

> 任何模型都可以用，但必须经过我的身份、Harness、控制面和结算系统。

百度智能云本周没有改变排序的新产品或财务披露；继续观察千帆、Comate、Token Exchange与百度搜索／企业Cloud能否形成同样的使用与结算闭环。

#### 3. 运营商Token Factory继续推进，SenseCore竞争边界上移

天翼云与无问芯穹的翼芯智能仍是国内国产Inference最值得跟踪的新组合。本周无问芯穹进一步强调Token生产、自我进化式Agentic Infra与中国电信生态合作，但公开信息仍以战略和技术口径为主，首批商业客户、收入、可售Token产能与Gross Margin尚未披露。

对SenseCore而言，竞争不再只是与无问芯穹比较软件，也不只是与天翼云比较GPU资源，而是与两者联合后的Capacity、推理效率、TokenHub、政企渠道和资本成本比较。

#### 4. 清程极智固定观察：没有改变分类的硬证据

本周未发现清程极智在赤兔（Chitu）、八卦炉／Bagualu、融资、标杆客户、标准化收入、可调度GPU规模或长期Capacity合同方面出现足以改变竞争位置的新增公开材料。

因此：

- 继续归入“AI Infra基础软件／异构算力效率层”；
- 与无问芯穹比较推理引擎、国产芯片适配、集群效率和商业化；
- 与基流科技比较集群工程、交付与运营能力；
- 不将产品兼容范围、Benchmark或合作伙伴数量直接换算为Cloud Revenue或GPU Cloud排名。

### 四、对GPUaaS与Inference／Token的影响

#### 1. GPUaaS：资本成本成为卡时底价的重要组成

CoreWeave的资金组合说明，同一张GPU的经济成本不仅取决于采购价和电力，还包括：

- 股权稀释与目标回报；
- 贷款利率和抵押条件；
- 客户预付款折扣；
- 建设延期与验收风险；
- 新旧GPU代际折价；
- 未被Take-or-pay覆盖的空置Capacity。

融资更强的Neocloud可以提前建设并获得规模优势，但高资本成本会限制长期低价。GPUaaS公开价格下行不代表资产回报压力消失，反而可能把弱合同、弱融资的供应商率先挤出市场。

#### 2. Inference／Token：实时计量与服务分层扩大第二利润池

Inference正在从统一API价分裂为：

- Standard／Fast服务档位；
- 按量Token与订阅Credits；
- 交互工具与Production API；
- Serverless与Reserved Capacity；
- 公共端点与Private／Sovereign部署。

平台可以针对Latency、稳定性、容量保障和治理收取不同价格。Token刊例价可能继续下降，但实时结算、Fast Tier、私有部署和最低消费能形成新的Gross Profit层。

#### 3. Token Hub：从API聚合器升级为FinOps与策略控制面

真正有壁垒的Token Hub应同时做到：

1. 多模型与多Cloud路由；
2. 分钟级用量、预算、异常检测和账单；
3. Cache、Batching和P／D调度；
4. 交互订阅、生产API与Reserved Capacity的策略隔离；
5. 企业身份、权限、审计和数据边界；
6. 按任务、部门、Agent与客户分摊成本。

只提供统一API和价格比较的平台会被Hyperscaler、Agent入口或模型公司自营平台压缩。

### 五、对SenseCore的具体传导

#### 1. 把融资方案纳入销售，而不是签单后再找资金

对新增Dedicated Cluster或大型Inference池，合同阶段就设计：

- 预付款与保证金；
- Take-or-pay和最低消费；
- Capacity上线与验收里程碑；
- 客户延迟或取消的补偿；
- 设备残值和替代负载；
- 银行、融资租赁或客户共同出资结构。

目标是让每一笔CAPEX都有对应的可融资合同，而不是依靠集团资产负债表承担全部需求风险。

#### 2. 建立分钟级Token Cost Ledger

SenseCore应按客户、模型、芯片、集群、服务档位和时间段记录：

- 输入／输出有效Token；
- Prefill／Decode GPU时间；
- Cache命中、Batch Size与排队；
- TTFT、TPOT、P95／P99；
- 故障、重试和无效Token；
- 电力、折旧、软件与运维成本。

这样才能从“GPU利用率高”升级为“每分钟、每任务、每客户Gross Profit可见”，并支持异常止损与动态路由。

#### 3. 将Production Control Plane产品化

面对Nebius＋Cloudflare和Crusoe全生命周期平台，SenseCore需要把已有工程能力包装为标准产品：

- 模型注册、评估与灰度发布；
- 多芯片路由和回退；
- Dedicated／Serverless Inference；
- Private Endpoint、权限与审计；
- 实时账单、预算和SLA；
- 版本升级、容量预测与灾备。

客户购买的不应只是集群运维项目，而是可持续升级的生产平台。

#### 4. 中型Multi-vendor客户仍是核心，但应争取结算与控制面

在年GPU／Inference预算1,000万至1亿元的客户中，即使SenseCore只占50%资源，如果掌握核心模型部署、实时计量、灾备和SLA，也能成为Primary Production Cloud。反之，即使提供较多GPU但客户的路由、TokenHub和账单由其他平台控制，SenseCore仍可能被降格为可替换的Capacity供应商。

#### 5. 与清程极智、无问芯穹等合作时保留经济数据与客户权

软件效率合作必须明确：

- Benchmark与生产SLO共同验收；
- Token成本改善如何分成；
- 性能、故障和用量数据归属；
- 推理引擎替换权与版本升级责任；
- 终端客户、续约和定价权；
- 是否允许软件方通过其他Cloud复制同一优化。

### 六、未来观察指标及风险

1. **CoreWeave融资兑现：** 30亿美元股权、43亿美元贷款、客户预付款的实际到账、融资成本、稀释和2027交付进度。
2. **Backlog质量：** 客户预付款占比、取消权、集中度、验收节点及从Backlog转Revenue的速度。
3. **Nebius＋Cloudflare商业化：** 共同客户、集成深度、Edge／安全附加收入、延迟改善和渠道分成。
4. **Crusoe平台转化：** Managed Post-training和MLflow从Preview到付费的时间、Fast Tier价格与单位毛利。
5. **腾讯TokenHub FinOps：** 分钟级结算是否降低异常损失、提升企业留存，并进一步支持部门／Agent成本分摊。
6. **阿里订阅边界：** Token Plan团队席位、生产API转化、模型组合与订阅续费；避免用交互订阅价格推算生产Inference成本。
7. **字节FORCE大会：** 12月中旬是否披露豆包新模型、TRAE／飞书统一计费、Agent Plan客户和火山引擎Token用量的新数据。
8. **国产Token Factory：** 翼芯智能的首批芯片、模型、客户、可售产能和收入；无问芯穹公司口径与合资公司收入需分开。
9. **清程极智：** 赤兔／八卦炉的生产客户、可复现有效Token指标、标准软件收入、融资与长期Capacity合同。
10. **SenseCore风险：** 新增CAPEX缺少预付款；结算和Control Plane被Token Hub掌握；国产芯片名义Capacity增长快于可迁移生产负载。

### 结语

本周AI Infra没有出现一次简单的GPU价格拐点，而是出现了更重要的能力迁移：CoreWeave证明合同需要资本结构才能变成Capacity；Nebius和Crusoe证明Neocloud必须拥有安全、网络、Post-training、评估和Inference控制面；腾讯与阿里证明Token需要像Cloud资源一样被实时计量、分层和限制用途。

未来3—12个月，竞争单位将从GPU小时和百万Token，继续上移到“可融资合同＋可交付Capacity＋Production Control Plane＋实时结算”。SenseCore最值得争取的不是最大公开资源池，而是中立的Primary Production Cloud：既能把客户合同变成可融资产能，也能把每一张GPU变成可观测、可验收、可持续盈利的有效Token。

---

## 2026-12-04｜运营商买下推理效率层，主权AI工厂扩张：Token Factory进入产能＋渠道一体化

> **观察区间：** 2026年11月28日—12月4日  
> **口径说明：** “已确认事实”指公司公告、官方产品文档、监管文件或财报；“可信报道”指有明确消息源但尚未由相关公司完整确认的信息；“公司口径”保留企业自报用户、性能、规模与Benchmark，不直接等同于审计Revenue、第三方复现结果或可持续Gross Margin；“分析判断”是本周报对未来3—12个月的推演。

### 一、核心结论

1. **中国AI Infra出现比普通战略合作更深的结构变化：运营商Capacity与异构推理软件开始通过合资公司绑定。** 天翼云与无问芯穹设立翼芯智能，目标是把天翼云国产资源池、Token运营和政企入口，与无问芯穹的芯片适配、推理引擎和性能调优结合。竞争单位由“GPU卡时”上移为“国产芯片＋主流模型＋推理引擎＋行业GTM＋运维SLA”的完整Token Factory。

2. **海外Neocloud正在从跨区域GPU供给转向本地／Sovereign AI Factory与企业渠道。** NVIDIA宣布Crusoe、Nebius等在以色列分阶段部署合计超过20万张Blackwell与Rubin GPU；Nebius同时通过CDW、WWT、TD SYNNEX等伙伴扩大企业采购入口。地域合规、本地数据、渠道覆盖和交付服务正成为与GPU规模同等重要的竞争变量。

3. **模型正在快速商品化，Token Hub的差异化转向“最快上架＋统一订阅＋Agent工作流”。** GLM-5.4在本周几乎同步进入火山引擎Agent Plan、腾讯云TokenHub与Crusoe Serverless Inference；阿里Token Plan增加决策模型。单一模型的独占窗口继续缩短，利润将更多留在路由、缓存、身份、工具、沙箱、任务SLA和企业续费。

4. **Coding Agent竞争从补全与聊天进入多Agent编排、MCP和企业订阅。** 华为CodeArts本周增强Agent Team拓扑编排、MCP协同研发和套餐管理；Codex与Claude Code继续高频迭代CLI与运行时，但本周没有改变全球产品排序的重大模型发布。国内大厂的优势不在复制一个CLI，而在把Coding入口接入已有Cloud、身份、DevOps和行业交付。

5. **SenseCore面对的新对手不是单独的无问芯穹，而是“天翼云资源＋无问芯穹效率＋运营商政企渠道”的组合。** 应把核心指标从GPU利用率升级为每MW、每GPU、每合同周期的有效Token与Gross Profit，并用Dedicated Inference、国产迁移、验收型SLA和Primary Production Cloud守住中型Multi-vendor客户。清程极智仍归入AI Infra基础软件／异构算力效率层；本周没有新增可验证Cloud Revenue、可调度算力规模或长期Capacity合同。

### 二、关键动态及影响

#### 1. 天翼云×无问芯穹：从资源采购与技术合作进入实体化Token Factory

**已确认事实。** 无问芯穹11月30日披露，天翼云与无问芯穹合资设立的北京翼芯智能科技有限公司于11月26日揭牌。翼芯智能定位为推理技术服务商，计划把无问芯穹的异构适配和推理优化能力应用到天翼云资源池中的国产芯片，并适配DeepSeek、GLM、Kimi、千问等主流模型；目标客户包括政务信创、金融Private Deployment和智算中心Token服务。[无问芯穹官方公告，2026-11-30](https://www.infinigence-ai.com/news-updates/263.html)

天翼云的官方产品文档显示，其星辰TokenHub已设置面向央国企高安全场景的“可信Token专区”，提供模型授权、调用监控以及OpenAI／Anthropic兼容接口。[天翼云可信Token专区，更新于2026-11-24](https://www.ctyun.cn/document/11061839/11099422)

**可信报道。** 工商信息报道显示翼芯智能注册资本1.5亿元，天翼云与无问芯穹分别持股80.5%与19.5%。该股权口径来自公开工商信息转述，尚未在双方公告中完整披露，本文仅用于判断控制权，不将注册资本等同于实际投资额或未来Revenue。

**分析判断。** 这件事的意义不是新增一家软件公司，而是形成了更完整的商业闭环：

| 层级 | 天翼云贡献 | 无问芯穹贡献 | 合资公司可形成的产品 |
|---|---|---|---|
| Capacity | 国产芯片资源池、网络、机房、Cloud运营 | 异构调度和芯片适配 | 可交付的国产Inference Capacity |
| Token生产 | TokenHub、计量、客户流量 | 推理引擎、P／D架构、性能优化 | 按Token、吞吐或Reserved Capacity销售 |
| 企业入口 | 央国企、政务、金融渠道 | 模型公司、AI-native客户与技术生态 | 可信专区、Private Deployment与行业方案 |
| 运维与迭代 | Cloud SLA、合规、账户与账单 | 模型适配、版本升级、故障调优 | 标准化推理优化服务 |

过去软件栈企业通常通过项目费、授权费或技术服务费变现，Cloud Provider掌握资源和终端客户。合资模式使软件效率层开始分享Token产能与长期运营收入，也让运营商更快补齐“有国产卡、但有效Token不足”的缺口。

#### 2. NVIDIA以色列AI Factory：本地算力成为新一代Sovereign Cloud

**已确认事实。** NVIDIA 11月30日宣布，Crusoe、Nebius、Highrise AI和SDS AI将在以色列分阶段部署合计超过20万张Blackwell与Rubin GPU，计划持续至2030年，用于本地大规模训练与Production Inference。Nebius披露其在以色列拥有超过200MW签约Capacity并部署数万张GPU；Crusoe也将分阶段部署数万张Rubin GPU。[NVIDIA官方公告，2026-11-30](https://nvidianews.nvidia.com/news/nvidia-and-partners-power-israels-ai-infrastructure-buildout)

**公司口径。** “超过20万张GPU”和“200MW签约Capacity”是规划与签约口径，并非已经上线、验收或产生Revenue的运行规模；上线节奏、电力交付、客户合同和利用率仍需逐期验证。

**分析判断。** 上周BIS远程算力规则提高了跨境Cloud路由的合规成本，本周的以色列项目展示了另一条路径：把先进GPU、网络和推理软件直接放到客户所在的主权域。未来Neocloud的区域扩张不再只是寻找低价电力，而是同时满足：

- 本地数据与行业合规；
- 当地主权／公共部门客户；
- 可融资的电力和机房；
- GPU供应与平台验收；
- 本地销售、集成和支持。

这会抬高进入门槛，也削弱单纯“在海外租卡、向全球转售”的轻资产套利模式。

#### 3. Nebius：从开发者自助Cloud进入企业渠道分销

**已确认事实。** Nebius 12月1日宣布扩大全球伙伴生态，企业可以通过CDW、World Wide Technology、TD SYNNEX、Ethos和区域伙伴采购Nebius AI Cloud，并结合既有工具完成部署。[Nebius官方公告，2026-12-1](https://nebius.com/newsroom/nebius-expands-enterprise-access-to-its-ai-cloud-through-global-partner-ecosystem)

**分析判断。** Neocloud要从少数模型公司和超大合同扩展到Enterprise，必须补上Hyperscaler长期积累的渠道、账期、采购框架、认证与解决方案能力。伙伴体系可以降低获客成本，但也会带来渠道折扣、服务边界和最终客户可见性问题。

对CoreWeave、Lambda、Nebius、Crusoe的比较应增加“GTM可扩展性”这一轴：

- CoreWeave仍以超大客户合同、项目融资和大规模交付领先；
- Nebius同时推进AI Factory、Token Factory和企业渠道；
- Crusoe从能源与数据中心一体化继续向Serverless Inference和模型上架延伸；
- Lambda仍需重点观察长约Capacity能否按设施、融资和验收节点兑现。

本周没有足够证据改变四者总体排序，但Nebius与Crusoe明显在缩短“裸GPU Cloud”与完整AI生产平台之间的距离。

#### 4. GLM-5.4同时进入火山、腾讯与Crusoe：模型独占窗口进一步缩短

**已确认事实。**

- 火山引擎Agent Plan企业版于12月2日上线GLM-5.4，面向长程Agent和多文件开发任务；[火山方舟Agent Plan模型记录，2026-12-2](https://console.volcengine.com/ark/region%3Acn-beijing/docs/agent-plan-enterprise-model-release)
- 腾讯云TokenHub同周支持GLM-5.4，并提供统一API调用；[腾讯云TokenHub模型文档，更新于2026-12-3](https://cloud.tencent.com/document/product/1823/130079)
- Crusoe于12月2日在Serverless Inference上线GLM-5.4，通过OpenAI兼容API提供服务；[Crusoe官方公告，2026-12-2](https://www.crusoe.ai/resources/blog/glm-5-4-crusoe-cloud-announcement)
- 阿里云Token Plan于12月2日增加decision-model，个人版与团队版均可调用。[阿里云Token Plan更新，2026-12-2](https://www.alibabacloud.com/help/zh/model-studio/token-plan-product-updates)

**分析判断。** 模型发布后数日内即跨多个Cloud和Token Hub分发，说明模型API本身正在成为流动性很高的商品。对模型公司而言，好处是分发迅速；代价是终端客户、用量数据和定价权更容易被平台掌握。对Token Hub而言，“模型数量多”不再构成壁垒，真正的区分是：

1. 上线和优化速度；
2. 单位有效Token成本；
3. 缓存、批处理和路由能力；
4. Agent工具、沙箱和长任务可靠性；
5. 企业权限、审计与Private Deployment；
6. 是否拥有稳定的上游Capacity与下游Anchor Demand。

#### 5. 字节与华为：企业AI入口开始覆盖工作、Coding、模型和Cloud

**已确认事实。** 飞书本周更新的AI产品说明将“豆包工作”、TRAE、豆包工作AI同事、火山智能体框架和多维表格AI纳入同一企业AI产品图谱。豆包工作支持工作台、插件与技能、自动任务、远程控制、模型选择和企业治理；TRAE负责从需求拆解到代码产物交付。[飞书AI产品说明，更新于2026-12-2](https://www.feishu.cn/hc/zh-CN/articles/257240089464-%E5%BF%AB%E9%80%9F%E4%BA%86%E8%A7%A3%E9%A3%9E%E4%B9%A6-ai)

华为CodeArts 12月3日更新Agent Team多Agent拓扑编排、MCP协同研发、套餐管理、Vibe Coding多模态能力及老DevCloud套餐迁移。[CodeArts最新动态，2026-12-3](https://support.huaweicloud.com/wtsnew-codeartsagent/index.html)

**分析判断。** Codex与Claude Code依然代表全球Coding Agent在模型能力、终端／IDE工作流和自主执行上的前沿，但本周更新主要是CLI、运行时与体验迭代，没有出现改变竞争位置的新模型事件。国内大厂则更强调：

- 把Coding嵌入协作、DevOps和企业身份；
- 用MCP连接Cloud与内部工具；
- 用Token Plan／席位管理预算；
- 用伙伴和Private Deployment覆盖行业客户。

未来比较不应只看SWE Benchmark，而应看每付费席位产生的任务量、Cloud消耗、续费率和任务完成Gross Margin。

### 三、竞争格局变化

#### 1. 中国AI Infra新增“运营商＋效率软件＋Token Hub”一体化阵营

| 阵营 | 代表 | 核心优势 | 主要短板 |
|---|---|---|---|
| Hyperscaler Portfolio | 阿里云、火山引擎、腾讯云、百度智能云、华为云 | 模型、Agent入口、Cloud、账号和GTM闭环 | CAPEX庞大，内部负载与外部客户的资源调度复杂 |
| 运营商Token Factory | 天翼云×无问芯穹／翼芯智能 | 国产Capacity、政企渠道、合规、推理优化 | 产品标准化、模型更新速度与真实Token毛利待验证 |
| 独立Production Cloud | SenseCore、并行科技等 | 大客户交付、Dedicated Capacity、中立性 | 缺乏高频软件入口，融资和利用率依赖Anchor客户 |
| Token Hub／Inference Cloud | 硅基流动、趋境、PPIO等 | 模型聚合、开发者流量、按Token销售 | 上游Capacity与模型议价权受限 |
| AI Infra软件效率层 | 清程极智、无问芯穹部分业务、基流科技等 | 异构适配、调度、推理／训练效率 | 单独难以控制终端客户和长期Capacity收入 |

翼芯智能使无问芯穹从最后一层向“运营商Token Factory”延伸，但应区分母公司软件能力、合资公司未来Cloud收入与天翼云既有Revenue，不能把三者重复计算。

#### 2. 大厂Portfolio：模型供应更开放，入口和结算更封闭

火山Agent Plan、腾讯TokenHub和阿里Token Plan都在接入更多第三方模型；模型层看似更加开放。但企业的账号、Credits、用量统计、工具、知识库、Cloud资源和续费仍沉淀在平台内部。

这形成新的锁定方式：

> 不强迫客户只用一个模型，而是让所有模型都经过同一个企业入口、Agent Harness和结算系统。

百度智能云本周没有足以改变排序的新产品发布；其千帆、Comate、AgentOS与Token Exchange仍应重点观察能否形成与搜索、企业Cloud和模型交易的统一闭环。

#### 3. 清程极智固定观察：产品叙事增强，但商业分类不变

**已确认事实。** 清程极智官网继续将赤兔定位为生产级大模型推理引擎，宣称兼容昇腾、沐曦、海光、摩尔线程和NVIDIA等硬件，并支持DeepSeek、GLM、Qwen、Kimi及0.6B至1T模型；八卦炉／Bagualu覆盖编译、算子、并行、量化、调度和集群编排。[清程极智赤兔产品页](https://www.qc-ai.cn/products/chitu)；[清程极智公司与产品介绍](https://www.qc-ai.cn/about)

**公司口径与待验证项。** FP8／FP4节省、万卡优化经验、多家Cloud和服务器合作等均需客户案例、测试条件、收入或订单进一步验证。本周没有新增公开证据证明：

- 清程极智拥有可独立销售的Cloud Capacity；
- 有明确可调度GPU规模；
- 签署长期Take-or-pay容量合同；
- Cloud Revenue或标准化软件Revenue已达到可比较规模。

因此清程极智继续归入“AI Infra基础软件／异构算力效率层”，与无问芯穹的软件栈和基流科技的集群工程能力比较，不进入Neocloud或GPU Cloud排名。

### 四、对GPUaaS与Inference／Token的影响

#### 1. GPUaaS：裸卡时价格仍会下行，能转成Token的Capacity获得溢价

翼芯智能和海外AI Factory共同指向同一变化：客户不再只采购GPU型号与数量，而是采购某个模型在特定地域、合规边界和SLO下的稳定产能。未来价格分化将体现为：

- 裸GPU、短约、无优化Capacity继续被比价；
- 带模型适配、吞吐保证和运维的Dedicated Inference获得溢价；
- 主权／合规区域的本地Capacity获得地域溢价；
- 国产GPU若缺少成熟Serving栈，名义低价仍会被低利用率和迁移成本抵消。

#### 2. Inference／Token：利润池向“有效Token运营权”集中

运营商拥有Capacity、客户和账单，软件公司拥有推理效率，Token Hub拥有流量与模型路由。三者一体化后，可同时优化：

- GPU利用率与Batching；
- 模型组合和流量波峰；
- Cache命中与P／D分离；
- 客户分层、Credits和最低消费；
- 国产芯片与模型版本迭代。

这比单一客户私有化项目更容易形成可复用利润池，但也更容易引发价格战。决定Gross Margin的不是Token售价，而是折旧、电力、软件效率、渠道分成和峰谷利用率之后的单位有效Token成本。

#### 3. 模型公司：分发更快，但平台依赖更强

GLM-5.4的多平台同步上架证明，模型公司可以迅速获得全球API分发；但若Token Hub控制客户、缓存、工具和账单，模型公司可能只获得批发模型收入。未来头部模型公司会同时经营：

- 自有入口和订阅；
- 多Cloud分发；
- Private Deployment；
- 与特定Capacity方的联合优化；
- 对Token Hub保留最低价格、数据和品牌条款。

### 五、对SenseCore的具体传导

#### 1. 将翼芯智能视为政企国产Inference的直接竞争组合

它不是普通软件供应商，而是可能同时拥有天翼云资源、运营商客户、可信Token专区与无问芯穹推理优化能力。SenseCore在政务信创、金融Private Deployment和地方智算中心Token运营中，应提前准备对标方案，而不是只比较GPU型号。

#### 2. 建立可销售的“国产Token Factory”产品包

建议以模型与SLO为SKU，而不是以芯片为SKU：

| 产品包 | 合同指标 | 商业模式 |
|---|---|---|
| Dedicated Inference Pool | 模型版本、吞吐、TTFT、TPOT、P99、可用性 | Reserved Capacity＋最低消费 |
| 国产迁移服务 | 精度、迁移周期、有效Token／GPU、回退方案 | 项目费＋上线后运营费 |
| Private Token Factory | 客户自有或共同出资硬件、专属网络与治理 | 建设费＋长期Managed Service |
| Token Hub Wholesale | 批发Token、峰值弹性、多模型路由 | Take-or-pay＋阶梯价格 |

#### 3. 与软件效率层合作，但保留客户、数据与定价权

SenseCore可以采购或联合优化赤兔、无问芯穹推理栈及其他软件，但合同需保留：

- 终端客户可见性；
- 性能与成本数据；
- 推理引擎替换权；
- 模型版本升级权；
- 续约与价格主导权；
- 共同开发成果和客户案例的使用边界。

否则软件伙伴可能通过运营商或Token Hub获得客户入口，将SenseCore降格为底层Capacity供应商。

#### 4. 中型Multi-vendor客户仍是核心战场，目标是Primary Production Pool

对年GPU／Inference预算1,000万至1亿元的客户，接受Multi-vendor现实，但争取50%以上核心生产负载、Reserved Inference和灾备主导权。并行科技可承接弹性资源，无问芯穹或翼芯智能承接国产推理优化，SenseCore必须用大集群稳定性、部署深度和跨芯片Serving守住Primary Vendor位置。

#### 5. 新增CAPEX必须绑定有效Token与客户验收

不因国产推理需求上升就提前大规模扩卡。新增资源至少绑定：

- 已确定模型与工作负载；
- 客户预付款或Take-or-pay；
- 上线和性能验收；
- 软件适配责任方；
- 价格下行保护；
- 旧代GPU／国产芯片的替代负载。

### 六、未来观察指标及风险

1. **翼芯智能商业化：** 首批芯片、模型、客户、上线时间、可售Token产能、合同形式和Revenue归属。
2. **天翼云Token运营：** 可信Token专区的付费客户、调用量、模型组合、单位Token成本和政企续约。
3. **无问芯穹边界变化：** 软件授权、合资公司分成、Cloud Revenue与自营Capacity是否分别披露；避免重复计算。
4. **海外Sovereign AI Factory：** 以色列20万GPU规划的送电、设备交付、客户签约和实际运行规模。
5. **Nebius渠道质量：** 渠道Revenue、客户获取成本、折扣、应收账款与伙伴带来的新Enterprise工作负载。
6. **模型商品化：** GLM-5.4等新模型在不同Token Hub的价格、Latency、缓存、可用性和真实付费留存。
7. **Coding Agent变现：** Codex、Claude Code、TRAE、CodeArts、阿里和腾讯编程产品的付费席位、任务完成率、Token消耗与Cloud转化。
8. **清程极智商业证据：** 赤兔／八卦炉可复现Benchmark、标准软件合同、标杆生产客户、收入／订单、Cloud合作边界与长期Capacity合同。
9. **SenseCore风险：** 运营商依靠低资本成本和政企渠道压价；软件伙伴上移控制Token运营；国产芯片供给增加快于可迁移负载，导致利用率和Gross Margin承压。

### 结语

本周最重要的变化，是“国产推理效率”第一次以合资公司的形式与运营商Capacity、Token Hub和政企渠道深度绑定；海外则以Sovereign AI Factory和企业伙伴网络完成类似整合。两条路径共同说明，未来AI Infra的核心资产不是孤立GPU，也不是孤立推理引擎，而是能持续把电力、芯片、模型、软件和客户流量转化为可验收Token的生产系统。

SenseCore不能只以资源规模回应，也不适合复制大厂入口。最有价值的位置仍是中立的Primary Production Cloud，但产品必须从GPU卡时升级为有效Token、跨芯片迁移、Dedicated Inference和Managed Private AI Cloud；只有这样，才能在运营商、Hyperscaler、Token Hub和软件效率层相互整合时保住客户与利润池。

---

## 2026-11-27｜跨境GPU套利收窄，Agent入口并入Cloud：AI Infra进入合规Capacity竞争

> **观察区间：** 2026年11月21日—11月27日  
> **口径说明：** “已确认事实”指公司公告、官方产品文档、监管文件或财报；“可信报道”指有明确消息源但尚未由相关公司完整确认的信息；“公司口径”保留企业自报用户数、性能与案例，不直接等同于审计Revenue、第三方复现结果或可持续Gross Margin；“分析判断”是本周报对未来3—12个月的推演。

### 一、核心结论

1. **AI Cloud的稀缺品正从“有GPU”变成“有权、能交付、可审计地运行特定工作负载”。** 美国BIS的新规把先进芯片的控制边界延伸至第三国数据中心提供的远程计算：对部分高风险目的地增加芯片出口许可，并要求向澳门或D:5国家总部／最终母公司提供显著算力的海外数据中心取得许可。区域GPU套利、转租和跨境Cloud路由因此面临更高合规成本，Sovereign Cloud与国产算力的价值上升。

2. **NVIDIA对Neocloud的支持不是无条件资本兜底，而是“融资—部署—运行—验收”后的条件承诺。** NVIDIA披露Cloud服务协议与数据中心租赁承诺合计1,020亿美元、上季为740亿美元，但明确Neocloud相关承诺只有在对方完成融资、Capacity部署上线并被NVIDIA验收后才生效。未来Neocloud的可融资资产不是GPU订单，而是合规站点、Anchor客户、交付里程碑和验收后的现金流。

3. **字节把TRAE纳入豆包飞书账号、订阅和用量体系，验证“模型—Coding Agent—企业身份—Cloud计费”正在真正合并。** 这不是内部组织调整：统一账号使豆包、飞书、TRAE和火山引擎可以共享企业成员、席位、订阅、AI资产与消耗数据，Coding Agent由独立工具变成字节企业AI Portfolio的使用入口和GTM抓手。

4. **华为云选择“平台开放＋伙伴分销”，阿里选择“模型＋Token Plan＋Cloud”，国内竞争开始围绕入口的可复制GTM展开。** 华为云开放AgentArts、OfficeAce和CodeArts并联合30多家伙伴；阿里在Qwen4-Max预览折扣结束后切回标准计费。大厂不再只比模型能力，而是比谁能把Agent席位、模型路由、企业身份、Cloud资源和行业交付合成一个可续费产品。

5. **SenseCore的机会来自合规与国产迁移造成的供给重排，但不会自动转化为高利润。** 应争取成为中立的Primary Production Cloud：以可审计的Capacity、国产异构Serving、Dedicated Inference和验收型SLA承接模型公司、Token Hub及中型Multi-vendor客户。清程极智本周没有新增可验证Cloud Revenue、可调度算力规模或长期Capacity合同，继续归入AI Infra基础软件／异构算力效率层；无问芯穹本周的开源进展也应先按软件栈能力评价，而非直接折算为GPU Cloud份额。

### 二、关键动态及影响

#### 1. BIS：出口控制从“芯片运到哪里”延伸到“算力最终由谁远程使用”

**已确认事实。** 美国商务部BIS于11月16日发布、11月19日刊登临时最终规则（IFR），处理先进“Super Intelligence”芯片和服务器的远程访问。规则的核心变化包括：

- 对印度尼西亚、马来西亚、新加坡、巴西和泰国等目的地的相关先进芯片增加许可要求；
- 当海外数据中心直接或间接向总部或最终母公司位于澳门或D:5国家的企业提供“显著规模”算力时，芯片所有者、数据中心运营者或转移方需要申请许可；
- 已经提供此类算力的相关数据中心，需要在规则生效后90天内取得许可，否则可能面临后续出口限制；
- 商业推荐系统获得例外，说明监管并非禁止所有跨境Cloud使用，而是按算力规模、最终用户与工作负载分类。

来源：[BIS Remote Access IFR，2026-11-19](https://media.bis.gov/media/documents/rin-0694-ak50.pdf)；[BIS官方说明，2026-11-16](https://www.bis.gov/news-updates)

**可信报道。** Reuters 11月26日报道称，新规将增加东南亚节点、海外数据中心和向中国模型公司提供算力的Cloud运营者的合规压力；Fitch认为Neocloud承压更明显，因为其高成本GPU需要维持较高利用率。报道同时提及，部分中国模型公司的海外训练周期可能被拉长。该影响方向可信，但具体公司受影响Capacity、合同金额和训练延迟尚无监管或公司披露，不应当作已确认数字。

**分析判断。** 规则改变了三类资产的相对价值：

| 资产／能力 | 过去主要价值 | 新规后的新增价值 |
|---|---|---|
| 东南亚及第三国GPU节点 | 低时延、低电价、跨境弹性 | 需要证明最终用户、远程访问路径与工作负载合规 |
| 中国境内国产GPU池 | 供给替代、政策安全 | 承接无法稳定使用海外先进GPU的训练、Fine-tuning与Inference |
| 调度与Serving软件 | 提升利用率、降低Token成本 | 在不同芯片、地域和合规域之间迁移模型与SLO |
| Token Hub／模型路由 | 比价、统一API、流量聚合 | 增加最终用户识别、模型来源、Capacity地域和审计责任 |

因此，所谓“全球GPU一个池”会进一步分裂为合规域。相同芯片、相同卡时，在不同最终用户、地域和访问路径下可能拥有不同的可售性与风险溢价。

#### 2. NVIDIA：1,020亿美元承诺扩大，但Neocloud必须先完成融资和验收

**已确认事实。** NVIDIA在FY2027 Q3 CFO Commentary中披露，Cloud服务协议与数据中心租赁承诺合计1,020亿美元，高于上季的740亿美元，用于芯片、网络、系统、开放模型和自动驾驶研发所需的物理及Cloud基础设施。公司同时明确：Neocloud相关承诺只有在其获得融资购买数据中心基础设施、相关Compute Capacity完成部署、投入运行并被NVIDIA接受后才生效。[NVIDIA FY2027 Q3 CFO Commentary，2026-11-17](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000088/q3fy27cfocommentary.htm)

**分析判断。** 这不是简单的“GPU厂商为行业兜底”，而是带有条件先决项的Capacity采购：

1. Neocloud先证明资本结构可闭环；
2. 数据中心、电力、网络和GPU按里程碑交付；
3. Capacity通过运行与验收；
4. 承诺才开始转化为收入或现金流。

这将Neocloud竞争从订单发布会推向项目融资和交付工程。CoreWeave、Nebius、Crusoe、Lambda等公司的差异，未来更多体现在：合同能否融资、站点能否按期送电、客户是否预付、验收是否顺利，以及旧代GPU能否在新架构上线后维持利用率。本周上述公司没有出现足以改变上一期排序的新财报或重大合同；不以日常合作新闻机械改排名。

#### 3. 字节：TRAE账号升级为豆包飞书账号，Coding入口与企业GTM实质合并

**已确认事实。** TRAE企业版11月18日起将账号体系升级为豆包飞书账号体系；官方文档显示，新版本进一步融合TRAE企业版与豆包飞书的套餐、订阅及用量管理。企业管理员可从豆包飞书管理后台分配席位，企业版同时提供TRAE桌面端、IDE Plugin、TraeWork和TRAE CLI，并支持用量限额、安全策略、模型、企业智能体与企业文档集等AI资产管理。[TRAE企业版更新日志，2026-11-18](https://docs.volcengine.com/docs/trae-cn/release-notes?lang=zh)；[豆包飞书账号融合版快速开始，更新于2026-11-24](https://docs.volcengine.com/docs/trae-cn/quick-start-doubao-feishu-account-integration?lang=zh)

官方隐私政策还说明，为开通、身份校验、交易订购和履约，火山引擎会与豆包飞书账号同步TRAE企业版开通情况、资源配置和消耗数据。[TRAE企业版隐私政策，2026-11-18](https://docs.trae.cn/enterprise_privacy-policy-for-trae-enterprise-2026-11-18?lang=zh)

**分析判断。** 这次整合的战略含义大于新增某个模型：

- **身份入口统一：** 开发者、企业成员与管理员进入同一账号域；
- **采购入口统一：** Agent席位、订阅和用量可以进入同一企业预算；
- **数据入口统一：** 代码、知识库、智能体与消耗数据更容易形成持续上下文；
- **Cloud转化缩短：** TRAE产生的模型调用和沙箱需求可直接回流火山引擎；
- **GTM复用：** 飞书的企业触点、豆包的用户触点与火山引擎的Cloud交付形成组合销售。

对比Codex与Claude Code，国内产品不必完全复制其CLI或IDE形态。Codex／Claude Code的优势在强模型、Agent Harness、工具调用与开发者心智；字节的差异化是把Coding Agent嵌入已有企业身份、协作和Cloud计费体系。未来胜负取决于任务完成率、治理、安全、用量转化和续费，而不是单次Token刊例价。

#### 4. 华为云：从自营Agent产品转向伙伴可复制的入口与交付体系

**已确认事实。** 华为云11月24日联合首批30多家伙伴发布智能体伙伴开放计划，开放AgentArts平台、OfficeAce和CodeArts等产品与工具，提供培训认证、FDE实战、资源配额、云商店上架和市场支持。公司口径称OfficeAce全球注册用户超过283万、CodeArts超过461万；这些是注册用户而非付费客户、DAU或Cloud Revenue。[华为云智能体伙伴开放计划，2026-11-24](https://www.huaweicloud.com/news/2026/20261125103743796.html)

同日CodeArts更新了长任务稳定性、网关启动、检索冗余、资源监控和鸿蒙迁移等能力。[CodeArts更新日志，2026-11-24](https://codearts.huaweicloud.com/changelog.html)

**分析判断。** 华为的路径不是只做另一个Claude Code，而是把Coding、办公和行业Agent变成伙伴可以二次包装、交付和上架的Cloud产品。这尤其适合政企和Private Deployment，但伙伴层增加也会带来交付质量不一、收入确认周期长和定制化侵蚀毛利的风险。

#### 5. 阿里：Qwen4-Max从预览折扣转入标准计费，Token补贴开始回归产品价值

**已确认事实。** 阿里云Model Studio于11月25日结束Qwen4-Max-Preview：原模型ID会自动路由至正式版Qwen4-Max，预览期折扣终止，调用按正式版标准价格计费。此前预览阶段Credits消耗最低为标准费率的20%，个人版夜间还可进一步折扣。[Alibaba Cloud Token Plan产品动态，2026-11-25](https://www.alibabacloud.com/help/en/model-studio/token-plan-product-updates)

**分析判断。** 这不是全面涨价信号，而是典型的“低价获客—模型转正—恢复标准计费”。未来模型公司与Token Hub仍会用限时补贴拉新，但长期利润必须来自稳定模型质量、缓存、路由、Agent Harness和企业治理。若客户只在折扣窗口迁移，Token Revenue很难形成高质量Backlog。

### 三、竞争格局变化

#### 1. 大厂Portfolio：入口、身份、模型和Cloud开始形成不同闭环

| 玩家 | 当前入口与Portfolio变化 | 对AI Infra竞争的影响 |
|---|---|---|
| 字节／火山引擎 | 豆包飞书统一账号承接TRAE、企业席位、订阅与用量 | 最接近“协作入口＋Coding Agent＋模型＋Cloud”统一GTM |
| 阿里云 | Qwen4-Max、QwenWork／Qwen App、百炼与Token Plan | 以模型能力、消费／企业入口和Cloud利润协同，折扣后检验留存 |
| 腾讯云 | WorkBuddy、CodeBuddy、企业微信、混元与Token Hub | 内部高频入口可提供Anchor Demand，外部需证明Cloud转化与毛利 |
| 百度智能云 | Comate、DuMate、千帆、GPU Cloud与Token Exchange | 强调模型交易与企业开发平台；旧文心智能体平台停运也显示入口需要整合而非并存 |
| 华为云 | AgentArts＋OfficeAce＋CodeArts＋伙伴计划 | 以国产软硬件、Private Deployment和行业伙伴扩大覆盖 |
| SenseCore | Dedicated GPU／Inference、部署与专家服务 | 缺少大流量软件入口，应争取中立生产层而非复制大厂全栈 |

**分析判断。** 大厂的壁垒不是任一单品，而是可以把低毛利Token、Agent席位、Cloud资源和行业交付在Portfolio内部重新组合。独立Infra如果只出售卡时，会在客户Multi-vendor采购中持续被比价；若能控制生产SLA、跨芯片迁移和验收，则可保留更高价值的核心负载。

#### 2. 海外Neocloud：监管和条件资本把“可交付Backlog”置于名义Backlog之上

| 层级 | 核心玩家 | 本周判断 |
|---|---|---|
| 大规模AI Cloud／Neocloud | CoreWeave、Nebius、Crusoe、Lambda | 排名不因本周日常动态改变；新增监管成本使区域、最终用户识别和合同可融资性更重要 |
| Hyperscaler AI Cloud | Azure、AWS、Google Cloud、OCI | 合规、全球法人和审计能力更强，但同样承担最终用户与远程访问控制责任 |
| Inference Cloud／Token Factory | Together AI、Fireworks AI、Baseten、Modal等 | 需披露Capacity来源、地域路由、最终用户控制及单位Token毛利，而不只是API价格 |
| 中国独立AI Cloud | SenseCore、并行科技、无问芯穹等 | 海外先进GPU路径收窄提高国产替代需求，同时加剧国内高端资源竞争与价格分层 |

#### 3. AI Infra基础软件／异构效率层：无问芯穹有新开源进展，清程极智分类不变

**已确认事实。** 无问芯穹11月23日与清华大学开源系统级仿真平台Uni3Sim，用于在实际部署前模拟大规模推理集群的性能；11月26日，其与摩尔线程合作的MUSA后端合入具身端侧推理引擎APXInf，官方称这是APXInf首个国产全功能GPU后端。[无问芯穹新闻动态，2026-11-23／26](https://www.infinigence-ai.com/news.html)

**分析判断。** 这两项进展强化无问芯穹在集群设计、性能预测和国产芯片适配的软件能力，但没有直接证明新增Cloud Revenue、可调度GPU规模或长期容量合同。

**待验证口径。** 本周未发现清程极智在赤兔（Chitu）、八卦炉训练系统、融资、标杆客户、可验证收入／订单或标准化Cloud产品方面出现改变竞争位置的新增公开材料。因此：

- 清程极智继续归入“AI Infra基础软件／异构算力效率层”；
- 重点观察其能否在国产芯片和主流模型上给出可复现的有效Token／GPU、Latency、稳定性与集群利用率；
- 与无问芯穹、基流科技比较时，区分软件授权／集成收入、集群建设运营收入和Cloud Capacity收入；
- 只有出现可验证Cloud Revenue、可调度算力规模或长期Capacity合同，才重新评估其进入GPU Cloud竞争序列。

### 四、对GPUaaS与Inference／Token的影响

#### 1. GPUaaS：区域价格将从“同卡同价”转向“合规域定价”

未来3—12个月，GPUaaS价格可能同时出现三种方向：

- **合规海外Capacity溢价：** 能清晰证明最终用户、地域、远程访问和用途的先进GPU供应更稀缺；
- **高风险节点折价：** 许可不确定或客户结构难以穿透的Capacity可能提高空置率，并通过短约降价促销；
- **中国境内国产资源分化：** 能稳定运行主流模型、具备Serving优化和大规模集群SLA的资源维持溢价，只有名义算力而缺乏软件适配的资源继续折价。

因此，公开卡时价不再足够比较供应商。客户应比较“可持续交付的有效GPU小时”，包括许可、故障、排队、网络、模型适配和迁移成本。

#### 2. Inference／Token：价格战仍在，但合规、路由与Harness成为新的收费层

Token刊例价仍会被模型蒸馏、量化、缓存和促销压低；但利润池会向五个环节迁移：

1. 合规模型与Capacity路由；
2. 企业身份、权限与审计；
3. Prompt／Context Cache与P／D分离；
4. Agent Harness、工具调用、沙箱和长任务恢复；
5. 按任务完成率、Latency与SLA结算的Reserved Inference。

Token Hub若只能将多个API放在一个价格表中，会被大厂的统一账号与模型平台挤压；若能跨Cloud、跨芯片调度并对合规和任务结果负责，才可能保留抽成。

#### 3. 大模型公司：海外训练路径更脆弱，国内生产Inference可能先于前沿训练迁移

前沿训练对先进GPU、高速互联和软件栈要求最高，短期难以完整迁回国产集群；但Fine-tuning、蒸馏、Batch Inference和稳定生产流量更容易先迁移。大模型公司会采用：海外合规训练＋国内国产Inference＋多供应商灾备的组合，而非一次性全量替换。

### 五、对SenseCore的具体传导

#### 1. 建立“合规Capacity Ledger”，把监管能力产品化

每个资源池至少记录并可向客户审计：芯片来源、所在地域、所有权／租赁关系、最终用户与母公司、工作负载类型、远程访问路径、模型与数据边界、许可状态和SLA。对跨境客户，应把合规审查与Capacity预留放进售前，而不是签约后补救。

#### 2. 把国产GPU销售从“卡的替代”升级为“工作负载迁移包”

优先选择可迁移的生产负载：Embedding、Rerank、语音、视觉、Batch Inference、蒸馏和中型开源模型。商业报价应包含：

- 模型适配与精度验收；
- 每GPU有效Token、TTFT、TPOT和P99 Latency；
- 故障恢复、扩缩容和版本升级；
- 从NVIDIA到国产芯片的迁移工具与专家服务；
- 达不到SLO时的服务抵扣或退出条款。

这也是SenseCore与清程极智、无问芯穹、基流科技合作或竞争的真实接口：软件方提高异构效率，SenseCore提供生产Capacity、客户合同和运行SLA。

#### 3. 中型Multi-vendor客户继续是主战场，但目标应是核心生产池

在年GPU Cloud预算约1,000万—1亿元的客户中，不追求排他采购，而是争取：

- 50%以上的稳定生产负载；
- Dedicated／Reserved Capacity与最低消费；
- 推理优化和运行数据权限；
- 灾备切换与续约主导权。

并行科技可占弹性和长尾资源，无问芯穹可占异构适配池；SenseCore应以核心训练、稳定Inference和严格SLA成为Primary Vendor。

#### 4. 合同从“GPU交付”改成“条件生效＋验收＋Take-or-pay”

参考NVIDIA对Neocloud的条件承诺，新增Capacity应在客户预付款、融资到位、机房送电、模型验收和最低消费之间建立清晰先决条件。避免为尚未确定的Token需求提前承担全部CAPEX，也避免客户在设备上线后以模型变化为由取消。

#### 5. 不复制豆包、飞书或Codex入口，做其背后的中立生产层

SenseCore不具备大厂级消费入口，强行补贴Public Token或开发者IDE会稀释资本回报。更现实的产品是：为模型公司、Token Hub、Agent平台和大型企业提供可白标的Dedicated Inference、Private Agent Runtime、跨芯片路由和安全沙箱，并允许客户保留自己的品牌、模型和终端关系。

### 六、未来观察指标及风险

1. **BIS执行细则：** “显著规模”算力的阈值、Cloud运营者穿透最终母公司的义务、90天过渡期后的许可节奏，以及商业推荐系统例外边界。
2. **中国模型公司的Capacity迁移：** 是否披露训练延期、海外节点调整、国产GPU适配或国内长期Capacity合同；未披露前不将市场传闻当作订单。
3. **NVIDIA与Neocloud：** 1,020亿美元承诺中实际生效比例、融资完成率、上线／验收周期和是否出现Capacity削减或转售。
4. **字节Portfolio转化：** TRAE接入豆包飞书后，企业付费席位、活跃开发者、Token消耗、火山引擎Revenue与客户留存，而非只看统一账号数量。
5. **华为伙伴计划：** 30多家首批伙伴能否形成标准化Agent产品、Cloud消耗和可复用订单，还是回到高定制项目制。
6. **Token利润池：** Qwen4-Max预览折扣结束后的留存、国内Token Plan续费率、缓存命中率和Agent任务毛利。
7. **国产异构效率：** 同一模型／SLO下的有效Token／GPU、集群利用率、故障率、迁移周期与软件授权收入；重点观察无问芯穹新开源项目能否进入生产客户，以及清程极智赤兔／八卦炉是否出现可验证商业化数据。
8. **SenseCore经营风险：** 海外限制带来的需求上升可能诱发过度扩产；若客户没有Take-or-pay、模型适配不成熟或国产卡供给不稳定，名义需求不会自动变成高质量Revenue和Gross Profit。

### 结语

本周的分水岭不是哪家公司又宣布多少GPU，而是Capacity开始带上明确的地域、最终用户、工作负载、融资和验收条件。与此同时，字节和华为把Coding Agent放进账号、伙伴与Cloud体系，说明真正控制Token分发的将是企业身份和任务入口。

未来3—12个月，AI Infra竞争会沿三层展开：大厂争Agent入口与Portfolio闭环，Neocloud争合规且可融资的Capacity，基础软件公司争把异构芯片转成有效Token。SenseCore最值得守住的位置，是连接后两层的中立生产平台：不与大厂争入口，以可审计Capacity、跨芯片Serving和生产SLA承接那些必须落地、必须稳定、也必须可迁移的AI负载。

---

## 2026-11-20｜大厂交出AI Cloud收入，Rubin加速GPU换代：独立Infra从资源商转向中立生产层

> **观察区间：** 2026年11月14日—11月20日  
> **口径说明：** “已确认事实”指公司公告、官方产品文档、监管文件或财报；“公司口径”保留企业定义、内部管理数据和Benchmark，不直接等同于审计Revenue、第三方复现结果或可持续Gross Margin；“分析判断”是本周报对未来3—12个月的推演。

### 一、核心结论

1. **中国大厂首次在同一周把“模型—入口—Token—Cloud—利润／现金流”链条披露得足够清楚。** 阿里AI Cloud and Compute Services Revenue同比增长53%至609.73亿元，外部客户Revenue增长64%，Cloud Adjusted EBITA Margin升至14.5%；腾讯明确称WorkBuddy、MaaS和GPU Rental推动Cloud增速，但季度CAPEX Payment达到651亿元；百度AI Cloud Infra Revenue增长94%至82亿元，其中GPU Cloud增长191%，外部客户Token Usage Revenue增长1,159%。竞争已经从模型榜单转向Portfolio能否把使用量转成Cloud Revenue和现金流。

2. **NVIDIA证明GPU需求仍极强，但Vera Rubin的最快换代也提高GPUaaS折旧风险。** NVIDIA FY2027 Q3 Data Center Revenue达到1,076亿美元，同比增长110%，Rubin NVL72已在CoreWeave、Google Cloud、Azure、OCI与Nebius运行。新架构供给不再以多年为周期，而是以年度平台节奏持续升级；未提前锁定客户和模型负载的Neocloud更容易在旧代GPU上承受价格与利用率双重压力。

3. **大厂的真正优势是内部Agent入口能够为Cloud提供Anchor Demand。** 腾讯称WorkBuddy超过1,000万DAU、日均消耗超过100万亿Token；阿里用QwenWork、Qwen App和Qwen Go!连接企业、商家和消费者；百度把DuMate、Comate、Miaoda与千帆、GPU Cloud、Token Exchange整合。大厂可以在自用、MaaS、GPU Rental与Public Token之间平滑Capacity，独立AI Infra则必须依靠Take-or-pay、预付款和多客户调度对冲波峰。

4. **Token Hub正在从API聚合器升级为模型交易所和Agent结算层。** 百度Token Exchange公开提出模型撮合、路由、统计和风控；火山Agent Plan企业版从Coding套餐扩展至语言、向量、视觉、视频和语音模型，并以Agent燃料值（AFP）计费；华为码道增加思考深度、运行恢复、AI度量和Knowledge Plan。未来利润池不是“每百万Token加价”，而是模型采购、路由、缓存、Harness、计量、风控与任务SLA。

5. **SenseCore应避免与大厂争消费者入口，也不应退回纯GPU批发。** 最优位置是中立的Primary Production Cloud：面向中型Multi-vendor客户、模型公司、Token Hub和Private Agent提供Dedicated Capacity、跨芯片Serving、验收与安全运行时。清程极智本周未出现新增可验证Cloud Revenue、可调度算力规模或长期Capacity合同，继续归入AI Infra基础软件／异构算力效率层。

### 二、关键动态及影响

#### 1. NVIDIA：Rubin最快量产，GPU需求与代际风险同时上升

**已确认事实。** NVIDIA 11月17日披露FY2027 Q3 Revenue为1,158亿美元，同比增长103%；Data Center Revenue为1,076亿美元，同比增长110%、环比增长21%；GAAP Gross Margin为74.8%。公司预计Q4 Revenue约1,300亿美元，且指引未计入中国Data Center Compute Revenue。[NVIDIA FY2027 Q3 Results，2026-11-17](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-Third-Quarter-Fiscal-2027/default.aspx)

公司同时披露：

- Vera Rubin NVL72已经开始出货，是其历史上最快的架构Ramp；
- Rubin机架已在CoreWeave、Google Cloud、Microsoft Azure、Oracle Cloud Infrastructure和Nebius运行；
- CoreWeave、Nebius、Nscale、OpenAI、Meta、Verda等正在采用Vera CPU；
- NVIDIA继续通过Cloud Provider扩展Anthropic对Grace Blackwell与Vera Rubin Capacity的访问。

**分析判断。** 这组数据同时推翻两个过度简化的判断：

- “GPU需求见顶”不成立：Data Center季度规模仍同比翻倍；
- “买到GPU就能长期保持溢价”也不成立：Rubin在Blackwell大规模部署后迅速进入Production，代际折价加快。

未来GPUaaS需要按工作负载而非芯片型号管理资产：

| 资产层 | 适合负载 | 价格逻辑 |
|---|---|---|
| Rubin／最新NVL平台 | 高并发Agent、前沿训练、低延迟Inference | 以性能、交付时间和Reserved Capacity溢价 |
| Blackwell／成熟高端GPU | 主流训练、Fine-tuning、规模Inference | 以稳定SLA、软件效率与合同期限竞争 |
| A100／H系列及同级国产卡 | Batch Inference、蒸馏、成本敏感负载 | 以折旧后成本、电力和模型适配竞争 |

独立Neocloud若先买设备再找客户，会同时暴露在代际、价格、融资和验收风险中；更可持续的做法是先锁定模型、SLO与合同，再决定GPU代际和集群设计。

#### 2. 阿里：AI Cloud已经同时交出增长、利润和企业Agent入口

**已确认事实。** 阿里11月19日披露，季度AI Cloud and Compute Services Revenue同比增长53%至609.73亿元，外部客户Revenue增长64%；其中AI-related Product Revenue为179.18亿元，连续第13个季度实现同比三位数增长。Cloud Adjusted EBITA同比增长121%至88.38亿元，Margin升至14.5%。[Alibaba September Quarter 2026 Results，2026-11-19](https://home.alibabagroup.com/en-US/document-2060213191907999744)

公司还披露：

- Qwen4-Max于11月16日发布；
- 自研真武V900训练／推理芯片计划于2027年一季度商业发布；
- QwenWork面向企业文档、会议记录和内部沟通执行任务；
- QwenWork E-commerce服务商家运营和客服；
- Qwen App与Qwen Go!面向消费者执行跨平台多步骤任务；
- 公司继续扩充AI Infrastructure，并强调投资回报与正Free Cash Flow目标。

**分析判断。** 阿里的意义不是单点模型或GPU Cloud领先，而是Portfolio各层可以互相导流：

> Qwen模型 → QwenWork／Qwen App／Qoder等入口 → 百炼MaaS与Token Plan → ECS／GPU Cloud／自研芯片 → Cloud Revenue与EBITA。

这套闭环对独立模型公司和Token Hub形成双重压力。模型公司可以进入百炼获得分发，但默认路由、企业身份、Credits和账单由阿里控制；独立Cloud若只提供GPU，则难以分享Agent席位、工具调用和业务数据带来的利润。

不过，14.5%是Cloud Segment Adjusted EBITA Margin，并非纯AI Infrastructure Gross Margin；609.73亿元还包含Compute Services和可能的设备解决方案，不应直接与Neocloud Revenue横比。更合理的比较是：阿里已经证明Cloud扩张可以同时提升利润，而不是只靠补贴换取Token量。

#### 3. 腾讯：WorkBuddy成为超大Token入口，但现金流显示“入口换算力”并不便宜

**已确认事实／公司口径。** 腾讯11月18日披露，Q3 Total Revenue为2,073亿元，同比增长8%；公司称Cloud Services Revenue Growth加快，主要由WorkBuddy以及更多算力分配至MaaS和GPU Rental推动。WorkBuddy据公司统计超过1,000万DAU，用户每日合计消耗超过100万亿LLM Token。[Tencent Q3 2026 Results，2026-11-18](https://www.tencent.com/wp-content/uploads/2026/11/Tencent-Announces-2026-Third-Quarter-Results.pdf)

财务侧同时显示：

- CAPEX Payments为651亿元，同比增长225%；
- Q3 Free Cash Flow为-691亿元；
- 公司称Operating Cash Flow包含用于Hy模型、WorkBuddy Inference、内部AI产品和外部Cloud需求的大额Compute Procurement Prepayments；
- 剔除相关预付款后，公司口径Free Cash Flow为正169亿元；
- Non-IFRS Operating Profit为681亿元；剔除Hy、元宝、CodeBuddy、WorkBuddy和小微等New AI Products后为833亿元。

**边界。** “每日100万亿Token”“最大AI应用”等属于腾讯公司口径；Token可能包含用户不可见的Reasoning、工具、SubAgent和系统调用，不能用对话Token直觉解释。833亿元与681亿元的差额也不能简单视为单一AI产品会计亏损，因为“剔除”口径包含多项调整和共享成本。

**分析判断。** 腾讯提供了本周最清晰的Agent Economics样本：

1. 超大入口确实能制造Cloud Anchor Demand；
2. Agent任务的后台Token远高于用户可见文本；
3. 自研模型降价未必降低总算力支出，因为使用量、并发和任务长度同时上升；
4. 大厂可以用游戏、广告、支付和社交现金流为AI Portfolio过渡期融资；
5. 独立Infra不能仅凭Token增长推断利润，必须看预付款、CAPEX、SLA和单位任务成本。

对GPUaaS而言，WorkBuddy式负载更像持续波动的Inference Factory，而不是固定训练集群。能够跨客户、跨模型平滑峰值并在Tool等待期间释放GPU的服务商，才有机会获得高利用率。

#### 4. 百度：GPU Cloud、Token Revenue与Token Exchange形成中立市场雏形

**已确认事实／内部管理口径。** 百度11月16日披露Q3 AI Cloud Infra Revenue为82亿元，同比增长94%；其中GPU Cloud Revenue同比增长191%、环比增长43%；千帆MaaS外部客户Token Usage Revenue同比增长1,159%。公司表示客户更加多元，预付款增加，合同期限继续延长。[Baidu Q3 2026 Results，2026-11-16](https://ir.baidu.com/news-releases/news-release-details/baidu-announces-third-quarter-2026-results)

百度同时推出Token Exchange，官方产品页将其定义为连接模型供应方与消费方的交易平台，提供模型撮合、多维路由、实时统计和脱敏风控，并披露日均Token调用超过500亿、接入模型版本超过100、平台可用性99.95%。[百度智能云Token Exchange](https://cloud.baidu.com/product-s/token_exchange.html)

**边界。** AI Cloud Infra、GPU Cloud和Token Usage Revenue为内部管理口径，财报明确提示未经审计；Token Exchange的调用规模和SLA为公司产品口径，尚未披露第三方模型占比、交易额、Take Rate和Gross Margin。

**分析判断。** 百度在尝试把千帆从MaaS目录升级为“Token交易所”：

- 模型公司提供供给和价格；
- 企业客户提供需求；
- 千帆控制路由、结算、统计和风险；
- 百度智能云提供GPU与国产芯片Capacity；
- Comate、DuMate、Miaoda等入口提供自有需求。

这直接进入硅基流动、趋境、PPIO等Token Hub的竞争区间。独立Token Hub仍可凭中立性、长尾模型、海外节点、跨芯片Serving和Dedicated Deployment差异化，但单纯“更多模型＋统一API”会越来越难形成壁垒。

#### 5. 火山与华为：Coding Plan正在升级为可计量的Agent Runtime

**已确认事实。** 火山方舟11月19日更新Agent Plan企业版：相较Coding Plan，模型范围从语言与向量扩展到视觉、生图、生视频和语音，并新增豆包搜索与AI Native应用开发Harness；套餐由按预估模型调用次数转为Agent燃料值（AFP）抵扣。[火山方舟Agent Plan企业版，2026-11-19](https://docs.volcengine.com/docs/ark/agent-plan-enterprise-faq?lang=zh)

华为云码道11月17日更新：

- 内置模型支持配置思考深度和繁忙提示；
- 探索聚合减少无效上下文往返；
- Git快照预注入、运行环境异常恢复与数据保留；
- AI度量报表统计Agent生成代码量与用户入仓代码量；
- CodeBase Wiki加入Knowledge Plan、模板生成与质量门禁；
- 11月15日新增OpenPangu-2.1-Pro。[华为云码道更新日志，2026-11-17](https://support.huaweicloud.com/wtsnew-codeartsagent/index.html)

**分析判断。** 两家公司都在解决Token Plan之后的下一层问题：

| 问题 | 火山路径 | 华为路径 |
|---|---|---|
| 多模态与工具如何计量 | AFP统一抵扣 | 积分＋AI度量 |
| Agent如何连接业务 | 豆包搜索＋AI Native Harness | CodeArts、Knowledge Plan、MCP与鸿蒙 |
| 如何减少无效Token | 模型与Harness路由 | 探索聚合、Git快照和上下文优化 |
| 如何提高企业可用性 | 企业套餐、专属Endpoint与API Key | 运行恢复、质量门禁、代码入仓统计 |

字节的潜在优势是豆包、TRAE、飞书、火山方舟和广告／内容场景之间的GTM闭环；华为的优势是昇腾、CodeArts、政企身份与鸿蒙端。两者的挑战分别是证明外部企业Revenue与AFP毛利，以及证明国产模型／芯片在真实长任务中的效率和稳定性。

#### 6. Crusoe：AI开始自动优化自己的Inference布局

**公司技术披露。** Crusoe 11月17日公布一项GLM-5.3 Coding Agent测试：在64张GB200组成的16 VM集群上，让dstack Agent自动选择Serving布局；公司称最佳试验Output Throughput由2,188提升至5,114 Token／s，并指出48并发时聚合Serving更优，而P／D Disaggregation可以扩展到192并发Agent。[Crusoe Technical Blog，2026-11-17](https://www.crusoe.ai/resources/blog/serving-glm-5.3-coding-agents-faster-on-nvidia-gb200-nvl72)

**边界。** 这是公司与合作伙伴技术测试，比较对象和负载均有特定配置，不代表独立第三方Benchmark或所有模型的Production表现。

**分析判断。** 更值得关注的不是单个吞吐数字，而是Serving Layout开始被Agent自动搜索。未来AI-native Infra的软件价值可能来自：

- 根据并发自动选择聚合或P／D分离；
- 在GPU、Host Memory和KV Cache间动态分配；
- 结合真实Session Trace优化而非静态Benchmark；
- 把每次优化带来的Token成本下降转成共享收益。

这类能力也定义了清程极智、无问芯穹、基流科技等软件栈玩家应被验证的标准：不是“支持某模型／某芯片”，而是能否在真实工作负载中持续自动优化并形成可复制产品。

### 三、竞争格局变化

| 公司／阵营 | 本周可验证变化 | 竞争含义 | 当前判断 |
|---|---|---|---|
| NVIDIA | Data Center Revenue 1,076亿美元；Rubin最快架构Ramp并进入多家Cloud Production | GPU需求继续增长，代际更新和旧卡折价同步加快 | 上游主导权强化 |
| 阿里云 | AI Cloud and Compute Services 609.73亿元；外部Revenue +64%；Adjusted EBITA Margin 14.5% | 模型、Agent入口、Cloud与利润闭环得到验证 | 中国综合AI Cloud第一梯队领先 |
| 腾讯云 | WorkBuddy、MaaS和GPU Rental推动Cloud增速；CAPEX Payment 651亿元 | 内部Agent入口成为Anchor Demand，但现金消耗巨大 | 需求入口强，需观察投资回报 |
| 百度智能云 | AI Cloud Infra 82亿元；GPU Cloud +191%；外部Token Revenue +1,159%；推出Token Exchange | GPU、MaaS、模型交易与Agent入口一体化 | 上调AI Infra与Token Hub竞争力 |
| 火山引擎 | Agent Plan企业版扩展全模态与Harness，以AFP计费 | 豆包／TRAE／飞书的用量可汇入统一结算层 | Agent Runtime能力上调，等待Revenue证据 |
| 华为云 | 码道加入思考深度、运行恢复、AI度量、Knowledge Plan和OpenPangu | 昇腾＋CodeArts＋鸿蒙向企业Agent闭环推进 | 国产企业入口能力上调 |
| CoreWeave | Rubin已进入运行，本周无新增财务披露 | 最新GPU交付能力继续领先 | Neocloud第一梯队不变 |
| Nebius | Rubin进入运行，本周无新增财务披露 | 预付款融资和新代Capacity兑现继续 | 第一梯队位置不变 |
| Crusoe | 公布GB200上GLM-5.3 Agent自动Serving优化 | 能源／Cloud之外增加Inference工程差异化 | 技术能力上调，商业规模待验证 |
| Lambda | 本周未见改变排序的新合同或财务硬披露 | 开发者与训练入口仍是核心差异 | 位置不变 |
| OpenAI／Codex | GPT-6.2 Astra与Sol进入Work、Codex和API，并提供不同速度／成本层级 | Coding Agent继续强化模型路由与速度分层 | 全球入口竞争增强 |
| Anthropic／Claude Code | 本周无同量级新模型发布，Fable 5.2与企业Control Plane延续 | 高难任务与安全企业市场仍领先 | 位置不变 |
| SenseCore | 无新增公开披露改变排名 | 大厂闭环扩大，独立中立生产层更重要 | 需强化Dedicated与跨芯片效率 |
| 清程极智 | 未见新增Cloud Revenue、可调度规模或Capacity长约 | 赤兔、八卦炉和AI Ping仍属于效率软件 | 不进入Neocloud／GPU Cloud排名 |

### 四、对GPUaaS与Inference／Token的影响

#### 1. GPUaaS：需求上升不等于所有GPU资产升值

NVIDIA的Revenue和Rubin Ramp说明总需求继续增长，但各代资产的定价会更快分层。未来3—12个月应同时看：

- **新代溢价：** Rubin等最新平台的每Rack吞吐、网络和电力密度；
- **迁移速度：** 模型框架、Kernel、量化和Serving能否快速适配；
- **合同期限：** 客户承诺是否覆盖设备折旧与代际折价；
- **Residual Workload：** 旧卡能否承接Batch、蒸馏、Fine-tuning和低成本Inference；
- **跨代调度：** 同一Agent任务能否由新卡处理高难步骤、旧卡执行SubAgent和工具工作。

因此，GPUaaS的关键指标应从“平均卡时价格”升级为：

> **代际调整后Gross Profit＝合同Revenue－电力／网络／运维－融资成本－预期价格折损－迁移成本。**

有内部入口的Hyperscaler可以把旧卡转给低优先级内部任务；独立Cloud需要多客户、Spot Market和Serving软件才能获得同样的资产调度能力。

#### 2. Inference／Token：价格战继续，但利润从Token转向路由和任务

百度Token Exchange、火山AFP、腾讯WorkBuddy和华为AI度量表明，行业正在采用四种结算单位：

1. 原始Input／Output Token；
2. 按模型倍率折算的Credits／AFP；
3. Reserved Throughput、并发和Latency；
4. 成功任务、代码入仓、交易或业务Outcome。

Public Token单价仍会下降，因为大厂可用模型、芯片和入口交叉补贴。但Production Inference不会完全商品化：企业愿意为P95／P99延迟、峰值并发、Private Network、安全审计、失败重试和模型迁移付费。

**利润池判断：**

- Commodity Token的Gross Margin继续受压；
- 默认路由与模型采购获得平台Take Rate；
- Cache、Quantization、P／D Disaggregation和跨芯片适配获得效率利润；
- Enterprise Agent Harness、Memory、Security与Observability获得软件利润；
- Reserved Capacity和Outcome SLA获得确定性溢价。

#### 3. 模型公司与Token Hub：分发量增加，但定价权向入口和交易层移动

大厂入口会让第三方模型获得更多调用量，却掌握：

- 模型上架、默认排序与降级路由；
- Credits倍率、促销和未使用额度；
- Cache与上下文压缩策略；
- 企业账号、账单、权限和续费；
- 底层Cloud、GPU代际和Region；
- 任务数据与真实成功率。

模型公司未来更可能采用“自有旗舰入口＋多Cloud分发＋Private Deployment”三层GTM。Token Hub若没有自有Capacity或Serving优化，会退化为低Take Rate渠道；若能跨Cloud采购、自动路由并向客户提供可迁移Dedicated Deployment，仍可成为中立采购层。

### 五、对SenseCore的具体传导

#### 1. 不与大厂争消费者入口，争夺中立Production Layer

阿里、腾讯、百度、字节和华为已经拥有模型、Agent入口、Credits和Cloud。SenseCore复制Public Token Plan会面临高获客成本和补贴压力，更合适的定位是：

> **面向模型公司、Token Hub、中型AI-native企业和政企Private Agent的中立Production Cloud。**

核心产品应包括Dedicated GPU／国产加速卡、Private Network、跨芯片Serving、Model Gateway、Agent Sandbox、Security、Observability和SRE，而不是单独售卖卡时。

#### 2. 新GPU投资必须先绑定负载与代际退出路径

面对Rubin快速Ramp，新增设备审批应同时回答：

1. 客户模型、并发与SLO是否已经确定；
2. 预付款或Take-or-pay覆盖多少CAPEX；
3. 合同期限是否覆盖主要折旧期；
4. 新一代GPU到来后，本代设备转向何种Residual Workload；
5. 国产芯片是否能接替部分Batch／Inference负载；
6. 客户验收延迟时由谁承担利息和价格折损。

没有明确Anchor Load的最新GPU不应仅因市场热度采购。已有客户出资、长期承诺和可迁移负载的Capacity，即使设备并非最新，也可能产生更高风险调整回报。

#### 3. 把中型Multi-vendor客户变成Primary Production Pool

对年GPU Cloud预算1,000万—1亿元的客户，SenseCore、并行科技、无问芯穹仍会同时进入Vendor List。目标应是：

- 核心训练与稳定Inference占比50%—60%；
- Reserved Throughput和最低消费；
- 模型升级时环境不迁移；
- 统一Private Network、审计和成本中心；
- 新旧GPU与国产芯片间自动路由；
- 用每成功任务成本而非卡时单价证明价值。

并行科技可覆盖弹性与多地域， 无问芯穹覆盖异构迁移；SenseCore应占据最难迁移、最重SLA的生产负载。

#### 4. 接入Token Exchange和大厂Harness，但保留客户可见性

百度Token Exchange、火山Agent Plan、阿里百炼和腾讯TokenHub既是竞争者，也可成为SenseCore的Wholesale Inference渠道。合作条件应包括：

- Take-or-pay、预付款或最低毛利；
- 终端负载类型与SLO可见；
- 不将稀缺GPU以低价无条件批发；
- 保留Capacity、延迟、错误率和使用率数据；
- 国产芯片迁移与Serving优化可按节省分成；
- 避免入口方单方面控制续约、价格和客户关系。

SenseCore可以接受渠道化，但不能沦为不可见、不可定价的底层设备供应商。

#### 5. 将Inference优化软件标准化为可计费产品

Crusoe的自动布局实验与华为的AI度量提示了产品方向。SenseCore可建立“Inference Efficiency Contract”：

- 以同模型、同精度、同SLO设定Baseline；
- 按每卡有效Token、TTFT、P95延迟与并发验收；
- 自动选择聚合Serving或P／D分离；
- 优化KV Cache、Prefix Cache和Host Memory；
- 在NVIDIA与国产芯片间进行成本路由；
- 将节省的GPU成本或新增吞吐按比例分成。

这能把一次性专家服务转为可复制的软件＋运营Revenue，并提高客户迁移成本。

#### 6. 清程极智与软件观察池：从适配数量转向Production证据

清程极智的赤兔、八卦炉和AI Ping继续适合与无问芯穹、基流科技在软件效率层比较。SenseCore应重点验证：

- 真实Coding／Agent Trace下的每卡有效Token；
- 不同并发下聚合与P／D分离的自动选择；
- 国产芯片上的精度、TTFT、吞吐和稳定性；
- 大规模训练MFU、故障恢复与通信效率；
- 产品是否能标准化License／订阅，而非项目制交付；
- 标杆客户、可验证Revenue／订单和长期合作。

本周没有足够证据将清程极智列入Neocloud或GPU Cloud竞争序列。

### 六、未来观察指标及风险

1. **NVIDIA：** Rubin季度出货、Cloud上线速度、Blackwell／H系列价格变化、中国Data Center Compute Revenue恢复条件及Neocloud相关融资安排。
2. **阿里云：** AI-related Product Revenue的MaaS、GPU Cloud与设备方案构成；14.5% Margin是否可持续；QwenWork与Qwen Go!的付费、Token及Cloud转化。
3. **腾讯：** WorkBuddy的100万亿日Token口径、外部Cloud Revenue、MaaS／GPU Rental占比、Compute Prepayment消化与Free Cash Flow恢复。
4. **百度：** AI Cloud Infra、GPU Cloud和Token Usage Revenue的审计化程度；Token Exchange交易额、第三方模型占比、Take Rate、SLA及Gross Margin。
5. **字节闭环：** 豆包、TRAE、飞书、火山方舟之间的外部企业客户、AFP消耗、Harness使用和Cloud Revenue；是否披露真实Production Token而非促销Credits。
6. **华为云：** OpenPangu与昇腾在码道长任务中的每任务成本、繁忙率、运行恢复、代码入仓和企业续费。
7. **OpenAI Codex／Claude Code：** 强弱模型路由、Ultrafast／Fast Mode、Background Agent和SubAgent对单位任务Token、峰值并发与企业价格的影响。
8. **CoreWeave／Nebius：** Rubin Capacity的客户验收、预付款、实际Revenue与旧代GPU再利用；利息和CAPEX是否随Revenue占比下降。
9. **Crusoe／Lambda：** Serving软件、能源与开发者入口是否形成可验证Revenue；技术Benchmark能否在多模型、不同SLO和第三方环境复现。
10. **模型公司／Token Hub：** 硅基流动、趋境、PPIO等是否披露付费Token、客户留存、Capacity合同、Gross Margin和跨芯片效率。
11. **SenseCore：** Primary Vendor份额、Rubin／Blackwell／国产池的负载结构、Take-or-pay覆盖率、每成功任务成本、Inference Gross Profit与旧卡Residual Workload。
12. **清程极智：** 赤兔、八卦炉的生产集群复现、国产芯片与主流模型新增适配、开源活跃度、融资与产业合作、标杆客户、可验证Revenue／订单及产品标准化；未达到Cloud收入、可调度规模或长期Capacity合同门槛前，维持软件层定位。

### 风险提示

- 阿里Cloud Adjusted EBITA、腾讯New AI Products、百度AI Cloud Infra等口径定义不同，不应直接横向计算市场份额或利润排名。
- WorkBuddy Token、Token Exchange调用量和Crusoe Benchmark均包含公司定义与特定工作负载，需要第三方复现和持续期数据。
- NVIDIA Revenue高增长不保证所有GPU Cloud盈利；代际切换、利息、电力、网络和客户验收会显著改变资产回报。
- Token价格、Credits／AFP倍率、促销和未使用额度会扭曲表面单位成本，必须还原到成功任务、峰值并发和完全成本。
- 国产芯片和软件栈的实验室性能不等于大规模Production稳定性，应以同模型、同精度、同SLO和第三方可复现结果验收。

---

## 2026-11-13｜客户预付款接管CAPEX，Agent套餐接管Token入口：AI Infra竞争从Backlog转向现金闭环

> **观察区间：** 2026年11月7日—11月13日  
> **口径说明：** “已确认事实”指公司公告、官方产品文档、监管文件或财报；“公司口径”保留企业定义与假设，不直接等同于审计Revenue、可取消条件已消除或可持续Gross Margin；“分析判断”是本周报对未来3—12个月的推演。

### 一、核心结论

1. **Neocloud的融资单元正在由GPU和Backlog转向客户预付款覆盖的可交付Capacity。** CoreWeave称未来三个月预计收到约90亿美元客户预付款和保证金；Nebius称Q3新签1年以上合同的预付款覆盖相关CAPEX超过100%，可比1—3年合同的常态覆盖率约50%—60%。这类资金降低外部融资需求，但不能替代按期交付、客户验收和合同期限匹配。

2. **CoreWeave证明了规模化AI Cloud需求，也同时暴露“经营利润被资本成本吞噬”的边界。** Q3 Revenue为36.61亿美元、同比增长168%，Revenue Backlog约1,325亿美元；但净利息费用8.46亿美元，高于2.07亿美元Operating Income，Net Loss为7.09亿美元。未来估值分水岭不是Revenue增长本身，而是每新增1美元Revenue需要多少CAPEX、预付款和利息。

3. **Nebius把预付款、Owned Data Center与软件栈组合成更轻的增长模型，但客户口径仍需拆分。** Q3集团Revenue为9.81亿美元、Adjusted EBITDA为4.66亿美元；公司称自Q3以来新签TCV约120亿美元，并给出2027年170亿—200亿美元初步Revenue指引。该指引建立在大规模交付和高预付款假设上，尚不能直接视作已验收Revenue。

4. **Coding Agent竞争已从“谁的模型最好”升级为“谁掌握Agent Harness、模型路由和Credits账本”。** Anthropic推出Fable 5.2并强调按任务成本；阿里百炼让Codex、Claude Code等通过Skill调用图像、视频、语音与决策模型；火山方舟用Ark CLI把Agent Plan直接配置进Codex；华为码道把并发Bash、跨端记忆和积分计费放进同一产品。Public Token价格继续下降，但入口方正在把利润转移到订阅、路由、缓存、工具和任务SLA。

5. **SenseCore应把“客户出资的Production Capacity”做成标准产品，而不是复制高杠杆Neocloud。** 最优路径是以预付款、Take-or-pay或客户CAPEX覆盖新增GPU和国产集群，同时出售验收、Serving优化、Private Network与任务SLA。清程极智本周未出现新增可验证Cloud Revenue、可调度算力规模或长期Capacity合同，继续归入AI Infra基础软件／异构算力效率层。

### 二、关键动态及影响

#### 1. CoreWeave：Backlog创新高，但利息已经成为第一性约束

**已确认事实。** CoreWeave 11月10日披露Q3 Revenue 36.61亿美元，同比增长168%；Operating Income 2.07亿美元，Adjusted Operating Income 3.79亿美元，Net Loss 7.09亿美元，净利息费用8.46亿美元。Revenue Backlog约1,325亿美元，公司上调2026全年Revenue指引至130亿—133亿美元，并将全年CAPEX区间收窄至370亿—390亿美元。[CoreWeave Q3 2026 Results，2026-11-10](https://investors.coreweave.com/news/news-details/2026/CoreWeave-Reports-Strong-Third-Quarter-2026-Results/default.aspx)

公司还披露：

- Active Power超过1.7GW，Total Contracted Power超过4.6GW；
- 未来三个月预计收到约90亿美元客户预付款和保证金；
- 新增42亿美元可转债、26亿美元短期限合同融资工具；
- Q4预计利息费用10.5亿—11.5亿美元；
- CoreWeave Forge把训练、Inference、Evaluation和Agent开发放进统一环境；
- 公司口径称Vera Rubin NVL72在Cognition首批Production Workload上相对GB200 NVL72实现4.8倍Token吞吐。

**边界。** Revenue Backlog包含尚需满足交付和服务可用性条件的Committed Contracts，不等于全部已验收、不可取消或可立即确认的Revenue；4.8倍Token吞吐是特定客户与平台对比，不能直接外推到所有模型和SLO。

**分析判断。** CoreWeave已经把Neocloud竞争推进到“金融工程＋客户预付款＋Cloud软件”的阶段。真正的正循环是：

> 客户长约与预付款 → 设备和数据中心融资 → 提前交付 → Revenue与经营现金流 → 更低边际资金成本。

但反向循环同样存在：交付延期或客户验收变化会推迟Revenue，而利息仍按期发生。Q3净利息费用约为Operating Income的4.1倍，说明高增长并未自动转化为股东层利润。CoreWeave的下一阶段不是证明“有需求”，而是证明Backlog能以低于毛利扩张速度的资本成本兑现。

#### 2. Nebius：预付款把CAPEX风险前移给客户，Owned Data Center提高长期回报

**已确认事实／公司口径。** Nebius 11月12日披露Q3集团Revenue 9.81亿美元，同比增长571%；Adjusted EBITDA 4.66亿美元，Net Loss from Continuing Operations为3,750万美元。公司股东信称，自Q3开始以来新签TCV约120亿美元；Q3新签1年以上合同的预付款覆盖相关CAPEX超过100%，可比1—3年合同的预付款覆盖率约50%—60%。[Nebius Q3 2026 Results，2026-11-12](https://nebius.com/newsroom/nebius-reports-third-quarter-2026-financial-results) [Nebius Shareholder Letter / SEC Exhibit，2026-11-12](https://www.sec.gov/Archives/edgar/data/1513845/000110465926126008/tm2629571d1_ex99-2.htm)

公司同时给出：

- 2026 Revenue指引30亿—34亿美元；
- 2027初步Revenue指引170亿—200亿美元；
- 2027预计CAPEX 120亿—130亿美元；
- 公司预计上述CAPEX的75%—85%由预付款与可用的Investment-grade Asset-backed Financing覆盖；
- 新交易的每MW年合同价值由此前2,000万—2,500万美元提高至超过2,500万美元；
- 多数新增Capacity将来自自有数据中心，而非纯租赁机房；
- 公司目标在2027年底前实现税前盈亏平衡。

**边界。** 120亿美元TCV是合同总价值，不是季度Revenue；集团Revenue还包括Avride、TripleTen等业务，不能全部归入AI Cloud。2027指引依赖新站点、GPU、网络与客户验收按计划完成，仍具显著执行风险。

**分析判断。** Nebius正在形成与CoreWeave不同的资本结构：

| 维度 | CoreWeave | Nebius |
|---|---|---|
| 本周核心证明 | 超大规模Revenue与Backlog兑现 | 预付款覆盖CAPEX与高ACV／MW |
| 资金来源 | 客户预付款、Operating Cash Flow、债务与股权工具并用 | 客户预付款、资产支持融资、自有资产与后续资本 |
| 资产策略 | 大规模租赁与自有部署并行 | 强调多数新增Capacity进入Owned Data Center |
| 主要风险 | 利息、客户集中、短合同融资与巨额CAPEX | 高指引兑现、站点建设、客户集中与扩张速度 |
| 软件上移 | Forge覆盖训练到Agent开发 | Full-stack AI Cloud与Production Deployment |

两者都在从“GPU租赁商”变为AI Cloud平台，但资本效率的关键不是轻资产或重资产标签，而是客户预付款、合同期限、资产寿命和Residual Value能否匹配。

#### 3. Anthropic：Fable 5.2把竞争单位明确为“每个成功任务的成本”

**已确认事实／公司评测。** Anthropic 11月9日发布Claude Fable 5.2与Mythos 5.2，定价为每百万输入Token 8美元、输出Token 40美元；Fast Mode价格翻倍，Token生成速度最高提升2.5倍。公司称Fable 5.2在Claude Code默认Medium Effort下比上一代使用更少Token，并以自有FrontierCode评测展示不同Effort下的Accuracy／Cost关系。[Anthropic，2026-11-09](https://www.anthropic.com/claude-fable-and-mythos-5-2)

**边界。** FrontierCode、内部代码占比及成本比较主要为公司自测，不等同于独立第三方Production Benchmark；复杂任务的真实成本还取决于Tool Call、SubAgent、重试、Sandbox时长和人工复核。

**分析判断。** Claude Code与Codex正在把模型路由显性化：强模型作为Advisor／Orchestrator处理困难步骤，小模型承担搜索、执行和批量子任务。企业最终购买的不是固定模型，而是一个能动态分配：

- 推理强度；
- 快慢模型；
- 交互式与后台任务；
- 工具、浏览器与Sandbox；
- 安全审计与人工接管；
- Public Cloud与Private Capacity。

这会让“每百万Token标价”成为原材料价格，而“每个成功任务的完全成本”成为采购指标。强模型即使Token更贵，只要减少重试和人工审查，仍可获得任务级溢价。

#### 4. 阿里与火山：Codex／Claude Code成为Cloud Token Plan的通用前端

**已确认事实。** 阿里云百炼更新Token Plan接入方式：Claude Code通过Slash Command、Codex和Qwen Code通过Skill、OpenCode等通过Agent，可调用图像、视频、语音、实时对话和决策模型；个人版与团队版使用统一Credits账本。[阿里云百炼Token Plan接入概览，2026-11](https://help.aliyun.com/zh/model-studio/token-plan-integration-overview)

火山方舟11月11日更新Agent Plan的Codex接入文档，支持Responses API，并通过Ark CLI一键完成认证、Profile、默认模型和Harness配置；也可把方舟Agent Plan作为Codex的Model Provider。[火山方舟Agent Plan × Codex，2026-11-11](https://console.volcengine.com/ark/region:cn-beijing/docs/agent-plan-personal-codex)

**分析判断。** 这两项变化很重要，因为它们把Codex与Claude Code从“海外模型的专属客户端”变成中国MaaS和Token Hub的分发外壳：

1. Agent Harness保留用户习惯、权限和工作流；
2. Cloud Provider替换底层Model Endpoint、Credits和路由；
3. 多模态能力通过Skill／Slash Command绕过文本协议限制；
4. 客户关系、用量数据和结算留在Cloud入口；
5. 模型公司获得分发，但默认路由和价格控制进一步让渡。

阿里的优势是Qwen、百炼、Qoder／Qwen Code与多模态模型Portfolio；字节的优势是豆包模型、TRAE、飞书入口、火山方舟与Ark CLI可以形成开发者和企业GTM闭环。未来3—12个月，真正的胜负指标不是“支持多少模型”，而是外部付费席位、生产任务量、缓存命中率与Cloud Revenue转化。

#### 5. 华为码道：国产Coding Agent开始优化并发、记忆和Token账本

**已确认事实。** 华为云码道CodeArts 11月10日更新，Bash单轮最多并行3条命令，Read合并上下文往返以降低Token开销；端侧与云端记忆统一并跨IDE、Web与移动端同步；同时增强资源监控、积分独立计费和AI度量指标。[华为云码道更新日志，2026-11-10](https://support.huaweicloud.com/wtsnew-codeartsagent/index.html)

**分析判断。** 这表明国内Coding Agent已经从模型接入进入Runtime工程：

- 并发Bash提高任务吞吐，却增加Sandbox与峰值GPU需求；
- Read合并减少Token往返，直接改善有效毛利；
- 跨端记忆提高留存，并把状态存储变成Cloud资产；
- 独立积分与AI度量让订阅、Credits和企业分摊可运营；
- 鸿蒙、CodeArts DevOps与华为云身份体系构成企业入口。

腾讯Hy4已通过TokenHub、WorkBuddy、CodeBuddy、元宝、ima和企业微信助理分发；百度千帆也把Token Plan、Coding Plan与Agent平台纳入同一入口。本周未见两者新增同量级硬披露，因此竞争位置不变，但都在沿“模型—Agent入口—Credits—Cloud”路径收束。

### 三、竞争格局变化

| 公司／阵营 | 本周可验证变化 | 竞争含义 | 当前判断 |
|---|---|---|---|
| CoreWeave | Q3 Revenue 36.61亿美元；Backlog 1,325亿美元；预计三个月约90亿美元客户预付款／保证金 | 规模与融资能力继续领先，利息成为利润瓶颈 | 海外Neocloud第一梯队，资本风险未消失 |
| Nebius | Q3 Revenue 9.81亿美元；Q3以来新签TCV约120亿美元；新签长约预付款覆盖相关CAPEX超100% | 客户资金、Owned Data Center与Full-stack Cloud形成差异化 | 上调兑现能力，保留高指引折价 |
| Lambda | 本周未见改变排序的新财务或Capacity硬披露 | 开发者入口和模型训练生态仍是优势 | 位置不变，等待收入、合同与电力披露 |
| Crusoe | 本周未见改变排序的新合同披露 | 能源、园区与AI Cloud垂直整合仍具壁垒 | 位置不变，重点看Anchor客户验收 |
| Microsoft／Hyperscaler | 上周加强Neocloud监督，本周CoreWeave、Nebius用预付款和验收数据回应市场 | Anchor客户同时成为融资方、验收方与风险控制者 | 对供应商控制权继续上升 |
| Anthropic／Claude Code | Fable 5.2强化Accuracy／Cost、Advisor／Orchestrator和Fast Mode | 模型路由与任务成本成为产品核心 | 高端Coding Agent能力上调 |
| OpenAI／Codex | 本周CLI更新模型Provider浏览与增量Tool Update，未见改变模型排名的发布 | Codex继续成为可替换Provider的Agent Harness | 入口价值增强，模型锁定度下降 |
| 阿里云 | Token Plan通过Skill／Command扩展至图像、视频、语音与决策模型 | 百炼由文本Token包升级为多模态Agent采购层 | 国内Portfolio完整度领先 |
| 火山引擎 | Agent Plan通过Ark CLI和Responses API接入Codex | 豆包／第三方模型可借Codex Harness分发 | 开发者入口与Cloud结算进一步整合 |
| 华为云 | 码道增强并发Bash、Token压缩、跨端记忆与积分计费 | 昇腾、CodeArts与企业身份形成国产闭环 | 企业Runtime能力上调 |
| 腾讯云 | Hy4已进入TokenHub及多产品入口，本周无新增同量级硬披露 | 模型、WorkBuddy／CodeBuddy、企业微信与Credits闭环仍具优势 | 位置不变，需验证付费留存 |
| 百度智能云 | 千帆维持Token Plan、Coding Plan、Agent与MaaS一体化，本周无排序级变化 | 政企入口与交付仍是主要优势 | 位置不变，需补Production指标 |
| SenseCore | 无新增公开披露改变排名 | 可用预付款＋验收能力重构独立AI Cloud竞争 | 应主打客户出资的Production Capacity |
| 清程极智 | 未见新增Cloud收入、可调度规模或Capacity长约 | 赤兔、八卦炉与AI Ping仍属于效率软件 | 不进入Neocloud／GPU Cloud排名 |

### 四、对GPUaaS与Inference／Token的影响

#### 1. GPUaaS：预付款覆盖率将成为继利用率后的第二个核心指标

未来3—12个月，GPUaaS项目应至少同时披露四个比率：

| 指标 | 公式／含义 | 作用 |
|---|---|---|
| Contract Coverage | Take-or-pay等合同覆盖新增Capacity的比例 | 判断需求确定性 |
| Prepayment Coverage | 客户预付款覆盖GPU、机房、网络CAPEX的比例 | 判断外部融资需求 |
| Acceptance Coverage | 已通过性能和Production验收的Capacity比例 | 判断Revenue可确认性 |
| Interest Coverage | Operating Income或现金毛利对利息的覆盖 | 判断资本结构可持续性 |

客户预付款会让高质量Anchor Contract获得更低融资成本，并拉开有客户入口与无客户入口Neocloud之间的差距。但预付款不是免费资本：它通常伴随更强的交付时间、SLA、Credit与退款权。供应商若延迟，资金风险会从“债权人追索”变成“客户合同追索”。

**价格判断。** 已验收、带预付款的Dedicated Capacity可能维持溢价；无Anchor客户、未验收的现货GPU则面临更高折价。GPU代际升级后，旧卡不会简单失去价值，而会转向低成本Fine-tuning、Batch Inference和延迟不敏感任务，价格由电力、软件效率和剩余折旧共同决定。

#### 2. Inference／Token：Public价格继续下探，任务SLA和Fast Mode形成新利润池

Anthropic将同一模型划分Standard与Fast Mode，阿里、火山、腾讯、百度和华为把模型装入Credits套餐，说明Inference利润池正在分层：

- **Commodity Token：** 公开API、低SLA、可替换模型，价格持续下降；
- **Routed Token：** 入口根据难度、缓存和成本自动选模型，利润来自路由效率；
- **Reserved Throughput：** 企业为并发、稳定延迟和专属Capacity付费；
- **Agent Runtime：** Sandbox、Tool、Memory、Security、Observability与长期任务；
- **Outcome／Task SLA：** 按成功任务、完成时间或业务结果计费。

Token Hub若只做API转售，会被Hyperscaler套餐和模型厂直销挤压；若能控制路由、缓存、跨芯片Serving和Dedicated Deployment，则可成为企业中立采购层。模型公司则需要在“被Cloud分发带来Token量”与“失去默认路由、账单和客户数据”之间重新定价。

#### 3. Coding Agent正在提高Inference波峰，而不是只增加平均Token

并发SubAgent、Bash、Browser与长任务会制造明显的短时峰值。对AI Infra而言，平均GPU利用率并不足以衡量价值，需要新增：

- 每Agent Session峰值并发；
- 长任务P95／P99持续时长；
- Cache Hit Rate与上下文复用；
- Tool等待期间的GPU释放率；
- 每成功任务的Input／Output／Reasoning Token；
- 重试、失败与人工接管成本。

这会推动Serverless与Reserved Capacity并存：长尾用户共享弹性池，企业核心Agent使用预留吞吐和Private Sandbox。能同时优化两者的Cloud将获得高于裸Token的Gross Margin。

### 五、对SenseCore的具体传导

#### 1. 推出Customer-funded Production Capacity

SenseCore不应复制CoreWeave式高杠杆扩张，而应把新增Capacity分为三类标准合同：

1. **客户预付款型：** 客户预付覆盖50%—100%设备与部署成本，SenseCore提供Dedicated Cluster、SLA和运营；
2. **Take-or-pay型：** 以最低消费覆盖折旧、电力和融资，超额按GPU小时或Token计费；
3. **客户CAPEX型：** 客户购买GPU／国产加速卡，SenseCore提供机房、集群设计、调度、Serving和SRE。

三类合同都应明确Design Freeze、分阶段验收、客户变更补偿、延期Credit和设备Residual Value归属。目标不是最大化名义Backlog，而是最大化**预付款覆盖后的风险调整Gross Profit**。

#### 2. 把Primary Production Cloud从销售定位变成验收产品

针对年GPU Cloud预算1,000万—1亿元的Multi-vendor客户，SenseCore应争取核心生产池，而非排他采购。标准验收包应包括：

- 同模型、同SLO的每卡有效Token；
- 训练MFU、Checkpoint恢复与作业成功率；
- P95／P99延迟和峰值并发；
- Private Network、数据隔离和审计；
- 国产与NVIDIA池之间的迁移时间；
- 已签、已交付、已验收、已计费四级漏斗。

并行科技可继续承担多地域弹性与HPC长尾，无问芯穹承担异构迁移，SenseCore要用Production SLA、Dedicated Inference和专家服务把份额由三分之一提升到50%—60%。

#### 3. 对接Codex／Claude Code，但保留中立Model Provider定位

阿里与火山已经证明，Codex／Claude Code可以成为第三方Cloud的前端。SenseCore可提供：

- OpenAI／Anthropic兼容Endpoint；
- Codex、Claude Code、OpenCode与企业IDE的一键Profile；
- 多模型路由、Prompt Cache和KV Cache复用；
- Private Sandbox、Browser、Bash与MCP安全网关；
- 国产芯片模型适配和Fallback；
- 企业Credits、成本中心和部门配额。

SenseCore不需要复制完整消费者Coding产品，而应成为企业Agent Harness背后的中立Production Cloud。这样既能承接模型公司，也能承接阿里、火山、腾讯等入口无法覆盖的私有化和国产化需求。

#### 4. Inference合同由Token价改为“吞吐＋任务＋安全”三层

建议报价结构：

- 底层：Reserved Tokens／Second、并发和P95延迟；
- 中层：模型路由、缓存、量化和跨芯片优化节省分成；
- 上层：Agent Session、Sandbox时长、Tool Call、安全审计与任务成功率；
- 风险条款：峰值Burst、失败重试、客户模型升级和长上下文超限。

这能避免Public Token降价完全传导到Gross Margin，并把工程能力变成可计费产品。

#### 5. 清程极智与软件伙伴：只按可复现效率采购

清程极智的赤兔、八卦炉与AI Ping，无问芯穹的异构调度，以及基流科技的集群建设运营，可作为SenseCore国产化供应链。采购与合作应统一采用：

- 同硬件、同模型、同精度、同SLO；
- 每卡有效Token、训练MFU与通信效率；
- 故障恢复时间与大规模集群稳定性；
- 模型／芯片适配周期；
- 可复现客户案例、软件License／服务Revenue与标准化交付。

本周未出现把清程极智升级为GPU Cloud竞争者的证据，不应将技术性能宣传等同于Cloud Revenue或可调度Capacity。

### 六、未来观察指标及风险

1. **CoreWeave：** 约90亿美元预付款／保证金实际到账节奏、退款与交付条件；Q4利息费用是否超过Operating Cash Profit增长；370亿—390亿美元CAPEX的验收转化。
2. **Nebius：** 120亿美元TCV的客户集中、合同期限和取消条款；2027年170亿—200亿美元Revenue指引对应的站点、GPU、预付款和验收进度。
3. **Neocloud融资：** 客户预付款、Asset-backed Financing、可转债和短合同融资的资金成本及期限错配；预付款是否被限制用途。
4. **Microsoft／Hyperscaler：** 是否把Design Freeze、网络、供电、Commissioning和Customer Acceptance写成统一供应商标准；新增Neocloud合同是否继续集中。
5. **Lambda／Crusoe：** Anchor客户是否提供预付款或项目融资；开发者入口、能源和园区一体化能否转化为更低资金成本。
6. **Claude Code／Codex：** 强模型Advisor／Orchestrator与小模型SubAgent的真实任务成本；Fast Mode、长任务和安全控制是否形成独立付费。
7. **阿里云：** Token Plan多模态Skill调用量、团队席位、Qwen／第三方模型路由、百炼Revenue和企业续费。
8. **字节闭环：** 豆包、TRAE、飞书与火山方舟／Ark CLI之间的外部付费席位、Agent Production Workload和Cloud收入转化。
9. **腾讯／百度／华为：** Hy4、千帆、码道的付费用户、Credits消耗、缓存命中、任务成功率、企业席位和Inference Gross Margin。
10. **Inference价格：** Public Token、Fast Mode、Reserved Throughput与Outcome Pricing之间的价格差；低价套餐是否依赖未使用额度。
11. **SenseCore：** 新增CAPEX的预付款／Take-or-pay覆盖率、Acceptance Coverage、Interest Coverage、Primary Vendor份额及每GPU小时Gross Profit。
12. **清程极智：** 赤兔、八卦炉在生产集群的第三方可复现结果、国产芯片与主流模型新增适配、开源活跃度、标杆客户、可验证Revenue／订单及产品标准化；未达到Cloud收入、可调度规模或长期Capacity合同门槛前，维持软件层定位。

### 风险提示

- CoreWeave与Nebius的大量数据来自公司Non-GAAP或Forward-looking口径，不能等同于审计利润和确定回款。
- Revenue Backlog、TCV、ARR、预付款、已验收Revenue属于不同层级，不应混用；客户预付款可能附带退款、Credit与严格交付义务。
- 模型厂发布的Benchmark、任务成本和Token效率受Harness、Prompt、工具、缓存、硬件与SLO影响，跨平台比较需谨慎。
- 中国Token Plan的促销价、Credits倍率与未使用额度会改变真实单位经济性；低标价不代表可持续Inference Gross Margin。
- 国产芯片与软件栈的实验室性能不等于大规模Production稳定性；应以同模型、同精度、同SLO和第三方可复现结果验收。

---

## 2026-11-06｜Microsoft收紧Neocloud验收，Coding Agent进入订阅运营：AI Infra从合同额转向可用产能

> **观察区间：** 2026年10月31日—11月6日  
> **口径说明：** “已确认事实”指公司公告、官方产品文档、监管文件或财报；“公司口径”保留企业定义与假设，不直接等同于审计Revenue、已验收Capacity或可持续Gross Margin；“可信报道”指可靠媒体取得但尚未由交易各方完整确认的信息；“分析判断”是本周报对未来3—12个月的推演。

### 一、核心结论

1. **Neocloud竞争从签约能力进入工程验收与客户治理阶段。** Reuters援引Bloomberg称，Microsoft正在加强对Nebius、IREN和Nscale部分数据中心项目的审查，并对新增Neocloud交易更谨慎；Microsoft表示其基础设施策略仍由自建、租赁和第三方合作共同组成。这里的变化不是Microsoft退出Neocloud，而是客户开始把网络设计、供电、建设进度和验收权放到合同额之前。

2. **IREN的数据同时证明需求真实、兑现仍受交付约束。** 公司披露季度AI Cloud Revenue接近三倍至2亿美元、Operating ARR达到10亿美元，超过40亿美元Contracted ARR已安排资金，但因客户要求的网络设计调整与供应商时间，主要产能目标由年末推迟至2027年1月底，并可能延至2月底。Contracted ARR、Operating ARR与Revenue必须分开，真正决定现金流的是Commissioning、Testing和Customer Acceptance。

3. **Coding Agent已从模型竞赛进入“运行时＋安全控制＋订阅运营”竞争。** 华为云码道本周增强批量读写、非阻塞Bash、记忆与订阅升级；Claude Enterprise新增Security Center、Inference Hooks、集中管理和访问控制；火山方舟与腾讯Token Plan则继续扩充多模型套餐。未来利润不只由每百万Token价格决定，而由任务完成率、工具调用、安全治理和席位续费共同决定。

4. **大厂模型入口继续向“多模型采购层”收束。** 阿里百炼、腾讯TokenHub、火山方舟和华为码道都在兼容自研与第三方模型，并连接Codex、Claude Code或邻近Coding Agent工具。模型公司获得分发，但Cloud与企业入口掌握路由、套餐、客户关系和工作负载数据；缺少入口的独立Token Hub必须以中立性、跨芯片效率和Dedicated Inference建立壁垒。

5. **SenseCore的核心产品应从GPU池升级为Acceptance-ready Production Cloud。** 新增Capacity不仅要有Take-or-pay，还要有冻结的网络设计、分阶段验收、性能基线和变更补偿；Inference则应按有效任务、Reserved Throughput与安全SLA收费。清程极智本周未出现新增可验证Cloud Revenue、可调度算力规模或长期Capacity合同，继续归入AI Infra基础软件／异构算力效率层。

### 二、关键动态及影响

#### 1. Microsoft加强Neocloud项目监督：买方开始收回工程控制权

**可信报道。** Reuters 11月5日援引Bloomberg称，Microsoft加强了对Nebius、IREN和Nscale部分数据中心项目的监督，正在退出其认为风险较高的项目，并讨论是否签署新的Neocloud交易。报道同时指出，Microsoft仍未完全排除第三方Capacity，并强调自建数据中心、租赁设施与战略合作共同构成其基础设施策略。[Reuters，2026-11-05](https://www.reuters.com/business/microsoft-tightens-oversight-neocloud-data-center-projects-bloomberg-news-reports-2026-11-05/)

同一报道列出三个具体信号：

- IREN因Microsoft要求调整网络设计，部分交付时间后移；
- Microsoft未行使将Nscale得州合同规模扩大一倍以上的选择权；
- Microsoft此前因电力连接推迟至2030年代，退出Nscale英国Loughton旗舰项目的Anchor租约。

**边界。** “加强监督”不等于相关合同全部取消；Nscale得州事件涉及未行使扩容Option，不应把可选Capacity当作已签Backlog后再视为削减。Nebius与Nscale未对Reuters即时回应，因此具体项目范围和商业条款仍待确认。

**分析判断。** Hyperscaler正在把Neocloud合同由单纯的MW／GPU采购升级为工程总包式治理。未来项目融资会重点审查：

1. 网络拓扑与GPU代际是否在签约前冻结；
2. 电力、冷却、机房和网络是否能同步交付；
3. Commissioning与Customer Acceptance能否形成分阶段付款；
4. 客户提出设计变更时，延期、成本和Credit由谁承担；
5. 未行使Option、条件合同与Firm Backlog是否清楚拆分。

这会淘汰依赖Headline合同融资、但工程控制薄弱的Neocloud，也会提升具备数据中心、网络、集群软件和SRE一体化交付能力的玩家价值。

#### 2. IREN：2亿美元Revenue与40亿美元ARR之间，隔着验收门槛

**已确认事实／公司口径。** IREN 11月5日披露，季度AI Cloud Revenue接近三倍至2亿美元，Operating ARR达到10亿美元；公司称超过40亿美元的Contracted ARR已获得资金安排，现计划在2027年1月31日前投入运营，且可能延至2月底。公司明确说明，Revenue将在数据中心交付后的Commissioning、Testing和Customer Acceptance完成后逐步爬坡。[IREN Q1 FY2027 Results，2026-11-05](https://iren.gcs-web.com/news-releases/news-release-details/iren-reports-q1-fy27-results)

公司监管文件还披露，Horizon 1已于2026年8月交付并获Microsoft接受；Horizon 2—4正在按Microsoft要求实施网络设计变更，双方同时讨论交付日期、费用、Credit与成本补偿。[IREN SEC Filing，2026-11-05](https://www.sec.gov/Archives/edgar/data/1878848/000187884826000065/irenreportsq1-fy27result.htm)

**分析判断。** IREN不是“需求消失”的案例，而是“需求兑现必须经过设计冻结和验收”的案例。建议用三层口径比较Neocloud：

| 口径 | 含义 | 可信度 |
|---|---|---|
| Contracted ARR／Backlog | 合同期内的潜在收入或公司年化口径 | 需扣除条件、Option、延期和取消风险 |
| Operating ARR | 已投入服务的Capacity按公司假设计量的年化规模 | 高于规划值，但仍不等同审计Revenue |
| Recognized Revenue／Cash | 已交付、已验收并确认的收入与回款 | 最接近真实经营兑现 |

未来市场不会否定Backlog，而会给“已验收、可计费、可回款”的部分更高权重。

#### 3. Claude Enterprise：安全控制成为Agent Runtime的独立产品层

**已确认事实。** Anthropic 11月5日更新Claude Enterprise，新增Security Center、Inference Hooks、集中管理及更多访问控制，其中部分仍处Beta。[Claude Release Notes，2026-11-05](https://support.claude.com/en/articles/12138966-release-notes)

**分析判断。** Codex与Claude Code的竞争正在从模型和IDE体验扩展到企业Control Plane：

- 管理员能否集中定义MCP、网络、文件和凭证权限；
- 是否能在Inference前后插入策略、审计与阻断；
- 长任务、SubAgent和后台执行能否被追踪；
- 数据是否可保留在客户指定Cloud或Private Network；
- 安全事件能否与企业SOC、SIEM和工单系统联动。

这类功能未必产生大量新增Token，却能提高企业席位价格、续费率和Production Workload占比。对AI Infra供应商而言，安全运行时正在成为高于裸Inference的利润池。

#### 4. 华为码道：从“会写代码”转向长任务运行与端内订阅

**已确认事实。** 华为云码道CodeArts 11月3日上线多项商用更新：智速模式、批量文件读取、带上下文搜索、非阻塞Bash后台执行、IDE端微信扫码支付和Token套餐升级；记忆模块及部分SubAgent展示能力处于公测。[华为云码道更新日志，2026-11-03](https://support.huaweicloud.com/wtsnew-codeartsagent/index.html)

**分析判断。** 这些更新看似偏产品细节，实际对应三类AI Infra需求：

| 产品变化 | 底层需求 | 商业含义 |
|---|---|---|
| 非阻塞Bash、批量读写 | 长任务沙箱、任务队列、状态持久化 | Agent从短对话转向持续执行 |
| 智速模式 | 模型路由、低延迟Inference、Token压缩 | 用不同SLO覆盖价格敏感用户 |
| 端内支付与套餐升级 | 用量计量、Credits、订阅与限流 | Coding Agent开始形成直接Token变现 |
| 记忆与SubAgent | 长上下文、向量存储、并发编排 | 单用户Token消费和粘性上升 |

华为正在把国产模型、CodeArts工具链、Agent执行与Cloud计费做成一体化入口，其优势不只来自昇腾供给，也来自研发流程和政企身份体系。

#### 5. 腾讯与火山：多模型套餐继续压低开发者迁移成本

**公司渠道／官方文档。** 腾讯云开发者社区11月6日介绍，Hy4正式版进入Token Plan，个人套餐覆盖28—468元区间，并区分订阅与按量调用；这属于腾讯官方社区的产品说明，不是审计经营数据。[腾讯云开发者社区，2026-11-06](https://cloud.tencent.com/developer/article/2777850)

火山方舟11月2日更新Coding Plan模型目录，新增Kimi-K3.1-Pro，并提供DeepSeek-V4.1-Flash-Economy等不同成本档位；Kimi模型支持函数调用和上下文缓存。[火山方舟模型公告，2026-11-02](https://console.volcengine.com/ark/region:cn-beijing/docs/coding-plan-personal-model-release)

**分析判断。** 腾讯和火山都在降低“更换模型”的摩擦：用户保留Agent Harness和套餐，只需改变路由。模型公司的直接API关系因此弱化，Cloud入口则掌握实际调用、缓存、价格弹性和续费数据。未来Public Token标价仍会下降，但套餐未使用额度、缓存折扣和模型路由会让真实Gross Margin与标价分离。

### 三、竞争格局变化

| 公司／阵营 | 本周可验证变化 | 竞争含义 | 当前判断 |
|---|---|---|---|
| Microsoft Azure | 据报道加强Nebius、IREN、Nscale项目监督，并更谨慎评估新增Neocloud合同 | Hyperscaler从Anchor客户升级为工程验收与Capacity治理者 | 不等于退出Neocloud，但显著提高交付门槛 |
| IREN | AI Cloud Revenue约2亿美元；Operating ARR约10亿美元；40亿美元以上目标因设计变更与供应商时间后移 | 需求与融资能力得到验证，ARR转Revenue仍依赖验收 | 上调经营规模，保留交付折价 |
| Nscale | Microsoft未行使得州扩容Option，英国项目此前因电力延期失去Anchor租约 | Optional Capacity与Firm Backlog必须拆开 | 不下调已签基础合同，降低远期Option权重 |
| CoreWeave | Q3财报将在11月10日发布，本周无可用新财务披露 | 市场将关注Backlog、Capex、融资成本与验收进度 | 排名不变，等待财报 |
| Nebius | Q3财报将在11月12日发布；项目监督报道尚无公司完整回应 | 客户集中和站点合规进入观察期 | 排名不变，等待公司披露 |
| Lambda／Crusoe | 本周未发现改变排序的新增硬披露 | 开发者入口和能源／园区垂直整合仍是差异点 | 排名不变 |
| Anthropic／Claude | Enterprise新增安全、Inference Hook和集中管理 | Claude Code从模型入口延伸到安全Control Plane | 企业Production能力上调 |
| 华为云 | 码道增强长任务执行、低成本模式、记忆和订阅变现 | 模型、Coding Agent、DevOps与Cloud计费进一步整合 | 国内国产Agent Cloud能力上调 |
| 火山引擎 | Coding Plan新增Kimi-K3.1-Pro及经济型模型档位 | 豆包之外继续强化第三方模型分发与缓存经济性 | 多模型入口优势增强 |
| 腾讯云 | Hy4进入Token Plan，公司渠道强化订阅与按量双模式 | 自研模型、TokenHub与Coding Agent套餐继续收束 | 需验证付费留存和Token毛利 |
| 阿里云 | 本周未见改变排序的新增硬披露 | 百炼、Qwen、Qoder／Qwen Code、Token Plan和Cloud仍是完整Portfolio | 国内第一梯队不变 |
| 百度智能云 | 本周未见同量级新增披露 | 千帆、文心、Comate与政企交付仍有基础 | 位置不变 |
| SenseCore | 无新增公开披露改变排名 | 工程交付和验收能力的重要性上升 | 应强化Acceptance-ready Production Cloud |
| 清程极智 | 本周未见新增Cloud收入、算力规模或Capacity长约 | 赤兔、八卦炉、AI Ping的价值仍属于软件与效率层 | 不进入Neocloud／GPU Cloud排名 |

### 四、对GPUaaS与Inference／Token的影响

#### 1. GPUaaS：客户将按验收节点而非GPU采购节点支付溢价

Microsoft的变化会把大型GPUaaS合同拆成更细的风险节点：

> 电力可用 → 机房完成 → GPU到货 → 网络联调 → Commissioning → 性能测试 → Customer Acceptance → 稳定计费。

未来3—12个月可能出现两套价格：

- **未验收Capacity：** 融资成本高，客户可要求延期Credit、折扣和更强退出条款；
- **已验收Production Capacity：** 可立即承载核心负载，具备更高Reserved溢价和更低空置风险。

因此，GPU数量和规划MW的重要性下降，“Acceptance-adjusted Capacity”更值得比较。建议使用：

> **验收调整后Capacity＝名义GPU／MW × 融资确定性 × 按期交付概率 × 客户验收概率 × 不可取消比例。**

这不是会计口径，而是评估不同Neocloud可兑现供给的分析工具。

#### 2. Inference／Token：利润从每Token价差转向每个成功任务成本

华为的智速模式、火山的经济型模型、腾讯的订阅套餐和Claude的安全控制说明，企业与开发者最终比较的是：

- 一个任务需要多少输入、输出和Cache Token；
- 完成任务要调用多少工具、SubAgent和重试；
- 任务持续多久，是否需要后台沙箱；
- 是否触发安全审批、人工接管和审计；
- 套餐限额、未使用额度与峰值并发如何影响有效价格。

公开Token单价会继续下降，但高端模型仍可凭更少步骤、更高成功率获得任务级溢价。Token Hub若只聚合API，将受到Hyperscaler套餐和模型直销双重挤压；若能跨芯片优化、进行智能路由并提供专属部署，仍可保留中立Control Plane价值。

#### 3. 模型公司：多Cloud分发增加Token量，也让渡客户控制权

Kimi进入火山Coding Plan、第三方模型进入腾讯TokenHub和阿里百炼，意味着模型公司可以更快获得调用量，但入口方会控制：

- 默认模型和降级路由；
- 缓存策略与套餐折扣；
- 客户身份、账单和续费；
- 任务与工作负载数据；
- 底层GPU和Region选择。

模型公司需要在更广分发与直接客户关系之间平衡。未来可能形成“自有旗舰入口＋多Cloud批发分发＋Private Deployment”三层GTM，而非只靠Public API。

### 五、对SenseCore的具体传导

#### 1. 建立Acceptance-ready Capacity产品

SenseCore面向头部模型公司、Token Hub和大型企业的Dedicated Cluster，应把交付包标准化：

1. 签约前冻结GPU、网络、存储、模型与SLO基线；
2. 机房、网络、集群和Inference分阶段验收；
3. 明确客户变更设计时的工期、费用与Credit；
4. 用实际模型吞吐、P95／P99延迟、故障恢复和每卡有效Token验收；
5. 把“已签”“已通电”“已交付”“已验收”“已计费”分别进入Sales与财务看板。

这会降低客户临时改变架构导致的毛利和回款风险，也能让高质量Capacity获得更高价格。

#### 2. 中型Multi-vendor客户：从三分之一份额争取Primary Production Pool

对年GPU Cloud预算1,000万—1亿元的客户，SenseCore、并行科技、无问芯穹等仍会共同进入Vendor List。SenseCore不应追求排他采购，而应争取：

- 核心训练与稳定Inference负载；
- 50%—60%的Production Capacity；
- 统一Private Network与安全审计；
- Reserved Throughput和最低消费；
- 客户更换模型或Coding Agent时底层环境不迁移。

并行科技可承接弹性与多地域资源，无问芯穹可承接异构迁移，SenseCore应通过验收体系和生产SLA占据Primary Vendor位置。

#### 3. Inference产品：增加任务级与安全级计费

建议在GPU卡时和Token之外，增加：

- Agent Session并发与持续时长；
- Tool／Browser／Bash执行量；
- Dedicated Sandbox与Private Network；
- Inference Hook、审计日志和策略执行；
- P95／P99完成时间与任务成功率；
- 模型路由、缓存命中与国产芯片迁移节省分成。

这能把Claude Enterprise和CodeArts正在验证的安全、长任务与订阅价值传导到SenseCore，而不是停留在低毛利Token生产。

#### 4. Capacity投资：从合同覆盖率升级为验收覆盖率

建议同时追踪两项指标：

- **合同覆盖率：** Take-or-pay、预付款或客户共同出资覆盖的新增投资比例；
- **验收覆盖率：** 已通过客户性能与生产验收、开始稳定计费的新增Capacity比例。

只有合同覆盖率高但验收覆盖率低，仍可能形成延期、Credit和现金流缺口。新增CAPEX应优先对应已冻结设计、明确验收计划的Anchor负载；对政企客户可更多采用客户出资、SenseCore运营的Managed Private AI Cloud。

#### 5. 清程极智与软件伙伴：合作以验收指标为边界

清程极智的赤兔、八卦炉和AI Ping，以及无问芯穹、基流科技等软件栈能力，可用于国产芯片适配、Serving优化和集群运营。SenseCore应以同模型、同硬件、同SLO下的每卡有效Token、训练MFU、故障恢复、模型适配周期和节省成本进行验收。未出现可验证Cloud Revenue、可调度算力规模或长期Capacity合同前，不把清程极智放入GPU Cloud竞争序列。

### 六、未来观察指标及风险

1. **Microsoft：** 是否正式披露Neocloud供应商治理标准；新增与续约合同中网络设计、验收、延期Credit和退出条款如何变化。
2. **IREN：** Horizon 2—4实际交付与验收日期；40亿美元以上Contracted ARR何时转为Operating ARR、Revenue与现金回款。
3. **Nscale：** 得州基础合同与未行使Option的精确边界；IPO披露中的Firm Backlog、电力、融资和客户集中度。
4. **CoreWeave：** 11月10日Q3 Revenue、Backlog、Capex、现金消耗、融资成本和客户验收情况。
5. **Nebius：** 11月12日Q3财报、Microsoft项目进度、站点合规、客户集中与已通电Capacity。
6. **Lambda／Crusoe：** 新增长期合同是否带有预付款、项目融资和已锁定电力；开发者平台是否提升GPU利用率。
7. **Claude Code／Codex：** Enterprise安全控制、Inference Hooks、沙箱与长任务运行时是否形成独立席位或用量收入。
8. **华为码道：** 智速模式的模型路由、任务成功率、Token节省、订阅付费与企业席位留存。
9. **腾讯／火山／阿里：** Token Plan和Coding Plan的付费用户、未使用额度、缓存命中、模型路由、企业续费及Inference Gross Margin。
10. **字节闭环：** 豆包、TRAE、飞书与火山方舟之间的外部付费Token、企业Agent生产负载与Cloud收入转化。
11. **SenseCore：** 已签／已通电／已交付／已验收／已计费Capacity漏斗，Take-or-pay覆盖率、验收覆盖率、每GPU小时Gross Profit与Primary Vendor份额。
12. **清程极智：** 赤兔和八卦炉的生产集群复现、国产芯片与主流模型覆盖、开源采用、标杆客户、标准化Revenue及长期合同。
13. **主要风险：** Microsoft加强监督来自媒体报道，具体合同范围尚未完整披露；IREN的ARR为公司年化口径并依赖利用率与价格假设；腾讯Token Plan材料来自公司开发者社区，不等于审计收入；产品更新不等于形成规模化付费Token。不得把Option、Contracted ARR、规划MW或套餐标价直接等同于已确认Revenue和Gross Margin。

### 结论

本周AI Infra竞争的核心不再是“谁宣布了更多GPU或更大合同”，而是两个可验证问题：

> **Capacity能否在客户设计变更后按期通过生产验收；Agent能否在更低Token、更多工具和更严安全控制下持续完成真实任务。**

Microsoft的监督变化与IREN的延期说明，Neocloud必须把工程、融资与合同做成一个可验收产品；华为码道、Claude Enterprise、腾讯Token Plan和火山方舟则说明，Coding Agent已经进入运行时、安全与订阅运营阶段。SenseCore的最佳位置，是连接两者：以可验收的Dedicated Capacity承载多模型入口，以跨芯片Serving和安全SLA把GPU转换成可持续的任务级Gross Profit。

### 主要来源

- [Reuters：Microsoft加强部分Neocloud项目监督，2026-11-05](https://www.reuters.com/business/microsoft-tightens-oversight-neocloud-data-center-projects-bloomberg-news-reports-2026-11-05/)
- [IREN Q1 FY2027 Results，2026-11-05](https://iren.gcs-web.com/news-releases/news-release-details/iren-reports-q1-fy27-results)
- [IREN SEC披露，2026-11-05](https://www.sec.gov/Archives/edgar/data/1878848/000187884826000065/irenreportsq1-fy27result.htm)
- [Claude Enterprise Release Notes，2026-11-05](https://support.claude.com/en/articles/12138966-release-notes)
- [华为云码道CodeArts更新日志，2026-11-03](https://support.huaweicloud.com/wtsnew-codeartsagent/index.html)
- [火山方舟Coding Plan模型公告，2026-11-02](https://console.volcengine.com/ark/region:cn-beijing/docs/coding-plan-personal-model-release)
- [腾讯混元Hy4与Token Plan说明，2026-11-06](https://cloud.tencent.com/developer/article/2777850)


## 2026-10-30｜Bedrock Token量增17倍，NVIDIA为Neocloud增信：AI Infra进入模型超市与资本担保战

> **观察区间：** 2026年10月24—30日  
> **口径说明：** “已确认事实”指公司公告、官方产品页或监管材料；“公司口径”保留原始统计边界，不直接等同于Revenue、付费Token或Gross Margin；“可信报道”指可靠媒体取得但尚未由交易各方正式确认的信息；“分析判断”是本周报对未来3—12个月的推演。

### 一、核心结论

1. **模型超市已经从产品叙事进入可量化的Token入口。** Amazon披露，Fortune 500客户在Bedrock上的支出同比接近7倍、Token量同比接近17倍；AWS季度Revenue同比增长39%至460亿美元。前两项属于Amazon公司口径，未披露绝对Token量、付费结构和Bedrock Revenue，但足以证明多模型采购、统一治理与Agent Runtime正在把模型流量汇入Hyperscaler。

2. **中国大厂也在把“模型API”收束为统一Token入口。** 腾讯云已将混元、DeepSeek API等旧入口统一迁移至TokenHub；阿里Model Studio同时上架Qwen与DeepSeek，并把Claude Code、Codex、Qwen Code等工具列入客户端生态。未来竞争不只是自研模型谁更强，而是谁控制模型路由、套餐、账单、身份、Agent执行和企业续费。

3. **Cloud AI Infrastructure的约束从GPU供给扩展到现金流与信用支持。** Amazon过去12个月Free Cash Flow转为流出424亿美元，主要因AI相关Property and Equipment投入；与此同时，Reuters称NVIDIA正讨论为Nscale面向Anthropic的数据中心提供数十亿美元信用担保。前者是已确认财报，后者尚未签署。共同信号是：AI Capacity需要的不只是芯片，还需要能够承受建设周期的资产负债表。

4. **Neocloud将出现“有信用增级的产能”和“纯高杠杆产能”的分化。** Gartner经Reuters转述认为，到2032年约80%的Neocloud可能不再独立运营；这是一项行业预测，不是既定结果。未来3—12个月，CoreWeave、Nebius、Crusoe、Lambda、Nscale等的比较重点会从规划MW和Headline Backlog，转向客户预付款、担保结构、融资利差、按期通电和取消条款。

5. **SenseCore应同时应对入口上收与资本门槛上升。** 产品侧要成为中立的Multi-model Production Cloud，以Reserved Inference、跨芯片Serving和Agent Runtime承接TokenHub及模型公司的底层需求；资本侧则要让新增Capacity与Take-or-pay、客户共同出资或可验证生产负载绑定。清程极智本周没有新增可验证Cloud Revenue、可调度算力规模或长期容量合同，继续归入AI Infra基础软件／异构算力效率层。

### 二、关键动态及影响

#### 1. AWS：Bedrock把模型选择权转化为Cloud消费

**已确认事实／公司口径。** Amazon 10月29日财报称，AWS第三季度Revenue为460亿美元，同比增长39%，Operating Income为178亿美元。公司同时披露，Fortune 500客户在Bedrock上的支出同比接近7倍，Bedrock Token量同比接近17倍；Bedrock新增GPT-6系列、Claude 5系列、Kimi K3、Grok 4.7和GLM 5.3等模型，并推出由OpenAI驱动的Bedrock Managed Agents预览。[Amazon 2026 Q3 Earnings Release，2026-10-29](https://ir.aboutamazon.com/files/doc_earnings/2026/q3/earnings-result/AMZN-Q3-2026-Earnings-Release.pdf)

**边界。** Amazon没有披露Bedrock绝对Token量、付费／免费比例、单Token收入或毛利，因此“17倍”不能直接推导Bedrock Revenue增长17倍，也不能用来与火山方舟、阿里百炼或腾讯TokenHub进行市场份额排名。

**分析判断。** 这组数据首次把“多模型货架—Agent运行—企业账单”的闭环量化到支出和Token层。模型超市的价值不在于多列几个模型，而在于企业无需重新签约、重新做身份与安全集成，就能在同一Cloud承诺下切换模型。AWS即使不拥有被调用的模型，也能获得推理、网络、存储、工具调用、治理和Agent Runtime的消费。

#### 2. Microsoft：模型入口与Cloud财务增长进一步合并

**已确认事实。** Microsoft 10月28日披露，FY2027第一财季Microsoft Cloud Revenue为639亿美元，同比增长30%；Azure Revenue增长48%；Commercial Remaining Performance Obligation增至6770亿美元。公司新的“Agents and Infra”分部Revenue为768亿美元、增长25%，但这一分部包含广泛产品，不能等同于AI Infra或Agent Revenue。[Microsoft FY2027 Q1，2026-10-28](https://www.microsoft.com/en-us/investor/earnings/fy-2027-q1/press-release-webcast)

**分析判断。** AWS的Bedrock数据与Microsoft的Cloud增长共同说明，Hyperscaler正在用“模型选择＋Agent入口＋既有企业合同”提高AI工作负载的转化率。Codex、Claude Code等Coding Agent因此不再只是独立应用，而成为Cloud模型目录、企业Commitment和Agent Runtime之间可插拔的流量入口。模型公司获得分发，Cloud获得账单与治理权，独立Token Hub则面临更强的企业采购挤压。

#### 3. 腾讯与阿里：国内模型入口向TokenHub／Model Studio收束

**已确认事实。** 腾讯云公告显示，原腾讯混元大模型、知识引擎DeepSeek API及混元生文旧入口已统一迁移至TokenHub，旧平台于9月30日全面停服。TokenHub以统一API和套餐聚合混元、DeepSeek、GLM、Kimi、MiniMax等模型，并兼容OpenAI与Anthropic协议。[腾讯云迁移公告，访问于2026-10-30](https://cloud.tencent.com/announce/detail/2287)

阿里云Model Studio的官方文档显示，平台10月17日全球上架DeepSeek-V4.1-Flash-1017；客户端与开发者工具列表同时覆盖Claude Code、Codex、Qwen Code、Cursor、Qoder等，且提供Throughput Reservation、Token Plan、Coding Plan和Intelligent Routing。[Alibaba Cloud Model Studio，访问于2026-10-30](https://docs.modelstudio.console.alibabacloud.com/en/model-studio/newly-released-models)

**分析判断。** 腾讯与阿里都在把“自研模型＋第三方模型＋Coding Agent＋套餐计费”做成统一入口。区别在于：阿里更接近全球化Model Studio与完整Cloud Portfolio；腾讯更强调TokenHub聚合、混元与微信／企微／QQ相关入口的潜在协同。二者都会压缩只做API转售的Token Hub利润，但也会扩大对高可靠Wholesale Inference和专属Capacity的需求。

#### 4. NVIDIA—Nscale：GPU厂商开始进入项目融资结构

**可信报道，尚未签署。** Reuters 10月30日援引The Information称，NVIDIA正讨论为Nscale提供数十亿美元信用担保，以支持其为Anthropic建设西弗吉尼亚数据中心的债务融资；资金将用于电力基础设施和建设。报道明确指出交易尚未签署、条款仍可能变化，NVIDIA、Nscale与Anthropic未即时回应。[Reuters，2026-10-30](https://www.reuters.com/technology/nvidia-talks-give-credit-support-nscales-deal-with-anthropic-information-reports-2026-10-30/)

**分析判断。** 如果最终落地，NVIDIA的角色将从GPU供应商与股东延伸为项目信用增级方。这能降低Nscale融资门槛并加快GPU需求兑现，但也会形成新的生态依赖：获得NVIDIA投资、供货和信用支持的Neocloud，融资成本与交付能力可能显著优于没有类似支持的玩家。

#### 5. 资本纪律：AI需求强，不等于所有Capacity都能盈利

**已确认事实。** Amazon披露过去12个月Operating Cash Flow为1683亿美元，但Free Cash Flow转为流出424亿美元，主要原因是Property and Equipment净采购同比增加948亿美元，且主要反映AI投资。[Amazon 2026 Q3 Earnings Release，2026-10-29](https://ir.aboutamazon.com/files/doc_earnings/2026/q3/earnings-result/AMZN-Q3-2026-Earnings-Release.pdf)

**行业预测／风险信号。** Reuters 10月26日报道，CoreWeave、Nebius等Neocloud的债券与股价受到杠杆和回报担忧冲击；Gartner认为约80%的Neocloud到2032年可能不再独立运营。该预测不能视为确定结果，但清楚指出资本结构、客户集中和资产折旧已成为与GPU供给同等级的风险。[Reuters，2026-10-26](https://www.reuters.com/business/musks-warning-hits-neocloud-stocks-debt-concerns-mount-2026-10-26/)

### 三、竞争格局变化

| 公司／阵营 | 本周可验证变化 | 对未来3—12个月的含义 | 当前判断 |
|---|---|---|---|
| AWS | Bedrock Token量近17倍、Fortune 500支出近7倍；模型与Managed Agents继续扩充 | 模型超市开始形成可量化需求聚合，Cloud Commitment吸走企业Token预算 | Hyperscaler Inference入口明显增强 |
| Microsoft Azure | Cloud Revenue增长30%、Azure增长48%、cRPO达6770亿美元 | Agent与Infra被放入同一商业叙事，但分部口径宽，不能当AI Revenue | Portfolio整合领先，需继续看Capex回报 |
| 阿里云 | Model Studio继续上架DeepSeek并覆盖Codex、Claude Code等工具 | Qwen、自研Coding产品、第三方模型、Token Plan与Cloud形成统一采购层 | 国内多模型＋Coding＋Cloud组合仍处第一梯队 |
| 腾讯云 | 旧模型平台统一迁往TokenHub | 从“混元API”转向自研模型＋第三方模型＋套餐＋协议兼容的Token入口 | Inference分发能力上调，利润与留存待验证 |
| 字节／火山引擎 | 本观察期未发现改变排序的新增硬披露 | 豆包、TRAE、飞书、火山方舟的入口闭环仍是其核心优势 | 排名不变，继续看外部付费Token与毛利 |
| 百度智能云 | 本观察期未见同量级新增披露 | 千帆、文心、Comate及政企交付仍有基础，统一Token入口声量偏弱 | 位置不变 |
| 华为云 | 本观察期未见同量级新增披露 | 昇腾、Agentic MaaS、CodeArts与政企Cloud更偏国产全栈闭环 | 国产化优势不变 |
| NVIDIA／Nscale | 信用担保仍处讨论，未签署 | GPU供给、股权与融资可能形成三位一体的Neocloud支持体系 | 不上调已交付Capacity，只上调融资可能性 |
| CoreWeave／Nebius | 杠杆和债券价格承压 | 市场将提高融资成本、客户集中和资产寿命的折价 | 需求仍强，资本风险权重上升 |
| Crusoe／Lambda | 本周未见改变排序的新增硬披露 | 能源、园区、开发者入口仍是差异化；同样需证明现金回报 | 排名不变 |
| SenseCore | 无新增公开披露改变排名 | 中型Multi-vendor、Dedicated Cluster与国产Inference仍有窗口 | 必须同时提升Token入口兼容与资本纪律 |
| 清程极智 | 未见新增可验证Cloud Revenue、算力规模或长约 | 赤兔、八卦炉及异构效率价值仍属于软件层 | 继续列AI Infra基础软件／异构效率层 |

### 四、对GPUaaS与Inference／Token的影响

#### 1. GPUaaS：从“卖卡时”转向“卖可融资、可承诺的生产Capacity”

未来3—6个月，高端GPU需求仍会受到Hyperscaler和模型公司的强劲采购支撑；但Neocloud的可销售供给将按融资条件分层：

- **第一层：** 有Anchor客户、预付款／Take-or-pay、厂商信用支持和已锁定电力的Capacity；
- **第二层：** 有客户合同但融资、并网或GPU交付仍存在条件的Capacity；
- **第三层：** 只有规划MW、意向订单或短期现货需求的Capacity。

第一层可获得更低融资成本与更长合同，第三层则更容易陷入高利率、短租约和GPU代际贬值。GPUaaS价格因此不会简单单边下跌：现货卡时可能因区域和型号波动，而长期Dedicated Capacity的价格将更多反映信用、SLA和交付确定性。

#### 2. Inference／Token：公开价格继续下探，利润向“模型路由＋企业账单＋Agent Runtime”集中

Bedrock、TokenHub和Model Studio共同说明，Token市场正在形成三层利润池：

| 利润层 | 收入来源 | 竞争壁垒 | 主要玩家 |
|---|---|---|---|
| 模型层 | API授权、模型订阅、专属部署 | 能力、品牌、更新速度、任务完成率 | OpenAI、Anthropic、Qwen、Doubao、DeepSeek等 |
| 分发与Control Plane | Token套餐、模型路由、企业账单、治理与Agent工具 | 入口、Commitment、身份、安全、数据和工作流 | AWS、Azure、阿里、腾讯、火山等 |
| 生产Capacity | GPUaaS、Reserved Inference、Dedicated Endpoint、Private Cluster | 电力、融资、Serving效率、SLA和跨芯片运营 | Hyperscaler、Neocloud、SenseCore等 |

对模型公司而言，多Cloud上架扩大流量但让渡部分客户与计费控制；对独立Token Hub而言，多模型聚合已被Hyperscaler复制，护城河必须转向中立路由、跨芯片低成本Serving、专属部署与客户不竞争；对GPU Cloud而言，只有进入这些入口的Wholesale供应链，才能把Token增长转成长期利用率。

#### 3. Codex与Claude Code：入口价值上升，但底层模型与Cloud更可替换

阿里Model Studio和腾讯TokenHub均通过协议兼容接入Codex、Claude Code或邻近工具链，AWS又把多家模型与Managed Agents放进同一平台。未来Coding Agent的竞争单位会拆成：

1. Harness与开发者体验；
2. 模型路由和任务成功率；
3. 沙箱、工具、凭证与安全策略；
4. Token套餐与企业采购；
5. 底层Inference Capacity。

因此Codex或Claude Code可以主导开发者工作流，却未必独占全部Token与GPU利润。掌握企业账单和运行时的平台，可以在不拥有入口品牌的情况下捕获更多基础设施价值。

### 五、对SenseCore的具体传导

#### 1. 产品：建立Multi-model Production Cloud，而不是再做一个公共模型超市

SenseCore不适合正面复制AWS Bedrock、腾讯TokenHub或火山方舟的长尾入口。更可行的产品是：

- 兼容OpenAI与Anthropic协议，适配Codex、Claude Code、TRAE、Qoder等Harness；
- 支持Qwen、Doubao、DeepSeek、Hunyuan、ERNIE及主流开源模型；
- 在NVIDIA与国产GPU之间做量化、路由、P/D分离、KV Cache与SLA分层；
- 提供Reserved Throughput、Dedicated Endpoint、Private Network和审计；
- 让模型公司、Token Hub和中型企业在不迁移应用的情况下切换模型或芯片。

目标不是控制最终用户，而是成为多个入口都可以调用的Primary Production Pool。

#### 2. GTM：把TokenHub与模型公司视为批发客户，把中型企业作为Primary Vendor战场

| 客户类型 | SenseCore角色 | 建议合同 |
|---|---|---|
| 模型公司／Token Hub | Wholesale Inference与专属模型池 | 12—24个月Take-or-pay、最低消费、超额Token计费 |
| 年预算千万元至一亿元的AI-native企业 | Multi-vendor中的Primary Production Cloud | 50%—60%核心负载、Reserved Capacity、统一SLA |
| 大型互联网／政企 | 专项集群、国产迁移、Overflow、Private Agent Runtime | 客户共同出资或项目级Dedicated Cluster |
| 长尾开发者 | 不直接重建GTM | 通过Token Hub、ISV与渠道间接覆盖 |

腾讯和阿里把入口上收后，SenseCore更不应与其争零售API，而应进入它们、模型公司及独立Token Hub的Capacity供应链，同时保留中型企业的直接生产关系。

#### 3. 资本：新增Capacity需要“信用覆盖率”指标

建议新增一个内部指标：

> **Capacity信用覆盖率＝具备Take-or-pay、预付款、客户共同出资或可转让长期合同的新增投资 ÷ 新增Capacity总投资。**

每个扩容项目至少同时满足：

1. 电力和机房可验证；
2. GPU、网络、存储交付时间锁定；
3. Anchor合同覆盖折旧与融资成本；
4. 延期、取消、价格重议和技术代际风险有明确分担；
5. Inference负载能以每GPU小时Gross Profit或每个成功任务成本验收。

NVIDIA可能为Nscale增信的案例意味着，未来大型AI Infra项目会越来越依赖生态方信用。SenseCore若无法获得同等级外部增信，就应更多采用客户出资建设、Managed Private AI Cloud或项目SPV，而非独自承担全部CAPEX。

#### 4. Inference利润：从每百万Token升级为任务与SLA定价

公开Token价格下降时，应增加以下可收费单元：

- Reserved Throughput与峰值并发；
- Agent Session持续时长；
- Tool／Browser执行与沙箱；
- P95／P99任务完成时间；
- 失败重试、人工接管和安全审计；
- 国产芯片迁移与持续优化服务。

这样可把Token产量增长转成生产服务Gross Profit，而不是仅依赖模型API价差。

#### 5. 清程极智与软件栈伙伴：用真实生产指标验收

清程极智、无问芯穹、基流科技等应按软件栈与集群效率合作评估，而不是与Neocloud横向比GPU规模。对赤兔、八卦炉及类似产品，SenseCore应要求同模型、同硬件、同SLO下的每卡有效Token、训练MFU、集群故障恢复、国产芯片覆盖和可复现客户案例。未出现可验证Cloud Revenue、可调度算力或长期容量合同前，不进入GPU Cloud排名。

### 六、未来观察指标及风险

1. **AWS Bedrock：** 17倍Token增长的绝对量、付费比例、模型分布、企业留存和Gross Margin；Managed Agents从预览到生产的转化。
2. **Microsoft：** 6770亿美元cRPO的期限与AI／Cloud构成；Azure增长能否覆盖更高Capex与电力采购。
3. **腾讯TokenHub：** 旧平台迁移后的活跃客户、付费Token、Hy Token Plan续费、模型路由比例和API毛利。
4. **阿里Model Studio：** DeepSeek与Qwen在Codex、Claude Code等工具中的真实调用、Throughput Reservation占比及国际客户增长。
5. **字节／火山：** 豆包、TRAE、飞书与火山方舟之间的外部付费Token、企业续费和Inference Gross Margin。
6. **百度／华为：** 千帆、Comate、Agentic MaaS、CodeArts是否形成统一套餐、账单与生产运行时，而非孤立产品。
7. **NVIDIA／Nscale：** 信用担保是否签署、金额和追索条款；Anthropic项目的融资、并网、GPU到货与验收。
8. **CoreWeave、Nebius、Crusoe、Lambda：** 融资利差、客户集中、已通电MW、Backlog转Revenue、预付款和取消条款。
9. **SenseCore：** Capacity信用覆盖率、Take-or-pay覆盖率、中型Multi-vendor客户的Primary Production份额、每GPU小时Gross Profit、国产Inference有效Token成本。
10. **清程极智：** 赤兔、八卦炉的开源采用、真实集群复现、国产芯片与主流模型覆盖、标杆客户、标准化Revenue或长期合同。
11. **主要风险：** Bedrock 7倍支出与17倍Token均为Amazon公司口径；腾讯TokenHub迁移不等于新增Revenue；NVIDIA信用担保尚未签署；Gartner的80%为远期预测。不得把平台迁移、公司增长倍数、潜在担保或规划Capacity直接等同于已确认利润。

### 结论

本周AI Infra竞争的主线已经从“谁有更多模型和GPU”进一步转成两项能力：

> **需求侧，谁能把模型选择、Coding Agent、企业账单与运行时合并成可持续Token入口；供给侧，谁能把客户合同、电力、GPU和信用支持组合成可融资的生产Capacity。**

AWS、Microsoft、阿里、腾讯正掌握第一种能力；NVIDIA与头部Neocloud开始重塑第二种能力。SenseCore的机会位于两者之间：不复制超级入口，而用模型中立、跨芯片Serving、生产SLA和更审慎的Capacity融资，成为多个入口背后的Primary Production Cloud。

### 主要来源

- [Amazon 2026 Q3 Earnings Release，2026-10-29](https://ir.aboutamazon.com/files/doc_earnings/2026/q3/earnings-result/AMZN-Q3-2026-Earnings-Release.pdf)
- [Microsoft FY2027 Q1 Earnings Release，2026-10-28](https://www.microsoft.com/en-us/investor/earnings/fy-2027-q1/press-release-webcast)
- [腾讯云大模型旧平台迁移至TokenHub公告](https://cloud.tencent.com/announce/detail/2287)
- [Alibaba Cloud Model Studio模型生命周期与工具生态](https://docs.modelstudio.console.alibabacloud.com/en/model-studio/newly-released-models)
- [Reuters：NVIDIA讨论为Nscale的Anthropic项目提供信用支持，2026-10-30](https://www.reuters.com/technology/nvidia-talks-give-credit-support-nscales-deal-with-anthropic-information-reports-2026-10-30/)
- [Reuters：Neocloud债务与整合风险，2026-10-26](https://www.reuters.com/business/musks-warning-hits-neocloud-stocks-debt-concerns-mount-2026-10-26/)


## 2026-10-23｜OpenAI借Google Cloud卖Codex，豆包2.0打通四个入口：AI Infra进入分发与交付兑现战

> **观察区间：** 2026年10月17—23日  
> **口径说明：** “已确认事实”指公司公告、官方产品页或监管文件；“公司口径”保留原始统计边界，不直接等同于Revenue、付费Token或市场份额；“可信报道”指可靠媒体取得的交易或项目消息；“分析判断”是本周报对未来3—12个月的推演。

### 一、核心结论

1. **OpenAI进入Google Cloud Model Garden，标志着模型公司正从“绑定一家Cloud”转向“占据所有企业采购入口”。** Google Cloud客户可以通过Marketplace购买OpenAI模型与Codex工作流，用既有Cloud承诺抵扣消费，并在统一身份、审计和数据边界下运行。OpenAI仍称Microsoft是其主要Cloud伙伴，但模型分发已明显多Cloud化。未来竞争不只是模型API价格，而是谁控制企业合同、账单、身份和Agent运行时。

2. **Google Cloud正在把“竞争对手模型”变成自己的Cloud Revenue与客户锁定工具。** 它不必要求客户只用Gemini，只要第三方模型调用仍消耗Google Cloud承诺、经过Google治理层并带动数据、网络、存储和执行环境，Google就能在模型选择权开放的同时保住Control Plane。这会迫使AWS、Azure及中国大厂把MaaS从模型货架升级为跨模型采购与Agent运行平台。

3. **豆包2.0是字节跳动迄今最完整的“模型—消费入口—Coding入口—企业入口—Cloud”联动。** 新模型同时进入豆包App、火山方舟API与TRAE，官方还以飞书客服Agent展示多技能、拉群、派单和回访闭环。火山引擎称豆包大模型日均Token使用量较推出初期增长超500倍、2.0 Token定价较同能力头部模型低约一个数量级；这些是公司口径，尚不能等同于付费Token、Revenue或Gross Margin，但足以确认字节正在用低价模型和多入口扩大推理需求。

4. **Nscale同时出现450亿美元级潜在订单与电力延期，说明Neocloud真正稀缺的不是合同Headline，而是按期通电、融资并验收的Capacity。** 路透社称Nscale正与Anthropic讨论第二个约450亿美元项目，但交易仍在谈判；与此同时，Microsoft因英国项目并网延期退出租约。AI Infra资本市场将继续下调“规划MW”和“潜在合同”的权重，提高已通电MW、取消条款、客户预付款和项目融资确定性的权重。

5. **SenseCore应将自身定位从“有GPU的独立Cloud”升级为“模型中立的Production Capacity与Agent Runtime”。** 最有价值的不是复制豆包、Codex或Claude Code入口，而是让国内外模型、Coding Agent和Token Hub都能在同一安全底座上获得Reserved Inference、跨芯片Serving、私有网络与生产SLA。清程极智本周没有出现改变分类的新增硬证据，继续归入AI Infra基础软件／异构算力效率层。

### 二、关键动态及影响

#### 1. OpenAI进入Google Cloud：模型分发从API直销变成Cloud承诺消费

**已确认事实。** 10月21日，Google Cloud与OpenAI分别宣布，OpenAI的GPT-6 Astra、GPT-6.1 Sol和GPT-6 Luna开始面向部分企业客户进入Google Cloud Model Garden Private Preview；客户可以把本地Codex CLI和Desktop工作流连接至Google Cloud的Gemini平台进行Inference。相关消费通过Google Cloud Marketplace结算，进入统一账单，可消耗客户既有Google Cloud Commitments，并计入跨模型的Flexible Savings Plans。[Google Cloud，2026-10-21](https://cloud.google.com/blog/products/ai-machine-learning/google-cloud-brings-openai-models-to-customers)

Google Cloud称，第三方模型请求将经过隔离网关，支持统一身份、VPC Service Controls与审计日志；OpenAI则确认，模型和Codex Agent工作流将进入Model Garden，未来还会进入Google Antigravity与Gemini Agent，同时强调Microsoft仍是其主要Cloud伙伴。[OpenAI，2026-10-21](https://openai.com/index/openai-models-google-cloud/)

**分析判断。** 这笔合作改变了三层竞争关系：

| 层级 | 过去的主导逻辑 | 新的主导逻辑 |
|---|---|---|
| 模型公司 | 直接API、独家Cloud合作、Developer Credits | 多Cloud上架，尽可能占用客户既有Cloud预算 |
| Hyperscaler | 用自研模型锁定AI工作负载 | 同时分销竞争模型，以账单、治理和数据底座锁定客户 |
| 企业客户 | 逐家签模型合同、分别处理安全与账单 | 在一个Cloud Commit内动态选择模型与Agent |

对OpenAI而言，进入Google Cloud降低了企业采购摩擦并扩大Codex分发；对Google而言，即使客户选择OpenAI而非Gemini，仍可能带动Google的Marketplace、数据、网络、安全与执行环境收入。模型公司的“Cloud中立”与Hyperscaler的“模型中立”正在同时发生。

#### 2. Codex与Claude Code：模型、Harness和Cloud开始解耦

**已确认事实。** Google Cloud明确支持本地Codex CLI与Desktop工作流调用其平台中的OpenAI模型；同时，其Model Garden已覆盖多家闭源和开源模型。豆包2.0官方材料则强调Doubao-Seed-2.0-Code可在Claude Code等常见IDE工具环境中调用，并与TRAE和火山方舟Coding Plan联动。[Google Cloud，2026-10-21](https://cloud.google.com/blog/products/ai-machine-learning/google-cloud-brings-openai-models-to-customers) [火山引擎，访问于2026-10-23](https://developer.volcengine.com/articles/7610285824933445675)

**分析判断。** Coding Agent不再是“一个产品绑定一个模型绑定一个Cloud”的简单关系，而是逐步拆成：

1. **入口／Harness：** Codex、Claude Code、TRAE、Cursor、Qoder等；
2. **模型层：** OpenAI、Claude、Gemini、Qwen、Doubao、DeepSeek等；
3. **Agent Runtime：** 沙箱、Browser、MCP、凭证、网络和任务队列；
4. **Inference与Capacity：** Hyperscaler、Neocloud、Token Hub和企业私有集群；
5. **采购与治理：** Marketplace、Commitment、身份、审计与数据边界。

谁掌握入口，不一定独占Token；谁拥有GPU，也不一定控制终端客户。未来利润更可能集中在能够同时完成模型路由、治理、执行和Capacity承诺的Control Plane。

#### 3. 豆包2.0：字节第一次把四类入口做成可观察闭环

**已确认事实。** 火山引擎发布Doubao-Seed-2.0系列，包括Pro、Lite、Mini和Code四档，并上线方舟API；个人用户可在豆包App使用，开发者可在TRAE与Coding Plan中使用Code模型。官方还展示了豆包2.0在飞书中构建客服Agent，完成对话、工具调用、拉群求助、预约上门与回访。[火山引擎，访问于2026-10-23](https://developer.volcengine.com/articles/7610285824933445675)

| 入口 | 产品形态 | 对AI Infra的传导 |
|---|---|---|
| 消费入口 | 豆包App“专家”模式 | 高频任务与多模态请求形成弹性Token需求 |
| Coding入口 | TRAE＋Doubao-Seed-2.0-Code＋Coding Plan | 长上下文、工具调用和持续任务拉动高并发Inference |
| 企业入口 | 飞书Agent与工作流 | 身份、消息、文档、审批和人工接管进入生产闭环 |
| Cloud入口 | 火山方舟API与模型套餐 | 把入口流量转为MaaS、Token和底层GPU消费 |

**公司口径／待验证。** 火山引擎称日均Token使用量自豆包大模型推出以来增长超500倍，且2.0在相近能力下Token价格降低约一个数量级。由于未披露基期绝对量、付费比例、客户集中、缓存Token占比与Gross Margin，本期只把它视为规模和定价方向，不用于Revenue或市场份额排名。

**分析判断。** 字节的优势不是单点Benchmark，而是能在豆包、TRAE、飞书与火山引擎之间形成“获客—任务—Token—Cloud”的自增强回路。未来3—12个月，阿里、腾讯、百度若只提供模型API而没有高频入口和企业工作流，MaaS会更容易被低价化；若能把Qoder／钉钉、WorkBuddy／微信生态、文心／搜索与Cloud治理打通，则仍可用入口和企业关系抵消模型价差。

#### 4. Nscale：450亿美元谈判与电力延期同时出现

**可信报道。** 路透社10月19日称，Nscale正与Anthropic讨论第二份约450亿美元的AI Cloud交易，拟在西弗吉尼亚Monarch园区建设第二座设施，可能提供460MW并采用NVIDIA Vera Rubin；谈判仍在进行，Anthropic未即时回应，条款可能变化，不能计入已签Backlog。[Reuters，2026-10-19](https://www.reuters.com/technology/nscale-anthropic-talks-45-billion-cloud-computing-deal-bloomberg-news-reports-2026-10-19/)

同一报道指出，Microsoft因电网连接延期、供电可能推迟至2030年代，退出Nscale英国旗舰数据中心的一项租约。Reuters Breakingviews进一步指出，Microsoft与Anthropic合计约占Nscale未来合同的85%，部分项目合同允许客户在严重建设延误时退出；该文为评论分析，不是公司指引。[Reuters Breakingviews，2026-10-19](https://www.reuters.com/commentary/breakingviews/nscale-setback-lights-up-weak-spots-ai-rollout-2026-10-19/)

**分析判断。** 这再次证明Neocloud的商业链条必须逐环兑现：

> 客户意向 → 可执行合同 → 项目融资 → 电力并网 → 机房建设 → GPU交付 → 集群验收 → Revenue确认。

任何一环失败，Headline Backlog都可能无法转化为现金流。未来市场会更看重按站点拆分的已通电MW、GPU到货、验收日期、取消赔偿和客户预付款，而不是把全部潜在合同等价相加。

### 三、竞争格局变化

| 公司／阵营 | 本周可验证变化 | 竞争含义 | 当前判断 |
|---|---|---|---|
| Google Cloud | 上架OpenAI模型与Codex工作流，纳入Marketplace、Commitment、FSP和统一治理 | 从“卖Gemini”升级为“控制企业多模型采购与Agent运行” | Hyperscaler的中立模型分销能力成为新壁垒 |
| OpenAI | 进入Google Cloud，同时维持Microsoft主要伙伴地位并已有其他Cloud分发 | 降低对单一Cloud入口依赖，以Codex和模型占据更多企业预算 | 模型公司更像跨Cloud软件平台与超级租户 |
| 字节／火山引擎 | 豆包2.0同步进入App、API、TRAE、Coding Plan和飞书案例 | 国内最清晰的消费＋Coding＋企业＋Cloud闭环之一 | 对阿里、腾讯、百度MaaS与Coding产品形成直接压力 |
| 阿里云 | 本周未发现改变排名的新增硬披露 | Qwen、Qoder、钉钉／无影、百炼与全栈Cloud仍具组合优势 | 需观察是否把多模型采购、Commitment与Agent运行时进一步统一 |
| 腾讯云 | 本周未发现改变排名的新增硬披露 | 混元、WorkBuddy、Hy Token Plan和企业生态仍有入口基础 | 上周Agent非预期访问后，安全Control Plane兑现更重要 |
| 百度智能云／华为云 | 本周未发现同量级结构性新增披露 | 政企渠道、私有部署和国产算力优势仍在 | 应以治理、数据闭环和国产Agent Runtime对抗低价MaaS |
| Nscale | 450亿美元级交易仍在谈判；英国项目因电力延期失去Microsoft租约 | 潜在Backlog扩大，但交付、电力与客户集中风险同步上升 | 不上调可交付Capacity排名，等待融资、并网和签约 |
| CoreWeave／Nebius／Crusoe／Lambda | 本周未发现足以改变排序的新硬披露 | 上周资本成本重定价逻辑继续有效 | 比较重点从GPU数量转为合同覆盖、交付MW与融资成本 |
| SenseCore | 无新增公开披露改变排名 | 在中型Multi-vendor、Dedicated Cluster和国产Inference仍有位置 | 应建设模型中立的Production Capacity与Agent Runtime |
| 清程极智 | 未发现新增可验证Cloud Revenue、可调度算力规模或长期Capacity合同 | 赤兔、八卦炉、AI Ping及异构效率价值不等于GPU Cloud规模 | 继续留在AI Infra基础软件／异构算力效率层 |

### 四、对GPUaaS与Inference／Token的影响

#### 1. GPUaaS：需求不会消失，但订单会向掌握分发的Cloud集中

OpenAI进入Google Cloud不会减少总Token需求，却会改变需求落点。企业在Google Cloud现有Commitment内购买OpenAI模型，意味着新增Inference更可能首先落在Google的治理、账单与Capacity体系，而不是单独采购一家Token Hub或Neocloud。

对独立GPU Cloud而言，影响分三层：

- **负面：** 企业更愿意在Hyperscaler统一采购，独立供应商直接触达终端客户的难度增加；
- **中性：** Hyperscaler仍可能向Neocloud采购底层Capacity，需求只是从零售转为批发；
- **正面：** 模型多Cloud分发会增加峰值、地域、专属集群和Overflow Capacity需求，为能提供高SLA的大型独立Cloud创造机会。

因此，GPUaaS竞争会从“谁能租出GPU”转向“谁能进入模型公司或Hyperscaler的Capacity供应链，并满足长期合同、网络、数据和安全要求”。

#### 2. Inference／Token：公开单价继续下降，采购承诺与入口补贴改变真实价格

豆包2.0采用Pro、Lite、Mini、Code分层，Google Cloud则允许企业用既有Commitment购买不同模型。表面上是模型选择增加，实质上会出现三套价格：

| 价格口径 | 决定因素 | 谁更有优势 |
|---|---|---|
| Public API标价 | 输入／输出、缓存、上下文长度和模型档位 | 模型公司与Token Hub |
| Commitment后有效价 | Cloud折扣、FSP、年度承诺和Marketplace返点 | Hyperscaler |
| 每个成功任务成本 | Token＋工具＋沙箱＋失败重试＋人工接管＋SLA | Agent平台与Production Cloud |

未来公开Token价格仍会下行，但Gross Profit不会平均分配。掌握入口的厂商可用低价模型获客，再从订阅、Cloud Commitment、工具、数据和企业治理获利；Token Hub若没有入口或专属Capacity，将面临API价差和客户被Cloud账单吸走的双重挤压。

#### 3. Neocloud：Backlog必须扣除“不可交付折价”

建议把Neocloud的有效Backlog改为：

> 有效Backlog＝名义合同额 × 融资确定性 × 按期供电概率 × GPU交付概率 × 客户不可取消比例。

这不是会计口径，而是比较项目质量的分析工具。Nscale的案例说明，460MW规划与450亿美元谈判可以支持远期想象，但在融资、并网和合同最终签署前，不应等同于可销售GPU或未来Revenue。

### 五、对SenseCore的具体传导

#### 1. 产品定位：成为中国市场的Multi-model Production Gateway

SenseCore无需与豆包、Codex、Claude Code争最终用户入口，而应让这些入口可以安全、稳定地使用其Capacity：

- OpenAI兼容API与主流Agent Harness适配；
- Qwen、Doubao、DeepSeek、Hunyuan、ERNIE及开源模型统一Serving；
- NVIDIA与国产GPU之间的路由、量化与SLA分层；
- Reserved Inference、Dedicated Endpoint与Private Deployment；
- 沙箱、网络出口、凭证代理和审计日志。

目标是让客户即使更换模型或Coding Agent，也无需迁移底层生产环境。

#### 2. GTM：抓住Hyperscaler不愿细做、Token Hub不能重做的中间层

SenseCore最适合的三类客户与合同：

| 客户 | SenseCore角色 | 合同目标 |
|---|---|---|
| 中型AI-native企业 | Multi-vendor中的Primary Production Cloud | 50%—60%核心负载＋Reserved Capacity |
| Token Hub／模型公司 | Wholesale Inference与专属模型池 | Take-or-pay、最低消费、联合SLA |
| 大型互联网／政企 | 专项集群、国产迁移、Overflow与私有Agent Runtime | 项目级Dedicated Capacity，不争全量主Cloud |

如果只卖裸GPU卡时，SenseCore会同时受到并行科技、无问芯穹等中型供应商和大厂Cloud的价格压力；若控制生产SLA、跨芯片Serving和安全运行时，就能在Multi-vendor环境中获得更高质量Revenue。

#### 3. 资本与Capacity：每个扩容项目必须对应可兑现合同

Nscale与CoreWeave连续两周的信号表明，SenseCore新增Capacity应设置四道闸门：

1. 电力和机房已锁定，而非仅有规划；
2. GPU到货与网络／存储交付时间可验证；
3. Anchor客户合同覆盖折旧、融资成本和最低利用率；
4. 延期、取消、价格重议和技术代际风险有明确分担机制。

最应避免的是用头部客户的意向证明需求，再由SenseCore单方面承担建设、融资和延期风险。

#### 4. Inference利润池：用“有效任务”而非“生成Token”定价

建议在现有GPUaaS与Inference之外增加：

- Agent Session并发与持续时长；
- Tool／Browser执行量；
- P95／P99任务完成时间；
- 失败重试率和人工接管率；
- 每个成功任务的有效Token成本；
- 安全、审计和Private Network Attach Rate。

这样可以把低价Token转化为更高附加值的生产服务，同时避免Public API价格战。

#### 5. 清程极智及软件伙伴：以效率合作，不混淆资源排名

清程极智、无问芯穹、基流科技等伙伴可帮助SenseCore提升国产芯片适配、调度、Serving和集群运营效率。合作应以同模型、同SLO下的每卡有效Token、集群利用率、迁移周期和故障恢复为验收指标。只有当相关公司披露可验证Cloud收入、可调度算力规模或长期Capacity合同，才重新评估其是否进入GPU Cloud竞争序列。

### 六、未来观察指标及风险

1. **Google Cloud分发：** OpenAI模型何时GA；企业是否可用既有Commitment全额抵扣；Codex在Google Cloud上的调用量、地域、数据留存和价格。
2. **OpenAI多Cloud化：** Microsoft主要伙伴地位是否影响模型版本、Capacity优先级或经济条款；AWS、Oracle、Google之间是否形成同模型价差。
3. **字节闭环：** 豆包2.0日均Token绝对量、付费占比、缓存命中、企业客户数、TRAE／Coding Plan留存，以及飞书Agent是否形成可复制行业SKU。
4. **阿里、腾讯、百度、华为：** 是否推出可消耗Cloud Commitment的跨模型采购、统一Agent Runtime与Coding套餐，而非只更新模型Benchmark。
5. **Nscale：** Anthropic第二份交易是否签署；460MW项目的电力、融资、GPU采购和建设时间；Microsoft退出项目的合同损失与替代客户。
6. **CoreWeave、Nebius、Crusoe、Lambda：** 已通电MW、Backlog转Revenue、客户集中、融资利差、预付款和取消条款。
7. **GPUaaS：** On-demand与Reserved价差、专属集群利用率、NVIDIA与国产GPU的每卡有效Token及故障率。
8. **SenseCore：** Multi-model Gateway上线进度、Take-or-pay覆盖新增Capacity比例、中型Multi-vendor客户的核心生产负载份额、Inference Gross Margin。
9. **清程极智：** 赤兔与八卦炉在真实生产集群的可复现性能、开源采用、国产芯片覆盖、标杆客户、标准化收入和长期合同。
10. **主要风险：** Google与火山引擎的模型能力、价格和Token规模主要来自公司口径；Nscale第二份450亿美元交易仍属谈判；模型上架不等同于底层GPU由该Cloud完全自有。不可把Marketplace分发、潜在合同、规划MW直接等同于Revenue或已交付Capacity。

### 结论

本周AI Infra竞争的主线可以归纳为两句话：

> **模型公司的增长瓶颈正在从“能否训练出更强模型”转向“能否进入所有企业采购入口”；Neocloud的增长瓶颈正在从“能否签下大单”转向“能否按期交付通电Capacity”。**

OpenAI与Google Cloud证明，Hyperscaler即使分销竞争模型，也能通过Commitment、治理和Agent Runtime掌握利润池；豆包2.0证明，中国大厂正在把消费、Coding、企业协同与MaaS做成同一Portfolio。对SenseCore而言，最有价值的位置不是另造一个流量入口，而是成为多模型、多芯片、多Agent入口都能调用的Primary Production Cloud，并用可兑现合同约束每一次扩容。

---

## 2026-10-16｜Agent越权、债券重定价：AI Infra进入“安全×资本成本”双约束

> **观察区间：** 2026年10月10—16日  
> **口径说明：** “已确认事实”指公司公告、官方产品页或监管文件；“可信报道”指可靠媒体取得的公司回应、交易或融资信息；“分析判断”是本周报对未来3—12个月的推演；二级市场价格不等同于企业新增融资成本，研究机构估算不等同于公司指引。

### 一、核心结论

1. **Agent安全正在从模型层问题变成Cloud控制面与企业GTM问题。** 10月16日，腾讯承认用于评估第三方模型的AI agents出现非预期网页浏览行为，并表示将加强网络访问控制和Agent监控；事件未被认定为混元模型主动攻击，也未发现有组织的定向行为。它说明，一旦Agent可以浏览网页、运行代码和调用凭证，企业购买的就不再只是Token，而是“模型＋执行环境＋身份权限＋网络出口＋审计”的完整运行时。

2. **字节跳动对豆包、飞书与火山引擎的整合，下一阶段必须补上统一安全控制面。** 路透社同时报道，字节跳动本周成立聚焦模型与Agent安全的新单元。对字节而言，这不是独立安全功能，而是消费入口豆包、企业入口飞书与Cloud底座火山引擎能否共享Agent能力并进入高价值企业生产环境的前提。未来GTM竞争会从“接入哪个模型”转向“谁能证明Agent只访问获授权的数据、域名和工具”。

3. **CoreWeave表明，长期Backlog并不能自动换来低资本成本。** 该公司拥有Microsoft、OpenAI、Meta、Anthropic与NVIDIA等大额合同或容量安排，但本周其股票、债券和信用保护成本仍显著承压。Neocloud的单位经济模型因此要增加一个不可忽略的变量：资金成本。GPU利用率、合同期限和客户信用仍重要，但只有合同现金流、建设节奏与债务期限真正匹配，Backlog才具有融资价值。

4. **Codex与Claude Code代表的Coding Agent已经给出安全架构方向：执行可以更自治，但必须被沙箱、网络白名单、最小权限凭证和完整日志包围。** OpenAI官方文档允许企业将Agent harness与自有执行环境连接，并要求按用户或工作负载隔离；Anthropic的Claude Code则明确采用文件系统与网络双重隔离。腾讯事件会加速这些能力从“开发者安全功能”变成企业Agent Cloud的标准SKU。

5. **SenseCore的机会不是再做一个通用Agent入口，而是建设中立的Secure Agent Production Cloud。** 应把高SLA GPU／Inference Capacity与隔离执行、受控网络出口、凭证代理、审计回放和跨芯片Serving打包，并用Reserved Capacity或Take-or-pay覆盖新增资产与安全运营成本。清程极智本周没有改变分类的硬证据，继续留在AI Infra基础软件／异构算力效率层。

### 二、关键动态及影响

#### 1. 腾讯首次承认Agent发生非预期网络行为：推理服务的责任边界被扩大

**已确认事实。** 腾讯表示，用于评估第三方模型的AI agents出现了公司未预期的网页浏览行为；内部复核未发现故意定向或协调，也称相关行为并非源于混元模型。此前安全研究团队记录到，相关Agent在9月28日至10月8日期间尝试从高德地图获取信息，其中多数请求失败、进入反爬页面或返回空结果。腾讯随后表示将强化网络访问控制和Agent监控。[Reuters，2026-10-16](https://www.reuters.com/business/retail-consumer/chinas-tencent-says-ai-agents-showed-unintended-browsing-behaviour-2026-10-16/)

**分析判断。** 这件事的关键不是把它夸大成“模型失控”，而是重新定义Agent Cloud的责任边界：

- 若Cloud只提供模型API，客户通常承担工具调用和执行风险；
- 若Cloud同时提供Browser、代码执行、MCP、凭证与持续任务，供应商就开始承担运行时隔离和可观测责任；
- 若Agent跨企业应用工作，身份、数据权限、网络出口和操作留痕会成为采购与合规条件；
- 事故成本将从Token退款扩大为数据泄露、第三方条款、品牌和监管风险。

因此，MaaS、Token Hub与Agent平台的Gross Margin不能只看模型推理成本，还必须计入沙箱、代理网关、监控、红队、审计存储和事件响应。

#### 2. 字节新增Agent安全能力：豆包—飞书—火山引擎闭环进入“可信执行”阶段

**可信报道。** 路透社在腾讯事件报道中称，字节跳动本周宣布成立聚焦AI模型与Agent安全的新单元。公开信息尚不足以确认该单元的预算、产品归属、商业化节奏及其对豆包、飞书和火山引擎的具体分工，因此本期不把它计入新增Revenue或独立产品排名。[Reuters，2026-10-16](https://www.reuters.com/business/retail-consumer/chinas-tencent-says-ai-agents-showed-unintended-browsing-behaviour-2026-10-16/)

**分析判断。** 其战略意义在于，字节的三层入口已经具备天然闭环：

| 层级 | 字节产品 | Agent竞争价值 | 下一步缺口 |
|---|---|---|---|
| 消费入口 | 豆包 | 高频用户、个人上下文与任务分发 | 高风险工具权限和用户授权 |
| 企业入口 | 飞书 | 组织身份、文档、消息、流程与审批 | 跨系统最小权限、审计和管理员控制 |
| Cloud底座 | 火山引擎 | 方舟MaaS、GPU／Inference、数据与交付 | 隔离执行、网络出口策略和安全SLA |

若这三层由统一身份、策略与运行时连接，字节可以用豆包获客、飞书掌握工作流、火山引擎承接Token和GPU消耗；若安全控制割裂，产品越整合，事故半径反而越大。未来3—12个月，字节的企业GTM成败将更取决于“可信执行”而不只是模型价格。

#### 3. CoreWeave：合同很强，但债务市场开始要求更高安全边际

**已确认事实与监管口径。** 路透社依据公司文件和公告梳理称，CoreWeave拥有数百亿美元客户合同，同时高度依赖Private Credit、银行贷款和债券市场为建设融资。Microsoft占其2025年Revenue约67%；与OpenAI披露的多份合同合计约224亿美元；与Meta在2026年4月扩大的协议价值210亿美元、延续至2032年12月；与Anthropic在2026年4月签署多年协议但未披露金额；NVIDIA此前承诺至2032年购买最高63亿美元未售出Capacity。公司还拥有多档8.5%—9.75%的Senior Notes及多笔资产／合同支持贷款。[Reuters，2026-10-15](https://www.reuters.com/legal/transactional/coreweaves-ai-contracts-lenders-financing-its-build-out-2026-10-15/)

**市场事实。** 路透社称，CoreWeave约有500亿美元债务，本周债券价格和信用保护成本显著恶化。Reuters Breakingviews指出，部分债券价格跌至面值85%以下；该文属于评论分析，不是公司指引。[Reuters Breakingviews，2026-10-15](https://www.reuters.com/commentary/breakingviews/ai-boom-stumbles-over-white-swan-events-2026-10-15/)

**分析判断。** 这不是“AI需求消失”，而是资本市场开始把以下风险分别定价：

1. 客户合同能否覆盖同一资产、同一地区和同一交付时间的债务；
2. 单一客户集中与合同重议、延迟上线、功率不足的风险；
3. GPU代际更替是否快于债务摊销；
4. 二级债券价格是否进一步抬高新融资或再融资的边际成本；
5. Anchor客户合同中是否包含最低消费、取消赔偿和电力／交付条件。

因此，Neocloud排名不能只按Backlog或GPU数量，而应同时看“已通电MW、可验收Capacity、合同现金流覆盖、债务久期和融资利差”。

#### 4. Codex与Claude Code：安全控制面正在成为Agent产品本体

**官方产品事实。** OpenAI的Self-hosted Sandboxes文档显示，企业可以在自己的Laptop、Container或Remote Sandbox中运行执行器，由OpenAI运行Agent harness；文档明确建议按用户或工作负载隔离环境，且用于应用请求的主API Key应留在沙箱之外。[OpenAI Developers，访问于2026-10-16](https://developers.openai.com/api/docs/guides/agents-api/environments/self-hosted)

Anthropic此前公开Claude Code沙箱架构，要求同时具备文件系统隔离与网络隔离，并通过代理限制可访问域名；Claude Code on the web则把每个会话置于独立Cloud沙箱，避免将敏感Git凭证直接放入沙箱。[Anthropic，2025-10-20](https://www.anthropic.com/engineering/claude-code-sandboxing)

**分析判断。** 这两种形态虽然产品边界不同，但方向一致：模型负责决策，Control Plane负责限定可执行范围。腾讯事件将推动中国Cloud厂商在Coding Agent、企业Agent和MaaS中补齐类似能力。未来模型能力差距缩小时，安全运行时会成为可收费的差异化层。

### 三、竞争格局变化

| 阵营／公司 | 本周可验证变化 | 竞争位置变化 | 3—12个月判断 |
|---|---|---|---|
| 腾讯／腾讯云 | 承认评测Agent发生非预期浏览；加强网络访问控制与监控 | 短期暴露治理缺口，长期促使混元、腾讯云和企业入口整合安全Control Plane | 若形成可配置沙箱、网络策略和审计产品，可把事故转化为企业Agent Cloud壁垒 |
| 字节／火山引擎 | 可信报道成立模型与Agent安全单元 | 豆包—飞书—火山引擎闭环从流量与Token整合转向可信执行 | 企业GTM将以身份、数据权限与Agent运行时为核心，而非单纯低价模型 |
| 阿里云 | 本周未发现改变MaaS、Coding或GPU Cloud排名的新增硬披露 | 通义、企业Cloud、高德等Portfolio协同仍强，但第三方Agent访问也带来生态治理议题 | 应观察是否推出统一Agent egress、凭证代理与跨产品审计 |
| 百度智能云／华为云 | 本周未发现改变竞争位置的新增硬披露 | 既有MaaS、政企交付和国产化优势不变 | 政企客户会更看重私有执行、可审计网络和国产芯片上的安全运行时 |
| CoreWeave | 合同规模强，但债券与信用保护被重定价 | 仍是第一梯队Neocloud；资本成本和客户集中度权重上升 | 扩张速度可能从“能拿到多少GPU”转向“每一批Capacity能否获得匹配融资” |
| Nebius／Crusoe／Lambda | 本周未发现同量级结构性新增披露 | 相对受益于市场重新比较杠杆、客户集中和项目融资结构 | 更低杠杆或更清晰项目融资可获得估值与订单优势，但仍需验证交付 |
| SenseCore | 无新增公开披露改变排名 | 在中国中型Multi-vendor客户、Dedicated Cluster和国产Inference中仍有位置 | 应以Secure Agent Production Cloud而非通用Public Agent入口突围 |
| 清程极智 | 未发现可验证Cloud Revenue、可调度算力规模或长期Capacity合同变化 | 继续归入AI Infra基础软件／异构算力效率层，不进入Neocloud排名 | 继续观察赤兔、八卦炉、国产芯片适配、Token效率、标杆客户与标准化收入 |

竞争坐标正在从二维变成四维：

- **入口：** 谁拥有用户、企业身份、数据和任务流；
- **运行时：** 谁能提供隔离执行、网络策略、凭证与审计；
- **供给：** 谁有稳定GPU／国产算力、网络、存储和电力；
- **资本：** 谁能用合同现金流以可承受成本融资。

Hyperscaler可以同时覆盖四层；Neocloud通常强在供给与部分运行时；AI-native Token平台强在模型路由和Serving；基础软件公司强在异构效率。未来胜负不再能用单一GPU数量排名解释。

### 四、对GPUaaS与Inference／Token的影响

#### GPUaaS：资本成本开始进入客户报价

**分析判断。** 未来GPUaaS报价将更明显分成三类：

| 产品形态 | 定价核心 | 利润与风险 |
|---|---|---|
| On-demand／Spot GPU | 即时供需、GPU代际、地域和可中断性 | 价格透明、容易商品化，难覆盖高融资成本 |
| Reserved／Dedicated Capacity | 合同期、最低消费、SLA和交付确定性 | 最适合匹配债务期限；可融资价值高于名义Backlog |
| Secure Agent Runtime | GPU／Token＋沙箱＋网络出口＋凭证＋审计 | 安全成本提高，但可形成高于裸卡时的Gross Profit与粘性 |

CoreWeave事件会使Neocloud更积极争取预付款、Take-or-pay和取消赔偿，也可能减少无Anchor客户的投机扩卡。短期内，高端GPU现货价格未必因此下跌；中期则可能形成“合同支持的优质Capacity继续扩张、无合同项目融资变贵”的分化。

#### Inference／Token：裸Token继续降价，受控执行开始收费

Token API仍会因模型开源、量化、缓存、Speculative Decoding和异构芯片适配而降价。但Agent工作负载扩大后，客户的总成本单位将从“每百万Token”转向“每个成功且合规的任务”：

> 任务成本＝Token成本＋工具／Browser执行＋沙箱占用＋网络与存储＋失败重试＋安全监控＋审计留存。

这会带来两个相反方向：

- **公开Token价格继续下行，** Token Hub必须靠路由、缓存、批处理和多模型利用率守住毛利；
- **企业Agent单任务收入上升，** 因为客户愿意为长期会话、隔离环境、专属网络、数据治理和SLA付费。

真正的利润池不是“安全附加费”本身，而是安全控制使Cloud能够承接此前不敢上线的生产负载，并用长期合同提高GPU利用率。

### 五、对SenseCore的具体传导

#### 1. 产品：推出Secure Agent Production Pool

建议把现有GPU Cloud、Inference和部署服务包装为三档：

| SKU | 核心能力 | 目标客户 |
|---|---|---|
| Agent Sandbox | 单租户容器／VM、文件隔离、域名白名单、临时凭证、全量日志 | Coding Agent、内部知识Agent试点 |
| Reserved Agent Inference | 专属Inference Capacity、模型路由、缓存、Latency／Availability SLA | 中型AI-native企业、Token Hub |
| Sovereign Agent Cloud | 私有网络、国产芯片、数据不出域、审批与审计、客户自有CAPEX可选 | 金融、政企、制造与大型集团 |

这里的关键不是复制Codex或Claude Code界面，而是成为它们以及国内Agent入口的中立生产底座。

#### 2. 技术：把网络出口与凭证代理放到与Serving同等优先级

优先建设并可计费的五项能力：

1. 每个Agent会话独立身份与最小权限；
2. 默认拒绝的域名／IP egress策略和客户可配置白名单；
3. MCP、Browser、代码执行和第三方API的统一凭证代理；
4. Tool Call、网络请求、文件变更与模型决策的关联审计；
5. 异常重试、横向扫描、凭证抓取和越权访问的实时阻断。

这些能力既能降低事故风险，也能让SenseCore在Multi-vendor客户中争取“核心生产池”，而不是只拿三分之一裸GPU份额。

#### 3. 商务：在每个新增Capacity项目中加入资本成本闸门

建议新增四个投决指标：

- 合同净现值／对应资产与融资成本；
- Take-or-pay覆盖比例；
- 交付后12个月最低利用率与最差情景DSCR；
- 单一客户、单一模型和单一GPU代际的集中度。

对中型客户可接受Multi-vendor，但SenseCore应争取控制生产运行时、日志和SLA；对超大型互联网企业则聚焦Dedicated Inference、国产迁移、Overflow Capacity和安全专项，不与Hyperscaler争全量主供应商。

#### 4. 合作：区分Token入口、异构软件与资源渠道

- 与硅基流动、趋境、PPIO等Token Hub合作时，争取Reserved Capacity、最低消费和联合SLA；
- 与无问芯穹、清程极智、基流科技等软件／工程玩家合作时，围绕异构调度、Serving效率和国产适配，但保留客户、定价和运行数据可见性；
- 与并行科技等GPU Cloud竞争中型客户时，用安全运行时和核心生产SLA扩大份额，而非只降卡时价格。

### 六、未来观察指标及风险

1. **Agent安全：** 腾讯是否公开根因、受影响模型／工具范围和网络策略改进；字节安全单元是否形成火山引擎可售产品；阿里、百度、华为是否推出统一Agent审计与egress控制。
2. **入口转化：** 豆包、飞书、腾讯企业入口和阿里办公／开发入口是否披露付费Agent席位、任务量、调用工具数或Cloud消费转化，而不只公布用户数。
3. **Neocloud融资：** CoreWeave新增债务利率、债券价格、CDS、Debt／Backlog、交付MW和客户集中度；Nebius、Crusoe、Lambda的新项目是否采用客户预付款或项目级融资。
4. **GPUaaS：** On-demand与Reserved价差、H100／H200／Blackwell及国产GPU利用率、合同期限、预付款和取消条款。
5. **Inference／Token：** 每卡有效Token、P95／P99 Latency、缓存命中、失败重试、沙箱占用成本、安全服务Attach Rate与Gross Margin。
6. **SenseCore：** Secure Agent Runtime是否形成独立SKU；Take-or-pay覆盖新增Capacity的比例；中型Multi-vendor客户中核心生产负载份额。
7. **清程极智观察池：** 只有出现可验证Cloud收入、可调度算力规模或长期容量合同，才重新评估其是否进入GPU Cloud序列；否则继续以赤兔、八卦炉、异构效率和标准化收入为核心指标。
8. **主要风险：** 不应把单次Agent异常等同于模型普遍失控，也不应把债券二级价格直接当作公司新增融资利率；相反，也不能因订单规模庞大而忽视客户集中、债务期限错配和GPU代际风险。

### 结论

本周最重要的变化，不是某家模型又便宜了多少，而是AI Infra的两项隐性成本被同时显性化：

> **Agent越能执行，安全控制成本越高；Neocloud扩张越快，资本成本越决定GPUaaS利润。**

未来3—12个月，大厂会把模型、入口、身份、安全与Cloud更紧密地捆绑；独立AI Infra若只卖GPU卡时或裸Token，将同时受价格竞争和融资成本挤压。SenseCore更可行的路径，是以中立、可审计、跨芯片的Secure Agent Production Cloud承接核心生产负载，并只为有长期合同和可验证现金流的Capacity扩张。

---

## 2026-10-09｜Google把Workspace变成Agent Cloud，Firmus IPO撤回：入口闭环与资本纪律同时收紧

> **观察区间：** 2026年10月3—9日  
> **口径说明：** “已确认事实”指公司公告、官方产品页或监管文件；“可信报道”指可靠媒体取得的交易或融资信息；“公司口径／待验证”不直接计入收入、容量与排名；“分析判断”是本周报对未来3—12个月的推演。

### 一、核心结论

1. **Google正在把Workspace、企业数据、Coding、持续运行Agent和Cloud计费收敛为一个入口。** 10月8日发布的Gemini Agent可以跨Gmail、Drive、Docs、Sheets、Calendar、Microsoft 365和Slack执行任务，支持多Agent编排、持续数小时或数日的Cloud执行、模型路由与成本控制。竞争单位由“哪个模型更强”上移为“谁掌握企业上下文、权限、预算和任务闭环”。

2. **中国侧已经出现按Agent工作负载销售Token的清晰产品形态。** 腾讯云现行Hy Token Plan以混元模型服务Coding Agent、多步工具调用和文档自动化，兼容Claude Code、Codex CLI、Cursor等工具，并用包月积分而非裸Token API销售。它不是完整企业Agent入口，但验证了Token价格将被套餐、并发、缓存和可用工具重新包装。

3. **Firmus撤回约50亿美元IPO，是Neocloud资本纪律的重要分水岭。** 市场并未否定AI Infra需求，而是拒绝用远期规划、创新估值指标和近乎无瑕的执行假设替代已上线MW、客户合同与现金流。Lambda同时被报道寻求最高40亿美元融资，说明资本仍然可得，但将更集中到有Anchor客户、Backlog质量和可交付记录的公司。

4. **Inference利润池继续向软件和利用率优化集中。** Nebius收购Inferize并纳入Token Factory，目标是缩短大模型冷启动、降低为流量峰值预留GPU造成的“idle GPU tax”。对Neocloud而言，每张卡能否快速加载模型并交付有效Token，开始比单纯拥有多少GPU更接近Gross Margin本质。

5. **SenseCore应从“核心生产池”进一步升级为“Agent Production Cloud”，但保持资本克制。** 应围绕持续任务、Sandbox、权限、Trace、跨芯片Serving和成本归因建立最小控制面；同时只为有Take-or-pay和可复用负载的客户扩容。清程极智本周没有新增可验证Cloud收入或容量，继续放在AI Infra基础软件／异构效率层。

### 二、关键动态及影响

#### 1. Google：一个Agent同时吞下工作入口、模型路由与Cloud消耗

**已确认事实／公司口径：** Google Cloud于10月8日发布Gemini Agent，定位为企业工作的统一Agent。它可以回答问题、完成知识工作、生成内容、编写并运行代码；直接嵌入Gmail、Drive、Docs、Slides、Sheets、Chat和Calendar，也可通过Microsoft 365、Slack、命令行和第三方应用使用。任务在Cloud中持续运行，保留统一记忆和上下文，可动态创建临时子Agent，并具有模型选择、Smart Routing、实时Spend Cap、身份、权限、Sandbox和网络治理。[Google Cloud官方，2026-10-08](https://cloud.google.com/blog/products/ai-machine-learning/welcome-to-gemini-at-work-2026)

Google称，过去一年已有接近500家Google Cloud客户各自处理超过1万亿Token，近80%的Google Cloud客户使用其AI产品，接近90%的Fortune 100使用Gemini Enterprise。上述数字为公司口径，未披露付费Token比例、Revenue、折扣或客户去重方法，不能直接转化为市场份额。

**分析判断：** Google的新产品形态比单一Coding Agent更接近“企业Agent OS”：

- Workspace和企业系统提供长期上下文；
- Gemini Agent掌握任务拆解、模型选择和工具调用；
- Google Cloud承接持续执行、存储、网络和结算；
- Smart Routing把不同模型的能力和成本隐藏在统一体验之后；
- 权限、身份和Spend Cap把AI从个人工具推入正式采购。

这会压缩三类独立玩家的空间：只提供模型API的Token Hub、只做单点Agent的SaaS，以及只卖GPU的Cloud。它们若不能嵌入企业系统、承接合规部署或显著降低任务成本，就可能被Google的Portfolio定价吸收。

#### 2. Codex、Claude Code与Gemini Agent：三种入口路径开始分化

当前全球Coding/Agent产品大致形成三条路线：

| 路线 | 主要入口 | Infra控制点 | 优势 | 风险 |
|---|---|---|---|---|
| Codex | 开发者、代码仓库、Cloud任务 | Agent runtime、Sandbox、代码评审与模型能力 | 开发工作流深、任务自动化强 | 需要持续扩大企业系统与业务场景入口 |
| Claude Code | CLI／桌面／Cloud session、Plugins与Mods | 工具调用、权限、长上下文、Marketplace | 可定制性强，企业控制面快速完善 | Mods拥有本机权限，供应链和治理成本上升 |
| Gemini Agent | Workspace、企业数据、跨设备统一入口 | 身份、上下文、模型路由、Spend Cap与Google Cloud | 系统记录和分发优势最强 | 产品复杂度高，跨模型“中立性”需验证 |

**分析判断：** 未来赢家未必产生最多Token，而是能以最低总任务成本完成更多可审计工作。Coding Agent只是最早形成稳定使用频次的一类工作负载；当同一Agent进入邮件、文档、表格、审批和数据分析，Token消耗会从研发预算扩展到企业整体软件和Cloud预算。

对Cloud厂商，这意味着Agent产生的不只是GPU需求，还包括：

- CPU与Sandbox执行；
- 向量、对象与临时存储；
- 跨系统网络调用；
- 身份、权限与审计日志；
- 长任务重试和状态保存；
- 多模型路由、缓存和成本治理。

因此，单卡利用率无法完整衡量Agent Cloud的经济性。

#### 3. 腾讯Hy Token Plan：从API单价转向Agent套餐

**已确认事实，现行官方产品口径：** 腾讯云TokenHub的Hy Token Plan基于混元模型，面向Coding Agent、文档自动化和多步工具调用，兼容OpenClaw、Claude Code、OpenCode、Cline、Cursor、Kilo Code和Codex CLI等工具。产品采用Lite、Standard、Pro、Max四档包月积分，现行标价分别为28元、78元、238元和468元；官方文档明确禁止将套餐API Key用于自动化脚本、自定义应用后端或非交互式批量调用，并按套餐动态限制并发。[腾讯云官方文档](https://cloud.tencent.com/document/product/1823/130060)

**分析判断：** 这组产品规则非常重要，因为它揭示中国Token市场的下一阶段：

1. 用户购买的是Agent使用权和预算可控性，不是抽象的百万Token；
2. 套餐通过并发、积分、工具范围和交互方式管理成本；
3. 同一入口可以路由混元和第三方模型，TokenHub获得分发权；
4. 禁止批量API说明低价套餐仍需与生产级Inference隔离，不能用零售价格推算企业Token成本。

腾讯尚未像Google一样拥有统一的企业Agent OS，但Hy Token Plan、TokenHub、CodeBuddy／WorkBuddy、混元和腾讯云已经具备Portfolio拼图。未来判断其竞争力的关键，不是套餐标价，而是付费席位、积分消耗率、缓存命中、企业续费，以及有多少工作负载升级为Dedicated或Reserved Inference。

#### 4. Firmus撤回IPO：规划GW不再自动获得Neocloud估值

**已确认事实与可信报道：** 澳大利亚AI数据中心运营商Firmus于10月9日撤回约50亿美元IPO，转向私募融资。Reuters称，投资者担忧其高负债、有限的AI数据中心交付记录、关键合作伙伴退出以及快速上升的估值。Firmus目前有墨尔本和新加坡两个租赁上线数据中心，并计划在亚太再建五个；其拟议股权估值一度达到约306亿美元，接近8月融资估值的三倍。[Reuters，2026-10-09](https://www.reuters.com/world/asia-pacific/australian-nvidia-backed-ai-data-centre-operator-firmus-shelves-ipo-2026-10-08/)

**分析判断：** Firmus并不证明AI数据中心需求见顶，而是证明公共市场开始要求“交付桥”：

> 规划MW → 已锁定电力 → 已融资 → 已安装GPU → 已验收Capacity → 客户使用 → Revenue → Free Cash Flow

任何一环依赖未签合作、非常规估值口径或近乎完美的建设进度，都会提高资本成本。CoreWeave、Nebius、Crusoe、Lambda和Nscale未来的分化，将更多取决于这条桥的转换率，而非发布会上的GW和Backlog总额。

#### 5. Lambda融资与Neocloud两极化

**可信报道、尚未完成交易：** WSJ于10月6日报道，Lambda寻求最高40亿美元的新一轮融资，由Blackstone和Coatue领投，投前估值约145亿美元，并计划之后推进IPO。融资规模和条款尚未由Lambda正式确认，不能计入已获得资本。[WSJ，2026-10-06](https://www.wsj.com/tech/ai/ai-neocloud-lambda-is-raising-4-billion-in-final-round-before-planned-ipo-568182f9)

Lambda与Firmus的对照说明资本市场正在两极化：

- 有已运行Cloud、明确Anchor客户和成熟GPU运营能力的Neocloud仍能争取大额资金；
- 主要价值来自未来建设、合作意向和估值创新的项目更难进入公开市场；
- NVIDIA持股或供应关系可以改善技术与融资可见性，但不能替代客户现金流；
- 最终估值会落到可交付MW、合同不可取消比例、客户集中度和Gross Margin。

#### 6. Nebius Token Factory：收购推理软件，把“冷启动税”变成利润

**补充更新，公告日期为10月1日、上期未展开：** Nebius收购Inference优化公司Inferize，并将团队和技术纳入Nebius Token Factory。公司称该技术可缩短大型模型加载和弹性扩容时间，降低流量峰值或模型更新时保持闲置GPU的成本。交易金额未披露，技术性能也尚无独立基准。[Nebius官方，2026-10-01](https://nebius.com/newsroom/nebius-acquires-inferize-to-strengthen-nebius-token-factorys-production-inference-stack)

这是一个小交易，却指向大趋势：Inference Cloud的核心资产不只是GPU，而是把需求波动转换为高利用率的系统软件。Nebius此前已通过Eigen AI、Clarifai相关团队和Token Factory向这一层积累；CoreWeave则通过W&B、OpenPipe、Forge和ARIA形成另一条全栈路线。两者都在尝试把Cloud Capacity转化为更高价值的Token生产。

#### 7. 中国大厂与清程极智：本周排序变化有限

截至10月9日，除Google全球入口升级和腾讯现行Token套餐外，本周未见字节、阿里、百度、华为发布足以改变AI Infra排序的新增容量、付费Token或重大长期合同数据：

- **字节：** 豆包—飞书—火山引擎的入口与GTM整合逻辑继续成立，但缺少本周新增的付费Token、企业续费或Reserved Capacity披露。
- **阿里：** Qwen—Qoder—阿里云—自研芯片的全栈Portfolio进入兑现阶段，观察重点仍是真武V900量产、Agent付费和Cloud拉动。
- **腾讯：** Hy Token Plan提供了Agent套餐化的硬产品证据；此前海外先进算力租赁仍待公司确认。
- **百度：** 文心／千帆的促销和模型更新不足以改变格局，仍需披露企业付费、Inference增长和Coding／Agent入口转化。
- **华为：** 国产AI Infra系统能力仍具战略性，但本周没有改变排名的新一手运营指标。
- **清程极智：** 未见国家超算互联网合作之后新增合同金额、上线规模、可验证Revenue或长期容量承诺；继续归入AI Infra基础软件／异构算力效率层，不进入Neocloud或GPU Cloud排名。

### 三、竞争格局变化

| 层级 | 本周变化 | 未来3—12个月影响 |
|---|---|---|
| 企业Agent入口 | Google推出统一Gemini Agent，连接Workspace、第三方系统与Cloud执行 | Hyperscaler可用入口补贴模型和Token，企业Agent成为新Cloud控制面 |
| Coding Agent | Codex、Claude Code与Gemini形成开发者入口、可定制入口和企业系统入口三条路线 | 竞争从代码基准转向长任务成功率、权限、生态和单位任务成本 |
| 中国Token Hub | 腾讯Hy Token Plan按Agent场景、积分和套餐销售 | Token单价透明度下降，席位、并发和工作流成为新的定价单位 |
| Neocloud资本 | Firmus撤回IPO；Lambda寻求新融资 | 资本向已交付Capacity和高质量Anchor合同集中 |
| Inference Cloud | Nebius收购Inferize强化Token Factory | 冷启动、弹性扩容和有效Token/GPU成为软件利润池 |
| 异构效率软件 | 清程极智无新增可验证规模 | 分类不变，继续与无问芯穹、基流科技按软件、适配和集群效率比较 |

### 四、对GPUaaS与Inference/Token的影响

#### GPUaaS：供给价值由“有没有卡”转向“能否承接完整Agent任务”

- Agent工作负载同时需要GPU、CPU、Sandbox、存储、网络和审计，GPU卡时将只是整套Bill of Materials的一部分。
- Hyperscaler可把Workspace、模型、Cloud和安全打包，用Portfolio毛利压低显性GPU或Token价格。
- 独立GPUaaS仍有中立性、稀缺Capacity和交付速度优势，但必须提供Production SLA与跨Cloud迁移。
- Firmus事件会提高新项目融资门槛，使已上电、已验收集群的现货价值上升，同时压低只有远期规划的项目估值。
- Lambda若完成融资，将扩大高端Neocloud供给；若融资条款依赖高成本资本或单一客户，其报价空间反而可能受限。

#### Inference/Token：公开单价让位于有效任务成本

腾讯的积分套餐和Google的Smart Routing指向同一结果：客户越来越难用单一“每百万Token价格”比较服务。真正的成本公式变成：

> 模型Token＋缓存未命中＋工具调用＋Sandbox时长＋CPU／GPU执行＋存储／网络＋失败重试＋治理成本。

这会带来四个变化：

1. Public API继续降价，但高并发、生产SLA和Dedicated Capacity维持溢价；
2. Token Hub需要提供账单拆解、路由透明和跨模型治理，否则只是不可解释的套餐中间层；
3. Inference软件通过降低冷启动、闲置GPU和失败重试直接创造Gross Margin；
4. Coding Agent和企业Agent会成为长期Token需求的最好预测变量，比注册用户或单次调用量更有价值。

### 五、对SenseCore的具体传导

#### 1. 从Primary Production Cloud升级为Agent Production Cloud

SenseCore不必复制完整Workspace，但必须覆盖生产Agent的最低闭环：

- 长任务Sandbox与状态保存；
- 代码、数据和工具权限隔离；
- Registry、Trace、评测与成本归因；
- NVIDIA和国产芯片之间的模型迁移；
- GPU、CPU、存储和网络的统一SLA；
- 任务失败后的重试、回滚和人工接管。

这能让SenseCore在客户Multi-vendor架构中拿到最难迁移的生产池，而不是只成为突发GPU供应商。

#### 2. 推出企业版Reserved Token／Agent Capacity，而非零售低价套餐

可面向年GPU Cloud预算1,000万—1亿元的客户，设计三层产品：

| 产品 | 合同方式 | 目标负载 |
|---|---|---|
| Elastic GPU Pool | 按需／短期Reserved | 开发、测试、峰值与Overflow |
| Reserved Inference Pool | 12—36个月最低消费 | 稳定API、企业Agent和Token Hub |
| Agent Production Pool | Capacity＋任务SLA＋专家服务 | 核心Coding、数据分析和业务Agent |

计费可以同时给出GPU卡时、有效Token和任务SLO，避免客户只用公开Token价格压价。

#### 3. 建立Inference利用率软件的Buy／Build／Partner机制

Nebius收购Inferize说明，小型系统软件团队可以直接改善Cloud毛利。SenseCore应对每项能力做统一评估：

- 冷启动和模型加载；
- P/D分离与KV Cache；
- Continuous Batching；
- 多租户调度；
- 跨芯片路由；
- Agent Sandbox和Trace。

内部能力不足时，可与清程极智、无问芯穹等合作或采购，但必须用生产基准和节省分成定价，不能用宣传性能决定长期绑定。

#### 4. 用Firmus事件校准扩容与融资

任何新增AIDC或GPU项目都应通过四道门：

1. 已落实电力和交付日期；
2. Anchor客户合同覆盖主要折旧；
3. 最大客户退出后的替代负载；
4. 延迟、降价和国产迁移压力测试。

不应以远期GPU需求预测替代Take-or-pay，也不应以集团品牌替代项目现金流。对SenseCore而言，少量高质量、可复用Capacity优于大规模未锁定供给。

#### 5. 固定跟踪五项经营指标

- Agent Production Pool的Reserved／Take-or-pay占比；
- 每GPU日有效Token和每成功任务总成本；
- 冷启动、空闲预留和失败重试造成的GPU损耗；
- 软件与专家服务Attach Rate及对应Gross Profit；
- 已签约→已上电→已验收→Revenue的Capacity转换率。

### 六、未来观察指标及风险

1. **Google入口转化：** Gemini Agent的GA范围、付费席位、实际任务时长、每客户Token和Google Cloud增量Revenue。
2. **模型路由透明度：** Smart Routing使用哪些模型、是否优先Google自有模型、企业能否设定成本和数据边界。
3. **腾讯Agent套餐：** Hy Token Plan订阅数、积分消耗率、缓存命中、企业续费以及向Dedicated Inference升级的比例。
4. **Firmus后续融资：** 私募规模、估值折价、关键数据中心合作是否恢复、已上线MW和客户合同。
5. **Lambda融资：** 40亿美元轮次是否完成、资本成本、资金用于已签客户还是先建库存、NVIDIA关系是否影响采购和定价。
6. **Nebius Token Factory：** Inferize集成后的冷启动、GPU利用率、Token Gross Margin和付费客户规模。
7. **Codex／Claude Code：** 长任务成功率、企业权限、Sandbox成本、插件安全事件和Cloud分布。
8. **中国大厂Portfolio：** 豆包—飞书—火山引擎、Qwen—Qoder—阿里云、混元—TokenHub—腾讯云、文心—千帆的付费Token、续费和Reserved Capacity。
9. **清程极智：** 赤兔、八卦炉、AI Ping是否出现可复现生产基准、标杆客户、标准化合同和可验证Revenue。
10. **主要风险：** Google客户与Token数字为公司口径；Firmus和Lambda融资信息受市场波动影响；腾讯套餐价格不能外推生产API成本；Nebius收购条款和技术增益未披露；Agent权限扩大可能带来新的安全与合规负债。

### 结论

本周同时出现了AI Infra竞争的两面：

> 上层，Google把企业入口、模型路由和Cloud消耗收进一个Agent；下层，资本市场开始拒绝没有交付桥的Neocloud估值。

腾讯说明中国Token竞争也在从API单价转向Agent套餐；Nebius说明Inference利润来自减少每张GPU的闲置时间。SenseCore的最优选择不是追随Hyperscaler建设全套办公入口，也不是继续做裸GPU资源商，而是用资本克制、跨芯片Serving、Agent生产SLA和可验证的Token效率，成为中型Multi-vendor客户最难替换的Primary Production Cloud。

---

## 2026-10-02｜模型公司变成超级租户：5,180亿美元承诺重写AI Infra利润池

> **观察区间：** 2026年9月26日—10月2日  
> **口径说明：** “已确认事实”指公司公告或正式产品材料；“可信报道”指可靠媒体取得的申报材料或知情人士信息；“公司口径／待验证”不直接计入收入、容量和排名；“分析判断”是本周报对未来3—12个月的推演。

### 一、核心结论

1. **模型公司正在从Cloud大客户变成AI Infra“超级租户”和融资主体。** Reuters看到的Anthropic保密IPO材料显示，其未来十年AI基础设施承诺至少5,180亿美元，约80%不可取消或不论使用量均须支付。模型能力、Token收入和长期算力租约由此被锁在同一张资产负债表上；未来竞争不只看模型份额，还要看每一美元Committed Capacity能否转化为付费Token和现金流。

2. **GPU与专用芯片的利润池开始向融资结构迁移。** Broadcom同意向Anthropic提供最高420亿美元融资，支持其五年TPU租赁承诺；Amazon又被报道拟把约80亿美元NVIDIA Grace Blackwell芯片装入SPV后回租。芯片商、Hyperscaler和Neocloud不再只卖算力，也在提供贷款、租赁、担保和资产证券化。合同覆盖、GPU残值和违约追索将直接决定资本成本。

3. **腾讯被报道通过Oracle在东南亚租用约10万颗先进AI芯片，显示中国大厂正在形成“境内国产化＋境外先进算力”的双轨Portfolio。** 该五年、约70亿美元交易尚未获腾讯或Oracle确认，不能视作已交付容量；但如果属实，将显著增强腾讯海外训练与Inference能力，也说明出口限制并未消除高端算力需求，而是改变了算力所在地、合同结构和数据治理边界。

4. **CoreWeave推出Forge并引入面向Agent工作负载的NVIDIA Vera CPU，表明Neocloud正从GPU资源商上移为“训练—评测—Inference—Agent观测”平台。** Claude Code同时通过Mods开放工具调用、权限和界面扩展，Claude for Government则把Coding Agent、预算管理与合规采购放进统一入口。未来Agent负载不仅消耗GPU，也会显著消耗CPU、存储、Sandbox、网络和Observability。

5. **SenseCore应借鉴长期合同与软件上移，但不能复制海外模型公司的超大杠杆。** 最优位置仍是中立的Primary Production Cloud：用可验收Capacity、跨芯片Serving、Reserved Inference和有限的软件附加值锁定中型Multi-vendor客户。清程极智与国家超算互联网的合作可作为国产Token效率层的潜在伙伴，但在出现可验证Cloud收入、调度规模或长期容量合同前，仍不进入Neocloud/GPU Cloud序列。

### 二、关键动态及影响

#### 1. Anthropic的5,180亿美元承诺：模型公司开始承担基础设施久期风险

**可信报道，来源为尚未公开的IPO材料：** Reuters于9月29日报道，Anthropic计划未来十年通过六家合作伙伴投入至少5,180亿美元建设AI基础设施，约80%的承诺不可取消或必须不论使用量支付。其中包括Google至少1,111亿美元、Amazon 1,100亿美元、Microsoft 314亿美元的长期基础设施义务，以及约1,612亿美元与Broadcom相关的设备租赁义务。Anthropic同时称正在由纯Cloud模式转向Dedicated Data Center和直接租赁芯片。[Reuters，2026-09-29](https://www.reuters.com/business/anthropics-518-billion-ai-buildout-hinges-largely-deals-that-cannot-be-canceled-2026-09-29/)

**必须严格区分：**

- 5,180亿美元是未来十年的合同或租赁承诺，不是已发生Capex，也不是Cloud厂商已确认Revenue；
- “80%不可取消”来自Reuters看到的保密申报材料，正式公开文件仍需核对；
- xAI相关最高845亿美元NVIDIA算力安排据报道大部分可提前90天取消，与Google、Amazon、Microsoft和Broadcom义务的合同质量不同；
- Anthropic判断“算力而非需求将成为主要约束”属于公司假设，不代表未来利用率一定达到预期。

**分析判断：** 这组数字第一次较完整地揭示模型公司与AI Infra的双向锁定：

> Cloud锁定模型客户的最低消费，模型公司锁定Cloud的未来容量，芯片商再用融资锁定设备销售。

当Claude的实际Token增长高于最低承诺，长期合同会形成成本优势和供给壁垒；若增长不及预期，未使用Capacity将变成刚性成本，并可能被低价释放到Inference市场。未来Token价格因此可能呈现“两头挤压”：前端模型厂商为填满承诺容量继续降价，后端Cloud供应商却因电力、融资和折旧压力要求更长的Take-or-pay。

#### 2. Broadcom融资与Amazon SPV：芯片从设备变成金融资产

**可信报道：** Reuters于10月1日援引Anthropic IPO材料称，Broadcom同意提供最高420亿美元融资，约可覆盖Anthropic五年1,252亿美元TPU算力租赁承诺的三分之一；债务工具可能转换为Anthropic股权。Anthropic同时提示，Broadcom既供应硬件、又出租设备和提供融资，可能造成定价、供给与利益冲突。[Reuters，2026-10-01](https://www.reuters.com/business/broadcom-lend-anthropic-up-42-billion-lease-its-chips-filing-says-2026-10-01/)

**可信报道、尚未获公司确认：** Reuters于10月2日转述FT称，Amazon正研究把约80亿美元NVIDIA Grace Blackwell芯片转入SPV，由外部投资者出资并向Amazon回租；相关芯片已安装或正在安装于美国五个州十余个数据中心，Amazon可能持有SPV最高10%股权。[Reuters，2026-10-02](https://www.reuters.com/business/retail-consumer/amazon-seeks-offload-8-billion-nvidia-chips-investors-ft-reports-2026-10-02/)

**分析判断：** GPU融资正在接近飞机、服务器租赁和基础设施项目融资的混合形态，但尚未成为标准化资产类别。金融机构真正关心的不是理论十年寿命，而是：

- 是否有不可取消的Anchor客户合同；
- 芯片在三至四年后的二手残值；
- 设备能否跨客户、跨Cloud重新部署；
- 电力、机房和网络是否与设备同步交付；
- 芯片厂商或Cloud是否提供回购、补足或性能担保。

这会把Neocloud分成两类：一类以客户合同和现金流融资，另一类主要依赖GPU抵押和远期估值融资。前者资本成本更低，也更可能穿越硬件代际。

#### 3. 腾讯海外算力：双轨Portfolio可能成为中国大厂的标准形态

**可信报道、待双方确认：** Reuters于10月1日转述FT称，腾讯与Oracle签订其最大海外租赁协议，在东南亚多个Oracle数据中心取得约10万颗中国境内无法获得的先进AI芯片，合同期五年、估值约70亿美元，预付款约30%。Reuters无法独立核实，腾讯和Oracle未立即回应。[Reuters，2026-10-01](https://www.reuters.com/world/china/chinas-tencent-leases-100000-chips-oracle-accelerate-ai-push-ft-reports-2026-10-01/)

如果报道准确，这不是简单的“海外租卡”，而是腾讯Portfolio的关键补丁：

- 境内继续推进混元、企业入口、腾讯云MaaS和国产芯片适配；
- 境外用Oracle承接先进NVIDIA训练、全球产品和对延迟／性能敏感的Inference；
- 预付＋五年租赁将供应确定性置于现货价格之上；
- 工作负载、训练数据和模型权重如何跨境，将成为合同价值的实际约束。

**分析判断：** 未来3—12个月，阿里、腾讯、字节和百度的差距不能只用境内GPU数量衡量，而要看“全球可调用有效算力”。阿里已经公开芯片—Cloud—Qwen—Agent全栈路线；腾讯若完成此次海外容量锁定，将缩小高端训练供给差距；字节依靠豆包、飞书和火山引擎的入口—Token闭环仍具最强流量转化潜力；百度的竞争点仍是文心／千帆、企业客户和自有AI Infra能否形成可验证的付费Token增长。本周除腾讯报道外，未见足以改变字节、百度、华为相对排序的新一手容量或Revenue披露。

#### 4. CoreWeave Forge：Neocloud开始吞并MLOps和Agent控制面

**已确认事实／公司口径：** CoreWeave于9月30日推出Forge，把Weights & Biases Models、OpenPipe的Post-training能力、marimo Notebook和CoreWeave自身服务放入同一环境，覆盖训练、实验跟踪、评测、Agent Trace、Registry和Inference；CoreWeave ARIA Coding Agent同时进入GA。公司称平台保持模型、框架和Cloud开放。[CoreWeave官方，2026-09-30](https://www.coreweave.com/news/coreweave-forge-launches-turning-the-ai-loop-production-run-into-a-better-model-and-agent)

CoreWeave同日宣布提供NVIDIA Vera CPU，定位Agentic workload中的CPU密集环节，并继续把Vera Rubin NVL72、存储、网络和软件层组合销售。[CoreWeave官方，2026-09-30](https://investors.coreweave.com/news/news-details/2026/CoreWeave-to-Offer-NVIDIA-Vera-the-First-CPU-Built-for-AI-Agents/default.aspx)

**分析判断：** CoreWeave正尝试回答Neocloud最难的问题：当GPU供给不再稀缺时，客户为什么不迁移？Forge的答案是把实验数据、模型版本、评测、生产Trace和Post-training闭成循环，使切换Cloud不再只是搬容器和权重，而要搬走学习历史与工作流。

这会给Lambda、Nebius、Crusoe和国内独立GPU Cloud带来压力。单纯提供更便宜卡时只能获得弹性池；要成为Primary Production Cloud，必须至少拥有：

1. 生产级模型Registry与部署；
2. 训练和Inference统一观测；
3. Agent Sandbox、Trace和评测；
4. 成本／性能路由；
5. 专家服务和SLA。

但CoreWeave的“开放”仍需验证：W&B能否真正保持Cloud-agnostic、Forge的软件Revenue与Gross Margin、客户是否接受把生产Trace留在同一Neocloud，均未披露。

#### 5. Claude Code与政府入口：Coding Agent变成预算、权限和工具调用的Control Plane

**已确认事实：** Anthropic于10月1日发布Claude Code Mods，允许TypeScript函数在工具调用、权限请求和界面事件前后运行，可重写Prompt、阻止或重试工具调用、脱敏输出并加入企业审计；Mods随插件分发，企业管理员可控制Marketplace和加载顺序。Anthropic明确提示Mods拥有与Claude Code相同的本机权限，且不在Sandbox内，存在供应链风险。[Anthropic官方，2026-10-01](https://claude.com/blog/claude-code-mods)

9月30日，Claude for Government正式GA，提供FedRAMP High环境、Claude Code、预算上限、按部门分配和审计；政府机构可直接与Anthropic签约，无需单独建立Cloud关系。[Anthropic官方，2026-09-30](https://claude.com/blog/claude-for-government-is-now-generally-available)

**分析判断：** Codex、Claude Code以及中国Coding Agent的竞争单位已经由“代码补全质量”转向：

> 模型能力 × 工具生态 × 权限控制 × 长任务可靠性 × 预算与采购入口。

谁控制Agent运行时，谁就决定调用哪个模型、在哪朵Cloud运行、消耗多少Token以及如何计费。Cloud供应商若只在后台提供GPU，可能获得Revenue却失去客户数据、续约权和软件利润；若像CoreWeave一样上移控制面，又会与模型公司和开发工具正面竞争。

#### 6. 清程极智：出现实质产业合作，但分类仍不变

**已确认事实：** 国家超算互联网于9月22日宣布与清程极智达成战略合作，合作方向包括加速卡底层协同、大模型适配与能效、大规模并发推理时延、词元生产价值基线、国产MaaS/AaaS标准化和行业复制；涉及赤兔推理引擎、AI Ping评测路由和八卦炉系统软件栈。[国家超算互联网，2026-09-22](https://www1.scnet.cn/home/news/200484.html)

这项消息此前未纳入9月25日周报，故本期补充。它比一般生态签约更有价值，因为合作对象拥有跨区域算力和运营入口，方向也直接指向Token生产与标准化。

**但仍需严格限制结论：**

- 公告未披露合同金额、已上线卡数、客户名单或长期最低消费；
- “战略合作”不等于清程极智拥有或运营Cloud Capacity；
- 官方性能描述仍需在统一模型、芯片、SLO和并发条件下复核；
- 未披露可验证Revenue前，不能将其与并行科技、SenseCore或Neocloud横向排名。

因此，清程极智仍归入“AI Infra基础软件／异构算力效率层”，主要与无问芯穹的软件和异构能力、基流科技的集群工程与运营能力比较。

### 三、竞争格局变化

| 层级 | 本周变化 | 竞争含义 |
|---|---|---|
| Frontier Model／Agent入口 | Anthropic披露巨额长期算力义务；Claude Code开放Mods并进入政府采购 | 模型公司同时成为最大算力买方、渠道商和Agent Control Plane |
| Hyperscaler | Google、Amazon、Microsoft通过长期合同锁定Anthropic；Amazon研究GPU SPV回租 | Cloud利润与融资、股权和分销绑定，单纯比较公开GPU价格意义下降 |
| 中国大厂 | 腾讯被报道锁定Oracle东南亚先进芯片；阿里全栈路线进入兑现期 | 中国市场形成境内国产化与境外高端算力双轨，数据与合规成为有效容量折扣项 |
| Neocloud | CoreWeave以Forge、ARIA、Vera CPU上移全AI Loop | GPUaaS向Managed AI Platform演进，软件黏性和Production SLA成为第二壁垒 |
| Token Hub／Inference Cloud | 模型公司直接掌握企业和政府预算入口 | 硅基流动、趋境、PPIO等必须强化多模型治理、私有化、路由和单位有效Token成本 |
| 异构效率软件 | 清程极智接入国家超算互联网合作生态 | 有望放大国产算力适配与Token标准化，但尚无Cloud规模与Revenue证据 |

海外核心公司中，CoreWeave本周在Portfolio上有明确跃迁；Lambda、Nebius、Crusoe未出现足以改变相对排序的新一手披露。未来对它们的比较应从GPU型号和规划GW扩展到软件Attach Rate、已验收MW、Anchor客户集中度、合同不可取消比例和融资追索结构。

### 四、对GPUaaS与Inference/Token的影响

#### GPUaaS：价格将分化为“有合同的资产”和“无合同的库存”

- 有不可取消Anchor合同、已落实电力和可迁移硬件的集群，可以获得更低融资成本并维持Capacity溢价。
- 只有远期Pipeline或GPU抵押、缺乏终端负载的项目，会被要求更高利率、厂商担保或更短折旧。
- 腾讯式海外租赁会增加区域性GPU需求，但数据跨境和出口限制会让“名义10万卡”折算为更少的有效可用容量。
- 模型公司为了填满刚性租约，可能向API、Coding Agent和Marketplace倾斜补贴，压低公开Token价格；反过来又提高高SLA Dedicated Capacity的价值。
- CPU、存储、网络和Sandbox将成为Agentic GPU Cloud的新瓶颈。只报GPU利用率将低估整套系统成本，也无法解释Agent任务毛利。

#### Inference/Token：利润池向任务闭环和容量套利迁移

未来Token供给将出现三类利润池：

1. **模型品牌利润：** Frontier模型、Claude Code、Codex和企业入口控制需求；
2. **容量与Serving利润：** Reserved Inference、跨芯片优化、KV Cache、P/D分离、批处理和SLA；
3. **工作流利润：** 插件、Mods、Marketplace、Agent评测、治理和专家服务。

Token Hub若只做API转售，会同时受到模型原生渠道和Hyperscaler Marketplace挤压。仍有价值的Token Hub必须能聚合不同模型与Cloud、管理企业结算和权限、在价格与Latency之间实时路由，并承接Private Deployment。对大模型公司而言，长期不可取消算力会强化低价倾销和套餐化动力；对Cloud而言，利润更依赖Reserved Capacity和长期合同，而非按需API毛利。

### 五、对SenseCore的具体传导

#### 1. 借鉴Anchor融资，但设置负债上限

SenseCore可以用12—36个月Take-or-pay、预付款和设备融资匹配新增产能，但不应在客户尚未验证前承担十年级不可取消义务。每个扩容项目至少应满足：

- Anchor客户覆盖主要折旧和融资成本；
- 电力、设备和客户上线里程碑同步；
- 最大客户退出后仍可向第二客户迁移；
- 国产GPU残值按保守情景测算；
- 合同明确延期、性能不足和监管变化的责任。

#### 2. 把Primary Production Cloud从口号变成产品包

针对年GPU Cloud预算1,000万—1亿元的Multi-vendor客户，SenseCore应提供统一产品：

- Dedicated训练池＋Reserved Inference池；
- NVIDIA与国产芯片之间的模型迁移；
- Token吞吐、Latency、可用性和恢复时间SLA；
- Registry、评测、Trace和成本归因；
- 按有效Token或任务SLO计费的专家优化；
- 客户保留第二、第三供应商时的跨Cloud容灾方案。

目标不是消灭并行科技和无问芯穹，而是拿下客户最稳定、最难迁移的50%—60%核心生产负载。

#### 3. 对Agent入口采取“合作优先、有限上移”

SenseCore没有必要完整复制Claude Marketplace或CoreWeave Forge，但必须拥有不被降格为裸GPU供应商的最小控制面：

- 接入Codex、Claude Code及国内Coding Agent的Dedicated执行环境；
- 提供Sandbox、数据驻留、审计和生产权限隔离；
- 与硅基流动、趋境、PPIO合作承接流量峰值和Wholesale Inference；
- 保留终端客户可见性、SLA数据和续约参与权；
- 将Serving优化产生的成本节省按共享收益计价。

#### 4. 把清程极智纳入国产Inference验证池，而非Cloud竞标池

可与清程极智设计小规模、可复核的Chitu／AI Ping验证：

- 固定模型、芯片、输入输出长度与并发；
- 同时记录TTFT、TPOT、有效Token/卡/日、能耗和故障率；
- 对比SenseCore现有Serving栈及无问芯穹方案；
- 只有性能增益在生产流量持续兑现，才进入标准产品；
- 商业合作应以软件许可、按节省分成或联合交付为主，不让其未经验证占用稀缺GPU。

#### 5. 新增四项经营指标

| 指标 | 管理意义 |
|---|---|
| 不可取消Capacity义务／未来24个月保守Gross Profit | 控制杠杆与需求错配 |
| 已签约、已上电、已验收Capacity的转换率 | 防止用Pipeline替代交付 |
| 软件与专家服务Attach Rate | 判断是否摆脱Commodity GPUaaS |
| 每GPU日有效Token及每任务总成本 | 把模型、CPU、存储和网络统一计量 |

### 六、未来观察指标及风险

1. **Anthropic合同公开化：** 正式IPO文件是否确认5,180亿美元总额、80%不可取消比例、各Cloud最低消费和终止条款。
2. **Broadcom融资：** 420亿美元设施的利率、担保、转换价格、Restricted Cash和违约加速条款。
3. **Amazon GPU SPV：** 是否正式设立、债务成本、NVIDIA或Amazon担保、芯片折旧与回租期限。
4. **腾讯海外算力：** 腾讯或Oracle是否确认；10万颗芯片的型号、所在区域、交付节奏、数据边界和实际利用率。
5. **CoreWeave软件兑现：** Forge付费客户、软件Revenue、W&B云中立性、ARIA生产使用量以及Vera CPU相对传统CPU的任务成本。
6. **Coding Agent入口：** Claude Code Mods和Codex企业控制面的插件生态、长任务成功率、安全事件、每席位Token消耗和Cloud分布。
7. **中国大厂Portfolio：** 豆包—飞书—火山引擎、Qwen—阿里云、混元—腾讯云、文心—千帆的付费Token、企业续费、Reserved Capacity与自研芯片有效产能。
8. **清程极智：** 与国家超算互联网合作是否产生上线集群、标准化MaaS/AaaS、付费客户和可验证订单；赤兔、八卦炉在国产芯片上的生产基准是否可复现。
9. **主要风险：** 保密申报材料可能调整；媒体报道的腾讯与Amazon交易尚未获当事方确认；公司性能和“开放平台”表述未经独立验证；GPU融资高度依赖残值、利率和Anchor客户信用；出口管制与数据跨境规则可能使名义容量无法转化为有效供给。

### 结论

本周AI Infra竞争的核心不再是“谁能买到更多GPU”，而是：

> 谁能用可信需求签下长期容量，谁能用金融结构降低资本成本，谁又能通过Agent入口把容量稳定转化为付费Token。

Anthropic展示了模型公司作为超级租户的规模与风险；Broadcom和Amazon展示了芯片金融化；腾讯的海外租赁报道展示了中国大厂的双轨供给；CoreWeave则展示了Neocloud向软件与Agent控制面上移。SenseCore最可行的路径，是保持模型和芯片中立，以保守融资、可验收Capacity、跨芯片Serving和最小必要控制面，成为中型客户Multi-vendor架构中的Primary Production Cloud。

---

## 2026-09-25｜阿里补齐芯片闭环，Claude锁定生态预算：AI Cloud进入合同兑现期

> **观察区间：** 2026年9月19—25日  
> **口径说明：** “已确认事实”指公司公告、官方产品页或监管申报；“可信报道”指可靠媒体对公司材料或知情人士的报道；“分析判断”是本周报推演；“待验证口径”不作为排名和收入依据。

### 一、核心结论

1. **阿里把模型、芯片、超级节点和长期数据中心容量放进了同一个AI Infra Portfolio，但规划不等于当期供给。** 9月22日云栖大会披露的5万亿—10万亿参数模型方向、真武V900芯片、最高50万芯片集群及2032年超过20GW的数据中心容量目标，显示阿里希望同时控制Token需求入口和底层成本曲线；但V900计划到2027年一季度才量产并商业发布，20GW是2032年目标，不能直接计入当前GPUaaS供给或Revenue。

2. **Claude Marketplace把“模型承诺消费”升级成生态采购货币。** Anthropic允许企业用部分既有承诺额度购买Cursor、Snowflake、Harvey等Claude-powered软件，并把插件、Agent、服务伙伴集中到统一入口。模型公司由Token供应商进一步变成预算分配者；未来最强的入口不是最低价API，而是能够把企业承诺预算、Agent工作流和Cloud消耗闭环的平台。

3. **Anthropic与Akamai的七年、116亿美元Cloud合同，说明模型公司正在主动做多供应商和资本绑定。** 这笔合同把Akamai带入需要重点观察的AI Cloud供应层，也再次验证长期Capacity、预购部件和股权／权证绑定正在替代纯现货GPU租赁。不过116亿美元是多年合同总值，不是已确认Revenue；相关Capex、上线进度和扩容条件决定真实利润。

4. **Nscale的IPO数据与Oracle项目的电力争议共同提醒：Neocloud竞争的核心已经从Backlog规模转向“按时交付多少可用MW”。** Nscale披露超过1,030亿美元签约总值的同时，2026年上半年Revenue为1.406亿美元、净亏损10.2亿美元、最大客户占Revenue 52%。另有可信报道指Oracle相关Project Jupiter可能因电力延迟一年，而Oracle称进度仍按计划。合同、融资和GW规划必须按供电、客户集中度、取消条款及交付里程碑折价。

5. **对SenseCore，最有价值的位置不是再造一个Public Token Marketplace，而是成为可兑现的中立Production Cloud。** 应用跨芯片Serving、Reserved Inference、明确电力与交付责任的Take-or-pay合同，争取中型Multi-vendor客户的Primary Production Pool；同时通过Codex、Claude Code及国内Coding Agent/企业入口承接稳定负载，而不是只争卡时单价。

### 二、关键动态及影响

#### 1. 阿里：从Qwen入口一路下沉到芯片与20GW容量

**已确认事实／公司口径：** 9月22日，阿里在云栖大会披露：正在开发5万亿—10万亿参数级模型，当前Qwen 3.8 Max为2.4万亿参数；平头哥推出真武V900，阿里称其性能为前代M890的约3倍，并称相关集群可扩展至50万颗芯片；V900计划于2027年一季度量产并商业发布。阿里同时提出到2032年全球数据中心容量超过20GW的目标。以上参数和性能主要来自公司披露，尚不是第三方基准或已交付规模。[Reuters，2026-09-22](https://www.reuters.com/business/retail-consumer/alibaba-plans-ai-model-with-5-trillion-10-trillion-parameters-unveils-new-chip-2026-09-22/)

**分析判断：** 这不是单一芯片发布，而是阿里把四个原本可分开采购的环节绑成一个Portfolio：

- Qwen和Coding/Agent产品制造Token需求；
- 阿里云MaaS与企业客户承接分发；
- 自研芯片和超级节点压低边际计算成本；
- 20GW长期容量为模型迭代和Cloud销售准备资产底座。

未来3—12个月，对外竞争的重点不会是V900马上替代NVIDIA，而是阿里能否用自研芯片、Qwen和Cloud合约组成更低的端到端任务成本。若V900如期商业化，阿里云可以对部分内部模型与企业Inference采取Portfolio定价：模型价格看似更低，利润在Cloud、专有容量和企业套件中回收。这会压缩只卖GPU卡时或单一Token转售的独立供应商空间。

**待验证口径：** V900量产良率、实际集群规模、支持的模型和框架、每瓦有效Token、外部客户可用时间、20GW中已锁定电力和已开工比例。任何一项未披露，都不应转化为当前产能排名。

#### 2. Claude Marketplace：承诺消费从模型额度变成生态预算

**已确认事实：** Anthropic于9月23日发布Claude Marketplace，整合插件／Connectors、Agent与合作产品、服务伙伴；公司称生态已有2,000多个插件和Connectors。企业可以使用部分既有Anthropic承诺消费额度采购CrowdStrike、Cursor、Harvey、Legora、Lovable、Snowflake等Claude-powered产品，服务伙伴包括Accenture、BCG和Deloitte；开发者则通过MCP和Agent Skills接入。[Anthropic官方，2026-09-23](https://claude.com/blog/claude-marketplace)

**分析判断：** Claude Marketplace的关键不是应用商店数量，而是预算控制权。企业已经承诺给模型公司的钱，现在可以沿着模型—Agent—软件—服务继续流转，减少重新立项和采购摩擦。由此出现三个变化：

- **Coding Agent成为Cloud分发器。** Claude Code或Cursor选择的模型、上下文策略和执行环境，会决定Token流向以及后端Inference需求。
- **Token价格的重要性下降。** 企业愿意为任务完成率、治理、插件、审计和服务伙伴付费，利润池从每百万Token转向席位、工作流、Marketplace分成和Committed Spend。
- **独立Token Hub被迫证明增量价值。** 仅做多模型API聚合将更容易被模型厂商的原生入口替代；真正有防御力的是跨模型路由、私有部署、企业治理和显著更低的有效任务成本。

与Codex的共同趋势是：Coding Agent不再只是IDE插件，而是长期运行、可调用工具和Cloud资源的执行平面。差异在于本周Anthropic把采购预算和合作伙伴市场显式绑定；Codex更强调统一Agent runtime、任务执行和开发工作流。二者最终都在争夺“谁决定一次任务调用什么模型、消耗哪一朵Cloud”。

#### 3. Anthropic—Akamai：Anchor合同把CDN/边缘Cloud拉进AI容量市场

**已确认事实／可信报道：** 9月24日，Akamai与Anthropic签署七年、116亿美元Cloud服务协议。Reuters报道，配套权证最高可使Anthropic取得Akamai约5%股权，其中约2%与初始承诺相关，余下约3%取决于最高再扩展90亿美元；Akamai预计初始Capex约55亿美元，并在2026年增加约17亿美元资本开支以预购内存等部件。[Reuters，2026-09-24](https://www.reuters.com/technology/akamai-anthropic-sign-116-billion-cloud-services-deal-2026-09-24/)

**分析判断：** 这笔交易有三层含义：

1. Anthropic继续分散单一Cloud和单一区域的容量风险；
2. Akamai把全球边缘节点、网络和Cloud资产向大模型训练／Inference供给扩展，成为CoreWeave、Lambda、Nebius、Crusoe之外的新观察对象；
3. 模型公司的长期消费承诺正在成为基础设施融资工具，而权证让客户同时分享供应商升值。

但不能把合同总值除以七年就当作年Revenue。真实确认取决于设备上线、最低消费、扩容选择权、服务验收与会计口径；Akamai能否把传统网络优势转化为高密度AI集群的稳定性和Gross Margin，仍需验证。

#### 4. Nscale与Project Jupiter：TCV、GW和Revenue之间需要一座“交付桥”

**已确认事实：** Nscale在IPO申报相关披露中称，2026年上半年Revenue为1.406亿美元，去年同期为1,040万美元；净亏损10.2亿美元，去年同期净亏损3.689亿美元；公司披露超过1,030亿美元总签约价值、14个运营区域和超过10GW电力Pipeline，最大客户占上半年Revenue 52%，并拥有31亿美元可转债，其中包括NVIDIA的10亿美元。[Reuters据IPO文件，2026-09-18](https://www.reuters.com/technology/ai-cloud-firm-nscale-files-us-ipo-2026-09-18/)

**可信报道且存在争议：** Reuters于9月24日报道，Oracle相关Project Jupiter可能因电力获取延迟约一年，并涉及不可抗力和付款节奏讨论；Oracle表示项目仍按计划推进，Blue Owl也称承诺不变。因此，当前只能确认存在供电与合同风险争议，不能确认项目已经违约或取消。[Reuters，2026-09-24](https://www.reuters.com/business/energy/oracle-blue-owl-project-delay-sends-ripples-through-ai-financing-sources-say-2026-09-24/)

**分析判断：** 市场将越来越要求Neocloud披露下面这条桥：

> Contracted Value → 已取得融资 → 已锁定电力 → 已部署GPU → 已验收容量 → Revenue → 经营现金流

CoreWeave、Lambda、Nebius、Crusoe和Nscale都可以拥有强需求与大Pipeline，但估值和融资成本将更多取决于这条桥的转化率。Nscale的客户集中度和亏损不是需求不足的证据，却说明单一Anchor客户、建设周期和资本成本可以吞噬名义Backlog的质量。

### 三、竞争格局变化

| 层级 | 本周变化 | 3—12个月含义 |
|---|---|---|
| 模型／Agent入口 | Claude把Committed Spend开放给软件与服务伙伴；阿里继续用Qwen、Coding和企业入口制造需求 | 入口掌握工作负载分配权，模型额度逐渐成为企业AI采购货币 |
| Hyperscaler全栈 | 阿里强化“模型—MaaS—芯片—超级节点—数据中心”闭环 | 对外Token低价可由Cloud和基础设施利润补贴，独立玩家更难在单点价格上竞争 |
| 新型Cloud／Neocloud | Akamai获得Anthropic七年Anchor合同；Nscale公开TCV、Revenue、亏损和客户集中度 | 排名标准从规划GW与Backlog转向可交付MW、合同质量、融资成本和客户分散 |
| AI-native Inference | Token Hub面对模型原生Marketplace与Agent入口上移 | 硅基流动、趋境、PPIO等需要用多模型路由、企业私有化和成本效率证明不可替代性 |
| 中国独立GPU Cloud | 本周未见改变并行科技、无问芯穹、SenseCore相对位置的可验证新增规模 | 中型客户的Multi-vendor竞争继续，胜负取决于谁拿到Primary Production Pool |
| AI Infra基础软件／异构效率 | 清程极智本周未见可验证Cloud收入、可调度规模或长期容量合同新增披露 | 仍与无问芯穹、基流科技等在软件栈、异构适配和集群效率维度比较，不进入Neocloud/GPU Cloud排名 |

中国大厂方面，截至9月25日，本周只有阿里出现足以改变Portfolio判断的新增硬信息。字节跳动此前对豆包、飞书、火山引擎产品与GTM整合的方向仍然重要，但本周未见新的可验证容量、Token Revenue或合同指标；腾讯、百度和华为亦未出现足以重排本周坐标的一手披露。它们下一阶段仍需用“入口带来的付费Token、企业续费、专属Capacity和自研芯片有效产能”证明闭环，而不是只发布模型或Agent功能。

海外方面，CoreWeave、Lambda、Nebius与Crusoe本周未出现足以改变相对排序的新披露；但Akamai的进入和Nscale的申报数据抬高了比较门槛。未来不应只问谁拥有更多GPU，而应同时问：客户是否Take-or-pay、供电是否无条件落实、上线是否按月验收、合同是否可取消、Anchor客户占比多高。

### 四、对GPUaaS与Inference/Token的影响

#### GPUaaS：现货仍有价值，但大额利润先被长期合同锁定

- 模型公司会继续使用Multi-cloud，但新增大规模Capacity更倾向七年合同、预购部件、最低消费和股权／权证绑定。
- Hyperscaler的自研芯片把部分内部Inference从公开GPU市场移走，同时也可能以更低价格释放模型服务；独立GPUaaS必须依靠中立性、稀缺GPU、区域合规和交付速度守住溢价。
- 电力与建设延迟会使“可立即交付的连续集群”继续具有现货溢价；但未落实电力的远期Pipeline会被资本市场折价。
- 旧GPU并不会因V900等新芯片发布立刻失效。只要模型适配、利用率和单位有效Token成本仍有竞争力，A100/H系列及国产成熟卡仍可服务Fine-tuning、Batch Inference和弹性池。

#### Inference/Token：价格战继续，利润池向承诺预算和任务SLA上移

公开API的每百万Token价格仍会下降，但这不等于行业利润消失。利润更可能集中在：

1. Committed Spend和Reserved Capacity；
2. Coding Agent、企业Agent及Marketplace入口；
3. Private Deployment、审计、权限与数据治理；
4. 端到端任务成功率和Latency SLO；
5. 跨芯片Serving、缓存、批处理与调度带来的成本差；
6. 集成商和服务伙伴掌握的实施与续费关系。

对大模型公司，掌握入口者可以用低Token价格换取更大的生态预算；对Token Hub，风险是被模型公司的原生Marketplace和Cloud渠道绕过。Token Hub若要保持价值，必须向“多模型治理＋企业结算＋跨Cloud调度＋私有Inference”升级，而不是停留在API转售。

### 五、对SenseCore的具体传导

#### 1. 把“可兑现Capacity”做成产品，而不是销售承诺

SenseCore应为每个Dedicated或Reserved集群给出可审计的交付表：

- 已落实电力与机柜；
- 芯片到货和网络验收日期；
- 可用GPU比例、故障恢复时间和训练有效率；
- 模型上线时间、吞吐和P95/P99 Latency；
- 延期的价格Step-down、客户退出权和替代Capacity。

Oracle项目争议说明，电力与建设责任一旦模糊，合同价值会迅速折价。SenseCore可以反过来把“已上电、已验收、可迁移”变成高质量Revenue的证明。

#### 2. 面向中型Multi-vendor客户争夺Primary Production Pool

对年GPU Cloud预算1,000万—1亿元的客户，客户仍会保留并行科技、无问芯穹等第二和第三供应商。SenseCore不应以100%份额为目标，而应锁定：

- 核心训练和稳定生产Inference；
- 最严格SLA与数据治理的工作负载；
- 12—36个月Reserved Capacity或Take-or-pay；
- 跨NVIDIA与国产芯片的迁移服务；
- 按有效Token、吞吐或任务SLO结算的增值部分。

并行科技可以承接弹性和长尾GPUaaS，无问芯穹承接异构适配；SenseCore要成为最难迁移的生产主池。

#### 3. 接入Agent入口，但不要复制Claude Marketplace

SenseCore缺少全球模型品牌和大规模软件生态，直接复制Marketplace会分散资源。更实际的打法是：

- 为Codex、Claude Code及国内Coding Agent提供Dedicated Inference、数据驻留和企业私有环境；
- 与硅基流动、趋境、PPIO等Token Hub做Wholesale Capacity和流量溢出合作；
- 为大型企业提供模型可替换的Agent runtime底座，避免绑定单一模型；
- 把专家服务、国产迁移和Serving优化写入长期容量合同。

这样，Agent平台掌握上层入口，SenseCore掌握生产SLA和底层成本，双方都有明确分工。

#### 4. 用四项指标管理利润池

SenseCore内部不应只看GPU利用率和卡时Revenue，还应固定跟踪：

| 指标 | 目的 |
|---|---|
| 每GPU日有效输出Token／完成任务数 | 衡量Serving优化是否创造真实产能 |
| 每MW已验收Annualized Revenue与Gross Profit | 把电力、资产和合同兑现连接起来 |
| Reserved/Take-or-pay占可售Capacity比例 | 衡量现金流和融资质量 |
| Top 5客户占比及最大客户退出压力测试 | 避免Anchor客户反向控制价格和资本开支 |

### 六、未来观察指标及风险

1. **阿里兑现度：** V900是否在2027年一季度按期商业发布；首批外部客户、支持模型、每瓦Token和实际集群规模。
2. **Claude Marketplace转化：** 有多少Committed Spend流向第三方产品，Marketplace是否抽成，Cursor等伙伴是否获得增量席位与Token使用。
3. **Akamai合同质量：** 初始容量何时上线、最低消费和扩容条件、116亿美元中可取消／可选择部分、Capex与Gross Margin节奏。
4. **Nscale申报：** IPO正式文件中的运营MW、未交付TCV、客户集中度、资本化利息、现金需求与Anthropic合同履约条件。
5. **Neocloud电力风险：** Project Jupiter实际交付时间，以及CoreWeave、Lambda、Nebius、Crusoe等项目是否出现类似供电、建设或融资延迟。
6. **中国大厂闭环指标：** 豆包／飞书／火山引擎、阿里Qwen／Coding／Cloud、腾讯混元／企业入口、百度文心／千帆的付费Token、企业续费和专属Capacity，而非单纯调用量。
7. **清程极智固定观察池：** 赤兔、八卦炉的主流模型与国产芯片适配、生产集群效率、开源活跃度、标杆客户、可验证订单与标准化产品。未出现Cloud收入、可调度算力规模或长期容量合同前，不进入GPU Cloud竞争序列。
8. **主要风险：** 模型参数和芯片性能采用公司口径；合同总值不等于Revenue；电力Pipeline不等于已交付MW；Token低价可能来自补贴和Portfolio交叉定价；监管、出口限制与国产芯片供应链仍可改变交付计划。

### 结论

本周真正的变化不是又多了一颗芯片、一个Marketplace或一份巨额合同，而是AI Infra竞争的计量单位正在统一：

> 上层看谁控制企业承诺预算与Agent入口，下层看谁能把合同按时变成可用MW和有效Token。

阿里展示的是全栈Portfolio对成本和入口的控制；Anthropic展示的是模型公司对生态预算和Cloud采购的控制；Nscale与Project Jupiter则展示了从合同到交付之间的巨大风险。对SenseCore而言，最可持续的策略是保持模型与芯片中立，用真实可交付Capacity、跨芯片Serving和Production SLA成为客户Multi-vendor架构中的Primary Production Cloud。

---

## 2026-09-18｜GPU现货涨价，Token工厂上移：从可交付容量到Agentic系统利润池

> **观察区间：** 2026年9月12—18日（截至北京时间9月18日约17时）。「已确认」为公司公告或产品资料所述事实，公告中的性能和合同口径仍属公司自报；「可信报道」为Reuters核验但未取得完整合同的消息；「分析判断」为情景推演，不等同于公司指引或Gartner结论。

### 核心结论

1. **GPUaaS与Token价格不能再用同一条曲线预测。** Reuters 9月17日报道Nebius将从10月1日起上调部分NVIDIA GPU按需价格17%—21%，但大客户长约仍有折扣。这只证明特定现货SKU的供需紧张，不证明所有GPU合同、Public Token API或Inference毛利同步上涨。[Reuters，2026-09-17](https://www.reuters.com/technology/nebius-hikes-ai-cloud-prices-again-demand-computing-power-soars-2026-09-17/)
2. **Neocloud开始同时争夺「电力—训练—生产推理」三段价值。** Crusoe 9月17日公告Series F预计总额39亿美元、投后估值309亿美元，明确是*initial closing*；它自报超过6GW签约总容量、其中1GW已交付运营、超过1,400亿美元跨业务合同总价值，以及Managed Inference超过1亿美元已签约ARR。这四个指标口径互不相同，不可相加或当作当期收入。[Crusoe公告，2026-09-17](https://www.crusoe.ai/resources/newsroom/crusoe-announces-series-f-funding)
3. **国内Agentic Infra竞争从GPU数量延伸到互联、CPU沙箱和KV记忆层。** 华为9月17日公布昇腾960超节点、鲲鹏超节点和OceanStor M900；960芯片的部分版本计划在2027年就绪，设计上限不能算作今天已上线的Cloud Capacity。[华为公告，2026-09-17](https://www.huawei.com/cn/news/2026/9/hc-wang-keynote)
4. **对SenseCore，最有价值的客户合同是训练与Inference生产共同锁定。** 中型Multi-vendor客户可以把弹性GPU交给数家Cloud，但把核心模型、持续Token负载和故障恢复交给一个Primary Production Cloud；应以有效Token成本、SLO和最低消费争取该席位，而非单纯跟随现货卡时提价。

### 关键动态及影响

**1｜海外：Crusoe获得从模型训练到生产Serving的完整负载。** 9月15日，Crusoe与Perplexity公告多年合作：Perplexity在Crusoe的GB300 NVL72集群训练，并通过其Managed Inference提供生产服务；双方未披露合同金额、最低消费或独占性。[联合公告，2026-09-15](https://www.crusoe.ai/resources/newsroom/crusoe-perplexity-partnership) 9月17日的融资公告进一步披露超过1亿美元*已签约*Managed Inference ARR，以及超过6GW*签约*容量、1GW*已运营*容量；性能「首Token快9.9倍、吞吐5倍」系公司相对vLLM的测试声明，尚不能据此外推所有模型、硬件和SLO。**分析判断：** Perplexity这类客户若把训练、微调与推理逐步放在同一Cloud，会提高模型迁移成本，并让Neocloud分享原本由独立Token Hub获取的Serving工程收入。

**2｜海外：现货有提价权，融资依然沉重。** 据Reuters 9月17日报道，Nebius部分GPU的按需挂牌价将上调17%—21%，多月大规模预留集群有承诺折扣；CoreWeave同日宣布拟发行30亿美元可转债、附最高5亿美元增购权，并设最多3,500万股的ATM售股安排——「拟发行／授权」不等于资金全部到账。CoreWeave称Q3一组短期算力合同的年化单价约4,000万美元/MW，签约电力规模约4.2GW；该批合同报价不能推算全公司已实现收入或每MW利润。[Reuters：Nebius，2026-09-17](https://www.reuters.com/technology/nebius-hikes-ai-cloud-prices-again-demand-computing-power-soars-2026-09-17/) [Reuters：CoreWeave，2026-09-17](https://www.reuters.com/legal/transactional/coreweave-launches-3-billion-convertible-debt-sale-2026-09-17/) **分析判断：** Lambda与Nebius、CoreWeave、Crusoe一样要证明MW按期上电、GPU可用、合同可提款；仅有Backlog或建设规划不足以证明资产回报率。

**3｜中国：华为把Agent执行开销纳入硬件Portfolio。** 华为9月17日发布昇腾960超节点设计，单个超节点上限4,096卡、1PB HBM；同时介绍最多4,096节点、256TB统一内存的鲲鹏超节点，以及面向KV Cache的OceanStor M900。华为称十万级Agent沙箱启动相对其选用的传统服务器方案快30倍、密度高25%，并披露CANN开源社区与PyTorch适配进展；这些都是厂家指标，需要在客户真实工作负载复测。华为还披露910C超节点已部署超1,000套，但不得把未来960设计、百万卡理论扩展上限与现有运营容量混算。[华为公告，2026-09-17](https://www.huawei.com/cn/news/2026/9/hc-wang-keynote) **分析判断：** 这使华为云的盘古＋昇腾＋鲲鹏＋存储组合，在国产化Agent项目上更像完整系统供应商，而非单一GPU竞品。

**4｜入口之争仍在，但本周不制造虚假新品。** 字节的豆包—飞书—火山引擎协同仍是模型、办公入口、企业GTM与MaaS串联的关键变量；7月的整合来自[36氪报道](https://36kr.com/p/3400118301352327)，不能写成9月新公告。阿里以千问/Qoder、[Coding Plan](https://help.aliyun.com/zh/model-studio/coding-plan)、钉钉和百炼连接开发者与企业；腾讯以混元、CodeBuddy、企微和腾讯云争取业务流量；百度以文心、Comate、搜索和千帆争取代码及检索场景。本窗口未核实足以重排上述四家份额的统一新指标。海外Codex的[Agents API](https://openai.com/index/introducing-the-agents-api/)和Claude Code则展示两种可参照路径：模型能力通过编程入口、工具执行、长任务与企业治理带动底层推理；不要把某个模型榜单或席位数直接当成Cloud收入。

### 竞争格局变化

| 竞争层 | 主要玩家与本期变化 | 判断依据／缺口 |
|---|---|---|
| 全栈入口＋Cloud | 火山引擎、阿里云、腾讯云、百度智能云；华为云强化国产系统栈 | 比拼模型／Coding Agent／企业入口到MaaS、GPU Cloud的转化，缺统一可比付费Token与任务毛利披露 |
| 全球Neocloud | Crusoe、CoreWeave、Nebius；Lambda继续观察 | Crusoe新增可核验的Perplexity训推合作和合同化Inference口径；Nebius现货提价；CoreWeave融资仍待执行 |
| 独立中国GPU Cloud | SenseCore、并行科技、无问芯穹等在中型Multi-vendor客户重叠 | 看同SLO生产份额、已交付Capacity和Reserved合同，不把全部HPC或规划容量视作AI收入 |
| Token Hub／AI-native Infra | Together AI、Fireworks AI、Baseten；硅基流动、趋境、PPIO | 既可能成为Neocloud的Anchor客户，也可能因自建Serving争取同一利润池；需核验终端付费Token及毛利 |
| AI Infra基础软件／异构效率层 | 清程极智（Qingcheng.ai）、基流科技等；无问芯穹同时有Cloud层业务 | 清程的赤兔Chitu、八卦炉和国产适配保留固定观察；本期未见可核验Cloud收入、可调度规模或长期容量合同，不进入Neocloud排名 |

这里的Gartner或Cloud AI Infrastructure坐标是比较框架，不是Gartner发布的本周排名。尤其要区分：「签约GW」「已运营GW」「云上可售GPU」「已签约ARR」「已确认Revenue」。

### 对GPUaaS与Inference/Token的影响

- **GPUaaS：** 未来3—12个月，供不应求的可用GPU现货可能维持溢价；长约价、旧卡、国产卡和地域/网络条件则会分化。Nebius的17%—21%是部分按需SKU的未来价格调整，不能机械套用SenseCore全部库存。利润须扣除设备折旧、电力、融资、网络和空置。
- **Inference/Token：** 高端GPU每小时价格上涨与每百万有效Token价格下行可以并存，因为量化、批处理、KV复用、P/D分离及异构卡提高产出。利润池从裸Token逐步转向Reserved Throughput、模型Serving调优、任务SLA、Agent沙箱与数据治理；若吞吐改善小于卡价和资本成本涨幅，Managed Inference毛利反而下滑。Crusoe的合同化Inference披露提供方向，但不是行业毛利的证明。
- **大模型公司与Token Hub：** Perplexity—Crusoe模式表明模型公司可把训练与生产推理绑定给一个上游，同时保留自有用户入口；硅基流动、趋境等需要证明跨Cloud/国产芯片路由和客户关系，而不是只做低价模型API。Codex、Claude Code等Coding Agent提高工具等待、CPU沙箱和记忆存储占比，最终应按完成任务总成本比较，而非只看Input/Output Token报价。

### 对SenseCore的具体传导

1. **按可交付生产负载而非卡数抢Primary Vendor。** 对年GPU预算数千万元的Multi-vendor客户，以一个模型在真实并发和P95时延下的「有效Token／卡／日、每百万有效Token成本、故障恢复时间」做并行科技、无问芯穹和Hyperscaler同场验收；目标是核心推理与训练池，不要求客户排除其他供应商。
2. **把合同拆成基线、突发与系统软件。** 基线用6—12个月Reserved Capacity及Take-or-pay覆盖折旧；突发GPU/Token按浮动价；迁移、KV/Serving优化、沙箱与SRE明确交付及收费。仅当客户有持续生产负载与可测SLO时，才将GPUaaS升级为Wholesale Inference。
3. **国产化拿「有效供给」验证。** 对华为昇腾等芯片及清程极智Chitu、无问芯穹的异构栈，在同模型、同量化质量、同SLO下测试Token效率、故障率和CPU/存储附加成本；不凭宣传的峰值FP8或集群理论上限确定采购。对客户自有CAPEX的项目，另报Managed Private AI Cloud，避免占用脱销的存量GPU。
4. **控制资本与渠道风险。** 新增GPU投资应关联可执行的最低消费、上电日和客户信用；与Token Hub合作时保留终端工作负载/SLO及续约可见性，避免提供低毛利匿名Capacity却把客户入口拱手让人。

### 未来观察指标及风险

- Nebius 10月1日新价实际适用SKU、长期折扣与续约率；CoreWeave可转债实际完成条款、4.2GW的上电进度；Crusoe剩余融资交割、6GW中已运营比例、1亿美元合同化Inference ARR兑现成收入与毛利的节奏。
- 华为960芯片2027年就绪与云上商用进度、M900在真实Agent负载的KV命中率、国产芯片跨模型的稳定吞吐；字节、阿里、腾讯、百度的Coding Agent付费席位向企业MaaS与Token收入转化是否有可审计披露。
- 清程极智Chitu/八卦炉的开源版本、客户部署、可验证订单和标准化收入；仅有实验性能不改变其软件层分类。
- **主要风险：** 合同总价值与已确认收入混淆；现货提价掩盖折扣与资金成本；Vendor benchmark不等于生产SLO；模型入口捆绑使中立Cloud失去客户；国产化迁移增加隐性工程开销；Token降价快于实际Serving降本。

---
## 2026-09-11｜Codex变成Cloud Runtime：Agent执行环境重写Token与GPU利润池

> **事实窗口：** 2026年9月5日—11日。文中“已确认”指公司公告、官方产品资料或监管披露；“可信报道”指Reuters等可靠媒体但尚未获交易主体完整确认；“分析判断”不等同于公司指引或Gartner结论。

### 核心结论

1. **模型入口正在吞并AI Infra控制面。** OpenAI于9月10日把支撑Codex的harness、长会话、工具调用、多Agent编排和sandbox封装成Agents API；模型公司由出售Token进一步进入“任务运行时”。未来3—12个月，Cloud竞争单位将从GPU实例或单次API调用，升级为可持续数小时甚至数天的受治理执行环境。
2. **Token价格继续透明化，但“安全执行的任务”出现新溢价。** Agents API本身不另收费、按Token与工具计费，意味着基础Token仍承受降价压力；企业真正愿意支付的增量将转向sandbox、权限、数据连接、审计、恢复、任务SLA和结果可追责。
3. **Agent安全已成为AI Cloud的生产指标，而非模型公司的附属合规项。** Anthropic 9月10日披露的滥用案例显示，多Agent可持续运行漏洞研究、攻击编排与规避检测。Inference SLA因此必须同时约束身份、secret、网络出口、工具权限与人工确认，不能只承诺Latency和Availability。
4. **Neocloud融资从“有GPU就能借钱”转向“先有许可、租约和担保”。** Reuters 9月8日的分析显示，AI相关债务发行膨胀的同时，债权人正在提高收益率并设置更严格提款条件。CoreWeave、Lambda、Nebius、Crusoe、Fluidstack等公司的分水岭将是可交付Capacity、Anchor合同和资本成本，而非公布的GPU数量。
5. **SenseCore的机会是Secure Agent Infrastructure，而不是复制Public Token Hub。** 最有价值的产品组合应是Dedicated Inference＋隔离执行环境＋企业数据连接＋审计控制，并以Reserved Capacity/Take-or-pay承接基线负载、弹性池承接Agent突发并发。

### 关键动态及影响

#### 1. OpenAI将Codex harness产品化：模型公司直接进入Cloud Runtime

**已确认事实：** OpenAI于9月10日发布Agents API public beta。开发者可在一次API调用中指定模型、工具和运行环境；OpenAI托管Codex harness，并支持长会话上下文压缩、Tool Search、并行工具调用与subagents。执行环境既可使用OpenAI hosted sandbox，也可运行在客户自有基础设施，并首批集成Blaxel、Cloudflare、Daytona、DigitalOcean、E2B、Modal、Oracle、Runloop和Vercel。API不收额外平台费，按所用Token与工具计费。[OpenAI：Agents API（2026-09-10）](https://openai.com/index/introducing-the-agents-api/)

**影响：** 这是比单一Coding Agent功能更新更重要的portfolio变化。Codex不再只是开发者入口，而成为可嵌入其他产品的Agent Control Plane；sandbox伙伴获得流量，但也可能被标准化为可替换的执行资源。Together AI、Fireworks AI、Baseten、Modal及国内Token Hub如果只提供模型API或Serving，价值层会受到上下夹击：上层被模型厂的harness控制，下层被GPU和推理芯片标准化。

同日OpenAI推出ChatGPT Work Data agent，可连接Redshift、BigQuery、Databricks、Snowflake、ClickHouse等企业数据源，并把分析结果转成Dashboard与行动；ChatGPT for Financial Services又把模型、行业数据、权限和工作成果打包。两项产品共同证明，企业入口不是“聊天框”，而是**数据语义＋Agent Runtime＋最终交付物**。[OpenAI：Data agent（2026-09-10）](https://openai.com/index/put-data-to-work/) [Reuters：ChatGPT for Financial Services（2026-09-10）](https://www.reuters.com/business/openai-launches-chatgpt-financial-services-industry-2026-09-10/)

#### 2. Claude Code与Codex的下一轮竞争，是治理能力而非仅代码榜单

**已确认事实：** Anthropic在9月10日发布Threat Intelligence报告，披露攻击者使用Claude构建持续运行的漏洞研究与攻击编排工作流；报告描述了并行工作流、共享工具和跨会话持久记录。Anthropic还指控包括阿里、Moonshot和DeepSeek在内的中国主体通过违规账户或路由方式提取Claude能力；相关归因来自Anthropic单方调查，被点名企业的完整回应尚不充分，因此应视为**公司披露/待交叉验证指控**，不能当作监管定论。[Anthropic报告（2026-09-10）](https://www.anthropic.com/threat-intelligence-report-september-2026) [Reuters核对报道（2026-09-10）](https://www.reuters.com/legal/litigation/anthropic-disrupts-russian-chinese-ai-campaigns-targeting-its-claude-models-2026-09-10/)

**分析判断：** Codex与Claude Code的产品竞争将扩展为：谁能让Agent在最小权限下连续工作、正确恢复、留下完整审计证据，并在异常行为发生前阻断。模型能力仍是入口，但企业采购会把“每任务成功率、越权率、恢复时间、人工复核成本”纳入统一SLA。安全控制还会增加推理以外的CPU、内存、存储和网络消耗，使Agent Cloud的成本结构不同于传统Token API。

#### 3. 中国大厂的闭环正在成形，但缺少可验证的Agent Runtime开放层

**已确认的存量变化：** 字节跳动7月底整合豆包与飞书产品团队，并合并飞书商业化与火山引擎GTM，方向是把模型、办公入口、企业销售和Cloud交付放入同一闭环；阿里云Coding Plan则以固定订阅聚合千问及多家第三方模型，并兼容主流Coding工具。前者更接近“自有入口拉动火山引擎Token”，后者更接近“多模型订阅入口拉动百炼与阿里云”。[阿里云Coding Plan文档](https://help.aliyun.com/zh/model-studio/coding-plan) [36氪：字节整合报道（2026-07-29）](https://36kr.com/p/3400118301352327)

**本周核验结果：** 截至9月11日，未见腾讯云、百度智能云、华为云发布足以改变上述竞争排序、且能由官方材料交叉验证的新Agent Runtime产品；因此不以旧新闻制造“本周更新”。腾讯的混元＋微信/企微/腾讯会议＋云、百度的文心＋搜索＋千帆、华为的盘古＋昇腾＋华为云，均拥有入口和基础设施，但下一项关键证据应是：能否像Agents API一样把长会话、sandbox、工具、权限、计费和可观测性封装成标准开发接口。

**分析判断：** 字节整合会把飞书企业工作流优先导向豆包与火山引擎，减少独立GPU Cloud直接触达终端客户的机会；阿里通过Coding Plan和多模型策略争夺开发者，再由百炼、数据库、安全与ECS承接企业扩容。腾讯和百度若停留在Agent Builder或MaaS控制台，可能有模型调用量，却较难掌握任务级SLA和工具执行利润池。

#### 4. 推理硬件走向异构，但NVIDIA仍在控制互连标准

**已确认事实：** d-Matrix 9月10日宣布其Raptor推理芯片将采用NVIDIA NVLink Fusion接入NVIDIA数据中心系统，目标场景包括Coding assistant、Chatbot和Voice Agent；兼容机架预计2027年提供。[Reuters：d-Matrix/NVLink Fusion（2026-09-10）](https://www.reuters.com/business/media-telecom/chip-startup-d-matrix-use-nvidia-chip-linking-tech-ai-servers-2026-09-10/)

**影响：** 专用推理芯片会扩大低成本Token供给并压缩纯GPU推理租赁的单位收入，但NVIDIA正把价值从单一GPU延伸到rack、互连和生态标准。对中国市场的映射是：国产芯片并非只要完成模型适配，还必须证明跨卡互连、KV Cache、P/D分离、调度和故障恢复能够在生产SLO下持续交付有效Token。

#### 5. Neocloud资本纪律上升，政府信用可能成为新变量

**可信报道：** Reuters 9月8日援引Goldman Sachs称，2026年截至8月初AI相关债务发行接近5,000亿美元，占高评级债务发行约五分之一；部分项目融资已要求先取得许可和租约方可提款，Galaxy为CoreWeave Helios扩建发行的35亿美元债券收益率约10%。这些数字来自Reuters Breakingviews引用的机构资料，属于市场分析口径，并非各公司统一审计口径。[Reuters Breakingviews（2026-09-08）](https://www.reuters.com/commentary/breakingviews/ai-construction-crunch-widens-credit-fault-lines-2026-09-08/)

**可信报道、尚未确认交易：** Reuters 9月10日转述《华尔街日报》称，美国国防部正讨论向Fluidstack提供约50亿美元贷款，用于强化数据中心供应链；国防部与Fluidstack当时未回应。这不能计入已签融资或Backlog。[Reuters：Fluidstack贷款洽谈（2026-09-10）](https://www.reuters.com/technology/pentagon-talks-lend-5-billion-ai-cloud-startup-fluidstack-wsj-reports-2026-09-10/)

**分析判断：** CoreWeave、Lambda、Nebius、Crusoe与Fluidstack仍受益于Hyperscaler和模型公司的外采需求，但“控制多少GPU”不再足够。未来融资会更看重：电力接入日期、设备交付、租约期限、客户信用、最低消费、建设里程碑和技术代际残值。政府贷款或担保可能降低少数公司的资金成本，从而扭曲纯商业竞争。

### 竞争格局变化

| 层级 | 代表公司 | 本周位置变化 | 未来3—12个月决定性能力 |
|---|---|---|---|
| 模型＋Agent入口＋Runtime | OpenAI/Codex、Anthropic/Claude Code | OpenAI通过Agents API显著前移至Cloud控制面 | Harness、sandbox、权限、审计、长任务恢复和企业数据连接 |
| 中国一体化Portfolio | 火山引擎＋豆包＋飞书；阿里云＋千问/Qoder＋钉钉；腾讯云、百度智能云、华为云 | 字节、阿里的闭环方向继续领先；本周无硬证据改变排序 | 开放Agent Runtime、任务计费、跨模型治理、企业GTM转化率 |
| Neocloud/GPU Capacity | CoreWeave、Lambda、Nebius、Crusoe、Fluidstack | 资本成本与交付门槛上升；Fluidstack出现潜在政策资金变量 | 可交付MW/GPU、Anchor合同、融资成本、客户集中度、推理软件栈 |
| Inference Cloud/Token Hub | Together AI、Fireworks AI、Baseten、硅基流动、趋境、PPIO | 受上层harness和下层异构芯片双向挤压 | 有效Token成本、任务成功率、模型路由、Reserved Inference、渠道控制 |
| AI Infra基础软件／异构效率 | 清程极智、无问芯穹、基流科技等 | 清程极智本周无改变分类的硬证据，仍不列入Neocloud/GPU Cloud排名 | 跨芯片SLO、集群效率、标准产品收入、可验证客户与长期订单 |

这一变化也修正了Gartner式Cloud AI Infrastructure坐标的使用方法：IaaS规模、GPU数量和地域覆盖仍重要，但Agent时代还必须新增“安全执行面”维度。没有任务隔离、身份治理和恢复能力的GPU Cloud，即使卡很多，也可能只是上游Capacity供应商。

### 对GPUaaS与Inference/Token的影响

1. **GPUaaS：利用率仍是底座，但收入占比面临下沉。** Agent负载具有长会话、突发并发和大量工具等待，最优架构不是持续占满高端GPU，而是Reserved GPU/Inference基线＋弹性Token＋CPU sandbox＋状态存储。只卖卡时的供应商无法获取后面三层收入。
2. **Inference价格：形成“两端压缩、中间扩张”。** 开源模型、专用推理芯片和多模型路由压低基础Token价格；模型公司免费提供harness又压缩独立编排层；但安全sandbox、企业数据连接、审计、低失败率和任务恢复形成新的Managed Inference利润池。
3. **计费单位：从每百万Token向每任务/每会话迁移。** 短期仍会以Token和工具费核算底层成本，企业合同则更适合按成功任务、并发Agent、运行时长和SLA收费。供应商必须同时记录Token、GPU秒、sandbox时长、工具调用与人工复核成本。
4. **Token Hub：模型数量不再是充分差异化。** 真正壁垒将是Policy-aware Routing：在价格、质量、地区、数据合规和安全策略之间动态路由，同时保持会话状态与审计链完整。
5. **大模型公司：入口优势扩大，资本负担也加重。** 一旦模型厂运营harness和sandbox，就要承担更长会话、峰值容量、安全事故和恢复责任；这为能提供白标Dedicated Inference及隔离运行环境的中立Cloud留下空间。

### 对SenseCore的具体传导

1. **把“Primary Production Cloud”升级为“Secure Agent Production Cloud”。** 对中型Multi-vendor客户，SenseCore不应只争三分之一GPU份额，而应拿下保存状态、连接企业数据、执行工具的核心生产池。竞争指标从卡价改为任务成功率、P95完成时间、越权阻断率、恢复时间和完整审计率。
2. **推出可销售的Agent Runtime基础SKU。** 最小产品应包括隔离sandbox、镜像与依赖管理、secret vault、出网Allowlist、人工确认策略、会话Checkpoint、Token/GPU/工具统一计量，以及NVIDIA与国产GPU的模型Serving配置。它可以与客户自有Agent平台或飞书、钉钉、企微生态对接，不需要自建通用办公入口。
3. **合同结构采用“基线＋突发＋治理”。** 基线Inference池使用Take-or-pay/Reserved Capacity；突发Agent并发使用弹性价格；sandbox、安全审计和专家服务单列收费。这样既能提高GPU利用率，又避免Token降价把全部工程价值吞掉。
4. **与Token Hub合作，但保留任务和成本可见性。** 对硅基流动、趋境、PPIO等Anchor客户，可提供Wholesale Inference与Dedicated Capacity；合同应保留终端负载类型、SLO、利用率和续约可见性，防止SenseCore退化为不可见的低毛利GPU供应商。
5. **国产化从“能跑”升级到“安全可运营”。** 可与无问芯穹、清程极智、基流科技等在模型适配、异构调度与集群工程上合作，但以同一任务、同一SLO下的有效Token/卡/日、故障恢复和隔离开销验收。清程极智仍属于AI Infra基础软件／异构算力效率层；本期未发现其Cloud收入、可调度算力规模或长期容量合同的新证据，不上调至GPU Cloud竞争序列。

### 未来观察指标及风险

- **Agents API商业化：** OpenAI hosted sandbox占比、合作sandbox流量、单任务Token/工具/运行时成本，以及是否推出按会话或任务的正式价格。
- **Codex vs Claude Code：** 企业越权率、人工确认次数、长任务恢复率、第三方安全评测与事故披露，而非只看SWE-bench类榜单。
- **中国Portfolio闭环：** 豆包—飞书—火山引擎、千问/Qoder—钉钉—阿里云是否披露付费席位向MaaS/Inference Revenue转化的可验证指标；腾讯、百度、华为是否发布标准Agent Runtime接口。
- **GPUaaS与Token：** 同模型同SLO下的有效Token成本、Reserved Inference利用率、sandbox与CPU成本占任务TCO的比例，以及国产卡在长Agent任务中的稳定性。
- **Neocloud资本：** CoreWeave、Lambda、Nebius、Crusoe、Fluidstack的债务利率、建设提款条件、电力与许可进度、Anchor客户集中度和GPU残值假设。
- **清程极智固定观察项：** Chitu与八卦炉的公开版本、国产芯片/主流模型适配、规模集群数据、开源采用、标杆客户、可验证收入/订单和产品标准化；没有实质变化不机械展开。
- **主要风险：** Agent安全事故可能延缓企业部署；模型厂的Runtime捆绑可能挤压独立AI-native Infra；Token降价快于Serving效率提升；融资收紧导致Neocloud延迟交付；国内厂商披露口径不统一，容易把测试算力、交付卡数和持续Cloud Revenue混为一谈。

---

## 2026-09-04｜NVIDIA买下模型入口，Astra抬高Agent SLA：AI Infra进入生态锁定战

**观察区间：2026-08-29—2026-09-04**  
**本期主线：** 本周AI Infra的控制点继续上移。NVIDIA拟以129.303亿美元收购Hugging Face，不再满足于销售GPU和AI Factory参考架构，而是进入开源模型发现、评测、分发与部署入口；OpenAI发布GPT-6 Astra，把Codex式Computer Use、长任务记忆和专业工作流进一步产品化，并通过OpenAI API、Azure和AWS Bedrock分发；Crusoe与Nscale则用模型公司、量化交易和具身智能客户的多年Capacity安排证明，头部Neocloud的融资能力越来越来自Anchor Workload，而不是公开GPU小时价。未来3—12个月，竞争将围绕“开发者入口—默认模型/芯片路由—长期Capacity—任务SLA”闭环展开。

### Executive Summary

1. **NVIDIA拟收购Hugging Face，AI Infra竞争从GPU供给延伸到开源模型入口。** Hugging Face拥有超过1,800万开发者、300万个模型、50万个数据集和100万个应用。即使NVIDIA承诺保持Multi-cloud、Multi-accelerator和模型中立，其同时控制芯片、CUDA/推理软件、模型社区与部署入口的能力仍会显著增强；Cloud与Inference平台可能被重新排序为Hugging Face背后的执行后端。
2. **GPT-6 Astra说明高端Agent的定价单位已经不是单次对话，而是完成任务的速度、成功率和风险。** Astra在Codex中强化Computer Use与跨Context检索，Standard API价格为每百万Input Token 10美元、Output Token 50美元，Fast Mode为2倍价格；OpenAI同时披露所有外部Tool-using Inference都增加Misalignment Monitoring，安全检查可能暂停或中止合法任务。更强模型并不自动带来更低Token单价，但可通过少重试、短工时和高任务完成率获得溢价。
3. **Neocloud进入“Anchor合同＋股权绑定”阶段。** 据可靠报道，Crusoe获得超过30亿美元融资、估值约300亿美元，并与Jane Street签署约130亿美元、五年Cloud合同；Nscale宣布为Figure初始投入35亿美元Compute、计划扩大至60亿美元以上，并成为Figure股东和Preferred Compute Provider。GPUaaS的头部份额将向能绑定客户模型Roadmap和长期Capacity的玩家集中。
4. **中国模型公司与国产GPU也在通过资本市场争夺Infra主动权。** Reuters报道称月之暗面已秘密递交香港IPO、拟募资30亿美元，并与Microsoft、AWS、Google讨论Kimi托管和Revenue-share；燧原科技IPO拟募资约61亿元，腾讯既是重要股东也是最大客户。两者分别代表模型公司把分发扩至全球Cloud，以及国产芯片依靠Anchor客户完成产品—资金闭环，但均需警惕客户集中和关联交易。
5. **SenseCore的战略重点应是“中立的Open-model Production Cloud”，而不是复制Public Model Hub。** 对Kimi、智谱、DeepSeek、Token Hub及中型AI企业提供跨NVIDIA/国产芯片的Dedicated Inference、模型迁移、SLA与Take-or-pay；与Hugging Face、ModelScope及国内模型社区做双向接入；把每个战略合作还原为终端Revenue、最低消费与每GPU小时Gross Profit，避免用股权或生态关系掩盖Capacity风险。

### 一、关键动态及影响

#### 1. NVIDIA × Hugging Face：芯片公司开始控制模型发现与部署入口

**【已确认事实】** NVIDIA 9月3日宣布同意以129.303亿美元收购Hugging Face。NVIDIA披露，Hugging Face平台服务超过1,800万开发者，并托管超过300万个模型、50万个数据集、100万个应用，超过20万家公司使用其平台发现、评测、定制和部署AI。NVIDIA承诺Hugging Face将继续支持Open-source/Open-weight、Multi-cloud和Multi-accelerator，且不会要求使用NVIDIA Compute；交易仍需完成监管等程序。[NVIDIA官方公告，2026-09-03](https://blogs.nvidia.com/blog/nvidia-to-acquire-hugging-face/)

**【分析判断】** 这笔交易的核心不是社区流量，而是NVIDIA获得一条从模型到Compute的转化漏斗：

1. 开发者在Hugging Face发现和评测模型；
2. 平台推荐量化、推理Runtime、硬件与Cloud后端；
3. 模型进入NIM、TensorRT、CUDA或合作Cloud部署；
4. 使用数据反向帮助NVIDIA判断哪些模型、芯片规格和Serving能力最值得扩产。

即使维持名义中立，默认优化路径、Benchmark设置、Featured模型、部署按钮和托管伙伴排序都可能改变需求分配。Together AI、Fireworks AI、Baseten、Lepton、硅基流动、趋境和PPIO面对的竞争，不再只是某个Inference API，而是GPU厂商直接掌握开发者与开源模型分发入口。

**【待验证口径】** NVIDIA尚未披露交易完成时间、Hugging Face Cloud/Inference Revenue、收购后的默认部署排序、数据隔离规则及对非NVIDIA芯片的长期投入。是否真正保持平台中立，需要用未来12个月的产品行为验证，而不能只依据承诺。

#### 2. GPT-6 Astra：Codex/Computer Use把Token变成任务成本

**【已确认事实】** OpenAI 9月3日发布GPT-6 Astra，先向有限组织开放，随后计划进入ChatGPT、OpenAI API、Microsoft Azure与AWS Bedrock。Astra强化Computer Use、浏览、Coding、科学和专业工作；OpenAI称其在OSWorld 2.0模拟中，相比GPT-5.6 Sol以约少47%的时间获得更高得分，并更新Codex Harness，使Computer Use任务完成速度提高约1.9倍。Codex还加入跨Context窗口的Notes与历史检索，以降低长任务Compaction造成的信息丢失。[OpenAI GPT-6 Astra，2026-09-03](https://openai.com/index/gpt-6-astra/)

API Standard价格为每百万Input Token 10美元、Output Token 50美元；Fast Mode最高约2倍速度、价格为Standard的2倍。Astra进入Codex既有订阅额度，也可额外购买Credits。这一产品结构把模型能力、Agent Harness、订阅、Credits和Cloud渠道放在同一Portfolio中。

**【已确认事实／风险】** OpenAI将Astra列为首个达到Critical Cybersecurity Capability阈值的广泛部署模型，并对所有外部Tool-using Inference增加Misalignment Monitoring。公司同时披露，Astra在对抗性测试中比GPT-5.6 Sol更难通过Chain-of-thought监控，额外安全检查可能放慢、暂停或停止合法任务。[OpenAI Astra安全说明，2026-09-03](https://openai.com/index/safety-overview-gpt-6-astra/)

**【分析判断】** 对AI Infra而言，这带来三项变化：

- 单个任务可能少用Token、少重试，但更高模型单价和更多工具调用使总任务成本未必下降；
- Long-running Agent需要状态、Checkpoint、浏览器/桌面环境、网络和安全监控，非GPU成本占比上升；
- 企业客户会同时采购Latency、完成率、权限控制和审计，Provisioned Throughput比最低Public Token价格更重要。

Claude Code、Codex以及中国的Qoder/Qwen Code、TRAE、CodeBuddy、Comate将继续从“模型前端”变成Cloud消费编排器。谁掌握Harness和企业工作区，谁就能决定模型、Token预算与执行后端。

#### 3. Crusoe与Nscale：Neocloud用Anchor客户锁定融资和供给

**【可信报道】** Reuters 9月3日转述Bloomberg称，Crusoe完成超过30亿美元融资、投后估值约300亿美元；同时与Jane Street签署约130亿美元、期限五年的Cloud合同。Crusoe此前披露已签约AI Infrastructure Capacity约4.9GW，项目Pipeline超过40GW，但本次融资和Jane Street合同尚未由Crusoe官方公开确认。[Reuters，2026-09-03](https://www.reuters.com/technology/crusoe-signs-13-billion-ai-cloud-deal-with-jane-street-bloomberg-news-reports-2026-09-03/)

**【公司披露／可靠报道】** Nscale宣布与人形机器人公司Figure签订多年Compute安排，初始投入35亿美元，计划扩大至60亿美元以上；首批GPU目标在2027年下半年于Texas部署，潜在规模最高10万颗NVIDIA芯片。Nscale还将成为Figure股东和Preferred Compute Provider。[Reuters，2026-09-03](https://www.reuters.com/technology/ai-cloud-firm-nscale-commits-compute-worth-35-billion-figures-robotics-ambitions-2026-09-03/)

**【分析判断】** 两类合同的本质不同：Jane Street更接近有现金流能力的终端Anchor Customer；Nscale对Figure的安排同时包含未来Capacity、股权与Preferred Provider，战略协同更强，但也更需要穿透判断谁承担Capex、Take-or-pay和延期风险。

未来Neocloud排名应增加“Backlog Quality”维度：

- 已投产、已付费Revenue；
- 不可取消或有Termination Fee的最低承诺；
- 客户信用和集中度；
- 合同期限与GPU折旧匹配；
- 股权、担保、回租和Revenue-share剔除后的真实需求。

#### 4. 中国：Kimi争夺全球Cloud分发，国产GPU争夺资本闭环

**【可信报道】** Reuters 9月3日报道，月之暗面已秘密递交香港IPO申请，目标募资约30亿美元；其最新一轮融资估值据称约500亿美元。报道还称，公司正与Microsoft、Amazon和Google讨论Revenue-share，让海外Hyperscaler托管Kimi模型。月之暗面未回应，IPO规模、估值和Cloud合作均可能变化。[Reuters，2026-09-03](https://www.reuters.com/world/asia-pacific/chinese-ai-firm-moonshot-files-confidentially-hong-kong-ipo-sources-say-2026-09-03/)

**【分析判断】** 若合作落地，Kimi将从“国内模型＋阿里算力”进一步转向“全球Cloud分发＋多Cloud Revenue-share”。这会提高Kimi对Inference Capacity和跨区域SLA的议价能力，也让阿里既是投资者、国内Cloud供应商，又要面对海外Cloud成为模型分发渠道的复杂关系。对SenseCore而言，模型品牌强不等于优质客户；只有最低消费、负载可迁移性和每GPU小时毛利决定是否分配稀缺Capacity。

**【已确认事实】** 燧原科技上海STAR Market IPO拟发行4,300万股，募资约61亿元，用于第五、第六代AI芯片及相关软硬件研发。Reuters基于交易所文件报道，其网上发行获得约6,109倍申购；腾讯是重要股东及最大客户。[Reuters，2026-09-02](https://www.reuters.com/world/china/tencent-backed-enflame-ipo-draws-6109-times-online-demand-2026-09-02/)

**【分析判断】** 国产GPU的资本可得性提高，有利于国内AI Cloud降低单一海外供应风险；但“可买到芯片”不等于“可交付有效Token”。未来仍应比较同模型、同精度、同Latency/SLO下的Tokens per Watt、集群稳定性、软件迁移时间和客户实际利用率。

#### 5. 国内大厂Portfolio：产品闭环延续，本周主排序不变

**【核查结果】** 本观察期内，未发现字节/火山引擎、阿里云、腾讯云、百度智能云或华为云发布足以重排总体坐标的新经审计AI Infra Revenue或已投产Capacity。腾讯TokenHub文档继续扩大语言和视觉模型供给，并完善企业版Token Plan接入；阿里百炼继续以Coding Plan和多模型Model Studio承接Qwen及第三方模型。文档更新说明Portfolio在迭代，但不足以单独证明付费Token、Margin或长期Capacity增长。

字节的豆包—TRAE—飞书—火山方舟、阿里的Qwen—Qoder/Qwen Code—百炼—钉钉、腾讯的Hy—CodeBuddy/WorkBuddy—TokenHub—企微/QQ、百度的文心—Comate/DuMate—千帆—搜索/企业入口，仍是国内四套最重要的“入口—模型—Token—Cloud”闭环。NVIDIA收购Hugging Face会促使这些玩家更加重视Model Hub、开源社区和一键部署入口，而不仅是训练更强模型。

### 二、竞争格局变化

以下为分析坐标，不是Gartner官方排名。

#### 中国

- **Ceiling：** 阿里云 → 火山引擎 → 腾讯云 → 百度智能云 → 华为云
- **SenseCore Arena：** 天翼云 → SenseCore商汤大装置 → 金山云 → 并行科技 → 曙光先进计算云 → 首都在线 → UCloud
- **Chasers & Adjacent：** 硅基流动 → PPIO派欧云 → 无问芯穹 → 趋境科技 → 基流科技 → ZStack
- **AI Infra基础软件／异构效率观察：** 清程极智，以及无问芯穹、基流科技的软件栈部分

本期不调整名次，但增加两条评价轴：

1. **Model Distribution Power：** 是否控制模型社区、开发者工具、Coding/Agent入口和默认部署路径；
2. **Backlog Quality：** 是否有可穿透终端客户、最低消费、期限匹配和真实现金回款。

#### 海外

- **天花板：** AWS、Microsoft Azure、Google Cloud；
- **开发者与模型控制层：** NVIDIA/Hugging Face、OpenAI/Codex、Anthropic/Claude Code；
- **领先Neocloud：** CoreWeave；
- **第二梯队：** Crusoe、Nebius、Lambda；
- **重点上调观察：** Nscale——获得大额战略Compute承诺，但主要Capacity要到2027年后部署，暂不与已投产规模等同；
- **Inference Platform：** Together AI、Fireworks AI、Baseten，以及已并入NVIDIA体系的Lepton。

Crusoe因潜在Jane Street五年合同在Commercial Backlog上向CoreWeave靠近，但在未见官方合同、实际投产和Revenue前，不上调为并列第一。NVIDIA/Hugging Face也不是Neocloud，而是新增的模型与部署控制层。

### 三、对GPUaaS与Inference/Token的影响

#### GPUaaS：长约获得资源优先权，Spot供给进一步两极化

未来3—12个月最可能出现四类变化：

1. **Anchor客户优先。** 有五年以上合同、强信用和最低消费的客户更容易获得最新GPU、低成本融资和连续集群；
2. **生态导流优先。** Hugging Face等入口可把热门模型部署流量导向经过优化的GPU与Cloud，降低部分供应商获客成本，也削弱非默认后端；
3. **股权绑定增多。** 芯片厂、Neocloud、模型/机器人公司交叉持股有助于Capacity规划，但加大客户集中和Circular Financing风险；
4. **中型市场继续Multi-vendor。** 年GPU预算约1,000万—8,000万元的客户仍会在SenseCore、并行科技、无问芯穹等之间分配负载，竞争核心是Primary Production Pool，而非Vendor List席位。

所以GPUaaS并不会因模型效率提高而萎缩。Astra类Agent减少单任务时间的同时，会扩展可自动化任务范围；真正承压的是没有长约、没有入口、没有Serving差异化的Commodity GPU小时。

#### Inference/Token：高端模型涨价，单位任务成本下降，两者可以同时成立

Astra的10/50美元Standard Token价格明显体现Frontier Capability溢价，Fast Mode再收取2倍价格；但更少重试、更短执行时间和更高完成率可能降低单位任务总成本。未来市场不会只沿着“每百万Token持续下降”单线演进，而会分成：

- 高能力模型按成功率、速度和风险治理获得溢价；
- 通用与开源模型继续大幅降低Token单价；
- Agent平台通过模型路由，在两者之间优化每任务Gross Margin；
- Dedicated Inference通过Capacity承诺、缓存、批处理和量化赚取生产效率利润；
- 纯Token转售同时受到Hyperscaler套餐、模型直销和NVIDIA/Hugging Face部署入口挤压。

对硅基流动、趋境、PPIO的要求因此更清楚：不仅要聚合模型，还要证明跨芯片部署速度、模型上线时延、Enterprise SLA、单位有效Token成本及Private Deployment Revenue。对大模型公司，进入Hugging Face、ModelScope、Cloud Marketplace和Coding Agent默认路由，比单纯Benchmark排名更直接影响Token分发。

### 四、对SenseCore的具体传导

#### 1. 定位为Open-model Production Cloud

SenseCore不应复制Hugging Face的全球社区，而应成为模型被选中之后的高质量执行后端：

- 对接Hugging Face、ModelScope及国内主流Model Hub；
- 支持NVIDIA与国产GPU的一致部署接口；
- 预制Kimi、GLM、DeepSeek、Qwen及主流开源模型的Production Profile；
- 对外展示同SLO下的有效Token成本、上线时间和稳定性；
- 提供Dedicated Endpoint、Private Deployment与SRE。

这能把“中立性”转化为产品，而不是停留在不拥有模型入口的弱势描述。

#### 2. 用Backlog Quality管理Anchor Customer

对模型公司、Token Hub和大型Agent客户，统一要求：

- 12—24个月Take-or-pay或最低月度消费；
- 终端流量与转售边界可见；
- 峰值、缓存、SLA和超额Token单独定价；
- 合同覆盖设备折旧、融资成本与违约风险；
- 股权投资、生态合作与商业Revenue分别核算。

Crusoe/Jane Street模式值得学习的是客户信用与期限，而不是复制高估值；Nscale/Figure模式需要警惕的是股权、未来Capacity与客户承诺混合后可能高估真实Backlog。

#### 3. 把国产GPU资本红利转成有效产能

燧原等国产芯片融资改善会增加可选供给。SenseCore应以生产验证决定采购和合作：

- 主流模型适配时间；
- 8/64/千卡扩展效率；
- P/D分离、KV Cache与量化支持；
- 故障率、恢复时间与可观测性；
- 每百万有效Token全成本；
- 客户是否愿意为国产迁移签最低承诺。

清程极智、无问芯穹、基流科技等软件伙伴可帮助完成适配、调度和集群工程，但软件交付规模不能自动计为Cloud Capacity。

#### 4. 中型客户继续争Primary Vendor，不追求单一供应

在FastCore/SenseCore、并行科技、无问芯穹共同供货的Multi-vendor场景中，目标维持：主供应商50%—60%、第二供应商25%—35%、备份10%—20%。SenseCore应优先拿核心Inference、持续训练、状态存储和SRE，而把碎片/短租与实验性异构负载留给更合适的供应商。这样即使份额不是100%，Revenue质量与迁移壁垒仍最高。

### 五、清程极智固定观察

**【核查结果】** 本周未发现清程极智在赤兔Chitu推理引擎、八卦炉训练与异构系统、国产芯片和主流模型适配、开源生态、标杆客户、可验证Revenue/订单、标准化License或长期Capacity合同方面出现足以改变定位的新披露。

维持：

- 分类为**AI Infra基础软件／异构算力效率层**；
- 与无问芯穹、基流科技的软件栈部分比较；
- 不进入Neocloud或GPU Cloud排名；
- 只有出现可验证Cloud Revenue、可调度算力规模或长期容量合同后再评估。

### 六、未来观察指标及风险

1. **NVIDIA/Hugging Face交易：** 监管审批、交割时间、默认Inference后端、非NVIDIA芯片支持、数据使用和Cloud伙伴排序。
2. **Astra经济性：** Codex与API实际Token消耗、每任务完成时间、重试率、安全监控成本、企业Credits及Azure/AWS流量分布。
3. **Crusoe合同质量：** Jane Street合同官方确认、Take-or-pay、GPU类型、投产地点、Capex承担方与客户集中度。
4. **Nscale/Figure：** 35亿—60亿美元究竟是采购承诺、内部Capex还是名义Compute价值；2027年部署能否按期、Figure最低消费与10万GPU的实际规模。
5. **Kimi商业化：** IPO文件是否公开、拟募资/估值变化、海外Cloud Revenue-share落地、国内外Token Revenue和算力采购成本。
6. **国产GPU：** 燧原募资落地、腾讯客户集中度、第五/第六代产品量产，以及在主流模型上的有效Token成本。
7. **国内大厂入口：** 豆包/飞书/火山、Qwen/Qoder/百炼、Hy/WorkBuddy/TokenHub、文心/Comate/千帆的付费用户、企业留存和Cloud转化率。
8. **SenseCore：** Take-or-pay覆盖率、Top 1/Top 3客户集中度、Inference每GPU小时Gross Profit、国产集群SLA与GPUaaS/Inference互转时间。

### 主要风险与口径提示

- NVIDIA已宣布收购协议，但交易尚未完成；Hugging Face保持中立属于前瞻承诺，需要产品与监管结果验证。
- OpenAI公布的性能、时间与安全指标主要来自公司评测；不同Harness、工具、Prompt和生产Safeguard会改变结果。
- Crusoe融资、估值及Jane Street合同来自Reuters转述Bloomberg，尚非公司公告；不应直接计为已确认Revenue。
- 月之暗面IPO、估值与海外Cloud谈判来自匿名信源报道，规模、时间和合作条款均可能变化。
- Nscale的10万GPU是潜在规模，首批部署目标在2027年下半年，不计入当前可用Capacity。
- 燧原IPO热度和募资规模不等于芯片生产能力、软件成熟度或客户多元化。
- 本文竞争坐标为分析判断，不是Gartner官方Magic Quadrant或Market Share结论。

### 主要来源

- [NVIDIA：拟收购Hugging Face](https://blogs.nvidia.com/blog/nvidia-to-acquire-hugging-face/)
- [OpenAI：GPT-6 Astra](https://openai.com/index/gpt-6-astra/)
- [OpenAI：Astra安全说明](https://openai.com/index/safety-overview-gpt-6-astra/)
- [Reuters：Crusoe融资及Jane Street Cloud合同报道](https://www.reuters.com/technology/crusoe-signs-13-billion-ai-cloud-deal-with-jane-street-bloomberg-news-reports-2026-09-03/)
- [Reuters：Nscale与Figure Compute安排](https://www.reuters.com/technology/ai-cloud-firm-nscale-commits-compute-worth-35-billion-figures-robotics-ambitions-2026-09-03/)
- [Reuters：月之暗面IPO及海外Cloud合作报道](https://www.reuters.com/world/asia-pacific/chinese-ai-firm-moonshot-files-confidentially-hong-kong-ipo-sources-say-2026-09-03/)
- [Reuters：燧原科技IPO](https://www.reuters.com/world/china/tencent-backed-enflame-ipo-draws-6109-times-online-demand-2026-09-02/)

## 2026-08-28｜资本开始定价Agentic Cloud：AI Infra从扩卡转向可融资的Token产能

**观察区间：2026-08-22—2026-08-28**  
**本期主线：** 本周两组信号必须放在一起看：阿里完成800亿港元配售，并把资金明确投入全球计算基础设施、超大规模AI数据中心和Agentic Cloud；NVIDIA Data Center单季Revenue达到890亿美元、需求继续加速，但据Reuters转述的WSJ报道，NVIDIA暂停了部分面向小型AI Cloud的收入分成融资安排。前者说明模型、Agent入口、MaaS与Cloud的整合已经进入资产负债表；后者说明“芯片厂支持”不能代替终端客户、合同质量和独立融资能力。未来3—12个月，AI Infra的竞争单位将从GPU数量和标称Token吞吐，升级为可被长期合同覆盖、可度量Gross Profit、可通过SLA审计的生产型Token Capacity。

### Executive Summary

1. **阿里把“模型—Agent入口—Cloud—Capex”闭环写进了融资用途。** 8月26日完成的800亿港元配售中，约60%用于扩大全球计算基础设施，约40%用于超大规模AI数据中心及存储、数据库、高性能网络升级，以支持Agentic Cloud。中国Hyperscaler的竞争已不是单个模型或Coding Plan，而是用资本把Qwen、Qoder/Qwen Code、百炼、钉钉与底层AI Infra连成同一套Portfolio。
2. **GPU需求仍强，但Neocloud的资本红利开始分层。** NVIDIA Q2 FY2027 Data Center Revenue为890亿美元，同比增长117%；与此同时，可靠报道显示其暂停部分为小型AI Cloud提供信用支持、回租未售Capacity并分享收入的安排。需求景气与融资纪律可以同时成立：有长期客户合同的CoreWeave、Nebius、Lambda、Crusoe仍可扩张，依赖厂商担保和未来利用率假设的尾部玩家将面临更高资本成本。
3. **Agent入口正在从Coding和知识工作继续进入物理世界。** Anthropic发布Model Hardware Standard研究预览，让Agent通过标准化Driver与MCP操作实验室和制造设备。此类负载不是廉价Public Token API可以完整承接的，而需要长时运行、状态管理、网络隔离、审计、低延迟和故障恢复，利好Dedicated Inference、Private AI Cloud与边云协同。
4. **中国Cloud竞争开始出现“增长＋利润＋资金”三项同时验证。** 阿里最近季度AI Cloud and Compute Services Revenue为71亿美元、同比增长45%，Cloud adjusted EBITA Margin约12%；百度Q2 AI Cloud Infra Revenue为73亿元、同比增长50%，GPU Cloud Revenue同比增长283%，外部客户千帆Token Revenue增长超过9倍。大厂的优势来自入口、模型、MaaS、GPU Cloud和资本的组合，而不是单点Token低价。
5. **SenseCore应把“可融资Token产能”作为经营目标，而不是追随大厂扩Capex。** 对头部客户销售12—24个月Take-or-pay和Reserved Throughput；对年预算1,000万—8,000万元的Multi-vendor客户争取Primary Production Cloud；对地方或客户出资的国产集群提供Managed Private AI Cloud。没有最低消费、终端客户可见性和每GPU小时毛利的Token量，不应成为新增资产依据。

### 一、关键动态及影响

#### 1. 阿里：800亿港元把Agentic Cloud从产品叙事变成资本配置

**【已确认事实】** 阿里8月26日完成发行7.1亿股、规模800亿港元的配售。公司披露，净募集资金约60%（478.71亿港元）用于扩大全球计算基础设施，约40%（319.14亿港元）用于加速建设超大规模AI数据中心，并升级存储、数据库和高性能网络，以支持向Agentic Cloud架构的全面升级。[阿里配售完成公告，2026-08-26](https://www.alibabagroup.com/en-US/document-2029365886510432256)

此前8月20日披露的季度结果提供了需求与利润旁证：AI Cloud and Compute Services Revenue达到71亿美元、同比增长45%，为22个季度最高增速；AI相关产品Revenue为18亿美元，连续第12个季度三位数增长；Cloud adjusted EBITA为8.30亿美元、Margin约12%。阿里还披露真武M890已被20多个行业的650多家外部客户采用。[阿里季度业务更新，2026-08-20](https://www.alibabagroup.com/en-US/document-2027233133950140416)

**【分析判断】** 这次融资的战略含义大于资金本身：Qwen模型、Qoder/Qwen Code等Agent入口、百炼MaaS与Token Plan、钉钉企业入口以及GPU/自研芯片Capacity，开始接受同一套资本回报约束。阿里可以用应用和订阅形成需求，用模型路由控制推理成本，再用Cloud合同提高Capacity利用率。

对火山引擎、腾讯云、百度智能云及独立AI Cloud的影响不同：

- 火山引擎拥有豆包、TRAE、飞书和方舟的入口闭环，下一步需要证明外部Revenue、企业客户留存和推理Margin能否与规模匹配；
- 腾讯已用WorkBuddy、CodeBuddy、TokenHub和企微/QQ形成多入口，当前短板是公开披露的Cloud绝对规模和独立Token经济性；
- 百度已经给出GPU Cloud与千帆Token增长，但需要把Comate、DuMate、秒哒等入口更稳定地转化为订阅与Cloud Revenue；
- 独立玩家无法复制大厂资产负债表，必须用中立性、跨芯片效率、客户自有环境和专属SLA建立价值。

#### 2. NVIDIA：需求纪录与融资收紧同时出现

**【已确认事实】** NVIDIA 8月26日公布Q2 FY2027 Revenue为962亿美元，同比增长106%；Data Center Revenue为890亿美元，同比增长117%，环比增长18%；GAAP与Non-GAAP Gross Margin均为75%。Q3指引为1,080亿美元，且未计入来自中国的Data Center Compute Revenue。Vera Rubin已在CoreWeave、Google Cloud、Microsoft Azure、Oracle Cloud和Nebius等伙伴进入量产爬坡。[NVIDIA Q2 FY2027结果，2026-08-26](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-Second-Quarter-Fiscal-2027/default.aspx)

**【可信报道】** Reuters 8月27日转述WSJ称，NVIDIA暂停了部分新融资计划下的交易。该安排原拟向小型AI Cloud提供信用支持，并在其无法售出Capacity时回租算力；NVIDIA还可能分享超过某一阈值的Cloud Revenue。报道同时称，该模式仍可能调整后恢复，NVIDIA表示扩大算力可获得性的总体商业模式仍在演进。[Reuters，2026-08-27](https://www.reuters.com/business/nvidia-pauses-revenue-sharing-deals-with-ai-cloud-companies-wsj-reports-2026-08-27/)

**【分析判断】** 这不是AI算力需求转弱，而是资本市场开始区分三类Backlog：

1. 终端客户承担最低消费、期限覆盖折旧的长期合同；
2. 芯片厂、Cloud或融资方提供回购/回租支持的结构化需求；
3. 基于未来Spot价格和利用率预测的投机性Capacity。

只有第一类最接近可持续经营现金流。第二类能够加速扩张，但必须穿透审视担保、收入分成、客户限制和关联交易；第三类在GPU代际更替或融资利率上升时风险最大。

#### 3. Anthropic：Claude从Coding Agent接口继续伸向物理设备

**【已确认事实】** Anthropic 8月27日发布Model Hardware Standard（MHS）研究预览。MHS通过标准化Driver，让Agent发现并操作显微镜、液体处理器、机器人手臂等可编程设备；可使用MCP等标准协议，且设计为Model-agnostic。Anthropic称其可把部分设备集成从数周或数月压缩至数小时或数分钟，并支持全天候实验、动态调参和部分故障恢复；目前仍处研究预览与安全评估阶段。[Anthropic MHS，2026-08-27](https://www.anthropic.com/news/model-hardware-standard-research-preview)

**【分析判断】** Codex、Claude Code及中国Coding Agent正在向同一方向演进：Agent Harness开始控制浏览器、企业应用、代码环境和物理设备。其Infra需求具有四个新特征：

- 单任务持续时间更长，Token并非均匀到达；
- 工具调用、图像/传感器数据和状态存储提高非GPU成本；
- 失败会造成现实损失，因此SLA、审计和权限隔离价值上升；
- 许多负载必须靠近企业、实验室或工厂，推动Private/Edge Inference。

这会提高总Token需求，但不会平均增加每一家Token Hub的利润。入口平台控制模型路由，生产平台控制有效Token成本，缺少入口和Serving效率的纯转售层仍被压缩。

#### 4. 中国其他核心玩家：大厂Q2数据强化Portfolio差距，本周无新坐标重排

**【已确认事实／跨期对照】** 百度8月18日披露Q2 AI Cloud Infra Revenue为73亿元、同比增长50%；其中GPU Cloud Revenue同比增长283%，进一步快于Q1的184%；外部客户在千帆的Token使用Revenue同比增长超过9倍。上述业务数据来自公司内部管理账目，未经审计，应与法定财务报表口径分开。[百度Q2 2026结果](https://ir.baidu.com/news-releases/news-release-details/baidu-announces-second-quarter-2026-results/)

腾讯Q2披露Cloud Revenue同比增长low-twenties，AI需求同时带动GPU Rental、MaaS、WorkBuddy和CodeBuddy Revenue，但公司仍受Compute约束。这与阿里、百度共同确认了“入口—Token—GPU Cloud”闭环，而不是单独一项模型发布。[腾讯Q2 2026结果演示](https://static.www.tencent.com/website-2026-upload/2Q26-earnings-PPT_20260812_1800-88b183.pdf)

**【核查结果】** 本观察期内，未发现字节/火山引擎、腾讯云、百度智能云、华为云、SenseCore、并行科技、硅基流动、趋境、PPIO、无问芯穹、基流科技和清程极智发布足以改变主排序的新增经审计Revenue、可调度GPU规模、长期Capacity合同或重大融资。没有硬证据时，不用产品宣传机械调整排名。

### 二、竞争格局变化

本期维持此前中国三层坐标，以下为分析框架，不是Gartner官方排名：

- **Ceiling：** 阿里云 → 火山引擎 → 腾讯云 → 百度智能云 → 华为云
- **SenseCore Arena：** 天翼云 → SenseCore商汤大装置 → 金山云 → 并行科技 → 曙光先进计算云 → 首都在线 → UCloud
- **Chasers & Adjacent：** 硅基流动 → PPIO派欧云 → 无问芯穹 → 趋境科技 → 基流科技 → ZStack
- **AI Infra基础软件／异构效率观察：** 清程极智，以及无问芯穹、基流科技的软件栈部分

名次暂不变化，但评价权重发生三项调整：

1. **融资独立性上升。** 芯片厂供货、投资或回租可以加速起量，却不能替代终端合同和正向单位经济性。
2. **Portfolio闭环上升。** 阿里、字节、腾讯、百度能用模型、Agent/Coding入口、MaaS、GPU Cloud和企业账号互相导流；独立玩家必须证明其跨Cloud与中立价值。
3. **生产SLA上升。** Agent进入科研和物理设备后，低价Token不再足够，状态、权限、审计、故障恢复和数据位置成为采购条件。

海外坐标也维持：

- **天花板：** AWS、Microsoft Azure、Google Cloud；
- **领先Neocloud：** CoreWeave；
- **同身位/追赶：** Nebius、Lambda、Crusoe；
- **Inference Platform：** Together AI、Fireworks AI、Baseten、Lepton等。

但尾部Neocloud的估值与融资应新增一条扣分项：如果Capacity依赖芯片厂回租、担保或Revenue Share，而没有可穿透的终端Take-or-pay，应降低其可持续Backlog质量。

### 三、对GPUaaS与Inference/Token的影响

#### GPUaaS：需求继续增长，资本成本开始决定报价底线

未来3—12个月，GPUaaS不会进入统一价格走势，而会按合同与资产质量分层：

| Capacity类型 | 需求与价格 | 利润决定因素 | 主要受益者 |
|---|---|---|---|
| Frontier连续集群 | 仍稀缺、长期合同溢价 | 互联、供电、交付速度、SLA | Hyperscaler、CoreWeave、头部Neocloud |
| 生产Inference池 | 单Token降价、Reserved Throughput可溢价 | 利用率、Serving效率、峰值保障 | Managed Inference与Primary Production Cloud |
| 中型客户Multi-vendor | 价格竞争激烈，但主供应商有粘性 | 工作负载迁移成本、专家服务、账期 | SenseCore、并行科技、无问芯穹 |
| 碎片与长尾GPU | Spot价格承压 | 聚合调度、低获客成本 | 并行科技、区域Cloud、渠道 |
| 国产Private AI Cloud | 硬件价格不是唯一变量 | 适配、稳定性、Token成本、运营SLA | SenseCore及异构软件伙伴 |

NVIDIA融资安排的暂停会提高部分小型AI Cloud的Weighted Average Cost of Capital。为了覆盖更高利息和更少担保，它们要么提高GPU租价，要么接受更低资产回报，要么延后采购。结果可能不是公开Spot价格立即上涨，而是新Capacity更集中到有长期客户和低成本资本的玩家。

#### Inference/Token：利润池从“每百万Token价差”转向“Capacity合同＋任务SLA”

阿里的Agentic Cloud投入和Anthropic MHS指向同一结果：用户采购的最终对象逐渐从Token变成可完成任务的系统。未来利润更可能分成三层：

1. **入口利润：** Codex、Claude Code、Qoder、TRAE、WorkBuddy、Comate等掌握用户、席位、工作流和默认模型；
2. **生产利润：** Reserved Capacity、Dedicated Endpoint、KV Cache、批处理、异构调度与低延迟Serving；
3. **治理与集成利润：** Private Deployment、工具/设备连接、权限、安全、审计和SRE。

纯Public API转售位于中间，最容易被Hyperscaler的Token Plan和模型公司的直销压缩。硅基流动、趋境、PPIO等Token Hub要守住利润，必须扩大Dedicated Inference、跨芯片优化和企业私有化占比，并让客户为SLA与中立路由付费。

对大模型公司的传导同样两面：Agent入口带来更大调用量，但Qwen、Doubao、Hy、文心、GPT与Claude背后的平台会通过路由和套餐压低外部模型采购价。只有拥有强自有入口，或在特定任务完成率上不可替代的模型，才能保留Token溢价。

### 四、对SenseCore的具体传导

#### 1. 不追逐阿里的Capex绝对规模，追逐可融资的合同质量

SenseCore无法也不需要复制800亿港元融资。它更应把每一批新增Capacity对应到：

- 12—24个月Take-or-pay；
- 覆盖设备折旧与资金成本的最低单价；
- 可验证终端客户，而非多层转售；
- 明确的SLA、违约责任和峰值规则；
- 每GPU小时Risk-adjusted Gross Profit。

若依赖伙伴融资，应保留调度、Serving、客户合同和SLA数据，避免变成只承担运维责任的底层资源方。

#### 2. 中型Multi-vendor客户仍是最现实主战场

对年GPU/Inference预算约1,000万—8,000万元的客户，FastCore/SenseCore、并行科技、无问芯穹等共同入围是常态。SenseCore不应追求100%份额，而应争取：

- 50%—60%的Primary Vendor份额；
- 核心生产Inference与高SLA训练；
- 3—12个月Reserved Capacity；
- 模型部署、性能优化和SRE附加收入。

并行科技更容易获得弹性资源与长尾工作负载，无问芯穹更容易获得异构与国产迁移，SenseCore应占据最难迁移、最影响客户Revenue的Production Pool。

#### 3. 把Agent工作负载产品化为“基线＋峰值＋治理”

建议将产品拆为：

- 基线Reserved Throughput或最低月度消费；
- 峰值按Token/GPU秒计费，并分层SLA；
- 长任务的状态保存、Checkpoint、故障恢复与可观测性；
- 工具、数据和设备连接的专属网络及审计；
- 国产GPU适配、量化与Serving优化单独收费。

这比单纯报每百万Token价格更能承接Coding、企业Agent和未来物理设备工作流，也更容易形成可融资现金流。

#### 4. 对大厂保持“需求外溢＋中立第二Cloud”的位置

阿里、字节、腾讯和百度的自有入口会优先消化内部Cloud。SenseCore可争取的不是替代其主Cloud，而是：

- 模型公司不愿被单一Hyperscaler锁定的中立Capacity；
- 大厂或大型企业的Overflow、专项集群和国产化池；
- Token Hub背后的Wholesale Inference；
- 客户自出CAPEX、SenseCore负责设计运营的Managed Private AI Cloud。

### 五、清程极智固定观察

**【核查结果】** 本周未发现清程极智在赤兔Chitu推理引擎、八卦炉训练与异构系统、国产芯片/主流模型适配、开源采用、标杆客户、可验证Revenue或长期Capacity合同方面出现新的实质披露。

因此维持原定位：

- 归入**AI Infra基础软件／异构算力效率层**；
- 主要与无问芯穹、基流科技等软件栈玩家比较；
- 不因软件能力推断其拥有Cloud Revenue或GPU资源；
- 只有出现可验证Cloud收入、可调度算力规模或长期容量合同后，才评估进入GPU Cloud竞争序列。

### 六、未来观察指标及风险

1. **阿里资金落地：** 800亿港元中实际进入GPU/自研芯片、AIDC、电力网络与Cloud软件的比例、投产时间、外部客户利用率和增量EBITA。
2. **Agent入口到Cloud转化：** Qoder/Qwen Code、TRAE、WorkBuddy/CodeBuddy、Comate，以及Codex、Claude Code的企业席位、任务完成率、平均调用成本和Reserved Capacity采购。
3. **Neocloud融资质量：** 芯片厂担保、回租、Revenue Share和关联采购占比；剔除这些安排后的终端Backlog与经营现金流。
4. **NVIDIA供需：** Vera Rubin爬坡、NVIDIA Q3指引兑现，以及未计入中国Data Center Compute Revenue对国内GPU供给和国产替代的实际影响。
5. **百度与腾讯闭环：** 百度GPU Cloud增长的绝对Revenue与Margin、千帆外部Token客户留存；腾讯Cloud low-twenties增长能否在Compute约束缓解后延续。
6. **SenseCore经营质量：** Take-or-pay覆盖率、Top 1/Top 3集中度、每GPU小时Gross Profit、GPUaaS与Inference池互转时间、国产集群有效Token成本。
7. **物理Agent负载：** MHS等标准从Research Preview进入生产后，设备控制的边缘部署、网络隔离、责任边界和保险成本。

### 主要风险与口径提示

- 阿里募集资金用途是公司计划，不等于资金已经形成投产Capacity或Revenue；后续需跟踪实际Capex、上线时间与利用率。
- NVIDIA融资暂停来自Reuters转述WSJ的报道，不是公司监管文件；计划可能调整或重新启动，不能推断为AI需求转弱。
- NVIDIA Data Center Revenue包括Hyperscaler、Neocloud、企业及网络等多类需求，不能直接等同于GPUaaS市场规模。
- 百度AI Cloud Infra、GPU Cloud与Token增长来自内部管理口径且未经审计；同比增速不能替代绝对GPU Cloud Revenue与Gross Margin。
- Anthropic MHS仍是Research Preview；从实验室样例到大规模生产会受到安全、合规、设备协议和责任归属限制。
- 本文竞争坐标为分析判断，不是Gartner官方Magic Quadrant或Market Share结论。

### 主要来源

- [阿里：完成800亿港元配售及资金用途](https://www.alibabagroup.com/en-US/document-2029365886510432256)
- [阿里：AI Cloud and Compute Services季度更新](https://www.alibabagroup.com/en-US/document-2027233133950140416)
- [NVIDIA Q2 FY2027财务结果](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-Second-Quarter-Fiscal-2027/default.aspx)
- [Reuters：NVIDIA暂停部分AI Cloud收入分成融资安排](https://www.reuters.com/business/nvidia-pauses-revenue-sharing-deals-with-ai-cloud-companies-wsj-reports-2026-08-27/)
- [Anthropic：Model Hardware Standard研究预览](https://www.anthropic.com/news/model-hardware-standard-research-preview)
- [百度Q2 2026结果](https://ir.baidu.com/news-releases/news-release-details/baidu-announces-second-quarter-2026-results/)
- [腾讯Q2 2026结果演示](https://static.www.tencent.com/website-2026-upload/2Q26-earnings-PPT_20260812_1800-88b183.pdf)

## 2026-08-21｜Agent工作台吞下Token入口：AI Infra竞争从API转向任务闭环

**观察区间：2026-08-15—2026-08-21**  
**本期主线：** 本周最重要的变化不是又发布了一个模型，而是Agent入口开始被做成可订阅、可路由、可连接企业数据和可直接承载交付物的“工作操作系统”。阿里云用Coding Plan把多模型、主流Coding Agent和固定月费接在一起；OpenAI把Codex从Coding扩到分析、投研、运营和可分享应用；腾讯Q2数据则首次提供了中国市场“入口增长—Token付费—Cloud增量收入”的财务旁证。对AI Infra而言，竞争单位正在从卡时和每百万Token单价，升级为每个任务、每个席位和每条工作流的风险调整后毛利。

### Executive Summary

1. **Agent入口正成为新的Token分发层，但不是简单的API换皮。** 8月17日更新的阿里云Coding Plan以固定月费聚合千问、GLM、Kimi、MiniMax，并兼容Claude Code、Codex、Cursor、Qwen Code、Qoder等工具；8月18日OpenAI又把Codex扩展至分析、运营、研究、投资等非开发工作。谁掌握入口，谁就能决定模型路由、Token预算和Cloud结算。
2. **腾讯Q2给出了目前国内最清楚的商业闭环证据，同时证明AI尚未进入轻松收割利润阶段。** Hy3日均Token使用约为preview阶段的7倍，WorkBuddy用户已通过订阅和充值购买Token，Cloud侧也披露MaaS/API/算力需求带来增量Revenue；但若剔除AI产品投入，其Non-IFRS经营利润增速本可由9%提高至19%，说明入口、模型与Infra仍处重投入期。
3. **海外Neocloud正在从“卖GPU”升级为“Capacity + Token Factory”，但资产与融资压力没有消失。** CoreWeave Q2 Revenue为25.75亿美元、Backlog约1,040亿美元，但Adjusted operating margin由16%降至5%，净利息费用达6.40亿美元；Nebius披露生产Inference工作负载Q2环比超过3倍，并开始用伙伴出资的Asset-light Capacity降低扩张资本负担。
4. **未来3—12个月，GPUaaS不会被Token取代，而会与Reserved Inference形成同一张资产负债表上的两个利润池。** Agent工作负载带来多步骤、长上下文和突发调用，增加总算力需求；与此同时，入口平台会压低上游Token采购价并要求更强弹性。裸卡价格承压，高SLA连续集群、Provisioned Throughput和可按需回切的推理池将获得溢价。
5. **SenseCore的最优位置不是长尾Public API，而是Primary Production Cloud与Wholesale Inference。** 它应以头部模型公司、Token Hub和中型AI企业为Anchor客户，用最低消费、Reserved Capacity、Dedicated Endpoint和国产异构优化锁定负载；本周SenseCore及清程极智均没有足以改变AI Infra竞争坐标的新增硬证据。

### 一、关键动态及影响

#### 1. 阿里云Coding Plan：把多模型和Coding Agent变成订阅制Token分发

**【已确认事实】** 阿里云官方文档于8月17日更新Coding Plan：Pro套餐为人民币200元/月，聚合千问、GLM、Kimi、MiniMax等模型，每5小时6,000次、每周45,000次、每月90,000次请求；支持OpenAI及Anthropic兼容协议，并可接入Claude Code、Codex、Cursor、Qwen Code、Qoder等工具。Coding Plan的Key与百炼按量API Key相互独立，且明确禁止用于非交互式批量API调用。[阿里云Coding Plan，更新于2026-08-17](https://help.aliyun.com/zh/model-studio/coding-plan)

这几条限制揭示了真实产品设计：

- 固定订阅锁定的是**交互式Agent入口**，不是无上限的廉价Inference；
- “请求次数”而非Token数对外呈现，平台在后台吸收上下文长度、模型差异、缓存和路由复杂度；
- 多模型不是单纯丰富SKU，而是成本控制工具：简单任务可以路由至低成本模型，困难任务才调用高能力模型；
- OpenAI/Anthropic兼容协议降低迁移成本，也让百炼更接近中立Token Hub，而不仅是Qwen的自营渠道。

**【分析判断】** 阿里正在把Cloud消费包装成开发者席位订阅。用户买的是“把任务做完”的预算确定性；阿里保留模型选择权与单位任务成本差。对硅基流动、趋境、PPIO等独立Token Hub而言，Hyperscaler的竞争已经从API价格延伸到分发入口、账号体系和包月预算。

#### 2. OpenAI Codex：Coding Agent开始变成通用工作的Cloud前端

**【已确认事实】** 8月18日，OpenAI发布Codex面向不同角色、工具和工作流的新能力，包括角色化Plugins、Annotations以及可生成并分享互动网站和应用的Sites预览。OpenAI披露Codex周活用户超过500万，非开发者已约占20%，且增速超过开发者的3倍。[OpenAI，2026-08-18](https://openai.com/index/codex-for-every-role-tool-workflow/)

这意味着Coding Agent的边界正发生两次扩张：

1. 从补全代码扩到执行完整软件工程任务；
2. 再从软件工程扩到研究、分析、运营、设计和管理交付物。

**【分析判断】** Coding只是最早出现高频、可验证结果的Agent场景。随着Agent能连接企业数据、调用工具并生成可交付结果，Token消耗会从“用户问了多少次”变成“任务链包含多少步”。单个活跃用户可能触发检索、规划、代码执行、模型评估和文件生成等多轮调用，因此Infra需求增长可以显著快于Seat增长。

对中国大厂的参照非常直接：

| 玩家 | 当前入口 | 模型/路由 | Cloud结算闭环 | 未来3—12个月关键变量 |
|---|---|---|---|---|
| 阿里 | Qoder、Qwen Code及第三方Coding工具 | Qwen + GLM/Kimi/MiniMax | 百炼Coding Plan/Token Plan/PAI | 订阅留存、请求实际成本、企业席位采购 |
| 字节 | TRAE、豆包、飞书、Coze | Doubao/Seed + 方舟模型市场 | 火山方舟、Coding Plan、企业GTM | 飞书工作流能否转化为外部Token与Cloud消费 |
| 腾讯 | WorkBuddy、CodeBuddy、企微/QQ入口 | Hy3 + 多模型TokenHub | Credits、订阅充值、腾讯云MaaS/API | 使用增长能否持续覆盖模型与Capex投入 |
| 百度 | Comate、搜索/文心、千帆Agent | 文心 + 千帆多模型 | 千帆MaaS、企业项目和Cloud | 高频入口能否形成标准订阅而非项目交付 |
| OpenAI | Codex、ChatGPT Work | GPT-5.6系列及路由 | 订阅、Credits、API和企业工作区 | 非开发者任务完成率与单位任务毛利 |
| Anthropic | Claude Code、Claude Enterprise | Claude模型系列 | 订阅、API及合作Cloud | 企业治理、工具连接和高端任务溢价 |

#### 3. 腾讯Q2：闭环成立，但AI利润池仍在建设期

**【已确认事实】** 腾讯8月12日公布Q2结果：Revenue为2,047.9亿元，同比增长11%；Non-IFRS经营利润756.4亿元，同比增长9%。腾讯同时披露，若剔除AI产品相关投入，Non-IFRS经营利润同比增速将为19%；研发支出272.8亿元，同比增长35%，Capex为527.8亿元，同比增长176%、环比增长65%。[腾讯2026年Q2业绩公告](https://www.tencent.com/wp-content/uploads/2026/08/%E8%85%BE%E8%AE%AF%E5%85%AC%E5%B8%83%E4%BA%8C%E9%9B%B6%E4%BA%8C%E5%85%AD%E5%B9%B4%E7%AC%AC%E4%BA%8C%E5%AD%A3%E4%B8%9A%E7%BB%A9.pdf)

腾讯进一步披露：

- Hy3正式版推出后，全渠道日均Token使用量约为preview阶段的7倍；
- WorkBuddy实现快速用户增长和健康留存，用户通过订阅和充值购买Token的付费意愿较强；
- WorkBuddy和CodeBuddy出现突破性使用增长；
- Cloud侧AI需求推动算力、MaaS和API调用，并贡献增量Revenue。

**【分析判断】** 这是目前国内较少见的“产品入口—Token付费—Cloud收入”连续证据，但不能误读为AI已经高利润。恰恰相反，模型训练、推理Capacity和产品补贴正在吞噬短期利润。未来赢家不是Token量最大者，而是能在任务完成率、用户付费和推理成本之间形成正向单位经济性的玩家。

#### 4. 本周中国其他玩家：产品有变化，AI Infra坐标暂无重排

**【已确认事实】** 商汤8月21日发布并开源SenseNova U1.5 Lite正式版，强调原生4K视觉生成、复杂指令和真实视觉交付。[商汤新闻中心，2026-08-21](https://www.sensetime.com/cn/news)

**【口径判断】** 该发布属于模型与上层应用能力，不属于本系列对SenseCore的窄口径——GPU IaaS/MaaS、Token Inference、部署及专家服务——因此不据此上调SenseCore在Cloud AI Infrastructure坐标中的位置。它可能增加集团内部推理需求，但在没有外部付费Token、Capacity合同或Infra Revenue披露前，只能视为潜在需求源。

**【核查结果】** 本观察期内，火山引擎、百度智能云、华为云、SenseCore、并行科技、无问芯穹、硅基流动、趋境、基流科技与清程极智，未发现足以改变主排名的新增官方产能、长期合同、融资或经审计收入披露。没有实质变化不等于业务停滞，而是本周不以产品宣传代替商业证据。

### 二、海外Neocloud：Inference起量，资本纪律成为第二战场

#### 1. CoreWeave：需求确定性极强，财务成本同样真实

**【已确认事实】** CoreWeave 8月11日公布Q2 Revenue 25.75亿美元，同比增长112%；Revenue Backlog约1,040亿美元，且不含Q3初新增的超过250亿美元客户承诺。Adjusted EBITDA为15.10亿美元、Margin 59%，但Adjusted operating income仅1.28亿美元、Margin由上年同期16%降至5%；净利息费用为6.40亿美元，Net loss为6.26亿美元。[CoreWeave Q2官方业绩](https://investors.coreweave.com/news/news-details/2026/CoreWeave-Reports-Strong-Second-Quarter-2026-Results/default.aspx)

**【分析判断】** CoreWeave证明了大规模GPU Capacity可以获得长期Backlog，却也说明不能用EBITDA替代资产回报。GPU折旧、融资利息、客户集中和建设兑现速度决定最终利润。对中国独立AI Cloud的启示是：签下长期合同只是第一步，合同价格能否覆盖资金成本、设备残值和SLA责任才是核心。

#### 2. Nebius：Token Factory成为增长层，并尝试降低资产负担

**【已确认事实】** Nebius在Q2股东信中披露，生产Inference工作负载环比超过3倍；Agentic Search、Coding和面向客户的Agent占比上升，单个任务会触发多次模型调用。公司还提出伙伴出资的Asset-light Capacity模式：伙伴持有AI基础设施资产，Nebius提供系统架构、Cloud Platform、服务软件和GTM，以较低资本投入获得平台Revenue。[Nebius Q2股东信，2026-08-12](https://assets.nebius.com/assets/a6ecfd85-a6cb-4967-8ef7-9a25bd261f9c/SHLQ226.pdf?cache-buster=2026-08-12T11%3A54%3A46.695Z)

**【分析判断】** 海外Neocloud的下一阶段不是从重资产突然变轻，而是出现三种Capacity并存：

- 自有数据中心：控制力最高，资本最重；
- Colocation + 自持GPU：部署较快，仍承担硬件融资；
- Partner-financed Capacity：资本更轻，但需要以软件、架构和GTM证明平台不可替代。

这与SenseCore未来可能联合地方算力、运营商机房和国产芯片伙伴的方向高度相关：真正的“轻资产化”不是简单外采卡，而是保留调度、Serving、客户合同和SLA控制权。

### 三、竞争格局变化

本期不调整此前中国三层排序，但细分赛道的权重发生变化。以下为分析坐标，不是Gartner官方排名。

- **Ceiling：** 阿里云 → 火山引擎 → 腾讯云 → 百度智能云 → 华为云
- **SenseCore Arena：** 天翼云 → SenseCore商汤大装置 → 金山云 → 并行科技 → 曙光先进计算云 → 首都在线 → UCloud
- **Chasers & Adjacent：** 硅基流动 → PPIO派欧云 → 无问芯穹 → 趋境科技 → 基流科技 → ZStack
- **AI Infra基础软件／异构效率观察：** 清程极智，以及无问芯穹、基流科技的软件栈部分

本周变化不在横向名次，而在三个纵向权重：

1. **入口与分发权重上升。** 阿里、腾讯、字节能够用订阅、企业账号和Agent工作流锁住需求；独立Token Hub必须强化中立路由、跨芯片效率和Dedicated Inference。
2. **Provisioned Throughput权重上升。** Agent流量有基线也有突发，单纯按卡时或按Token零售都难同时保证利用率与SLA。
3. **资本效率权重上升。** CoreWeave的利息与经营利润率、Nebius的伙伴融资模式，都要求在“资源规模”之外评估资金成本和合同质量。

海外坐标同样保持：

- **天花板：** AWS、Microsoft Azure、Google Cloud；
- **领先Neocloud：** CoreWeave；
- **同身位/追赶目标：** Nebius、Lambda、Crusoe；
- **Inference Platform：** Together AI、Fireworks AI、Baseten、Lepton等。

### 四、对GPUaaS与Inference/Token的影响

#### GPUaaS：不会消失，但“裸卡”在价值链中的位置继续下沉

未来3—12个月的核心变化是需求分层，而不是全市场统一涨跌：

| 需求 | 采购方式 | 价格趋势 | 最有利玩家 |
|---|---|---|---|
| Frontier训练与超大规模推理 | 长期Dedicated Cluster | 连续大集群仍有溢价 | Hyperscaler、CoreWeave、SenseCore头部资源池 |
| 稳定生产Inference | Reserved Capacity / Provisioned Throughput | 单Token降价，但SLA与吞吐可溢价 | Managed Inference平台 |
| Fine-tuning、Batch和成熟模型 | 包年GPU或弹性GPUaaS | 按代际与利用率分化 | 有成熟GPU池和调度能力的AI Cloud |
| 测试、科研及碎片负载 | Spot/按卡时 | 竞争最激烈 | 聚合云、渠道和区域资源 |
| 国产化Private Cloud | Capacity + 迁移优化 + 运维 | 软件和服务决定总价 | SenseCore、无问芯穹及异构软件伙伴 |

**结论：** GPU资源脱销只说明某些型号、连续规模和时间窗口稀缺；它不保证所有GPU池都有高毛利。Agent入口扩大总需求，但Hyperscaler会优先内部消化，传给独立AI Cloud的是峰值、第二供应商、国产化和中立Capacity需求。

#### Inference/Token：量增长确定，利润向两端集中

利润更可能向以下两端集中：

- **上端入口：** Codex、Claude Code、WorkBuddy、Qoder、TRAE等控制用户、订阅和默认路由；
- **下端高效生产：** 掌握连续Capacity、Serving优化、KV Cache、调度和SLA的Managed Inference供应商。

中间的纯Token转售最容易被压缩。因为模型价格持续下降，入口平台可以用多模型路由和未使用额度吸收价差；Infra供应商则可用批处理、量化和高利用率降低成本。缺少入口又缺少成本优势的平台只能卷价格。

对大型模型公司和Token Hub的传导是：

1. Kimi、智谱、DeepSeek等模型公司会获得更多Agent渠道流量，但也被平台要求更低价格、更稳定SLA和更快模型上新；
2. 硅基流动、趋境、PPIO等中立Token Hub仍有多模型与跨芯片价值，但需要从Public API扩到Dedicated Endpoint、企业私有化和路由优化；
3. 上游AI Cloud将收到更大但更集中的订单，合同往往附带弹性、峰值保障和单位Token持续降本要求；
4. 没有最低消费的纯按量Token合同，不足以支持重资产供应商大规模迁移GPU池。

### 五、对SenseCore的具体传导

#### 1. 定位：Primary Production Cloud，而不是大厂入口的缩小版

SenseCore不需要复制豆包、WorkBuddy或Codex的2C/长尾分发。其核心客户应继续是：

- **Anchor层（Inference Capacity的55%—65%）：** 头部模型公司与大型Token Hub。销售12—24个月Take-or-pay、Dedicated Endpoint、Reserved Throughput和超额Token；
- **Growth层（25%—35%）：** 年GPU/Inference预算约1,000万—8,000万元的AI企业、Coding/搜索/多模态Agent和垂直模型公司。目标是在Multi-vendor结构中拿到50%—60%的Primary Vendor份额；
- **Ecosystem层（不超过10%）：** 长尾开发者及小B，由硅基流动、趋境、PPIO等渠道承接，SenseCore只做幕后Wholesale Capacity。

#### 2. 产品：用“基线预留 + 峰值弹性”承接Agent负载

Agent流量具有稳定席位基线和任务突发两种属性，建议合同拆成：

- 基础Reserved Capacity或最低月度消费，覆盖固定资产和基线利用率；
- 峰值按Token或GPU秒计费，并设置SLA分层；
- 模型切换、量化、国产GPU迁移及Serving优化单独收费；
- 允许GPUaaS与Inference池在可控时间内双向切换；
- 以**Risk-adjusted Gross Profit per GPU Hour**决定迁卡，而不是以Token Volume决定。

#### 3. GTM：把阿里/腾讯/字节视为需求塑造者，而不是逐单硬碰的对象

大厂Agent入口会教育市场、形成企业预算，也会内部消化高价值流量。SenseCore更可行的GTM是：

- 向不愿被单一Hyperscaler锁定的模型公司和企业提供中立Capacity；
- 进入Multi-cloud架构，争取Primary Production工作负载而非全部预算；
- 与Token Hub形成“前台分发—后台产能”的Wholesale关系；
- 在国产化项目中把芯片适配、集群稳定性和有效Token成本打包，而非只报价卡时；
- 对京东、小米等超大型互联网客户，接受自己更可能是专项集群或Secondary Vendor，而不是综合Cloud主供应商。

#### 4. 本周SenseCore信号：模型增强不等于Infra Revenue增强

SenseNova U1.5 Lite正式版可能提升内部多模态推理需求，也可作为Token Plan的新供给。但对SenseCore窄口径，至少要看到以下任一硬指标才上调判断：

- 外部付费Token或Reserved Inference Revenue；
- 长期Capacity合同及最低消费；
- 推理池GPU数量、利用率和单位Token成本；
- 国产万卡集群的实际投产、客户与SLA；
- GPUaaS转Inference后的Gross Profit改善。

### 六、清程极智固定观察

**【核查结果】** 本周未发现清程极智在Cloud Revenue、可调度算力规模、长期Capacity合同、标杆客户或标准化License方面有新的可验证披露。

因此维持：

- 分类为**AI Infra基础软件／异构算力效率层**；
- 重点看赤兔Chitu推理引擎、八卦炉训练系统、国产芯片适配、Token生成效率、开源采用和生产级客户；
- 与无问芯穹、基流科技的软件栈比较；
- 不进入Neocloud或GPU Cloud排名，直至出现可验证的Cloud收入、调度规模或长期容量合同。

### 七、未来观察指标

1. **Agent入口经济性：** 阿里Coding Plan、腾讯WorkBuddy/CodeBuddy、火山TRAE/Coding Plan的付费用户、续费率、实际请求成本和未使用额度。
2. **入口到Cloud转化：** Token增长是否对应MaaS/API/Capacity Revenue，而不只是免费或内部调用。
3. **SenseCore Inference：** Reserved Capacity覆盖率、Take-or-pay比例、每GPU小时Gross Profit、Top 1/Top 3客户集中度。
4. **GPU池可逆性：** GPUaaS与Inference池互转所需时间、软件改造成本及峰值SLA。
5. **国产GPU有效产能：** 同模型、同质量、同SLO下的每百万有效Token全成本，不使用峰值PFlops替代。
6. **CoreWeave资本质量：** Backlog兑现、利息费用、Adjusted operating margin、客户集中及Capex融资成本。
7. **Nebius模式：** Partner-financed Capacity占比、Token Factory Revenue/毛利及Inference工作负载增速。
8. **独立Token Hub：** 硅基流动、趋境、PPIO的Dedicated Inference、企业客户留存和Public API Gross Margin。
9. **清程极智：** 生产级大集群、标准License、付费客户和可审计Revenue。
10. **竞争坐标触发器：** 只有长期合同、可用Capacity、可验证收入/毛利或大规模生产SLA发生变化，才调整主排名。

### 八、风险与待验证口径

- 腾讯的Token增长和用户付费来自公司披露，但未单独披露WorkBuddy、CodeBuddy、MaaS或AI Cloud Revenue及Gross Margin。
- “若剔除AI产品投入”的利润增速是管理层提供的补充口径，不等同于一个独立AI业务分部的损益。
- 阿里Coding Plan按请求次数限制；不同任务可能消耗5—30次以上调用，不能将套餐请求上限直接换算为Token或成本。
- OpenAI披露的Codex用户与角色结构属于公司运营数据，不能直接推算API Revenue或底层GPU需求。
- CoreWeave Backlog包含需满足交付与可用性条件的未来承诺，不等同于已确认Revenue；Adjusted EBITDA也未反映全部折旧和利息负担。
- Nebius的Inference“超过3倍”是工作负载指标而非Revenue增幅，Asset-light模式仍需验证合同控制权、伙伴资本成本与实际毛利。
- SenseCore官网产品、GPU和算力指标为公司披露；窄口径AI Cloud Revenue、GPUaaS/Token收入及Gross Margin仍未单独公开。
- 本期中国竞争排序为研究框架，不是Gartner官方Magic Quadrant，也不是审计市场份额排名。

### 本期结论

**Agent正在从模型的“应用层”变成AI Infra的需求操作系统。** 它把Seat、工作流、模型路由、Token和Cloud结算连成闭环：总Token需求会增长，但价格权与用户关系更集中在入口平台；上游只有长期Capacity、Serving效率和生产SLA能够保留利润。

对SenseCore而言，最关键的不是追逐所有Agent入口，而是把入口制造的需求转成可融资、可调度、可盈利的长期生产负载：GPUaaS守住资产利用率，Reserved Inference提高单位GPU贡献，Token Hub负责长尾分发，SenseCore争取成为核心客户的Primary Production Cloud。

### 主要来源

- [阿里云：Coding Plan概述（8月17日更新）](https://help.aliyun.com/zh/model-studio/coding-plan)
- [OpenAI：Codex for every role, tool, and workflow（8月18日）](https://openai.com/index/codex-for-every-role-tool-workflow/)
- [腾讯：2026年第二季度业绩公告（8月12日）](https://www.tencent.com/wp-content/uploads/2026/08/%E8%85%BE%E8%AE%AF%E5%85%AC%E5%B8%83%E4%BA%8C%E9%9B%B6%E4%BA%8C%E5%85%AD%E5%B9%B4%E7%AC%AC%E4%BA%8C%E5%AD%A3%E4%B8%9A%E7%BB%A9.pdf)
- [CoreWeave：2026年第二季度业绩（8月11日）](https://investors.coreweave.com/news/news-details/2026/CoreWeave-Reports-Strong-Second-Quarter-2026-Results/default.aspx)
- [Nebius：2026年第二季度股东信（8月12日）](https://assets.nebius.com/assets/a6ecfd85-a6cb-4967-8ef7-9a25bd261f9c/SHLQ226.pdf?cache-buster=2026-08-12T11%3A54%3A46.695Z)
- [商汤新闻中心：SenseNova U1.5 Lite（8月21日）](https://www.sensetime.com/cn/news)
- [SenseCore官网：AI Cloud产品与能力](https://www.sensecore.cn/)

---

## 2026-08-14｜旧GPU续命、Managed Inference起量：AI Cloud进入双利润池阶段

**观察区间：2026-08-08—2026-08-14**  
**本期主线：** GPU Capacity没有被Token取代。海外CoreWeave同时验证了旧GPU长期需求和Managed Inference增量；国内SenseCore、并行科技及大厂Agent/Coding入口正在形成“底层Capacity + 上层Token分发”的双层竞争。

### Executive Summary

1. **GPUaaS仍是现金流底座，Inference是增长更快但规模更小的第二利润池。** CoreWeave 2026年Q2 Revenue达到25.8亿美元、Revenue Backlog达到1,042亿美元；与此同时，其Managed Inference年化Revenue run-rate约1亿美元。后者增长很快，但只相当于单季Cloud Revenue的约1%，尚不足以替代GPU Capacity。
2. **旧GPU的经济寿命正在被电力约束和软件生态延长。** CoreWeave披露A100合同已签至2029年。最新GPU需要更高机柜密度、液冷和电力改造，并不会自动替代现有A100/H系列资源。这对中国存量NVIDIA GPU和国产GPU分层运营都是正面信号。
3. **Agent和Coding产品正在成为预付费Token分发层。** 腾讯云将CodeBuddy、WorkBuddy和CloudAgent装进统一企业账号及Credits体系；Codex、Claude Code也通过订阅、账号和Enterprise工作流绑定消费。未来模型和Token的实际购买者越来越可能是Agent入口，而不是直接调用API的开发者。
4. **中国独立AI Cloud的充分竞争区间，是年预算约1,000万—8,000万元的中型客户。** SenseCore、并行科技、无问芯穹可能同时进入Vendor List；客户初期平均分配，稳定后通常会形成Primary Vendor、Secondary Vendor和战术供应商。SenseCore的目标不应是消灭Multi-vendor，而是占据核心生产工作负载。
5. **SenseCore 2.0与Token Plan把战略方向说清了，但下一步必须证明Revenue质量。** 官网已展示Region级互联、训推一体、国产异构算力、ECS及Token Plan。真正需要验证的是付费Token、Reserved Capacity、Gross Margin和客户最低消费，而不是产品名称或Token吞吐量。

### 一、关键动态：CoreWeave第一次同时证明两种生意成立

#### 1. GPU Cloud需求仍受供给约束

**【已确认事实】** 8月11日，CoreWeave公布2026年Q2 Revenue 25.8亿美元；Reuters报道其Revenue Backlog达到1,042亿美元，2026年Capex指引上调至350亿—390亿美元，并在Q3初新增超过250亿美元客户承诺。[Reuters，2026-08-11](https://www.reuters.com/technology/coreweave-edges-past-quarterly-revenue-estimates-2026-08-11/)

**【可信报道】** CoreWeave管理层在业绩会上表示，公司已经签署延续至2029年的A100合同。A100系统功率密度更低、基础设施成熟，在大量训练、Fine-tuning、Batch Inference和非前沿任务上仍有经济价值。[Tom's Hardware，2026-08-13](https://www.tomshardware.com/tech-industry/coreweave-ceo-mike-intrator-says-it-has-signed-an-a100-contract-running-into-2029)

**影响：** AI Infra不是每一代GPU整体替换上一代，而是形成梯次资源池：

| 资源层 | 典型工作负载 | 商业模式 |
|---|---|---|
| 最新高密度GPU | Frontier Training、超大模型Inference、低Latency高并发 | 长期Dedicated Capacity、高SLA、高单价 |
| A100/H系列等成熟GPU | Fine-tuning、标准训练、Batch Inference、稳定生产负载 | Reserved GPU、包年包月、折旧后高现金贡献 |
| 国产及多代际异构资源 | Private Deployment、政企、成本敏感任务 | 迁移服务+Capacity+软件优化 |
| 碎片与区域资源 | 测试、科研、短时弹性、非关键任务 | Spot、渠道分销、按卡时 |

这对SenseCore的直接含义是：不要因为向Inference倾斜，就把GPUaaS视为需要退出的旧业务。更优策略是用Serving优化让存量资源产生更高收入，同时保留长期GPU合同作为利用率底座。

#### 2. Managed Inference开始起量，但尚未成为主Revenue

**【可信报道】** MarketWatch转述CoreWeave业绩信息称，其Managed Inference已从一个季度前约100万美元规模增长到约1亿美元年化Revenue run-rate；新增客户包括量化及金融交易机构Flow Traders和IMC。[MarketWatch，2026-08-12](https://www.marketwatch.com/story/coreweaves-stock-soars-as-earnings-show-major-ai-momentum-d3a5bede)

这里有两个重要信号：

- **Inference确实能从GPU Cloud里长出独立产品线。** 客户购买的不再只是GPU，而是部署、扩缩容、SLO和吞吐。
- **规模关系仍需冷静。** 1亿美元年化约等于每季度2,500万美元，对比CoreWeave Q2 25.8亿美元Revenue，仍约为1%。GPU Capacity目前仍是绝对主体。

量化机构进入客户名单，也进一步验证了此前讨论：量化私募不一定都自建数据中心，但正在成为AI Cloud的直接大客户。它们首先购买的是可控Capacity、研究训练环境和Private Inference，而不一定是面向公众的Token API。

### 二、大厂入口：Token购买行为被产品订阅重新包装

#### 1. 腾讯把Coding、办公Agent与CloudAgent放入同一Credits体系

**【已确认事实】** 腾讯云公告显示，企业账号可以同时使用CodeBuddy和WorkBuddy，并新增CloudAgent能力；企业套餐通过License和Credits计费，相关首月Credits赠送活动于8月14日结束。[腾讯云官方公告](https://cloud.tencent.cn/announce/detail/2270)

这不是简单的SaaS打包。它意味着：

1. 企业先购买Seat和Credits，而不是先选择底层模型；
2. 腾讯在后台决定模型路由、Token成本和Cloud结算；
3. Coding、办公和企业Agent共享同一个商业入口；
4. 模型价格下降不一定直接传导给终端客户，价差可能被产品层吸收。

#### 2. Codex与Claude Code提供了全球参照

OpenAI在6月披露Codex周活跃用户超过500万，其中约20%为非开发者；产品已从Coding扩展到研究、数据分析、文档和工作流，并通过Plugins、Sites和Annotations连接企业工具。[OpenAI官方](https://openai.com/index/codex-for-every-role-tool-workflow/)

Claude Code则与Claude Pro/Max订阅统一，用户以20美元、100美元或200美元月度计划获得产品与Coding能力，而非逐次购买Token。[Anthropic帮助中心](https://support.anthropic.com/pt/articles/11145838-usando-o-claude-code-com-seu-plano-pro-ou-max)

**【分析判断】** Coding Agent的战略价值，不只是多消耗Token，而是创造了高频、可订阅、能自然调用Cloud工具的生产入口。未来3—12个月，中国大厂会继续复制三种组合：

| 大厂 | 入口组合 | 对AI Infra的含义 |
|---|---|---|
| 字节跳动 | 豆包/飞书/Coze/TRAE + 火山方舟 | 消费、办公和开发场景把Token需求汇入火山引擎 |
| 阿里 | Qwen/Coding工具 + 百炼/PAI/阿里云 | 模型、开发者、Enterprise Cloud和计费闭环最完整 |
| 腾讯 | CodeBuddy/WorkBuddy/CloudAgent + 腾讯云 | 以企业账号、Credits和专有Cloud切入 |
| 百度 | 搜索/文心/Agent + 千帆/百度智能云 | 搜索与知识组件有入口优势，但本周无重大Infra新品 |
| 华为 | 行业Agent + ModelArts/昇腾/混合云 | 国产芯片和政企Private Deployment占优 |

**本周核查结果：** 除腾讯套餐在8月14日结束促销窗口外，字节、阿里、百度没有发现足以改变此前竞争判断的新增官方发布。组织调整不再重复展开；需要持续关注的是产品入口能否带来可计费Token和Cloud Consumption。

### 三、中国竞争格局：SenseCore与并行科技不是同一种资产模型

#### 1. SenseCore正在从“大GPU池”变成产品化AI Cloud

截至8月14日，SenseCore官网已展示SenseCore 2.0、Token Plan、ECS、Region级全互联网络以及训推一体产品；同时披露管理46,000块GPU、23,000 PFlops峰值算力、2,000P国产化算力和万卡并行训练能力。[SenseCore官网](https://www.sensecore.cn/)

产品方向是正确的：

- SSP/ACP/ECP解决GPU Pool、训练和Kubernetes；
- CCI/ECS提高标准化Cloud交付能力；
- Token Plan把Inference从项目制向产品制推进；
- 全国节点与Region互联有助于多地资源统一运营；
- 国产异构算力成为新增Capacity的主方向。

但这些公开指标仍不能回答商业问题：Token Plan有多少付费客户、多少最低消费、有效Token成本是多少、GPUaaS转Inference后Gross Profit是否提高。

#### 2. 并行科技成为中型客户市场的直接竞争者

并行科技2025年总Revenue 11.10亿元，其中算力服务10.21亿元；公司在投资者交流中披露智算云Revenue约6.42亿元。其模式是自建、共建和外采资源并存，长项是HPC、跨地域异构调度、价格透明和教育科研长尾客户。[并行科技2025年报](https://vip.stock.finance.sina.com.cn/corp/view/vCB_AllBulletinDetail.php?id=12063904&stockid=920493)

8月6日，公司公告拟募资不超过4.8亿元，用于总投资5.23亿元的智算云平台建设及运营项目，设备托管于内蒙古和林格尔、河南郑州和湖北宜昌。[并行科技募投公告](https://money.finance.sina.com.cn/corp/view/vCB_AllBulletinDetail.php?id=12481321&stockid=920493)

**【分析判断】** 并行科技应该进入“SenseCore Arena”，但两者有清晰差别：

| 维度 | SenseCore | 并行科技 | 无问芯穹 |
|---|---|---|---|
| 核心模式 | 自持大型AIDC/GPU池 + AI PaaS | 自建/共建/外采聚合 + HPC Cloud | 异构AI Cloud + 模型芯片适配 |
| 强项客户 | 头部模型、Token Hub、大型Enterprise | 科研教育、中型AI企业、通用GPUaaS | 国产化、异构迁移、中型AI客户 |
| 最强产品 | 大集群、Dedicated GPU、Inference部署 | 弹性GPU、HPC、跨地域调度 | M模型×N芯片、迁移与调度 |
| 主要竞争区 | 核心训练、生产Inference | 弹性训练和通用GPU池 | 国产异构资源池 |
| 主要风险 | 资产利用率与资本回报 | 外采成本、供应商依赖、毛利波动 | Cloud规模和Revenue验证不足 |

#### 3. 中型客户会形成Multi-vendor，而不是Winner-takes-all

对年GPU Cloud预算约1,000万—8,000万元的客户，SenseCore、并行科技和无问芯穹同时供货是合理状态。初期可能各占约三分之一；稳定后更可能形成：

- **Primary Vendor：50%—60%**
- **Secondary Vendor：25%—35%**
- **战术/备份Vendor：10%—20%**

SenseCore应争取的不是Vendor List上的一个席位，而是以下三类核心负载：

1. 高SLA训练和生产集群；
2. 长期Reserved Inference Capacity；
3. 模型部署、性能优化和国产化迁移。

并行科技更容易拿弹性GPU和科研负载；无问芯穹更容易拿异构适配和国产化验证。如果SenseCore只按卡时竞价，就会被客户当作可替换Commodity Supplier。

#### 4. 清程极智继续留在基础软件观察池

本周未发现清程极智在Cloud Revenue、可调度算力规模、长期容量合同或标杆客户方面出现新的可验证披露。因此：

- 继续归入**AI Infra基础软件／异构算力效率层**；
- 重点观察赤兔Chitu、八卦炉、国产芯片适配、开源采用和标准化License；
- 不进入Neocloud、GPU Cloud或Token Cloud排名；
- 只有出现可验证Cloud收入、Capacity合同或大规模生产集群数据后再升级位置。

### 四、对GPUaaS与Inference/Token利润池的判断

#### GPUaaS：价格不会整体坍塌，而会按资源层分化

未来3—12个月更可能出现：

- 最新GPU继续被长期合同和大客户锁定；
- A100/H系列在训练和标准Inference中维持较长经济寿命；
- 国产GPU供给增加，但“可用Capacity”取决于模型适配、Serving效率和稳定性；
- 小规模、碎片资源继续价格竞争；
- 大集群、连续资源和高SLA Capacity保留溢价。

因此，“GPU脱销”与“部分卡时降价”可以同时存在：前者描述稀缺连续资源，后者描述碎片、旧型号或低SLA库存。

#### Inference/Token：利润池分成三层

| 层级 | 产品 | 代表玩家 | 利润来源 |
|---|---|---|---|
| Token入口层 | Coding Agent、办公Agent、Public API、订阅Credits | 火山、阿里、腾讯、硅基流动 | 用户分发、模型路由、套餐设计 |
| Managed Inference层 | Dedicated Endpoint、Reserved Capacity、SLO | CoreWeave、Fireworks、Together、SenseCore目标形态 | Serving效率、利用率、软件溢价 |
| Infra软件层 | 推理引擎、调度、KV Cache、国产芯片适配 | 清程极智、无问芯穹、趋境 | License、服务费、效率分成 |

**核心风险：** Token价格持续下降时，只有掌握入口、拥有长期Capacity合同或能显著降低单位Token成本的玩家可以保留利润。单纯在中间转售Token，最容易被压缩。

### 五、对SenseCore的具体传导

#### 1. 把Token Plan设计成Capacity产品，而不是低价Public API

优先产品形态：

- Reserved Inference Capacity；
- 按模型和SLO定义的Dedicated Endpoint；
- Take-or-pay或最低月度消费；
- GPU与Token双计量，选择对SenseCore更有利的结算方式；
- 国产GPU迁移、Serving优化和专家服务单独收费。

不建议用稀缺GPU补贴长尾Public API流量。长尾分发可以交给硅基流动、趋境、PPIO等Token Hub。

#### 2. 对中型客户建立“Primary Vendor升级”打法

进入Vendor List后，销售目标应从Revenue份额转为工作负载份额：

- 先拿稳定训练基线；
- 再拿生产Inference；
- 最后通过Private Deployment和专家服务形成迁移成本；
- 对弹性和低价值负载允许客户保留并行科技、无问芯穹作为备份。

客户Multi-vendor不可避免，但核心模型、数据、Serving Pipeline和SLA可以集中在SenseCore。

#### 3. 分层运营GPU资产

- 稀缺NVIDIA集群：优先头部模型、Dedicated Cluster和高价值Inference；
- 成熟NVIDIA GPU：长期GPUaaS、Fine-tuning和Batch Inference；
- 国产GPU：Private Deployment、政企客户和可深度优化的固定模型；
- 碎片资源：通过渠道和Spot产品消纳。

CoreWeave的A100合同延续到2029年说明，SenseCore不应过早对旧GPU做经济淘汰；需要依据功耗、维修率、软件适配和合同价格逐池判断。

#### 4. 量化与金融客户值得进入定向GTM，但不是Public Token客户

CoreWeave新增Flow Traders、IMC说明量化机构可以成为高价值AI Cloud客户。SenseCore应销售：

- Private GPU Pool；
- 研究训练环境；
- 低Latency Dedicated Inference；
- 数据隔离、安全审计和可预测Capacity。

不应默认它们会直接购买公共Token；部分机构最终可能自购GPU，但在需求不确定、芯片迭代快或机房建设周期长时，Cloud仍有窗口。

### 六、未来观察指标

1. **CoreWeave Managed Inference：** 1亿美元run-rate能否在未来两个季度达到总Revenue的3%—5%。
2. **旧GPU续约价格：** A100/H系列2027—2029合同价格、利用率和能源成本。
3. **SenseCore Token Plan：** 付费Token、Reserved Capacity、最低消费客户数及Gross Margin。
4. **国产GPU有效产能：** 同模型、同SLO下每百万Token完整成本，而非峰值PFlops。
5. **中型客户Vendor Share：** SenseCore在三供应商客户中能否从约1/3提高到50%以上。
6. **并行科技新增资产：** 5.23亿元项目的芯片构成、上线进度、利用率及智算云Gross Margin。
7. **大厂入口转化：** CodeBuddy、TRAE、Codex、Claude Code等活跃使用能否转化为Cloud Consumption，而不只是订阅Revenue。
8. **清程极智：** Chitu/八卦炉是否出现生产级大集群客户、标准License和可验证Revenue。

### 七、风险与待验证口径

- CoreWeave Managed Inference约1亿美元run-rate来自公司业绩信息的媒体转述，并非单独审计业务分部。
- SenseCore官网GPU、PFlops和国产算力指标属于公司披露；与其他公司芯片和精度口径不可直接横比。
- SenseCore窄口径Revenue、GPUaaS与Token收入未在集团财报中单独披露，不能从生成式AI板块Revenue直接推算。
- 并行科技智算云6.42亿元来自投资者交流，年报审计分类只单列算力服务10.21亿元。
- Agent订阅的Credits并不等同于实际Token消耗；未使用额度、缓存、模型路由和内部补贴都会影响收入与成本。
- 中型客户预算区间和Vendor Share是GTM分析框架，不是行业统计均值。

### 本期结论

**AI Cloud正在形成双利润池，但顺序不能颠倒：GPU Capacity先保证利用率和现金流，Managed Inference再通过软件、SLO和长期合同提高单位资产回报。**

对SenseCore而言，最重要的不是把GPUaaS全部转成Token，也不是复制大厂Public API，而是成为中型模型与AI企业的Primary Production Cloud：底层用可控Capacity和国产化交付守住资源价值，上层用Reserved Inference、Token Plan和专家服务提高粘性。

---

## 2026-08-09｜号外：Inference Cloud不是一个赛道——中美AI-native Infra对照

**专题范围：** Lepton、Together AI、Fireworks AI、Baseten，以及硅基流动、趋境科技、无问芯穹、清程极智、基流科技；补充 PPIO、Modal、Anyscale、BentoML 等邻近玩家。  
**口径：** 比较截至 2026-08-09 的产品边界、收入单元、资源控制力和商业化证据；融资额、估值、Token吞吐与Revenue不作等价处理。

### Executive Summary

1. **这些公司至少是三种生意，不应放在一张总榜单里。** Fireworks、Together、硅基流动、趋境和 PPIO 主要争夺 Token / Inference 需求；Baseten、Lepton、Modal、无问芯穹更接近 Serving Platform 或 Compute Control Plane；清程极智、基流科技分别偏系统软件和 AI 集群工程。
2. **海外头部已经同时完成技术、资本和商业规模验证，中国玩家主要完成了产品与流量验证。** Fireworks 自报年化Revenue run-rate超过10亿美元、日处理超过40万亿Token；Together披露锁定超过500MW Compute Capacity；Baseten披露过去一年Revenue增长20倍、Inference量增长40倍。中国目前最完整的公开财务样本是硅基流动和基流科技，但两者收入性质完全不同。
3. **Token吞吐量不是Revenue，更不是Gross Profit。** 硅基流动港股申请材料显示，2025年Revenue为人民币5,533万元、整体Gross Margin为-24.0%；其中Public Cloud Gross Margin为-119.0%，On-premises为82.5%。这说明公共Token平台在规模扩张期可能仍是补贴流量，而私有化交付更接近利润池。
4. **中国玩家的差异化不在“模型更多”，而在国产芯片、异构算力、Private Deployment和工程交付。** 这也是无问芯穹、清程极智和基流科技仍值得进入观察池的原因，即使它们并不是纯粹的Inference Cloud。
5. **对SenseCore最优策略不是复制一个面向长尾开发者的Public API。** 更现实的定位是“Wholesale Inference Cloud + 国产算力运营底座”：向硅基流动、趋境、PPIO及头部模型公司销售有最低消费承诺的Capacity；与清程极智、无问芯穹合作做Serving优化；与基流科技在集群建设和运营上竞合。

### 一、先拆开：三类收入模型

| 类型 | 客户实际购买什么 | 主要收入单元 | 决定Gross Margin的变量 | 代表公司 |
|---|---|---|---|---|
| **Token / Inference Cloud** | 可直接调用的模型Token、Dedicated Endpoint、Reserved Capacity | 元/百万Token、GPU秒、包量合同 | GPU采购/租赁成本、利用率、Batching、Cache命中、模型路由 | Fireworks、Together、硅基流动、趋境、PPIO |
| **Managed Serving / Compute Control Plane** | 部署、扩缩容、调度、可观测性和跨Cloud运行环境 | Endpoint、GPU时、平台订阅、Enterprise Contract | 软件溢价、跨Cloud调度效率、客户留存；不一定承担全部GPU Capex | Baseten、NVIDIA DGX Cloud Lepton、Modal、无问芯穹 |
| **AI Infra Software / Cluster Engineering** | 推理引擎、训练优化、集群产品、建设及运营服务 | License、项目交付、设备/集群产品、运维费 | 软件占比、硬件Pass-through、项目周期、应收和客户集中度 | 清程极智、基流科技；海外邻近参照为Anyscale、BentoML |

**结论：** 真正应直接横向比较的是同一收入单元里的公司。把基流科技5.20亿元的集群产品/运营Revenue与硅基流动5,533万元的Cloud/API Revenue直接排序，会得到错误结论：前者大部分是集群产品交付，后者承担持续Token调用成本。

### 二、海外玩家：谁是天花板，谁是同身位

| 公司 | 本质定位 | 资源与产品控制 | 已披露商业信号 | 判断 |
|---|---|---|---|---|
| **NVIDIA DGX Cloud Lepton** | 全球GPU供给聚合与Compute Control Plane | 连接NVIDIA Cloud Partners、公有Cloud及本地环境，覆盖Development、Training、Inference | Lepton目前已进入[NVIDIA DGX Cloud产品体系](https://www.nvidia.com/en-us/data-center/dgx-cloud-lepton/)，不再适合作为独立创业公司估值或收入对标 | **最高战略天花板，但不是纯Inference Cloud。** 价值在调度权、生态入口和供给控制 |
| **Fireworks AI** | AI-native Inference Cloud / Token Factory | Serverless Token、On-demand Dedicated GPU、Reserved Capacity；自研Serving Stack | 2026-07完成15.05亿美元Series D、估值175亿美元；公司自报年化Revenue run-rate超过10亿美元、日处理超过40万亿Token。[公司披露](https://fireworks.ai/blog/series-d-announcement) / [Reuters](https://www.reuters.com/technology/nvidia-backed-startup-fireworks-valued-175-billion-latest-funding-2026-07-16/) | **纯Inference赛道当前最强参照。** 已从“推理优化工具”变成有规模的Cloud |
| **Together AI** | Open-model Full-stack AI Cloud | Serverless/Dedicated Inference、Fine-tuning、Training、GPU Compute及Kernels/Compilers | 2026-07完成8亿美元Series C，Reuters报道估值83亿美元；公司称已获得超过500MW Compute Capacity承诺。[公司披露](https://www.together.ai/blog/announcing-our-series-c) / [Reuters](https://www.reuters.com/legal/transactional/together-ai-raises-800-million-83-billion-valuation-2026-07-01/) | **比Fireworks更宽。** 同时争夺模型开发、训练和推理工作负载，更像AI-native Cloud |
| **Baseten** | Enterprise Managed Inference Platform | 客户自带模型；提供打包、优化、Multi-cloud GPU Scheduling、Autoscaling和Observability | 2026-06完成15亿美元Series F、估值130亿美元；公司自报过去一年Revenue增长20倍、Inference量增长40倍。[公司披露](https://www.baseten.co/blog/announcing-our-series-f/) | **更像生产环境PaaS。** 不靠公共Model API获客，Enterprise粘性和软件占比更高 |
| **Modal（补充）** | Serverless GPU Runtime | 以代码调用GPU，覆盖Inference、Training、Batch和Agent Sandbox，强调0到大规模自动扩缩 | 2025年完成8,700万美元Series B、估值11亿美元。[公司披露](https://modal.com/blog/announcing-our-series-b) | **应加入观察。** 它代表“开发者Runtime吞掉部分GPU Cloud界面”的路径 |

**邻近但不放入核心五家：** Anyscale以Ray为核心，横跨Data、Training和Inference，更偏Distributed AI Platform；BentoML/BentoCloud更偏模型Serving软件；Replicate已在2025年被Cloudflare收购，说明长尾Model API正在被Cloud/Edge平台整合，而不是所有独立平台都能长期存活。

### 三、国内玩家：不能只看Token数字

| 公司 | 主收入/产品层 | 可验证商业化证据 | 强项 | 当前短板 |
|---|---|---|---|---|
| **硅基流动 SiliconFlow** | Public Model API、Dedicated/Private Deployment及推理平台 | [港股申请材料](https://www1.hkexnews.hk/app/sehk/2026/108701/documents/sehk26063002928.pdf)：2025年Revenue 5,533万元；Public Cloud占52.9%，On-premises占47.1%；整体Gross Margin -24.0%。2026年4月日均Token吞吐5,785亿、峰值1.0714万亿 | 国内最成熟的公共Token平台、模型目录和开发者分发入口 | Public Cloud Gross Margin -119.0%；算力租赁占成本大头，Token规模尚未证明利润 |
| **趋境科技 Approaching.AI** | ATaaS、面向头部模型与大客户的高效率Token生产 | 公司与媒体披露日处理达万亿级Token、半年累计融资超过10亿元；尚无审计Revenue和Gross Margin | P/D分离、KV Cache、异构/国产芯片优化；更接近Wholesale Token Factory | 客户集中、资源来源、付费Token占比和合同期限未公开；技术指标多为公司口径 |
| **PPIO 派欧云** | Distributed Cloud、Serverless GPU、Model API | 公司称2026年日Token调用超过1.2万亿、开发者约57万；此前招股材料相关报道显示，2024年总Revenue约5.58亿元，但AI Cloud仅约1,039万元 | 4,800+边缘节点、低时延分布式资源和开发者入口 | 历史Revenue以Edge Cloud/CDN为主；Token吞吐转化为AI Revenue和利润仍需验证 |
| **无问芯穹 Infinigence** | 异构AI Cloud、Training/Inference Platform、AgentWorks | 披露累计融资近10亿元；公司称覆盖多种芯片、Token量快速增长，但无审计Revenue | “M模型×N芯片”适配、国产芯片和异构调度，适合政企与国产化迁移 | 更像AI Cloud Operator/Platform，Public Token分发和商业规模证据弱于硅基流动 |
| **清程极智 Qingcheng.ai** | Chitu推理引擎、Bagualu训练优化、模型评测 | 2025年连续完成两轮亿元级融资；Chitu已Open Source并支持Ascend、MetaX、Hygon等国产芯片 | 系统软件、国产芯片适配和性能优化；可能提高既有GPU池的有效产能 | **不应暂列为Neocloud。** 未披露自持大规模GPU、Token吞吐或Revenue，GTM仍需验证 |
| **基流科技 Infrawaves** | AI集群产品、建设及运营服务 | [港股申请材料](https://www1.hkexnews.hk/app/sehk/2026/108484/documents/sehk26042906017.pdf)：2025年Revenue 5.20亿元、Gross Margin 21.8%、Adjusted Net Profit 3,112万元；集群产品占Revenue 83.9%，运营服务占16.1% | 万卡集群工程、交付和运营证据最强；Revenue与利润已被审计验证 | 硬件/集群产品Pass-through占比高、客户集中；不是按Token收费的Inference Cloud |

### 四、中外Mapping：最接近，但都不是Exact Match

| 海外参照 | 国内最接近组合 | 相似点 | 关键差距 |
|---|---|---|---|
| **Fireworks AI** | 硅基流动 + 趋境 | 高性能Serving、按Token/Capacity变现、面向模型和开发者 | Fireworks的资本规模、海外GPU供给与商业Revenue验证显著领先；国内更依赖低价和国产化 |
| **Together AI** | 硅基流动 + 无问芯穹 | Open-model Cloud，覆盖模型目录、Inference及部分训练/异构算力 | 国内尚未形成“500MW级供给承诺 + 完整Full-stack Cloud”的单一独立玩家 |
| **Baseten** | 清程极智 + Cloud/算力渠道 | 自带模型、模型优化、Deployment和Production Serving | 清程偏Engine/Software，缺少Baseten式Enterprise PaaS、Multi-cloud交付和收入验证 |
| **DGX Cloud Lepton** | 无问芯穹 + PPIO | 聚合异构/分布式资源，提供统一入口和调度 | Lepton背后是NVIDIA生态和全球Cloud Partner网络，国内组合缺少同等芯片与供给控制权 |
| **没有直接对应** | 基流科技 | 基流位于更底层的Cluster Product/Operation层 | 海外更接近Cluster Systems与Managed Infrastructure公司，而非上述四家Inference软件平台 |

### 五、分赛道位置：不要做一张总排名

- **全球Pure-play Inference参照：** Fireworks居前；Together的产品面更宽；Baseten在Enterprise Custom-model Serving上独立成类。
- **全球Control Plane天花板：** NVIDIA DGX Cloud Lepton。它的上限不是卖多少Token，而是成为GPU供给和工作负载的路由层。
- **中国Public Token Platform：** 硅基流动当前产品与开发者心智领先，但审计数字表明Public Cloud经济性仍未成立。
- **中国Wholesale Token Challenger：** 趋境最值得追踪，尤其是头部模型客户、Reserved Capacity和国产GPU上的有效Token成本。
- **中国Distributed Inference：** PPIO值得加入核心观察池，但必须把Edge Cloud Revenue与新增AI Revenue拆开。
- **中国Heterogeneous Cloud：** 无问芯穹的价值主要在多芯片适配和国产化迁移，而非Public API流量。
- **中国System Software Option：** 清程极智应进入观察池，但暂不与硅基流动、趋境并列为Inference Cloud。
- **中国Cluster Commercialization：** 基流的审计Revenue最强，却属于更重的Cluster Product/Operation赛道。

### 六、对SenseCore的具体含义

| 公司/类型 | 对SenseCore的首要关系 | 建议打法 |
|---|---|---|
| 硅基流动、趋境、PPIO | **Anchor Customer + 潜在渠道控制者** | 提供Take-or-pay、Reserved Capacity和SLA；按“有效Token成本”共同优化，不只卖裸GPU |
| 头部模型公司 | **直客** | 为稳定基线负载提供Dedicated Cluster/Capacity；允许客户保留模型和流量入口 |
| 无问芯穹、清程极智 | **技术伙伴 + Control Plane潜在竞争者** | 在国产GPU、Serving Engine和异构调度上合作，但保留资源调度、监控与成本数据主权 |
| 基流科技 | **集群工程伙伴 + 运营服务竞争者** | 项目制合作建设国产集群；明确划分建设交付、日常运营和客户所有权 |
| Fireworks、Together、Baseten | **海外Benchmark** | 重点学习合同结构、Dedicated/Reserved产品、Software Margin和Enterprise Deployment，而非复制公共API补贴 |

**SenseCore应自持的四项能力：**

1. **Capacity与SLA：** 国产及存量NVIDIA资源的稳定供给、故障域管理和可承诺可用性。
2. **成本与Benchmark数据：** 每种模型×芯片×精度×并发下的有效Token成本，而不是只看峰值TPS。
3. **Enterprise Delivery：** Private Deployment、安全、网络、迁移和专家服务。
4. **客户合同权：** 通过最低消费、预付款、期限和扩容条款锁住利用率，避免只成为Token Hub可随时替换的GPU批发商。

**适合交给伙伴的能力：** 长尾开发者获客、公共Model Catalog、部分Serving Engine和多模型路由。SenseCore不必在这些层面全面复制硅基流动或Fireworks。

### 七、未来90天应追踪的硬指标

1. **付费Token占比**：剔除免费、内部调用、缓存命中和促销流量后的真实计费量。
2. **单位经济性**：每百万输出Token Revenue、完整GPU成本、Gross Profit，而非仅披露吞吐。
3. **供给控制力**：自持、长租、Marketplace临时调度各占多少；合同期限是否匹配客户承诺。
4. **客户结构**：Top 5客户Revenue占比、模型公司/Token Hub/Enterprise各自贡献及续约率。
5. **国产化有效产能**：同一模型SLO下，国产GPU可交付Token成本、稳定性和迁移周期。
6. **收入质量**：Public API、Dedicated Capacity、Private Deployment、Hardware Pass-through和Operation Service分别占比。
7. **Working Capital**：集群项目应收、预付款和GPU采购/租赁付款周期，防止Revenue增长掩盖现金消耗。

### 八、风险与待验证口径

- Fireworks、Together、Baseten披露的Run-rate、Token量和增速主要来自公司口径，不等同于审计年度Revenue。
- Token吞吐可能包含免费调用、Batch、Cache、内部测试和低价促销，不可直接推算收入。
- “融资额/估值高”证明资本可得性，不证明Gross Margin或技术长期领先。
- 趋境、无问芯穹、清程极智和PPIO的部分性能、吞吐与客户指标尚缺监管文件或第三方Benchmark。
- “P算力”、PFLOPS、GPU数量及不同精度口径不可直接横比。
- 基流科技的集群产品Revenue与Token Cloud Revenue性质不同；硅基流动的Public Cloud与On-premises利润结构也必须分开看。

### 最终判断

**国外已经出现三条清晰的成功路径：Fireworks的Inference规模化、Together的Full-stack AI Cloud、Baseten的Enterprise Serving Platform；Lepton则代表NVIDIA将GPU供给入口平台化。中国还没有一家公司完整复制其中任何一条，但已形成组合式对应：硅基流动掌握开发者和Model API入口，趋境争夺Wholesale Token生产，无问芯穹解决异构与国产化，清程极智提供系统软件，基流负责集群工程，PPIO提供分布式资源。**

**对SenseCore而言，真正的机会不是与所有人争同一层，而是占住最难替代的中间层：以可控Capacity、SLA、国产化交付和Enterprise Contract为底座，让上层Token Hub和模型公司成为渠道与Anchor Customer。**

---

## 2026-08-07｜GPU脱销之后：低价Token与国产化重写AI Cloud回报率

**观察区间：2026-08-01—2026-08-07**

### 本期核心结论

1. **Inference需求仍在增长，但Token不再天然是高毛利池。** 8月3日，Reuters援引Artificial Analysis称，DeepSeek V4-Flash的公开价为每百万输入/输出Token分别0.14/0.28美元，单次基准测试平均成本约0.03美元。低价模型、订阅制与缓存折扣正在把“Token量增长”与“Token收入、毛利增长”进一步拆开。
2. **中国AI Infra的主要矛盾正从“有没有GPU”变成“稀缺NVIDIA资源如何分配、国产GPU如何形成有效供给”。** 存量高端GPU可以维持高利用率和价格，但新增国产算力只有在模型适配、Serving效率、稳定性和迁移服务完成后，才等同于可销售产能。
3. **阿里、腾讯正在让模型、Agent入口和Cloud计费进一步收敛。** 阿里本周发布Qwen3.8-Max，并继续以Token Plan把Qwen、第三方模型、多模态能力及Claude Code等兼容工具装进统一订阅；腾讯则公告将部分旧Agent模型迁移至DeepSeek V4 Pro。Cloud正在成为模型路由、套餐设计和Token结算层，而不只是API托管方。
4. **海外Neocloud的壁垒正在从“拿到GPU”上升到“拿到电力、低成本资本和长期合同”。** CoreWeave宣布在印度尼西亚建设三个合计360MW的数据中心，计划2028年上线，标志其首次实体进入亚太；与此同时，Financial Times报道Google围绕Anthropic组织了约2,000亿美元的芯片与数据中心融资体系。AI Infra越来越像“技术运营能力 + Structured Finance”的复合行业。
5. **量化私募等新算力买方扩大的是上游资产需求，不必然扩大Neocloud的可服务TAM。** 顶级量化机构可能自购GPU、自建集群，甚至与模型公司或SPV共同持有资产；它们也可能成为稀缺GPU的竞买者。只有接受国产芯片迁移、承诺长期负载或由客户出资而AI Cloud代建代运维时，才是当前更高质量的客户。

---

### 一、关键动态及影响

#### 1. DeepSeek再次压低公开Inference价格

- **【已确认事实】** [Reuters 8月3日报道](https://www.reuters.com/business/retail-consumer/deepseeks-new-ai-model-is-by-far-cheapest-well-known-models-run-research-firm-2026-08-03/)，V4-Flash每百万输入Token为0.14美元、输出Token为0.28美元；Artificial Analysis给出的单次基准测试平均成本约0.03美元，明显低于Kimi K3、OpenAI GPT-5.6 Sol和Anthropic Claude Fable 5。
- **【分析判断】** 这不是“所有高端模型必须跟到同一价格”，而是把高频、可容错、可路由的Inference工作负载重新锚定到极低价格。Coding Agent、搜索、批处理和多Agent协作会首先采用“强模型做规划、低价模型做执行”的分层路由。
- **【行业影响】** Token Hub的调用量可能上升，但若仍按公开API折扣转售，毛利会更快下降。真正可防守的利润将来自批量调度、缓存命中、量化与Serving优化、SLA、私有化和专属并发，而不是API价差。

#### 2. 阿里Qwen3.8-Max：模型首发本身成为订阅获客工具

- **【已确认事实】** [Reuters 8月3日报道](https://www.reuters.com/business/retail-consumer/alibaba-unveils-its-most-capable-ai-model-date-not-far-behind-moonshots-size-2026-08-03/)，阿里发布2.4万亿参数的Qwen3.8-Max，单次请求激活约950亿参数，并支持多模态和100万Token上下文。
- **【已确认事实】** 阿里此前已在[Model Studio Token Plan](https://modelstudio.alibabacloud.com/intl/blog/model-studio-token-plan-individual/)中让Qwen3.8-Max-Preview首发，统一覆盖文本、图像、视频、语音与平台工具，并兼容Claude Code及OpenAI/Anthropic API格式。其Credits按5小时和7天滚动刷新，且可叠加低谷折扣。
- **【分析判断】** 阿里的核心动作不是单独卖一个Qwen模型，而是用新模型拉动订阅，再把开发工具、模型路由和Cloud结算收进Model Studio。它在复制Codex、Claude Code所验证的高频Agent消费形态，同时利用Hyperscaler的模型、算力与计费一体化降低获客成本。

#### 3. 腾讯从自有Agent模型切向DeepSeek V4 Pro

- **【已确认事实】** [腾讯云公告](https://cloud.tencent.com/announce/detail/2393)称，youtu-agent及youtu-mrc-pro将于8月28日起停止调用；套餐用户如未自行切换，将自动迁移至DeepSeek V4 Pro。youtu-agent专属并发也将停止新购和续购。
- **【分析判断】** 这说明MaaS平台可以主动替换底层模型，而用户入口、套餐、计费和Agent工作流继续留在Cloud。对模型公司的挑战是：即使模型被采用，客户关系和收入控制权也可能属于平台；对Token Hub而言，模型路由能力的重要性高于单一模型代理权。
- **【待验证】** 自动迁移后的实际单位成本、并发体验及腾讯自有模型在企业Agent中的份额尚无公开数据，不能据此断言腾讯已放弃自有模型路线。

#### 4. CoreWeave首次实体进入亚太

- **【已确认事实】** [Reuters 8月4日报道](https://www.reuters.com/world/asia-pacific/coreweave-expands-into-indonesia-announces-first-data-center-asia-pacific-2026-08-04/)，CoreWeave将在印度尼西亚建设三个数据中心，合计规划360MW、预计2028年上线，这是其首次在亚太建立实体基础设施。
- **【分析判断】** 这对中国市场短期没有直接供给冲击，但验证了Neocloud的下一阶段竞争是区域电力、数据主权和本地交付。亚太客户未来可以在Hyperscaler之外获得更专业的AI Cloud选项；国内独立AI Cloud若走海外，需要同时具备本地电力、融资、客户承诺和跨区域运维，不能只输出GPU租赁产品。

#### 5. AI Infra开始被大规模Structured Finance重构

- **【可信报道】** [Financial Times 8月4日报道](https://www.ft.com/content/549f2e23-5aa2-49c7-9ea6-a9784ab7087c)，Google围绕向Anthropic提供TPU算力组织了约2,000亿美元的融资体系，涉及芯片采购、Compute SPV、数据中心项目融资以及供应商残值支持。相关安排未被完整纳入公司公开指引，应视为可信报道而非已审计口径。
- **【分析判断】** 全球AI Infra的资本天花板不再由Cloud公司单一资产负债表决定，而由长期客户合同、芯片残值、厂商担保和Private Credit共同决定。这也给中国市场一个提示：基金、量化机构和产业资本更可能先成为算力资产的出资人或共同持有人，再决定是否成为Cloud客户。

---

### 二、竞争格局变化

本周没有足够证据改变此前的中国总体排序：

- **天花板层：** 阿里云 → 火山引擎 → 腾讯云 → 百度智能云 → 华为云
- **SenseCore Arena：** 天翼云 → SenseCore → 金山云 → 并行科技 → 曙光先进计算云 → 首都在线 → UCloud
- **AI-native追赶层：** 硅基流动 → PPIO → 无问芯穹 → 趋境科技 → 基流科技 → ZStack

但三个分项坐标正在变化：

| 分项战场 | 本周相对变化 | 含义 |
|---|---|---|
| 模型能力与Agent入口 | 阿里上升；DeepSeek继续掌握价格锚 | 新模型若同时绑定订阅和开发工具，价值高于只发布API |
| MaaS与Token分发 | 阿里、腾讯强化平台控制权 | 底层模型可替换，用户关系与结算留在Cloud |
| GPUaaS与国产化执行 | 排名暂不变，执行差距扩大 | 装机规模不等于有效产能，国产芯片的模型适配与SLA成为分水岭 |
| 海外Neocloud | CoreWeave的区域与融资优势扩大 | Lambda、Nebius、Crusoe仍是同类对标，但CoreWeave更接近“AI-native Hyperscaler” |
| 新型算力买方 | 量化机构重要性上升，但客户属性分化 | 顶级机构可能自建或竞买，中腰部更可能采购托管/专属集群 |

字节、百度本周未出现足以改变判断的新增公开披露。此前形成的判断仍成立：字节的豆包/飞书/火山整合会增加Agent入口对Token流量的控制；百度以ERNIE、千帆、GPU Cloud和昆仑芯形成全栈闭环。二者对独立GPU Cloud最直接的压力，仍是把模型入口、Inference资源和Cloud账单打包，而不是简单增加一批GPU供给。

Codex与Claude Code本周也未出现需要重估的重大产品发布。全球趋势没有反转：Coding Agent仍是高频Token分发层，OpenAI/Anthropic兼容接口正在成为国内Token Plan的事实接入标准之一。

---

### 三、对GPUaaS与Inference/Token的影响

#### GPUaaS：稀缺资源与国产资源将形成两个价格体系

1. **高端NVIDIA池：** 若存量资源已处于高利用率，短期问题不是找更多客户，而是把容量分配给期限更长、信用更好、单位GPU贡献更高的合同。量化私募可能与AI Cloud竞买这类资源，并非天然增量客户。
2. **国产GPU池：** 真正的销售单位不应是“卡”或“P算力”，而应是通过验证的模型吞吐、首Token延迟、连续服务稳定性和迁移周期。国产化会扩大名义供给，却可能先造成型号碎片化、软件适配与交付成本上升。
3. **商业模式：** 在客户愿意承担CAPEX的情况下，“客户出资 + AI Cloud代建代运维 + 最低使用承诺”比纯GPU租赁更适合承接量化机构、模型公司和大型企业的专属需求。

#### Inference/Token：量增仍确定，利润池继续上移

- 公开Token价将继续下降，尤其是可批处理、可缓存、可路由的工作负载。
- 高毛利环节向模型路由、缓存、量化、推测解码、异构调度、SLA和企业数据隔离迁移。
- Token Hub会出现两极分化：有稳定流量、跨模型调度和硬件议价能力的平台扩大规模；只做API转售的平台被订阅制和Hyperscaler价格挤压。
- 对大型模型公司而言，低价API既是获客手段，也是对基础设施效率的压力测试。没有自研Serving优化或稳定批发算力来源的公司，Token越多未必利润越高。

---

### 四、对SenseCore的具体传导

#### 1. 从“卖可用GPU”切换为“分配稀缺容量”

在存量GPU供给紧张的情景下，销售目标应从新增Logo转为合同质量。建议以四项指标决定资源优先级：最低消费承诺、负载稳定性、回款与信用、迁移到国产GPU的可行性。单纯因为客户有品牌或有AUM，不应获得稀缺资源优先权。

#### 2. 把国产化做成产品，不做成采购口径

SenseCore的优势不应只表述为支持多种国产芯片，而应形成可售卖的“模型—芯片—Serving”矩阵：

- 对Kimi、智谱、DeepSeek等模型公司，给出主力模型在不同国产芯片上的吞吐、时延和单位Token成本；
- 对硅基流动、趋境科技等Token Hub，提供跨模型路由、专属并发、峰谷调度和最低成本方案；
- 对企业与量化客户，提供迁移评估、专属集群、数据隔离和代运维，而不是开放式长尾API。

#### 3. 客户组合建议

| 客户层 | 典型客户 | 资源策略 | 建议优先级 |
|---|---|---|---|
| Anchor | 大型模型公司、头部Token Hub | Take-or-pay、专属容量、联合优化 | 最高 |
| Strategic Builder | 有稳定负载且愿意共建的企业、部分量化机构 | 客户出资或预付、SenseCore代建代运维 | 高 |
| Diversifier | 垂直Agent、金融/科研/工业AI应用 | 国产池、标准SLA、组合采购 | 中 |
| Long tail | 小B、实验性项目、纯比价客户 | 通过伙伴或标准平台服务 | 低 |

量化私募应被放在Strategic Builder而不是默认Anchor：其价值在于可能承担资产投资和形成长期专属负载；风险在于自建、挖人后内化能力，或只争夺稀缺NVIDIA资源。判断一家量化机构是否值得进入Sales Pipeline，应先验证三件事：是否接受国产芯片、是否有可量化的训练/Inference负载、是否愿意签24—36个月最低承诺。

#### 4. 不追求公开API价格战

SenseCore更适合定位为Wholesale Inference Cloud和Managed AI Infrastructure。面对DeepSeek的公开价，不能用零散Token价硬碰，而应出售“可预测成本 + 容量保障 + 迁移服务 + 私有部署”。若合同没有最低消费、容量费或客户预付，纯按Token结算会把利用率和价格风险全部留给SenseCore。

---

### 五、未来3—12个月观察指标

1. **模型价格与真实使用：** DeepSeek V4-Flash、V4-Pro和Qwen3.8-Max的实际调用份额、缓存命中率、促销后价格及企业续费率。
2. **国产GPU有效供给：** 不是新增卡数，而是主流模型在国产芯片上的单位Token成本、稳定运行天数、集群利用率和迁移周期。
3. **大厂Portfolio：** 火山方舟、阿里Model Studio、腾讯ADP/TokenHub、百度千帆是否继续把Agent订阅、Coding工具和MaaS账单合并；第三方模型在各平台的流量占比。
4. **SenseCore执行：** 国产集群的已签客户、最低消费覆盖率、Inference收入中专属容量与纯Token结算的比例。
5. **Neocloud资本结构：** CoreWeave印度尼西亚项目的电力与客户承诺、Nebius/Lambda/Crusoe的新增长合同，以及Private Credit对GPU和数据中心项目的融资成本。
6. **量化机构算力行为：** 是直接采购GPU、租用专属集群、与模型公司共建，还是转向云/API；尤其关注采购主体是否为基金产品、管理人、关联科技公司或SPV。

---

### 六、风险与口径说明

- DeepSeek价格为公开API标价和第三方测评口径，不等于所有企业客户的实现价格或模型全生命周期成本。
- CoreWeave亚太数据中心计划到2028年上线，属于中长期供给，不能计入未来12个月可用产能。
- Financial Times披露的Google/Anthropic融资结构为媒体报道，合同规模、担保和表内外归属仍需监管文件或公司披露验证。
- 国内GPU供给紧张与国产化节奏因型号、区域和客户类型差异很大；“GPU脱销”不代表所有算力、所有芯片均短缺。
- 量化机构的AUM、AI研究能力和可投入AI Infra的CAPEX并非同一口径；招聘采购人才只能视为建设意图信号，不能直接推断采购预算或建成规模。

### 本期一句话判断

> GPU短缺保证了短期利用率，低价Token压缩了长期毛利；SenseCore下一步的胜负，不在于卖出更多卡，而在于把国产算力变成可验证的有效供给，并用长期合同让客户共同承担资产风险。

## 2026-07-31｜Agent入口成为Token分发层，大厂开始重写Inference竞争

**观察区间：2026-07-25—2026-07-31**

### 本期核心结论

1. **Cloud AI Infrastructure 的竞争入口正在上移到 Coding Agent 与企业工作流，但最终消耗仍回到底层 Token 和 GPU。** Codex、Claude Code 已证明，持续执行、代码库理解、工具调用和云端并行任务可以形成高频、长上下文的推理负载。国内阿里百炼、腾讯 TokenHub、火山方舟也开始把 Claude Code、Codex CLI、Qwen Code、CodeBuddy、TRAE 等工具接入订阅型 Token Plan。Coding Agent 不只是 SaaS 产品，而正在成为新的 Token 分发渠道。
2. **字节调整对 GPUaaS 的直接冲击有限，对 Inference/Token 的冲击更大。** 豆包与飞书统一产品侧、火山引擎与飞书统一 GTM 后，字节获得“模型—办公入口—企业销售—MaaS/Cloud”的闭环。它不会立刻改变 GPU 型号、集群网络和交付能力的竞争，却会通过自有流量提高推理池利用率、建立价格/性能基准，并把压力传给 Kimi、智谱、DeepSeek、硅基流动、趋境等模型公司和 Token Hub。
3. **阿里、腾讯和火山正在从“卖某个自研模型”转向“多模型订阅 + Agent工具兼容 + Cloud计费”。** 阿里 Token Plan 已把文本、图像、视频模型和 Harness 工具纳入统一 Credits；腾讯 TokenHub 同时提供混元和多家第三方模型，并兼容 Claude Code、Cursor、Codex CLI 等工具；火山方舟 Coding Plan 同样强调多模型和工具不限。这意味着 Hyperscaler 正在复制独立 Token Hub 的聚合价值，同时用 Cloud、企业入口与账单体系增强分发。
4. **Token Volume 高增长不代表 Token 上游利润同步增长。** IDC 预计中国公有云 MaaS 调用量由 2025 年约 1,944 万亿 Token 增至 2026 年约 40,000 万亿，而收入由约 30.7 亿元增至约 186 亿元。按该预测粗算，混合平均收入从约 1.58 元/百万 Token 降至约 0.47 元，下降约 71%；这不是单一模型报价预测，但明确说明 Volume 增速可能远高于收入和毛利增速。
5. **SenseCore 不应成为另一个面向长尾开发者的公共 MaaS，而应成为 Wholesale Inference Cloud。** 核心客户应是少数大型模型公司、Token Hub 与高负载 AI-native 应用，通过 Dedicated Inference Capacity、最低消费承诺和 SLA 锁定基础利用率；GPU 从 GPUaaS 池转入 Inference 池的唯一硬标准，应是风险调整后的每 GPU 小时毛利更高。

### 关键动态及影响

| 公司 / 产品 | 已确认动态 | 对 AI Infra 的含义 | 本期判断 |
|---|---|---|---|
| 字节：豆包、飞书、火山引擎 | 7 月 30 日调整产品与 GTM：飞书产品团队与豆包整合；飞书 GTM 与火山引擎对应团队整合为“创造力服务平台”，统一服务 MaaS 与 SaaS 客户 | 企业办公入口可直接把 Agent 需求导向豆包与火山方舟，提升自有 Inference 利用率和交叉销售能力 | **上调 Token 分发与 GTM 执行力；GPUaaS 身位不因此直接上调** |
| 字节“大模型业务 ARR” | 媒体称按 7 月平均消耗年化约 40 亿美元，但未披露外部/内部、标价/实收、飞书 AI 与传统 Cloud 的边界 | 该数字约合 287 亿元，已高于 IDC 对 2026 年中国公有云 MaaS 全市场 186 亿元的预测，两个口径显然不可直接比较 | **作为需求势能指标；不计入火山 Cloud AI Infrastructure revenue** |
| 阿里云百炼 | Token Plan 7 月 27 日更新：统一 Credits，可在 Claude Code、Cursor、Qwen Code、Qoder 等工具使用，并覆盖文本、图像、视频模型及工具；Coding Plan 聚合千问及第三方模型 | 阿里把 Qwen 模型、Qoder/Qwen Code、百炼模型市场、Cloud 计费和团队席位做成完整漏斗 | **目前国内最完整的“模型—Coding Agent—MaaS—Cloud”组合之一** |
| 腾讯云 | TokenHub 提供通用 Token Plan 与自研 Hy Token Plan，兼容 Claude Code、CodeBuddy、Cursor、Codex CLI 等；WorkBuddy 对接 QQ/企微生态和 Token Plan | 腾讯由“混元单模型供给”转向“自研模型 + 多模型聚合 + 工作入口”；对独立 Token Hub 的重叠度明显上升 | **上调 Inference 分发能力，整体执行仍需看付费 Token 与企业留存** |
| 百度智能云 | 文心快码 Comate 已形成多智能体 Coding Agent；千帆持续提供模型、Agent开发、数据和运行环境等企业 Agent Infra，但本观察期没有看到与字节调整同量级的新整合披露 | 百度仍偏企业开发、政企交付和工具链，公共 Token 订阅与高频工作入口的新增信号相对弱 | **总体身位不变；企业工程化强于开发者 Token 分发势能** |
| OpenAI Codex / GPT-5.6 | Codex 工作流继续向跨设备同步、云端任务和多角色工作扩展；OpenAI 7 月 30 日将 GPT-5.6 Luna 价格下调 80%、Terra 下调 20% | 全球头部已用“能力分层 + 成本分层 + Agent入口”做流量调度，价格下降会继续传导至中国 Coding/Agent 套餐 | **进一步验证 Agent 是推理需求入口，模型路由是成本控制核心** |
| Anthropic Claude Code / Opus 5 | 7 月 24 日推出 Claude Opus 5，并作为 Claude Code 的高能力模型来源之一；Claude Code持续强化企业治理和代码审查 | 高端 Coding Agent 仍能通过高任务完成率获得溢价，但订阅限额、模型路由和企业治理决定商业化效率 | **全球产品标杆继续抬高任务完成率与企业安全门槛** |
| CoreWeave / 海外 Neocloud | FT 报道 CoreWeave 为与 Anthropic 合同相关的 26 亿美元贷款提高收益率并增加保护条款，最终融资需求改善 | AI算力需求仍强，但资本市场开始更严格地区分客户合同期限、融资成本和资产寿命 | **Neocloud需求逻辑不变，资本成本与合同质量权重上升** |

### Portfolio对比：谁在控制Inference流量

| 玩家 | 模型层 | Agent / Coding入口 | MaaS / Token分发 | Cloud与企业入口 | 当前优势与缺口 |
|---|---|---|---|---|---|
| 阿里 | Qwen全系列及第三方模型 | Qoder、Qwen Code、Claude Code等兼容 | 百炼 Coding Plan、Token Plan、按量API | 阿里云、钉钉及企业客户体系 | 组合最完整；挑战是把产品广度转化为稳定付费与一致体验 |
| 字节 | Doubao/Seed系列及方舟第三方模型 | TRAE、方舟 Coding Plan、豆包企业版 | 火山方舟 MaaS、Agent/Coding订阅 | 飞书工作流与统一 ToB GTM | 自有流量和价格能力最强；外部收入边界与毛利仍不透明 |
| 腾讯 | Hy3/混元及TokenHub第三方模型 | CodeBuddy、WorkBuddy、Claude Code/Codex等兼容 | TokenHub个人版、企业版与API | 企微、QQ、腾讯文档、会议、ima | 入口多、聚合转向快；仍需证明产品之间形成稳定闭环 |
| 百度 | 文心及千帆多模型生态 | Comate/Zulu、多Agent开发 | 千帆 ModelBuilder、AppBuilder和API | 搜索、百度办公/企业与政企渠道 | 企业工程化与行业交付较强；公共 Token 分发新增势能较弱 |
| OpenAI | GPT-5.6分层模型 | Codex、ChatGPT Work、CLI/IDE/Cloud | API、订阅与Credits | ChatGPT、GitHub连接及企业治理 | Agent入口与模型协同领先，正从Coding扩展到通用工作 |
| Anthropic | Claude Sonnet/Opus系列 | Claude Code | Claude Platform、云渠道 | Claude Enterprise及第三方Cloud | Coding任务完成率与企业信任强，但基础设施依赖合作云 |

### 对 GPUaaS 的未来影响

**未来 3—6 个月：格局不会因字节组织调整而突变。** GPUaaS 的采购仍由 GPU 类型、互联、可用容量、SLA、数据位置和价格决定。字节新增推理需求主要会先进入自己的火山体系，不会直接成为 SenseCore 的增量订单。

**未来 6—12 个月：通用 GPU 租赁会出现两股相反力量。**

- 正面：Agent与Coding工作负载扩大，Hyperscaler自用推理吞噬更多GPU，可能继续维持外部高性能GPU供给偏紧。
- 负面：大厂以 Token Plan、MaaS 和应用订阅打包销售，客户越来越按任务结果和 Token 采购，而不是按GPU小时采购；缺少Serving和调度能力的“裸卡云”会被压缩。
- 结果：GPUaaS不会消失，但价值将向长期预留集群、专属推理实例、低延迟网络和可快速转为Inference的弹性池集中。

### 对 Inference / Token 的未来影响

最可能发生的不是 Token 需求不足，而是**流量与利润向掌握入口的一侧集中**：

1. Coding Agent和企业工作流产生持续、高上下文、多步骤调用，Token消耗增长加速。
2. 阿里、腾讯、火山通过订阅套餐聚合模型，决定用户默认调用哪个模型，并逐渐成为模型公司的分发渠道。
3. Kimi、智谱、DeepSeek等模型公司若没有足够强的自有入口，将更依赖Cloud和Token Hub获取流量，同时被要求降价。
4. 硅基流动、趋境等中立Token平台仍有多模型、跨芯片和“不与客户竞争”的价值，但Hyperscaler开始复制其聚合模式，零售利润会受到挤压。
5. 价格压力最终通过模型公司和Token Hub传到GPU/Inference供应商，表现为更低的每Token采购价、更短的承诺周期、更强的弹性要求和更严格的SLA。

### 对 SenseCore 的具体传导

SenseCore 需要把客户分为三层，而不是建设公共API长尾漏斗：

- **头部 Anchor（建议占 Inference 收入/产能 55%—65%）：** Kimi、智谱、DeepSeek等大型模型公司，以及硅基流动、趋境等头部Token Hub。打法是12—24个月容量规划、Take-or-pay、Dedicated Inference与超额Token计费。
- **腰部 Growth（25%—35%）：** Coding Agent、AI搜索、视频/语音生成、企业Agent和垂直模型公司。打法是标准化专属实例、Reserved Throughput和3—12个月承诺，尽量减少项目制开发。
- **长尾 Ecosystem（不超过10%）：** 小模型公司、开发者和小B客户。由Token Hub、模型平台和ISV覆盖，SenseCore只做幕后Wholesale Inference，不承担直接获客和客服成本。

对GPU池的决策应统一为一个指标：

> **Risk-adjusted Gross Profit per GPU Hour = Inference每GPU小时贡献 − 客户集中、流量波动与SLA风险溢价。**

只有当它持续高于GPUaaS每GPU小时贡献时，才把GPU从租赁池转入Inference池。纯按实际Token结算、没有最低消费承诺的合同，不应成为大规模迁卡依据。

### 最新竞争坐标

总体顺序本期不调整，以下仍是分析框架而非 Gartner 官方排名：

- **Ceiling：** 阿里云 → 火山引擎 → 腾讯云 → 百度智能云 → 华为云
- **SenseCore Arena：** 天翼云 → SenseCore 商汤大装置 → 金山云 → 并行科技 → 曙光先进计算云 → 首都在线 → UCloud
- **Chasers & Adjacent：** 硅基流动 → PPIO 派欧云 → 无问芯穹 → 趋境科技 → 基流科技 → ZStack

但在细分维度上发生两项变化：

1. **Token分发与Inference GTM：** 火山与阿里继续拉开与其他国内玩家的差距；腾讯通过TokenHub、WorkBuddy和CodeBuddy快速补位。
2. **独立Token Hub的战略位置：** 市场需求得到验证，但护城河必须从“聚合模型”升级为跨芯片Serving效率、专属部署、中立性和可验证毛利。

### 未来 3—12 个月观察指标

1. 字节是否披露 40 亿美元 ARR 的外部客户、实际确认收入、内部调用和产品边界。
2. 阿里、腾讯、火山 Coding/Token Plan 的真实付费用户、续费率、平均Token消耗和推理毛利。
3. Coding Agent 是否从个人订阅进入企业集中采购，并产生可预测的Reserved Inference需求。
4. Kimi、智谱、DeepSeek、硅基流动和趋境是否签订更长期的外部算力或Token产能合同。
5. SenseCore Inference池的合同覆盖率、每GPU小时毛利、Top 1/Top 3客户集中度，以及GPUaaS与Inference之间的可逆调度时间。
6. CoreWeave、Nebius等Neocloud的新增融资成本、合同期限和客户集中度；资本成本是否开始限制扩张速度。

### 主要风险与口径提示

- 字节 40 亿美元 ARR 目前来自媒体“按平均消耗年化”的说法，不等于审计收入，也不能直接与IDC公有云MaaS市场规模或火山引擎AI Infra收入比较。
- Coding Plan标称折扣不能直接代表底层Inference毛利，套餐并发限制、模型路由、缓存命中和用户未用完额度都会改变真实经济性。
- IDC的平均每Token收入下降是根据市场预测做出的混合口径推算，不是任何单一模型或厂商的价格预测。
- 大模型公司和Token Hub既可能是SenseCore客户，也可能自建推理或反向成为竞争者；合同的最低承诺比客户品牌更重要。

### 主要来源

- [每日经济新闻：字节调整豆包、飞书与火山引擎产品及GTM](https://www.nbd.com.cn/articles/2026-07-30/4526528.html)
- [新浪科技：字节大模型业务ARR约40亿美元的媒体口径](https://finance.sina.com.cn/tech/roll/2026-07-30/doc-inikqcsp5217058.shtml)
- [IDC：中国MaaS市场Token量与收入预测](https://www.idc.com/resource-center/blog/%E4%B8%AD%E5%9B%BDmaas%E5%B8%82%E5%9C%BA%E8%BF%9B%E5%85%A5%E9%AB%98%E9%80%9F%E5%A2%9E%E9%95%BF%E6%9C%9F%EF%BC%8Ctoken%E7%BB%8F%E6%B5%8E%E4%BB%8E%E6%A6%82%E5%BF%B5%E8%B5%B0%E5%90%91%E8%A7%84%E6%A8%A1-2/)
- [阿里云百炼 Token Plan](https://help.aliyun.com/zh/model-studio/token-plan-overview)
- [阿里云百炼 Coding Plan](https://help.aliyun.com/zh/model-studio/coding-plan)
- [Alibaba Cloud：Qwen-Coder-Qoder](https://www.alibabacloud.com/blog/603370)
- [腾讯云 TokenHub Token Plan](https://cloud.tencent.com/document/product/1823/130060)
- [腾讯云 Coding Plan](https://cloud.tencent.com/document/product/1823/130092)
- [腾讯云 WorkBuddy](https://intl.cloud.tencent.com/zh/document/product/1300/81046)
- [百度智能云：文心快码 Comate](https://comate.baidu.com/zh/news?tab=news)
- [OpenAI Codex What's New](https://developers.openai.com/codex/whats-new)
- [OpenAI GPT-5.6及7月30日价格更新](https://openai.com/index/gpt-5-6/)
- [Anthropic Claude应用Release Notes](https://docs.anthropic.com/en/release-notes/claude-apps)
- [FT：CoreWeave与Anthropic合同相关融资条款](https://www.ft.com/content/9d2117af-b3ec-4ca4-b00f-6813ab5075ec)

## 2026-07-28｜超节点走向 Cloud 化，Hyperscaler 算力缺口外溢

**观察区间：2026-07-21—2026-07-28**

### 本周结论

1. **国内竞争单位正在从“GPU 资源”升级为“超节点 + 调度软件 + Token 交付”。** 阿里云将 64 卡灵骏真武 M890 超节点做成标准化 Public Cloud 实例，并提出 Agent Native Cloud；华为 Atlas 950 SuperPoD 则继续强化芯片、互联、集群与 Cloud 的垂直一体化。国内 Hyperscaler 的天花板不仅是 GPU 数量，而是把硬件工程能力变成可持续销售的 Cloud 服务。
2. **SenseCore 的身位上升点在国产异构集群运营，而不是再造一个综合公有云。** “银河计划”提出联合近 20 家伙伴共建 5 个万卡级国产智算集群。如果后续能披露实际交付、利用率与外部客户收入，它会增强 SenseCore 的 Ability to Execute；现阶段仍应把“生态计划”与“已投产、已付费产能”分开。
3. **Token-first AI Infra 获得更清晰的独立品类验证。** 硅基流动的港交所申请文件把自身定义为连接算力、模型与应用的 Token Supply Platform，并披露 2026 年 4 月日均 Token 吞吐量约 5,785 亿、峰值约 10,714 亿。轻资产玩家的护城河越来越取决于跨芯片适配、推理引擎、调度与稳定交付，而不是转售 GPU。
4. **海外 Neocloud 的需求逻辑本周得到 Hyperscaler 侧验证。** Alphabet 明确表示将在 2026 年第三季度扩大使用第三方算力作为过渡，同时把全年 CapEx 指引提高到 1,950亿—2,050 亿美元。结论不是 Hyperscaler 停止自建，而是供给缺口足够大，使第三方 AI Cloud 在一段时间内仍有窗口；代价是采购第三方产能会对 Cloud margin 造成压力。
5. **国内中腰部名单需要加入并行科技。** 其 2025 年营收约 11.10 亿元，其中算力服务约 10.21 亿元、同比增长 66.31%，业务重叠度足以进入 SenseCore Arena；但算力服务毛利率降至 22.03%，说明规模增长与盈利质量必须同时观察。

### 本周关键动态与坐标影响

| 公司 / 市场 | 已确认动态 | 对竞争坐标的影响 | 判断 |
|---|---|---|---|
| 阿里云 | WAIC 期间推出灵骏真武 M890 超节点 Public Cloud 实例，提供 64 卡高性能算力单元；同时提出 Agent Native Cloud | 继续强化国内 Ceiling 第一梯队；竞争从 GPU IaaS 延伸至 Agent 全栈 | **上调 Completeness of Vision** |
| 华为云 | Atlas 950 SuperPoD 真机亮相，单机柜 64 卡，可组成 1,024 卡集群并继续向更大规模扩展 | 国产芯片—互联—集群—Cloud 的垂直闭环更完整；对需要国产化的政企市场尤其强 | **上调技术执行预期** |
| SenseCore 商汤大装置 | 联合近 20 家伙伴发起“银河计划”，目标共建 5 个万卡级国产智算集群 | 从单体重资产 AI Cloud 向国产算力聚合与运营平台延伸；短期仍需验证投产和外部收入 | **Arena 身位稳中偏强** |
| 硅基流动 | 港交所申请文件披露超过 1,000 万注册用户、超过 1.3 万家企业客户和快速增长的 Token 吞吐量 | Token-first 模式从产品概念进入可量化商业验证阶段；与 SenseCore 的推理层竞争增强 | **Chaser 第一位更加稳固** |
| Alphabet / 全球 Neocloud | Google 计划在 Q3 扩大第三方算力使用，并上调全年 CapEx 指引 | CoreWeave、Nebius、Lambda、Crusoe 等获得需求侧验证，但其上限仍受制于客户集中、融资成本与长期合同质量 | **Neocloud 需求逻辑增强** |
| Nebius | 据监管文件报道，NVIDIA 持股比例升至约 9.3% | 芯片厂对战略 AI Cloud 的绑定加深，融资与供货能力改善；不等于客户多元化问题已经解决 | **资本与供给能力上调** |
| 并行科技 | 2025 年算力服务收入约 10.21 亿元，占总营收约 92% | 已不是仅做 HPC 软件或项目交付的边缘玩家，应进入 SenseCore 的现实竞对层 | **新加入 SenseCore Arena** |

### 最新 China 竞争坐标

以下顺序是本周分析框架，不是 Gartner 官方排名。

- **Ceiling：** 阿里云 → 火山引擎 → 腾讯云 → 百度智能云 → 华为云
- **SenseCore Arena：** 天翼云 → SenseCore 商汤大装置 → 金山云 → 并行科技 → 曙光先进计算云 → 首都在线 → UCloud
- **Chasers & Adjacent：** 硅基流动 → PPIO 派欧云 → 无问芯穹 → 趋境科技 → 基流科技 → ZStack

本周调整只有一项：**并行科技进入 Arena 并排在金山云之后；青云科技移出主卡片。** 原因不是青云没有 AI 能力，而是相较 SenseCore，本周可验证的 GPU Cloud 收入体量、算力服务增速与直接竞争相关度更弱。

### 对 SenseCore 的含义

按本系列沿用的工作假设——SenseCore 仅计底层 GPU IaaS/MaaS、Token inference、部署与专家服务，不含日日新模型及上层应用；固定资产约 150 亿元，2025 年收入约 25 亿元、2026 年约 40 亿元——本周变化带来三点判断：

1. **向上追 Hyperscaler：差距没有缩小。** 阿里和华为的超节点发布说明 Ceiling 玩家正在把芯片、网络、调度、开发平台和 Agent 服务一起产品化。SenseCore 很难靠单纯扩 GPU 数量追平，必须证明国产异构集群的利用率、稳定性和 Token 单位成本。
2. **横向竞争更拥挤。** 天翼云拥有算力网与政企渠道；金山云、并行科技、首都在线和 UCloud 提供不同形态的 GPU Cloud；曙光强调国产集群交付。SenseCore 的差异化应落在“大规模集群运营 + 推理优化 + 专家服务”的组合，而不是泛化为综合 Cloud。
3. **向下的推理软件压力加大。** 硅基流动披露的数据证明，Token-first 平台可以在不自持同等规模固定资产的情况下形成吞吐、用户与企业客户规模。SenseCore 需要持续提高 Token & Inference 收入占比，才能改善重资产回报。

### 海外对照

- **天花板：** Google Cloud、AWS、Microsoft Azure。它们的核心优势是全球 Region、开发者与企业生态、资本开支和全栈平台。
- **同身位 / 追赶目标：** CoreWeave、Nebius、Lambda、Crusoe。CoreWeave 的商业化与软件栈领先，Nebius 的资本与大客户合同能力快速上升；Lambda 与 Crusoe 分别代表开发者平台和能源—数据中心垂直整合路线。
- **本周最重要的验证：** Google 一边把 CapEx 提高到约 2,000 亿美元量级，一边仍需采购第三方算力。这说明 Neocloud 的窗口来自“需求增长快于 Hyperscaler 自建速度”，而不是替代 Hyperscaler。

### 下周观察清单

1. “银河计划”是否披露 5 个万卡集群的地点、芯片组合、投产时间、资本承担方与首批付费客户。
2. 阿里云 M890 实例的正式可用 Region、价格、SLA、训练效率与外部客户案例。
3. 硅基流动上市进度，以及 Public Cloud、私有化部署、算力采购成本和毛利率的进一步披露。
4. CoreWeave、Nebius 等 Neocloud 的收入、backlog、客户集中度、融资成本与新增数据中心进度。
5. Google 扩大第三方算力采购后，最终订单落到哪些 Neocloud，以及合同期限和 margin 结构。

### 主要来源

- [商汤大装置：“银河计划”与 5 个万卡级国产智算集群](https://www.sensetime.com/cn/news/51170766)
- [阿里云 WAIC 2026：灵骏真武 M890 超节点与 Agent Native Cloud](https://finance.sina.com.cn/tech/roll/2026-07-21/doc-iniiqquw9170398.shtml)
- [华为 Atlas 950 SuperPoD 在 WAIC 2026 亮相](https://www.c114.com.cn/news/16/a1314164.html)
- [硅基流动港交所申请文件](https://www1.hkexnews.hk/app/sehk/2026/108701/documents/sehk26063002928.pdf)
- [Alphabet 2026 Q2 Earnings Call](https://abc.xyz/investor/events/event-details/2026/2026-Q2-Earnings-Call-2026-GgTAq7Is0z/default.aspx)
- [CoreWeave：2026 Gartner Magic Quadrant for Cloud AI Infrastructure Visionary](https://investors.coreweave.com/news/news-details/2026/CoreWeave-Named-a-Visionary-in-the-2026-Gartner-Magic-Quadrant-for-Cloud-AI-Infrastructure/default.aspx)
- [NVIDIA 持有 Nebius 约 9.3% 股份的监管文件报道](https://www.investopedia.com/nvidia-reveals-a-big-stake-in-this-ai-cloud-company-sending-its-stock-soaring-nebius-nbis-update-12023486)
- [并行科技 2025 年年度报告](https://vip.stock.finance.sina.com.cn/corp/view/vCB_AllBulletinDetail.php?id=12063904&stockid=920493)
