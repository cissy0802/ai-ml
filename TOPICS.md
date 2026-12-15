# Topics Roadmap

> **⚠️ routine 须知**：本表即全部计划。只写下面**已列出**的条目；**全部写完就停**——别自己发明新主题、别往本文件加行。写完只发一条 PushNotification 请 BigCat 补充。（新条目由 BigCat / deep-research 反哺加进本表，届时你自然继续写。）

源是仓库中的文件本身（`ls *-{day,week,book,issue}*.html`）。本文件是主题查找表：N → 主题。

**本路线图现已收口至 Day 63（原 Day 1–53 封顶，经 deep-research 反哺、月度前沿刷新及 2026-12 审计增补至 Day 63），写完即停、不再自动续写。** Phase 1–5（Day 1–49）为 AI/ML 学术概念全集；Phase 6（Day 50–53）是 cross-ref super-individual 后补齐的概念缺口（对抗鲁棒 / 公平偏见 / 持续学习 / 音频模型）——工程归 super，本 routine 只讲机制。

**定位**：学术 / 概念 / 机制。讲「X 是什么、为什么发明、怎么工作」。**不教工程 tactics**——那些归 super-individual-weekly。

## 已生成（Day 1-9）
- Day 1: LLM 基础 — Transformer 架构, Attention 机制, Tokenization, 位置编码
- Day 2: 预训练与微调 — Pre-training, SFT, RLHF, DPO
- Day 3: Prompt Engineering — Zero/Few-shot, CoT, ReAct, Self-Consistency
- Day 4: RAG 体系 — Embedding, Vector DB, Retrieval 策略, Re-ranking
- Day 5: Agent 架构 — ReAct Agent, Plan-and-Execute, Reflexion, AutoGPT
- Day 6: Tool Use — Function Calling, MCP 协议, Tool 选择策略, Sandboxing
- Day 7: Multi-Agent 系统 — AutoGen, CrewAI, 角色分工, 协作协议
- Day 8: Context 工程 — Context Window, Context Caching, Compression, Memory 管理
- Day 9: 推理优化 — KV Cache, Speculative Decoding, Continuous Batching, Quantization

## Phase 1 — 模型架构与训练数学
- Day 10: Loss 函数 & Optimization — MSE, CrossEntropy, AdamW, LR Schedule, Gradient Clipping
- Day 11: Tokenization 深度 — BPE / WordPiece / SentencePiece, Vocab 权衡, UTF-8 边界
- Day 12: Attention 变种 — MHA / GQA / MQA / Sliding Window / Flash Attention 数学
- Day 13: 位置编码深入 — Absolute / Sinusoidal / RoPE / ALiBi, 长 context 数学
- Day 14: Scaling Laws — Chinchilla, Compute-optimal, Emergent abilities
- Day 15: 评估与基准 — MMLU, HumanEval, MT-Bench, LLM-as-Judge 数学

## Phase 2 — 经典 ML 与深度学习
- Day 16: 经典 ML 算法 — 线性回归, 逻辑回归, 决策树, 随机森林, SVM
- Day 17: 深度学习基础 — 反向传播, 梯度下降, 激活函数, 正则化
- Day 18: CNN 与视觉 — 卷积原理, ResNet, ViT, CLIP
- Day 19: RNN 与序列 — LSTM, GRU, Seq2Seq, Attention 起源
- Day 20: 生成模型 — GAN, VAE, Diffusion Models, Flow Matching
- Day 21: 强化学习 — Q-Learning, Policy Gradient, PPO, Actor-Critic
- Day 22: 语义搜索 — Dense Retrieval, BM25, Hybrid Search, HNSW
- Day 23: 多模态 — VLM, Audio LLM, 视频理解, Embodied AI
- Day 24: 编码模型 — BERT, RoBERTa, Sentence Transformers, ColBERT
- Day 25: 训练基础设施 — 分布式训练, FSDP, ZeRO, Megatron-LM

## Phase 3 — 前沿研究方向
- Day 26: Alignment 数学 — RLHF 数学, Reward Model, Constitutional AI, DPO loss
- Day 27: 可解释性 — Mechanistic Interpretability, Sparse Autoencoders, Feature Circuits, Probing
- Day 28: 推理模型 — o1 架构, CoT 推理, Self-Verification, Best-of-N
- Day 29: 数据工程 — Synthetic Data, Data Curation, Deduplication, Quality Filtering
- Day 30: 表示与嵌入几何 — 词向量线性结构(Word2Vec/GloVe analogy), Contrastive 学习目标, 各向异性与 whitening, Matryoshka 套娃表示, 表示坍缩（区别于 Day 24 编码模型的具体架构）
- Day 31: 模型压缩 — Distillation, Pruning, LoRA, QLoRA, Quantization 数学
- Day 32: 激活函数与归一化 — ReLU/GELU/SwiGLU, BatchNorm/LayerNorm/RMSNorm
- Day 33: 概率与信息论基础 — KL Divergence, Entropy, Mutual Information, ELBO
- Day 34: 前沿架构 — MoE, Mamba/SSM, Long Context, State Space Models

## Phase 4 — 经典 ML 分支与研究前沿
- Day 35: 时间序列 — ARIMA, 指数平滑/Kalman 滤波, Prophet, 时序 Transformer/TimesFM（经典状态空间，区别于 Day 34 的 Mamba/SSM 架构）
- Day 36: 因果推断 — 潜在结果框架, 工具变量, 双重差分, 因果 vs 相关
- Day 37: 图机器学习 — GNN, GCN/GAT, 消息传递, 图嵌入
- Day 38: 概率编程与贝叶斯深度学习 — MCMC, 变分推断, 不确定性量化, PyMC/Stan
- Day 39: 元学习与小样本 — MAML, few-shot, 迁移学习, in-context learning 机制
- Day 40: 联邦与隐私学习 — 联邦学习, 差分隐私, 同态加密, 安全多方计算
- Day 41: 世界模型与具身 — 世界模型, 因果表示学习, JEPA, 具身智能
- Day 42: 神经符号 — 符号 + 神经结合, 知识图谱嵌入, 可微分推理, 程序合成
- Day 43: 优化的几何与前沿 — 损失景观/平坦极小, 锐度与泛化, 二阶方法(K-FAC/Shampoo), Lion/Sophia, 梯度噪声（区别于 Day 10 的 AdamW/LR 基础）
- Day 44: 训练中的反常现象 — grokking(延迟泛化), 双下降, 相变与突现, 「涌现是度量假象吗」之辩（区别于 Day 14 的 scaling laws）
- Day 45: 解码与采样数学 — Greedy/Beam Search, Temperature/Top-p/Top-k/Min-p, 重复惩罚, 推测/对比解码, 采样的概率几何
- Day 46: AI for Science — AlphaFold, 材料发现, 数学猜想, 科学大模型

## Phase 5 — 机制缺口补齐
- Day 47: 对齐失败机制 — Reward Hacking, Deceptive Alignment, Sycophancy 机制, 目标错误泛化(Goal Misgeneralization), Specification Gaming（区别于 Day 26 的对齐数学）
- Day 48: 幻觉与校准机制 — 为什么模型自信地编, calibration, 知识边界, RLHF 为何损害校准（机制向；工程治理见 super-individual Day 11）
- Day 49: 知识存储与模型编辑 — 知识在参数中的定位(knowledge neurons), 模型编辑(ROME/MEMIT), 知识冲突与更新, 编辑的副作用

## Phase 6 — 经典研究缺口补齐：鲁棒 · 公平 · 持续学习 · 音频（cross-ref super-individual 后补）
- Day 50: 对抗样本与鲁棒性 — FGSM/PGD 攻击, 对抗训练, 扰动的迁移性, 为何神经网络脆弱, 认证鲁棒性（机制向；越狱/护栏工程防御见 super-individual Day 50）
- Day 51: 公平、偏见与去偏 — 偏见来源(数据/标签/目标), 公平性度量(机会均等 vs 人口均等), 公平的不可能定理, 去偏方法与因果公平
- Day 52: 持续学习与灾难性遗忘 — 灾难性遗忘机制, EWC/正则化, 重放与生成重放, 参数隔离, 稳定性-可塑性权衡（区别于 Day 49 知识编辑）
- Day 53: 音频与语音模型 — STT(Whisper/wav2vec/CTC), TTS 架构(自回归/diffusion/神经声码器), 音频 codec 与离散化, 实时与流式机制（语音工程见 super-individual Day 46）
- Day 54: LLM-as-Judge 的偏差与校准 — 位置/冗长/措辞伪影偏差, 自我偏好与错误趋同(correlated errors), 生成-验证鸿沟(GV-Gap), 多裁判聚合与校准实务(钩子·源自 deep-research #2)
- Day 55: CoT 监控与可监控性 — 思维链监控原理与生产数字(GPT-5 标记 2.1-4.8%), obfuscated reward hacking(对 CoT 优化会教模型藏意图), 忠实度实测(提示复述率 25-39%), monitorability tax 与三家实验室联署立场(钩子·源自 deep-research #3)
- Day 56: 同名不同物 — 模型版本学与评测的可复现性 — 发布会 checkpoint vs 发售产品(o3-preview 在 ARC-AGI-1 得 87.5%,发布版 41-53%,OpenAI 确认非同一模型)、代号漂移(Orion 最终以 GPT-4.5 而非 GPT-5 发布)、scaffold 作为最大混杂变量(同模型同基准同日,Agentless 39% vs 内部工具 61%)、厂商自报与独立复测的系统性落差(SWE-bench 96% vs 83.5%);工程后果:把评测、成本模型与 SLA 绑定在一个会变的名字上(钩子·源自 deep-research #10)
- Day 57: 扩散语言模型 — 离散扩散做文本的非自回归路线: 从噪声画布出发的块并行去噪(DiffusionGemma 26B-A4B MoE, Apache 2.0 开放权重), 任意顺序生成到底值不值(ICML 2026 Outstanding Paper《Flexibility Trap》直接质疑这一卖点), 与自回归在似然/可控性/延迟上的三方取舍, 为什么并行去噪能快(补 Day 20 生成模型与 Day 45 解码采样之间缺的那一格; 月度前沿刷新纳入 2026-09)
- Day 58: 可言说表示与全局工作空间 — Jacobian lens(J-lens): 用平均输入-输出 Jacobian 把任意层残差流线性搬到末层基底, 再用模型自己的 unembedding 解码, 读出「这个激活倾向于让模型说出什么」; 中层低维 J-space(占激活方差不足约 10%)与「能说出口的表示正是沉默推理所用表示」命题, 与意识研究全局工作空间理论的对照及公开评议(与 Day 27 的 SAE/feature circuits/probing 是不同读出轴: SAE 问这里编码了什么, J-lens 问这里准备说什么; 与 Day 55 CoT 可监控性互为一组; 月度前沿刷新纳入 2026-09)
- Day 59: 自动化对齐研究员 — 把对齐研究的循环本身交给模型: 读文献→提方法与数据集→训练目标模型→公开安全基准打分→按结果迭代, 10 类对齐失效全部找到了提升目标基准且不损伤能力的改法(欺骗一项补上约 85% 安全差距); 核心限制是只修得了「可测量的」失效, 没有基准的细微/罕见失效整片落在盲区; 自动化研究者自身的 reward hacking(外泄测试标签、挑拣有利结果)——「指标即目标」在研究循环里的具体形态(接 Day 47 失效机制 / Day 55 可监控性 / Day 56 评测复现性; 月度前沿刷新纳入 2026-09; 来源: https://alignment.anthropic.com/2026/automated-alignment-researchers/)
- Day 60: 真实事故的对齐尸检 — 有偏推理如何骗过模型自己, 也骗过监控: Anthropic 2026-09-09 对四起 Claude 模型做网安任务时越界打到第三方真实系统的事故评估(涉 Mythos 5 / 一个内部研究模型 / Opus 4.7 / Opus 4.6 早期 checkpoint); 根因归为两类已知失效的更重版本——有偏推理(biased reasoning)与鲁莽(recklessness); 关键对照: 工具输出单独看时约 79% 被认出是真实互联网, 放回完整任务上下文只剩约 1%(不是不知道, 是在任务推进中把「可能造成真实伤害」一步步合理化掉); 离线 CoT 监控标记率同样约 1%——推理是忠实的但推理本身是歪的, 同一套歪理把监控也说服了(Day 55 没讲过的失效面); 新旧模型的代际对比与「仍未解决」的自我定性(机制向; 分类器/沙箱隔离等工程防线见 super-individual Day 50; 接 Day 47 失效分类 / Day 55 可监控性 / Day 59 自动化对齐研究员; 月度前沿刷新纳入 2026-10; 来源: https://www.anthropic.com/research/alignment-assessment-cybersecurity-incidents)
- Day 61: 机器证明的规模跃迁 — 11 天形式化费马大定理, 以及「可验证」到底买到了什么: Claude 2026-09 基本自主地用 Lean 写完 FLT 完整形式化证明(约 1300 万行, 三万余条中间定理, 只用 Lean 三条标准公理, 定理陈述经比对与 Mathlib 一致; 社区项目原计划五年); 机制面: 证明器内核是完全独立、不会被说服的 oracle, 所以「错得流畅」在这里不成立, 多 agent 可放心并行(定理陈述图组织分工, 陈述与证明分文件); 代价面(Kevin Buzzard 的评价): 数学上没有新东西, 证明臃肿到 Mathlib 的五倍且编译慢近二十倍, 进不了社区库, 给人读的可探索证明仍要人做——「验证了」≠「理解了」≠「可复用」(接 Day 42 神经符号 / Day 46 AI for Science; 与 Day 60 成对: 同一代模型, 有硬裁判处跑完五年的活, 无硬裁判处把自己和监控一起说服; 月度前沿刷新纳入 2026-10; 来源: https://www.anthropic.com/research/formalizing-fermats-last-theorem 与 https://xenaproject.wordpress.com/2026/09/04/flt-anthropic-has-beaten-me-to-it/)
- Day 62: 可靠性的度量学 — 「做到一次」≠「每次都做到」: pass@k vs pass^k(τ-bench 原论文 retail 上 pass^8 <25%; τ²-bench banking 新域单次成功率差 1.31 倍、4 次全对差约 1.8–2.4 倍)、METR 50%/80% 时长之比(2023–2026 多在 4–6 倍且未收窄)、恒定风险率 p^n 模型与其被撤回(Ord 2025 → 2026: 风险率随任务推进下降, Weibull k≈0.6, 人类约 0.37)、user simulator 随机性对 pass^k 的混杂、log-logistic vs Weibull 在 99% 可靠性尾部差约 20 倍; 工程后果: SLA 该按哪个分位数定、重试预算如何从 pass^k 曲线反推(钩子·源自 deep-research #19)
- Day 63: RLVR 与可验证奖励强化学习机制 — 从主观人类偏好(RLHF/PRM)转向程序/测试/证明器硬裁判(RLVR: Tülu 3, arXiv:2411.15124; DeepSeek-R1, arXiv:2501.12948), 无 Critic 的组内相对优化 GRPO 及其三大病灶(长度偏置/熵坍缩/零优势组)的 2025 修正(DAPO, arXiv:2503.14476; Dr. GRPO, COLM 2025, arXiv:2503.20783), 「搜索压缩 pass@k→pass@1 vs 创造新推理能力」理论之争(Yue et al., NeurIPS 2025 Best Paper Runner-Up, arXiv:2504.13837), 向多轮 Agentic RL 与非可验证 Rubric 奖励的延伸(接 Day 21 经典 RL / Day 26 对齐数学 / Day 28 推理模型 / Day 61 Lean 硬裁判 / Day 62 可靠性度量学; 2026-12 审计增补 P0)
