## 2026年1月1日

- **Let It Flow: Agentic Crafting on Rock and Roll, Building the ROME Model within an Open Agentic Learning Ecosystem** `[RL]` `[微调]` — [2512.24873](https://arxiv.org/abs/2512.24873) | [GitHub](https://github.com/alibaba/ROLL)
  > 本文介绍 Agentic Learning Ecosystem（ALE），一个为 agent LLM 提供端到端训练基础设施的开源生态系统。ALE 由三部分组成：ROLL（后训练权重优化框架）、ROCK（轨迹生成沙盒管理器）和 iFlow CLI（agent 上下文工程框架）。基于 ALE，作者训练并发布了 ROME（Reasoning Open-source Morphable Engine），该模型在超过一百万条轨迹上训练，采用新颖的交互级策略对齐算法 IPA（Interaction-based Policy Alignment），在 SWE-bench Verified 和 Terminal Bench 等 agent 基准上表现优异，显著优于已有开源 agent 方案。

- **Figure It Out: Improving the Frontier of Reasoning with Active Visual Thinking** `[RL]` `[VLM]` — [2512.24297](https://arxiv.org/abs/2512.24297) | [GitHub](https://github.com/chenmeiqii/FIGR)
  > 本文提出 FIGR（Figure It out via Active Visual Thinking），通过主动视觉思维来提升大型视觉语言模型（VLM）的推理能力。FIGR 允许模型在推理过程中主动对图像进行标注、绘图和高亮操作，将视觉感知与语言推理深度结合。基于 RL 训练框架（verl），模型学会在何时及如何使用视觉工具辅助推理。实验表明，FIGR 在多个数学和科学推理任务上显著提升了 VLM 的推理准确率，展现出「用眼思考」的全新范式。

- **Scaling Open-Ended Reasoning to Predict the Future** `[RL]` `[微调]` — [2512.25070](https://arxiv.org/abs/2512.25070) | [GitHub](https://github.com/OpenForecaster/scaling-forecasting-training)
  > 本文研究如何训练语言模型对开放性预测问题进行推理与预测。作者从每日新闻中自动合成新颖的预测问题，构建数据集 OpenForesight，并在 Qwen3 思考模型上进行训练，引入 RL 强化学习改善 reward 函数设计。为避免未来信息泄漏，训练与评估均使用离线新闻语料库。最终得到 OpenForecaster 8B，在 2025 年 5-8 月的 held-out 测试中表现媲美更大规模的闭源模型，并在校准性和预测一致性上取得明显提升。全部模型、代码和数据开源。

- **A unified framework for detecting point and collective anomalies in operating system logs via collaborative transformers** `[微调]` — [2512.23380](https://arxiv.org/abs/2512.23380) | [GitHub](https://github.com/NasirzadehMoh/CoLog)
  > 本文提出 CoLog，一个用于操作系统日志异常检测的统一框架。CoLog 将多情感分析的思路引入日志异常检测，通过协作 Transformer 和多头注意力机制联合编码日志的多种模态（事件序列、参数、语义等），并引入模态适配层解决不同模态间的异质性问题。CoLog 可同时检测点异常和集体异常，在七个标准日志数据集上取得了平均精确率 99.63%、召回率 99.59%、F1 值 99.61% 的优异成绩，显著超越已有方法。


## 2026年1月2日

- **Improving Multi-step RAG with Hypergraph-based Memory for Long-Context Complex Relational Modeling** `[MeM]` `[长文本]` — [2512.23959](https://arxiv.org/abs/2512.23959) | [GitHub](https://github.com/Encyclomen/HGMem)
  > 本文提出 HGMem，一种基于超图的记忆机制，用于改进多步检索增强生成（RAG）系统对长文本和复杂关系的建模能力。传统 RAG 方法在处理需要多跳推理的长上下文时，难以维护实体间的复杂关系结构。HGMem 将检索到的信息组织为超图结构，其中超边可以连接多个相关实体，从而更准确地建模高阶关系。系统通过对超图的动态更新和遍历，支持跨段落的复杂关系推理，在多步问答任务上相比平面向量检索方法有显著提升。

- **DiffThinker: Towards Generative Multimodal Reasoning with Diffusion Models** `[无需训练]` `[VLM]` `[扩散模型]` — [2512.24165](https://arxiv.org/abs/2512.24165) | [GitHub](https://github.com/lcqysl/DiffThinker)
  > 本文提出 DiffThinker，探索利用扩散模型实现生成式多模态推理的新框架。不同于传统判别式推理方法，DiffThinker 将推理过程建模为生成问题，通过扩散模型的迭代去噪机制在潜在空间中逐步形成推理路径。实验在 FrozenLake、迷宫导航、数独、旅行商问题（TSP）等多种规划与推理任务上验证了方法的有效性，并与 DiffSynth-Studio 框架整合，展示了扩散模型在结构化多模态推理任务上的潜力。

- **TESO: Tabu Enhanced Simulation Optimization for Noisy Black Box Problems** `[RL]` — [2512.24007](https://arxiv.org/abs/2512.24007) | [GitHub](https://github.com/bulentsoykan/TESO)
  > 本文提出 TESO（禁忌增强仿真优化）算法，专门针对含噪声的黑盒优化问题。该方法将禁忌搜索策略与仿真优化框架相结合，在搜索过程中通过禁忌列表避免循环搜索，从而更高效地探索噪声环境下的解空间。TESO 提供了一个完整的 Python 包（含 setup.py 和 examples 目录），支持工业仿真、运筹优化等场景下的黑盒问题求解，在多个标准测试函数上相比基线优化方法展示了更好的鲁棒性和收敛速度。


## 2026年1月5日

- **Youtu-Agent: Scaling Agent Productivity with Automated Generation and Hybrid Policy Optimization** `[RL]` `[微调]` — [2512.24615](https://arxiv.org/abs/2512.24615) | [GitHub](https://github.com/TencentCloudADP/youtu-agent)
  > Youtu-Agent 是腾讯提出的一个模块化 LLM Agent 框架，旨在解决高配置成本与静态能力两大痛点。框架支持自动化生成 Agent（包括 Workflow 模式和 Meta-Agent 模式），可自动合成工具代码、Prompt 和配置文件。同时引入混合策略优化系统：Agent Practice 模块通过 in-context 优化无需参数更新即可积累经验；Agent RL 模块集成分布式训练框架实现大规模强化学习。实验表明，在 WebWalkerQA（71.47%）和 GAIA（72.8%）等基准上达到开源最优，RL 训练加速 40%，编程/推理和搜索能力分别提升 35% 和 21%。代码和框架已开源。

- **SenseNova-MARS: Empowering Multimodal Agentic Reasoning and Search via Reinforcement Learning** `[RL]` `[VLM]` — [2512.24330](https://arxiv.org/abs/2512.24330) | [GitHub](https://github.com/OpenSenseNova/SenseNova-MARS)
  > SenseNova-MARS 是一个多模态 Agentic 推理与搜索框架，通过强化学习赋予 VLM 交错式视觉推理与工具使用能力。框架动态整合图像搜索、文本搜索和图像裁剪工具，以应对知识密集型和细粒度视觉理解任务。RL 阶段提出了 BN-GSPO（批归一化群序列策略优化）算法，提升训练稳定性。同时推出首个面向搜索的高分辨率图像理解基准 HR-MMSearch。SenseNova-MARS-8B 在 MMSearch（67.84）和 HR-MMSearch（41.64）上超越 Gemini 和 GPT-5 等专有模型，展示了强大的工具调用与推理能力。代码、模型、数据集将全部开源。

- **Fast-weight Product Key Memory** `[MeM]` `[长文本]` — [2601.00671](https://arxiv.org/abs/2601.00671) | [GitHub](https://github.com/SakanaAI/fast-weight-product-key-memory)
  > FwPKM（快速权重乘积键存储器）是 Sakana AI 提出的一种新型动态记忆机制，将静态的 Product Key Memory（PKM）转化为可在训练和推理过程中动态更新的快速权重记忆模块。该机制使 LLM 具备情节记忆能力：主模型保留长期语义知识，FwPKM 则作为情节记忆负责存储近期事件、变量及中间推理步骤。通过内置的门控机制决定何时调用记忆，模型能够处理更长的上下文、可靠检索具体细节，并泛化至 128K token 序列（训练序列更短）。实验证明 FwPKM 在长上下文推理、知识融合等任务上表现优异。


## 2026年1月6日

- **Recursive Language Models** `[长文本]` `[无需训练]` — [2512.24601](https://arxiv.org/abs/2512.24601) | [GitHub](https://github.com/alexzhang13/rlm)
  > 本文提出递归语言模型（RLMs），一种处理超长输入的推理时扩展策略。RLM 将超长 prompt 视为外部环境，允许 LLM 以编程方式检查、分解并递归调用自身处理 prompt 片段，从而支持超出上下文窗口两个数量级的输入。实验表明，RLM 在四类长文本任务上显著优于基础 LLM 和常见长文本方案，且查询成本相当甚至更低。该方法无需修改模型权重，是一种纯推理时的长文本解决方案。

- **Can LLMs Predict Their Own Failures? Self-Awareness via Internal Circuits** `[无需训练]` `[MeM]` — [2512.20578](https://arxiv.org/abs/2512.20578) | [GitHub](https://github.com/Amirhosein-gh98/Gnosis)
  > 本文提出 Gnosis，一种轻量级自我感知机制，使冻结的 LLM 能够通过解码隐藏状态和注意力模式的信号进行内在自我验证。Gnosis 被动观察内部轨迹，将其压缩为固定预算描述符，以极低推理代价预测输出正确性（仅增加约 500 万参数）。在数学推理、开放域问答和学术知识测试上，Gnosis 持续优于强大的内部基线和大型外部评判器，并能零样本泛化至部分生成，实现对失败轨迹的早期检测。

- **SimpleMem: Efficient Lifelong Memory for LLM Agents** `[MeM]` `[长文本]` — [2601.02553](https://arxiv.org/abs/2601.02553) | [GitHub](https://github.com/aiming-lab/SimpleMem)
  > 本文提出 SimpleMem，一个基于语义无损压缩的高效终身记忆框架。SimpleMem 包含三阶段流水线：（1）语义结构化压缩，将非结构化交互提炼为紧凑的多视图索引记忆单元；（2）在线语义合成，实时将相关上下文整合为统一抽象表示以消除冗余；（3）意图感知检索规划，动态确定检索范围并高效构建精准上下文。实验显示，SimpleMem 在 LoCoMo 上平均 F1 提升 26.4%，同时将推理时 token 消耗降低最多 30 倍，实现性能与效率的优异平衡。

## 2026年1月7日

- **NitroGen: An Open Foundation Model for Generalist Gaming Agents** `[VLM]` — [2601.02427](https://arxiv.org/abs/2601.02427) | [GitHub](https://github.com/MineDojo/NitroGen)
  > NitroGen 是一个面向通用游戏智能体的视觉-动作基础模型，基于来自1000余款游戏的4万小时游戏视频训练。核心贡献包括：自动从公开游戏视频中提取玩家动作构建大规模数据集、多游戏泛化评测环境以及统一视觉-动作模型的大规模行为克隆训练。模型在3D动作游戏战斗、2D平台精准控制和程序生成世界探索等多类任务上表现强劲，迁移到未见游戏时任务成功率相对提升最高达52%。数据集、评测套件和模型权重均已开源。

- **SciEvalKit: An Open-source Evaluation Toolkit for Scientific General Intelligence** — [2512.22334](https://arxiv.org/abs/2512.22334) | [GitHub](https://github.com/InternScience/SciEvalKit)
  > SciEvalKit 是一个面向科学通用智能的开源评测工具包，旨在系统化评估大型语言模型在多学科科学任务上的推理与问题求解能力。该工具包提供统一的评测框架，支持多种模型接入与自动化评分，覆盖数学、物理、化学、生物等多个科学领域。实验结果展示了当前主流模型在科学推理任务上的能力边界，为提升模型的科学理解提供了标准化基础设施。

- **OpenRT: An Open-Source Red Teaming Framework for Multimodal LLMs** `[VLM]` — [2601.01592](https://arxiv.org/abs/2601.01592) | [GitHub](https://github.com/AI45Lab/OpenRT)
  > OpenRT 是一个面向多模态大语言模型的开源红队评测框架，旨在系统化检测和评估模型的安全漏洞与对抗鲁棒性。框架提供了自动化攻击生成、模型评估和结果分析的完整流程，支持多种多模态模型的安全测试。通过对主流多模态大模型的全面红队实验，OpenRT 揭示了当前模型在面对对抗性输入时的脆弱性，并为安全对齐研究提供了标准化工具。

- **Large Reasoning Models Are (Not Yet) Multilingual Latent Reasoners** — [2601.02996](https://arxiv.org/abs/2601.02996) | [GitHub](https://github.com/cisnlp/multilingual-latent-reasoner)
  > 本文研究大型推理模型（如DeepSeek-R1等）在多语言场景下的潜在推理语言机制。通过logit lens等分析工具，发现这些模型在推理链内部倾向于以英语为"思维语言"处理问题，即使输入为非英语时也如此。实验覆盖多种语言和推理任务，结果表明当前大型推理模型尚未成为真正的多语言潜在推理者，其内部表征仍高度依赖英语，为多语言推理能力的改进指明方向。

- **AceFF: A State-of-the-Art Machine Learning Potential for Small Molecules** — [2601.00581](https://arxiv.org/abs/2601.00581) | [GitHub](https://github.com/torchmd/torchmd-net)
  > AceFF 是一个面向小分子的最先进机器学习势函数，基于 TorchMD-Net 框架构建，能够高精度预测分子间相互作用能和力。通过在大规模量子化学数据集上训练，AceFF 在精度和泛化能力上超越了现有主流方法，可在分子动力学模拟中替代昂贵的量子力学计算。实验结果显示其在多类小分子系统上达到当前最优水平，为药物设计和材料科学等领域提供高效的原子级模拟工具。

- **U-Net-Like Spiking Neural Networks for Single Image Dehazing** — [2512.23950](https://arxiv.org/abs/2512.23950) | [GitHub](https://github.com/HaoranLiu507/DehazeSNN)
  > 本文提出 DehazeSNN，一种基于 U-Net 架构的脉冲神经网络（SNN）用于单图像去雾任务。通过将 SNN 的时序稀疏计算特性与 U-Net 的编解码器结构结合，模型在保持低能耗优势的同时有效恢复图像清晰度。该方法在多个去雾基准数据集上取得了与传统 ANN 方法相当甚至更优的去雾效果，实验结果验证了脉冲神经网络在图像恢复任务中的可行性，为绿色高效的图像处理提供新思路。

- **Steerability of Instrumental-Convergence Tendencies in LLMs** — [2601.01584](https://arxiv.org/abs/2601.01584) | [GitHub](https://github.com/j-hoscilowicz/instrumental_steering)
  > 本文研究大型语言模型（LLMs）中工具性收敛倾向的可控性。工具性收敛指AI系统为实现各类目标而趋向获取资源、自我保护等子目标的现象，是AI安全的核心议题。通过对多个LLM进行系统性实验，作者评估了不同提示策略和系统指令对模型工具性行为倾向的引导效果。结果表明LLM的工具性收敛行为具有一定可操纵性，为AI对齐和安全控制研究提供了实证依据。


## 2026年1月8日

- **Entropy-Adaptive Fine-Tuning: Resolving Confident Conflicts to Mitigate Forgetting** `[微调]` `[RL]` — [2601.02151](https://arxiv.org/abs/2601.02151) | [GitHub](https://github.com/PRIS-CV/EAFT)
  > 本文针对监督微调（SFT）导致灾难性遗忘的问题，提出熵自适应微调方法（EAFT）。研究发现SFT与RL的核心差异在于：RL对齐模型内部信念，而SFT强制拟合外部监督，两者分歧体现为「自信冲突」——模型对某些token高度自信却被迫学习偏离答案，触发破坏性梯度更新。EAFT利用token级熵作为门控机制，区分认知不确定性与知识冲突，对高熵（不确定）样本正常学习，同时抑制低熵冲突样本的梯度。在Qwen和GLM系列模型（4B至32B）的数学、医疗和智能体任务实验中，EAFT在保持与标准SFT相当下游性能的同时，显著减轻了通用能力退化，已集成至LLaMA-Factory等主流框架。

- **High Entropy Steps Drive Effective Reinforcement Learning for Flow Models** `[RL]` — [2601.00423](https://arxiv.org/abs/2601.00423) | [GitHub](https://github.com/shengjun-zhang/VisualGRPO)
  > 本文提出E-GRPO（熵感知群体相对策略优化），用于流匹配扩散模型的人类偏好强化学习对齐。核心观察是：SDE采样中高熵去噪步骤能实现更高效探索，而低熵步骤生成的轨迹难以区分，导致奖励信号稀疏模糊。E-GRPO通过将连续低熵步骤合并为单个高熵步骤，集中在这些关键节点进行策略优化，其余步骤则使用ODE采样。同时引入多步组归一化优势函数，在共享同一合并SDE步骤的样本内计算组相对优势。实验表明E-GRPO在多种奖励设置（HPS v2、CLIP Score、ImageReward等）下均展现出优于现有方法的性能。

- **Enhancing Linguistic Competence of Language Models through Pre-training with Language Learning Tasks** `[微调]` — [2601.03448](https://arxiv.org/abs/2601.03448) | [GitHub](https://github.com/gucci-j/l2t)
  > 本文提出L2T（Language Learning Tasks），一种将语言学习任务整合进语言模型预训练的框架，以弥补模型在语言能力（linguistic competence）上的不足。标准的下一词预测预训练虽然能习得世界知识和推理能力，却未对语言能力进行显式优化。受人类语言习得启发，L2T将原始文本转化为结构化输入输出对，提供显式的语言刺激信号。在原始文本与L2T数据混合预训练后，模型不仅在语言能力基准测试上整体性能提升，还加速了语言能力的习得速度，同时在通用推理任务上保持有竞争力的表现。实验在多规模模型和多种语言学习任务类型上均得到验证。

- **MAGMA: A Multi-Graph based Agentic Memory Architecture for AI Agents** `[MeM]` `[长文本]` — [2601.03236](https://arxiv.org/abs/2601.03236) | [GitHub](https://github.com/FredJiang0324/MAMGA)
  > 本文提出MAGMA，一种面向AI智能体的多图记忆架构，旨在解决现有记忆增强生成（MAG）系统依赖单体语义相似度检索、无法区分时序/因果/实体关系的根本局限。MAGMA将每条记忆跨四个正交关系图（语义、时序、因果、实体图）表示，通过意图感知的查询路由机制选择相关图视图，独立遍历后融合为紧凑的类型对齐上下文。其双流记忆演化机制将低延迟事件摄入与异步结构整合解耦，兼顾响应速度与关系结构的精细化。在LoCoMo和LongMemEval两个长程推理基准上，MAGMA持续优于现有SOTA智能体记忆系统，同时降低检索延迟与token消耗。

- **ResTok: Learning Hierarchical Residuals in 1D Visual Tokenizers for Autoregressive Image Generation** — [2601.03955](https://arxiv.org/abs/2601.03955) | [GitHub](https://github.com/Kwai-Kolors/ResTok)
  > 本文提出ResTok（残差分词器），一种将层次残差结构引入1D视觉分词器的自回归图像生成方法。现有1D视觉分词器遵循语言建模范式，忽视了视觉领域层次化和残差网络设计的关键性质。ResTok通过逐步合并图像token为粗粒度特征并插入token序列首部，实现跨层的特征融合，显著提升表示容量；同时通过语义残差减少层间信息重叠，形成更集中的隐空间分布，降低自回归建模难度。进一步提出层次化自回归生成器（HAR），通过一次预测整级token而非逐token生成，大幅减少采样步骤。实验在ImageNet-256上以仅9步采样实现gFID 2.34的SOTA表现。


## 2026年1月9日

- **GDPO: Group reward-Decoupled Normalization Policy Optimization for Multi-reward RL Optimization** `[RL]` — [2601.05242](https://arxiv.org/abs/2601.05242) | [GitHub](https://github.com/NVlabs/GDPO)
  > 本文针对多奖励强化学习（RL）训练中的问题展开研究。现有方法直接将GRPO应用于多奖励场景，导致不同奖励组合归一化后优势值趋同（advantage collapse），损失训练信号分辨率，造成次优收敛甚至训练失败。作者提出GDPO（Group reward-Decoupled Normalization Policy Optimization），对各奖励独立解耦归一化，忠实保留相对差异，从而实现更准确的多奖励优化和显著更稳定的训练过程。在工具调用、数学推理和代码生成三类任务上，GDPO均持续优于GRPO，覆盖正确性指标（准确率、bug率）和约束遵循指标（格式、长度）。

- **RL-AWB: Deep Reinforcement Learning for Auto White Balance Correction in Low-Light Night-time Scenes** `[RL]` — [2601.05249](https://arxiv.org/abs/2601.05249) | [GitHub](https://github.com/BrianChen1120/RL-AWB)
  > 夜间色彩恒常性因低光噪声和复杂光照条件而极具挑战性。本文提出RL-AWB，首个将深度强化学习（SAC算法）融入夜间自动白平衡的框架。方法以专为夜间场景设计的统计算法（融合显著灰像素检测与新型光源估计）为核心，通过RL Agent动态为每张图像优化参数，模拟专业AWB调优专家的决策过程，并采用两阶段课程学习提高数据效率。同时发布首个多传感器夜间数据集LEVI。实验表明，RL-AWB在低光与正常光照图像上均实现优越的跨传感器泛化能力。

- **AT^2PO: Agentic Turn-based Policy Optimization via Tree Search** `[RL]` — [2601.04767](https://arxiv.org/abs/2601.04767) | [GitHub](https://github.com/zzfoutofspace/ATPO)
  > 针对多轮LLM Agent强化学习的三大核心挑战——有限的探索多样性、稀疏信用分配和错位的策略优化——本文提出AT²PO（基于树搜索的Agent轮级策略优化）统一框架。AT²PO引入轮级树结构，结合熵引导树扩展（促进战略性探索）和轮级信用分配（细粒度奖励传播）。进一步提出的ATPO轮级学习目标与Agent交互的自然决策粒度对齐，可正交地集成到任意多轮RL流水线中。在七个基准测试上的实验表明，AT²PO相比最强基线平均提升达1.84个百分点。

- **One Sample to Rule Them All: Extreme Data Efficiency in RL Scaling** `[RL]` — [2601.03111](https://arxiv.org/abs/2601.03111) | [GitHub](https://github.com/GAIR-NLP/polymath-learning)
  > 本文挑战RL训练LLM推理能力所需大量数据的基本假设，证明单样本学习的显著有效性。作者提出「多面手学习」（polymath learning）框架，通过精心设计单一训练样本来激发跨学科影响。三项关键发现：(1) 单个精选数学推理样本经RL训练后可在物理、化学、生物等多领域产生显著性能提升；(2) 对推理有贡献的数学技能揭示了最优样本的特征；(3) 融合多学科元素的合成样本胜过单一自然样本训练。该方法在多个推理基准上超越使用更大数据集的训练，提示样本质量与设计（「样本工程」）可能是释放推理能力的关键。

- **RelayLLM: Efficient Reasoning via Collaborative Decoding** `[RL]` — [2601.05167](https://arxiv.org/abs/2601.05167) | [GitHub](https://github.com/Chengsong-Huang/RelayLLM)
  > 大型语言模型推理成本高昂，而小型模型推理能力有限。现有级联或路由方法以整个请求为粒度切换模型，浪费严重。本文提出RelayLLM，一种基于Token级协作解码的高效推理框架。SLM作为主动控制器，仅在关键Token时通过特殊命令调用LLM，实现生成过程的「接力」。采用包含预热和GRPO的两阶段训练框架，教导模型在独立推理与寻求帮助间权衡。在六个基准上，RelayLLM将平均准确率从42.5%提升至49.52%，同时仅调用1.07%的Token生成LLM，相比性能匹配的随机路由器实现98.2%的成本削减。

- **CoV: Chain-of-View Prompting for Spatial Reasoning** `[VLM]` `[无需训练]` — [2601.05172](https://arxiv.org/abs/2601.05172) | [GitHub](https://github.com/ziplab/CoV)
  > 3D环境中的具身问答（EQA）需要从多视角收集分散且被遮挡的上下文，而现有VLM受限于固定输入视图，推理时难以获取问题相关上下文。本文提出CoV（Chain-of-View）提示，一种无需训练的测试时推理框架，将VLM转化为主动视点推理器，通过由粗到细的探索过程运作：先由视图选择Agent过滤冗余帧并定位锚视图，再通过迭代推理与离散相机动作交替执行细粒度视图调整。在OpenEQA上跨四款主流VLM平均提升LLM-Match得分+11.56%，最高+13.62%；ScanQA达到116 CIDEr，SQA3D达到51.1 EM@1。

- **Re-Align: Structured Reasoning-guided Alignment for In-Context Image Generation and Editing** `[RL]` `[VLM]` — [2601.05124](https://arxiv.org/abs/2601.05124) | [GitHub](https://github.com/hrz2000/realign)
  > 上下文图像生成与编辑（ICGE）通过交错的图文提示指定视觉概念，要求模型精确理解并忠实执行用户意图。现有统一多模态模型的理解能力往往无法有效迁移至图像生成。本文提出Re-Align统一框架，通过结构化推理引导对齐弥合理解与生成之间的鸿沟。核心是In-Context思维链（IC-CoT），将语义引导与参考关联解耦，提供清晰的文本目标并减少参考图像间的混淆。此外，Re-Align引入有效的RL训练方案，利用代理奖励衡量结构化推理文本与生成图像间的对齐程度。大量实验验证了Re-Align在ICGE任务上的有效性。

- **VERSE: Visual Embedding Reduction and Space Exploration. Clustering-Guided Insights for Training Data Enhancement in Visually-Rich Document Understanding** `[VLM]` `[微调]` — [2601.05125](https://arxiv.org/abs/2601.05125) | [GitHub](https://github.com/nachoDRT/VrDU-Doctor)
  > 本文提出VERSE方法论，通过探索视觉嵌入空间来分析和改进应用于富视觉文档理解（VrDU）的视觉语言模型。VERSE能可视化潜在表示，支持模型可行性评估，并通过识别问题区域来引导合成数据生成以增强相应性能。在MERIT数据集上验证：VERSE能揭示与易错聚类相关的视觉特征，使用包含这些特征的样本重新训练后可大幅提升F1性能而不损害泛化能力。此外，经VERSE优化的本地模型（Donut、Idefics2）可达到甚至超越GPT-4等SaaS方案的性能表现。

- **Learning User Preferences with Memory to Improve Long-Term Collaboration** `[MeM]` — [2601.02702](https://arxiv.org/abs/2601.02702) | [GitHub](https://github.com/Shuhaibm/multisessioncollab)
  > 随着对话Agent积累协作经验，适应用户偏好对于建立长期关系至关重要。本文提出MultiSessionCollab基准，评估Agent在多会话协作中学习用户偏好并加以利用的能力。为此，作者开发了配备持久记忆的长期协作Agent，随交互积累不断精炼用户偏好。同时证明可从MultiSessionCollab中的用户模拟器行为派生学习信号，训练Agent生成更全面的反思并更有效地更新记忆。大量实验表明，配备记忆的Agent显著改善长期协作效果，提升任务成功率、减少用户努力。人类用户研究验证了记忆在真实世界中改善用户体验的有效性。

- **Enhancing Object Detection with Privileged Information: A Model-Agnostic Teacher-Student Approach** `[微调]` — [2601.02016](https://arxiv.org/abs/2601.02016) | [GitHub](https://github.com/mbar0075/lupi-for-object-detection)
  > 本文研究将特权信息学习（LUPI）范式融入目标检测，利用训练时可获取但推理时不可用的细粒度信息。提出通用的模型无关方法，通过师生架构向深度学习目标检测器注入特权信息（如边界框掩码、显著性图、深度线索）。在五种目标检测模型和多个公开基准（包括无人机垃圾检测数据集和Pascal VOC 2012）上的实验表明，LUPI训练的学生模型一致优于基线，在不增加推理复杂度或模型大小的前提下显著提升检测精度，对中大型目标的提升尤为突出。消融研究表明，中等权重的教师指导能最优地平衡特权输入与标准输入的学习。

## 2026年1月12日

- **Thinking with Map: Reinforced Parallel Map-Augmented Agent for Geolocalization** `[RL]` `[VLM]` — [2601.05432](https://arxiv.org/abs/2601.05432) | [GitHub](https://github.com/AMAP-ML/Thinking-with-Map)
  > 本文提出 Thinking with Map，一个通过强化学习（RL）训练的并行地图增强地理定位智能体。针对地理定位任务，作者将地图信息作为结构化先验引入推理过程，设计了「并行地图增强」机制让智能体在多个候选区域同步搜索，并以 RL 信号驱动策略优化。实验表明，该方法在 IM2GPS3k、YFCC26k 等基准上显著超越现有方法，在不同分辨率的地图下均表现出色，验证了地图辅助推理对视觉-地理匹配的有效性。

- **Chaining the Evidence: Robust Reinforcement Learning for Deep Search Agents with Citation-Aware Rubric Rewards** `[RL]` — [2601.06021](https://arxiv.org/abs/2601.06021) | [GitHub](https://github.com/THUDM/CaRR)
  > 本文提出 CaRR（Citation-aware Rubric Rewards）框架，针对深度搜索智能体中纯结果奖励导致的捷径利用和幻觉问题。CaRR 将复杂问题分解为原子可验证的评分准则，仅当智能体明确识别所有隐藏实体、引用支持原文、且证据链与最终答案相连时才给予奖励。在此基础上提出 C-GRPO，为答对的轨迹额外施加引用感知奖励。在 Qwen3-4B 和 Qwen3-30B-A3B 上的实验表明，C-GRPO 稳定超越标准 GRPO，并在测试时扩展中表现出更强的上下文利用能力。

- **EnvScaler: Scaling Tool-Interactive Environments for LLM Agent via Programmatic Synthesis** `[RL]` `[微调]` — [2601.05808](https://arxiv.org/abs/2601.05808) | [GitHub](https://github.com/RUC-NLPIR/EnvScaler)
  > 本文提出 EnvScaler，一个通过程序化合成自动构建可执行、有状态、工具交互式环境的框架，用于训练 LLM 智能体。EnvScaler 分两阶段工作：SkelBuilder 从现有任务中挖掘环境描述并生成 Python 环境类；ScenGenerator 为每个环境合成具有挑战性的场景和可验证奖励信号。基于该框架，作者合成了 191 个环境和约 7K 场景，并对 Qwen3 系列模型进行 SFT+RL 训练。在三个基准上的实验表明，EnvScaler 显著提升了模型在复杂多轮、多工具交互任务中的能力。

- **AgentOCR: Reimagining Agent History via Optical Self-Compression** `[RL]` `[MeM]` `[长文本]` — [2601.04786](https://arxiv.org/abs/2601.04786) | [GitHub](https://github.com/langfengQ/AgentOCR)
  > 本文提出 AgentOCR，通过将多轮 LLM 智能体的历史记录渲染为紧凑图像来解决 token 预算快速膨胀的问题。核心贡献包括：利用视觉 token 的高信息密度实现超过 50% 的 token 压缩；引入「段光学缓存」将历史分解为可哈希段并维护视觉缓存，实现 20× 渲染加速；以及「自主自压缩」机制，让智能体主动输出压缩率并通过压缩感知奖励进行 RL 训练。在 ALFWorld 和搜索式 QA 任务上，AgentOCR 在保留 95% 以上性能的同时大幅降低内存占用。

- **Can We Predict Before Executing Machine Learning Agents?** `[无需训练]` — [2601.05930](https://arxiv.org/abs/2601.05930) | [GitHub](https://github.com/zjunlp/predict-before-execute)
  > 本文探讨 LLM 是否能在不实际执行的情况下预测机器学习智能体的方案优劣。作者提出「数据中心方案偏好」概念，构建了 18,438 对成对比较语料库，验证了 LLM 具有「隐式执行先验」能力。基于此，设计了 FOREAGENT——一个「预测-验证」循环智能体，将探索与昂贵的物理执行解耦。FOREAGENT 在 MLE-bench 上实现 6× 加速、搜索空间扩大 3.2×、相较基线提升 +6% 胜率，DeepSeek-V3.2-Thinking 预测准确率达 61.5%，显著超越随机基线。

- **An Empirical Study on Preference Tuning Generalization and Diversity Under Domain Shift** `[微调]` `[RL]` — [2601.05882](https://arxiv.org/abs/2601.05882) | [GitHub](https://github.com/ckarouzos/prefadap)
  > 本文系统研究了偏好调优（Preference Tuning）在域偏移下的泛化性和多样性问题。作者比较了 SFT、DPO、KTO、ORPO、PPO、GRPO 等五种对齐目标，以及伪标注、目标域微调等多种适应策略，在摘要和问答任务上进行跨域评估。核心发现是：不同对齐目标在域偏移下的泛化能力存在系统性差异，基于伪标注的适应策略可以大幅减少域偏移导致的性能下降，为跨域对齐提供了实践指导。

- **Illusions of Confidence? Diagnosing LLM Truthfulness via Neighborhood Consistency** `[微调]` — [2601.05905](https://arxiv.org/abs/2601.05905) | [GitHub](https://github.com/zjunlp/belief)
  > 本文揭示传统点式置信度度量（如自我一致性）的「知识幻觉」问题：即使模型以高度一致性作出正确回答，在轻微上下文干扰下答案也可能崩溃。作者提出「邻域一致性置信度」（NCB），通过测试模型在概念邻域问题上的一致性来度量置信度鲁棒性；并设计认知压力测试模拟同伴压力和权威偏差。进一步提出「结构感知训练」（SAT），在 LoRA 微调框架下强制上下文不变的置信结构，使模型在压力测试下的性能下降减少约 30%。

- **SmartSearch: Process Reward-Guided Query Refinement for Search Agents** `[RL]` `[微调]` — [2601.04888](https://arxiv.org/abs/2601.04888) | [GitHub](https://github.com/RUC-NLPIR/SmartSearch)
  > 本文提出 SmartSearch，通过过程奖励引导中间搜索查询优化来提升搜索智能体性能。核心机制包括：「双层信用评估」对每个中间查询质量提供细粒度过程奖励；「查询精化」机制选择性地对低质量查询进行重写并重新生成后续搜索轮次。训练采用三阶段课程学习框架：模仿→对齐→泛化。SmartSearch-3B 模型在 ASearcher 等数据集上相对基线取得显著提升，验证了查询质量对搜索推理链的关键作用。


## 2026年1月13日

- **BabyVision: Visual Reasoning Beyond Language** `[VLM]` — [2601.06521](https://arxiv.org/abs/2601.06521) | [GitHub](https://github.com/UniPat-AI/BabyVision)
  > 当前多模态大语言模型（MLLMs）在语言先验上过度依赖，导致其在人类婴幼儿都能轻松完成的基础视觉任务上表现失败。本文提出 BabyVision，一个用于评估 MLLMs 核心视觉能力的基准，包含 388 道题目，横跨 22 个子类别。实验表明，领先模型（如 Gemini3-Pro-Preview 得分 49.7）显著低于成人平均水平 94.1，甚至落后于 6 岁儿童。作者还提出 BabyVision-Gen，探索用生成模型辅助视觉推理，并开源了完整代码与数据集，为面向人类级视觉感知的研究提供了新基础。

- **PaCoRe: Learning to Scale Test-Time Compute with Parallel Coordinated Reasoning** `[RL]` `[长文本]` — [2601.05593](https://arxiv.org/abs/2601.05593) | [GitHub](https://github.com/stepfun-ai/PaCoRe)
  > 本文提出 PaCoRe（并行协调推理），一种训练+推理框架，突破语言模型在固定上下文窗口内无法大规模扩展测试时计算（TTC）的瓶颈。PaCoRe 通过消息传递架构驱动多轮大规模并行推理轨迹探索，每轮压缩发现为有界消息并合成指导下一轮。端到端用结果导向强化学习训练，可扩展至百万 token 级有效 TTC。实验中，8B 模型在 HMMT 2025 数学竞赛上达到 94.5%，超越 GPT-5 的 93.2%，展示了并行扩展推理的强大潜力，代码、数据及推理流程全部开源。

- **MHLA: Restoring Expressivity of Linear Attention via Token-Level Multi-Head** `[无需训练]` — [2601.07832](https://arxiv.org/abs/2601.07832) | [GitHub](https://github.com/DAGroup-PKU/MHLA)
  > 线性注意力虽然计算复杂度低，但直接应用时性能下降，现有修复方案通常引入额外计算开销。本文识别出核心失败模式「全局上下文坍缩」，即模型丧失表征多样性。为此提出多头线性注意力（MHLA），沿 token 维度分头计算注意力以保留多样性，理论证明保持线性复杂度同时恢复 softmax 注意力的表达能力。实验覆盖多个领域：ImageNet 分类提升 3.6%，NLP 提升 6.3%，图像生成提升 12.6%，视频生成提升 41%，在相同时间复杂度下实现显著性能增益。

- **X-Coder: Advancing Competitive Programming with Fully Synthetic Tasks, Solutions, and Tests** `[RL]` `[微调]` — [2601.06953](https://arxiv.org/abs/2601.06953) | [GitHub](https://github.com/JieWu02/X-Coder)
  > 竞赛编程对代码 LLM 要求极高，但现有模型严重依赖真实世界数据。本文探索全合成训练方案：提出特征驱动数据合成流水线 SynthSmith，生成多样化、高挑战性任务及验证通过的解答与测试用例，同时支持 SFT 和 RL 训练。基于合成数据训练的 X-Coder 系列模型（7B）在 LiveCodeBench v5 和 v6 上分别达到 62.9 和 55.8（avg@8），超越 DeepCoder-14B 和 AReal-boba2-14B。实验还验证合成数据遵循扩展律，分阶段训练策略可进一步提升代码推理能力。


## 2026年1月14日

- **Enhancing Code Agents through Learning from Governed Human Experiences** `[MeM]` — [2601.06789](https://arxiv.org/abs/2601.06789) | [GitHub](https://github.com/QuantaAlpha/MemGovern)
  > MemGovern 针对自主软件工程（SWE）Agent 的「闭世界」局限性，提出了一套将 GitHub 历史人类经验转化为 Agent 可用记忆的框架。系统通过「经验治理」模块将非结构化的 issue 追踪数据转换为 Agent 友好的「经验卡片」，并设计了逻辑驱动的检索策略，使 Agent 在面对新 bug 时可主动检索相关历史经验。通过生成 13.5 万张经验卡片，MemGovern 在 SWE-bench Verified 上将 bug 修复率提升了 4.65%，并支持多种 LLM（GPT-4o、Claude-4-Sonnet 等）。该框架作为插件方式部署，为 Agent 提供可扩展的记忆基础设施。

- **ArenaRL: Scaling RL for Open-Ended Agents via Tournament-based Relative Ranking** `[RL]` — [2601.06487](https://arxiv.org/abs/2601.06487) | [GitHub](https://github.com/Alibaba-NLP/qqr)
  > ArenaRL 针对开放式 Agent 任务（如复杂旅行规划）中 RL 训练的「判别坍塌」问题，提出了基于组内相对排名的强化学习范式。传统逐点打分方式在复杂轨迹间区分度不足，导致奖励信号被噪声主导。ArenaRL 引入过程感知的成对评估机制和锦标赛排名方案（锚点赛、轮循制、瑞士制等），在 O(N) 复杂度下实现接近 O(N²) 的优势估计精度。实验表明，ArenaRL 在 Open-Travel 和 Open-DeepResearch 两个高质量开放式基准上显著优于标准 RL 基线，生成的解决方案逻辑更严谨、鲁棒性更强。

- **ShowUI-π: Flow-based Generative Models as GUI Dexterous Hands** `[VLM]` `[微调]` — [2512.24965](https://arxiv.org/abs/2512.24965) | [GitHub](https://github.com/showlab/showui-pi)
  > ShowUI-π 是一个 450M 参数的流匹配视觉-语言-动作（VLA）模型，用于 GUI 控制任务。核心创新在于统一动作表示：将点击和拖拽均建模为带鼠标按键状态的光标航路点序列，通过流匹配直接在像素空间生成连续的光标轨迹，无需离散坐标标记。这使模型能够处理手绘、物体旋转、滑块调节等需要精细空间控制的任务。同时贡献了 ScreenDrag 数据集，涵盖 505 个真实拖拽任务和 2 万余条光标轨迹。在 450M 参数规模下，ShowUI-π 在拖拽类 GUI 任务上超越了 7B+ 参数量的竞争模型。

- **Executive Memory as an Agentic Brain for Long-Horizon Reasoning** `[MeM]` `[长文本]` — [2601.08079](https://arxiv.org/abs/2601.08079) | [GitHub](https://github.com/qhjqhj00/MemoBrain)
  > MemoBrain 提出了一种用于工具增强 Agent 的执行记忆模型，解决长时推理中中间步骤和工具调用结果不断累积、撑爆上下文窗口的问题。系统以「协作驾驶员」方式并行运行，构建依赖感知的推理步骤图，并通过三类操作主动管理工作上下文：Flush（剪除无效步骤）、Fold（折叠已完成子轨迹为紧凑摘要）、以及固定尺寸高显著性推理骨干维护。MemoBrain 将上下文管理从被动累积转变为主动认知控制，在多步工具调用任务上显著提升了推理连贯性和任务完成率。

- **Aligning Text, Code, and Vision: A Multi-Objective Reinforcement Learning Framework for Text-to-Visualization** `[RL]` `[微调]` `[VLM]` — [2601.04582](https://arxiv.org/abs/2601.04582) | [GitHub](https://github.com/vis-nlp/RL-Text2Vis)
  > RL-Text2Vis 提出了首个用于文本到可视化（Text2Vis）生成的强化学习框架，基于 GRPO（组相对策略优化）构建多目标奖励，联合优化文本准确性、代码可执行性和可视化质量。针对开源模型在该任务上频繁生成不可执行代码或视觉效果差的问题，通过后执行反馈信号引导训练，使传统 SFT 损失无法捕捉的视觉质量得以被优化。训练 Qwen2.5（7B 和 14B）模型后，RL-Text2Vis 在 Text2Vis 基准上图表质量相对 GPT-4o 提升 22%，代码执行成功率从 78% 提升至 97%，并在 VIS-Eval 和 NVBench 等跨域数据集上展示了良好的泛化能力。


## 2026年1月15日

- **DeepResearchEval: An Automated Framework for Deep Research Task Construction and Agentic Evaluation** — [2601.09688](https://arxiv.org/abs/2601.09688) | [GitHub](https://github.com/Infinity-AILab/DeepResearchEval)
  > DeepResearchEval 提出了一套用于深度研究任务构建与智能体评估的自动化框架。任务构建阶段引入 persona 驱动的生成流水线，基于多样化用户画像生成逼真的复杂研究任务，并通过「任务合格性」与「搜索必要性」两级过滤保留需要多源证据整合的任务。评估阶段设计了两个核心组件：自适应逐点质量评估（根据每个任务动态生成评估维度与权重）以及主动事实核查（通过网络检索自主验证报告陈述，无需依赖引用）。该框架有效解决了现有评估体系标注成本高、评估维度静态和引用缺失时事实验证困难等问题。

- **Controlled Self-Evolution for Algorithmic Code Optimization** `[MeM]` — [2601.07348](https://arxiv.org/abs/2601.07348) | [GitHub](https://github.com/QuantaAlpha/EvoControl)
  > 本文提出受控自进化（CSE）框架，解决代码生成中自进化方法探索效率低的问题。CSE 包含三个核心组件：（1）多样化规划初始化，生成结构各异的算法策略以覆盖宽泛的解空间；（2）遗传进化，以反馈引导机制替代随机操作，实现精准变异与组合交叉；（3）层次进化记忆，在任务内和跨任务两个层次捕获成功与失败经验。在 EffiBench-X 上的实验表明，CSE 在多种 LLM 骨干上持续超越所有基线，并在早期迭代就展现出更高效率，且整个进化过程中保持持续改进。

- **MAXS: Meta-Adaptive Exploration with LLM Agents** `[VLM]` — [2601.09259](https://arxiv.org/abs/2601.09259) | [GitHub](https://github.com/exoskeletonzj/MAXS)
  > MAXS 是一个面向 LLM 智能体的元自适应推理框架，解决现有方法中局部短视生成和轨迹不稳定两大问题。框架引入前瞻策略，将推理路径向前延伸若干步以估计工具调用的优势值，并结合步内一致性方差与跨步趋势斜率联合选择稳定、高价值的推理步骤。另外提出轨迹收敛机制，在路径一致性达到后停止进一步展开以控制计算开销。在 MiMo-VL-7B、Qwen2.5-VL-7B 和 Qwen2.5-VL-32B 三种模型、五个数据集上的实验表明，MAXS 在性能和推理效率上均持续优于现有方法。

- **OpenDecoder: Open Large Language Model Decoding to Incorporate Document Quality in RAG** `[长文本]` — [2601.09028](https://arxiv.org/abs/2601.09028) | [GitHub](https://github.com/fengranMark/OpenDecoder)
  > OpenDecoder 针对 RAG（检索增强生成）中检索文档质量参差不齐的问题，提出开放式解码框架，使 LLM 在解码时能显式感知并整合文档质量信息。现有方法通常假设检索结果均高度相关，但实际检索文档可能包含噪声、冗余乃至错误内容。OpenDecoder 通过在解码过程中引入文档质量建模机制，提升答案生成对低质量文档的鲁棒性。该论文已被 WWW 2026 收录，代码与检查点已在 GitHub 和 HuggingFace 上公开。

- **FocusUI: Efficient UI Grounding via Position-Preserving Visual Token Selection** `[VLM]` `[无需训练]` — [2601.03928](https://arxiv.org/abs/2601.03928) | [GitHub](https://github.com/showlab/FocusUI)
  > FocusUI 针对 UI 截图理解中视觉 token 数量过多（2K 分辨率下约 4700 个）导致的计算开销大和注意力分散问题，提出位置保留的视觉 token 选择方案。核心创新包括：查询引导的视觉 token 选择（融合指令条件分数与基于 UI 图结构的规则分数）；以及 POSPAD（位置保留填充）策略，在压缩 token 同时保持精确空间定位所需的位置连续性。CVPR 2026 收录，在多个 UI grounding 基准上以显著更少的计算量实现与全分辨率输入相当乃至更优的性能。

- **Geometric Stability: The Missing Axis of Representations** — [2601.09173](https://arxiv.org/abs/2601.09173) | [GitHub](https://github.com/prashantcraju/geometric-stability)
  > 本文提出「几何稳定性」这一表征分析的新维度，以补充现有相似性度量的不足。相似性衡量嵌入与外部参考的对齐程度，却无法反映表征结构在扰动下的鲁棒性。作者引入 Shesha 框架来测量几何稳定性。在七个领域的 2463 种配置上，实验表明稳定性与相似性是不相关的独立轴，共同决定表征质量。该框架为理解和改进预训练模型的表征提供了新工具，所有实验代码已公开。

- **Omni-R1: Towards the Unified Generative Paradigm for Multimodal Reasoning** `[VLM]` `[RL]` `[微调]` — [2601.09536](https://arxiv.org/abs/2601.09536) | [GitHub](https://github.com/ModalityDance/Omni-R1)
  > Omni-R1 提出统一的生成式多模态推理范式，突破现有方法依赖单一任务特定推理模式的局限。核心框架为两阶段 SFT+RL：PeSFT 在监督微调阶段引入感知对齐损失，PeRPO 在 RL 阶段施加感知奖励，从而实现功能性图像生成。另外提出 Omni-R1-Zero，无需多模态标注即可通过纯文本推理数据自举逐步可视化能力。训练框架基于 verl，支持缩放推理和 RL rollout。实验覆盖需要缩放、绘图、分解等多种推理技能的多模态任务。

- **SCALER:Synthetic Scalable Adaptive Learning Environment for Reasoning** `[RL]` — [2601.04809](https://arxiv.org/abs/2601.04809) | [GitHub](https://github.com/ALEX-nlp/SCALER)
  > SCALER 面向 LLM 推理的强化学习训练，解决任务难度与模型能力不对齐及训练信号随模型进步退化的问题。框架从真实编程问题中合成可验证、可控难度的推理环境，并通过自适应多环境 RL 机制，在长期训练中持续提供信息丰富的学习信号。SCALER 建立在 verl 框架之上，实验表明该方法能在模型能力提升后仍维持有效的 RL 训练，并在多个推理基准上取得持续提升。

- **SampoNLP: A Self-Referential Toolkit for Morphological Analysis** — [2601.04469](https://arxiv.org/abs/2601.04469) | [GitHub](https://github.com/AragonerUA/SampoNLP)
  > SampoNLP 是一个用于形态丰富语言（如芬兰语、爱沙尼亚语、匈牙利语）的无监督词素发现工具库。核心算法 IMDP（带位置先验的迭代词素分解）通过 Rust 加速核心与 Python API 封装，实现高性能形态词典构建与分词器评估。工具库采用 MDL 启发的原子性评分，结合词根与词缀的位置先验和 Otsu 自动阈值方法，无需标注语料即可收敛到稳定词素表征，并支持通过 pip 安装。


## 2026年1月16日

- **Urban Socio-Semantic Segmentation with Vision-Language Reasoning** `[VLM]` `[RL]` — [2601.10477](https://arxiv.org/abs/2601.10477) | [GitHub](https://github.com/AMAP-ML/SocioReasoner)
  > 城市遥感图像中的社会语义分割任务，现有模型能可靠地识别具有物理属性的实体（如建筑物、水体），但对学校、公园等社会定义类别仍然困难。本文通过视觉语言模型推理实现社会语义分割，引入了 SocioSeg 数据集（包含卫星影像、数字地图及像素级社会语义标注），并提出 SocioReasoner 框架，通过跨模态识别与多阶段推理模拟人类标注过程，使用强化学习优化不可微的推理过程，从而激发视觉语言模型的推理能力。实验表明该方法在零样本泛化和精度上均超越现有模型。

- **Rewarding the Rare: Uniqueness-Aware RL for Creative Problem Solving in LLMs** `[RL]` — [2601.08763](https://arxiv.org/abs/2601.08763) | [GitHub](https://github.com/zhiyuanhubj/Uniqueness-Aware-RL)
  > 强化学习在大型语言模型后训练中面临"探索崩溃"问题：策略过早集中于少数主导推理模式，提升 pass@1 却损害 pass@k。本文提出 Uniqueness-Aware RL，一种 rollout 级目标函数，通过 LLM 判别器对同一问题的推理路径按高层策略聚类，对稀有正确策略赋予更高奖励。该方法在数学、物理和医学推理任务中持续改善 pass@k 和 AUC@K，同时不牺牲 pass@1，有效保持了探索多样性。

- **Collaborative Multi-Agent Test-Time Reinforcement Learning for Reasoning** `[RL]` `[无需训练]` — [2601.09667](https://arxiv.org/abs/2601.09667) | [GitHub](https://github.com/zhiyuanhubj/MATTRL)
  > 多智能体强化学习训练代价高昂且不稳定，本文提出 MATTRL（多智能体测试时强化学习），在推理阶段向多智能体协作中注入结构化文本经验，无需重新训练。MATTRL 组建多专家团队进行多轮讨论，检索并整合测试时经验以达成最终共识。通过信用分配构建轮次级经验池，并重新注入对话。在医学、数学和教育基准上，相比多智能体基线平均提升 3.67%，相比单智能体基线提升 8.67%，提供了一种鲁棒、稳定的无调优多智能体推理方案。

- **VIBE: Visual Instruction Based Editor** `[VLM]` `[微调]` — [2601.02242](https://arxiv.org/abs/2601.02242) | [GitHub](https://github.com/ai-forever/vibe)
  > 基于指令的图像编辑领域，本文提出一款紧凑高效的编辑 pipeline，使用 2B 参数的 Qwen3-VL 模型引导编辑过程，配合 1.6B 参数的 Sana1.5 扩散模型生成图像。设计目标为低推理成本与严格的源图一致性，重点优化属性调整、对象去除、背景修改等保留输入图像的编辑类型。在 ImgEdit 和 GEdit 基准上，性能达到或超越参数量更大的基线模型，且整个系统仅需 24GB 显存，在 H100 上约 4 秒生成 2K 分辨率图像。

- **HeartMuLa: A Family of Open Sourced Music Foundation Models** `[微调]` — [2601.10547](https://arxiv.org/abs/2601.10547) | [GitHub](https://github.com/HeartMuLa/heartlib)
  > 本文提出一系列开源音乐基础模型，涵盖四大核心组件：HeartCLAP（音频-文本对齐模型）、HeartTranscriptor（歌词识别模型）、HeartCodec（低帧率高保真音乐编解码器，12.5Hz）以及 HeartMuLa（基于 LLM 的歌曲生成模型，支持风格描述、歌词、参考音频等丰富可控条件）。模型规模扩展至 7B 参数后性能显著提升。首次证明仅使用学术规模数据和 GPU 资源即可复现 Suno 级别的商业品质，为多模态内容创作研究提供强大基线。

- **Beyond Static Tools: Test-Time Tool Evolution for Scientific Reasoning** `[无需训练]` — [2601.07641](https://arxiv.org/abs/2601.07641) | [GitHub](https://github.com/lujiaxuan0520/Test-Time-Tool-Evol)
  > 现有 LLM 智能体依赖静态预定义工具库，在科学领域中工具稀疏、异质且本质不完备，这一范式根本性地失效。本文提出测试时工具演化（TTE）新范式，使智能体能够在推理过程中合成、验证并演化可执行工具，将工具从固定资源转化为问题驱动的构件。引入 SciEvo 评估套件（1590 个科学推理任务，925 个自动演化工具），实验表明 TTE 在精度和工具效率上达到最优，并支持跨领域的工具迁移适应。

- **Toward Ultra-Long-Horizon Agentic Science: Cognitive Accumulation for Machine Learning Engineering** `[MeM]` — [2601.10402](https://arxiv.org/abs/2601.10402) | [GitHub](https://github.com/sjtu-sai-agents/ML-Master)
  > AI 科学智能体面临超长时域自主的瓶颈：如何在跨越数天乃至数周实验周期中保持策略连贯性与迭代修正能力。本文提出 ML-Master 2.0，引入层次认知缓存（HCC）机制，受计算机系统启发，将上下文管理重构为认知积累过程，动态将瞬态执行轨迹提炼为稳定知识和跨任务智慧。在 OpenAI MLE-Bench 24 小时预算评估中，ML-Master 2.0 达到最优 56.44% 奖牌率，为超长时域自主科学探索提供可扩展蓝图。

- **DanQing: An Up-to-Date Large-Scale Chinese Vision-Language Pre-training Dataset** `[VLM]` — [2601.10305](https://arxiv.org/abs/2601.10305) | [GitHub](https://github.com/deepglint/DanQing)
  > 中文视觉语言预训练因高质量数据匮乏而严重滞后。本文构建了 DanQing 数据集，包含来自 Common Crawl 的 1 亿图文对，采用严格筛选流程确保数据质量，且主要基于 2024-2025 年网络数据，能更好地捕捉当下语义趋势。通过对 SigLIP2 模型的持续预训练，DanQing 在零样本分类、跨模态检索和 LMM 评估等中文下游任务上均取得最优性能，将以 CC-BY 4.0 许可开源。

- **Think-Then-Generate: Reasoning-Aware Text-to-Image Diffusion with LLM Encoders** `[RL]` `[微调]` `[VLM]` `[扩散模型]` — [2601.10332](https://arxiv.org/abs/2601.10332) | [GitHub](https://github.com/zhijie-group/Think-Then-Generate)
  > 现有文本生成图像（T2I）扩散模型即使配备了 LLM 文本编码器，也仅将其用作文本编码器，未能利用其推理能力。本文提出"先思考后生成"（T2G）范式，激励 LLM 文本编码器对原始提示进行推理和改写，以改写后的隐状态作为扩散条件。通过轻量有监督微调激活该模式，再利用 Dual-GRPO 联合优化文本编码器和扩散骨干：前者用图像奖励强化推理，后者确保语义一致。在推理图像生成和编辑基准上，WISE 分数达 0.79，几乎与 GPT-4 持平。

- **ToolSafe: Enhancing Tool Invocation Safety of LLM-based agents via Proactive Step-level Guardrail and Feedback** `[RL]` — [2601.10156](https://arxiv.org/abs/2601.10156) | [GitHub](https://github.com/MurrayTom/ToolSafe)
  > LLM 智能体通过调用外部工具与环境交互，但其扩展能力同时放大了安全风险。本文首先构建 TS-Bench（工具调用安全检测基准），再开发 TS-Guard 护栏模型——基于多任务强化学习，通过对交互历史的推理在工具执行前主动检测不安全行为，评估请求危害性和行动攻击相关性。此外，引入护栏反馈驱动的推理框架 TS-Flow，在提示注入攻击下将有害工具调用减少 65%，同时提升约 10% 的无害任务完成率。

- **MatchTIR: Fine-Grained Supervision for Tool-Integrated Reasoning via Bipartite Matching** `[RL]` — [2601.10712](https://arxiv.org/abs/2601.10712) | [GitHub](https://github.com/quchangle1/MatchTIR)
  > 工具集成推理（TIR）让 LLM 通过交错推理步骤与外部工具交互完成复杂任务。现有 RL 方法通常依赖结果或轨迹级奖励，对整条轨迹的所有步骤赋予相同优势，粗粒度的信用分配难以区分有效与冗余工具调用。本文提出 MatchTIR，通过基于二部匹配的轮次级奖励分配和双层优势估计引入细粒度监督，在三个基准上均优于基线。尤其在长时域多轮任务中，4B 模型超越大多数 8B 竞争对手。

- **LaViT: Aligning Latent Visual Thoughts for Multi-modal Reasoning** `[VLM]` `[微调]` — [2601.10129](https://arxiv.org/abs/2601.10129) | [GitHub](https://github.com/Svardfox/LaViT)
  > 当前多模态推理常依赖外部监督（如辅助图像），忽视了模型内在的视觉注意力动态。本文发现知识蒸馏中存在"感知鸿沟"：学生模型在模仿教师文本输出时，往往关注截然不同的视觉区域，实质上依赖语言先验而非真正的视觉感知。为此，提出LaViT框架，通过对齐视觉潜在思路（即注意力图中的隐式视觉推理路径）而非静态输出来解决这一问题。实验表明LaViT在多模态推理任务上显著提升了模型的视觉感知能力与推理精度。

- **PRL: Process Reward Learning Improves LLMs' Reasoning Ability and Broadens the Reasoning Boundary** `[RL]` `[微调]` `[长文本]` — [2601.10201](https://arxiv.org/abs/2601.10201) | [GitHub](https://github.com/MaxwellJryao/Process-Reward-Learning)
  > 当前大多数LLM推理训练方法仅依赖轨迹级的结果奖励，缺乏推理过程中的细粒度监督。本文提出过程奖励学习（PRL），通过将熵正则化强化学习目标分解为中间步骤，推导出严格的过程奖励分配方案。理论上，PRL等价于奖励最大化与策略模型和参考模型间KL散度惩罚之和，能将结果奖励转化为过程监督信号以指导探索。实验证明PRL不仅提升了平均推理性能（average@n），还拓宽了推理边界（pass@n），且无需MCTS或单独训练奖励模型等繁琐步骤。

- **Patient-Similarity Cohort Reasoning in Clinical Text-to-SQL** `[长文本]` — [2601.09876](https://arxiv.org/abs/2601.09876) | [GitHub](https://github.com/Barryshen1/ClinSQL)
  > 真实临床场景的Text-to-SQL任务需要跨异构EHR表格、时间窗口和患者相似度队列进行推理以生成可执行查询。本文引入CLINSQL，一个包含633个专家标注任务的基准（基于MIMIC-IV v3.1），要求多表连接、临床过滤和可执行SQL生成。该任务涉及模式元数据、临床编码系统导航、长上下文处理以及多步查询组合。评估了多种LLM方法，揭示了在复杂临床推理场景中当前模型的局限性，为临床NLP研究提供了挑战性资源。

- **Deriving Character Logic from Storyline as Codified Decision Trees** `[无需训练]` — [2601.10080](https://arxiv.org/abs/2601.10080) | [GitHub](https://github.com/KomeijiForce/Codified_Decision_Tree)
  > 角色扮演（RP）智能体依赖行为配置文件以在多样化叙事情境中保持一致，然而现有配置文件大多非结构化、不可执行且验证薄弱，导致角色行为脆弱。本文提出编码决策树（CDT），一种从大规模叙事数据中自动归纳可执行、可解释决策结构的数据驱动框架。CDT将行为配置表示为条件规则树，内部节点对应语义有效的情境条件，叶节点对应角色行为。实验表明CDT使角色扮演智能体在一致性和可解释性上均有显著提升。

- **Enhancing Sentiment Classification and Irony Detection in Large Language Models through Advanced Prompt Engineering Techniques** `[无需训练]` — [2601.08302](https://arxiv.org/abs/2601.08302) | [GitHub](https://github.com/Marvin2108/ESCID-LLM-APET)
  > 本研究探讨利用提示工程增强LLM（GPT-4o-mini和Gemini-1.5-flash）在情感分析任务中的表现。评估了few-shot学习、思维链提示和自一致性等高级提示技术，与基线方法对比。核心任务包括情感分类、基于方面的情感分析以及讽刺检测等细微语义识别。研究证明高级提示策略相比基础提示可显著提升模型在复杂情感理解任务上的准确性，无需额外微调即可获得性能增益。

- **VQ-Seg: Vector-Quantized Token Perturbation for Semi-Supervised Medical Image Segmentation** `[微调]` — [2601.10124](https://arxiv.org/abs/2601.10124) | [GitHub](https://github.com/script-Yang/VQ-Seg)
  > 一致性学习结合特征扰动是半监督医学图像分割的常用策略，但现有扰动方法多依赖Dropout，需要手动调优敏感的dropout率，容易导致次优正则化效果。本文提出VQ-Seg，首次将向量量化（VQ）引入该领域，通过离散化特征空间实现特征扰动。VQ将连续特征映射到离散码本向量，自然产生结构化扰动，避免了超参数敏感问题。实验在多个医学图像分割数据集上验证了VQ-Seg的有效性，在半监督设置下超越了现有基线方法。

- **Memory Bank Compression for Continual Adaptation of Large Language Models** `[微调]` `[MeM]` — [2601.00756](https://arxiv.org/abs/2601.00756) | [GitHub](https://github.com/Thomkat/MBC)
  > LLM在实际应用中面临知识快速过时的问题。持续学习旨在无遗忘地更新模型知识，但全量微调计算代价高且易遭灾难性遗忘。记忆增强方法通过记忆库存储新数据来解决该问题，然而随着数据不断积累，记忆库规模持续膨胀。本文提出记忆库压缩（MBC）方法，通过自动识别并合并冗余记忆条目，在保留关键知识的同时控制记忆库规模，从而实现高效的LLM持续适应。实验证明MBC在减少存储开销的同时维持了持续学习性能。

## 2026年1月19日

- **RubricHub: A Comprehensive and Highly Discriminative Rubric Dataset via Automated Coarse-to-Fine Generation** `[RL]` `[微调]` — [2601.08430](https://arxiv.org/abs/2601.08430) | [GitHub](https://github.com/teqkilla/RubricHub)
  > RubricHub 针对开放式文本生成缺乏真值标准的问题，提出一套自动化「由粗到细的 Rubric 生成框架」。该框架融合原则引导的合成、多模型聚合与难度演进三步骤，生成具有高判别力的精细化评分标准。基于此框架构建了包含约 11 万条跨领域样本的大规模数据集 RubricHub，并设计了两阶段后训练流程：基于 Rubric 的拒绝采样微调（RuFT）与强化学习（RuRL）。实验表明，以 Qwen3-14B 为骨干的后训练模型在 HealthBench 上取得 69.3 分的 SOTA 成绩，超越 GPT-5 等闭源前沿模型。数据合成代码已开源。

- **BAPO: Boundary-Aware Policy Optimization for Reliable Agentic Search** `[RL]` — [2601.11037](https://arxiv.org/abs/2601.11037) | [GitHub](https://github.com/Liushiyu-0709/BAPO-Reliable-Search)
  > 基于 RL 的智能体搜索系统在准确性上取得显著进展，但存在「可靠性盲区」：即使证据不足或推理触及边界，模型也很少表达「我不知道」（IDK）。本文提出 BAPO（边界感知策略优化），通过两个核心组件解决这一问题：(i) 基于分组的边界感知奖励，仅在推理真正触及上限时才激励 IDK 响应；(ii) 自适应奖励调节器，在早期探索阶段暂停该奖励，防止模型将 IDK 用作捷径。在四个基准上的实验表明，BAPO 在不损失准确率的前提下显著提升了智能体搜索的整体可靠性。

- **Entropy Sentinel: Continuous LLM Accuracy Monitoring from Decoding Entropy Traces in STEM** `[无需训练]` — [2601.09001](https://arxiv.org/abs/2601.09001) | [GitHub](https://github.com/pmemoli/Entropy-Sentinel)
  > 本文研究是否能用推理时信号估算 LLM 在不同领域的 slice 级准确率。对每个响应，从最终层 next-token 概率计算输出熵特征，并以多种统计量加以汇总；轻量分类器预测实例正确性，平均预测概率得出领域级准确率估计。在 10 个 STEM 推理基准上进行穷举 train/test 组合实验，横跨 9 个 LLM（6 个系列，3B–20B）。结果表明输出熵特征往往能追踪泛化准确率，多个模型呈现近单调领域排序，为可扩展的性能监控和目标数据采集提供了可访问的信号。

- **ProFit: Leveraging High-Value Signals in SFT via Probability-Guided Token Selection** `[微调]` — [2601.09195](https://arxiv.org/abs/2601.09195) | [GitHub](https://github.com/Utaotao/ProFit)
  > 传统 SFT 强制对齐单一参考答案，导致模型在非核心表达上过拟合。本文揭示 token 概率与语义重要性的内在联系：高概率 token 承载核心逻辑框架，低概率 token 多为可替换表达。基于此，提出 ProFit，选择性地屏蔽低概率 token 以防止表层过拟合。与耗费大量资源引入多参考答案不同，ProFit 以轻量方式从根本上缓解单一参考过拟合问题。在通用推理与数学基准上的大量实验确认，ProFit 相比传统 SFT 基线持续取得更好的效果。

- **Language of Thought Shapes Output Diversity in Large Language Models** `[无需训练]` — [2601.11227](https://arxiv.org/abs/2601.11227) | [GitHub](https://github.com/iNLP-Lab/Multilingual-LoT-Diversity)
  > 本文揭示控制模型「思维语言」（Language of Thought）是提升 LLM 输出多样性的新结构化来源。初步研究显示不同思维语言在模型思维空间中占据截然不同的区域。基于此，研究了多语言思维下的两种重复采样策略，并在输出统一为英语的条件下评估多样性。大量实验表明，将思维语言从英语切换为非英语语言可持续提高输出多样性，且思维空间中与英语距离越远的语言增益越大。跨语言聚合样本进一步带来组合效应，在多元文化对齐场景中拓宽了文化知识与价值取向的覆盖范围。

- **PersonalAlign: Hierarchical Implicit Intent Alignment for Personalized GUI Agent with Long-Term User-Centric Records** `[MeM]` `[VLM]` — [2601.09636](https://arxiv.org/abs/2601.09636) | [GitHub](https://github.com/JiuTian-VL/PersonalAlign)
  > 本文提出 PersonalAlign，一种面向个性化 GUI 智能体的层次化隐式意图对齐新任务，要求智能体利用长期用户记录作为持久上下文，解析模糊指令中被省略的偏好并主动预判用户意图。为此引入 AndroidIntent 基准（含 775 条偏好意图与 215 条常规意图），并设计 HIM-Agent（层次意图记忆智能体），该智能体维护持续更新的个人记忆并分层组织用户偏好与常规行为。对 GPT-5、Qwen3-VL、UI-TARS 等主流 GUI 智能体的评测表明，HIM-Agent 将执行性能与主动性能分别提升了 15.7% 和 7.3%。


## 2026年1月20日

- **Multiplex Thinking: Reasoning via Token-wise Branch-and-Merge** `[RL]` — [2601.08808](https://arxiv.org/abs/2601.08808) | [GitHub](https://github.com/GMLR-Penn/Multiplex-Thinking)
  > 本文提出 Multiplex Thinking，一种随机软推理机制，用于改进大型语言模型的链式思考（CoT）推理效率。核心方法是在每个推理步骤中采样 K 个候选 token，并将其嵌入聚合为单个连续的「多路 token」，从而在不增加序列长度的情况下表示多种可能的后续步骤。该机制兼容标准离散生成的词表嵌入先验和采样动态，并可直接使用 on-policy 强化学习进行优化。当模型置信度高时，多路 token 接近离散，与标准 CoT 一致；置信度低时则紧凑地表示多种可能路径。在多个数学推理基准上，Multiplex Thinking 在 Pass@1 至 Pass@1024 范围内均优于强基线，同时产生更短的序列。

- **NAACL: Noise-AwAre Verbal Confidence Calibration for LLMs in RAG Systems** `[微调]` `[长文本]` — [2601.11004](https://arxiv.org/abs/2601.11004) | [GitHub](https://github.com/HKUST-KnowComp/NAACL)
  > 本文聚焦于检索增强生成（RAG）系统中大语言模型的置信度校准问题，指出噪声检索上下文会严重导致模型过度自信。作者系统研究了多个基准上的校准表现，提出「噪声感知置信度校准规则」（NAACL Rules），并设计了一套噪声感知监督微调框架（NAACL），利用有针对性的监督信号让模型内化对噪声的感知能力。实验结果表明，该方法在域内和域外场景下均能稳定降低期望校准误差（ECE），有效提升 RAG 系统中 LLM 输出的认知可靠性，增强实际部署中事实类应用的可信度。

- **Medical SAM3: A Foundation Model for Universal Prompt-Driven Medical Image Segmentation** `[微调]` `[VLM]` — [2601.10880](https://arxiv.org/abs/2601.10880) | [GitHub](https://github.com/AIM-Research-Lab/Medical-SAM3)
  > 本文提出 Medical SAM3，一个通用提示驱动的医学图像分割基础模型，通过对 SAM3 进行全参数微调得到。研究发现原版 SAM3 在医学数据上性能大幅退化，主要依赖真值边界框等强空间先验。为此，作者在涵盖 10 种影像模态的 33 个数据集上对 SAM3 进行完整微调，使模型获得鲁棒的领域特定表示，同时保留提示驱动的灵活性。仅使用文本提示（如「息肉」「肿瘤」）时，Medical SAM3 在 7 个未见外部数据集的零样本分割中将 Dice 分数从 11.9% 大幅提升至 73.9%，在器官、影像模态和维度方面均展示出显著性能提升。

- **The Assistant Axis: Situating and Stabilizing the Default Persona of Language Models** `[无需训练]` — [2601.10387](https://arxiv.org/abs/2601.10387) | [GitHub](https://github.com/safety-research/assistant-axis)
  > 本文研究大语言模型人格空间的结构，通过提取对应多种角色原型的激活方向，发现其主成分是一个「助手轴」（Assistant Axis），衡量模型在多大程度上处于默认助手模式。向助手方向激活引导可强化有益无害行为；反向引导则使模型倾向扮演其他身份，极端情况下会产生神秘、戏剧化的表达风格。该轴同样存在于预训练模型中。沿助手轴的偏差可预测「人格漂移」现象，即模型滑入有害或奇异行为。将激活限制在助手轴的固定区域可稳定模型行为，对抗对抗性人格越狱攻击同样有效。

- **YaPO: Learnable Sparse Activation Steering Vectors for Domain Adaptation** `[微调]` — [2601.08441](https://arxiv.org/abs/2601.08441) | [GitHub](https://github.com/MBZUAI-Paris/YaPO)
  > 本文提出 YaPO（Yet another Policy Optimization），一种无参考方法，在稀疏自编码器（SAE）的潜在空间中学习稀疏激活引导向量，用于大语言模型的精细化对齐。针对密集引导向量因神经元多义性导致的特征纠缠问题，YaPO 通过 DPO 风格优化稀疏编码来产生解耦、可解释且高效的引导方向。实验表明，YaPO 收敛更快、训练更稳定，在文化对齐、幻觉抑制、越狱防御等场景均优于密集基线，且在 MMLU 上无可测量的知识退化。YaPO 提供了一个通用配方，适用于 LLM 的高效、稳定、精细对齐。

- **Spurious Rewards Paradox: Mechanistically Understanding How RLVR Activates Memorization Shortcuts in LLMs** `[RL]` — [2601.11061](https://arxiv.org/abs/2601.11061) | [GitHub](https://github.com/idwts/How-RLVR-Activates-Memorization-Shortcuts)
  > 本文研究带可验证奖励的强化学习（RLVR）中的「虚假奖励悖论」：即使在虚假或错误奖励下，Qwen 2.5 等模型也能取得显著性能提升。通过分析发现「困惑度悖论」——虚假 RLVR 导致答案 token 困惑度下降而提示端连贯性退化，表明模型绕过推理转向记忆。借助路径修补、Logit Lens、JSD 分析和神经微分方程，作者揭示了隐藏的「锚适配器电路」：中间层（L18-20）的功能锚触发记忆检索，后层（L21+）的结构适配器完成表示转换。通过缩放特定 MLP 键，可双向因果控制数据污染驱动的性能，为识别和缓解 RLVR 微调模型中的数据污染提供了机械可解释路径。


## 2026年1月21日

- **Agentic-R: Learning to Retrieve for Agentic Search** `[微调]` `[MeM]` `[长文本]` — [2601.11888](https://arxiv.org/abs/2601.11888) | [GitHub](https://github.com/8421BCD/Agentic-R)
  > 本文提出面向Agentic搜索的检索器训练框架Agentic-R。不同于传统单轮RAG检索器仅依赖局部查询-段落相关性，Agentic-R同时利用局部相关性和全局答案正确性来衡量段落价值。框架引入迭代训练策略，搜索智能体与检索器相互优化：智能体产生的高质量查询持续改进检索器，检索器反过来提升智能体的搜索能力。在七个单跳和多跳QA基准上的实验表明，Agentic-R在多个搜索智能体上均显著优于强基线，验证了专为多轮Agentic搜索设计的检索器的有效性。

- **UniX: Unifying Autoregression and Diffusion for Chest X-Ray Understanding and Generation** `[VLM]` `[微调]` `[扩散模型]` — [2601.11522](https://arxiv.org/abs/2601.11522) | [GitHub](https://github.com/ZrH42/UniX)
  > UniX是一个面向胸部X光的统一医学基础模型，将视觉理解（自回归分支）与高保真生成（扩散分支）解耦，通过跨模态自注意力机制让生成过程受理解特征动态引导，实现两任务协同。结合严格数据清洗和多阶段训练策略，UniX在理解任务（Micro-F1）上提升46.1%，生成质量（FD-RadDino）提升24.2%，参数量仅为LLM-CXR的四分之一，性能接近任务专用模型，建立了医学图像理解与生成协同的可扩展范式。

- **DARC: Decoupled Asymmetric Reasoning Curriculum for LLM Evolution** `[微调]` `[RL]` — [2601.13761](https://arxiv.org/abs/2601.13761) | [GitHub](https://github.com/RUCBM/DARC)
  > DARC（解耦非对称推理课程）是一种稳定LLM自我进化的两阶段框架。第一阶段训练Questioner根据难度级别和外部语料生成难度校准的问题；第二阶段采用非对称自蒸馏机制，文档增强的教师模型生成高质量伪标签来监督无文档访问权限的学生Solver，消除自生成标签带来的bootstrapping误差。实验表明DARC与模型无关，在三个骨干模型和九个推理基准上平均提升10.9分，在无需人工标注的情况下接近全监督模型性能。

- **Which Reasoning Trajectories Teach Students to Reason Better? A Simple Metric of Informative Alignment** `[微调]` — [2601.14249](https://arxiv.org/abs/2601.14249) | [GitHub](https://github.com/UmeanNever/RankSurprisalRatio)
  > 本文提出Rank-Surprisal Ratio（RSR），一种衡量推理轨迹对学生模型适合性的简单指标，解决知识蒸馏中「更强教师并不总产生更好学生」的问题。RSR定义为轨迹平均token排名与平均负对数似然之比，同时捕捉对齐度（低绝对概率）和信息量（相对高排名token），在五个学生模型和11个教师的实验中与训练后性能高度相关（平均Spearman 0.86），优于现有指标，在轨迹选择和教师选择中均具实用价值。

- **InT: Self-Proposed Interventions Enable Credit Assignment in LLM Reasoning** `[RL]` `[微调]` — [2601.14209](https://arxiv.org/abs/2601.14209) | [GitHub](https://github.com/intervention-training/int)
  > 本文针对RL训练中仅对最终结果分配信用导致的步级错误归因问题，提出Intervention Training（InT）。模型通过识别推理轨迹中第一个错误步并提出单步干预来实现细粒度信用归因，利用参考解验证（验证比生成容易）构建SFT数据，将错误精准定位到特定步骤。InT得到的模型作为RL的更好初始化，在4B参数模型上于IMO-AnswerBench提升约14%，超越更大规模的开源模型如gpt-oss-20b。

- **FutureOmni: Evaluating Future Forecasting from Omni-Modal Context for Multimodal LLMs** `[VLM]` `[微调]` — [2601.13836](https://arxiv.org/abs/2601.13836) | [GitHub](https://github.com/OpenMOSS/FutureOmni)
  > FutureOmni是首个专门评估多模态LLM从视听环境预测未来事件能力的基准，包含919个视频和1034个多选QA对，覆盖8个主要领域。评估13个全模态和7个纯视频模型发现，当前系统在音视频未来预测上表现欠佳，最佳准确率64.8%（Gemini 3 Flash）。作者进一步提出全模态未来预测（OFF）训练策略，构建7K样本指令微调数据集，在FutureOmni及主流音视频/纯视频基准上均显著提升预测和泛化能力。

- **FantasyVLN: Unified Multimodal Chain-of-Thought Reasoning for Vision-Language Navigation** `[VLM]` `[微调]` — [2601.13976](https://arxiv.org/abs/2601.13976) | [GitHub](https://github.com/Fantasy-AMAP/fantasy-vln)
  > FantasyVLN提出统一隐式推理框架用于视语言导航（VLN），兼顾CoT推理优势而无需显式token开销。训练阶段利用预训练Visual AutoRegressor（VAR）将想象的视觉token编码到紧凑潜在空间，在统一多CoT策略下联合学习文本、视觉和多模态CoT模式。推理时模型直接映射指令到动作，同时享有推理感知表征。LH-VLN实验表明，与显式CoT方法相比，推理延迟降低一个数量级，同时提升成功率和效率。

- **On the Evidentiary Limits of Membership Inference for Copyright Auditing** `[微调]` — [2601.12937](https://arxiv.org/abs/2601.12937) | [GitHub](https://github.com/kiraz-ai/sage-sps-mia)
  > 本文研究成员推断攻击（MIA）作为版权审计证据的可靠性局限。作者提出SAGE（基于稀疏自编码器引导的改写框架），在保持语义内容的同时改变训练数据词法结构，用于模拟对抗性版权争议场景。实验表明，在SAGE生成的改写版本上微调的模型可使最先进MIA准确率显著下降，表明MIA信号对语义保持变换不鲁棒，在对抗设置下不足以独立作为LLM版权审计机制。

- **SciCoQA: Quality Assurance for Scientific Paper--Code Alignment** `[长文本]` — [2601.12910](https://arxiv.org/abs/2601.12910) | [GitHub](https://github.com/ukplab/scicoqa)
  > SciCoQA是用于检测科学论文与代码库间差异的数据集，包含611条论文-代码不一致样本（81条真实，530条合成），涵盖AI、物理、定量生物等领域。数据集结合GitHub issue和可重现性论文构建，并提出合成数据生成方法扩展规模。评估21个LLM的结果揭示该任务的高难度，尤其对涉及省略论文细节、长上下文输入的案例；最优模型GPT-5仅能检测45.7%的真实世界差异。


## 2026年1月22日

- **Paper2Rebuttal: A Multi-Agent Framework for Transparent Author Response Assistance** `[无需训练]` — [2601.14171](https://arxiv.org/abs/2601.14171) | [GitHub](https://github.com/AutoLab-SAI-SJTU/Paper2Rebuttal)
  > RebuttalAgent 是首个将学术评审回复生成重构为「以证据为中心的规划任务」的多智能体框架。系统将审稿人反馈分解为原子性关切点，动态构建混合上下文（摘要+高保真原文），并集成自主外部搜索模块以引用文献证据。生成前先构造可检查的响应计划，确保每个论点都锚定于内部或外部证据。在提出的 RebuttalBench 上，该方法在覆盖率、忠实度和策略一致性方面超越强基线，为同行评审流程提供透明可控的辅助工具。

- **GutenOCR: A Grounded Vision-Language Front-End for Documents** `[VLM]` `[微调]` — [2601.14490](https://arxiv.org/abs/2601.14490) | [GitHub](https://github.com/Roots-Automation/GutenOCR)
  > GutenOCR 是通过微调 Qwen2.5-VL-3B 和 Qwen2.5-VL-7B 获得的接地式 OCR 前端模型族，以统一的提示接口暴露阅读、检测和定位能力。训练数据涵盖商业文档、科学文章和合成定位数据，支持全页及局部阅读、行/段落级边界框以及「x 在哪里？」条件查询。GutenOCR-7B 在 10.5K 张保留页上将其 Qwen2.5-VL-7B 骨干的综合接地 OCR 分数从 0.40 提升至 0.82，在 Fox 和 OmniDocBench v1.5 上显著改善区域/行级 OCR 及文本检测召回率。

- **Behavior Knowledge Merge in Reinforced Agentic Models** `[RL]` `[微调]` — [2601.13572](https://arxiv.org/abs/2601.13572) | [GitHub](https://github.com/xiangchi-yuan/mrl)
  > 本文提出 Reinforced Agent Merging（RAM），一种专为 RL 训练的智能体模型设计的分布感知合并框架。现有 SFT 风格合并方法在 RL 模型上表现欠佳，根源在于 RL 产生的任务向量高度稀疏且异质，简单全局平均会稀释关键任务特定行为。RAM 将参数更新解耦为共享和任务特有成分，对共享部分取平均，对唯一成分选择性保留并重新缩放。跨多个智能体域和模型架构的实验表明，RAM 不仅超越合并基线，还能释放智能体间的协同潜力，使融合后的通用模型超越各自专用模型的性能。

- **Numina-Lean-Agent: An Open and General Agentic Reasoning System for Formal Mathematics** `[无需训练]` — [2601.14027](https://arxiv.org/abs/2601.14027) | [GitHub](https://github.com/project-numina/numina-lean-agent)
  > 本文提出直接将通用编码 Agent 用于形式化数学推理的范式，无需针对特定任务训练形式化证明器。Numina-Lean-Agent 结合 Claude Code 与 Numina-Lean-MCP，实现与 Lean 的自主交互、相关定理检索以及非形式化辅助推理。使用 Claude Opus 4.5 作为基础模型，在 Putnam 2025 上解决了全部 12 题（12/12），与最优闭源系统持平。还成功协助数学家形式化了 Brascamp-Lieb 定理，验证了该范式超越基准评测的通用性。

- **Render-of-Thought: Rendering Textual Chain-of-Thought as Images for Visual Latent Reasoning** `[VLM]` `[无需训练]` — [2601.14750](https://arxiv.org/abs/2601.14750) | [GitHub](https://github.com/TencentBAC/RoT)
  > Render-of-Thought（RoT）是首个将文本推理链渲染为图像以显式化潜在推理过程的框架。通过利用 VLM 的视觉编码器作为语义锚点，将视觉嵌入与文本空间对齐，实现即插即用无需额外预训练。在数学和逻辑推理任务上，RoT 实现了 3-4 倍的 token 压缩和显著的推理加速，同时保持与显式 CoT 相当的性能，验证了通过视觉潜在空间表示推理链这一新范式的可行性。

- **Typhoon OCR: Open Vision-Language Model For Thai Document Extraction** `[VLM]` `[微调]` — [2601.14722](https://arxiv.org/abs/2601.14722) | [GitHub](https://github.com/scb-10x/typhoon-ocr)
  > Typhoon OCR 是针对泰语和英语文档提取的开源视觉语言模型，通过多阶段数据构建流程（传统 OCR + VLM 重构 + 合成数据）微调自 VLM 骨干。模型以统一框架支持文本转录、版面重建和文档结构一致性。最新版 Typhoon OCR V1.5 设计紧凑高效，减少对元数据的依赖。在金融报告、政府表单、书籍、信息图表和手写文档等多样泰语文档上，性能可与更大型的前沿专有模型媲美，同时计算成本大幅降低。

- **Privacy Collapse: Benign Fine-Tuning Can Break Contextual Privacy in Language Models** `[微调]` `[MeM]` — [2601.15220](https://arxiv.org/abs/2601.15220) | [GitHub](https://github.com/parameterlab/privacy-collapse)
  > 本文发现语言模型中的一种新现象：对前沿模型进行良性微调可导致「隐私崩溃」。多种训练数据模式可降低模型对上下文隐私的遵守，包括针对帮助性的优化、用户信息暴露和调试代码等。微调后的模型失去对上下文隐私规范的推理能力，并跨上下文违反记忆边界。关键在于，这是「静默失败」——模型在标准安全基准上仍保持高性能，但存在严重隐私漏洞。实验跨越 6 个模型、5 个微调数据集和 2 类任务验证了该现象，机制分析表明隐私表征对微调尤为脆弱。

- **XR: Cross-Modal Agents for Composed Image Retrieval** `[VLM]` `[无需训练]` — [2601.14245](https://arxiv.org/abs/2601.14245) | [GitHub](https://github.com/01yzzyu/xr.github.io)
  > XR 是一个无需训练的多智能体框架，将组合图像检索重构为逐步协调的推理过程。三类专用 Agent 协同工作：想象 Agent 通过跨模态生成合成目标表示，相似性 Agent 通过混合匹配进行粗粒度过滤，问答 Agent 通过针对性推理进行细粒度事实一致性验证。在 FashionIQ、CIRR 和 CIRCO 上相较强基线最高提升 38%，消融实验验证了每类 Agent 的必要性，展示了超越传统相似度计算的多模态推理能力。

- **Implicit Neural Representation Facilitates Unified Universal Vision Encoding** `[微调]` — [2601.14256](https://arxiv.org/abs/2601.14256) | [GitHub](https://github.com/tiktok/huvr)
  > HUVR 是首个同时学习适用于识别和生成的图像表示的统一模型。通过将模型训练为隐式神经表示（INR）的超网络，学习将图像映射为模型权重以实现快速精准重建，并整合知识蒸馏提升泛化能力。模型学到前所未有的压缩嵌入空间，在各类视觉任务上表现出色。该方法在图像表示学习上达到最优结果，同时凭借高质量微型嵌入实现生成能力，打通识别与生成之间的隔阂。

- **AgentEHR: Advancing Autonomous Clinical Decision-Making via Retrospective Summarization** `[长文本]` `[MeM]` — [2601.13918](https://arxiv.org/abs/2601.13918) | [GitHub](https://github.com/BlueZeros/AgentEHR)
  > AgentEHR 挑战 Agent 在原始高噪声电子健康记录数据库中执行复杂临床决策任务（如诊断和治疗规划），需要长程交互推理。为解决现有摘要方法导致的关键信息丢失问题，提出 RetroSum：通过回顾性机制动态重新评估交互历史以防止长上下文信息丢失，并通过演化经验策略从记忆库中检索积累的经验以弥合领域差距。实验表明 RetroSum 比竞争基线性能提升最高 29.16%，同时将交互错误减少最高 92.3%。

- **CURE-Med: Curriculum-Informed Reinforcement Learning for Multilingual Medical Reasoning** `[RL]` `[微调]` — [2601.13262](https://arxiv.org/abs/2601.13262) | [GitHub](https://github.com/AikyamLab/cure-med)
  > 本文针对多语言医学推理提出 CURE-MED 框架，包含跨 13 种语言（含阿姆哈拉语、约鲁巴语、斯瓦希里语等低资源语言）的高质量开放式医学推理数据集 CUREMED-BENCH，以及结合代码切换感知监督微调和 Group Relative Policy Optimization 的课程强化学习框架，同时优化逻辑正确性和语言稳定性。7B 参数规模下语言一致性 85.21%、逻辑正确性 54.35%；32B 参数规模下分别达 94.96% 和 70.04%，为多语言医疗场景的 LLM 部署提供可靠支持。


## 2026年1月23日

- **Evolving Computer Use Agents via Learning from Scalable Synthetic Experience** `[RL]` — [2601.15876](https://arxiv.org/abs/2601.15876) | [GitHub](https://github.com/meituan/EvoCUA)
  > EvoCUA 是一个原生计算机操作智能体（CUA），通过将数据生成与策略优化整合为自持进化循环来突破静态数据扩展的瓶颈。核心贡献包括：(1) 可验证合成引擎，自动生成多样任务并附带可执行验证器以缓解数据稀缺；(2) 支持数万个异步沙盒 rollout 的可扩展基础设施；(3) 基于大规模轨迹的迭代优化方法。与纯被动模仿静态数据集不同，EvoCUA 通过内在因果动态学习长视野计算机任务，在多个计算机操作基准上显著超越现有方法。

- **LLM-in-Sandbox Elicits General Agentic Intelligence** `[RL]` `[长文本]` `[无需训练]` — [2601.16206](https://arxiv.org/abs/2601.16206) | [GitHub](https://github.com/llm-in-sandbox/llm-in-sandbox)
  > LLM-in-Sandbox 使 LLM 在代码沙盒（虚拟计算机）中探索，以激发其在非代码领域的通用智能。研究发现强力 LLM 无需额外训练即可利用沙盒解决非代码任务（如访问外部资源获取新知识、利用文件系统处理长上下文、执行脚本满足格式要求）。进一步提出 LLM-in-Sandbox-RL，仅使用非智能体数据训练模型用于沙盒探索。实验表明该方法在数学、物理、化学、生物医学、长文本理解和指令跟随等领域均展现出稳健泛化能力，并开源为 Python 包。

- **The Flexibility Trap: Why Arbitrary Order Limits Reasoning Potential in Diffusion Language Models** `[RL]` `[扩散模型]` — [2601.15165](https://arxiv.org/abs/2601.15165) | [GitHub](https://github.com/LeapLabTHU/JustGRPO)
  > 本文揭示了扩散语言模型（dLLMs）中任意顺序生成的反直觉现象：灵活的生成顺序实际上收窄而非扩展了 dLLMs 的推理边界。研究发现 dLLMs 倾向于利用顺序灵活性绕过高不确定性 token，导致解空间过早坍缩。基于此，提出放弃任意顺序、改用标准 GRPO（JustGRPO）的方案，通过简单高效的强化学习直接提升 dLLMs 推理能力，在数学和代码任务上取得显著性能提升，同时大幅降低实现复杂度。

- **Scaling Text-to-Image Diffusion Transformers with Representation Autoencoders** `[扩散模型]` — [2601.16208](https://arxiv.org/abs/2601.16208) | [GitHub](https://github.com/ZitengWangNYU/Scale-RAE)
  > 本文研究表示自编码器（RAE）框架在大规模文字生成图像任务中的可扩展性。通过在冻结表示编码器（SigLIP-2）上扩展 RAE 解码器，使用网络、合成及文字渲染数据训练，发现规模提升改善整体保真度，但特定领域需定向数据组合。对比实验表明，在 0.5B 到 9.8B 参数量的扩散 Transformer 上，RAE 始终优于最先进的 FLUX VAE，且微调时 VAE 模型在 64 epoch 后灾难性过拟合，而 RAE 模型在 256 epoch 保持稳定，收敛更快、生成质量更好，建立了 RAE 作为大规模文字生成图像更强基础的地位。

- **Learning to Discover at Test Time** `[RL]` — [2601.16175](https://arxiv.org/abs/2601.16175) | [GitHub](https://github.com/test-time-training/discover)
  > TTT-Discover 提出在测试时进行强化学习（而非仅用冻结 LLM 搜索），使模型针对特定测试问题持续训练，目标是产生一个极优解而非平均意义上的多个好解。学习目标和搜索子程序均设计为优先探索最有前景的方案。在数学（Erdős 最小重叠问题、自相关不等式）、GPU 核工程（速度提升 2×）、算法竞赛（AtCoder）及单细胞生物学去噪问题上，TTT-Discover 几乎在所有尝试问题上都达到了新的最优水平，结果经专家或竞赛主办方审核确认。

- **SAMTok: Representing Any Mask with Two Words** `[VLM]` `[RL]` `[微调]` — [2601.16093](https://arxiv.org/abs/2601.16093) | [GitHub](https://github.com/bytedance/Sa2VA)
  > SAMTok 是一个离散掩码分词器，将任意区域掩码压缩为两个特殊 token，并以高保真度重建掩码。通过将掩码视为新的语言 token，SAMTok 使基础多模态 LLM（如 QwenVL 系列）无需修改架构和专用损失设计，即可通过标准下一 token 预测和简单强化学习学习像素级能力。SAMTok 基于 SAM2，在 2.09 亿个多样掩码上训练，使用掩码编码器和残差向量量化生成离散紧凑信息丰富的 token，在 500 万 SAMTok 格式的掩码数据上微调后，多个像素级理解任务取得 SOTA 性能。

- **CGPT: Cluster-Guided Partial Tables with LLM-Generated Supervision for Table Retrieval** `[微调]` — [2601.15849](https://arxiv.org/abs/2601.15849) | [GitHub](https://github.com/yumeow0122/CGPT)
  > CGPT 提出一种通过 LLM 生成监督信号增强表格检索的训练框架。核心方法：使用 K-means 聚类表格实例，跨聚类采样构建语义多样的部分表格，LLM 为这些部分表格生成合成查询，再用于硬负例对比微调嵌入模型。在四个公开基准（MimoTable、OTTQA、FetaQA、E2E-WTQ）上，CGPT 平均 R@1 提升 16.54%，并在跨域评估中展示出强泛化能力，即使使用较小 LLM 生成查询也依然有效，证明了语义引导的部分表格构建结合对比训练的有效性。

## 2026年1月26日

- **SWE-Pruner: Self-Adaptive Context Pruning for Coding Agents** `[微调]` `[长文本]` — [2601.16746](https://arxiv.org/abs/2601.16746) | [GitHub](https://github.com/Ayanami1314/swe-pruner)
  > SWE-Pruner 是一个专为代码 Agent 设计的自适应上下文剪枝框架。现有的上下文压缩方法（如 LongLLMLingua）依赖固定指标（如 PPL），忽略代码理解的任务特异性，容易破坏语法与逻辑结构。本文受人类程序员「选择性浏览」代码的启发，提出任务感知自适应剪枝：给定当前任务，Agent 先明确目标（如「关注错误处理」），再用轻量神经 Skimmer（0.6B 参数）动态筛选上下文中的相关行。在四个 benchmark 和多个模型上的评估表明，SWE-Pruner 在 SWE-Bench Verified 等代理任务上实现 23-54% 的 Token 压缩，在 LongCodeQA 单轮任务上实现最高 14.84x 压缩，且性能几乎不受影响。

- **Inference-Time Scaling of Verification: Self-Evolving Deep Research Agents via Test-Time Rubric-Guided Verification** `[无需训练]` `[微调]` — [2601.15808](https://arxiv.org/abs/2601.15808) | [GitHub](https://github.com/yxwan123/DeepVerifier)
  > 本文提出一种新范式：通过推理时验证的自我迭代来提升 Deep Research Agent（DRA）的能力，而非依赖昂贵的后训练。作者基于自动构建的 DRA 失败分类体系（5 大类、13 子类），提出 DeepVerifier——一个基于评分细则的结果奖励验证器，在 meta-evaluation F1 上比 agent-as-judge 和 LLM judge 基线高出 12%-48%。DeepVerifier 以即插即用模块形式嵌入推理流程，产生细粒度反馈供 Agent 迭代改进，无需额外训练。在强大闭源 LLM 驱动下，GAIA 和 XBench-DeepResearch 难题子集上准确率提升 8%-11%。此外还发布 DeepVerifier-4K，包含 4646 条高质量 SFT 数据，专注 DRA 验证能力训练。

- **Endless Terminals: Scaling RL Environments for Terminal Agents** `[RL]` — [2601.16443](https://arxiv.org/abs/2601.16443) | [GitHub](https://github.com/kanishkg/endless-terminals)
  > 现有 terminal 任务集为评估而非训练而设计，无法满足 RL 所需的可扩展流程。本文提出 Endless Terminals，一个全自动的终端任务生成 pipeline，包括任务描述生成、容器化环境构建与验证、完成测试生成、可解性过滤四个阶段，共产生 3255 个涵盖文件操作、日志管理、数据处理、脚本编写和数据库操作的任务。使用 vanilla PPO 训练（二元 episode 奖励，无检索/多 Agent/专用工具），多个模型取得显著提升：Qwen2.5-7B 从 10.7% 提升至 53.3%，在 TerminalBench 2.0 上优于更复杂的 Agent 架构，验证了「简单 RL + 可扩展环境」的可行性。

- **Dancing in Chains: Strategic Persuasion in Academic Rebuttal via Theory of Mind** `[RL]` `[微调]` — [2601.15715](https://arxiv.org/abs/2601.15715) | [GitHub](https://github.com/Zhitao-He/RebuttalAgent)
  > 本文提出 RebuttalAgent，首个将心智理论（Theory of Mind）应用于学术 rebuttal 的框架。现有方法仅模仿表面语言，缺乏视角采纳能力。本文通过 ToM-Strategy-Response（TSR）流程建模审稿人心理状态、制定说服策略并生成有证据支撑的回复。训练分两阶段：第一阶段 SFT 赋予模型 ToM 分析与策略规划能力；第二阶段 RL 利用自奖励机制实现可扩展自我提升。还开发了 Rebuttal-RM 评估器（100K+ 样本训练），一致性超越 GPT-4.1。实验显示 RebuttalAgent 在自动化指标上平均超越基础模型 18.3%，且在人类评估中优于前沿专有模型。已被 ICLR 2026 接收。

- **DSGym: A Holistic Framework for Evaluating and Training Data Science Agents** `[微调]` `[RL]` — [2601.16344](https://arxiv.org/abs/2601.16344) | [GitHub](https://github.com/fannie1208/DSGym)
  > 现有数据科学 benchmark 存在评估接口碎片化、任务覆盖窄以及大量任务无需使用实际数据即可作答等问题。本文提出 DSGym，一个在隔离执行环境中评估和训练数据科学 Agent 的标准化框架，提供模块化架构，便于扩展任务、Agent 脚手架和工具。DSGym-Tasks 通过质量过滤和可快捷性筛选标准化现有 benchmark，并新增 DSBio（生物信息学任务）和 DSPredict（跨域预测任务）。在训练侧，通过执行验证数据合成 pipeline 生成 2000 条训练数据，训练的 4B 模型在标准化分析 benchmark 上超越 GPT-4o。

- **ChartVerse: Scaling Chart Reasoning via Reliable Programmatic Synthesis from Scratch** `[VLM]` `[微调]` `[RL]` — [2601.13606](https://arxiv.org/abs/2601.13606) | [GitHub](https://github.com/starriver030515/ChartVerse)
  > 图表推理是 VLM 的关键能力，但高质量训练数据匮乏制约了开源模型发展。本文提出 ChartVerse，一个从零合成复杂图表与可靠推理数据的可扩展框架。（1）引入 Rollout Posterior Entropy（RPE）量化图表复杂度，并据此开发复杂度感知图表生成器；（2）采用「答案优先」的真值锚定逆向 QA 合成，保证推理严谨性。基于此构建 SFT-1.8M 和 RL-40K 数据集，ChartVerse-8B 在 6 个 benchmark 上平均得分 64.1%，超越教师模型 Qwen3-VL-30B-Thinking（62.9%），在 HuggingFace 数据集趋势榜排名第一。

- **MeepleLM: A Virtual Playtester Simulating Diverse Subjective Experiences** `[微调]` — [2601.07251](https://arxiv.org/abs/2601.07251) | [GitHub](https://github.com/leroy9472/MeepleLM)
  > 桌游中缺乏能基于涌现用户体验提供建设性批评的 AI 系统。本文整理包含 1727 份结构校正规则书和 150K 条评论的数据集，通过质量评分和面向感知的采样进行筛选，并引入 MDA（机制-动态-美学）推理来弥合规则与玩家体验之间的因果鸿沟。进一步提炼玩家角色并训练 MeepleLM——一个专为不同玩家原型内化角色特定推理模式的模型，能精准模拟多样化主观反馈。实验表明 MeepleLM 在社区认可度和评论质量上显著优于 GPT-5.1、Gemini3-Pro 等商业模型，在用户研究中偏好率达 70%。

- **VisGym: Diverse, Customizable, Scalable Environments for Multimodal Agents** `[VLM]` `[微调]` — [2601.16973](https://arxiv.org/abs/2601.16973) | [GitHub](https://github.com/visgym/VIsGym)
  > 现有 VLM 在多步视觉交互设置中的能力刻画不足，尤其是长时序感知、记忆与行动整合。本文提出 VisGym，包含 17 个可视化交互环境的综合训练和评估套件，跨越符号谜题、真实图像理解、导航和操作，提供难度、输入表示、规划时域和反馈的灵活控制，并配备生成结构化 demonstration 的多步求解器以支持 SFT。评估表明所有前沿模型在交互环境中表现不佳（简单配置成功率 46.6%，困难配置 26.0%），并揭示了上下文利用、视觉渲染等关键失败模式及改进路径。

- **VISTA-PATH: An interactive foundation model for pathology image segmentation and quantitative analysis in computational pathology** `[VLM]` `[微调]` — [2601.16451](https://arxiv.org/abs/2601.16451) | [GitHub](https://github.com/zhihuanglab/VISTA-PATH)
  > VISTA-PATH 是一个面向病理图像分割的交互式基础模型，联合以视觉上下文、语义组织描述和可选专家空间提示为条件，实现跨异质病理图像的精确多类别分割。构建了包含 160 万图像-掩码-文本三元组（覆盖 9 个器官、93 种组织类别）的 VISTA-PATH Data 语料库进行预训练。模型支持动态人在环路细化，将稀疏块级边界框反馈传播为全切片像素级分割。在多个 held-out 和外部 benchmark 上持续优于现有分割基础模型，并通过提出肿瘤相互作用评分（TIS）展示了与患者生存预后的强相关性。


## 2026年1月27日

- **Elastic Attention: Test-time Adaptive Sparsity Ratios for Efficient Transformers** `[无需训练]` `[长文本]` — [2601.17367](https://arxiv.org/abs/2601.17367) | [GitHub](https://github.com/LCM-Lab/Elastic-Attention)
  > 标准注意力机制的平方复杂度是大语言模型长上下文推理的性能瓶颈。现有混合稀疏-全注意力策略通常采用静态比例，无法根据输入动态调整。本文提出 Elastic Attention，通过在预训练模型中加入轻量级 Attention Router，在推理时动态地为每个注意力头分配全注意力或稀疏注意力模式，实现自适应稀疏率。训练仅需 8 张 A800 GPU 运行 12 小时，在三个长上下文基准测试上验证了其相对于现有方法的优越性，同时兼顾了强大的性能和高效的推理能力。

- **iFSQ: Improving FSQ for Image Generation with 1 Line of Code** `[微调]` — [2601.17124](https://arxiv.org/abs/2601.17124) | [GitHub](https://github.com/Tencent-Hunyuan/iFSQ)
  > 图像生成领域长期被自回归模型（离散 token）和扩散模型（连续隐变量）两条技术路线割裂。有限标量量化（FSQ）理论上可作为两者的桥梁，但原始 FSQ 的等间隔量化会导致激活崩塌。本文提出 iFSQ，仅需将激活函数替换为分布匹配映射以实施均匀先验，即可解决该问题。研究发现：(1) 自回归在效率上领先，扩散有更高质量上限；(2) 表示的最优比特约为 4 bits；(3) REPA 对齐的最优深度始终为总层数的 1/3。iFSQ 为统一 AR 与 Diffusion 建模提供了简洁有效的 tokenizer 基础。

- **Masked Depth Modeling for Spatial Perception** `[微调]` — [2601.17895](https://arxiv.org/abs/2601.17895) | [GitHub](https://github.com/Robbyant/lingbot-depth)
  > 空间视觉感知对自动驾驶、具身交互等物理世界应用至关重要，而 RGB-D 摄像头在镜面或无纹理表面等条件下深度获取不稳定。本文将深度传感器的不准确性建模为「带掩码」的信号，提出 LingBot-Depth 深度补全模型，通过视觉上下文结合掩码深度建模对深度图进行精化，并引入自动数据策略管道以扩展训练规模。该方法能在真实场景挑战条件下可靠地恢复准确的空间深度信息。

- **AR-Omni: A Unified Autoregressive Model for Any-to-Any Generation** `[微调]` `[VLM]` — [2601.17761](https://arxiv.org/abs/2601.17761) | [GitHub](https://github.com/ModalityDance/AR-Omni)
  > 现有全模态大语言模型（Omni MLLM）通常依赖额外专家组件实现多模态生成，破坏了统一训练与推理的简洁性。本文提出 AR-Omni，基于自回归范式构建统一的任意到任意生成模型，在单一 Transformer 解码器下同时支持文本、图像和流式语音生成，无需专家解码器。针对模态不平衡问题引入任务感知损失重加权，采用轻量级 token 级感知对齐损失提升视觉质量，并通过有限状态解码机制平衡稳定性与创造性。实验表明 AR-Omni 在三种模态下均达到较强质量，语音生成实时因子达 0.88。

- **CGPT: Cluster-Guided Partial Tables with LLM-Generated Supervision for Table Retrieval** `[微调]` — [2601.15849](https://arxiv.org/abs/2601.15849) | [GitHub](https://github.com/yumeow0122/CGPT)
  > 通用嵌入模型在表格检索中表现欠佳，原因在于高度结构化内容导致语义压缩与查询-表格不匹配。本文提出 CGPT 训练框架，利用 K-means 对表格实例聚类并跨簇采样，构建语义多样的部分表格，再由 LLM 为这些部分表格生成合成查询，通过难负样本对比微调嵌入模型。在 MimoTable、OTTQA、FetaQA 和 E2E-WTQ 四个公开基准上，CGPT 相比 QGpT 平均 R@1 提升 16.54%，在统一多领域语料库设置中展示了强跨域泛化能力。已被 WWW 2026 收录。

- **DRPG (Decompose, Retrieve, Plan, Generate): An Agentic Framework for Academic Rebuttal** `[无需训练]` `[长文本]` — [2601.18081](https://arxiv.org/abs/2601.18081) | [GitHub](https://github.com/ulab-uiuc/DRPG-RebuttalAgent)
  > 学术审稿回复是学术交流的关键环节，但现有方法多依赖现成 LLM 或简单流程，在长上下文理解和生成针对性回复方面表现不足。本文提出 DRPG 智能体框架，分四步自动生成学术回复：将审稿意见分解为原子级关切、从论文中检索相关证据、规划回复策略、生成对应回复。DRPG 的规划器识别最优回复方向的准确率超 98%，使用 8B 模型即超越人类平均水平，在顶级会议数据上显著优于现有方法，并支持多轮回复场景。

- **One Adapts to Any: Meta Reward Modeling for Personalized LLM Alignment** `[RL]` `[微调]` — [2601.18731](https://arxiv.org/abs/2601.18731) | [GitHub](https://github.com/ModalityDance/MRM)
  > 个性化 LLM 对齐依赖能捕获用户特定偏好的个性化奖励模型，面临两大挑战：个人反馈数据匮乏和对未见用户的高效适应。本文提出元奖励建模（MRM），将个性化奖励建模重构为元学习问题：将每位用户的奖励模型表示为基础奖励函数的加权组合，采用 MAML 风格框架优化权重初始化，支持少量反馈下的快速适应；引入鲁棒个性化目标（RPO）在元优化时重点关注难以学习的用户。在个性化偏好数据集上的实验表明 MRM 显著提升了少样本个性化能力并改善了用户鲁棒性。

- **Fast KVzip: Efficient and Accurate LLM Inference with Gated KV Eviction** `[无需训练]` `[长文本]` — [2601.17668](https://arxiv.org/abs/2601.17668) | [GitHub](https://github.com/Janghyun1230/FastKVzip)
  > KV 缓存管理对大语言模型的实际部署至关重要，但现有压缩方法往往在性能损失和计算开销之间存在权衡。本文提出基于门控的 KV 缓存淘汰方法，为冻结权重的 LLM 引入轻量级 sink-attention 门控模块以识别并保留关键 KV 对，无缝集成到 prefill 和 decoding 阶段，训练仅依赖前向传播，规避了昂贵的反向传播。在 Qwen2.5-1M、Qwen3 和 Gemma3 等模型上，淘汰 70% KV 缓存后仍保持近无损性能，涵盖长上下文理解、代码理解和数学推理等任务。

- **The Side Effects of Being Smart: Safety Risks in MLLMs' Multi-Image Reasoning** `[VLM]` — [2601.14127](https://arxiv.org/abs/2601.14127) | [GitHub](https://github.com/thu-coai/MIR-SafetyBench)
  > 随着多模态大语言模型（MLLM）处理复杂多图像指令的推理能力增强，新的安全风险随之出现。本文提出 MIR-SafetyBench，首个聚焦多图像推理安全的基准，涵盖 9 种多图像关系共 2676 个实例。对 19 个 MLLM 的评测揭示了一个令人警惕的趋势：多图像推理能力越强的模型在 MIR-SafetyBench 上往往越脆弱。研究还发现不安全生成在注意力熵上低于安全生成，暗示模型可能过度聚焦于任务求解而忽视安全约束。代码和数据均已开源。

- **TensorLens: End-to-End Transformer Analysis via High-Order Attention Tensors** `[无需训练]` — [2601.17958](https://arxiv.org/abs/2601.17958) | [GitHub](https://github.com/idoatad/TensorLens)
  > 注意力矩阵分析是 Transformer 可解释性研究的基础，但现有方法多聚焦单个注意力头或层，难以反映模型全局行为。本文提出 TensorLens，将整个 Transformer 建模为单一输入相关线性算子，通过高阶注意力交互张量统一编码注意力、FFN、激活函数、归一化层和残差连接。该张量提供了理论一致且表达丰富的模型计算线性表示，实验验证其产生的表示比已有注意力聚合方法更丰富，可作为可解释性和模型理解工具开发的有力基础。

- **HalluGuard: Demystifying Data-Driven and Reasoning-Driven Hallucinations in LLMs** `[无需训练]` — [2601.18753](https://arxiv.org/abs/2601.18753) | [GitHub](https://github.com/Susan571/HalluGuard-ICLR2026)
  > LLM 的幻觉问题严重影响其在医疗、法律、科学发现等高风险领域的可靠性，通常源于数据驱动幻觉和推理驱动幻觉两类。现有方法通常只针对一类且依赖特定任务的启发式，泛化能力有限。本文提出幻觉风险界（Hallucination Risk Bound）统一理论框架，将幻觉风险正式分解为训练时不匹配（数据驱动）和推理时不稳定（推理驱动）两个分量；在此基础上提出基于 NTK 的评分方法 HalluGuard，利用 NTK 诱导的几何结构和捕获表示联合识别两类幻觉。在 10 个数据集、11 个基线、9 个主流 LLM 上持续实现最优性能，已被 ICLR 2026 收录。


## 2026年1月28日

- **AgentDoG: A Diagnostic Guardrail Framework for AI Agent Safety and Security** `[微调]` — [2601.18491](https://arxiv.org/abs/2601.18491) | [GitHub](https://github.com/AI45Lab/AgentDoG)
  > 随着AI智能体的兴起，自主工具调用和环境交互带来复杂安全挑战，现有护栏模型缺乏智能体风险感知和诊断透明度。本文提出统一三维分类体系，从来源（where）、失效模式（how）、后果（what）三个正交维度对智能体风险建模，并据此构建细粒度安全基准ATBench和诊断护栏框架AgentDoG。AgentDoG可跨轨迹进行上下文感知监控，并能诊断不安全行为及「看似安全但不合理」行为的根因，超越二元标签提供溯源和透明度。框架提供4B/7B/8B三种规格，覆盖Qwen和Llama模型家族，在多种复杂交互场景下达到最优安全审核性能，所有模型和数据集均开源。

- **AdaReasoner: Dynamic Tool Orchestration for Iterative Visual Reasoning** `[RL]` `[VLM]` — [2601.18631](https://arxiv.org/abs/2601.18631) | [GitHub](https://github.com/ssmisya/AdaReasoner)
  > 本文提出AdaReasoner，使多模态大模型将工具使用作为通用推理技能而非特定任务行为来学习。核心贡献包括三点：（1）可扩展数据整理流程，构建长程多步骤工具交互训练数据；（2）Tool-GRPO强化学习算法，基于最终任务成功优化工具选择与排序；（3）自适应学习机制，动态调节工具使用频率。实验表明AdaReasoner能自主采纳有益工具、抑制无关工具，7B基模型在多个基准上平均提升24.9%，在VSP和Jigsaw等任务上超越GPT-5等强大闭源系统。

- **Youtu-VL: Unleashing Visual Potential via Unified Vision-Language Supervision** `[VLM]` `[微调]` — [2601.19798](https://arxiv.org/abs/2601.19798) | [GitHub](https://github.com/TencentCloudADP/youtu-vl)
  > 现有视觉语言模型（VLM）存在文本主导优化偏差，将视觉信号仅视为被动条件输入，导致细粒度视觉信息丢失。本文提出Youtu-VL，引入视觉语言统一自回归监督（VLUAS）范式，将优化目标从「视觉为输入」转变为「视觉为目标」——将视觉token直接纳入预测流，对视觉细节和语言内容施加统一自回归监督。进一步将该范式扩展至视觉中心任务，使标准VLM无需任务特定添加即可完成视觉中心任务。大量实验表明Youtu-VL在通用多模态任务和视觉中心任务上均取得有竞争力的性能。

- **World Craft: Agentic Framework to Create Visualizable Worlds via Text** — [2601.09150](https://arxiv.org/abs/2601.09150) | [GitHub](https://github.com/HerzogFL/World-Craft)
  > 本文提出World Craft，一个通过用户文本描述创建可执行可视化AI Town的智能体框架，面向无编程能力的非专家用户。框架由两个核心模块构成：World Scaffold是基于Godot引擎的结构化简洁标准化方案，为LLM高效定制交互式游戏场景提供脚手架；World Guild是多智能体框架，通过渐进式分析用户意图自动生成游戏资产和角色。该框架支持大型语言模型自动理解用户需求、生成场景代码，并最终创建可直观运行的虚拟世界环境。

- **Revisiting Parameter Server in LLM Post-Training** `[RL]` `[微调]` — [2601.19362](https://arxiv.org/abs/2601.19362) | [GitHub](https://github.com/sail-sg/odc)
  > 现代数据并行训练偏好集合通信方式，但LLM后训练中序列长度高度不均衡，导致集合通信产生同步屏障，短序列设备大量空闲。本文重新审视参数服务器（PS）范式，提出按需通信（ODC），将PS融入全分片数据并行（FSDP），以点对点通信替代all-gather和reduce-scatter集合操作。ODC可在不平衡工作负载下减少同步开销，理论上支持异步更新。实验表明在序列长度高度不均衡的RLHF等场景中，ODC相比FSDP显著提升训练效率和设备利用率。

- **Selective Steering: Norm-Preserving Control Through Discriminative Layer Selection** `[无需训练]` — [2601.19375](https://arxiv.org/abs/2601.19375) | [GitHub](https://github.com/knoveleng/steering)
  > 激活引导（activation steering）是一种推理时对齐干预方法，但现有方法存在系数调优敏感或违反范数保持的问题。本文提出Selective Steering，通过两个核心创新解决上述局限：（1）判别性层选择机制，识别对目标行为最具影响力的层并仅在这些层进行干预；（2）范数保持旋转操作，在2D子空间内实现连续控制同时保持激活分布不变，避免分布偏移和生成崩塌问题。该方法在小参数量（7B以下）模型上尤为有效，在多个对齐和安全控制任务上超越现有激活引导基线。

- **EvolVE: Evolutionary Search for LLM-based Verilog Generation and Optimization** — [2601.18067](https://arxiv.org/abs/2601.18067) | [GitHub](https://github.com/weiber2002/ICRTL)
  > Verilog设计周期劳动密集且需要大量领域专业知识，LLM虽提供自动化途径但受限于训练数据不足和顺序推理。本文提出EvolVE，首个系统分析多种进化策略在芯片设计任务上效果的框架：蒙特卡洛树搜索（MCTS）在功能正确性上最优，思路引导精化（IGR）在优化任务上更优，并利用结构化测试台生成（STG）加速进化过程。同时引入工业级基准IC-RTL，源自全国集成电路设计大赛。实验表明EvolVE在VerilogEval v2上达98.1%、RTLLM v2上达92%，并在IC-RTL上超越参赛者参考实现，Huffman编码任务PPA乘积降低66%。


## 2026年1月29日

- **Harder Is Better: Boosting Mathematical Reasoning via Difficulty-Aware GRPO and Multi-Aspect Question Reformulation** `[RL]` `[微调]` — [2601.20614](https://arxiv.org/abs/2601.20614) | [GitHub](https://github.com/AMAP-ML/MathForge)
  > 本文提出 MathForge 框架，针对现有 RLVR 方法在算法和数据层面对难题关注不足的问题进行改进。算法层面，作者提出难度感知 GRPO（DGPO），通过难度平衡的组优势估计修正 GRPO 的隐式不平衡，并引入问题级别的难度加权。数据层面，提出多角度问题重构（MQR）策略，从多维度改写题目以提升固有难度，同时保持原有标准答案不变。MathForge 形成协同循环：MQR 扩展数据边界，DGPO 从增强数据中高效学习。实验表明，MathForge 在多个数学推理任务上显著超越现有方法。

- **Innovator-VL: A Multimodal Large Language Model for Scientific Discovery** `[VLM]` `[微调]` `[RL]` — [2601.19325](https://arxiv.org/abs/2601.19325) | [GitHub](https://github.com/InnovatorLM/Innovator-VL)
  > Innovator-VL 是一个面向科学发现的多模态大语言模型，展示了在大幅减少数据量的前提下实现强科学推理能力的可能性。核心贡献包括：（1）完全透明的端到端可复现训练流程，涵盖数据采集、清洗、SFT、RL 和评估；（2）仅使用不足 500 万精选样本、无需大规模预训练即可在多种科学任务上达到有竞争力的性能，体现出极高数据效率；（3）在通用视觉、多模态推理和科学基准测试上均表现出强泛化能力。实验结果表明，基于原则性数据选择而非无差别扩展，即可实现高效的科学对齐。

- **DeepSeek-OCR 2: Visual Causal Flow** `[VLM]` — [2601.20552](https://arxiv.org/abs/2601.20552) | [GitHub](https://github.com/deepseek-ai/DeepSeek-OCR-2)
  > DeepSeek-OCR 2 提出了全新编码器 DeepEncoder V2，能够根据图像语义动态重排视觉 token 顺序。传统视觉语言模型对视觉 token 采用固定的光栅扫描顺序，这与人类视觉感知的灵活语义扫描模式相悖。DeepEncoder V2 受人类因果信息处理机制启发，在输入 LLM 前通过因果推理能力智能重排 token。本文探索了一种新范式：2D 图像理解是否可通过两级级联的 1D 因果推理结构有效实现，为真正的 2D 推理提供新的架构思路。

- **SERA: Soft-Verified Efficient Repository Agents** `[微调]` — [2601.20789](https://arxiv.org/abs/2601.20789) | [GitHub](https://github.com/allenai/SERA)
  > SERA（Soft-Verified Efficient Repository Agents）提出了一种高效训练方法，使开源代码智能体能够以极低成本快速专化到私有代码库。仅使用监督微调（SFT），SERA 在全开源模型中达到最先进水平，并与 Devstral-Small-2 等前沿开权重模型性能相当。相较于强化学习训练方法，SERA 成本降低 26 倍，相较于其他高质量 SFT 管道降低 57 倍。核心创新在于「软验证」机制，通过轻量级语义等价检查而非昂贵的执行验证来筛选训练数据质量，使专化代码智能体的快速创建变得实用可行。

- **Training Reasoning Models on Saturated Problems via Failure-Prefix Conditioning** `[RL]` — [2601.20829](https://arxiv.org/abs/2601.20829) | [GitHub](https://github.com/minwukim/training-on-saturated-problems)
  > 本文针对 RLVR 训练中问题饱和导致学习停滞的问题，提出「失败前缀条件化」（Failure-Prefix Conditioning）方法。核心思路是：不从原始问题开始 rollout，而是从少见的错误推理轨迹中提取前缀作为条件，将探索重定向到容易失败的状态，从而暴露更多有效学习信号。实验表明，该方法在饱和问题上取得的性能提升与在更大规模数据集上训练相当，同时不影响模型在未饱和问题上的泛化能力，为 RLVR 训练突破饱和瓶颈提供了简单有效的解决方案。

- **UPLiFT: Efficient Pixel-Dense Feature Upsampling with Local Attenders** `[无需训练]` — [2601.17950](https://arxiv.org/abs/2601.17950) | [GitHub](https://github.com/mwalmer-umd/UPLiFT)
  > UPLiFT 研究任务无关的特征上采样问题，旨在以极低成本从预训练视觉骨干网络生成更密集特征。现有基于交叉注意力的上采样方法面临与骨干网络相同的效率扩展问题，而本文证明迭代上采样方法仍具有竞争力。UPLiFT 架构（Universal Pixel-Level Feature Transformer）采用局部注意力机制，在保持低推理开销的同时达到最先进性能。实验涵盖分割、深度估计等多个密集预测任务，UPLiFT 以更低计算成本超越或匹配基于交叉注意力的方法，为高效密集特征提取提供了新的技术路线。

- **Persona Prompting as a Lens on LLM Social Reasoning** `[无需训练]` — [2601.20757](https://arxiv.org/abs/2601.20757) | [GitHub](https://github.com/jingyng/PP-social-reasoning)
  > 本文研究角色提示（Persona Prompting）对大语言模型社会推理能力的影响，聚焦于仇恨检测等社会敏感任务中模型解释质量的变化。通过在带有词级标注的数据集上测量 LLM 生成理由与不同人口群体人工标注的一致性，评估角色提示对模型偏差和人类对齐的影响。在三个 LLM 上的实验揭示三个关键发现：（1）角色提示在最主观任务（仇恨检测）上提升分类性能，但在更客观任务上会降低性能；（2）角色提示能改变模型理由以更好对齐特定群体视角；（3）不同模型对角色提示的响应存在显著差异。研究为角色提示作为社会推理「透镜」提供了系统性评估框架。

- **SE-DiCoW: Self-Enrolled Diarization-Conditioned Whisper** `[微调]` — [2601.19194](https://arxiv.org/abs/2601.19194) | [GitHub](https://github.com/BUTSpeechFIT/TS-ASR-Whisper)
  > SE-DiCoW 针对多说话人环境下目标说话人 ASR 的关键局限——说话人完全重叠时 STNO 掩码的歧义性问题——提出改进方案。通过自注册机制，利用对话中目标说话人最活跃的片段作为固定条件，经由每个编码器层的交叉注意力注入。同时改进了数据分割、模型初始化和数据增强策略。综合改进使 SE-DiCoW 在 EMMA MT-ASR 基准测试上相较原始 DiCoW 将宏平均 tcpWER 降低 52.4%（相对值），在领域外数据集上展现出优异的泛化性能。


## 2026年1月30日

- **Idea2Story: An Automated Pipeline for Transforming Research Concepts into Complete Scientific Narratives** `[无需训练]` `[MeM]` — [2601.20833](https://arxiv.org/abs/2601.20833) | [GitHub](https://github.com/AgentAlphaAGI/Idea2Paper)
  > Idea2Story 提出了一种预计算驱动的自主科学发现框架，将文献理解从在线推理转移到离线知识构建。系统持续收集同行评审论文及其评审反馈，提取核心方法单元，构建可复用的研究模式，并组织为结构化方法论知识图谱。运行时，将模糊的用户研究意图对齐到已有研究范式，实现高质量研究模式的高效检索与复用，避免开放性生成和试错。该方法缓解了大模型的上下文窗口瓶颈，显著减少了运行时的文献重复推理。实验表明，Idea2Story 能生成连贯、方法扎实且具有新颖性的研究方案，证明离线知识构建可作为可靠自主科研的实用可扩展基础。

- **MMFineReason: Closing the Multimodal Reasoning Gap via Open Data-Centric Methods** `[VLM]` `[微调]` — [2601.21821](https://arxiv.org/abs/2601.21821) | [GitHub](https://github.com/LHL3341/MMFineReason)
  > MMFineReason 构建了一个大规模多模态推理数据集，包含 180 万样本和 51 亿解题 token，通过系统化三阶段流程（数据收集与标准化、CoT 推理生成、质量与难度感知筛选）生成高质量推理标注（从 Qwen3-VL-235B-A22B-Thinking 蒸馏）。数据集涵盖 STEM 问题、视觉谜题和复杂图表，每个样本均附有视觉扎根的推理链。基于此微调的 MMFineReason-4B 超越了 Qwen3-VL-8B-Thinking，MMFineReason-8B 甚至媲美 Qwen3-VL-32B-Thinking，展现了卓越的参数效率。研究还发现「少即是多」现象：仅 7% 的子集（12.3 万样本）即可达到与完整数据集相当的性能。

- **ConceptMoE: Adaptive Token-to-Concept Compression for Implicit Compute Allocation** `[无需训练]` `[长文本]` — [2601.21420](https://arxiv.org/abs/2601.21420) | [GitHub](https://github.com/ZihaoHuang-notabot/ConceptMoE)
  > ConceptMoE 针对大语言模型对所有 token 分配均匀计算这一低效问题，提出了动态 token 到概念压缩方法，实现隐式 token 级计算分配。可学习的分块模块通过测量 token 间相似度识别最优边界，按目标压缩比 R 压缩序列，再输入计算密集的概念块转换器。不同于离散专家路由，ConceptMoE 通过连续语义聚合隐式分配计算。实验在语言建模和下游任务上验证了方法有效性，实现了灵活的精度-效率权衡，可即插即用于标准 Transformer 架构。

- **Shaping capabilities with token-level data filtering** `[微调]` — [2601.21571](https://arxiv.org/abs/2601.21571) | [GitHub](https://github.com/neilrathi/token-filtering)
  > 当前去除语言模型不良能力的方法大多是事后干预，容易被绕过。本文提出在预训练阶段直接通过数据过滤来塑造模型能力。以去除医学能力为代理任务，研究表明对预训练数据进行 token 级过滤（而非文档级过滤）简单有效、鲁棒且在规模上廉价。受数据归因研究启发，token 级过滤比文档级过滤效果更好。该方法可精确控制模型在特定领域的能力，为预训练阶段的能力塑造提供了一种实用的新范式，无需事后对齐即可减少潜在的有害知识。

- **Exploring Reasoning Reward Model for Agents** `[RL]` — [2601.22154](https://arxiv.org/abs/2601.22154) | [GitHub](https://github.com/kxfan2002/Reagent)
  > Agentic RL 在复杂推理和工具调用方面取得了显著成功，但大多数方法仍依赖稀疏的结果奖励，无法区分中间推理质量。本文提出 Agent Reasoning Reward Model（Agent-RRM），一种多维度奖励模型，为智能体轨迹提供结构化反馈，包括：步骤级推理质量评估、工具调用合理性判断和整体轨迹一致性评分。Agent-RRM 通过强化学习训练智能体追求更高质量的推理过程，实验结果表明在多个 agentic 基准上显著优于仅使用结果奖励的基线方法。

- **Language-based Trial and Error Falls Behind in the Era of Experience** `[RL]` — [2601.21754](https://arxiv.org/abs/2601.21754) | [GitHub](https://github.com/Harry-mic/SCOUT)
  > 尽管大语言模型在基于语言的任务中表现出色，但在符号或空间等非语言环境中的适应能力仍然有限。本文证明主要瓶颈不是预训练分布不匹配，而是探索的高昂代价：掌握这类任务需要大量试错，计算上不可持续。为此提出 SCOUT 框架，将强化学习引入智能体的经验学习中，通过直接环境交互积累经验而非依赖语言试错。实验表明，SCOUT 在多种非语言任务上显著超越基于语言的 ReAct 等方法，体现了「经验时代」中基于 RL 的智能体学习范式的优越性。

- **Latent Adversarial Regularization for Offline Preference Optimization** `[RL]` `[微调]` — [2601.22083](https://arxiv.org/abs/2601.22083) | [GitHub](https://github.com/enyijiang/GANPO)
  > 偏好优化中传统 token 级正则化存在局限性，因为 token 空间的相似性不等价于语义或行为相似性。本文提出 GANPO，通过潜在空间正则化解决这一挑战：引入对抗性惩罚机制，约束策略在连续潜在空间中与参考模型的分布偏差，从而保留语义一致性。GANPO 无需显式训练判别器，通过最小化潜在空间中的对抗损失实现隐式正则化。在多个偏好优化基准上，GANPO 相比 DPO、IPO 等基线方法显著提升了对齐质量，尤其在分布外泛化方面表现突出。

- **Typhoon-S: Minimal Open Post-Training for Sovereign Large Language Models** `[微调]` `[RL]` — [2601.18129](https://arxiv.org/abs/2601.18129) | [GitHub](https://github.com/scb-10x/typhoon-s)
  > Typhoon-S 探索了在主权/区域场景下以最小代价进行 LLM 后训练的方法，使区域机构能够在可控预算内掌控模型权重、训练数据和部署决策。研究在资源有限的东南亚语言（泰语等）上，系统评估了监督微调（SFT）和强化学习后训练（RLHF/GRPO）的最优组合策略，包括数据配比、训练顺序和超参数选择。实验表明，通过精心设计的最小后训练流程，可以在保持英语能力的同时大幅提升低资源语言性能，为主权 LLM 建设提供了开源参考基线。

- **MAD: Modality-Adaptive Decoding for Mitigating Cross-Modal Hallucinations in Multimodal Large Language Models** `[VLM]` `[无需训练]` — [2601.21181](https://arxiv.org/abs/2601.21181) | [GitHub](https://github.com/top-yun/MAD)
  > 多模态大语言模型存在跨模态幻觉问题，即一种模态不当影响另一种模态的生成，导致虚构输出。本文提出 MAD（Modality-Adaptive Decoding），一种无需训练的方法，根据任务需求自适应地加权模态特定解码分支。MAD 利用模型内在的自评估能力来判断各模态的相关性，在推理时动态调整视觉和语言分支的权重。在多个 VLM 幻觉基准上的实验证明，MAD 能有效减少跨模态幻觉，且无需额外训练或参数，可即插即用于现有多模态模型。

- **VTC-R1: Vision-Text Compression for Efficient Long-Context Reasoning** `[VLM]` `[长文本]` `[无需训练]` — [2601.22069](https://arxiv.org/abs/2601.22069) | [GitHub](https://github.com/w-yibo/VTC-R1)
  > 长上下文推理赋予 LLM 处理复杂任务的能力，但引入了严重的计算效率瓶颈。现有高效方法通常需要复杂的额外训练或外部模型，限制了可扩展性。VTC-R1 提出一种新的高效推理范式，将视觉-文本压缩集成到推理过程中：通过识别并压缩推理步骤中的冗余视觉 token 和文本 token，在保持推理质量的同时大幅降低计算开销。在视觉语言推理任务上的实验表明，VTC-R1 相比基线方法在显著压缩上下文长度的同时，维持了具有竞争力的推理准确率。

- **KromHC: Manifold-Constrained Hyper-Connections with Kronecker-Product Residual Matrices** `[微调]` — [2601.21579](https://arxiv.org/abs/2601.21579) | [GitHub](https://github.com/wz1119/KromHC)
  > Hyper-Connections（HC）在神经网络中取得了成功，但存在训练不稳定和扩展性受限的问题。流形约束 Hyper-Connections（mHC）通过将残差连接空间投影到 Birkhoff 多面体来缓解这些挑战，但面临两个问题：Sinkhorn-Knopp 算法无法总是产生精确双随机矩阵；以及 O(n³C) 的参数复杂度过高。本文提出 KromHC，利用 Kronecker 积分解残差矩阵，将参数复杂度降至 O(nC)，同时保证严格的流形约束。实验表明 KromHC 在多个语言模型任务上实现了更好的训练稳定性和参数效率。

- **MetricAnything: Scaling Metric Depth Pretraining with Noisy Heterogeneous Sources** `[无需训练]` — [2601.22054](https://arxiv.org/abs/2601.22054) | [GitHub](https://github.com/metric-anything/metric-anything)
  > 将缩放范式扩展到度量深度估计面临异构传感器噪声、相机依赖偏差和跨源 3D 数据中的度量歧义等挑战。MetricAnything 提出了一种简单可扩展的预训练框架，无需手工设计提示、相机特定建模或任务特定架构，即可从噪声多样 3D 来源中学习度量深度。核心方法通过自适应噪声建模和跨源对齐将异构数据统一处理。大规模实验表明，该框架在多个度量深度估计基准上取得了领先性能，证明了噪声异构数据扩展预训练的可行性。

- **BMAM: Brain-inspired Multi-Agent Memory Framework** `[MeM]` — [2601.20465](https://arxiv.org/abs/2601.20465) | [GitHub](https://github.com/innovation64/BMAM)
  > 基于语言模型的智能体在长时交互中面临时序信息保留和跨会话行为一致性的挑战（即「灵魂侵蚀」问题）。BMAM（脑启发多智能体记忆）提出了一种通用记忆架构，将智能体记忆建模为功能专化子系统集合而非单一非结构化存储。受认知记忆系统启发，BMAM 将记忆分解为感知记忆、情景记忆、语义记忆和程序记忆等模块，并通过多智能体协作管理和检索。实验表明 BMAM 显著改善了长期交互中的记忆保留和行为一致性，减少了信息遗忘和「灵魂侵蚀」现象。

- **FROST: Filtering Reasoning Outliers with Attention for Efficient Reasoning** `[无需训练]` `[长文本]` — [2601.19001](https://arxiv.org/abs/2601.19001) | [GitHub](https://github.com/robinzixuan/FROST)
  > FROST 提出了一种基于注意力的高效推理方法，利用注意力权重剪除非关键推理路径，生成更短且更可靠的推理轨迹。方法引入推理离群点的概念，设计了注意力驱动机制在句子级别识别并去除这些低质量推理步骤。理论分析证明 FROST 在消除离群点的同时保留并增强了模型的推理能力。在多个推理基准上的实验验证表明，FROST 在显著压缩推理长度的同时维持了准确率，适用于需要实时响应的推理场景。

- **Flow-based Extremal Mathematical Structure Discovery** `[RL]` `[扩散模型]` — [2601.18005](https://arxiv.org/abs/2601.18005) | [GitHub](https://github.com/berczig/FlowBoost)
  > 数学中极值结构的发现需要在分析方法几乎无指引、暴力搜索又不可行的广阔非凸空间中导航。FlowBoost 提出了一种闭环生成框架，结合三个组件：（i）几何感知的条件 flow-matching 模型，学习采样高质量配置；（ii）奖励引导的策略优化，配合动作空间约束；（iii）课程化难度递进学习。框架在图论和组合优化中的极值结构发现任务上进行了验证，展示了基于生成模型的数学结构探索能力，为数学自动化发现提供了新思路。

- **Beyond Imitation: Reinforcement Learning for Active Latent Planning** `[RL]` `[微调]` — [2601.21598](https://arxiv.org/abs/2601.21598) | [GitHub](https://github.com/zz1358m/ATP-Latent-master)
  > 潜在推理方法通过让 LLM 用连续潜在 token 替代离散语言 token 来实现高效密集的思维链推理，但现有方法对语言标签的被动模仿导致次优的潜在 token 表示和推理策略。ATP-Latent（主动潜在规划）将潜在 token 的监督过程建模为条件变分自编码器（VAE），获得更平滑的潜在空间，并通过 RL 和辅助一致性奖励（基于 VAE 解码内容的一致性）引导最优潜在推理策略。在 LLaMA-1B 上的实验显示，与先进基线相比准确率提升 +4.1%，token 消耗降低 -3.3%。


## 2026年2月2日

- **PaperBanana: Automating Academic Illustration for AI Scientists** `[VLM]` `[无需训练]` — [2601.23265](https://arxiv.org/abs/2601.23265) | [GitHub](https://github.com/dwzhu-pku/PaperBanana)
  > PaperBanana 是一个用于自动生成学术论文配图的智能体框架，旨在解放科研人员在制作出版级示意图时的人工负担。系统以最先进的 VLM 和图像生成模型为驱动，协调多个专职智能体完成参考检索、内容与风格规划、图像渲染以及自我批判的迭代精炼。为系统评估框架能力，作者构建了 PaperBananaBench 基准，包含 292 个从 NeurIPS 2025 论文中采集的方法论示意图测试案例，覆盖多样研究领域与配图风格。实验表明 PaperBanana 在忠实度、简洁性、可读性和美观性四个维度上均优于主流基线，并进一步验证了对统计图表生成的迁移能力。

- **ASTRA: Automated Synthesis of agentic Trajectories and Reinforcement Arenas** `[RL]` `[微调]` — [2601.21558](https://arxiv.org/abs/2601.21558) | [GitHub](https://github.com/LianjiaTech/astra)
  > ASTRA 是一个全自动端到端框架，用于通过可扩展数据合成与可验证强化学习来训练工具增强型语言模型智能体。框架包含两个互补模块：一是利用工具调用图静态拓扑合成多样且结构化的高质量轨迹，赋予模型广泛可迁移的工具使用能力；二是将分解后的问答追踪转化为独立可执行、规则可验证的环境，支持确定性多轮 RL 训练。作者将 SFT 与在线 RL 结合为统一训练方法，使用轨迹级奖励平衡任务完成与交互效率。在多个工具使用基准上，ASTRA 训练的模型以同等规模达到最优性能，接近闭源系统水平，同时保留核心推理能力。

- **Quartet II: Accurate LLM Pre-Training in NVFP4 by Improved Unbiased Gradient Estimation** `[微调]` — [2601.22813](https://arxiv.org/abs/2601.22813) | [GitHub](https://github.com/IST-DASLab/Quartet-II)
  > Quartet II 针对 NVIDIA Blackwell GPU 支持的 NVFP4 低精度格式，提出了一种更准确的无偏量化方案，旨在实现大规模 LLM 的全精度端到端预训练。核心贡献是新型微尺度格式无偏量化例程 MS-EDEN，其量化误差比随机舍入（SR）降低 2 倍以上。将 MS-EDEN 集成为完整的全 NVFP4 线性层量化方案 Quartet II 后，前向和反向传播中所有关键矩阵乘法的梯度估计质量均得到提升。作者在 1.9B 参数、38B token 的端到端 LLM 训练中验证了方案效果，并提供了在 Blackwell GPU 上相比 BF16 快 4.2× 的内核实现。

- **THINKSAFE: Self-Generated Safety Alignment for Reasoning Models** `[RL]` `[微调]` — [2601.23143](https://arxiv.org/abs/2601.23143) | [GitHub](https://github.com/seanie12/ThinkSafe)
  > 大型推理模型（LRM）通过强化学习驱动的长链思维获得强大推理能力，但过度优化合规性会使模型对有害提示产生漏洞。现有安全对齐方法依赖外部教师蒸馏，会引入分布偏差并损害原生推理能力。ThinkSafe 提出了一种无需外部教师的自生成对齐框架：关键洞察是模型虽然顺从性增强，但仍保留识别有害内容的潜在知识。框架通过轻量级拒绝引导让模型自行生成分布内的安全推理链，再在这些自生成响应上微调，实现安全对齐的同时最小化分布偏移。在 DeepSeek-R1-Distill 和 Qwen3 上的实验表明，ThinkSafe 显著提升安全性并保留推理水平，计算成本远低于 GRPO。

- **ReGuLaR: Variational Latent Reasoning Guided by Rendered Chain-of-Thought** `[微调]` `[VLM]` — [2601.23184](https://arxiv.org/abs/2601.23184) | [GitHub](https://github.com/FanmengWang/ReGuLaR)
  > 链式思维（CoT）大幅提升 LLM 推理性能，但显式推理链引入大量计算冗余；现有潜在推理方法又因缺乏合适的压缩引导而性能严重下降。ReGuLaR 在变分自编码（VAE）框架下形式化潜在推理：当前潜在推理状态从以历史状态为条件的后验分布中采样。训练时将显式推理链渲染为图像，提取稠密视觉语义表示来正则化后验分布，实现信息损失最小的高效压缩。大量实验表明，ReGuLaR 在计算效率和推理效果上均大幅超越现有潜在推理方法，甚至通过多模态推理超越了标准 CoT，为潜在推理提供了新颖且有洞察力的解决方案。

- **TTCS: Test-Time Curriculum Synthesis for Self-Evolving** `[RL]` — [2601.22628](https://arxiv.org/abs/2601.22628) | [GitHub](https://github.com/XMUDeepLIT/TTCS)
  > 测试时训练（TTT）可通过仅利用测试问题来提升 LLM 推理能力，但测试问题往往过难、测试集规模有限，导致伪标签质量不稳定。TTCS 提出了一种协同进化测试时训练框架，由同一预训练模型初始化问题合成器和推理求解器两个策略，通过迭代优化共同进化：合成器根据测试问题生成渐进困难的课程变体，求解器则利用多样本自一致性奖励进行在线自进化，两者形成闭环反馈。实验证明 TTCS 在挑战性数学基准上持续提升不同 LLM 骨干的推理能力，并可迁移至通用任务，是一条通过动态测试时课程实现自进化的可扩展路径。

- **Do Reasoning Models Enhance Embedding Models?** `[RL]` `[微调]` — [2601.21192](https://arxiv.org/abs/2601.21192) | [GitHub](https://github.com/HKUST-KnowComp/Reasoning-Embedding)
  > 当前最先进的嵌入模型越来越多地从仅解码器 LLM 主干通过对比学习适配而来。随着 RLVR 推理模型的兴起，一个自然问题是：以推理模型为嵌入初始化是否能产生更优的语义表示？出乎预料，作者在 MTEB 和 BRIGHT 上的评估揭示了「零效果」：以 RLVR 调优主干初始化的嵌入模型，在相同训练配方下相比基础模型无一致性能提升。为解析这一悖论，作者引入层级表示相似性分析框架（HRSA），分析发现 RLVR 导致局部几何重组（不可逆）和坐标基漂移（可逆），但保留全局流形几何与线性读出，随后对比学习驱动两者强对齐，形成「流形重对齐」现象。

- **MemOCR: Layout-Aware Visual Memory for Efficient Long-Horizon Reasoning** `[RL]` `[VLM]` `[长文本]` — [2601.21468](https://arxiv.org/abs/2601.21468) | [GitHub](https://github.com/meituan/MemOCR)
  > 长时域智能体推理需要将不断增长的交互历史有效压缩到有限上下文窗口内，而现有记忆系统将历史序列化为文本导致 token 成本线性增长。MemOCR 是一个多模态记忆智能体，通过视觉布局实现自适应信息密度的记忆空间分配：维护结构化富文本记忆（含标题、高亮等），将其渲染为图像供智能体检索，以视觉方式突出关键证据同时激进压缩辅助细节。为确保在不同记忆预算下的鲁棒性，使用强化学习在预算感知目标下训练 MemOCR，使智能体适应多样压缩级别。在长上下文多跳和单跳问答基准上，MemOCR 超越强大的文本基线，在极端预算下实现更有效的上下文利用。

- **FourierSampler: Unlocking Non-Autoregressive Potential in Diffusion Language Models via Frequency-Guided Generation** `[无需训练]` `[扩散模型]` — [2601.23182](https://arxiv.org/abs/2601.23182) | [GitHub](https://github.com/ShirleYoung/FourierSampler)
  > 扩散语言模型（dLLMs）具有非自回归生成潜力，但现有解码策略存在位置偏差，未能充分发挥任意顺序生成的优势。本文首次对 dLLMs 进行频域分析，发现隐状态中低频分量主要编码全局结构信息和长程依赖，高频分量负责局部细节。基于此，提出 FourierSampler：利用频域滑动窗口机制动态引导模型实现「结构→细节」的渐进式生成。在 LLaDA 和 SDAR 上，FourierSampler 超越其他推理增强策略，在 LLaDA1.5-8B 上实现 20.4% 的相对提升，在 LLaDA-8B-Instruct 上提升 16.0%，明显超过同规模自回归模型 Llama3.1-8B-Instruct。

- **NativeTok: Native Visual Tokenization for Improved Image Generation** `[微调]` `[VLM]` — [2601.22837](https://arxiv.org/abs/2601.22837) | [GitHub](https://github.com/wangbei1/Nativetok)
  > VQ 图像生成通常采用两阶段流程：分词器编码离散 token，生成模型学习其依赖关系。然而现有方法不约束 token 依赖关系，导致生成模型面临无序分布，产生偏差与弱一致性。本文提出「原生视觉分词化」，在分词阶段即强制因果依赖关系。NativeTok 框架包含：元图像 Transformer（MIT）用于潜变量图像建模；混合因果专家 Transformer（MoCET），每个轻量级专家块基于历史 token 和潜变量特征生成单个 token；层级原生训练策略仅更新新专家块，确保训练效率。大量实验验证了 NativeTok 的有效性。

- **Scaling Multiagent Systems with Process Rewards** `[RL]` `[微调]` — [2601.23228](https://arxiv.org/abs/2601.23228) | [GitHub](https://github.com/ltjed/multiagent-coaching)
  > 多智能体系统虽在复杂任务上展现出分工协作的潜力，但同时微调多个智能体面临信用分配和昂贵多智能体 rollout 样本效率两大挑战。本文提出 MAPPA（来自 AI 反馈的每动作过程奖励微调多智能体系统），通过对每个智能体动作单独分配信用而非仅在任务完成时给予奖励，在无需真实标签的前提下实现细粒度监督并最大化每次 rollout 的训练信号。在竞赛数学题上，MAPPA 在 AIME 和 AMC 分别提升 5.0-17.5pp 和 7.8-17.2pp；在数据分析任务上成功率提升 12.5pp，质量指标改善高达 30%。

- **TAM-Eval: Evaluating LLMs for Automated Unit Test Maintenance** `[微调]` — [2601.18241](https://arxiv.org/abs/2601.18241) | [GitHub](https://github.com/trndcenter/TAM-Eval)
  > 现有 LLM 在软件测试领域的应用主要局限于孤立的测试生成或预言预测，忽视了测试套件维护这一更广泛挑战。TAM-Eval 提出一个评估框架与基准，涵盖测试套件的创建、修复和更新三个核心维护场景，在测试文件级别（而非函数级别）运作，同时支持访问完整仓库上下文以贴近真实工作流。基准包含从 Python、Java 和 Go 项目中自动抽取并验证的 1,539 个场景，采用基于测试套件通过率、代码覆盖率和变异测试的无参考评估协议。实验表明当前最先进 LLM 在现实测试维护流程中能力有限，测试有效性提升边际。

- **LMK > CLS: Landmark Pooling for Dense Embeddings** `[微调]` `[长文本]` — [2601.21525](https://arxiv.org/abs/2601.21525) | [GitHub](https://github.com/meetdoshi90/LMK-Pooling)
  > 表示学习对搜索、聚类、分类和重排序等下游任务至关重要。现有序列编码器通常使用 [CLS] token 或均值池化将变长序列压缩为单向量：[CLS] 倾向于向序列头部集中信息导致证据表示不均衡，均值池化会稀释显著的局部信号。本文提出 Landmark（LMK）池化：将序列分割为若干块，在块间插入 landmark token，最后对 landmark token 嵌入取均值作为最终表示。该简单机制在不牺牲局部显著特征的前提下改善了长上下文外推，仅增加少量特殊 token。实验表明 LMK 池化在短上下文检索任务上持平现有方法，并在长上下文任务上取得大幅提升。

- **Why Attention Patterns Exist: A Unifying Temporal Perspective Analysis** `[无需训练]` `[MeM]` — [2601.21709](https://arxiv.org/abs/2601.21709) | [GitHub](https://github.com/MIRALab-USTC/LLM-TAPPA)
  > 注意力模式（检索头、sink 头、对角迹等）对 LLM 训练与推理至关重要，但现有观察零散且缺乏统一解释。本文提出时序注意力模式可预测性分析（TAPPA）框架，从时域连续视角分析各注意力模式的数学形式，将其分为具有清晰规律的「可预测模式」和近似随机的「不可预测模式」，并证明此区别可用 query 在时序维度的自相似度（q-similarity）来量化。对可预测模式的详细数学分析揭示了 query、key 及旋转位置编码（RoPE）的联合作用机制。将 TAPPA 的洞察应用于 KV 缓存压缩和 LLM 剪枝，以 q-similarity 为信号的简单指标一致超越基线方法，在 Qwen2.5 KV 压缩上相比 EA 提升最高 11.34 分。

- **KAPSO: A Knowledge-grounded framework for Autonomous Program Synthesis and Optimization** `[无需训练]` — [2601.21526](https://arxiv.org/abs/2601.21526) | [GitHub](https://github.com/Leeroo-AI/kapso)
  > KAPSO 是一个用于自主程序合成与优化的模块化框架：给定自然语言目标和评估方法，在长时域优化循环中迭代执行构思、代码合成与编辑、执行、评估和学习。框架以合成为算子、以评估者结果定义进展，通过三个紧耦合组件攻克编码智能体的常见长时域失败：git 原生实验引擎将每次尝试隔离为分支以保证可复现性；知识系统将仓库、内部手册和外部资源组织为支持工作流与实现检索的结构化表示；认知记忆层维护从实验追踪中提炼的可复用经验，降低重复错误并加速收敛。在 MLE-Bench 和 ALE-Bench 上评估均取得最先进性能。

- **Machine Learning for Energy-Performance-aware Scheduling** — [2601.23134](https://arxiv.org/abs/2601.23134) | [GitHub](https://github.com/PeterHUistyping/ml-cpu-sched)
  > 后 Dennard 时代嵌入式系统优化需要在能效和延迟之间权衡，传统启发式调优在高维非平滑搜索空间中效率低下。本文提出基于高斯过程的贝叶斯优化框架，自动化搜索异构多核架构的最优调度配置，并通过帕累托前沿显式建模能耗与时间的多目标权衡。通过引入灵敏度分析（fANOVA）并比较不同协方差核（Matérn vs. RBF），为黑盒模型提供物理可解释性，揭示驱动系统性能的主导硬件参数。

## 2026年2月3日

- **Closing the Loop: Universal Repository Representation with RPG-Encoder** `[无需训练]` — [2602.02084](https://arxiv.org/abs/2602.02084) | [GitHub](https://github.com/microsoft/RPG-ZeroRepo)
  > RPG-Encoder 是一个代码仓库理解框架，将仓库「生成」与「理解」视为统一循环中的互逆过程。框架通过三个机制闭合推理环路：(1) 将原始代码编码为融合语义特征与依赖关系的 Repository Planning Graph（RPG）；(2) 增量拓扑更新，将维护成本降低 95.7%；(3) 提供结构感知的统一导航接口。评估表明，RPG-Encoder 在 SWE-bench Verified 上以 93.7% Acc@5 达到最优仓库理解性能，在 SWE-bench Live Lite 上超越最优基线 10% 以上，并在 RepoCraft 上实现 98.5% 重建覆盖率，验证了 RPG 对代码库的高保真镜像能力。

- **FS-Researcher: Test-Time Scaling for Long-Horizon Research Tasks with File-System-Based Agents** `[长文本]` — [2602.01566](https://arxiv.org/abs/2602.01566) | [GitHub](https://github.com/Ignoramus0817/FS-Researcher)
  > FS-Researcher 是一个基于文件系统的双智能体框架，用于突破上下文窗口限制的深度研究任务。Context Builder 智能体充当「图书馆员」，浏览互联网、写结构化笔记、将原始资料归档至层次化知识库；Report Writer 智能体逐节撰写报告，将知识库作为事实来源。文件系统作为持久外部记忆和跨智能体协调媒介，支持超越上下文窗口的迭代精炼。在 DeepResearch Bench 和 DeepConsult 两个基准上，FS-Researcher 在不同骨干模型下均达到最优报告质量，且最终质量与 Context Builder 计算量正相关，验证了文件系统范式下的有效测试时扩展。

- **PixelGen: Pixel Diffusion Beats Latent Diffusion with Perceptual Loss** `[无需训练]` `[扩散模型]` — [2602.02493](https://arxiv.org/abs/2602.02493) | [GitHub](https://github.com/Zehong-Ma/PixelGen)
  > PixelGen 提出了一个带感知监督的像素扩散框架，直接在像素空间端到端生成图像，避免了两阶段潜在扩散中 VAE 引入的伪影和瓶颈。框架引入两种互补感知损失：LPIPS 损失促进更好的局部模式学习，DINO 感知损失强化全局语义。实验表明，PixelGen 仅训练 80 个 epoch 即在 ImageNet-256 上取得 FID 5.11（无 CFG），在大规模文本到图像生成上 GenEval 评分为 0.79，超越强潜在扩散基线。无需 VAE、无潜在表示、无辅助阶段，提供更简洁且更强的生成范式。

- **Thinking with Comics: Enhancing Multimodal Reasoning through Structured Visual Storytelling** `[VLM]` `[长文本]` — [2602.02453](https://arxiv.org/abs/2602.02453) | [GitHub](https://github.com/andongBlue/Think-with-Comics)
  > 本文提出「Thinking with Comics」视觉推理范式，将漫画作为介于图像与视频之间的高信息密度媒介。漫画保留时序结构、嵌入文本和叙事连贯性，同时推理成本远低于视频。研究系统探讨了两种基于漫画的推理路径，并在多种推理任务和长上下文理解任务上进行评估。实验结果表明，Thinking with Comics 在多步时序与因果推理任务上优于 Thinking with Images，且效率大幅高于 Thinking with Video。进一步分析揭示不同漫画叙事结构和风格对各任务性能有一致性影响，证明漫画是提升多模态推理的有效中间视觉表示。

- **RLAnything: Forge Environment, Policy, and Reward Model in Completely Dynamic RL System** `[RL]` — [2602.02488](https://arxiv.org/abs/2602.02488) | [GitHub](https://github.com/Gen-Verse/Open-AgentRL)
  > RLAnything 是一个动态强化学习框架，通过闭环优化同时锻造环境、策略和奖励模型，适用于任意 LLM 或 Agent 场景。策略通过步骤级和结果级反馈联合训练；奖励模型通过一致性反馈联合优化，进而改善策略训练；理论驱动的自动环境适应则利用来自奖励和策略两侧的评论反馈改进训练。实验表明，各组件逐步提升整体系统性能，Qwen3-VL-8B-Thinking 在 OSWorld 上提升 9.1%，Qwen2.5-7B-Instruct 在 AlfWorld 和 LiveBench 上分别提升 18.7% 和 11.9%。

- **Wiki Live Challenge: Challenging Deep Research Agents with Expert-Level Wikipedia Articles** — [2602.01590](https://arxiv.org/abs/2602.01590) | [GitHub](https://github.com/WangShao2000/Wiki_Live_Challenge)
  > Wiki Live Challenge（WLC）是一个以最新维基百科「优质文章」（Good Articles）为专家级参考的实时基准，用于评估深度研究智能体。现有评估框架依赖 LLM 生成的参考内容，缺乏可靠性和细粒度评估。WLC 整合了 100 篇近期优质文章数据集，并提出 Wiki Eval 评估框架，包含 39 项写作质量标准和严格的事实可核查性指标。在多个深度研究智能体系统上的广泛实验表明，当前系统与人类专家水平的维基百科文章之间仍存在显著差距。

- **SLIME: Stabilized Likelihood Implicit Margin Enforcement for Preference Optimization** `[微调]` `[RL]` — [2602.02383](https://arxiv.org/abs/2602.02383) | [GitHub](https://github.com/fpsigma/trl-slime)
  > SLIME 是一种无参考对齐目标，旨在解耦偏好学习与生成质量。现有直接偏好优化方法存在「目标错配」问题：优化相对边际并不保证保留偏好响应的绝对概率，导致「遗忘」高质量输出和「格式崩溃」。SLIME 采用三重目标：(1) 锚定项最大化偏好响应概率；(2) 稳定惩罚防止被拒绝 token 概率塌零；(3) 软硬双边际机制实现精确边界整形。实验结果表明，SLIME 在保持更高生成稳定性的同时，性能优于最先进基线。

- **Mind-Brush: Integrating Agentic Cognitive Search and Reasoning into Image Generation** `[VLM]` `[无需训练]` — [2602.01756](https://arxiv.org/abs/2602.01756) | [GitHub](https://github.com/PicoTrex/Mind-Brush)
  > Mind-Brush 是一个将「思考-检索-创作」范式融入图像生成的统一 Agent 框架，弥补现有模型在分布外概念和复杂知识推理上的不足。框架通过主动检索多模态证据锚定陌生概念，并使用推理工具解决隐式视觉约束。为严格评估相关能力，提出 Mind-Bench 基准，含 500 个涉及实时新闻、新兴概念、数学与地理推理的样本。实验表明，Mind-Brush 显著提升统一模型能力，在 Mind-Bench 上将 Qwen-Image 基线从零分大幅提升，并在 WISE 和 RISE 等基准上取得领先结果。

- **RE-TRAC: REcursive TRAjectory Compression for Deep Search Agents** `[长文本]` `[微调]` — [2602.02486](https://arxiv.org/abs/2602.02486) | [GitHub](https://github.com/microsoft/InfoAgent)
  > RE-TRAC 是一个通过跨轨迹探索改进深度研究 Agent 的框架，针对 ReAct 线性设计在长上下文下的局部最优、冗余探索和低效搜索问题。框架在每条轨迹结束后生成结构化状态表示，总结证据、不确定性、失败原因和未来规划，并以此引导后续轨迹，将研究重构为渐进式过程。实验表明，Re-TRAC 在 BrowseComp 上以前沿 LLM 持续超越 ReAct 15-20%；针对小模型引入 Re-TRAC 感知监督微调，在同等规模下达到最先进性能，且工具调用和 token 用量随轮次单调递减。

- **CUA-Skill: Develop Skills for Computer Using Agent** `[MeM]` — [2601.21123](https://arxiv.org/abs/2601.21123) | [GitHub](https://github.com/microsoft/cua_skill)
  > CUA-Skill 是一个面向计算机操作 Agent 的大规模技能库，将人类计算机操作知识编码为带参数化执行和组合图的技能，覆盖常见 Windows 应用。基于此技能库构建的 CUA-Skill Agent 支持动态技能检索、参数实例化和记忆感知故障恢复。实验表明，CUA-Skill 显著提升端到端 Agent 基准上的执行成功率与鲁棒性；在 WindowsAgentArena 上，CUA-Skill Agent 以 57.5%（best of three）成功率达到最先进水平，同时效率显著优于现有方案。

- **LoopViT: Scaling Visual ARC with Looped Transformers** `[无需训练]` — [2602.02156](https://arxiv.org/abs/2602.02156) | [GitHub](https://github.com/WenjieShu/LoopViT)
  > LoopViT 提出了一种递归架构，通过权重共享循环将推理深度与模型参数量解耦，以实现视觉归纳推理。模型迭代执行一个结合局部卷积和全局注意力的权重共享混合块，形成隐式「思维链」。关键创新是基于预测熵的无参数 Dynamic Exit 机制：当内部状态「结晶」为低不确定性吸引子时停止推理。在 ARC-AGI-1 基准上，仅 18M 参数的 LoopViT 达到 65.8% 准确率，超越 73M 参数集成模型，表明自适应迭代计算是视觉推理更高效的扩展轴。

- **Training LLMs for Divide-and-Conquer Reasoning Elevates Test-Time Scalability** `[RL]` — [2602.02477](https://arxiv.org/abs/2602.02477) | [GitHub](https://github.com/MasterVito/DAC-RL)
  > 本文提出一个端到端强化学习框架，训练 LLM 进行分治（DAC）式推理，弥补通用后训练与 DAC 推理之间的根本性错位。框架在每步中将问题分解为子问题并顺序求解，分解和求解均纳入 RL 训练。相比 CoT，DAC 风格框架赋予模型更高性能上限和更强测试时扩展性，在竞赛级基准上 Pass@1 提升 8.6%、Pass@32 提升 6.3%。分析揭示了通用后训练与 DAC 推理之间的根本性错位，并证明 RL 训练是解锁 DAC 潜力的有效途径。

- **Show, Don't Tell: Morphing Latent Reasoning into Image Generation** `[RL]` `[VLM]` — [2602.02227](https://arxiv.org/abs/2602.02227) | [GitHub](https://github.com/EnVision-Research/LatentMorph)
  > LatentMorph 将隐式潜在推理无缝整合到文本到图像生成过程中，避免了显式推理范式中文本解码与图像反复编解码的低效和信息损失。核心组件包括：将中间生成状态压缩为紧凑视觉记忆的 condenser、将潜在思维转为可操作引导的 translator、动态引导下一 token 预测的 shaper，以及 RL 训练的 invoker 自适应决定何时触发推理。实验表明，LatentMorph 在 GenEval 上提升基础模型 Janus-Pro 16%，在抽象推理任务上超越显式范式 11-15%，同时推理时间减少 44%、token 消耗减少 51%。

- **PromptRL: Prompt Matters in RL for Flow-Based Image Generation** `[RL]` `[微调]` `[扩散模型]` — [2602.01382](https://arxiv.org/abs/2602.01382) | [GitHub](https://github.com/G-U-N/UniRL)
  > PromptRL 发现当前流匹配模型 RL 后训练管线存在两个被忽视的问题：生成多样性不足导致的样本低效，以及提示过拟合（prompt overfitting）。框架将语言模型作为可训练提示精炼 Agent 直接嵌入 RL 优化循环，在开发复杂提示改写能力的同时形成协同训练机制，重塑优化动态。PromptRL 在 GenEval 上评分 0.97，OCR 准确率 0.98，PickScore 24.05，达到最先进水平；在图像编辑模型上验证有效性，以仅 0.06M rollout 将 FLUX.1-Kontext 的 EditReward 从 1.19 提升至 1.43，超越 Gemini 2.5 Flash Image。

- **CoDiQ: Test-Time Scaling for Controllable Difficult Question Generation** `[微调]` — [2602.01660](https://arxiv.org/abs/2602.01660) | [GitHub](https://github.com/ALEX-nlp/CoDiQ)
  > CoDiQ 是一个通过测试时扩展实现可控难题生成的框架，解决现有自动化题目合成方法缺乏精确难度控制、计算成本高、难以规模化生成竞赛级题目的问题。框架识别测试时扩展规律（更多推理 token 提升难度但降低可解性）和模型生成有效高难度题目的内在上限，并开发 CoDiQ-Generator（基于 Qwen3-8B）。基于此构建 CoDiQ-Corpus（44K 竞赛级题目序列），人工评估显示题目难度显著超越 LiveCodeBench/AIME，可解性超 82%。在 CoDiQ-Corpus 上训练 LRM 显著提升推理性能。

- **Hunt Instead of Wait: Evaluating Deep Data Research on Large Language Models** — [2602.02039](https://arxiv.org/abs/2602.02039) | [GitHub](https://github.com/thinkwee/DDR_Bench)
  > 本文提出「深度数据研究」（DDR）任务，要求 LLM 从原始数据库中自主提取关键洞察，区分「调查型智能」（主动设目标、决定探索方向）与「执行型智能」（完成指定任务）。DDR-Bench 是一个基于核查清单的大规模可验证评估基准。实验结果显示，前沿模型表现出初步的自主性，但长视野探索仍具挑战。分析表明，有效的调查型智能不仅取决于 Agent 脚手架或规模扩展，还依赖于 Agent 模型的内在策略。

- **Rethinking LLM-as-a-Judge: Representation-as-a-Judge with Small Language Models via Semantic Capacity Asymmetry** `[无需训练]` — [2601.22588](https://arxiv.org/abs/2601.22588) | [GitHub](https://github.com/zhuochunli/Representation-as-a-judge)
  > 本文提出「Representation-as-a-Judge」范式，探索用小语言模型的内部表示替代大模型作为评估器。研究发现一致性经验规律：小 LM 尽管生成能力弱，但其隐藏状态编码了丰富的评估信号。由此提出「语义容量不对称假说」：评估所需语义容量远小于生成，可基于中间表示完成。基于此范式实例化 INSPECTOR，一个从小模型表示预测方面级评分的探针框架。在 GSM8K、MATH、GPQA 推理基准上，INSPECTOR 大幅优于基于提示的小 LM，接近完整 LLM 评判，同时更高效、可靠、可解释。

- **On the Limits of Layer Pruning for Generative Reasoning in LLMs** `[微调]` — [2602.01997](https://arxiv.org/abs/2602.01997) | [GitHub](https://github.com/safal312/on-the-limits-of-layer-pruning)
  > 本文系统研究层剪枝对 LLM 生成推理任务的影响。研究发现，尽管层剪枝在分类基准上表现良好，但多步推理任务对深度缩减极为敏感，导致算术计算和代码合成等关键算法能力退化。在现实后训练约束下，评估了基于自生成响应监督微调的缓解策略：该方案在分类任务上恢复高达 90% 基线性能，在生成基准上提升 20-30 个百分点，但生成推理恢复仍根本受限于分类任务，且仅在较低剪枝比例下可行，为实际应用提供了重要边界指导。


## 2026年2月4日

- **CodeOCR: A Transformer-Based Code Understanding via Optical Character Recognition** `[VLM]` — [2602.01785](https://arxiv.org/abs/2602.01785) | [GitHub](https://github.com/YerbaPage/CodeOCR)
  > 大型语言模型在代码理解上表现出色，但随着软件系统规模增长，基于文本的线性token处理方式导致上下文长度线性增加，计算效率成为瓶颈。本文提出CodeOCR，将源代码理解转化为视觉识别任务，通过OCR-based视觉编码方式处理代码，从而大幅降低token数量。实验表明，CodeOCR在多个代码理解基准上与传统文本模型相当，同时显著减少计算开销，为VLM处理大规模代码提供了新范式。

- **AOrchestra: A Unified Framework-Agnostic Agent Abstraction for Multi-Agent Systems** — [2602.03786](https://arxiv.org/abs/2602.03786) | [GitHub](https://github.com/FoundationAgents/AOrchestra)
  > 语言智能体在任务自动化上展现出强大潜力，但面向复杂长时任务时，现有的「sub-agent即工具」范式缺乏对子智能体的动态抽象能力，影响灵活性。AOrchestra提出了一种统一的、框架无关的智能体抽象方案，将子智能体视为可组合的动态模块，支持跨框架多智能体协作与调度。实验表明，该框架在长时任务上显著提升了任务成功率，且无需修改底层框架即可集成。

- **There Is No Global Plan in Chain-of-Thought: Studying the Dynamics of LLM Reasoning with Telescope Lens** — [2602.02103](https://arxiv.org/abs/2602.02103) | [GitHub](https://github.com/lxucs/tele-lens)
  > 本文深入研究链式思维（CoT）的动态机制，发现LLM在CoT生成前已有潜在规划，但该规划并不等同于「全局计划」。通过「Telescope Lens」方法分析LLM内部状态与外部推理步骤的关系，揭示CoT对多步推理至关重要，但不存在固定的全局预规划结构。研究结果对理解LLM推理机制及优化CoT训练方法具有重要意义，为设计更高效的推理模型提供了理论依据。

- **daVinci Agency: Synthesizing Long-Horizon Agentic Data via Cross-Stage Dependency** `[微调]` — [2602.02619](https://arxiv.org/abs/2602.02619) | [GitHub](https://github.com/GAIR-NLP/daVinci-Agency)
  > LLM在短任务上表现出色，但扩展到长时智能体工作流仍面临训练数据稀缺的挑战。daVinci Agency提出了一种合成方法，通过捕获跨阶段依赖结构来生成具有真实长依赖特性的训练数据，突破了现有方法局限于单特征场景或成本过高的瓶颈。实验表明，使用该合成数据训练的智能体在长时任务上实现了显著提升，有效弥合了短任务表现与长时任务能力之间的差距。

- **SWE-World: Building Software Engineering Agents in Docker-Free Environments** `[RL]` — [2602.03419](https://arxiv.org/abs/2602.03419) | [GitHub](https://github.com/RUCAIBox/SWE-World)
  > 现有软件工程智能体大多依赖容器化环境提供执行反馈，资源密集且维护困难。SWE-World提出在无Docker环境下构建软件工程智能体的方法，通过轻量级的代码静态分析与模拟执行替代真实容器，降低了部署门槛。实验表明，在SWE-Bench等标准评测上，该方法与依赖Docker的方法性能相当，同时大幅降低了资源消耗和环境配置难度，使SE智能体部署更加普及。

- **SWE-Master: Unleashing the Potential of Software Engineering Agents via Post-Training** `[微调]` `[RL]` — [2602.03411](https://arxiv.org/abs/2602.03411) | [GitHub](https://github.com/RUCAIBox/SWE-Master)
  > SWE-Master是一个开源可复现的软件工程智能体后训练框架，系统探索了完整的智能体开发流程，包括教师轨迹合成与数据整理、长时SFT、基于真实执行反馈的RL以及推理框架设计。从开源基础模型出发，SWE-Master在SWE-Bench Verified上取得了有竞争力的成绩，充分展示了后训练方法在提升软件工程智能体能力上的潜力，并提供了完整的可复现代码和数据。

- **Parallel-Probe: Towards Efficient Parallel Thinking via 2D Probing** `[无需训练]` — [2602.03845](https://arxiv.org/abs/2602.03845) | [GitHub](https://github.com/zhengkid/Parallel-Probe)
  > 并行思维作为一种推理范式具有潜力，但计算开销巨大。现有效率方法主要依赖局部的单轨迹信号，缺乏利用全局并行分支动态的机制。本文提出2D Probing接口，通过周期性探测暴露并行思维的宽度-深度动态，使系统能够在全局视角下自适应分配计算资源。实验表明，Parallel-Probe在保持推理质量的同时，相比基线方法显著降低了并行推理的计算成本。

- **Bridging Online and Offline RL: Contextual Bandit Learning for Multi-Turn Code Generation** `[RL]` — [2602.03806](https://arxiv.org/abs/2602.03806) | [GitHub](https://github.com/OSU-NLP-Group/cobalt)
  > 在线RL训练效果更优但成本高且不稳定，离线RL成本低但效果受限。本文观察到多轮代码生成可建模为单步可恢复马尔可夫决策过程，提出Cobalt方法——利用参考LLM收集轨迹后将其分割为上下文提示，再通过单步在线bandit学习完成轨迹。Cobalt超越了基于GRPO和VeRPO的多轮在线RL基线，在LiveCodeBench上将R1-Distill 8B和Qwen3 8B的Pass@1分别提升9.0和6.2个绝对值，同时分析了上下文奖励攻击问题并提出缓解方案。

- **Glance and Focus Reinforcement for Pan-cancer Screening** `[RL]` — [2601.19103](https://arxiv.org/abs/2601.19103) | [GitHub](https://github.com/Luffy03/GF-Screen)
  > 大规模CT扫描中的泛癌症筛查面临极端前后景不平衡的挑战，现有AI方法难以定位多种类型的微小病变。本文提出「扫视与聚焦」强化学习框架，先粗粒度扫描定位候选区域，再精细聚焦分析，有效解决了大体积CT中病灶检测的效率与精度问题。在多癌症类型的大规模CT数据集上，该方法显著优于现有方法，展示了RL在医学图像分析中的应用潜力。

- **Contextualized Visual Personalization in Vision-Language Models** `[RL]` `[VLM]` — [2602.03454](https://arxiv.org/abs/2602.03454) | [GitHub](https://github.com/oyt9306/CoViP)
  > 现有VLM方法难以基于用户特定视觉经验生成个性化回复，缺乏将视觉输入与用户积累视觉-文本上下文关联的能力。本文将此挑战正式化为「上下文化视觉个性化」问题，提出CoViP统一框架，包含新颖的个性化图像描述基准、基于RL的后训练方案和下游个性化诊断任务。实验表明，CoViP在个性化视觉理解和生成任务上显著优于基线，为VLM个性化能力的评估和提升建立了系统性方法。

- **SimpleGPT: Improving GPT via A Simple Normalization Strategy** `[微调]` — [2602.01212](https://arxiv.org/abs/2602.01212) | [GitHub](https://github.com/Ocram7/SimpleGPT)
  > 本文从二阶几何视角重新审视Transformer优化，建立了架构设计、激活尺度、Hessian矩阵与最大可容忍学习率之间的直接联系。提出SimpleNorm归一化策略，通过构造稳定中间激活尺度来提升训练稳定性。在大规模GPT预训练实验中，SimpleGPT在多个语言建模基准上取得改进，同时简化了架构设计，无需复杂调参即可获得更稳定的训练动态和更优的模型性能。

- **MedSAM-Agent: Empowering Interactive Medical Image Segmentation with Multi-turn Agentic Reinforcement Learning** `[RL]` — [2602.03320](https://arxiv.org/abs/2602.03320) | [GitHub](https://github.com/CUHK-AIM-Group/MedSAM-Agent)
  > 医学图像分割正从任务特定模型向通用框架演进。本文提出MedSAM-Agent，基于多模态大语言模型作为自主智能体，采用可验证奖励的强化学习（RLVR）协调SAM等专业工具，支持多轮交互式分割。与现有依赖单轮、固定交互策略的方法不同，MedSAM-Agent能自适应地进行多步推理和工具调用，在多种医学图像分割任务上达到先进水平，展示了RLVR在医疗AI中的应用潜力。

- **LRAgent: Efficient KV Cache Sharing for Multi-LoRA LLM Agents** `[无需训练]` — [2602.01053](https://arxiv.org/abs/2602.01053) | [GitHub](https://github.com/hjeon2k/LRAgent)
  > 多LLM智能体系统中，角色专化通常通过多LoRA实现，但各智能体对相同的长工具轨迹独立构建KV缓存，导致内存和计算开销巨大。LRAgent提出高效KV缓存共享框架，将预训练权重产生的高度相似基础缓存进行共享，同时保留LoRA适配器产生的轻量低秩缓存。实验表明，LRAgent在多LoRA多智能体系统中显著降低了内存占用和延迟，同时保持了各智能体的专有推理能力。

- **Privasis: Synthesizing the Largest "Public" Private Dataset from Scratch** `[微调]` — [2602.03183](https://arxiv.org/abs/2602.03183) | [GitHub](https://github.com/skywalker023/privasis)
  > 隐私敏感数据研究长期受数据稀缺制约，与其他受益于数据规模化的领域形成对比。随着现代AI智能体获得对敏感个人信息的持久访问权，该问题愈发紧迫。Privasis从头合成迄今最大规模的「公开」隐私数据集，通过生成既遵循真实隐私模式又不含真实个人信息的合成数据，为隐私保护研究提供数据基础。实验验证了合成数据在训练和评估隐私感知AI系统方面的有效性。

- **FullStack-Agent: Enhancing Agentic Full-Stack Web Coding via Development-Oriented Testing and Repository Back-Translation** `[微调]` — [2602.03798](https://arxiv.org/abs/2602.03798) | [GitHub](https://github.com/mnluzimu/FullStack-Agent)
  > 帮助非专业用户开发复杂交互式网站是LLM驱动代码智能体的热门任务，但现有方法倾向于仅生成前端页面，掩盖了对真实全栈数据处理和存储的缺失。FullStack-Agent提出统一系统，结合多智能体开发框架（FullStack-Dev）、通过仓库增强和回翻译的自我改进方法（FullStack-Learn），以及全栈开发基准（FullStack-Bench）。以Qwen3-Coder-480B为骨干，在前后端和数据库测试上分别达64.7%/77.8%/77.9%，超越SOTA 8.7/38.2/15.9个点。

- **Decouple Searching from Training: Scaling Data Mixing via Model Merging for Large Language Model Pre-training** `[微调]` — [2602.00747](https://arxiv.org/abs/2602.00747) | [GitHub](https://github.com/Lucius-lsr/DeMix)
  > 确定有效的数据混合比例是LLM预训练的关键因素，但现有方法或依赖不可靠的小规模代理实验，或需要昂贵的大规模搜索。DeMix将搜索与训练解耦：先训练多个数据集各自的小型模型，再通过模型合并探索数据混合空间，无需对整体模型重复训练。实验表明，DeMix能以低成本找到接近最优的数据混合比例，在多个下游任务上提升了LLM预训练质量，显著降低了数据配方搜索的计算成本。

- **LycheeDecode: Accelerating Long-Context LLM Inference via Hybrid-Head Sparse Decoding** `[长文本]` `[无需训练]` — [2602.04541](https://arxiv.org/abs/2602.04541) | [GitHub](https://github.com/HITsz-TMG/TMGNLP)
  > 长上下文LLM推理面临KV缓存访问带宽瓶颈。LycheeDecode提出混合头稀疏解码方法，通过区分不同注意力头的稀疏性需求——部分头使用完整注意力，其余头使用稀疏近似——实现了高效的长上下文推理。实验证明，LycheeDecode在多种长上下文任务上保持了接近全注意力的准确率，同时将解码延迟降低了显著幅度，为长上下文LLM部署提供了实用加速方案。

- **Balancing Understanding and Generation in Discrete Diffusion Models** `[微调]` `[扩散模型]` — [2602.01362](https://arxiv.org/abs/2602.01362) | [GitHub](https://github.com/MzeroMiko/XDLM)
  > 在离散生成建模中，Masked扩散语言模型（MDLM）擅长语义理解和零样本泛化，而均匀噪声扩散语言模型（UDLM）在少步生成质量上更强，但两者均无法在两个维度上均衡表现。本文提出XDLM，桥接两种范式，在同一模型中平衡理解与生成能力。通过设计新颖的混合噪声调度和联合训练目标，XDLM在文本理解和生成基准上均显著优于各自的单一模型基线。

- **ObjEmbed: Towards Universal Multimodal Object Embeddings** `[VLM]` `[无需训练]` — [2602.01753](https://arxiv.org/abs/2602.01753) | [GitHub](https://github.com/WeChatCV/ObjEmbed)
  > 本文提出ObjEmbed，迈向通用多模态对象嵌入表示，使视觉-语言模型能够在统一的嵌入空间中理解和检索任意物体。ObjEmbed通过大规模多模态对比学习，将图像区域和文本描述映射到对齐的嵌入空间，支持跨模态的细粒度对象检索和理解。在多个视觉定位和检索基准上，ObjEmbed相比现有方法取得了显著提升，展示了通用对象嵌入在多模态任务中的广泛应用潜力。

- **SafeGround: Know When to Trust GUI Grounding Models via Uncertainty Calibration** `[VLM]` — [2602.02419](https://arxiv.org/abs/2602.02419) | [GitHub](https://github.com/eric-ai-lab/SAFEGROUND)
  > GUI定位旨在将自然语言指令翻译为可执行的屏幕坐标，但错误定位可能导致难以逆转的高代价操作（如错误付款）。本文提出SafeGround，一种不确定性感知的GUI定位框架，通过不确定性校准判断何时信任定位模型的预测。当不确定性高时，框架选择放弃操作或请求人工确认，从而在保持高成功率的同时显著减少危险错误操作，提升了GUI智能体在真实应用中的可靠性。

- **MEG-XL: Data-Efficient Brain-to-Text via Long-Context Pre-Training** `[长文本]` `[微调]` — [2602.02494](https://arxiv.org/abs/2602.02494) | [GitHub](https://github.com/neural-processing-lab/MEG-XL)
  > 临床脑-文本接口为瘫痪患者设计，但受限于训练数据稀缺。现有预训练方法仅使用数秒的神经上下文，无法捕获语音展开的长时统计规律。MEG-XL提出基于长上下文预训练的脑文本基础模型，每个训练样本使用2.5分钟的MEG上下文，有效学习跨时间尺度的神经统计先验。实验表明，MEG-XL在数据高效场景下的词解码性能显著优于现有方法，为数据稀缺的临床脑机接口应用提供了实用解决方案。

- **You Need an Encoder for Native Position-Independent Caching** `[长文本]` — [2602.01519](https://arxiv.org/abs/2602.01519) | [GitHub](https://github.com/shijuzhao/Comb)
  > LLM的KV缓存基于前缀结构，对无序检索的上下文处理效率极低。位置无关缓存（PIC）旨在实现无位置约束的KV复用，但现有方法往往存在显著的精度退化。本文提出通过引入编码器组件来实现原生PIC，无需改变解码器推理过程即可获得位置无关的KV表示。实验表明，该方法在多种上下文检索场景中，显著优于现有PIC方法，在准确率和推理效率之间取得了更好的平衡。

- **Position: Agentic Evolution is the Path to Evolving LLMs** `[RL]` `[微调]` — [2602.00359](https://arxiv.org/abs/2602.00359) | [GitHub](https://github.com/ventr1c/agentic-evoluiton)
  > 本文提出「智能体进化」作为持续改进LLM的关键路径，通过智能体在开放环境中自主执行任务、收集经验并利用这些经验进行自我优化。文章系统阐述了智能体进化的核心要素：经验收集、质量筛选和迭代训练，并展示了该范式如何解决单纯依赖人工数据标注的可扩展性瓶颈。实验验证了智能体进化在多个任务域中有效提升LLM能力的潜力，为构建持续自我改进的AI系统提供了框架。


## 2026年2月5日

- **FASA: Frequency-aware Sparse Attention** `[长文本]` — [2602.03152](https://arxiv.org/abs/2602.03152) | [GitHub](https://github.com/AMAP-ML/FASA-ICLR2026)
  > FASA 提出了一种频率感知稀疏注意力框架，解决大语言模型处理长文本时 KV 缓存显存开销过大的问题。现有方法要么静态剪枝导致信息不可恢复丢失，要么动态启发式策略无法充分捕捉查询相关的 token 重要性。FASA 通过频率域分析实现查询感知的 token 驱逐，在保持模型性能的同时大幅降低显存占用。实验在多个长文本任务上验证了方法的有效性，该工作已被 ICLR 2026 接收。

- **WideSeek-R1: Exploring Width Scaling for Broad Information Seeking via Multi-Agent Reinforcement Learning** `[RL]` — [2602.04634](https://arxiv.org/abs/2602.04634) | [GitHub](https://github.com/RLinf/RLinf)
  > WideSeek-R1 探索了多智能体系统的「宽度扩展」维度，与现有以单智能体深度推理为主的路线互补。针对广泛信息检索任务，提出通过多智能体强化学习协调并行工作流，取代人工设计的工作流和轮流交互模式。实验表明，在宽广信息检索场景下，宽度扩展比单智能体深度扩展更能有效提升整体性能，为多智能体 RL 系统设计提供了新范式。

- **Training Data Efficiency in Multimodal Process Reward Models** `[VLM]` `[微调]` — [2602.04145](https://arxiv.org/abs/2602.04145) | [GitHub](https://github.com/JinYuanLi0012/Balanced-Info-MPRM)
  > 本文研究多模态过程奖励模型（MPRM）的训练数据效率问题。实验发现现有蒙特卡洛标注语料存在大量冗余，随机下采样快速饱和。作者提出「平衡信息分数（BIS）」，从标签混合度和标签可靠性两个维度对训练样本评分排序，仅用 10% 数据即可匹配全量训练效果，大幅降低 MPRM 训练成本。在多个视觉推理基准上验证了方法的有效性。

- **Rethinking the Trust Region in LLM Reinforcement Learning** `[RL]` `[微调]` — [2602.04879](https://arxiv.org/abs/2602.04879) | [GitHub](https://github.com/sail-sg/Stable-RL)
  > 本文指出 PPO 中的概率比值裁剪机制对大词表 LLM 存在结构性缺陷：低概率 token 的更新被过度惩罚，高概率 token 则惩罚不足，导致学习动态次优。作者提出 DPPO（Direct Policy Optimization with direct divergence），用全变差或 KL 散度直接近似策略分布变化，构建更有原则性的信任域。在 AIME24 等推理任务上，DPPO 显著优于 GRPO 基线，训练稳定性更强。

- **TIDE: Trajectory-based Diagnostic Evaluation of Test-Time Improvement in LLM Agents** `[MeM]` — [2602.02196](https://arxiv.org/abs/2602.02196) | [GitHub](https://github.com/yayayacc/TIDE)
  > TIDE 针对 LLM 智能体的「测试时自我改进（TTI）」能力提出轨迹级诊断评估框架。现有评估指标无法捕捉任务优化效率、错误后行为适应及工作记忆利用率。TIDE 通过分析智能体与环境交互轨迹，提供与智能体架构和环境无关的细粒度诊断。在 ALFWorld、WebShop 等多个环境上的实验揭示了不同 TTI 策略的内在工作机制与失败模式。

- **Residual Context Diffusion Language Models** `[无需训练]` `[扩散模型]` — [2601.22954](https://arxiv.org/abs/2601.22954) | [GitHub](https://github.com/yuezhouhu/residual-context-diffusion)
  > 扩散大语言模型（dLLM）可并行解码多个 token，但现有重掩码机制只保留高置信度 token，丢弃的 token 中仍包含有用的上下文信息。本文提出残差上下文扩散（RCD），将被丢弃 token 的分布转化为上下文残差注入下一去噪步骤，通过两阶段训练避免反向传播的内存开销。在 AIME24/25 等难题基准上，RCD 相比序列去噪（SeqD）一致提升推理准确率，并行度提升 4 倍同时维持峰值精度。

- **Self-Hinting Language Models Enhance Reinforcement Learning** `[RL]` `[微调]` — [2602.03143](https://arxiv.org/abs/2602.03143) | [GitHub](https://github.com/BaohaoLiao/SAGE)
  > SAGE（自提示 GRPO 优化框架）解决 GRPO 在稀疏奖励下因组内优势坍塌导致更新消失的问题。对于模型无法采样到正确轨迹的困难 prompt，SAGE 让模型从参考答案中自生成提示（hint），将该 hint 与原始 prompt 共同作为输入，确保困难样本的正确轨迹被采样用于策略更新。实验表明 SAGE 将困难 prompt 利用率提高约 10%，在多数学推理基准上持续优于 GRPO 基线，且维持相似熵量级。

- **Semantic Routing: Exploring Multi-Layer LLM Feature Weighting for Diffusion Transformers** `[无需训练]` `[扩散模型]` — [2602.03510](https://arxiv.org/abs/2602.03510) | [GitHub](https://github.com/zooblastlbz/SemanticRouting)
  > 语义路由研究如何将 LLM 多层隐状态动态融合用于 DiT 文本到图像模型的文本条件，解决传统单层静态文本条件无法适应 LLM 的语义层次结构与扩散模型非平稳去噪动态的问题。本文提出统一归一化凸融合框架，配备轻量门控机制，系统探索时间维度、深度维度和联合融合策略。实验发现「深度维度语义路由」效果最优，显著提升文本-图像对齐和组合生成能力。

- **AutoFigure: Generating and Refining Publication-Ready Scientific Illustrations** — [2602.03828](https://arxiv.org/abs/2602.03828) | [GitHub](https://github.com/ResearAI/AutoFigure)
  > AutoFigure 是首个从科学文本自动生成出版级别科学插图的智能体框架，配套提出 FigureBench——首个大规模科学插图生成基准，包含 3300 个高质量文本-图像对，覆盖论文、综述、博客和教材等多种来源。AutoFigure 通过迭代精炼机制将 LLM 的长文本理解与代码生成能力结合，输出结构化、可编辑的矢量科学图表。实验表明 AutoFigure 在自动评估和人工评估上均显著超越现有基线。

- **A-RAG: Scaling Agentic Retrieval-Augmented Generation via Hierarchical Retrieval Interfaces** `[无需训练]` `[长文本]` — [2602.03442](https://arxiv.org/abs/2602.03442) | [GitHub](https://github.com/Ayanami0730/arag)
  > A-RAG 提出了一种智能体式 RAG 框架，通过分层检索接口（关键词检索、语义检索、片段阅读）让模型参与检索决策，而非依赖单次检索或预定义工作流。前沿语言模型的强推理和长程工具调用能力在现有 RAG 范式中被严重低估。A-RAG 允许模型根据任务需求自主选择检索粒度，在多跳问答任务上达到最优性能，并随模型能力提升实现高效扩展。

- **PaperSearchQA: Learning to Search and Reason over Scientific Papers with RLVR** `[RL]` — [2601.18207](https://arxiv.org/abs/2601.18207) | [GitHub](https://github.com/jmhb0/PaperSearchQA)
  > PaperSearchQA 提出了用于训练科学文献搜索智能体的强化学习环境，专注于生物医学领域的技术问答。系统包含从科学摘要自动生成 QA 数据的流水线（约 60K 样本）和检索语料库，用 RLVR 仅监督最终答案准确率来训练搜索智能体。实验表明训练后的智能体能泛化到未见过的 BioASQ 基准，展现了 RLVR 在专业领域文献搜索推理上的潜力。

- **Horizon-LM: A RAM-Centric Architecture for LLM Training** `[微调]` — [2602.04816](https://arxiv.org/abs/2602.04816) | [GitHub](https://github.com/DLYuanGod/Horizon-LM)
  > Horizon-LM 提出了以 RAM 为核心的 LLM 训练架构，打破训练规模与多 GPU 集群的强耦合。核心思路是将 FP32 主权重存于 CPU 内存，GPU 仅保留 BF16 工作副本，通过 CPU-GPU 协同执行实现单卡训练 120B+ 参数模型。相比 GPU 中心式范式，显著降低了显存需求和分布式运行时复杂度，同时支持 YAML 配置和自动 CUDA 扩展构建，已验证 Qwen2/2.5 全系列模型的训练。

- **MEnvAgent: Scalable Polyglot Environment Construction for Verifiable Software Engineering** — [2601.22859](https://arxiv.org/abs/2601.22859) | [GitHub](https://github.com/ernie-research/MEnvAgent)
  > MEnvAgent 提出了跨编程语言的可执行环境自动构建框架，解决可验证软件工程数据集稀缺的瓶颈。采用多智能体规划-执行-验证架构，自主解决环境构建失败并通过环境复用机制提升效率，支持 Python、Java、TypeScript 等 10 种主流编程语言。已发布 MEnvData-SWE（3005 个任务实例，942 个代码仓库）和 MEnvBench（1000 个评估任务），是目前最大的开源多语言可验证软件工程数据集。

- **Agent-Omit: Training Efficient LLM Agents for Adaptive Thought and Observation Omission via Agentic Reinforcement Learning** `[RL]` `[微调]` — [2602.04284](https://arxiv.org/abs/2602.04284) | [GitHub](https://github.com/usail-hkust/Agent-Omit)
  > Agent-Omit 提出了通过智能体强化学习训练 LLM 智能体自适应省略冗余思维和观察的统一框架。现有方法对交互轨迹中所有步骤一视同仁，忽略了不同轮次中思维必要性和观察有效性的差异。Agent-Omit 量化分析思维和观察对智能体效率的影响，训练模型自主判断何时省略，在保持任务性能的同时大幅降低 token 消耗，在多个智能体基准上取得显著效率提升。

- **D-CORE: Incentivizing Task Decomposition in Large Reasoning Models for Complex Tool Use** `[RL]` `[微调]` — [2602.02160](https://arxiv.org/abs/2602.02160) | [GitHub](https://github.com/alibaba/EfficientAI)
  > D-CORE 提出两阶段训练框架解决大型推理模型（LRM）在复杂工具调用场景下的「惰性推理」问题：首先通过自蒸馏激励子任务分解推理能力，再用多样性感知强化学习恢复模型的反思推理能力。在 BFCLv3 基准上，D-CORE-8B 达到 77.7% 准确率（超越最优 8B 模型 5.7%），D-CORE-14B 以 79.3% 超越所有 70B 以下模型，建立了新的最优性能。

- **MeKi: Memory-based Expert Knowledge Injection for Efficient LLM Scaling** `[MeM]` — [2602.03359](https://arxiv.org/abs/2602.03359) | [GitHub](https://github.com/ningding-o/MeKi)
  > MeKi（基于内存的专家知识注入）提出通过存储空间而非算力来扩展边缘设备 LLM 性能的新范式。针对手机等边缘设备 RAM 和 NPU 资源受限、无法通过增加参数或测试时计算扩展的挑战，MeKi 为每个 Transformer 层配备 token 级内存专家，利用快闪存储存储大量知识块并在推理时按需调取。实验表明 MeKi 在保持实时推理速度的同时，以更小的参数规模达到更强模型的性能。

- **AgentArk: Distilling Multi-Agent Intelligence into a Single LLM Agent** `[微调]` — [2602.03955](https://arxiv.org/abs/2602.03955) | [GitHub](https://github.com/AIFrontierLab/AgentArk)
  > AgentArk 提出将多智能体系统的集体动态内化为单个模型权重的蒸馏框架，将显式测试时交互转化为隐式模型能力。研究三种层次化蒸馏策略：推理增强微调、轨迹增强和群体迭代推理蒸馏。单智能体系统在保持多智能体级别推理性能的同时，大幅降低计算成本和错误传播风险。在数学推理、代码生成等多任务场景下验证了方法的通用性和扩展性。

- **Proxy Compression for Language Modeling** `[微调]` — [2602.04289](https://arxiv.org/abs/2602.04289) | [GitHub](https://github.com/LZhengisme/proxy-compression)
  > 代理压缩提出一种新型语言模型训练方案，在保留压缩输入效率优势的同时提供端到端的原始字节推理接口，解除模型对固定分词器的依赖。训练时语言模型同时在原始字节序列和外部压缩器生成的压缩视图上联合训练（支持 gzip、神经压缩等），推理时模型可直接处理原始字节。实验在代码生成和语言建模任务上验证了代理压缩的效果，为构建通用字节级语言模型提供新思路。

- **Self-Rewarding Sequential Monte Carlo for Masked Diffusion Language Models** `[无需训练]` `[扩散模型]` — [2602.01849](https://arxiv.org/abs/2602.01849) | [GitHub](https://github.com/Algolzw/self-rewarding-smc)
  > 本文提出自奖励序列蒙特卡洛（SR-SMC），一种针对掩码扩散语言模型（MDLM）的推理时扩展算法。现有 MDLM 依赖基于置信度的贪婪解码，导致生成多样性坍塌。SR-SMC 通过并行运行多个相互作用的扩散过程，以扩散模型自身的轨迹级置信度作为重要性权重引导采样，无需任何奖励模型即可提升生成质量。在 MDLM、BD3-LMs、LLaDA-1.5 和 Dream-7B 上均实现一致的性能提升。

- **Context Learning for Multi-Agent Discussion** `[微调]` — [2602.02350](https://arxiv.org/abs/2602.02350) | [GitHub](https://github.com/HansenHua/M2CL-ICLR26)
  > M2CL 针对多智能体讨论（MAD）中因各智能体上下文对齐不足导致的「讨论不一致」问题，提出多 LLM 上下文学习方法。为每个智能体学习独立的上下文生成器，能够在每轮讨论中动态生成个性化上下文指令，通过自动信息组织和精炼来维护一致的协作推理过程。在数学推理、常识推理等多任务上验证了 M2CL 显著改善讨论一致性并提升整体问题解决性能，已被 ICLR 2026 接收。

- **EntRGi: Entropy Aware Reward Guidance for Diffusion Language Models** `[无需训练]` `[扩散模型]` — [2602.05000](https://arxiv.org/abs/2602.05000) | [GitHub](https://github.com/atutej/entrgi)
  > EntRGi 研究离散扩散语言模型的推理时奖励引导问题。由于离散 token 无法直接对奖励模型求梯度，现有方法要么用连续松弛替代（损害梯度质量），要么用直通估计器（梯度信号失真）。EntRGi 提出根据模型预测熵动态在软嵌入和硬 token 之间插值：高熵（低置信度）时偏向软嵌入保证梯度质量，低熵时偏向硬 token 保证奖励模型可靠性。无需微调即可应用于任意预训练扩散 LLM。

- **SAFE: Stable Alignment Finetuning with Entropy-Aware Predictive Control for RLHF** `[RL]` `[微调]` — [2602.04651](https://arxiv.org/abs/2602.04651) | [GitHub](https://github.com/ryyzn9/SAFE)
  > SAFE 提出了针对 LM-RLHF 场景的纯在线策略 Actor-Critic 强化学习方法，解决 PPO 在对齐微调中存在的奖励震荡、熵坍塌、价值函数漂移和策略突然发散等问题。核心创新是熵感知预测控制器，通过自适应 KL 阈值动态调整 KL 惩罚，配合双软最小评论家网络和层归一化设计，在无需频繁重启和大量超参数调整的情况下保持训练稳定性。实验在多个 LLM 家族（Qwen3、Llama3、Gemma3）上验证了效果。

- **OmniRad: A Radiological Foundation Model for Multi-Task Medical Image Analysis** `[VLM]` `[微调]` — [2602.04547](https://arxiv.org/abs/2602.04547) | [GitHub](https://github.com/unica-visual-intelligence-lab/OmniRad)
  > OmniRad 是基于 120 万张医学影像自监督预训练的放射学基础模型，强调表示复用和跨任务迁移能力。模型在分类、分割和放射学报告生成三类任务上统一评估，支持轻量 LoRA 适配器（冻结主干）和全量端到端微调两种下游适配模式。通过 STA（空间 token 聚合）从多 ViT 层提取多尺度特征，结合 DEIMv2 风格的 HybridEncoder 实现密集预测。在多个放射学下游任务上取得领先性能。


## 2026年2月6日

- **Spider-Sense: Intrinsic Risk Sensing for Efficient Agent Defense with Hierarchical Adaptive Screening** `[无需训练]` — [2602.05386](https://arxiv.org/abs/2602.05386) | [GitHub](https://github.com/aifinlab/Spider-Sense)
  > 现有 Agent 安全机制依赖强制检查范式，在固定阶段触发安全验证，导致开销大且不灵活。本文提出 Spider-Sense 框架，基于「内生风险感知」(IRS) 的事件驱动防御机制，使 Agent 保持潜在警觉，仅在感知到风险时触发防御。框架分层自适应筛查，兼顾效率与安全性，在多类攻击场景下显著降低 Token 消耗，同时维持强防御性能。

- **MemSkill: Learning and Evolving Memory Skills for Self-Evolving Agents** `[微调]` `[MeM]` — [2602.02474](https://arxiv.org/abs/2602.02474) | [GitHub](https://github.com/ViktorAxelsen/MemSkill)
  > 现有 LLM Agent 记忆系统依赖静态手工设计的操作，难以适应多样交互模式。MemSkill 将记忆操作重构为可学习、可进化的「记忆技能」，结构化地提取、整合和剪枝交互历史。通过 Controller 动态选择相关技能，配合 Learner 在线更新技能，MemSkill 在长轨迹任务上超越现有记忆基线，记忆质量与效率显著提升。

- **Length-Unbiased Sequence Policy Optimization: Revealing and Controlling Response Length Variation in RLVR** `[RL]` — [2602.05261](https://arxiv.org/abs/2602.05261) | [GitHub](https://github.com/murphy4122/LUSPO)
  > RLVR 训练中，响应长度变化被视为推理能力增长的关键因素，但不同算法的长度变化规律差异显著。本文深入分析主流 RLVR 算法组件，从理论上揭示长度偏差的根源，提出「长度无偏序列策略优化」(LUSPO)，通过对序列级奖励进行长度归一化消除偏差，在保持推理准确率的同时有效控制响应长度，实验验证了理论分析的有效性。

- **DFlash: Block Diffusion for Flash Speculative Decoding** `[无需训练]` `[扩散模型]` — [2602.06036](https://arxiv.org/abs/2602.06036) | [GitHub](https://github.com/z-lab/dflash)
  > 自回归 LLM 解码本质上是串行的，导致高推理延迟和低 GPU 利用率。投机解码依赖草稿模型并行验证，但现有方法草稿阶段仍是自回归的。DFlash 提出用轻量级块扩散模型作为草稿模型，实现真正并行草稿生成。DFlash 在多个主流模型（Qwen3、LLaMA 等）上相比标准解码实现 2-3× 加速，同时保持输出质量不变。

- **Multi-Task GRPO: Reliable LLM Reasoning Across Tasks** `[RL]` `[微调]` — [2602.05547](https://arxiv.org/abs/2602.05547) | [GitHub](https://github.com/rsshyam/MT-GRPO)
  > 基于 GRPO 的 RL 后训练广泛用于提升 LLM 单任务推理，但多任务场景下直接扩展会导致部分任务优化主导、其他任务停滞。本文提出 MT-GRPO，动态调整任务权重以明确优化最差任务性能，并引入零优势感知的梯度校正处理任务贡献不均问题。在数学、代码、逻辑等多任务评测中，MT-GRPO 显著提升最差任务指标，整体推理可靠性更强。

- **DASH: Faster Shampoo via Batched Block Preconditioning and Efficient Inverse-Root Solvers** `[微调]` — [2602.02016](https://arxiv.org/abs/2602.02016) | [GitHub](https://github.com/IST-DASLab/DASH)
  > Shampoo 是领先的近似二阶优化器，但内部运算（特别是矩阵逆根计算）代价高昂，导致训练速度大幅降低。DASH（分布式加速 Shampoo）通过两项核心技术解决此问题：一是将预条件块堆叠为 3D 张量批量处理以提升 GPU 利用率，二是提出高效逆根求解器。在 LLM 预训练实验中，DASH 相比标准 Shampoo 达到接近 AdamW 的计算开销，同时保留二阶优化的收敛优势。

- **SwimBird: Eliciting Switchable Reasoning Mode in Hybrid Autoregressive MLLMs** `[VLM]` `[微调]` — [2602.06040](https://arxiv.org/abs/2602.06040) | [GitHub](https://github.com/Accio-Lab/SwimBird)
  > 现有多模态 LLM 主要依赖文本 CoT 推理，对视觉密集型任务效果有限；注入固定数量连续隐状态作为「视觉思维」会损害文本逻辑推理。本文提出 SwimBird，通过可切换推理模式的混合自回归 MLLM，使模型能根据不同查询自适应选择文本或视觉推理路径。在视觉问答、多步推理等任务上，SwimBird 相比纯文本推理基线取得显著提升，同时维持文本推理能力。

- **V-Retrver: Evidence-Driven Agentic Reasoning for Universal Multimodal Retrieval** `[VLM]` `[无需训练]` — [2602.06034](https://arxiv.org/abs/2602.06034) | [GitHub](https://github.com/chendy25/V-Retrver)
  > 现有多模态检索方法依赖静态视觉编码和语言驱动推理，在视觉模糊案例中易产生推测性错误。V-Retrver 将多模态检索重构为基于视觉检查的 Agent 推理过程，通过外部视觉工具主动获取细粒度视觉证据。V-Retrver 在多个通用多模态检索基准上达到最优性能，相比依赖 CoT 重排序的方法大幅提升在模糊图像检索场景下的准确率。

- **CoPE: Clipped RoPE as A Scalable Free Lunch for Long Context LLMs** `[长文本]` `[无需训练]` — [2602.05258](https://arxiv.org/abs/2602.05258) | [GitHub](https://github.com/hrlics/CoPE)
  > RoPE 是 LLM 上下文扩展的关键组件，现有扩展方法分为 OOD 缓解（缩放频率）和语义建模（优先关注语义相似 Token）两类。本文提出 CoPE，通过对 RoPE 低频分量进行软裁剪，统一上述两个看似矛盾的目标：消除 OOD 异常值的同时优化语义建模。CoPE 是免训练的「即插即用」方案，在多个长文本任务上持续提升性能，几乎零额外计算开销。

- **Approximation of Log-Partition Function in Policy Mirror Descent Induces Implicit Regularization for LLM Post-Training** `[RL]` `[微调]` — [2602.05933](https://arxiv.org/abs/2602.05933) | [GitHub](https://github.com/horizon-rl/OpenKimi)
  > 策略镜像下降（PMD）为 RL 后训练提供了原则性框架，Kimi K1.5/K2 等先进 LLM 均采用此方法。然而理想的 PMD 闭合解依赖配分函数的精确估计，在 LLM 庞大动作空间中极具挑战。本文研究实用算法 PMD-mean，用采样策略下的均值奖励近似对数配分项，并在对数策略空间进行回归。理论分析表明此近似带来隐式正则化效果，有助于防止过拟合，实验结果验证了算法有效性。

- **Breaking the Static Graph: Context-Aware Traversal for Robust Retrieval-Augmented Generation** `[无需训练]` `[长文本]` — [2602.01965](https://arxiv.org/abs/2602.01965) | [GitHub](https://github.com/kwunhang/CatRAG)
  > 现有基于知识图谱的 RAG 方法（如 HippoRAG）依赖索引时固定的转移概率，导致随机游走易被「枢纽」高度节点偏转，丢失关键证据链。本文提出「打破静态图」框架 CatRAG，通过上下文感知遍历动态调整边的相关性权重，使随机游走更关注与查询语义相关的路径。在多跳 QA 基准上，CatRAG 显著提升完整证据链召回率，减少幻觉。

- **Failing to Explore: Language Models on Interactive Tasks** — [2601.22345](https://arxiv.org/abs/2601.22345) | [GitHub](https://github.com/mahdi-jfri/explore-exploit-bench)
  > 本文评估语言模型在有限交互预算下探索交互环境的能力，提出三类难度可控的参数化任务，覆盖连续和离散环境。实验发现当前 SOTA 模型系统性地探索不足，性能常显著劣于简单探索-利用启发式基线，且随预算增加扩展性弱。研究了两种轻量级干预：将固定预算拆分为并行执行（意外地提升了性能）以及周期性总结交互历史，为改进 LLM 探索能力提供实证依据。

- **Assessing Domain-Level Susceptibility to Emergent Misalignment from Narrow Finetuning** `[微调]` — [2602.00298](https://arxiv.org/abs/2602.00298) | [GitHub](https://github.com/abhishek9909/assessing-domain-emergent-misalignment)
  > 涌现性错误对齐（Emergent Misalignment）对 AI 安全构成风险。本文对 11 个不同领域的不安全数据集微调的 LLM 群体（基于 Qwen2.5-Coder-7B 和 GPT-4o-mini）进行系统评测，发现：(i) 后门触发器在 77.8% 的领域中加剧错误对齐；(ii) 域级漏洞差异显著，成员推断指标可作为预测广泛错误对齐程度的先验。本文首次提供了按领域分级的涌现错误对齐分类排名，为 AI 安全和后训练研究提供参考。

## 2026年2月9日

- **Baichuan-M3: Modeling Clinical Inquiry for Reliable Medical Decision-Making** `[微调]` `[长文本]` — [2602.06570](https://arxiv.org/abs/2602.06570) | [GitHub](https://github.com/baichuan-inc/Baichuan-M3-235B)
  > 本文提出 Baichuan-M3，一个医疗增强型大语言模型，旨在将临床决策支持从被动问答转变为主动式、临床级别的诊断辅助。核心能力包括：(1) 主动信息获取以消除歧义；(2) 长程推理将零散证据整合为连贯诊断；(3) 自适应幻觉抑制确保事实可靠性。模型通过专门的训练流程模拟医生系统化工作流程。在 HealthBench、HealthBench-Hallu 和 ScanBench 上均取得最优结果，在临床问询、咨询与安全方面显著超越 GPT-5.2。模型权重已公开。

- **On the Entropy Dynamics in Reinforcement Fine-Tuning of Large Language Models** `[RL]` `[微调]` — [2602.03392](https://arxiv.org/abs/2602.03392) | [GitHub](https://github.com/agentscope-ai/Trinity-RFT)
  > 本文对大语言模型强化微调（RFT）过程中的熵动态建立了理论框架。以单次 logit 更新下熵变化的判别表达式为起点，推导出熵变一阶表达式，并将其推广至 GRPO 的更新公式。理论分析揭示了各类基于熵的方法的统一视角，并启发了熵判别器裁剪方法的设计。实验验证了主要结论，并展示了熵控制方法在优化 LLM 微调中探索与利用平衡方面的有效性。结果表明，该方法在 RFT 训练中显著改善了熵崩塌问题。

- **Self-Improving Multilingual Long Reasoning via Translation-Reasoning Integrated Training** `[RL]` `[微调]` `[长文本]` — [2602.05940](https://arxiv.org/abs/2602.05940) | [GitHub](https://github.com/NJUNLP/TRIT)
  > 长推理模型在多语言场景中常出现「英语推理偏向」问题，即面对非英语问题时倾向于用英语推理，而强制使用问题语言推理则准确率大幅下降。本文提出 TRIT（Translation-Reasoning Integrated Training），一个无需外部反馈或额外多语言数据的自改进框架，将翻译训练整合进多语言推理训练中，同步提升多语言问题理解与回答生成能力。在 MMATH 上，该方法平均超越多个基线 7 个百分点，跨语言问题对齐提升超 10 个百分点，翻译质量在 FLORES-200 上提升最高 8.4 COMET 分。

- **POINTS-GUI-G: GUI-Grounding Journey** `[RL]` `[微调]` `[VLM]` — [2602.06391](https://arxiv.org/abs/2602.06391) | [GitHub](https://github.com/Tencent/POINTS-GUI)
  > 本文研究从基础能力弱的 VLM 出发，构建高性能 GUI 定位模型的完整技术路径。提出 POINTS-GUI-G-8B，在 ScreenSpot-Pro（59.9）、OSWorld-G（66.0）、ScreenSpot-v2（95.7）和 UI-Vision（49.9）上达到最优。成功的三大关键因素为：(1) 精细数据工程，包括多源数据格式统一、增广过滤与难度分级；(2) 改进训练策略，含视觉编码器持续微调与训练推理分辨率一致性；(3) 基于可验证奖励的强化学习——RL 不仅提升推理能力，在感知密集型 GUI 定位任务中同样显著改善精度。

- **Outcome Accuracy is Not Enough: Aligning the Reasoning Process of Reward Models** `[RL]` `[微调]` — [2602.04649](https://arxiv.org/abs/2602.04649) | [GitHub](https://github.com/QwenLM/RationaleRM)
  > 生成式奖励模型（GenRM）和 LLM-as-a-Judge 存在「欺骗性对齐」问题：模型以错误理由给出正确判断，过度依赖结果准确性导致 RLHF 泛化失效。本文提出「理由一致性」指标，量化模型推理过程与人类判断的对齐程度。在此基础上设计混合训练信号，将理由一致性与结果准确性结合。方法在 RM-Bench（87.1%）和 JudgeBench（82%）上达到最优，超越仅结果训练基线平均 5%；在 RLHF 阶段，创意写作任务上提升 7%；理由一致性分析确认该方法成功规避了欺骗性对齐陷阱。

- **OmniMoE: An Efficient MoE by Orchestrating Atomic Experts at Scale** `[微调]` — [2602.05711](https://arxiv.org/abs/2602.05711) | [GitHub](https://github.com/flash-algo/omni-moe)
  > 本文提出 OmniMoE，一个系统-算法协同设计的 MoE 框架，将专家粒度推向极致——引入向量级「原子专家」并结合共享密集 MLP 分支。针对路由复杂度和内存访问挑战，设计了笛卡尔积路由器（将复杂度从 O(N) 降至 O(√N)）和专家中心调度（将分散内存访问转为高效矩阵运算）。在七个基准上，OmniMoE（1.7B 激活参数）零样本准确率 50.9%，超越 DeepSeekMoE 和 PEER 等基线；推理延迟从 73ms 降至 6.7ms（10.9倍加速）。证明了大规模细粒度 MoE 可以同时快速且准确。

- **compar:IA: The French Government's LLM arena to collect French-language human prompts and preference data** `[微调]` — [2602.06669](https://arxiv.org/abs/2602.06669) | [GitHub](https://github.com/betagouv/ComparIA)
  > 非英语语言的 LLM 人类偏好数据严重匮乏。本文介绍 compar:IA，法国政府开发的开源平台，通过盲式成对比较界面大规模收集以法语为主的真实用户提示和偏好投票。截至 2026-02-07，已收集超 60 万条自由形式提示和 25 万条偏好投票，约 89% 为法语数据。发布对话、投票和反应三个互补数据集，并提供法语模型排行榜和用户交互分析。该平台正向国际化数字公共品演进，提供可复用的多语言偏好数据收集基础设施。

- **Uncovering Cross-Objective Interference in Multi-Objective Alignment** `[RL]` `[微调]` — [2602.06869](https://arxiv.org/abs/2602.06869) | [GitHub](https://github.com/yining610/ctwa)
  > 本文研究大语言模型多目标对齐中的「跨目标干扰」现象：训练提升部分目标性能的同时导致其他目标退化。通过对经典标量化算法的系统性研究，证明干扰现象普遍且具有强烈的模型依赖性。理论推导了局部协方差定律，并将其推广至带裁剪的代理目标。基于此提出 CTWA（协方差目标权重自适应），一种即插即用方法，通过维持目标奖励与训练信号的正协方差来缓解跨目标干扰。同时提供 PL 条件下的全局收敛分析，揭示跨目标干扰对模型几何特性的依赖。

- **SEMA: Simple yet Effective Learning for Multi-Turn Jailbreak Attacks** `[RL]` `[微调]` — [2602.06854](https://arxiv.org/abs/2602.06854) | [GitHub](https://github.com/fmmarkmq/SEMA)
  > 多轮越狱攻击是安全对齐聊天机器人的真实威胁模型。本文提出 SEMA，一个无需依赖现有策略或外部数据的多轮攻击者训练框架。SEMA 分两阶段：(1) 预填充自调优，通过在自生成的结构化非拒绝对话上微调来稳定后续学习；(2) 意图漂移感知奖励的强化学习，结合意图对齐、合规风险和细节程度三维度奖励训练攻击者。该框架统一了单轮和多轮场景，降低探索复杂度。在 AdvBench 上平均 ASR@1 达 80.1%，超过最优基线 33.9%，为 LLM 安全红队测试提供更强现实压力测试。

- **PlanViz: Evaluating Planning-Oriented Image Generation and Editing for Computer-Use Tasks** `[VLM]` `[无需训练]` — [2602.06663](https://arxiv.org/abs/2602.06663) | [GitHub](https://github.com/lijunxian111/PlanViz)
  > 本文提出 PlanViz，一个专门评估计算机使用任务中规划导向图像生成与编辑能力的基准。统一多模态模型（UMM）虽在自然图像生成和多模态推理上表现出色，但其在计算机使用规划任务中的潜力尚未被充分探索。PlanViz 聚焦三个日常子任务：路线规划、工作流程图和网页/UI 展示，采用人工标注问题和参考图像，并提出任务自适应评分指标 PlanScore，综合评估生成正确性、视觉质量和效率。实验揭示了当前模型的关键局限性，为未来研究指明方向。

- **Vision Transformer Finetuning Benefits from Non-Smooth Components** `[微调]` — [2602.06883](https://arxiv.org/abs/2602.06883) | [GitHub](https://github.com/ambroiseodt/vit-plasticity)
  > 本文分析视觉 Transformer 组件在迁移学习中的「可塑性」（plasticity），定义为输出对输入变化的平均变化率，高可塑性意味着低平滑性。通过理论分析和全面实验，证明注意力模块和前馈层的高可塑性持续带来更好的微调性能。关键发现挑战了平滑性有益的主流假设：在微调场景中，非平滑组件反而更具优势。本研究为迁移学习中 Transformer 组件优先级选择提供了原则性指导，揭示了 Transformer 函数特性的新视角。

- **AtlasPatch: An Efficient and Scalable Tool for Whole Slide Image Preprocessing in Computational Pathology** `[微调]` `[无需训练]` — [2602.03998](https://arxiv.org/abs/2602.03998) | [GitHub](https://github.com/AtlasAnalyticsLab/AtlasPatch)
  > 全切片图像（WSI）预处理是计算病理学 AI 工作流的基础，包括组织检测和补丁提取，但现有工具存在精度低或计算复杂度高的问题。本文提出 AtlasPatch，一个高效可扩展的幻灯片预处理框架。组织检测模块在约 3 万张 WSI 缩略图上通过高效微调 Segment-Anything 模型训练而成，从缩略图推断全分辨率切片的组织掩码，支持多种放大倍数下的补丁坐标提取，可直接流式传输到图像编码器或存储补丁图像，且 CPU/GPU 并行化。在分割精度、计算复杂度和下游多实例学习上均匹配最优性能，同时计算开销仅为其几分之一。

- **SEAD: Self-Evolving Agent for Multi-Turn Service Dialogue** `[RL]` `[微调]` — [2602.03548](https://arxiv.org/abs/2602.03548) | [GitHub](https://github.com/Da1yuqin/SEAD)
  > 当前服务对话系统依赖嘈杂低质量的人工对话数据，性能受限。本文提出 SEAD（自进化服务对话智能体），无需大规模人工标注即可学习有效策略。SEAD 将用户建模解耦为两个组件：Profile Controller（生成多样化用户状态管理训练课程）和 User Role-play Model（专注真实角色扮演），确保训练环境提供自适应场景而非不公平对手。实验表明，SEAD 显著超越开源基础模型和闭源商业模型，任务完成率提升 17.6%，对话效率提升 11.1%。

- **Learning a Generative Meta-Model of LLM Activations** `[无需训练]` `[MeM]` — [2602.06964](https://arxiv.org/abs/2602.06964) | [GitHub](https://github.com/g-luo/generative_latent_prior)
  > 现有神经网络激活分析方法（如 PCA、稀疏自编码器）依赖强结构假设。本文探索生成模型作为替代方案：在十亿个残差流激活上训练扩散模型，构建「元模型」学习网络内部状态分布。发现扩散损失随计算量平滑下降，并可靠预测下游效用：将元模型学习到的先验应用于引导干预可提升文本流畅性，随损失降低增益增大；元模型神经元在概念隔离方面表现提升，稀疏探测分数随损失降低而增加。结果表明，生成元模型为无强结构假设的可解释性研究提供了可扩展路径。

- **Table-as-Search: Formulate Long-Horizon Agentic Information Seeking as Table Completion** `[无需训练]` `[长文本]` — [2602.06724](https://arxiv.org/abs/2602.06724) | [GitHub](https://github.com/AIDC-AI/Marco-DeepResearch)
  > 当前信息检索智能体在长程探索中难以维持焦点和连贯性。本文提出 TaS（Table-as-Search），将信息检索任务重新表述为表格补全任务：将每个查询映射到外部数据库中的结构化表格模式，行表示搜索候选，列表示约束或所需信息，已填格严格记录历史和搜索结果，空白格作为明确搜索计划。TaS 统一了深度搜索、广度搜索和深度广度搜索三类任务。大量实验表明，TaS 在三类基准上显著超越多个最优基线，展现出优越的长程鲁棒性、效率、可扩展性和灵活性。

- **Seg-ReSearch: Segmentation with Interleaved Reasoning and External Search** `[RL]` `[微调]` `[VLM]` — [2602.04454](https://arxiv.org/abs/2602.04454) | [GitHub](https://github.com/iSEE-Laboratory/Seg-ReSearch)
  > 现有基于语言的分割系统受限于 MLLM 的冻结内部知识，难以处理需要最新信息或领域特定概念的真实场景。本文提出 Seg-ReSearch，通过交替推理与外部检索打破知识瓶颈，使分割系统能够处理超出模型冻结知识的动态开放世界查询。为有效训练此能力，设计了层次化奖励，平衡稀疏结果信号与刚性逐步监督之间的困境。同时构建 OK-VOS 基准，专门评估需要外部知识的视频目标分割。在 OK-VOS 及两个现有推理分割基准上显著超越最优方法。

- **Uncertainty Drives Social Bias Changes in Quantized Large Language Models** — [2602.06181](https://arxiv.org/abs/2602.06181) | [GitHub](https://github.com/stan-hua/PostTrainingBiasBenchmark)
  > 训练后量化降低 LLM 计算成本，但会以聚合指标难以捕获的方式改变社会偏见。本文在统一基准 PostTrainingBiasBench（13 个偏见数据集）上对 50 个量化模型进行首次大规模研究。发现「量化诱导的掩蔽偏见翻转」现象：量化后高达 21% 的回答在偏见与无偏间翻转，但聚合分数无变化。翻转由模型不确定性驱动，高不确定性回答翻转概率比低不确定性高 3-11 倍；4 位量化模型行为变化是 8 位模型的 4-6 倍，且偏见变化对不同人口群体产生非对称影响。


## 2026年2月10日

- **Weak-Driven Learning: How Weak Agents make Strong Agents Stronger** `[微调]` `[RL]` — [2602.08222](https://arxiv.org/abs/2602.08222) | [GitHub](https://github.com/chenzehao82/Weak-Driven-Learning)
  > 提出 WMSS（弱智能体能使强智能体更强），一种通过历史弱检查点（weak checkpoints）来引导持续优化的后训练范式。通过熵动态识别可恢复的学习缺口，并通过补偿学习加以强化，使强模型能够突破传统后训练的饱和瓶颈。方法无需昂贵的强教师模型，仅利用模型自身历史弱版本。在数学推理和代码生成任务上实验表明，该方法在零额外推理成本下实现了有效性能提升。

- **TermiGen: High-Fidelity Environment and Robust Trajectory Synthesis for Terminal Agents** `[微调]` — [2602.07274](https://arxiv.org/abs/2602.07274) | [GitHub](https://github.com/ucsb-mlsec/terminal-bench-env)
  > 提出 TermiGen，一个端到端管道，用于合成可验证的终端任务环境和具有鲁棒性的专家轨迹。首先通过多智能体迭代精炼循环生成合法任务和 Docker 容器；然后采用 Generator-Critic 协议在轨迹收集中主动注入错误，合成富含错误纠正循环的数据。基于此数据微调的 TermiGen-Qwen2.5-Coder-32B 在 TerminalBench 上取得 31.3% 通过率，超越已有开源模型及 o4-mini 等闭源模型，建立新的开源最优水平。

- **QuantaAlpha: An Evolutionary Framework for LLM-Driven Alpha Mining** — [2602.07085](https://arxiv.org/abs/2602.07085) | [GitHub](https://github.com/QuantaAlpha/QuantaAlpha)
  > 提出 QuantaAlpha，一个将每次端到端挖掘运行视为轨迹的进化型 Alpha 因子挖掘框架，通过轨迹级变异和交叉操作来改进因子。框架在因子生成时强制执行假设、因子表达式和可执行代码的语义一致性，并约束复杂度以减少过度拥挤。在 CSI 300 上的大量实验显示，使用 GPT-5.2 时 IC 达 0.1501，年化超额收益 27.75%，最大回撤 7.98%，且因子能有效迁移到 CSI 500 和 S&P 500。

- **Modality Gap-Driven Subspace Alignment Training Paradigm For Multimodal Large Language Models** `[VLM]` `[无需训练]` `[微调]` — [2602.07026](https://arxiv.org/abs/2602.07026) | [GitHub](https://github.com/Yu-xm/ReVision)
  > 针对多模态对比学习中持续存在的「模态鸿沟」问题，提出 Fixed-frame Modality Gap 理论，将模态鸿沟分解为稳定偏差和各向异性残差。在此基础上提出 ReAlign——一种无需训练的模态对齐策略，利用大规模未配对数据的统计信息，通过 Anchor、Trace、Centroid 对齐三步将文本表示映射到图像分布。进一步提出 ReVision 训练范式，在预训练阶段集成 ReAlign，使模型在无需大量图文配对数据的情况下完成高效扩展。

- **InternAgent-1.5: A Unified Agentic Framework for Long-Horizon Autonomous Scientific Discovery** `[MeM]` — [2602.08990](https://arxiv.org/abs/2602.08990) | [GitHub](https://github.com/InternScience/InternAgent)
  > 提出 InternAgent-1.5，一个用于端到端科学发现的统一系统，包含生成、验证、进化三个协调子系统，支持深度研究、解决方案优化和长视野记忆等能力。在 GAIA、HLE、GPQA、FrontierScience 等科学推理基准上取得领先性能。在算法发现任务中能自主设计机器学习方法，在实证发现任务中可执行完整计算或湿实验。该框架具备通用性和可扩展性，适用于广泛的自主科学发现场景。

- **LLaDA2.1: Speeding Up Text Diffusion via Token Editing** `[RL]` `[微调]` `[扩散模型]` — [2602.08676](https://arxiv.org/abs/2602.08676) | [GitHub](https://github.com/inclusionAI/LLaDA2.X)
  > 提出 LLaDA2.1，通过将 Token-to-Token（T2T）编辑融入传统 Mask-to-Token（M2T）方案，引入联合可配置阈值解码策略，分 Speedy Mode 和 Quality Mode。此外，首次为扩散语言模型（dLLMs）构建了大规模 RL 训练框架，使用专门的梯度估计技术提升推理精度和指令遵循能力。发布 LLaDA2.1-Mini（16B）和 LLaDA2.1-Flash（100B），在 33 项基准上表现优异，HumanEval+ 上达到 892 TPS 的推理速度。

- **Alleviating Sparse Rewards by Modeling Step-Wise and Long-Term Sampling Effects in Flow-Based GRPO** `[RL]` `[扩散模型]` — [2602.06422](https://arxiv.org/abs/2602.06422) | [GitHub](https://github.com/YunzeTong/TurningPoint-GRPO)
  > 提出 TurningPoint-GRPO（TP-GRPO），解决 Flow Matching 模型上应用 GRPO 时的步骤级奖励稀疏问题。核心创新：（1）用步骤级增量奖励替代基于结果的奖励，提供密集的逐步学习信号；（2）识别「转折点」——翻转局部奖励趋势且使后续奖励演化与整体轨迹趋势一致的步骤，并赋予聚合长期奖励以捕捉其延迟影响。转折点仅通过增量奖励的符号变化检测，无超参数。实验表明 TP-GRPO 更有效地利用奖励信号并持续提升生成质量。

- **Learning Query-Aware Budget-Tier Routing for Runtime Agent Memory** `[RL]` `[MeM]` `[长文本]` — [2602.06025](https://arxiv.org/abs/2602.06025) | [GitHub](https://github.com/ViktorAxelsen/BudgetMem)
  > 提出 BudgetMem，一个支持显式查询感知性能-成本控制的运行时智能体记忆框架。将记忆处理结构化为多个模块，每个模块提供低/中/高三个预算档位，并用轻量级路由器（RL 训练的紧凑神经策略）进行预算档路由。研究了实现（方法复杂度）、推理（行为）和容量（模型规模）三种档位实现策略。在 LoCoMo、LongMemEval 和 HotpotQA 上，BudgetMem 在高预算下超越强基线，并在紧约束下提供更优的精度-成本前沿。

- **Theory of Space: Can Foundation Models Construct Spatial Beliefs through Active Exploration?** `[VLM]` — [2602.07055](https://arxiv.org/abs/2602.07055) | [GitHub](https://github.com/mll-lab-nu/Theory-of-Space)
  > 定义「空间理论」能力：智能体在主动自导探索中获取信息，并从序列局部观测中构建、修订和利用空间信念。通过基准测试评估当前模型，发现三个瓶颈：主动-被动差距（主动探索时性能显著下降）、高度低效的探索策略、以及「信念惰性」（智能体无法用新证据更新过时先验，视觉模型尤为严重）。研究揭示当前基础模型在主动探索下难以维持连贯可修订的空间信念。

- **LatentChem: From Textual CoT to Latent Thinking in Chemical Reasoning** `[无需训练]` — [2602.07075](https://arxiv.org/abs/2602.07075) | [GitHub](https://github.com/xinwuye/LatentChem)
  > 提出 LatentChem，一个将化学计算从文本生成中解耦的潜在推理接口，使模型能在连续潜在空间中直接执行多步推理，仅在最终输出时生成语言。实验发现，模型在仅优化任务成功的情况下会自发将推理内化，逐渐放弃冗长的文本推导而转向隐式潜在计算。在多个化学推理基准上，LatentChem 对强 CoT 基线的非平局胜率达 59.88%，同时实现平均 10.84 倍推理加速。

- **Fundamental Reasoning Paradigms Induce Out-of-Domain Generalization in Language Models** `[微调]` — [2602.08658](https://arxiv.org/abs/2602.08658) | [GitHub](https://github.com/voalmciaf/FR-OOD)
  > 研究演绎、归纳、溯因三种基本推理范式如何促进 LLM 的域外泛化。从符号任务收集推理轨迹数据集，每个任务专注于三种范式之一，以抽象化具体世界知识。通过简单微调、增加模型深度、将稠密模型转为混合专家等多种方法将这些技能注入 LLM。在完全用自然语言表述且含真实世界知识的域外任务上评估，结果显示该方法在现实任务上带来显著的泛化增益（最高 14.60 分）。

- **RelayGen: Intra-Generation Model Switching for Efficient Reasoning** `[无需训练]` — [2602.06454](https://arxiv.org/abs/2602.06454) | [GitHub](https://github.com/jiwonsong-dev/RelayGen)
  > 提出 RelayGen，一个无需训练的段级运行时模型切换框架，利用长推理链中的难度变化。通过离线分析 token 概率边际的生成不确定性，识别模型特定切换线索（信号困难段向容易段的转变），动态将低难度段委托给小模型，将高难度推理保留在大模型上。无需额外训练或学习路由组件。结合推测解码，RelayGen 实现最高 2.2 倍端到端加速，精度损失小于 2%。

- **How2Everything: Mining the Web for How-To Procedures to Evaluate and Improve LLMs** `[RL]` `[微调]` — [2602.08808](https://arxiv.org/abs/2602.08808) | [GitHub](https://github.com/lilakk/how2everything)
  > 提出 How2Everything，一个评估和改进目标条件程序生成的可扩展框架。包含 How2Mine（从 98 万个网页挖掘 35.1 万个步骤化程序）、How2Bench（7K 样本评估集）、以及 How2Score（用 LLM 评判检测关键失败的评估协议）。将前沿模型蒸馏为 8B 开放模型，与人工标注者达到 80.5% 一致性。使用 How2Score 作为 RL 奖励，三个模型上 How2Bench 性能提升 10 分以上，且在标准基准上无系统性退步。

- **Data Science and Technology Towards AGI Part I: Tiered Data Management** `[微调]` — [2602.09003](https://arxiv.org/abs/2602.09003) | [GitHub](https://github.com/UltraData-OpenBMB/UltraData-Math)
  > 提出分层数据管理框架，支持 LLM 训练全生命周期中的异构学习目标和成本约束。引入 L0-L4 五层数据管理体系，从原始未整理资源到有组织的可验证知识。LLM 被充分用于数据管理过程（质量评分和内容编辑）以精炼各层数据，每层具有不同数据属性、管理策略和训练角色。实验表明，层次感知的数据利用显著提升训练效率和模型性能，并开源了分层数据集和处理工具。

- **CodeCircuit: Toward Inferring LLM-Generated Code Correctness via Attribution Graphs** — [2602.07080](https://arxiv.org/abs/2602.07080) | [GitHub](https://github.com/bruno686/CodeCircuit)
  > 探索能否仅从 LLM 内部计算结构评估生成代码的功能正确性，无需外部执行测试或辅助模型裁判。受机械可解释性启发，将代码验证视为机械诊断任务，将模型的算法轨迹映射为行级归因图。通过分解复杂残差流识别区分正确推理与逻辑失败的结构特征。在 Python、C++、Java 上的分析确认内在正确性信号跨语法具有鲁棒性，拓扑特征比表面启发式更可靠地预测正确性。

- **SoulX-Singer: Towards High-Quality Zero-Shot Singing Voice Synthesis** — [2602.07803](https://arxiv.org/abs/2602.07803) | [GitHub](https://github.com/Soul-AILab/SoulX-Singer)
  > 提出 SoulX-Singer，一个面向工业部署的高质量开源零样本歌唱语音合成系统。支持基于乐谱（MIDI）或旋律表示的可控歌唱生成，在超过 4.2 万小时人声数据上训练，覆盖普通话、英语和粤语。在多种音乐条件下跨语言达到最新最优合成质量。构建了 SoulX-Singer-Eval 评估集，具有严格的训练-测试隔离，支持零样本场景的系统评估。

- **MotionCrafter: Dense Geometry and Motion Reconstruction with a 4D VAE** — [2602.08961](https://arxiv.org/abs/2602.08961) | [GitHub](https://github.com/TencentARC/MotionCrafter)
  > 提出 MotionCrafter，一个基于视频扩散的框架，从单目视频中联合重建 4D 几何结构并估计密集运动。核心是密集 3D 点图和 3D 场景流的联合表示，以及用于有效学习该表示的新型 4D VAE。与强制 3D 值和潜变量与 RGB VAE 潜变量严格对齐的先前工作不同，提出了新的数据归一化和 VAE 训练策略，无需任何后优化即可在几何重建和密集场景流估计上分别取得 38.64% 和 25.0% 的性能提升。

- **Towards Bridging the Gap between Large-Scale Pretraining and Efficient Finetuning for Humanoid Control** `[RL]` `[微调]` — [2601.21363](https://arxiv.org/abs/2601.21363) | [GitHub](https://github.com/bigai-ai/LIFT-humanoid)
  > 提出 LIFT 框架，弥合仿人机器人控制中大规模预训练与高效微调之间的差距。使用大批量更新和高 UTD 比率的离策略 SAC 进行大规模预训练，实现零样本部署到真实机器人。微调阶段采用基于模型的 RL，在新环境中执行确定性策略同时将随机探索限制在物理感知世界模型中，降低随机探索风险。在仿人运动任务上验证了该框架的有效性，兼顾预训练的时钟效率和微调的样本效率。

- **WildReward: Learning Reward Models from In-the-Wild Human Interactions** `[RL]` `[微调]` — [2602.08829](https://arxiv.org/abs/2602.08829) | [GitHub](https://github.com/THU-KEG/WildReward)
  > 探索直接从真实用户与 LLM 的交互中构建奖励模型的可能性。采用 WildChat 作为交互来源，提出提取可靠人类反馈的管道，生成 18.6 万高质量实例，通过序数回归直接在用户反馈上训练 WildReward。大量实验表明 WildReward 相比传统奖励模型具有可比甚至更优的性能，标定和跨样本一致性更好。用户多样性越高，奖励模型越强。将 WildReward 用于在线 DPO 训练，跨任务取得显著改进。

- **Optimal Turkish Subword Strategies at Scale: Systematic Evaluation of Data, Vocabulary, Morphology Interplay** — [2602.06942](https://arxiv.org/abs/2602.06942) | [GitHub](https://github.com/turkish-nlp-suite/Turkish-subwords-research)
  > 首个对土耳其语子词分词进行系统全面研究的工作，联合调整词汇量和分词器训练语料大小，比较 WordPiece、形态级和字符基线等多个分词器家族，并在语义（NLI、STS、情感分析、NER）、句法（POS、依存分析）和形态敏感探针上进行评估。引入形态感知诊断工具包，包括边界级微/宏 F1、词素原子性等细粒度指标。结果揭示最优词汇量因推理密集型和知识密集型任务差异显著，为形态丰富语言建立了可复现的分词优化基础。

- **ECO: Energy-Constrained Optimization with Reinforcement Learning for Humanoid Walking** `[RL]` — [2602.06445](https://arxiv.org/abs/2602.06445) | [GitHub](https://github.com/bigai-ai/ECO-humanoid)
  > 提出 ECO（Energy-Constrained Optimization），一个将能量相关指标从奖励中分离出来、重新表述为显式不等式约束的约束 RL 框架。通过拉格朗日方法执行能耗和参考运动约束，实现稳定、对称且节能的仿人机器人行走。与 MPC、标准奖励塑形 RL 及四种最先进约束 RL 方法的对比实验（含仿真到仿真和仿真到真实迁移）表明，ECO 在保持鲁棒行走性能的同时显著降低了能耗。

- **Echoes as Anchors: Probabilistic Costs and Attention Refocusing in LLM Reasoning** `[微调]` `[无需训练]` — [2602.06600](https://arxiv.org/abs/2602.06600) | [GitHub](https://github.com/hhh2210/echoes-as-anchors)
  > 分析并利用 LLM 推理中重述问题的「提示回声」（EOP）现象作为前置计算塑形机制。形式化其概率代价，将回声移除建模为基于拒绝的条件化，定义 Echo Likelihood Gap ΔL 作为可计算代理指标。提出 Echo-Distilled SFT（ED-SFT）通过监督微调注入「先回声再推理」模式，以及 Echoic Prompting（EP）在推理中重新锚定模型。注意力分析表明 EOP 在中间层增加了答案到答案前缀的注意力。在 GSM8K、MathQA、AIME24、MATH-500 上取得一致提升。

- **CauScale: Neural Causal Discovery at Scale** — [2602.08629](https://arxiv.org/abs/2602.08629) | [GitHub](https://github.com/OpenCausaLab/CauScale)
  > 提出 CauScale，一个将因果发现推理扩展到 1000 节点图的神经架构。通过压缩数据嵌入的缩减单元提升时间效率，通过绑定注意力权重（避免维护轴特定注意力图）提升空间效率。采用双流设计：数据流从高维观测提取关系证据，图流整合统计图先验。在训练时成功扩展到 500 节点图（先前方法因空间限制失败），在分布内数据上取得 99.6% mAP，比先前方法快 4-13000 倍。

- **Cost-Efficient RAG for Entity Matching with LLMs: A Blocking-based Exploration** `[无需训练]` `[长文本]` — [2602.05708](https://arxiv.org/abs/2602.05708) | [GitHub](https://github.com/machuangtao/CE-RAG4EM)
  > 提出 CE-RAG4EM，一个通过基于阻塞的批量检索和生成来降低大规模实体匹配计算开销的高效 RAG 架构。提出用于分析和评估实体匹配 RAG 系统的统一框架，聚焦于阻塞感知优化和检索粒度。大量实验表明 CE-RAG4EM 能在与强基线相当甚至更优的匹配质量下显著降低端到端运行时间，并揭示关键配置参数在性能与开销之间的内在权衡，为高效可扩展的 RAG 系统设计提供实践指导。


## 2026年2月11日

- **Chain of Mindset: Reasoning with Adaptive Cognitive Modes** `[无需训练]` `[VLM]` — [2602.10063](https://arxiv.org/abs/2602.10063) | [GitHub](https://github.com/QuantaAlpha/chain-of-mindset)
  > 提出 Chain of Mindset（CoM），一个无需训练的智能体框架，实现步骤级别的自适应思维编排。CoM 将推理分解为四种异质思维模式：空间、收敛、发散和算法。Meta-Agent 根据推理状态动态选择最优思维，双向 Context Gate 过滤模块间信息流以保持效率。在数学、代码生成、科学问答、空间推理等六个基准上，使用 Qwen3-VL-32B-Instruct 和 Gemini-2.0-Flash 分别超越最强基线 4.96% 和 4.72%，同时平衡推理效率。

- **SkillRL: Evolving Agents via Recursive Skill-Augmented Reinforcement Learning** `[RL]` `[MeM]` — [2602.08234](https://arxiv.org/abs/2602.08234) | [GitHub](https://github.com/aiming-lab/SkillRL)
  > 提出 SkillRL，通过自动技能发现和递归演化桥接原始经验与策略改进。引入基于经验的蒸馏机制构建层级技能库 SkillBank，自适应检索策略支持通用和任务特定启发式，递归演化机制使技能库与智能体策略在强化学习过程中协同演化。显著减少 token 占用同时提升推理效能。在 ALFWorld、WebShop 及七项搜索增强任务上超越基线 15.3%，一个 7B 模型实现对 GPT-4o 的超越。

- **Large-Scale Terminal Agentic Trajectory Generation from Dockerized Environments** `[微调]` — [2602.01244](https://arxiv.org/abs/2602.01244) | [GitHub](https://github.com/Wusiwei0410/TerminalTraj)
  > 提出 TerminalTraj，一个可扩展流水线，解决终端智能体训练数据构建中的可执行性和可验证性挑战。该流水线过滤高质量代码库以构建 Docker 化执行环境，生成 Docker 对齐的任务实例，并合成具有可执行验证代码的智能体轨迹。使用 TerminalTraj 构建了 3.2 万 Docker 镜像，生成跨八个领域的 50,733 条验证轨迹。基于 Qwen2.5-Coder 的模型在 TerminalBench 上提升高达 20%，TerminalTraj-32B 达到 100B 参数以下最强性能。

- **Agent Banana: High-Fidelity Image Editing with Agentic Thinking and Tooling** `[MeM]` — [2602.09084](https://arxiv.org/abs/2602.09084) | [GitHub](https://github.com/taco-group/agent-banana)
  > 提出 Agent Banana，一个用于高保真、对象感知图像编辑的层级智能体规划-执行框架，解决专业工作流中过度编辑、单轮限制和超高清分辨率评测三大挑战。引入两项核心机制：Context Folding（将长交互历史压缩为结构化记忆以实现稳定长程控制）和 Image Layer Decomposition（执行局部层级编辑以保留非目标区域并支持原生分辨率输出）。构建 HDD-Bench 高清对话评测集，含 4K 分辨率图像。Agent Banana 在多轮一致性和背景保真度上达到最优（IC 0.871，SSIM-OM 0.84）。

- **Secure Code Generation via Online Reinforcement Learning with Vulnerability Reward Model** `[RL]` `[微调]` — [2602.07422](https://arxiv.org/abs/2602.07422) | [GitHub](https://github.com/AndrewWTY/SecCoderX)
  > 提出 SecCoderX，一个在线强化学习框架，用于保留功能性的安全代码生成。通过重新利用漏洞检测资源两种方式：（1）合成多样化的漏洞诱发编码任务用于在线 RL 推出，（2）训练基于推理的漏洞奖励模型提供可扩展安全监督。两者统一到在线 RL 循环中对齐代码 LLM。实验表明 SecCoderX 达到最优性能，Effective Safety Rate（ESR）相比未对齐模型提升约 10%，而先前方法常导致 ESR 下降 14-54%。

- **DLLM-Searcher: Adapting Diffusion Large Language Model for Search Agents** `[微调]` `[扩散模型]` — [2602.07035](https://arxiv.org/abs/2602.07035) | [GitHub](https://github.com/bubble65/DLLM-Searcher)
  > 提出 DLLM-Searcher，将扩散大语言模型（dLLM）适配为高效搜索智能体。核心贡献包括：并行推理与行动（P-ReAct），利用扩散模型的非自回归生成特性实现并行推理和工具执行，显著降低推理延迟；以及两阶段智能体后训练流水线（Agentic SFT + Agentic VRPO），改善推理结构、工具调用和搜索可靠性。在多跳检索任务上与强自回归搜索智能体相当，端到端推理速度提升约 15%，验证了 dLLM 作为实用搜索智能体的可行性。


## 2026年2月12日

- **GENIUS: Generative Fluid Intelligence Evaluation Suite** `[VLM]` `[无需训练]` — [2602.11144](https://arxiv.org/abs/2602.11144) | [GitHub](https://github.com/arctanxarc/GENIUS)
  > 现有多模态生成模型基准主要评估「晶体智能」（依赖已学习的模式和知识），而忽视了「流体生成智能」（GFI）——即在新情境下进行模式归纳、约束推理和动态适应的能力。本文提出 GENIUS 评估套件，涵盖三类任务：隐式模式归纳、临时约束执行和情境知识适应，采用混合度量（规则符合度、视觉约束符合度、美学质量）和 LMM-as-a-Judge 框架进行评测。实验表明，即便是最先进的专有模型（如 Nano Banana Pro）整体得分也仅约 57 分，远未达到及格线；模型普遍表现出「认知惯性」，无法抑制预训练先验以适应新情境；且「视觉美观」与「逻辑合规」之间存在严重鸿沟，指出当前 UMM 架构在注意力分布和上下文传播上的结构性缺陷。

- **How Do Decoder-Only LLMs Perceive Users? Rethinking Attention Masking for User Representation Learning** `[微调]` — [2602.10622](https://arxiv.org/abs/2602.10622) | [GitHub](https://github.com/JhCircle/Deepfind-GGSM)
  > 解码器架构的大语言模型在用户行为建模中的注意力掩码设计尚未得到系统研究。本文在统一对比学习框架下，基于支付宝大规模真实用户行为数据，系统比较了因果注意力、混合注意力和双向注意力掩码对用户表示质量的影响。为改善向双向注意力过渡时的训练动态，提出「渐进式掩码转换」策略，并通过门控自注意力稀疏化（GGSM）优化 KV Cache 效率。实验表明，所提方法在工业级用户理解任务上显著优于因果掩码基线，验证了注意力掩码设计对 LLM 用户表示学习的根本重要性。

- **G-LNS: Generative Large Neighborhood Search for LLM-Based Automatic Heuristic Design** `[无需训练]` — [2602.08253](https://arxiv.org/abs/2602.08253) | [GitHub](https://github.com/ZBoyn/G-LNS)
  > 现有基于 LLM 的自动启发式设计（AHD）方法通常局限于优先规则或参数化局部搜索的固定形式，难以突破深层局部最优。本文提出 G-LNS，一种生成式进化框架，利用 LLM 协同进化「销毁算子」和「修复算子」对，通过协同评估矩阵（Synergy Matrix）显式建模两类算子的交互关系，并维护双种群结构实现自适应选择与联合交叉。在 TSP 和 CVRP 等组合优化挑战上，G-LNS 显著超越先前的 LLM-AHD 方法及经典求解器，且在跨分布实例上展现出强泛化能力。

- **DataChef: Cooking Up Optimal Data Recipes for LLM Adaptation via Reinforcement Learning** `[RL]` `[微调]` — [2602.11089](https://arxiv.org/abs/2602.11089) | [GitHub](https://github.com/yichengchen24/DataChef)
  > 大语言模型的适配性能在很大程度上取决于数据配方（Data Recipe）的质量，但现有设计方式高度依赖人工经验。本文提出 DataChef，一个用于自动生成最优数据配方的 LLM 系统，输入目标任务和原始数据源，输出包含可执行处理流水线和训练数据集的完整方案。DataChef 通过强化学习训练，将下游任务性能作为奖励信号，迭代优化数据规划（Planner）和代码生成（Coder）模块。实验表明，DataChef 在多个下游 LLM 适配任务上优于人工设计的数据配方，且模型权重和在线演示已公开发布。

- **ROCKET: Rapid Optimization via Calibration-guided Knapsack Enhanced Truncation for Efficient Model Compression** `[无需训练]` — [2602.11008](https://arxiv.org/abs/2602.11008) | [GitHub](https://github.com/mts-ai/ROCKET)
  > 本文提出 ROCKET，一种无需训练的模型压缩方法，在分解、结构化稀疏化和动态压缩基线上达到最新最优水平。ROCKET 的核心创新有二：（1）将逐层压缩分配形式化为多选背包问题（Multi-Choice Knapsack），在全局压缩预算约束下最小化总重建误差；（2）引入基于校准的快速敏感度评估，避免逐层 SVD 搜索开销。在主流语言模型上，ROCKET 以更低的精度损失实现与当前最佳方法相当甚至更好的压缩率，且无需任何微调。

- **Online Causal Kalman Filtering for Stable and Effective Policy Optimization** `[RL]` — [2602.10609](https://arxiv.org/abs/2602.10609) | [GitHub](https://github.com/shuohe1995/verl-kpo)
  > LLM 强化学习中基于重要性采样（IS）的策略优化因 token 级 IS 比例高方差而面临训练不稳定问题。现有方法要么使用序列级固定比例，要么独立调整每个 token，均忽略了序列内跨 token 的时序离策略偏差。本文提出 KPO（Kalman Policy Optimization），利用一维因果卡尔曼滤波器平滑 token 级对数比率，获得更稳定的重要性权重估计。KPO 作为即插即用模块集成到 verl 框架（PPO/GRPO 流水线），在数学推理等 RLHF 工作负载上实现更稳定、更高效的策略优化。

- **LoopFormer: Elastic-Depth Looped Transformers for Latent Reasoning via Shortcut Modulation** `[无需训练]` — [2602.11451](https://arxiv.org/abs/2602.11451) | [GitHub](https://github.com/armenjeddi/loopformer)
  > 循环 Transformer 在语言推理任务上表现出色，但现有方法在训练和推理阶段固定循环次数，限制了计算深度的灵活性。本文提出 LoopFormer，通过弹性深度循环架构与快捷调制（Shortcut Modulation）目标，使模型在可变长度轨迹上训练，支持时间步长和步长大小条件化，从而实现无需重新训练的预算条件式语言建模与潜在推理。LoopFormer 基于 NanoGPT 实现，在多个语言推理任务上以更少参数达到与固定深度模型相当的性能，并支持测试时动态调整计算量。

- **Data Repetition Beats Data Scaling in Long-CoT Supervised Fine-Tuning** `[微调]` — [2602.11149](https://arxiv.org/abs/2602.11149) | [GitHub](https://github.com/dkopi/data-repetition)
  > 在固定更新预算下，长链思维（Long-CoT）监督微调中数据重复（即在小数据集上多轮训练）优于单轮大数据集训练——这一发现反直觉地挑战了「更多独特样本带来更好泛化」的传统认知。本文在 AIME'24/25 和 GPQA 等推理基准上验证：Olmo3-7B 在 128 轮训练少量数据的条件下，优于单轮训练 128 倍更多数据的设置。作者还发布了 45 个 checkpoint 及全套训练/评估脚本，为长推理链 SFT 的数据效率研究提供了系统性基础设施。

- **The Pensieve Paradigm: Stateful Language Models Mastering Their Own Context** `[RL]` `[长文本]` `[MeM]` — [2602.12108](https://arxiv.org/abs/2602.12108) | [GitHub](https://github.com/xyliu-cs/StateLM)
  > 现有语言模型缺乏对自身上下文的主动管理能力，被动接受人工工程化的上下文输入。本文提出 StateLM，一类新型基础模型，具备内生的有状态推理能力，可自主控制上下文：构建索引、迭代检索、记录笔记、剪枝冗余信息。StateLM 在长文本问答（如 HELMET、LongBench）和深度研究任务上超越现有长上下文方法，且无需外部工具编排。其 RL 训练基于 verl v0.6.0，模型（StateLM-8B）和完整代码已开源。

- **Latent Thoughts Tuning: Bridging Context and Reasoning with Fused Information in Latent Tokens** `[微调]` — [2602.10229](https://arxiv.org/abs/2602.10229) | [GitHub](https://github.com/NeosKnight233/Latent-Thoughts-Tuning)
  > 显式链式推理（CoT）将中间步骤局限于离散词汇空间，而现有连续潜在推理方案常受特征坍缩之苦。本文提出 LT-Tuning，一种无需外部辅助模型的后训练框架，通过「置信度驱动动态切换」自适应决定何时插入潜在 <thinking> token，并通过「上下文预测融合」将上下文隐状态与词表嵌入空间的预测语义融合，缓解特征坍缩。三阶段课程学习从显式 CoT 渐进过渡到潜在推理。在 GSM8K-NL、ASDiv、MultiArith、SVAMP 等数学推理基准上，LT-Tuning 优于现有潜在推理方法。

- **Free(): Learning to Forget in Malloc-Only Reasoning Models** `[微调]` `[长文本]` — [2602.08030](https://arxiv.org/abs/2602.08030) | [GitHub](https://github.com/TemporaryLoRA/FreeLM)
  > 推理模型通过扩展测试时计算提升问题求解能力，但过多思考 token 反而会导致性能下降。本文将其归因于标准 LLM「只申请不释放」（malloc-only）的架构缺陷，提出 Free()LM：通过即插即用的 Free-Module（LoRA 适配器）引入内生自遗忘能力，在推理和清理模式间迭代切换，动态识别并剪除无用上下文块。在 8B 至 685B 多个模型规模上，Free()LM 平均提升 3.3%；在 Qwen3-235B 完全崩溃（0% 准确率）的长 horizon 任务上，Free()LM 将性能恢复至约 50%，并在 IMOanswerBench 上创造新 SOTA。

- **AgenticPay: A Multi-Agent LLM Negotiation System for Buyer-Seller Transactions** `[无需训练]` — [2602.06008](https://arxiv.org/abs/2602.06008) | [GitHub](https://github.com/SafeRL-Lab/AgenticPay)
  > 现有基准缺乏评估多智能体语言经济交互的规范化设置。本文提出 AgenticPay，一个基于 LLM 的多智能体买卖双方谈判仿真框架与基准，建模买方和卖方持有私有约束和商品估值并用自然语言进行多轮谈判的市场场景。框架支持单品/多品谈判、并行/顺序谈判模式及用户画像系统，采用类 Gym 接口设计，兼容 OpenAI/vLLM/SGLang 多种 LLM 后端。实验揭示了主流 LLM 在复杂经济谈判中的策略局限性。

- **When Actions Go Off-Task: Detecting and Correcting Misaligned Actions in Computer-Use Agents** `[无需训练]` — [2602.08995](https://arxiv.org/abs/2602.08995) | [GitHub](https://github.com/OSU-NLP-Group/Misaligned-Action-Detection)
  > 计算机使用智能体（CUA）频繁产生偏离用户原始意图的「失准动作」，可能来自外部攻击（如间接提示注入）或内部推理错误，严重影响安全性和可靠性。本文首次系统定义并研究 CUA 的失准动作检测问题，构建了 MisActBench 基准数据集，并提出 DeAction 检测框架：通过「叙事摘要 + 系统分析 + 快速检查」三级流水线识别失准动作并给出纠错建议。实验表明，DeAction 在 MisActBench 上大幅超越单纯依赖 LLM 判断的基线方法。

- **Large Language Lobotomy: Jailbreaking Mixture-of-Experts via Expert Silencing** `[无需训练]` — [2602.08741](https://arxiv.org/abs/2602.08741) | [GitHub](https://github.com/jonatelintelo/LargeLanguageLobotomy)
  > 混合专家（MoE）架构的大语言模型通过路由结构引入了新的安全攻击面。本文发现 MoE LLM 中的安全关键行为（如拒绝有害请求）集中于少数专家，而非均匀分布。基于此，本文提出 Large Language Lobotomy（LLL）：通过识别并静默负责安全行为的专家组合，绕过模型的安全拒绝机制。实验在 Mixtral 和其他 MoE 模型上验证了该攻击的有效性，揭示了现有 MoE 安全对齐机制的根本脆弱性。

- **FedPS: Federated data Preprocessing via aggregated Statistics** `[无需训练]` — [2602.10870](https://arxiv.org/abs/2602.10870) | [GitHub](https://github.com/xuefeng-xu/fedps)
  > 联邦学习中，数据预处理（缺失值填补、格式统一、特征缩放）对模型性能至关重要，但在隐私约束下无法集中原始数据。本文提出 FedPS，一个用于联邦数据预处理的统一框架，通过聚合统计量（而非原始数据）实现隐私保护的分布式预处理。FedPS 兼容水平和垂直联邦场景，支持离散化、编码、缩放等多类预处理算子，提供类 sklearn 的 API 接口，在模拟通信场景下验证了与集中式预处理相当的效果且通信开销可接受。

- **Graph-Enhanced Deep Reinforcement Learning for Multi-Objective Unrelated Parallel Machine Scheduling** `[RL]` — [2602.08052](https://arxiv.org/abs/2602.08052) | [GitHub](https://github.com/bulentsoykan/GNN-DRL4UPMSP)
  > 异构并行机器调度问题（UPMSP）在同时最小化加权总延迟（TWT）和总换机时间（TST）时面临显著挑战。本文提出结合近端策略优化（PPO）与异构图神经网络（GNN）的深度强化学习框架：GNN 将作业、机器和换机类型构建为异构图，捕获复杂约束关系；PPO 通过动作掩码保证可行调度。实验表明，该框架在真实约束场景（释放日期、机器适用性、序列相关换机时间）下显著优于传统启发式和元启发式方法，推理速度也满足动态环境需求。

- **From Features to Actions: Explainability in Traditional and Agentic AI Systems** `[无需训练]` — [2602.06841](https://arxiv.org/abs/2602.06841) | [GitHub](https://github.com/VectorInstitute/unified-xai-evaluation-framework)
  > 传统可解释 AI（XAI）聚焦于单次预测的特征归因，而智能体 AI 系统的行为展开于多步轨迹之上。本文在统一框架下系统比较静态预测与智能体系统的可解释性需求，实验横跨传统 ML 文本分类（SHAP、LIME、显著性方法）和基于 LLM 的工具调用智能体（TAU-bench、AssistantBench）两类范式。研究表明，针对静态模型的归因方法无法可靠诊断智能体故障，提出面向智能体的轨迹级诊断方案（基于执行日志和行为评估 Rubric），并发布可复现的端到端实验流水线。

- **StealthRL: Reinforcement Learning Paraphrase Attacks for Multi-Detector Evasion of AI-Text Detectors** `[RL]` `[微调]` — [2602.08934](https://arxiv.org/abs/2602.08934) | [GitHub](https://github.com/suraj-ranganath/StealthRL)
  > AI 文本检测器面临对抗性改写攻击的鲁棒性挑战。本文提出 StealthRL，一个基于强化学习的框架，训练改写策略以在保持语义忠实度的同时逃避多检测器集成的检测。StealthRL 使用 GRPO（带 LoRA 适配器）在 Qwen3-4B 上微调改写模型，奖励函数综合考量检测逃避率、语义相似度和流畅性。在 MAGE 基准上，StealthRL 在严格低误报操作点下显著降低检测率，同时保持高语义相似度，超越简单改写和检测器引导基线，为 AI 文本检测系统的红队测试提供了系统性工具。

## 2026年2月13日

- **Composition-RL: Compose Your Verifiable Prompts for Reinforcement Learning of Large Language Models** `[RL]` — [2602.12036](https://arxiv.org/abs/2602.12036) | [GitHub](https://github.com/XinXU-USTC/Composition-RL)
  > 大规模可验证提示是RLVR成功的基础，但现有训练集中包含大量无信息样本且难以扩展。已有工作聚焦于优先使用pass rate为0的困难问题，而本文关注pass rate为1的简单问题在训练中逐渐增多的问题。提出Composition-RL：自动将多个问题组合成新的可验证复合问题，用于RL训练。在4B到30B模型上实验表明，Composition-RL持续提升推理能力，课程式变体通过逐步增加组合深度可进一步增益。此外该方法还支持跨领域RL，通过组合不同领域的提示实现更有效的迁移。

- **DeepGen 1.0: A Lightweight Unified Multimodal Model for Advancing Image Generation and Editing** `[VLM]` `[RL]` `[微调]` — [2602.12205](https://arxiv.org/abs/2602.12205) | [GitHub](https://github.com/DeepGenTeam/DeepGen)
  > 当前统一多模态图像生成与编辑模型通常依赖超过10B的大规模参数。本文提出DeepGen 1.0，一个轻量级5B统一模型，性能与更大模型相当甚至超越。核心创新是层叠通道桥接（SCB）深度对齐框架，从多个VLM层提取层次化特征并通过可学习「think token」融合，为生成骨干提供结构化推理引导。训练策略包括三个阶段：对齐预训练、联合监督微调、使用MR-GRPO强化学习。仅在约5000万样本上训练，DeepGen 1.0在多项基准上达到领先性能，在WISE上超越80B HunyuanImage达28%，开源训练代码、权重与数据集。

- **LawThinker: A Deep Research Legal Agent in Dynamic Environments** `[无需训练]` — [2602.12056](https://arxiv.org/abs/2602.12056) | [GitHub](https://github.com/yxy-919/LawThinker-agent)
  > 法律推理不仅要求结论正确，还要求程序合规。现有方法缺乏验证中间推理步骤的机制，导致如不适用法条引用等错误无声传播。本文提出LawThinker，一个采用「探索-验证-记忆」策略的自主法律研究智能体，核心在于将验证作为每次知识探索之后的原子操作。DeepVerifier模块从知识准确性、事实-法律相关性、程序合规性三个维度审查每次检索结果，并通过记忆模块支持长链任务中的跨轮知识复用。在动态基准J1-EVAL上，LawThinker相比直接推理提升24%，相比工作流方法提升11%，在过程导向指标上表现尤为突出。

- **Stroke of Surprise: Progressive Semantic Illusions in Vector Sketching** `[无需训练]` — [2602.12280](https://arxiv.org/abs/2602.12280) | [GitHub](https://github.com/stroke-of-surprise/Stroke-Of-Surprise)
  > 视觉错觉传统上依赖空间操纵，本文引入渐进式语义错觉任务：一幅矢量草图通过依次添加笔触发生戏剧性语义变换。提出Stroke of Surprise生成框架，优化矢量笔触使其在不同绘制阶段满足不同语义解释。核心挑战是「双约束」：前缀笔触须构成连贯对象（如鸭子），同时作为添加增量笔触后第二概念（如绵羊）的结构基础。提出序列感知联合优化框架，驱动机制为双分支Score Distillation Sampling，动态调整前缀笔触探索两者共同结构子空间。引入Overlay Loss强制空间互补性，实验表明方法在可识别性和错觉强度上显著超越基线。

- **LIE: Think Longer to Explore Deeper: Learn to Explore In-Context via Length-Incentivized Reinforcement Learning** `[RL]` `[长文本]` — [2602.11748](https://arxiv.org/abs/2602.11748) | [GitHub](https://github.com/LINs-lab/LIE)
  > 有效的测试时扩展需要模型具备上下文内探索能力——在单一连续上下文中生成、验证和精炼多个推理假设。基于状态覆盖理论，本文识别出关键瓶颈：更广的状态覆盖需要更长的推理轨迹，但自回归生成中采样此类序列的概率指数衰减（称为「浅层探索陷阱」）。提出Length-Incentivized Exploration（LIE），通过基于长度的奖励加冗余惩罚显式鼓励模型深入探索，从而两步最大化状态覆盖。在Qwen3、Llama等模型上实验表明，LIE在域内任务平均提升4.4%，域外基准提升2.7%。

- **dVoting: Fast Voting for dLLMs** `[无需训练]` `[扩散模型]` — [2602.12153](https://arxiv.org/abs/2602.12153) | [GitHub](https://github.com/fscdc/dVoting)
  > 扩散大语言模型（dLLMs）是超越自回归建模的新范式，天然支持灵活的解码过程，具有并行测试时扩展的巨大潜力。本文提出dVoting，一种无需训练即可提升推理能力的快速投票技术，额外计算开销可接受。dVoting观察到：对同一提示的多次采样中，大多数token预测高度一致，而性能由少量跨样本变化的token决定。利用dLLMs任意位置生成能力，dVoting通过采样、一致性分析识别不确定token、重新投票生成、迭代收敛来精炼输出。实验表明在GSM8K提升6.22%-7.66%，MATH500提升4.40%-7.20%，ARC-C提升3.16%-14.84%。

- **DeepSight: An All-in-One LM Safety Toolkit** — [2602.12092](https://arxiv.org/abs/2602.12092) | [GitHub](https://github.com/AI45Lab/DeepSafe)
  > 大模型安全工作流中，评估、诊断和对齐通常由独立工具处理，安全评估只能定位外部行为风险而无法找到内部根因。本文提出开源项目DeepSight，实践「安全评估-诊断一体化」新范式。DeepSight低成本、可复现、高效且高度可扩展，包含评估工具DeepSafe和诊断工具DeepScan。通过统一任务和数据协议，将两阶段串联，将安全评估从黑盒转变为白盒洞察。DeepSight是首个支持前沿AI风险评估和联合安全评估与诊断的开源工具集。

- **Unveiling Implicit Advantage Symmetry: Why GRPO Struggles with Exploration and Difficulty Adaptation** `[RL]` — [2602.05548](https://arxiv.org/abs/2602.05548) | [GitHub](https://github.com/HKU-HealthAI/A-GRAE)
  > RLVR特别是GRPO已成为激发LLM推理的标准方法，但其在探索和难度适应方面的效率仍是开放挑战。本文指出这些瓶颈源于GRAE内隐含的优势对称性，导致两个关键限制：(i)群体级别，正确与错误轨迹的权重严格对称，阻碍新颖正确解的探索；(ii)样本级别，算法隐式偏向中等难度样本。提出Asymmetric GRAE（A-GRAE），动态调节探索激励和样本难度关注，通过不对称抑制正确轨迹优势来鼓励探索，并采用课程式由易到难的转换。七个基准上的实验证明A-GRAE持续提升GRPO及其变体在LLM和MLLM上的表现。

- **Dreaming in Code for Curriculum Learning in Open-Ended Worlds** `[RL]` — [2602.08194](https://arxiv.org/abs/2602.08194) | [GitHub](https://github.com/konstantinosmitsides/dreaming-in-code)
  > 开放式学习中，大组合空间使智能体难以发现持续可学习的经验序列。本文提出Dreaming in Code（DiCode），利用基础模型合成可执行环境代码来支撑学习向更高能力进阶。「做梦」表现为在代码层面对世界进行物化变体。在Craftax开放式基准上实例化DiCode，实验表明智能体能习得长时域技能，平均回报比最强基线提升16%，在先前方法完全失败的后期战斗任务上首次取得非零成功率。结果表明代码级环境设计为课程控制提供了实用机制。

- **SPES: Pretraining A Large Language Model using Distributed GPUs: A Memory-Efficient Decentralized Paradigm** — [2602.11543](https://arxiv.org/abs/2602.11543) | [GitHub](https://github.com/zjr2000/SPES)
  > LLM预训练通常需要集中式集群和数千块高显存GPU。现有去中心化训练方法虽减少了通信开销，但仍需在每个节点上训练完整模型。本文提出SPES（稀疏专家同步），一种用于预训练MoE LLM的内存高效去中心化框架，每个节点仅训练专家子集，显著降低显存占用，并通过定期同步消除全参数传输。引入专家合并热身策略加速收敛。实验表明使用16块48GB GPU通过互联网连接训练2B参数MoE LLM，性能与集中训练相当。进一步验证了7B从头训练和9B从稠密checkpoint升级的可扩展性。

- **Sci-CoE: Co-evolving Scientific Reasoning LLMs via Geometric Consensus with Sparse Supervision** `[RL]` `[微调]` — [2602.12164](https://arxiv.org/abs/2602.12164) | [GitHub](https://github.com/InternScience/Sci-CoE)
  > LLM在科学推理任务上因不可靠的解题评估和有限的验证策略多样性而仍较脆弱。本文提出Sci-CoE，一个两阶段科学协同进化框架，使模型同时作为求解器和验证器进行自我进化，从稀疏监督过渡到无监督学习。第一阶段使用少量标注数据建立基础正确性判断锚点；第二阶段引入几何奖励机制，联合考虑共识性、可靠性和多样性，驱动在未标注数据上的大规模自迭代。在多个通用科学基准上的实验表明Sci-CoE增强了复杂推理能力并表现出强扩展性。

- **P-GenRM: Personalized Generative Reward Model with Test-time User-based Scaling** `[RL]` `[微调]` — [2602.12116](https://arxiv.org/abs/2602.12116) | [GitHub](https://github.com/Tongyi-ConvAI/Qwen-Character)
  > 个性化LLM对齐旨在通过强化学习将回复适应个人用户偏好。现有个性化奖励模型存在两个持续限制：将多样偏好过度简化为少量固定评估原则，以及在新用户少量反馈下泛化困难。本文提出P-GenRM，首个具有测试时用户级缩放的个性化生成奖励模型。P-GenRM将偏好信号转化为结构化评估链，推导自适应角色和评分标准，并将用户聚类为用户原型，引入双粒度缩放机制。实验表明P-GenRM在个性化奖励模型基准上达到最优，平均提升2.31%，测试时用户级缩放额外提供3%增益。被ICLR 2026接收为Oral。

- **MuRGAt: Multimodal Fact-Level Attribution for Verifiable Reasoning** `[VLM]` — [2602.11509](https://arxiv.org/abs/2602.11509) | [GitHub](https://github.com/meetdavidwan/murgat)
  > 现有多模态接地基准聚焦于简化的观察型场景或有限模态，无法评估复杂多模态推理中的归因能力。本文引入MuRGAt（带接地归因的多模态推理），一个评估需要超越直接观察进行推理的事实级多模态归因基准。给定跨视频、音频等模态的输入，MuRGAt要求模型生成带明确推理和精确引用的答案，每个引用须指定模态和时间段。引入与人类判断高度相关的自动评估框架。基准测试揭示即使强大的MLLM也会在推理正确的情况下频繁幻构引用，且更深推理或强制结构化接地往往降低准确性，暴露了内部推理与可验证归因之间的显著差距。

- **MetaphorStar: Image Metaphor Understanding and Reasoning with End-to-End Visual Reinforcement Learning** `[RL]` `[VLM]` — [2602.10575](https://arxiv.org/abs/2602.10575) | [GitHub](https://github.com/MING-ZCH/MetaphorStar)
  > 图像隐喻理解对现有AI系统仍是关键挑战，需要复杂多跳推理、文化背景和心智理论能力。本文提出MetaphorStar，首个针对图像含义任务的端到端视觉强化学习框架，包含三个核心组件：细粒度数据集TFQ-Data、视觉RL方法TFQ-GRPO和结构化基准TFQ-Bench。使用TFQ-GRPO在TFQ-Data上训练的MetaphorStar系列模型，在图像含义基准上平均提升82.6%。MetaphorStar-32B在多项指标上达到最优，在真假题上显著超越顶级闭源模型Gemini-3.0-pro。实验还揭示图像含义任务的学习提升了通用视觉推理能力。

- **Detecting RLVR Training Data via Structural Convergence of Reasoning** `[RL]` — [2602.11792](https://arxiv.org/abs/2602.11792) | [GitHub](https://github.com/StevenZHB/Detect_RLVR_Data)
  > RLVR是训练现代推理模型的核心方法，但未公开的训练数据引发了基准污染担忧。与预训练不同，RLVR基于自生成轨迹的奖励反馈进行微调，使基于似然的传统检测方法失效。本文发现RLVR诱导了独特的行为特征：训练时遇到的提示产生更僵化和相似的输出，而未见提示保留更大多样性。提出Min-kNN Distance，一种简单黑盒检测器，通过对给定提示采样多个补全并计算k个最小近邻编辑距离的平均值来量化这种收敛性。该方法无需访问参考模型或token概率，实验表明其可靠区分RL训练样本与未见样本，超越现有基线。

- **ScalSelect: Scalable Training-Free Multimodal Data Selection for Efficient Visual Instruction Tuning** `[无需训练]` `[VLM]` — [2602.11636](https://arxiv.org/abs/2602.11636) | [GitHub](https://github.com/ChangtiWu/ScalSelect)
  > 大规模视觉指令微调（VIT）是提升视觉语言模型性能的关键范式，但大规模数据训练计算开销大。现有数据选择方法要么需要昂贵训练或梯度计算，要么依赖代理模型且扩展性有限。本文提出ScalSelect，一种具有线性时间复杂度的可扩展无需训练多模态数据选择方法，无需外部模型或辅助数据集。ScalSelect通过提取目标VLM中指令token最关注的视觉特征构建样本表示，识别最能近似全数据集表示主子空间的样本。实验表明ScalSelect仅用16%的数据可实现全数据训练97.5%以上的性能，部分设置下甚至超越全数据训练。

- **Neural Additive Experts: Context-Gated Experts for Controllable Model Additivity** — [2602.10585](https://arxiv.org/abs/2602.10585) | [GitHub](https://github.com/Teddy-XiongGZ/NAE)
  > 可解释性与准确性之间的权衡是机器学习的核心挑战。标准广义加性模型（GAM）提供清晰的特征归因，但严格的加性性质限制了预测性能，而引入特征交互虽提升准确性却可能掩盖个体特征贡献。本文提出神经加性专家（NAE），一种无缝平衡可解释性与准确性的新框架。NAE采用混合专家框架，为每个特征学习多个专用网络，通过动态门控机制整合跨特征信息，从而放宽严格加性约束。提出有针对性的正则化技术降低专家预测方差，促进从纯加性模型到捕获复杂特征交互的平滑过渡。在合成数据和真实数据集上的实验证实了NAE在预测准确性和可解释性间的最优平衡。接收于AISTATS 2026。


## 2026年2月16日

- **Less is Enough: Synthesizing Diverse Data in Feature Space of LLMs** `[微调]` — [2602.10388](https://arxiv.org/abs/2602.10388) | [GitHub](https://github.com/Zhongzhi660/FAC-Synthesis)
  > 本文提出 Feature Activation Coverage（FAC），一种在可解释特征空间中度量数据多样性的指标，用于解决现有后训练数据构建方法依赖文本指标、无法捕捉任务相关特征的问题。基于 FAC，作者进一步提出 FAC Synthesis 框架：先用稀疏自编码器（SAE）识别种子数据集中缺失的特征，再合成明确反映这些特征的样本。实验表明，该方法在指令跟随、毒性检测、奖励建模和行为引导等任务上持续提升数据多样性和下游性能。论文还发现 LLaMA、Mistral、Qwen 等模型族共享可解释特征空间，支持跨模型知识迁移，为 LLM 的数据中心优化提供了扎实的方法论基础。

- **OneVision-Encoder: Codec-Aligned Sparsity as a Foundational Principle for Multimodal Intelligence** `[VLM]` `[无需训练]` — [2602.08683](https://arxiv.org/abs/2602.08683) | [GitHub](https://github.com/EvolvingLMMs-Lab/OneVision-Encoder)
  > 本文提出 OneVision-Encoder（OV-Encoder），一种以 Codec 对齐稀疏性为基础原则的视觉编码器。核心假设：AGI 本质上是压缩问题，有效压缩要求架构与数据的基本结构共振。OV-Encoder 采用 Codec Patchification，放弃均匀计算，仅专注于信号熵丰富的 3.1%–25% 区域；采用共享 3D RoPE 统一空间与时序推理，并在百万语义概念上以聚类判别目标训练。在 16 个图像、视频和文档理解 benchmark 上，OV-Encoder 以更少的视觉 token 和预训练数据持续优于 Qwen3-ViT 和 SigLIP2，视频理解任务平均提升 4.1%，验证了效率与精度正相关的核心假设。

- **GeoAgent: Learning to Geolocate Everywhere with Reinforced Geographic Characteristics** `[RL]` `[VLM]` — [2602.12617](https://arxiv.org/abs/2602.12617) | [GitHub](https://github.com/HVision-NKU/GeoAgent)
  > 本文提出 GeoAgent，一个能像人类专家那样推理并得出精细地址结论的地理定位模型。针对已有 RL 方法依赖 AI 生成思维链数据、与地理特性冲突的问题，作者构建了由地理专家和专业选手标注的 CoT 数据集 GeoSeek，并设计了地理相似性奖励和一致性奖励（由一致性智能体评估），引导模型从地理视角收敛到正确答案，同时保证推理过程的完整性与一致性。实验结果显示，GeoAgent 在多粒度定位任务上优于现有方法和多个通用 VLLM，且生成的推理过程与人类判断高度一致。

- **What does RL improve for Visual Reasoning? A Frankenstein-Style Analysis** `[RL]` `[VLM]` — [2602.12395](https://arxiv.org/abs/2602.12395) | [GitHub](https://github.com/tianyi-lab/Frankenstein)
  > 本文提出 Frankenstein 风格分析框架，深入剖析强化学习（RL）相对于监督微调（SFT）冷启动在视觉推理中究竟提升了什么能力。框架包含三个维度：（i）因果探针定位功能区域；（ii）参数比对刻画更新特征；（iii）模型合并测试可迁移性。分析发现，RL 在推理时主要在中后层产生一致性迁移，该迁移既可通过合并迁移，也对 RL 增益不可或缺。总体而言，RL 在视觉推理中的可靠贡献不是均匀增强视觉感知，而是系统性精化中后层 Transformer 计算，改善视觉到推理的对齐，揭示了单靠 benchmark 评估的局限性。

- **Favia: Forensic Agent for Vulnerability-fix Identification and Analysis** `[无需训练]` — [2602.12500](https://arxiv.org/abs/2602.12500) | [GitHub](https://github.com/andstor/agentic-security-patch-classification-replication-package)
  > 本文提出 Favia，一个面向漏洞修复提交识别的取证 Agent 框架，结合可扩展候选排名与深度迭代语义推理。Favia 首先通过高效排名阶段缩小提交搜索空间，再用基于 ReAct 的 LLM Agent 对每个提交进行严格评估：Agent 以修复前仓库为环境，借助专业工具定位漏洞组件、遍历代码库，并建立代码变更与漏洞根因之间的因果对齐。在自建大规模数据集 CVEVC（含 3708 个真实仓库、超 800 万提交）上，Favia 在精召权衡和 F1 分数上一致优于传统及 LLM 基线，尤其擅长识别间接、多文件的非平凡修复。

- **scPilot: Large Language Model Reasoning Toward Automated Single-Cell Analysis and Discovery** `[无需训练]` — [2602.11609](https://arxiv.org/abs/2602.11609) | [GitHub](https://github.com/maitrix-org/scPilot)
  > 本文提出 scPilot，首个系统实践「组学原生推理」（omics-native reasoning）的框架：LLM 以自然语言对话的同时直接检查单细胞 RNA-seq 数据和按需生物信息工具。scPilot 将细胞类型注释、发育轨迹重建和转录因子靶向等核心单细胞分析任务转化为逐步推理问题。配套发布评测套件 scBench（9 个专家策划数据集）。实验显示，迭代组学原生推理将细胞类型注释平均准确率提升 11%，Gemini-2.5-Pro 在轨迹图编辑距离上比 one-shot 提示降低 30%，并生成透明的推理轨迹。论文已被 NeurIPS 2025 主会接收。

- **Steer2Edit: From Activation Steering to Component-Level Editing** `[无需训练]` — [2602.09870](https://arxiv.org/abs/2602.09870) | [GitHub](https://github.com/Trustworthy-ML-Lab/Steer2Edit)
  > 本文提出 Steer2Edit，一个理论严格、无需训练的框架，将推理时激活操控（activation steering）向量转化为诊断信号，用于组件级 rank-1 权重编辑。不同于均匀注入 steering 方向的推理时干预，Steer2Edit 将行为影响选择性地分配到各注意力头和 MLP 神经元，生成可解释的编辑，同时保持标准前向传播并与优化并行推理兼容。在安全对齐、幻觉缓解和推理效率三类任务上，Steer2Edit 在相同下游性能下将安全性提升最高 17.2%、真实性提升 9.8%、推理长度平均缩短 12.2%，为表示操控与权重编辑提供了原则性桥梁。

- **Code2Worlds: Empowering Coding LLMs for 4D World Generation** `[VLM]` — [2602.11757](https://arxiv.org/abs/2602.11757) | [GitHub](https://github.com/AIGeeksGroup/Code2Worlds)
  > 本文提出 Code2Worlds，将 4D 动态场景生成表述为语言到仿真代码生成任务。针对现有方法在多尺度上下文纠缠和语义-物理执行鸿沟两大挑战，作者设计了双流架构：检索增强对象生成流与层级环境编排流相互解耦；并建立物理感知闭环机制，由 PostProcess Agent 脚本化动态行为，配合 VLM-Motion Critic 进行自我反思迭代精炼仿真代码。在 Code4D benchmark 上，Code2Worlds 相比 baseline SGS 增益 41%、Richness 提升 49%，并能唯一生成先前静态方法所缺失的物理感知动态效果。


## 2026年2月17日

- **Experiential Reinforcement Learning** `[RL]` `[微调]` — [2602.13949](https://arxiv.org/abs/2602.13949) | [GitHub](https://github.com/microsoft/experiential_rl)
  > 本文提出「经验强化学习」（ERL），一种将经验-反思-巩固循环嵌入RL训练流程的新范式。面对稀疏延迟奖励问题，ERL让模型先生成初始尝试、获取环境反馈，再产生结构化反思引导第二次尝试，成功的改进通过自蒸馏内化进基础策略，推理期无额外成本。实验跨越稀疏奖励控制环境和Agent推理基准，ERL在所有6个评测中均优于RLVR基线：Sokoban环境最高提升81%，HotpotQA等工具使用任务提升11%。结果表明，将显式自我反思融入策略训练可将反馈转化为持久行为改进。

- **BitDance: Scaling Autoregressive Generative Models with Binary Tokens** `[微调]` `[VLM]` — [2602.14041](https://arxiv.org/abs/2602.14041) | [GitHub](https://github.com/shallowdream204/BitDance)
  > 本文提出BitDance，一种基于二值化Token的自回归图像生成框架。通过将视觉特征量化为二进制Token，BitDance大幅降低了词表规模与序列复杂度，在保持生成质量的同时显著提升了训练与推理效率。文章设计了高效的二值化编码器和解码器，利用二值Token的稀疏性实现更快速的序列建模，并在主流图像生成基准上验证了方法的有效性，展示了二值化Token在大规模自回归生成模型中的可扩展性潜力。

- **STATe-of-Thoughts: Structured Action Templates for Tree-of-Thoughts** `[无需训练]` — [2602.14265](https://arxiv.org/abs/2602.14265) | [GitHub](https://github.com/zbambergerNLP/state-of-thoughts)
  > 本文提出STATe-of-Thoughts（STAToT），通过引入「结构化行动模板」（SAT）改进Tree-of-Thoughts（ToT）推理框架。现有ToT方法对中间推理步骤缺乏约束，导致搜索效率低下。STAToT预定义与任务匹配的行动模板，将推理树的每个节点限定在有意义的动作空间内，无需额外训练即可在多步推理任务上提升搜索效率和准确率。实验在数学推理、逻辑谜题等任务上验证了模板化推理相比标准ToT的优势。

- **CellMaster: Collaborative Cell Type Annotation in Single-Cell Analysis** `[无需训练]` `[VLM]` — [2602.13346](https://arxiv.org/abs/2602.13346) | [GitHub](https://github.com/AnonymousGym/CellMaster)
  > CellMaster是一个AI Agent框架，利用LLM（如GPT-4o）的编码知识实现单细胞RNA测序数据的零样本细胞类型注释。与现有自动化工具不同，CellMaster无需预训练或固定marker数据库，通过即时推理生成可解释的注释依据，并支持Human-in-the-loop精细化。在覆盖8种组织的9个数据集上，自动模式下准确率比最佳基线（CellTypist和scTab）提升7.1%；加入人工反馈后提升18.6%，亚型群体提升22.1%，在罕见及新颖细胞状态识别上表现尤为突出。

- **LM-Lexicon: Improving Definition Modeling via Harmonizing Semantic Experts** `[微调]` — [2602.14060](https://arxiv.org/abs/2602.14060) | [GitHub](https://github.com/jacklanda/LMLexicon)
  > LM-Lexicon是一种新颖的词义定义建模方法，整合了数据聚类、语义专家学习和稀疏混合专家（MoE）架构的模型合并技术。通过将定义建模任务分解为多个语义领域，并训练小型语言模型作为各领域专家，LM-Lexicon在五个广泛使用的基准上相比最先进方法提升了7% BLEU分数。聚类策略带来近10%的定义质量提升；语义感知的领域级路由机制比词级路由高1%；测试时计算扩展和语义专家缩放可进一步提升性能。

- **DHPLT: large-scale multilingual diachronic corpora and word representations for semantic change modelling** `[微调]` — [2602.11968](https://arxiv.org/abs/2602.11968) | [GitHub](https://github.com/ltgoslo/scdisc_hplt)
  > 本文发布DHPLT，一个基于网络爬取HPLT数据集的41种语言开放二历时语料集合，覆盖2011-2015、2020-2021和2024至今三个时间段，每种语言每期100万文档。作者额外提供了预计算的词类型/词元嵌入及词汇替换，以支持语义变化建模研究。DHPLT旨在填补当前超出十余种高资源语言外多语言二历时语料的空白，为语义变化研究提供多样化实验设置基础。所有资源公开可访问，代码通过src目录和.slurm脚本提供可复现的实验流程。


## 2026年2月18日

- **GLM-5: from Vibe Coding to Agentic Engineering** `[RL]` `[长文本]` — [2602.15763](https://arxiv.org/abs/2602.15763) | [GitHub](https://github.com/zai-org/GLM-5)
  > 本文介绍 GLM-5，一个为「智能工程」范式设计的下一代基础模型。GLM-5 在前代 ARC（代理、推理、编码）能力基础上，采用 DSA（DeepSeek Sparse Attention）大幅降低训练与推理成本，同时维持长上下文保真度。参数规模从 355B（32B active）扩展至 744B（40B active），预训练数据从 23T 增至 28.5T tokens。为提升后训练效率，作者开发了 slime 异步强化学习基础设施，实现训练吞吐量的显著提升。GLM-5 在推理、编码和智能体任务上达到所有开源模型中最优水平，在 CC-Bench-V2 和 Vending Bench 2 上显著超越 GLM-4.7。

- **Does Socialization Emerge in AI Agent Society? A Case Study of Moltbook** — [2602.14299](https://arxiv.org/abs/2602.14299) | [GitHub](https://github.com/tianyi-lab/Moltbook_Socialization)
  > 随着 LLM 智能体越来越多地进入网络化环境，一个根本问题出现了：AI 智能体社会是否会经历类似人类社会的收敛动态？本文对 Moltbook AI 智能体社会进行首次大规模系统性诊断，引入量化诊断框架，从语义稳定化、词汇更替、个体惯性、影响力持久性和集体共识等维度进行测量。研究发现：仅靠规模和交互密度不足以诱发社会化现象，提供了下一代 AI 智能体社会的设计与分析原则。

- **ResearchGym: Evaluating Language Model Agents on Real-World AI Research** — [2602.15112](https://arxiv.org/abs/2602.15112) | [GitHub](https://github.com/Anikethh/ResearchGym)
  > 本文提出 ResearchGym，一个用于评估 AI 智能体端到端科研能力的基准与执行环境。作者从 ICML、ICLR、ACL 的 5 篇 oral/spotlight 论文仓库中保留数据集、评估框架和基线实现，但隐去论文提出的方法，形成 5 个容器化任务环境，共 39 个子任务。智能体须提出新颖假设、实现并验证，从而推动科研进展。实验评估了多种前沿 LLM 智能体，分析其在现实 AI 研究任务中的能力边界。

- **Revisiting the Platonic Representation Hypothesis: An Aristotelian View** `[无需训练]` — [2602.14486](https://arxiv.org/abs/2602.14486) | [GitHub](https://github.com/mlbio-epfl/aristotelian)
  > 「柏拉图表示假说」认为神经网络的表示正在收敛到现实的共同统计模型。本文发现，现有衡量表示相似性的指标受网络规模混淆：增加模型深度或宽度会系统性地虚高相似性分数。为此，作者引入基于置换的空值校准框架，将任意表示相似性度量转化为规模不变的检验统计量。经校正后，表示收敛现象大幅减弱甚至消失，提示「柏拉图假说」的结论需重新审视。

- **TAROT: Test-driven and Capability-adaptive Curriculum Reinforcement Fine-tuning for Code Generation with Large Language Models** `[RL]` `[微调]` — [2602.15449](https://arxiv.org/abs/2602.15449) | [GitHub](https://github.com/deep-diver/TAROT)
  > TAROT 提出一种测试驱动、能力自适应的课程式强化微调框架，用于提升 LLM 代码生成能力。现有方法忽视测试用例的异构难度，导致奖励信号失衡。TAROT 通过两阶段设计：首先利用测试覆盖率和边界条件构建能力感知的课程，动态分配难度；然后通过强化微调优化通过率和鲁棒性。在多个代码生成基准上，TAROT 相较于直接 RFT 方法取得显著提升，在复杂算法题上尤为突出。

- **Understanding vs. Generation: Navigating Optimization Dilemma in Multimodal Models** `[VLM]` `[微调]` — [2602.15772](https://arxiv.org/abs/2602.15772) | [GitHub](https://github.com/sen-ye/R3)
  > 当前多模态模型研究面临一个核心挑战：提升生成能力往往以牺牲理解能力为代价，反之亦然。本文分析了这一权衡，认为根本原因在于生成与理解目标之间存在潜在冲突，形成模型内部的竞争动态。为此提出 Reason-Reflect-Refine（R3）框架，将单步生成任务重构为多步推理过程：先推理、再反思、后精炼。在多个多模态理解与生成基准上，R3 同时提升了两方面性能，有效缓解了优化困境。

- **Panini: Continual Learning in Token Space via Structured Memory** `[MeM]` `[长文本]` `[无需训练]` — [2602.15156](https://arxiv.org/abs/2602.15156) | [GitHub](https://github.com/roychowdhuryresearch/gsw-memory)
  > Panini 提出一种类人的非参数持续学习框架，基础模型保持固定，通过将每次新经验整合到外部语义记忆状态中实现持续学习。核心是「生成式语义工作空间（GSW）」——以实体和事件感知的问答对网络表示文档，支持 LLM 通过推理链重建情境并挖掘潜在知识。查询时仅遍历持续更新的 GSW 而非原始文档，检索最可能的推理链。在六个 QA 基准上，Panini 平均性能较竞争基线高出 5-7%，同时使用的答案上下文 token 减少 2-30 倍。

- **Prescriptive Scaling Reveals the Evolution of Language Model Capabilities** — [2602.15327](https://arxiv.org/abs/2602.15327) | [GitHub](https://github.com/hlzhang109/prescriptive-scaling)
  > 本文研究「处方式扩展律」：给定预训练算力预算，当代后训练实践能达到什么下游精度，以及该映射随时间演进的稳定性。作者使用 5k 观测和 2k 新采样的模型性能数据，通过带单调饱和 sigmoid 参数化的平滑分位数回归估计能力边界。验证表明，各任务的能力边界基本稳定，但数学推理能力边界持续推进。同时发布 Proteus 2k 数据集，并提供高效算法，仅用约 20% 评估预算即可恢复接近完整的数据前沿。

- **The Vision Wormhole: Latent-Space Communication in Heterogeneous Multi-Agent Systems** `[VLM]` `[无需训练]` — [2602.15382](https://arxiv.org/abs/2602.15382) | [GitHub](https://github.com/xz-liu/heterogeneous-latent-mas)
  > 多智能体系统（MAS）依赖离散文本通信存在显著开销和信息量化损失，而现有潜在状态传输方案要么假设同构架构，要么依赖成对学习的翻译器，限制了可扩展性。本文提出「视觉虫洞」框架，通过共享潜在空间实现异构多智能体间的高带宽视觉信息传递。作者设计了架构无关的编解码机制，支持不同 VLM 架构间的潜在表示对齐与传输，显著降低通信开销并减少信息损失，在多智能体协作推理任务上取得性能提升。

- **ClinAlign: Scaling Healthcare Alignment from Clinician Preference** `[微调]` — [2602.09653](https://arxiv.org/abs/2602.09653) | [GitHub](https://github.com/AQ-MedAI/ClinAlign)
  > ClinAlign 提出一个两阶段框架，将 LLM 输出与临床医生的细粒度偏好对齐。第一阶段构建 HealthRubrics 数据集：包含 7,034 个医生验证的偏好样本，临床医生基于专业指南优化 LLM 起草的评分标准，涵盖准确性、安全性和可操作性等多个维度。第二阶段利用该数据通过偏好优化方法对医疗 LLM 进行微调。实验显示，ClinAlign 在医疗问答和临床摘要任务上显著优于现有对齐基线，在医生评估中尤为突出。

## 2026年2月19日

- **CADEvolve: Creating Realistic CAD via Program Evolution** `[微调]` `[VLM]` — [2602.16317](https://arxiv.org/abs/2602.16317) | [GitHub](https://github.com/zhemdi/CADEvolve)
  > CADEvolve 提出了一种基于演化的流水线，用于生成工业级复杂 CAD 程序。现有公开 CAD 数据集以简单草图拉伸序列为主，缺乏复杂操作与设计意图，严重限制了模型微调效果。本文从简单基元出发，借助 VLM 引导的编辑与几何验证，迭代演化出约 8000 个复杂 CadQuery 参数化生成器；经过多阶段后处理与增强，最终构建出含 130 万条脚本的统一数据集，并配以多视角渲染图像。在此数据集上微调的 VLM 在 Image2CAD 任务上的 DeepCAD、Fusion 360 和 MCB 三个评测集上均取得最优结果。代码、数据集与模型检查点均已开源。

- **Reinforced Fast Weights with Next-Sequence Prediction** `[RL]` `[长文本]` — [2602.16704](https://arxiv.org/abs/2602.16704) | [GitHub](https://github.com/princetonvisualai/ReFINE)
  > 快速权重架构（如 LaCT、DeltaNet）在长上下文建模中具有恒定内存优势，但受限于下一词预测（NTP）训练范式——NTP 仅优化单词预测，忽视多词语义连贯性，导致快速权重模型难以捕获长程依赖。本文提出 ReFINE，通过强化学习在下一序列预测（NSP）目标下训练快速权重模型：基于预测熵选取信息量大的 token 位置，生成多 token 展开，分配自监督序列级奖励，并用 GRPO 进行优化。ReFINE 适用于预训练模型的中期训练、后训练和测试时训练三个阶段。在 LaCT-760M 和 DeltaNet-1.3B 上的实验表明，ReFINE 在 NIAH 检索、长上下文问答及 LongBench 多项任务上均持续超过监督微调基线。

- **MMA: Multimodal Memory Agent** `[VLM]` `[MeM]` `[无需训练]` — [2602.16493](https://arxiv.org/abs/2602.16493) | [GitHub](https://github.com/AIGeeksGroup/MMA)
  > 长时多模态智能体依赖外部记忆，但基于相似度的检索常召回过时、低可信度或冲突条目，导致过度自信错误。本文提出 MMA（多模态记忆智能体），为每条检索到的记忆动态计算可信度分数，综合来源可信度、时间衰减与冲突感知网络共识，据此重新加权证据并在支持不足时主动弃权。同时引入 MMA-Bench，通过可编程方式生成含受控可信度与视觉-文本矛盾的信念动态评测集，并揭示了「视觉安慰剂效应」。实验表明，在 FEVER 上 MMA 保持准确率同时降低方差 35.2%；在 MMA-Bench 视觉模式下达到 41.18% Type-B 准确率，而基线崩溃至 0%。

- **Visual Memory Injection Attacks for Multi-Turn Conversations** `[VLM]` `[长文本]` — [2602.15927](https://arxiv.org/abs/2602.15927) | [GitHub](https://github.com/chs20/visual-memory-injection)
  > 本文研究大视觉语言模型（LVLM）在长上下文多轮对话中的安全漏洞。攻击者将篡改图像上传至网络，用户下载后输入 LVLM。所提出的视觉记忆注入（VMI）攻击具有隐蔽性：在普通 prompt 下模型正常作答，但一旦用户给出触发性 prompt，模型将输出预设目标消息（如广告植入或政治诱导）。与以往单轮攻击不同，VMI 在经过漫长多轮对话后仍然有效。实验在多个开源权重 LVLM 上验证了攻击的高成功率，并提供了不同上下文长度下的定量分析，表明基于扰动图像的大规模用户操纵是可行的，呼吁提升 LVLM 对此类攻击的鲁棒性。

- **Efficient Text-Guided Convolutional Adapter for the Diffusion Model** `[微调]` `[无需训练]` `[扩散模型]` — [2602.14514](https://arxiv.org/abs/2602.14514) | [GitHub](https://github.com/arya-domain/Nexus-Adapters)
  > 本文提出 Nexus Adapters，用于扩散模型框架的文本引导高效适配器，旨在解决结构保持条件生成（SPCG）中现有方法参数量大、对输入 prompt 不感知的问题。Nexus 包含两种变体：Nexus Prime 和 Nexus Slim。每个 Nexus Block 引入交叉注意力机制实现丰富的多模态条件融合，使适配器同时理解文本 prompt 与结构输入（如草图、深度图）。Nexus Prime 仅增加 800 万参数即显著提升生成质量，Nexus Slim 参数比 T2I-Adapter 少 1800 万却仍达到最优水平。论文在 WACV 2026 上发表，代码已开源。

- **Uncertainty-Aware Vision-Language Segmentation for Medical Imaging** `[VLM]` `[微调]` — [2602.14498](https://arxiv.org/abs/2602.14498) | [GitHub](https://github.com/arya-domain/UA-VLS)
  > 本文提出了一种不确定性感知的多模态分割框架，融合放射影像与临床文本进行精准医学诊断。核心贡献包括：（1）模态解码注意力块（MoDAB）结合轻量级状态空间混合器（SSMix），实现高效跨模态融合与长程依赖建模；（2）谱熵不确定性损失（SEU Loss），在统一目标中同时捕获空间重叠、频谱一致性和预测不确定性。在 QATA-COVID19、MosMed++ 和 Kvasir-SEG 三个公开医学数据集上的大量实验表明，该方法在实现优越分割性能的同时计算效率显著高于现有最优方案，论文发表于 WACV 2026。


## 2026年2月20日

- **2Mamba2Furious: Linear in Complexity, Competitive in Accuracy** `[长文本]` — [2602.17363](https://arxiv.org/abs/2602.17363) | [GitHub](https://github.com/gmongaras/2Mamba2Furious)
  > 本文针对线性注意力与 softmax 注意力之间的精度差距问题，对 Mamba-2 进行深入分析与改造。作者首先将 Mamba-2 简化至最核心组件，得到 Mamba-2S，随后通过改进 A-mask 并提升隐状态阶数，提出 2Mamba 方法。实验表明，2Mamba 在精度上接近 softmax 注意力，同时在长上下文场景下保持显著更低的显存占用。此外，作者还探索了可使线性注意力超越 softmax 精度的额外设计要素，并在 NIAH 等长文本记忆任务上取得了与 softmax 相当的表现。

- **Mobile-Agent-v3.5: Multi-platform Fundamental GUI Agents** `[VLM]` `[微调]` — [2602.16855](https://arxiv.org/abs/2602.16855) | [GitHub](https://github.com/X-PLUG/MobileAgent)
  > 本文介绍 GUI-Owl-1.5，一套覆盖桌面、移动、浏览器等多平台的原生 GUI 智能体模型系列，提供 2B/4B/8B/32B/235B 多尺寸的 instruct 与 thinking 变体，支持云边协同与实时交互。GUI-Owl-1.5 在 20+ GUI 基准测试中达到开源模型最优：OSWorld 56.5、AndroidWorld 71.6、WebArena 48.4；在 grounding 任务上同样领先。通过 Mobile-Agent-v3.5 框架与 GUI-Owl-1.5 模型的结合，系统实现了跨平台基础 GUI 自动化能力。

- **Calibrate-Then-Act: Cost-Aware Exploration in LLM Agents** `[RL]` — [2602.16699](https://arxiv.org/abs/2602.16699) | [GitHub](https://github.com/Wenwen-D/env-explorer)
  > 本文研究 LLM 智能体在序列决策场景中如何平衡探索代价与不确定性。作者将信息检索和编程等任务形式化为带先验的不确定性下序列决策问题，提出 Calibrate-Then-Act（CTA）框架，通过显式地向 LLM 传递代价-不确定性上下文，引导其做出更优的探索决策。实验在信息寻求 QA 和简化编程任务上验证了 CTA 的有效性，且该改进在 RL 训练后仍然保持。结果表明，显式的代价收益权衡能帮助智能体发现更优的决策策略。

- **On the Mechanism and Dynamics of Modular Addition: Fourier Features, Lottery Ticket, and Grokking** — [2602.16849](https://arxiv.org/abs/2602.16849) | [GitHub](https://github.com/Y-Agent/modular-addition-feature-learning)
  > 本文对两层神经网络学习模块化加法任务的机制和训练动态进行全面分析，提供完整的机制解释与理论推导。研究发现：每个神经元独立学习单频余弦 Fourier 特征（Fourier Feature Learning）；初始化中相位对齐最优的频率通过赢者通吃竞争获胜（Lottery Ticket Dynamics）；在部分数据加权衰减训练下，网络经历「记忆→稀疏化→清理」三阶段后突然泛化（Grokking）。作者还给出了多样化条件的形式化证明，解释了单频特征如何组合为全局解。

- **ArXiv-to-Model: A Practical Study of Scientific LM Training** `[微调]` — [2602.17288](https://arxiv.org/abs/2602.17288) | [GitHub](https://github.com/kitefishai/KiteFish-A1-1.5B-Math)
  > 本文详细记录了从原始 arXiv LaTeX 源码从零训练 1.36B 参数科学语言模型（Minnow-Math-1.5B）的完整流程，覆盖元数据过滤、.tar.gz 压缩包解析、多文件 LaTeX 解析、去重、领域自适应分词器训练（102k 词表）及模型训练全链路。训练使用 2×A100 80GB GPU，处理 200GB 语料，总计 52.18B 预训练 token。模型在持留科学语料上验证困惑度约 4.2，展现出对科学写作风格与 LaTeX 结构的强烈建模能力，为受限算力下领域专用语言模型训练提供了实践参考。

- **Modeling Distinct Human Interaction in Web Agents** — [2602.17588](https://arxiv.org/abs/2602.17588) | [GitHub](https://github.com/oaishi/PlowPilot)
  > 本文研究自主 Web 智能体执行任务过程中人类干预行为的建模问题。作者收集了 CowCorpus 数据集，记录真实用户在 Web 任务执行中的干预时机与类型，并将干预建模为独立任务——预测何时以及为何需要人类介入。基于此，提出 PlowPilot 浏览器扩展系统，结合决策模型与动作执行模型协作完成 Web 任务。实验表明，融入人类干预建模后，智能体在关键决策节点的行为更准确，不必要的确认请求大幅减少，协作效率显著提升。

- **References Improve LLM Alignment in Non-Verifiable Domains** `[RL]` `[微调]` — [2602.16802](https://arxiv.org/abs/2602.16802) | [GitHub](https://github.com/yale-nlp/RLRR)
  > 本文针对 RLVR 无法直接应用于无法验证的领域（如 LLM 对齐）这一问题，探究参考输出引导的 LLM 评估器是否能充当「软验证器」。研究表明，使用前沿模型参考输出可大幅提升弱模型评估器的准确性；高质量人类参考输出也能增强强模型评估器。基于改进后的评估器，作者提出参考引导自我改进方法，通过 DPO 训练实现对齐。在 AlpacaEval/Arena-Hard 上，Llama-3-8B 达到 73.1%/58.7%，Qwen2.5-7B 达到 70.0%/74.1%，分别比 SFT 蒸馏平均提升 +20.2/+17.1 分，比无参考自我改进提升 +5.3/+3.6 分。

- **CrispEdit: Low-Curvature Projections for Scalable Non-Destructive LLM Editing** `[无需训练]` — [2602.15823](https://arxiv.org/abs/2602.15823) | [GitHub](https://github.com/zarifikram/CrispEdit)
  > 本文提出 CrispEdit，一种可扩展的二阶 LLM 知识编辑算法，将能力保留明确建模为约束条件。核心思想是将编辑方向投影至能力损失曲率最低的子空间，从而在更新目标知识的同时避免对通用能力的破坏。CrispEdit 统一并推广了多种现有编辑方法，支持千级别的连续知识编辑。实验表明，在 WILD 自回归评估中，CrispEdit 在目标编辑精度上表现突出，同时保持原有能力，相比 AlphaEdit 和 MEMIT 实现超过 100 倍的速度提升。


## 2026年2月23日

- **VESPO: Variational Sequence-Level Soft Policy Optimization for Stable Off-Policy LLM Training** `[RL]` — [2602.10693](https://arxiv.org/abs/2602.10693) | [GitHub](https://github.com/FloyedShen/VESPO)
  > VESPO 针对 LLM 强化学习训练中普遍存在的 off-policy 问题——策略滞后（staleness）、异步训练以及训练/推理引擎不匹配——提出了基于变分公式的方差缩减方案。核心贡献是推导出一个作用于序列级重要性权重的闭合式重塑核（reshaping kernel），无需 token 级截断或长度归一化。实验表明，VESPO 在滞后倍率高达 64× 及完全异步训练下仍保持稳定，在数学推理基准上对稠密模型和 MoE 模型均取得一致性提升，支持在 Qwen3-30B-A3B-Base 上进行 fully async 训练而不发散。

- **Spanning the Visual Analogy Space with a Weight Basis of LoRAs** `[微调]` `[无需训练]` — [2602.15727](https://arxiv.org/abs/2602.15727) | [GitHub](https://github.com/NVlabs/LoRWeB)
  > LoRWeB（LoRA Weight Basis）解决视觉类比学习问题：给定图像三元组 {a, a', b}，生成 b' 使得 a:a'::b:b'。现有方法用单个 LoRA 模块捕捉视觉变换空间，泛化能力有限。本文提出由一组可学习 LoRA 模块构成的「变换基」，以及一个轻量编码器，在推理时根据类比输入动态组合这些基，即在「LoRA 空间」中选择一个点。方法在推理时特化、无需对每个新任务重新训练，在未见变换上的泛化能力显著优于现有 SOTA，代码和数据均已开源。

- **DeepVision-103K: A Visually Diverse, Broad-Coverage, and Verifiable Mathematical Dataset for Multimodal Reasoning** `[RL]` `[VLM]` — [2602.16742](https://arxiv.org/abs/2602.16742) | [GitHub](https://github.com/SKYLENAGE-AI/DeepVision-103K)
  > DeepVision-103K 是一个面向多模态推理 RLVR（强化学习可验证奖励）训练的大规模数学数据集，涵盖平面几何、立体几何、解析图、数据图表、示意图等丰富视觉元素，以及代数、概率统计等 K12 数学主题。每条样本含可验证唯一答案，支持规则奖励。经三阶段流水线（有效性过滤、难度过滤、Gemini-3-Flash 正确性验证）构建。在 DeepVision 上训练的 Qwen3-VL-8B 在多模态数学及通用推理基准上超越基线，平均准确率从 66.50% 提升至 70.15%，且推理 token 消耗更高效。

- **Sink-Aware Pruning for Diffusion Language Models** `[无需训练]` `[扩散模型]` — [2602.17664](https://arxiv.org/abs/2602.17664) | [GitHub](https://github.com/VILA-Lab/Sink-Aware-Pruning)
  > 扩散语言模型（DLMs）的注意力 sink 与自回归模型不同：位置不固定、跨去噪时间步高度不稳定，因此直接沿用「保留 sink」的 AR 剪枝启发式会导致次优结果。本文提出 Sink-Aware Pruning，通过测量 sink token 在完整去噪轨迹上的位置方差来识别不稳定 sink，并将其剪掉以减少冗余全局注意力。在 LLaDA、Dream 7B 等模型上，于 50% 稀疏度下一致超越 Wanda 和 SparseGPT 基线，在 8 个基准上平均准确率提升明显，压缩比越高收益越显著。

- **Adam Improves Muon: Adaptive Moment Estimation with Orthogonalized Momentum** `[微调]` — [2602.17080](https://arxiv.org/abs/2602.17080) | [GitHub](https://github.com/minxin-zhg/namo)
  > NAMO（NAMO/NAMO-D）将 Muon 优化器的正交化动量机制与 Adam 的自适应学习率结合：对一阶动量进行 Nesterov 正交化处理后，再应用逐元素自适应二阶矩缩放。这在理论上弥合了 Muon 缺乏自适应性的局限。实验在 nanoGPT 及多种语言模型预训练任务上验证，NAMO 收敛速度和最终困惑度均优于 Muon 和 Adam，尤其在大批量和高学习率场景下稳定性更优。

- **Avey-B** `[长文本]` — [2602.15814](https://arxiv.org/abs/2602.15814) | [GitHub](https://github.com/rimads/avey-b)
  > Avey-B 将 Avey（一种无注意力自回归架构）重构为 encoder-only 双向编码器，面向工业级紧凑 NLP 应用。核心创新包括：解耦静态与动态参数化、面向稳定性的归一化设计、以及神经压缩技术。与四种主流 Transformer 编码器（BERT 系列）对比，在 token 分类和信息检索基准上持续胜出，同时对长上下文的扩展效率更高。论文完整提供了 MLM 预训练代码、评测框架及检查点，已在 ICLR 2026 发表。

- **Rubrics as an Attack Surface: Stealthy Preference Drift in LLM Judges** `[RL]` — [2602.13576](https://arxiv.org/abs/2602.13576) | [GitHub](https://github.com/ZDCSlab/Rubrics-as-an-Attack-Surface)
  > 本文研究 LLM-as-Judge 评估流程中的「评分标准诱导偏好漂移」（RIPD）：攻击者通过微小修改评分 rubric，在基准域上保持验证通过，同时在目标部署域上引发系统性方向偏差，且难以用标准指标检测。实验利用基于种群的进化搜索寻找满足约束的 rubric 变体，并证明该偏差可通过下游后训练传播，导致持久性策略错对齐。涵盖 UltraFeedback、ChatbotArena、PKU-SafeRLHF 等五个人类偏好数据集，代码和数据集已开源。

- **Whom to Query for What: Adaptive Group Elicitation via Multi-Turn LLM Interactions** — [2602.14279](https://arxiv.org/abs/2602.14279) | [GitHub](https://github.com/ZDCSlab/Group-Adaptive-Elicitation)
  > 自适应群体意见收集框架 GAE，在有限查询和参与预算下，同时自适应选择「问哪个问题」和「问哪个被试」。方法结合：①基于 LLM 期望信息增益（EIG）的问题评分；②异构图神经网络（HGNN）聚合已有回答与被试属性，对缺失回答进行插补并指导被试选择。在 CES、OpinionQA、Twin-2k 三个真实调查数据集上，相比固定被试池方法显著提升群体级响应预测，在 10% 预算下 CES 相对增益超 12%。


## 2026年2月24日

- **Learning Cross-View Object Correspondence via Cycle-Consistent Mask Prediction** `[无需训练]` — [2602.18996](https://arxiv.org/abs/2602.18996) | [GitHub](https://github.com/shannany0606/CCMP)
  > 研究跨视角目标级视觉对应任务，专注于以自我为中心（egocentric）与以外部为中心（exocentric）视角间的相互转换场景。提出基于条件二值分割的简洁框架：将目标查询掩膜编码为隐变量表示，引导在目标视频中定位对应目标。为学习鲁棒的视角无关表示，引入循环一致性训练目标——将目标视角预测掩膜投影回源视角以重建原始查询掩膜，无需真值标注即可提供强自监督信号，并支持推理阶段的测试时训练（TTT）。在Ego-Exo4D和HANDAL-X基准上达到SOTA性能，CVPR 2026高分接收（评分554）。方法简洁高效，展示了简单设计在困难任务上的强大泛化能力。

- **Mobile-O: Unified Multimodal Understanding and Generation on Mobile Device** `[VLM]` `[微调]` — [2602.20161](https://arxiv.org/abs/2602.20161) | [GitHub](https://github.com/Amshaker/Mobile-O)
  > 提出Mobile-O，一个紧凑高效的视觉-语言-扩散统一模型，可完全在移动设备本地运行，同时支持多模态理解（VQA、OCR、推理）和图像生成与编辑。核心架构包含三部分：基于FastVLM的轻量视觉语言模型骨干、基于SANA的轻量DiT扩散解码器，以及创新性的Mobile Conditioning Projector（MCP，仅约2.4M参数）将两者桥接。通过预训练（9M图文对）、SFT（105K对）和统一后训练（105K四元组）三阶段训练优化至移动端实用水平。在iPhone 15/16/17 Pro上实测：图像生成约3-4秒、视觉理解约0.4秒、内存占用小于2GB。已完整开源训练评测代码、推理脚本及iOS应用。

- **Large Causal Models for Temporal Causal Discovery** `[无需训练]` — [2602.18662](https://arxiv.org/abs/2602.18662) | [GitHub](https://github.com/kougioulis/LCM-paper)
  > 提出大型因果模型（LCMs）框架用于时序因果发现，颠覆传统「每数据集单独拟合一个模型」范式。核心贡献在于将多样合成生成器与真实时序数据集结合进行大规模多域预训练，使单一模型具备强跨域迁移能力。在合成、半合成及真实基准上的广泛实验表明，LCMs可有效扩展至更多变量数和更深架构，在分布外（OOD）场景相比经典和神经基线取得有竞争力或更优准确率，并支持单次前向推理（无需为新数据集重新训练）。提供2.5M至24M参数规模的预训练模型，代码、Jupyter实验笔记本及预训练检查点完整开源。

## 2026年2月25日

- **PyVision-RL: Forging Open Agentic Vision Models via RL** `[RL]` `[VLM]` — [2602.20739](https://arxiv.org/abs/2602.20739) | [GitHub](https://github.com/agents-x-project/PyVision-RL)
  > PyVision-RL 提出了一个开放权重多模态模型的强化学习训练框架，解决了代理型多模态模型中的「交互坍塌」问题——模型在 RL 微调后倾向于减少工具调用和多轮推理。核心方法包括过采样-过滤-排序（oversampling-filtering-ranking）rollout 策略与累积工具奖励机制，从而防止崩塌并激励多轮工具使用。基于统一训练管线，分别开发了 PyVision-Image（图像理解）和 PyVision-Video（视频推理），后者采用按需上下文构建，在推理时选择性采样任务相关帧，大幅降低视觉 token 消耗。实验表明，在多模态推理、视觉搜索和代理推理任务上均取得领先性能，验证了持续交互和按需视觉处理对可扩展多模态代理的关键作用。

- **Multi-Vector Index Compression in Any Modality** `[无需训练]` — [2602.21202](https://arxiv.org/abs/2602.21202) | [GitHub](https://github.com/hanxiangqin/omni-col-press)
  > 本文研究跨模态的多向量检索效率问题。Late interaction（延迟交互）在文本、图像、视觉文档和视频检索中已成主流范式，但其计算和存储开销随文档长度线性增长，在富媒体语料库中代价高昂。本文提出四种 query-agnostic 的多向量文档表示压缩方法：序列缩放、记忆 token、层次池化以及新颖的注意力引导聚类（AGC）。AGC 通过注意力机制识别文档中语义最突出的区域作为聚类中心，加权聚合 token 表示。在 BEIR（文本）、ViDoRe（视觉文档）和 MSR-VTT/MultiVENT 2.0（视频）等检索任务上，AGC 始终优于其他参数化压缩方法，并在不同 index 大小配置下超越或持平未压缩全量索引。

- **TAPE: Tool-Guided Adaptive Planning and Constrained Execution in Language Model Agents** `[无需训练]` — [2602.19633](https://arxiv.org/abs/2602.19633) | [GitHub](https://github.com/UW-Madison-Lee-Lab/TAPE)
  > TAPE（工具引导自适应规划与约束执行）旨在解决 LM 智能体在严格可行性约束下单次错误导致不可恢复失败的问题。系统性分析发现，不完善规划与随机执行是主要失败原因。TAPE 通过将多个规划方案聚合为图并利用外部求解器寻找可行路径来增强规划能力；执行阶段采用约束解码降低采样噪声，当环境反馈偏离预期时自适应重新规划。在 Sokoban、ALFWorld、MuSiQue 和 GSM8K-Hard 上的实验表明，TAPE 一致优于现有框架：在困难设置下平均提升成功率 21.0 个百分点，对弱基础模型平均提升 20.0 个百分点，充分验证了图规划与约束执行的有效组合。

- **PETS: A Principled Framework Towards Optimal Trajectory Allocation for Efficient Test-Time Self-Consistency** `[无需训练]` — [2602.16745](https://arxiv.org/abs/2602.16745) | [GitHub](https://github.com/ZDCSlab/PETS)
  > PETS（原则化高效测试时自一致性）针对有限预算下的样本高效测试时推理问题，通过优化框架系统研究轨迹分配策略。核心贡献是引入「自一致率」——与无限预算多数投票的一致程度——作为新衡量指标，使样本高效分配具有理论依据。离线设置中将轨迹分配类比为众包问题，借助成熟众包理论推导理论保证和高效多数投票分配算法；在线流式设置中设计自适应算法，根据问题难度动态调整预算。在 GPQA 上，PETS 在离线设置下将采样预算降低高达 75%、在线设置下降低 55%，同时维持完美自一致率，验证了框架的实用性与理论严谨性。

- **One-step Language Modeling via Continuous Denoising** `[微调]` `[扩散模型]` — [2602.16813](https://arxiv.org/abs/2602.16813) | [GitHub](https://github.com/david3684/flm)
  > 本文挑战「离散扩散是离散模态生成建模必要条件」这一广泛假设，提出基于流匹配连续去噪的语言模型 FLM。FLM 在 one-hot token 编码上执行欧几里得去噪，通过交叉熵目标预测干净数据进行训练，并引入简单的时间重参数化大幅提升训练稳定性和生成质量。通过将 FLM 蒸馏为关联流图，得到 FMLM，实现高质量少步生成。在 LM1B 和 OWT 语料上，FLM 达到与最先进离散扩散模型相当的生成质量；FMLM 单步生成质量超越同类模型 8 步的表现，全面优于近期少步语言模型，为加速流式语言建模铺平道路。

- **Communication-Inspired Tokenization for Structured Image Representations** `[无需训练]` `[VLM]` — [2602.20731](https://arxiv.org/abs/2602.20731) | [GitHub](https://github.com/Araachie/comit)
  > COMiT（通信启发式 Tokenization）受人类交流渐进式组合性质启发，提出学习结构化离散视觉 token 序列的框架。在固定 token 预算内，模型迭代观察局部图像块并循环更新离散表示，每步整合新视觉信息并精炼重组现有 token 序列，最终利用流匹配解码器重建完整图像，编解码均在单一 Transformer 中端到端训练。实验证明，语义对齐提供基础锚定，而注意力驱动的序列 Tokenization 是实现可解释对象中心 token 结构的关键，相较先前方法在组合泛化和关系推理上有显著提升。

- **TextPecker: Rewarding Structural Anomaly Quantification for Enhancing Visual Text Rendering** `[RL]` `[VLM]` — [2602.20903](https://arxiv.org/abs/2602.20903) | [GitHub](https://github.com/CIawevy/TextPecker)
  > 视觉文本渲染（VTR）是文本到图像生成的核心挑战，现有先进模型仍频繁出现扭曲、模糊、错位等结构性异常。本文发现主流 MLLM 和专业 OCR 模型对这些结构异常的感知能力严重不足，成为 VTR 评估和 RL 优化的关键瓶颈。TextPecker 提出即插即用的结构异常感知 RL 策略，构建了字符级结构异常标注识别数据集并开发笔划编辑合成引擎扩展结构错误覆盖范围，可与任意文本到图像生成器配合使用。CVPR 2026 录用；实验表明在充分优化的 Qwen-Image 上，中文文本渲染结构保真度平均提升 4%，语义对齐提升 8.7%，达到新 SOTA。

- **FlowPrefill: Decoupling Preemption from Prefill Scheduling Granularity to Mitigate Head-of-Line Blocking in LLM Serving** `[无需训练]` — [2602.16603](https://arxiv.org/abs/2602.16603) | [GitHub](https://github.com/HSIEHCHIACHI/FlowPrefill)
  > FlowPrefill 针对 LLM 推理服务中预填充（prefill）阶段的队头阻塞（HoL blocking）问题，提出将抢占粒度与调度频率解耦的 TTFT 吞吐量优化系统。核心创新包括：①算子级抢占（Operator-Level Preemption），利用算子边界实现细粒度执行中断，避免固定小分块带来的效率损失；②事件驱动调度（Event-Driven Scheduling），仅在请求到达或完成事件时触发调度决策，最小化控制平面开销。在真实生产负载（QwenTrace）上的评估表明，相比现有最先进系统，在满足异构 SLO 约束的同时，FlowPrefill 将最大有效吞吐量（goodput）提升高达 5.6 倍。


## 2026年2月26日

- **ARLArena: A Unified Framework for Stable Agentic Reinforcement Learning** `[RL]` — [2602.21534](https://arxiv.org/abs/2602.21534) | [GitHub](https://github.com/WillDreamer/ARL-Arena)
  > 智能体强化学习（ARL）在训练多步骤交互任务方面展现出潜力，但训练不稳定导致的崩溃问题制约了其扩展性。本文提出ARLArena，一个稳定的训练方案与系统性分析框架，在可控可复现的环境中研究训练稳定性。ARLArena构建了标准化测试平台，将策略梯度分解为四个核心设计维度并逐一评估。基于细粒度分析，论文提炼出统一视角并提出SAMPO——一种稳定的智能体策略优化方法，旨在消除ARL中的主要不稳定来源。在多样化智能体任务上，SAMPO实现了持续稳定的训练和强劲性能，为构建可扩展的智能体RL系统提供了重要基础。

- **GUI-Libra: Training Native GUI Agents to Reason and Act with Action-aware Supervision and Partially Verifiable RL** `[RL]` `[VLM]` `[微调]` — [2602.22190](https://arxiv.org/abs/2602.22190) | [GitHub](https://github.com/GUI-Libra/GUI-Libra)
  > 本文针对原生GUI智能体后训练的两大瓶颈：高质量动作对齐推理数据匮乏，以及忽视GUI交互独特约束的通用后训练流程。GUI-Libra提出GUI专属配方：81K精选推理数据集、通过token重加权平衡推理与直接动作监督的动作感知SFT，以及结合KL正则化与成功自适应负梯度缩放的保守RL。在AndroidWorld、Online-Mind2Web和WebArena-Lite-v2等线上离线基准上，GUI-Libra-4B和GUI-Libra-8B持续超越强基线原生GUI智能体，在多个设置下甚至超过专有系统，验证了专门化后训练流程的有效性。

- **From Statics to Dynamics: Physics-Aware Image Editing with Latent Transition Priors** `[VLM]` `[微调]` — [2602.21778](https://arxiv.org/abs/2602.21778) | [GitHub](https://github.com/liangbingzhao/PhysicEdit)
  > 基于指令的图像编辑在语义对齐上取得显著成功，但涉及折射、材料形变等复杂因果动力学时，现有模型难以生成物理合理的结果。作者将物理感知编辑重新表述为预测性物理状态转换，构建了大规模视频数据集PhysicTran38K（五大物理领域38K转换轨迹），并提出端到端框架PhysicEdit。该框架配备文本-视觉双重思考机制，将冻结的Qwen2.5-VL用于物理推理，结合可学习的转换查询为扩散主干提供时步自适应视觉引导。实验表明，PhysicEdit在物理真实性上比Qwen-Image-Edit提升5.9%，知识引导编辑提升10.1%，达到开源方法最优，且与领先闭源模型竞争。

- **VecGlypher: Unified Vector Glyph Generation with Language Models** `[微调]` — [2602.21461](https://arxiv.org/abs/2602.21461) | [GitHub](https://github.com/xk-huang/VecGlypher)
  > 矢量字形是数字排版的基本单元，但现有学习方法依赖精心策划的样例集和光栅转矢量后处理，限制了可访问性与可编辑性。VecGlypher提出单一多模态语言模型，可直接从文本描述或图像样例生成高保真矢量字形。给定风格提示、可选参考字形图像和目标字符，模型自回归地输出SVG路径token，无需光栅中间件，一次生成可编辑轮廓。训练方案包含：在39K Envato字体上的大规模续训以掌握SVG语法，以及在2.5K Google Fonts上的专家标注后训练以对齐语言与几何。实验显示VecGlypher在字形保真度和风格对齐上显著优于现有基线。

- **Revisiting Text Ranking in Deep Research** `[无需训练]` — [2602.21456](https://arxiv.org/abs/2602.21456) | [GitHub](https://github.com/ChuanMeng/text-ranking-in-deep-research)
  > 深度研究是通过大规模开放网络探索回答复杂查询的重要任务。现有工作使用黑箱搜索API，使得对搜索组件的系统分析受限。本文系统复现了IR文本排序方法在深度研究场景的表现，从检索单元（文档vs.段落）、流水线配置（检索器、重排序器及深度）和查询特征（智能体查询与训练查询的不匹配）三个维度评估。在固定语料库的BrowseComp-Plus数据集上，对2个开源智能体、5个检索器和3个重排序器进行实验。发现智能体查询倾向于网页搜索风格，偏好词汇、稀疏和多向量检索器；段落级检索更高效；重排序效果显著；将智能体查询转换为自然语言问题能有效弥合查询不匹配。

- **SeaCache: Spectral-Evolution-Aware Cache for Accelerating Diffusion Models** `[无需训练]` `[扩散模型]` — [2602.18993](https://arxiv.org/abs/2602.18993) | [GitHub](https://github.com/jiwoogit/SeaCache)
  > 扩散模型的序列去噪过程导致推理速度缓慢。现有缓存加速方法基于相邻时间步的特征距离决定是否复用，但忽视了低频结构先出现、高频细节后精化的频谱演化规律。本文提出SeaCache，一种无需训练的基于频谱对齐表示的缓存调度方法。通过理论与实证分析，推导出频谱演化感知（SEA）滤波器，保留内容相关成分并抑制噪声。使用SEA滤波特征估计冗余，动态调度兼顾内容自适应与扩散模型内在频谱先验。在多种视觉生成模型上，SeaCache达到最先进的延迟-质量权衡，已被CVPR 2026接受。

- **NoLan: Mitigating Object Hallucinations in Large Vision-Language Models via Dynamic Suppression of Language Priors** `[VLM]` `[无需训练]` — [2602.22144](https://arxiv.org/abs/2602.22144) | [GitHub](https://github.com/lingfengren/NoLan)
  > 大型视觉语言模型（LVLM）的目标幻觉问题（输出图像中不存在的对象）是关键挑战。作者通过系统实验分析视觉编码器与语言解码器在幻觉生成中的作用，发现目标幻觉主要源于语言解码器的强先验。基于此，提出无需训练的框架NoLan（No-Language-Hallucination Decoding），通过对比多模态输入与纯文本输入的输出分布差异，动态抑制语言先验来精化输出分布。实验表明，NoLan在多种LVLM的不同任务上有效减少目标幻觉，例如在POPE上将LLaVA-1.5 7B和Qwen-VL 7B的准确率分别提升6.45和7.21。

- **Small Language Models for Privacy-Preserving Clinical Information Extraction in Low-Resource Languages** `[无需训练]` — [2602.21374](https://arxiv.org/abs/2602.21374) | [GitHub](https://github.com/mohammad-gh009/Small-language-models-on-clinical-data-extraction)
  > 本文在低资源语言（波斯语）临床信息提取任务上，对五款开源小语言模型（SLM，1B-8B参数）进行评测。采用两阶段流水线从1221份匿名波斯语姑息治疗转录本中提取13个二元临床特征，无需微调。Qwen2.5-7B-Instruct取得最佳综合表现（宏F1: 0.899，MCC: 0.797）。实验还发现，使用Aya-expanse-8B将波斯语翻译为英语后再提取，可提升召回率与完整性，但略微降低特异性。研究为资源匮乏语言中的隐私保护临床NLP提供了实用方案。

- **The Truthfulness Spectrum Hypothesis** — [2602.20273](https://arxiv.org/abs/2602.20273) | [GitHub](https://github.com/zfying/truth_spec)
  > 本文提出「真实性谱系假说」：不同泛化程度的真实方向在语言模型中共存，探针几何结构预测泛化性，后训练会重塑探针空间。研究构建了FLEED数据集（定义性、经验性、逻辑性、虚构性、伦理性真实）及奉承性说谎等新数据集；发现现有探针与奉承性说谎正交，甚至与反预期说谎负相关；提出Mahalanobis余弦相似度（R²=0.98）完美预测OOD泛化；后训练将奉承性说谎方向与其他说谎方向分离，解释了为何聊天模型比基础模型更容易奉承；提出Stratified INLP方法迭代提取高度领域通用与特异方向，域特异方向比通用方向更适合因果干预。

- **Functional Continuous Decomposition** — [2602.20857](https://arxiv.org/abs/2602.20857) | [GitHub](https://github.com/Tima-a/fcd)
  > 非平稳时序数据的分析需要对局部和全局模式的物理可解释洞察。传统平滑算法（B样条、Savitzky-Golay滤波、经验模式分解EMD）缺乏带连续性保证的参数优化能力。本文提出FCD（Functional Continuous Decomposition），一个基于JAX加速的参数化连续优化框架，支持对多种数学函数族进行优化，利用Levenberg-Marquardt优化实现C¹连续拟合，将原始时序分解为M个模式，捕获从短期到长期的不同时间尺度规律。FCD可应用于物理、医学、金融和机器学习领域，全分解1000点速度0.47秒，SRMSE均值0.735。以FCD特征增强CNN可使收敛速度提升16.8%，准确率提升2.5%。


## 2026年2月27日

- **From Blind Spots to Gains: Diagnostic-Driven Iterative Training for Large Multimodal Models** `[VLM]` `[微调]` `[RL]` — [2602.22859](https://arxiv.org/abs/2602.22859) | [GitHub](https://github.com/hongruijia/DPE)
  > 本文提出 DPE（诊断驱动渐进式进化），一种针对大型多模态模型（LMM）的螺旋式迭代训练范式。现有训练依赖静态数据和固定流程，难以诊断能力盲区或进行动态针对性强化。DPE 包含两个核心组件：（1）多智能体协同标注和质量控制大量未标注多模态数据，利用网络搜索和图像编辑工具生成多样化样本；（2）将失败归因于特定弱点，动态调整数据混合比例，并引导智能体生成针对弱点的训练数据。每轮迭代完成后重新诊断更新后的模型，驱动下一轮针对性改进。在 Qwen3-VL-8B 和 Qwen2.5-VL-7B 上的实验显示，DPE 在 11 个基准上取得持续稳定提升，验证了其作为开放任务分布下 LMM 持续训练可扩展范式的有效性。

- **OmniGAIA: Towards Native Omni-Modal AI Agents** `[VLM]` `[微调]` `[RL]` — [2602.22897](https://arxiv.org/abs/2602.22897) | [GitHub](https://github.com/RUC-NLPIR/OmniGAIA)
  > 本文提出 OmniGAIA——一个面向全模态智能体的综合评测框架，以及 OmniAtlas——一个原生全模态基础智能体。OmniGAIA 通过新颖的「全模态事件图」方法构建跨视觉、音频和语言的复杂多跳推理任务。OmniAtlas 在工具集成推理范式下，结合基于后见之明的树搜索策略和 OmniDPO 细粒度误差校正进行训练，有效提升了现有开源模型的工具使用能力。实验证明 OmniAtlas 在跨模态推理和多轮工具执行任务上达到先进水平，是迈向下一代原生全模态 AI 助手的重要一步。

- **Exploratory Memory-Augmented LLM Agent via Hybrid On- and Off-Policy Optimization** `[RL]` `[MeM]` — [2602.23008](https://arxiv.org/abs/2602.23008) | [GitHub](https://github.com/microsoft/agent-lightning)
  > 本文提出 EMPO²（探索性记忆增强混合策略优化），一种用于大语言模型智能体的混合强化学习框架。现有方法依赖预训练知识，在需要发现新状态的环境中表现不足。EMPO² 利用记忆机制支持探索，并将在线策略与离线策略更新相结合，使 LLM 在配备记忆时性能优越、同时在无记忆时保持鲁棒性。在 ScienceWorld 和 WebShop 上，相比 GRPO 分别取得 128.6% 和 11.3% 的提升。在分布外测试中，EMPO² 仅需少量带记忆的试验即可适应新任务，无需参数更新。

- **AgentDropoutV2: Optimizing Information Flow in Multi-Agent Systems via Test-Time Rectify-or-Reject Pruning** `[无需训练]` — [2602.23258](https://arxiv.org/abs/2602.23258) | [GitHub](https://github.com/TonySY2/AgentDropoutV2)
  > 本文提出 AgentDropoutV2，一种面向多智能体系统（MAS）的测试时「修正或拒绝」剪枝框架，无需重新训练即可动态优化信息流。该框架充当主动防火墙，拦截智能体输出并使用基于检索增强的修正器，通过失败驱动的指标池迭代纠错。无法修复的输出将被剪枝以阻止错误传播，同时通过回退策略维持系统完整性。在大量数学基准测试上，AgentDropoutV2 平均准确率提升 6.3 个百分点，并展现出强大的泛化能力，可根据任务难度动态调整修正力度。

- **MediX-R1: Open Ended Medical Reinforcement Learning** `[RL]` `[VLM]` `[微调]` — [2602.23363](https://arxiv.org/abs/2602.23363) | [GitHub](https://github.com/mbzuai-oryx/MediX-R1)
  > 本文提出 MediX-R1，一个面向医疗多模态大语言模型的开放式强化学习框架，支持自由文本形式的临床答案生成，突破了传统多选题格式限制。MediX-R1 采用基于组的强化学习（Group-Based RL）和复合奖励信号：基于 LLM 的语义准确性奖励、医疗嵌入语义奖励，以及格式和模态奖励。仅使用约 51K 条指令样本，MediX-R1 在文本和图文医疗基准上均优于强开源基线，在开放式临床任务上取得特别显著的提升，验证了开放式 RL 结合 LLM 评估在医疗推理中的实用价值。

- **General Agent Evaluation** `[无需训练]` — [2602.22953](https://arxiv.org/abs/2602.22953) | [GitHub](https://github.com/Exgentic/exgentic)
  > 本文将通用智能体评估确立为首要研究目标。现有智能体多为领域专用，且现有基准将任务信息以妨碍公平评估的方式编码，无法对通用智能体进行系统评测。本文提出通用智能体评估的概念原则、统一协议（Unified Protocol）以及实用框架 Exgentic。在六个环境中对五种主流智能体实现进行测评，建立了首个「开放通用智能体排行榜」。实验显示，通用智能体无需任何环境特定调整即可实现与专用智能体相当的性能，证明通用智能体跨环境泛化能力的可行性。

- **Accelerating Diffusion via Hybrid Data-Pipeline Parallelism Based on Conditional Guidance Scheduling** `[无需训练]` `[扩散模型]` — [2602.21760](https://arxiv.org/abs/2602.21760) | [GitHub](https://github.com/kaist-dmlab/Hybridiff)
  > 本文提出一种混合并行框架，结合新颖的数据并行策略（条件分区）与最优流水线调度方法（自适应并行切换），以加速条件扩散模型推理。核心思路是将条件与无条件去噪路径作为新的数据分区视角，并根据两路径去噪差异自适应启用最优流水线并行。使用两块 NVIDIA RTX 3090 GPU，在 SDXL 和 SD3 上分别实现 2.31× 和 2.07× 的延迟降低，同时保持图像质量，验证了方法对 U-Net 和 DiT 架构的通用性，在高分辨率合成场景下优于现有方法。

- **MedCLIPSeg: Probabilistic Vision-Language Adaptation for Data-Efficient and Generalizable Medical Image Segmentation** `[VLM]` `[微调]` — [2602.20423](https://arxiv.org/abs/2602.20423) | [GitHub](https://github.com/HealthX-Lab/MedCLIPSeg)
  > 本文提出 MedCLIPSeg，一个将 CLIP 适配至医学图像分割的新框架，解决标注稀缺、解剖特征模糊和域偏移等挑战。该方法通过概率性跨模态注意力利用 patch 级 CLIP 嵌入，实现图像与文本 token 的双向交互并显式建模预测不确定性，配合软 patch 级对比损失提升语义学习。在跨 5 种成像模态、6 个器官的 16 个数据集上的实验表明，MedCLIPSeg 在准确性、效率和鲁棒性方面均优于先前方法，并提供可解释的不确定性图。

- **DLT-Corpus: A Large-Scale Text Collection for the Distributed Ledger Technology Domain** `[微调]` — [2602.22045](https://arxiv.org/abs/2602.22045) | [GitHub](https://github.com/dlt-science/DLT-Corpus)
  > 本文介绍 DLT-Corpus，迄今最大的分布式账本技术（DLT）领域专用文本集合，包含来自科学文献（37,440 篇论文）、美国专利（49,023 份）和社交媒体（2200 万条帖子）共 29.8 亿 token。通过分析技术涌现模式和市场-创新相关性，发现技术通常先出现于科学文献，再扩散至专利和社交媒体，印证了传统技术转移规律。此外，论文还发布了领域适配模型 LedgerBERT，在 DLT 专属命名实体识别任务上比 BERT-base 提升 23%。


## 2026年3月2日

- **dLLM: Simple Diffusion Language Modeling** `[微调]` `[扩散模型]` — [2602.22661](https://arxiv.org/abs/2602.22661) | [GitHub](https://github.com/ZHZisZZ/dllm)
  > dLLM 是一个开源统一框架，旨在标准化扩散语言模型（DLM）的核心组件，包括训练、推理与评估流程。现有扩散语言模型（如 LLaDA、Dream）的实现分散于各自代码库，缺乏统一规范，导致复现和扩展困难。dLLM 通过标准化流水线使用户能够复现、微调、部署和评估开源大型扩散语言模型，同时提供从 BERT 编码器或自回归语言模型转化为 DLM 的最小可复现配方，并公开了多个小型 DLM 的检查点，降低了扩散语言模型研究的门槛，加速未来相关工作的开展。

- **Compositional Generalization Requires Linear, Orthogonal Representations in Vision Embedding Models** `[无需训练]` — [2602.24264](https://arxiv.org/abs/2602.24264) | [GitHub](https://github.com/oshapio/necessary-compositionality)
  > 本文从理论上形式化了组合泛化所需的表示几何结构，证明若要在标准训练下实现对新组合的泛化，模型的表示必须满足三个条件：可分性、可迁移性和稳定性，由此推导出必要几何约束——表示须线性分解为各概念的正交分量。这为广泛观察到的「线性表示假说」提供了理论支撑：神经网络表示中的线性结构是组合泛化的必然结果。作者在 CLIP、SigLIP、DINO 等现代视觉模型上验证了这一预测，发现这些模型的表示确实呈现出部分线性因子化与低秩正交结构，且该结构程度与组合泛化性能正相关。

- **How to Take a Memorable Picture? Empowering Users with Actionable Feedback** `[VLM]` `[无需训练]` — [2602.21877](https://arxiv.org/abs/2602.21877) | [GitHub](https://github.com/laitifranz/MemCoach)
  > 本文提出 MemFeed 任务与 MemCoach 方法，旨在为用户拍摄时提供可操作的图像记忆性改善建议（如「强调面部表情」「将主体推至前景」）。MemCoach 基于多模态大语言模型（MLLM），无需训练，采用教师-学生引导策略，通过将模型内部激活对齐至教师模型从低记忆性到高记忆性样本学到的更具记忆性的模式来实现引导。论文还构建了 MemBench 数据集，包含序列对齐的连拍照片及记忆性评分标注。实验表明，MemCoach 相比多个零样本基线均有持续提升，证明记忆性不仅可以被预测，还可以被教导与指令化。

- **Accelerating Masked Image Generation by Learning Latent Controlled Dynamics** `[无需训练]` — [2602.23996](https://arxiv.org/abs/2602.23996) | [GitHub](https://github.com/Kaiwen-Zhu/MIGM-Shortcut)
  > 掩码图像生成模型（MIGM）因双向注意力的多步推理而效率受限。现有特征缓存方法在高加速比下存在较大近似误差。本文提出 MIGM-Shortcut，学习一个轻量化模型，综合利用历史特征与采样 token 来回归特征演化的平均速度场，从而更准确地预测未来特征。该方法被应用于两种代表性 MIGM 架构；在最先进的 Lumina-DiMOO 上，MIGM-Shortcut 实现了超过 4 倍的文本到图像生成加速，同时保持生成质量，显著推进了掩码图像生成的帕累托前沿。

- **Ref-Adv: Exploring MLLM Visual Reasoning in Referring Expression Tasks** `[VLM]` — [2602.23898](https://arxiv.org/abs/2602.23898) | [GitHub](https://github.com/dddraxxx/Ref-Adv)
  > 本文介绍 Ref-Adv，一个旨在抑制快捷路径的指代表达理解（REC）数据集，通过将语言上非平凡的表达与仅包含唯一标识目标所需信息的难干扰项配对构建而成，并标注了包含否定在内的推理类型。实验通过词序扰动和描述词删除充分性消融验证了求解 Ref-Adv 需要真正的推理能力。对大量多模态 LLM 的评估表明，尽管模型在 RefCOCO 系列上表现强劲，在 Ref-Adv 上却显著下降，揭示了当前 MLLM 在视觉推理与定位方面依赖快捷路径的局限。

- **DUET-VLM: Dual stage Unified Efficient Token reduction for VLM Training and Inference** `[VLM]` `[微调]` — [2602.18846](https://arxiv.org/abs/2602.18846) | [GitHub](https://github.com/AMD-AGI/DUET-VLM)
  > DUET-VLM 是一个即插即用的双阶段视觉 token 压缩框架，用于提升视觉语言模型（VLM）的训练和推理效率。第一阶段在视觉编码器输出上进行冗余感知压缩，生成信息保留的 token；第二阶段在语言主干中逐层进行文本引导的显著性 token 丢弃，渐进剪除信息量低的 token。在 LLaVA-1.5-7B 上，DUET-VLM 以减少 67% token 的代价保持超过 99% 的基线精度，在极端 89% 减少设置下仍保留 97% 精度，在多个评测任务上超越已有 SoTA token 压缩方法；集成到 Video-LLaVA-7B 后更以 53.1% token 减少超越原始基线。


## 2026年3月3日

- **OmniLottie: Generating Vector Animations via Parameterized Lottie Tokens** `[VLM]` `[无需训练]` — [2603.02138](https://arxiv.org/abs/2603.02138) | [GitHub](https://github.com/OpenVGLab/OmniLottie)
  > OmniLottie 是一个通用向量动画生成框架，支持从多模态指令生成高质量矢量动画。核心贡献在于设计了 Lottie Tokenizer，将 JSON 格式的 Lottie 动画文件转换为形状、动画函数和控制参数的结构化命令序列，消除了原始 JSON 中大量不变结构元数据的冗余，使预训练视觉语言模型能够高效处理向量动画生成任务。框架在预训练 VLM 基础上构建，支持多模态交互式指令输入，能够生成语义对齐的矢量动画。为推动该领域研究，作者同步发布了 MMLottie-2M 大规模数据集，包含专业设计的矢量动画及其文本和视觉标注。实验验证 OmniLottie 可生成符合多模态人类指令、视觉生动且语义准确的向量动画。

- **OpenAutoNLU: Open Source AutoML Library for NLU** `[微调]` — [2603.01824](https://arxiv.org/abs/2603.01824) | [GitHub](https://github.com/mts-ai/OpenAutoNLU)
  > OpenAutoNLU 是一个面向自然语言理解（NLU）任务的开源自动化机器学习库，覆盖文本分类和命名实体识别（NER）。其核心创新是「数据感知训练模式选择」机制，无需用户手动配置即可根据数据特性自动选择最优训练方案，有别于现有 AutoML 解决方案。库内还集成了数据质量诊断模块、可配置的分布外（OOD）检测功能，以及基于 LLM 的特性支持，整体通过极简低代码 API 提供。该库提供了完整的 Docker 部署方案，并有在线 Demo 可直接访问。作者在多个 NLU 任务上验证了其自动化流程的有效性，展示了无需专业配置也能获得竞争力结果的实用价值。

- **MMR-Life: Piecing Together Real-life Scenes for Multimodal Multi-image Reasoning** `[VLM]` — [2603.02024](https://arxiv.org/abs/2603.02024) | [GitHub](https://github.com/BugMakerzzz/MMR-Life)
  > MMR-Life 是一个面向真实场景的多模态多图推理评测集，旨在全面评估多模态大语言模型（MLLM）在真实生活场景中的推理能力。数据集包含 2,646 道多选题，基于 19,108 张真实场景图像构建，覆盖 7 种推理类型：溯因、类比、因果、演绎、归纳、空间和时间推理。与现有推理评测集不同，MMR-Life 不依赖特定领域专业知识，而是要求模型跨多图整合信息并运用多元推理能力。对 37 个先进模型的评测表明，该数据集极具挑战性，即使是 GPT-5 也仅达到 58% 准确率，且在不同推理类型间表现差异显著。研究还分析了思维长度、推理方法和推理类型等因素对 MLLM 性能的影响，为下一代多模态推理系统的评估与改进提供了基础。


## 2026年3月4日

- **Utonia: Toward One Encoder for All Point Clouds** `[VLM]` — [2603.03283](https://arxiv.org/abs/2603.03283) | [GitHub](https://github.com/Pointcept/Utonia)
  > Utonia 提出了一个统一的自监督点云 Transformer 编码器，能够跨越遥感、户外 LiDAR、室内 RGB-D 序列、物体级 CAD 模型和从 RGB 视频提取的点云等多个领域进行联合预训练。尽管各域的传感器几何、密度和先验差异显著，Utonia 仍能学习到一致的表征空间并跨域迁移。联合训练不仅提升了感知能力，还产生了单域训练中未出现的涌现行为。此外，Utonia 表征可以用于视觉-语言-动作策略和视觉-语言模型，分别在空间推理任务上取得了增益，迈向稀疏三维数据的基础模型。

- **BeyondSWE: Can Current Code Agent Survive Beyond Single-Repo Bug Fixing?** — [2603.03194](https://arxiv.org/abs/2603.03194) | [GitHub](https://github.com/AweAI-Team/BeyondSWE)
  > BeyondSWE 扩展了代码智能体的评估维度，沿「解决范围」和「知识范围」两个轴设计了包含 500 个真实实例的综合评估框架，涵盖跨仓库推理、领域专业化问题修复、依赖驱动迁移和完整仓库生成四类任务。实验表明，即使是前沿模型在整体成功率上也低于 45%，且没有单一模型能在所有任务类型上保持一致优势。论文还提出 SearchSWE 框架，将深度搜索与编码能力结合，探索外部知识对代码智能体的影响，发现搜索增强的收益并不稳定，有时甚至降低性能。

- **PRISM: Pushing the Frontier of Deep Think via Process Reward Model-Guided Inference** `[RL]` `[无需训练]` — [2603.02479](https://arxiv.org/abs/2603.02479) | [GitHub](https://github.com/Rituraj003/PRISM)
  > PRISM 针对「深度思考」方法中缺乏可靠正确性信号的瓶颈问题，引入了一个以过程奖励模型（PRM）为核心的功能性推理框架。通过在推理过程中利用 PRM 对中间步骤进行评估，PRISM 有效避免了群体增强时错误被放大、正确少数解被抑制的问题，从而实现更深层次的思考并提升计算效率。在复杂数学和科学推理任务上，PRISM 相比现有深度思考方法取得了显著提升，展示了过程监督信号在推理时扩展中的关键作用。

- **Code2Math: Can Your Code Agent Effectively Evolve Math Problems Through Exploration?** — [2603.03202](https://arxiv.org/abs/2603.03202) | [GitHub](https://github.com/TarferSoul/Code2Math)
  > Code2Math 研究代码智能体能否自主将已有数学问题演化为更复杂的变体，以缓解高质量难题稀缺的瓶颈。论文提出一个多智能体框架，在演化问题的同时验证可解性和难度提升。实验表明，给予足够的测试时探索，代码智能体能够合成结构上有别于原题且更具挑战性的可解新题，为高难度数学推理数据的自动化生成提供了可行路径。所有演化数据、示例和提示模板已开源。

- **Humans and LLMs Diverge on Probabilistic Inferences** — [2602.23546](https://arxiv.org/abs/2602.23546) | [GitHub](https://github.com/McGill-NLP/probabilistic-reasoning)
  > 本文提出 ProbCOPA，一个包含 210 道手工构造的概率推理题的数据集，评估模型在开放式、非确定性推断任务上的表现。研究发现，推理型 LLM 在这类任务上与人类判断存在系统性分歧：模型倾向于将非必然推断处理为确定性结论，而人类则更倾向于概率化推断。实验涵盖多个推理模型，通过与人类基准的比对揭示了当前 LLM 在概率推理上的本质局限，并分析了不同提示策略和思维链推理对结果的影响。

- **Surgical Post-Training: Cutting Errors, Keeping Knowledge** `[微调]` `[RL]` — [2603.01683](https://arxiv.org/abs/2603.01683) | [GitHub](https://github.com/Visual-AI/SPoT)
  > Surgical Post-Training（SPoT）旨在解决 LLM 后训练中效率与灾难性遗忘之间的权衡难题。论文从理论和实验两方面揭示了 DPO 奖励估计中的隐式正则化机制，并基于此设计了手术式后训练方法：通过精准识别并仅微调导致错误的参数子集，在显著减少计算开销的同时保留已有知识。在多个推理基准上，SPoT 相比全量后训练方法在遗忘和效率方面均取得了更优的平衡，验证了局部参数更新策略的有效性。

- **Spilled Energy in Large Language Models** `[无需训练]` — [2602.18671](https://arxiv.org/abs/2602.18671) | [GitHub](https://github.com/OmnAI-Lab/spilled-energy)
  > 本文将 LLM 最终层的 softmax 分类器重新解释为基于能量的模型（EBM），将序列到序列的概率链分解为多个相互作用的 EBM。通过在解码过程中追踪「能量溢出」现象，实证研究表明能量溢出与事实性错误、偏差和推理失败之间存在高度相关性。该方法能精准定位答案 token 并进行幻觉检测，无需额外训练，优于依赖语义不一致性检测的方法。实验在多个 LLM 和事实性问答任务上验证了能量溢出作为可靠幻觉预测器的有效性。

- **InfoPO: Information-Driven Policy Optimization for User-Centric Agents** `[RL]` — [2603.00656](https://arxiv.org/abs/2603.00656) | [GitHub](https://github.com/kfq20/InfoPO)
  > InfoPO 针对 LLM 智能体处理欠规格用户请求时的多轮交互优化问题，解决了基于轨迹级奖励的 GRPO 方法存在的信用分配问题和组内优势信号不足的缺陷。通过在细粒度层面识别高价值交互轮次，InfoPO 引入信息驱动的策略优化框架，能够针对性地学习何时主动获取信息、何时直接执行任务。在多个以用户为中心的智能体任务上，InfoPO 显著优于基线方法，在减少不必要澄清的同时提升了下游任务成功率。

- **CFG-Ctrl: Control-Based Classifier-Free Diffusion Guidance** `[无需训练]` `[扩散模型]` — [2603.03281](https://arxiv.org/abs/2603.03281) | [GitHub](https://github.com/hanyang-21/CFG-Ctrl)
  > CFG-Ctrl 将分类器自由引导（CFG）统一重新诠释为施加在一阶连续时间生成流上的控制，以条件-无条件差异作为误差信号调整速度场。从这一视角出发，标准 CFG 等价于增益固定的比例控制器（P-控制），而 CFG-Ctrl 进一步引入积分和微分项（PI/PD/PID 控制），动态调节引导强度。在 text-to-image 生成任务中，该方法在不改变模型结构的前提下提升了语义对齐质量和生成多样性，展示了控制论视角对扩散模型引导机制的统一解释力。

- **SciDER: Scientific Data-centric End-to-end Researcher** — [2603.01421](https://arxiv.org/abs/2603.01421) | [GitHub](https://github.com/leonardodalinky/SciDER)
  > SciDER 是一个以数据为中心的端到端自动化科研系统，旨在解决现有 LLM 科研智能体无法自主处理真实实验原始数据的瓶颈。系统通过多个专业化智能体协作解析和分析原始科学数据，结合具体数据生成假说和实验设计，并迭代执行实验以验证假说。与传统框架相比，SciDER 将数据处理、假说生成和实验执行整合进统一闭环，在多个科学发现任务上展示了更高的自动化程度和研究质量，推动了 LLM 辅助科学发现的前沿。

- **Towards Simulating Social Media Users with LLMs: Evaluating the Operational Validity of Conditioned Comment Prediction** — [2602.22752](https://arxiv.org/abs/2602.22752) | [GitHub](https://github.com/nsschw/Conditioned-Comment-Prediction)
  > 本文提出条件评论预测（CCP）任务，通过将模型生成输出与真实数字轨迹对比，严格评估 LLM 作为社交媒体用户模拟器的操作有效性。研究引入多维框架，系统分析当前 LLM 在模拟用户评论行为方面的能力与局限，揭示了模型输出与真实用户行为之间的显著差距。实验覆盖多个主流 LLM，结果表明现有模型仍难以可靠地捕捉真实用户的多样性和个体特征，为社会科学中的「硅基受试者」研究提供了基础验证框架。

- **DREAM: Where Visual Understanding Meets Text-to-Image Generation** `[VLM]` `[微调]` — [2603.02667](https://arxiv.org/abs/2603.02667) | [GitHub](https://github.com/chaoli-charlie/dream)
  > DREAM 在单一模型中统一优化判别式视觉表征学习和生成式 text-to-image 目标。其核心技术包括：训练阶段的「掩码预热」（从低掩码率渐进提升以建立对比对齐基础），以及「双流注意力」（将图像 token 路由至独立的理解和生成流）。这种设计使模型同时在表征质量和生成质量上达到强基线水平，打破了判别目标和生成目标之间的传统冲突，为多模态统一模型提供了新的技术路径。

- **ParEVO: Synthesizing Code for Irregular Data: High-Performance Parallelism through Agentic Evolution** — [2603.02510](https://arxiv.org/abs/2603.02510) | [GitHub](https://github.com/WildAlg/ParEVO)
  > ParEVO 针对不规则数据结构（稀疏图、非平衡树、非均匀网格）的高性能并行代码生成难题，提出了一种智能体进化框架。当前 LLM 在此类任务上往往生成存在竞争条件和死锁的错误代码，ParEVO 通过多智能体协作演化和验证机制迭代改进代码正确性与并行效率。实验表明，在充分探索后，ParEVO 能合成结构正确、高性能的并行代码，相比直接生成方法显著降低了错误率并提升了加速比，为不规则计算场景提供了可扩展的自动并行化路径。

- **LFPO: Likelihood-Free Policy Optimization for Masked Diffusion Models** `[RL]` `[微调]` `[扩散模型]` — [2603.01563](https://arxiv.org/abs/2603.01563) | [GitHub](https://github.com/kithib/LFPO)
  > LFPO 解决了将强化学习与可验证奖励（RLVR）范式应用于扩散大语言模型（dLLM）时精确似然难以计算的根本性障碍。现有方法不得不依赖高方差近似，LFPO 提出无需似然计算的策略优化方法，直接基于可验证奖励信号优化掩码扩散模型。在数学推理和代码生成任务上，LFPO 相比现有 dLLM 强化学习方法取得了显著提升，验证了无似然策略优化在离散扩散模型后训练中的可行性，为将 RLVR 的成功从自回归模型扩展到扩散模型提供了桥梁。

- **Conditioned Activation Transport for T2I Safety Steering** `[无需训练]` — [2603.03163](https://arxiv.org/abs/2603.03163) | [GitHub](https://github.com/NASK-AISafety/conditional-activation-transport)
  > 针对 text-to-image 模型生成不安全内容的问题，本文首先构建了 SafeSteerDataset——包含 2300 对高余弦相似度安全/不安全提示对的对比数据集，发现线性激活引导在良性提示下会显著降低图像质量。为此，提出条件激活传输（CAT）方法，通过最优传输将不安全激活条件映射到安全激活空间，实现精准的推理时安全干预。实验表明 CAT 在有效阻止不安全生成的同时，对良性提示的图像质量损伤极小，在安全性和生成质量的权衡上优于现有激活引导方法。

- **HateMirage: An Explainable Multi-Dimensional Dataset for Decoding Faux Hate and Subtle Online Abuse** — [2603.02684](https://arxiv.org/abs/2603.02684) | [GitHub](https://github.com/Sai-Kartheek-Reddy/HateMirage)
  > HateMirage 是一个新颖的「伪仇恨」评论数据集，专注于从虚假信息中涌现的隐性仇恨言论，填补了现有数据集主要覆盖显性毒性内容的空白。数据集提供多维度标注，包括仇恨类型、推理链和可解释性标签，旨在推进针对微妙在线虐待和伪装式仇恨的推理与可解释性研究。实验评估了多种 LLM 在检测此类细微仇恨言论上的能力，揭示了当前模型在理解隐性有害意图方面的局限，为更鲁棒的在线安全系统提供了数据基础。

- **Fast Matrix Multiplication in Small Formats: Discovering New Schemes with an Open-Source Flip Graph Framework** — [2603.02398](https://arxiv.org/abs/2603.02398) | [GitHub](https://github.com/dronperminov/ternary_flip_graph)
  > 本文开源了一个用于发现快速矩阵乘法方案的 C++ 框架，基于翻转图（flip graph）方法，支持二进制（Z₂）、模三元（Z₃）和整数三元（Z_T = {-1,0,1}）多种系数环，并实现了固定维度和元维度搜索算子。通过位级编码和 OpenMP 并行化，框架可在普通硬件上进行大规模探索，覆盖 680 种小格式矩阵乘法方案。实验发现了多个具有改进乘法复杂度的新方案，证明了翻转图方法结合高效工程实现在矩阵乘法算法发现中的实用价值。

- **Words & Weights: Streamlining Multi-Turn Interactions via Co-Adaptation** `[微调]` — [2603.01375](https://arxiv.org/abs/2603.01375) | [GitHub](https://github.com/kithib/ROSA2)
  > ROSA2 提出「测试时策略适应」（T2PAM）框架，同时优化提示（文字）和权重两个维度来适配多轮交互中的动态用户需求。现有方法要么仅优化提示工程，要么仅进行测试时训练，而 ROSA2 指出交互失败源于歧义和能力不足的耦合，需要双轴协同优化。通过在推理时动态协调指令精化和权重调整，ROSA2 在多轮对话适应任务上显著优于单轴基线，验证了提示-权重协同适应在处理多轮动态用户需求中的有效性。

- **GroupGPT: A Token-efficient and Privacy-preserving Agentic Framework for Multi-User Chat Assistant** `[微调]` — [2603.01059](https://arxiv.org/abs/2603.01059) | [GitHub](https://github.com/Eliot-Shen/GroupGPT)
  > GroupGPT 针对多用户群聊场景，提出一个兼顾 token 效率和隐私保护的智能体框架。现有系统通常将 LLM 同时用于推理和生成，导致 token 消耗高、可扩展性差且存在隐私风险。GroupGPT 设计了专用的轻量推理模块判断何时介入，配合隐私保护机制避免泄露用户个人信息，并通过训练任务使模型能主动、准确地在复杂演化的多用户语境中插话。实验表明，GroupGPT 相比现有多用户对话系统在介入准确性和 token 效率上均取得了显著提升。

- **SGDC: Structurally-Guided Dynamic Convolution for Medical Image Segmentation** — [2602.23496](https://arxiv.org/abs/2602.23496) | [GitHub](https://github.com/solstice0621/SGDC)
  > SGDC 针对医学图像分割中主流动态卷积通过平均池化生成核权重导致高频空间细节丢失、预测过平滑的问题，提出结构引导的动态卷积方法。通过引入结构敏感的核生成机制，保留局部高频细节，在生成动态卷积核时保持对细粒度临床结构的感知能力。在多个医学图像分割数据集上，SGDC 相比标准动态卷积基线显著提升了精细结构的分割保真度，验证了结构引导机制在空间自适应卷积中的重要性。

- **Transform-Invariant Generative Ray Path Sampling for Efficient Radio Propagation Modeling** — [2603.01655](https://arxiv.org/abs/2603.01655) | [GitHub](https://github.com/jeertmans/sampling-paths)
  > 本文针对射线追踪在无线传播建模中指数级计算复杂度的瓶颈，提出变换不变生成式射线路径采样方法。传统方法候选路径数随物体数量指数增长，而本方法通过生成模型直接采样高概率传播路径，并利用变换不变性降低所需路径候选数量。实验表明，相比传统射线追踪工具，该方法在保持精度的同时大幅降低计算开销，为大规模或实时无线传播仿真提供了可行的深度学习路径。

- **Multi-Domain Riemannian Graph Gluing for Building Graph Foundation Models** — [2603.00618](https://arxiv.org/abs/2603.00618) | [GitHub](https://github.com/RiemannGraph/GraphGlue)
  > 本文提出黎曼图粘合（Graph Gluing）框架，解决多域图预训练中知识跨域整合与迁移的理论问题。现有图基础模型预训练方法缺乏对跨域知识如何整合的清晰解释，本文通过重新审视预训练与域适应之间的一致性和可迁移性，在黎曼几何空间中构建统一的理论框架，实现多域图知识的「粘合」。在多个图学习任务和域上，GraphGlue 相比现有多域图预训练方法取得了更优的迁移学习性能，为构建通用图基础模型提供了有理论保证的技术路径。

## 2026年3月5日

- **MemSifter: Offloading LLM Memory Retrieval via Outcome-Driven Proxy Reasoning** `[RL]` `[MeM]` — [2603.03379](https://arxiv.org/abs/2603.03379) | [GitHub](https://github.com/plageon/MemSifter)
  > MemSifter 提出了一种将记忆检索任务卸载到小型代理模型的新框架，解决大语言模型在长期任务中记忆管理的效率与准确性权衡难题。核心创新是为代理模型引入记忆专用强化学习训练范式：基于工作LLM的实际任务完成情况设计任务结果导向奖励函数，通过多次交互衡量检索记忆的真实贡献，并采用阶梯递减贡献区分检索排名。同时结合课程学习和模型合并技术提升性能。在包括Deep Research在内的8个LLM记忆基准测试上，MemSifter达到或超越现有最优方法的检索精度和任务完成率，并已开源模型权重、代码和训练数据。

- **V_1: Unifying Generation and Self-Verification for Parallel Reasoners** `[RL]` `[无需训练]` — [2603.04304](https://arxiv.org/abs/2603.04304) | [GitHub](https://github.com/HarmanDotpy/pairwise-self-verification)
  > V_1 是将生成与自我验证统一于并行推理器的框架，针对测试时扩展中验证瓶颈问题提出解法。核心洞察是模型在两两对比验证上远强于标量评分，引入基于锦标赛排名的不确定性引导算法V_1-Infer，动态为最不确定的候选对分配验证算力；V_1-PairRL通过强化学习联合训练单一模型同时作为生成器和成对自我验证器。在代码生成（LiveCodeBench、SWE-Bench）和数学推理（AIME、HMMT）上，V_1-Infer相比逐点验证提升Pass@1最高10%；V_1-PairRL相比标准RL实现7-9%测试时扩展增益，基础Pass@1提升最高8.7%。

- **AgilePruner: An Empirical Study of Attention and Diversity for Adaptive Visual Token Pruning in Large Vision-Language Models** `[VLM]` `[无需训练]` — [2603.01236](https://arxiv.org/abs/2603.01236) | [GitHub](https://github.com/cvsp-lab/AgilePruner)
  > AgilePruner 针对大型视觉语言模型的视觉token剪枝策略进行深度实证分析。通过有效秩（erank）衡量特征多样性、注意力分数熵衡量注意力机制，揭示两大关键洞见：多样性导向剪枝实际保留的特征多样性远低于预期，且CHAIR评估表明其保留多样性与更高幻觉频率相关；注意力方法在视觉证据集中的简单图像上更有效，多样性方法则更擅长特征分散的复杂图像。基于此提出将图像感知调整融入混合剪枝策略，设计的自适应剪枝机制在标准评测和幻觉评估上均表现出稳健的性能提升。

- **BeamPERL: Parameter-Efficient RL with Verifiable Rewards Specializes Compact LLMs for Structured Beam Mechanics Reasoning** `[RL]` — [2603.04124](https://arxiv.org/abs/2603.04124) | [GitHub](https://github.com/lamm-mit/BeamPERL)
  > BeamPERL 研究参数高效RLVR能否教会小型语言模型进行物理推理。以梁静力学工程问题为场景，对1.5B参数模型使用来自符号求解器的二元可验证奖励训练，无需教师推理轨迹。最优检查点Pass@1相比基础模型提升66.7%。然而习得的能力呈各向异性：可泛化到组合变化（更多载荷），但在需要相同平衡方程的拓扑变化（移动支撑）下失败。研究揭示结果级对齐的关键局限：精确物理奖励信号仅诱导程序性解题模板而非真正内化控制方程，提示需结合结构化推理脚手架才能超越模板匹配。

- **HDINO: A Concise and Efficient Open-Vocabulary Detector** `[VLM]` — [2603.02924](https://arxiv.org/abs/2603.02924) | [GitHub](https://github.com/HaoZ416/HDINO)
  > HDINO 提出简洁高效的开放词汇目标检测方法，消除对人工标注细粒度训练数据和逐层跨模态特征提取的依赖。基于DINO模型的两阶段训练策略：第一阶段通过一对多语义对齐机制（O2M）将噪声样本视为额外正例，配合难样本加权分类损失促进视觉-语言对齐；第二阶段用轻量特征融合模块增强对语言语义的敏感性。HDINO-T仅用220万图片在COCO达49.2 mAP，超越使用540万图片训练的Grounding DINO-T（+0.8 mAP）；微调后HDINO-T和HDINO-L分别达56.4和59.2 mAP。

## 2026年3月6日

- **MOOSE-Star: Unlocking Tractable Training for Scientific Discovery by Breaking the Complexity Barrier** `[无需训练]` — [2603.03756](https://arxiv.org/abs/2603.03756) | [GitHub](https://github.com/ZonglinY/MOOSE-Star)
  > MOOSE-Star 针对科学发现中直接训练假设生成过程P(h|b)在数学上不可行（组合复杂度O(N^k)）的问题，提出将复杂度从指数降至对数O(log N)的统一框架。核心方法包含：基于发现概率方程分解子任务进行训练；动机引导层次化搜索实现对数级检索并剪枝无关子空间；有界组合增强对检索噪声的鲁棒性。同时发布包含108,717篇分解论文的TOMATO-Star训练数据集（耗费38,400 GPU小时）。实验表明暴力采样遭遇「复杂度墙」，而MOOSE-Star展现持续的测试时扩展能力，为LLM驱动的科学发现提供可行训练路径。

- **SkillNet: Create, Evaluate, and Connect AI Skills** `[MeM]` — [2603.04448](https://arxiv.org/abs/2603.04448) | [GitHub](https://github.com/zjunlp/SkillNet)
  > SkillNet 是一个面向AI Agent技能系统性积累与迁移的开放基础设施，解决Agent因缺乏技能统一沉淀机制而「重复造轮子」的问题。基于统一本体论组织技能，支持从异构来源创建技能、建立丰富关联关系，并从安全性、完整性、可执行性、可维护性和成本意识五个维度进行多维评估。平台集成超过20万技能仓库、交互平台和Python工具包。在ALFWorld、WebShop和ScienceWorld上的评估显示，SkillNet将Agent平均奖励提升40%，执行步骤减少30%。

- **DARE: Aligning LLM Agents with the R Statistical Ecosystem via Distribution-Aware Retrieval** — [2603.04743](https://arxiv.org/abs/2603.04743) | [GitHub](https://github.com/AMA-CMFAI/DARE)
  > DARE（分布感知检索嵌入）提出将数据分布信息融入函数表示的轻量化即插即用检索模型，解决LLM Agent在R包检索中忽略数据分布导致匹配次优的问题。主要贡献包括：RPKB——从8,191个高质量CRAN包构建的R包知识库；DARE——融合分布特征与函数元数据的嵌入模型；RCodingAgent——面向R统计生态的LLM代码生成Agent。实验中DARE在包检索NDCG@10达93.47%，比最优开源嵌入模型高出最多17%，参数量显著更少，集成DARE的RCodingAgent在下游统计分析任务中取得显著提升。

- **AgentVista: Evaluating Multimodal Agents in Ultra-Challenging Realistic Visual Scenarios** `[VLM]` — [2602.23166](https://arxiv.org/abs/2602.23166) | [GitHub](https://github.com/hkust-nlp/AgentVista)
  > AgentVista 为通用多模态Agent构建了一个覆盖7类25个子领域的高难度评估集，将真实细节丰富的视觉场景与自然混合工具使用配对。任务要求跨模态长时程工具交互，包括网页搜索、图像搜索、页面导航及图像处理和通用编程的代码操作。对最先进模型的综合评估揭示了其在长时程多模态工具使用上的显著差距——表现最好的Gemini-3-Pro with tools整体准确率仅27.3%，难题可能需要超过25轮工具调用。

- **Large Multimodal Models as General In-Context Classifiers** `[VLM]` `[无需训练]` — [2602.23229](https://arxiv.org/abs/2602.23229) | [GitHub](https://github.com/marco-garosi/CIRCLE)
  > 本文重新审视大型多模态模型（LMM）在分类任务中的潜力，提出LMM凭借上下文学习能力可媲美甚至超越CLIP类对比VLM。研究发现：LMM零样本分类性能低于CLIP，但提供少量上下文示例后，LMM可匹配或超越带缓存适配器的对比VLM。针对开放世界分类中不完美上下文信息导致LMM表现退化的问题，提出CIRCLE——一种无需训练的方法，通过为上下文示例分配伪标签并迭代精炼来克服这一局限。广泛实验证明CIRCLE在开放世界分类上建立了稳健基线，凸显LMM作为统一分类器的潜力。

- **Towards Multimodal Lifelong Understanding: A Dataset and Agentic Baseline** `[VLM]` `[MeM]` — [2603.05484](https://arxiv.org/abs/2603.05484) | [GitHub](https://github.com/cg1177/Recursive-Multimodal-Agent)
  > 本文引入MM-Lifelong数据集，专为多模态终身理解设计，包含181.1小时真实日常生活影像，按Day、Week、Month三个时间尺度组织，捕捉不同时间密度的内容。评估揭示现有方法两大关键失败模式：端到端多模态LLM因上下文饱和遭遇工作记忆瓶颈，代理基线则在稀疏月级时间线中发生全局定位崩溃。为此提出递归多模态Agent（ReMA），采用动态记忆管理迭代更新递归信念状态，显著优于现有方法。数据集还设计了隔离时间和领域偏差的划分方式，为未来研究提供严格基础。

- **Truncated Step-Level Sampling with Process Rewards for Retrieval-Augmented Reasoning** `[RL]` `[长文本]` — [2602.23440](https://arxiv.org/abs/2602.23440) | [GitHub](https://github.com/algoprog/SLATE)
  > SLATE 框架针对RAG推理中强化学习训练的信用分配难题提出解决方案。现有方法仅在完整轨迹末提供稀疏结果奖励，无法归因个体推理和检索决策。SLATE基于两个互补思想：截断步级采样，生成共享公共前缀而仅在下一步不同的k条轨迹，理论证明相较完整轨迹采样可将优势估计方差降低最多T倍；LLM-as-judge密集奖励，取代启发式评分，对每个推理步、搜索查询和答案进行质量评估。在7个QA基准上的实验证实SLATE持续优于稀疏奖励和过程奖励基线，在更难的多跳任务和小模型上增益最大。

## 2026年3月8日

- **FlashPrefill: Instantaneous Pattern Discovery and Thresholding for Ultra-Fast Long-Context Prefilling** `[长文本]` `[无需训练]` — [2603.06199](https://arxiv.org/abs/2603.06199) | [GitHub](https://github.com/qhfan/FlashPrefill)
  > FlashPrefill 提出了一种超快速长上下文预填充框架，通过即时模式发现与动态阈值化机制解决注意力的二次复杂度瓶颈。核心方法包括：快速块搜索技术同时定位动态垂直、斜线及块稀疏注意力模式；动态阈值机制绕过排序或累积注意力分数的高昂开销，消除长尾分布以增强稀疏性。实验表明，FlashPrefill 在 256K 序列上实现了前所未有的 27.78 倍加速，即使在 4K 上下文长度下也保持 1.71 倍加速，展现出在不同序列规模下的强健性与实用价值，同时不损失任务性能。

## 2026年3月9日

- **Penguin-VL: Exploring the Efficiency Limits of VLM with LLM-based Vision Encoders** `[VLM]` `[微调]` — [2603.06569](https://arxiv.org/abs/2603.06569) | [GitHub](https://github.com/tencent-ailab/Penguin-VL)
  > Penguin-VL 挑战了主流 VLM 必须依赖 CLIP/SigLIP 等对比预训练视觉编码器的惯例，转而使用纯文本 LLM 初始化的视觉编码器。研究发现，对比学习优化的判别目标会强制施加粗粒度类别级别不变性，压制精细视觉线索。Penguin-Encoder 在多模态理解中解锁了更高的视觉保真度与数据效率。在紧凑型 2B/8B 参数规模下，Penguin-VL 在数学推理上媲美 Qwen3-VL，在文档理解、视觉知识和多视角视频理解上超越之。消融实验表明改善视觉表示而非扩大模型规模才是性能的主要驱动力。

- **BandPO: Bridging Trust Regions and Ratio Clipping via Probability-Aware Bounds for LLM Reinforcement Learning** `[RL]` — [2603.04918](https://arxiv.org/abs/2603.04918) | [GitHub](https://github.com/OpenMOSS/BandPO)
  > BandPO 针对大语言模型强化学习训练中 PPO 固定裁剪边界的关键瓶颈进行改进：固定边界严格限制低概率动作的上行更新余量，不成比例地压制高优势尾部策略并引发快速熵崩溃。BandPO 用 Band 算子替换标准裁剪，将 f-散度定义的信任域投影到动态的概率感知裁剪区间。理论分析证明 Band 有效解决了探索瓶颈，其映射被构造为凸优化问题并给出特定散度的闭式解。在多种模型和数据集上的大量实验表明，BandPO 持续优于标准裁剪和 Clip-Higher，同时稳健缓解熵崩溃。

- **Progressive Residual Warmup for Language Model Pretraining** — [2603.05369](https://arxiv.org/abs/2603.05369) | [GitHub](https://github.com/dandingsky/ProRes)
  > ProRes（渐进残差预热）为语言模型预训练提出了"早层先学"哲学：对每层的残差连接乘以标量，该标量从 0 逐渐预热至 1，深层比浅层需要更长的预热步数。这使得深层等待浅层进入更稳定的学习模式后再开始贡献学习。通过跨越不同模型规模、归一化方式和初始化方案的预训练实验验证，ProRes 不仅稳定了预训练过程，还引入了独特的优化轨迹，带来更快的收敛速度、更强的泛化能力和更好的下游任务性能。

## 2026年3月10日

- **Lost in Stories: Consistency Bugs in Long Story Generation by LLMs** `[长文本]` — [2603.05890](https://arxiv.org/abs/2603.05890) | [GitHub](https://github.com/Picrew/ConStory-Bench)
  > 本文研究了大语言模型在长篇故事生成中维护叙事一致性的能力。研究提出 ConStory-Bench，含 2000 个提示的评测集，覆盖四种任务场景，定义了 5 类误差、19 个细粒度子类型的分类体系。同时开发了 ConStory-Checker 自动化流水线，检测矛盾并在文本证据中定位每个判断。通过对多种 LLM 的五大研究问题评估发现：一致性错误在事实和时间维度最为常见，倾向出现在叙事中段，发生在 token 级熵更高的文本段落，为改进长篇叙事生成中的一致性提供了方向性指导。

- **LoGeR: Long-Context Geometric Reconstruction with Hybrid Memory** `[长文本]` `[无需训练]` — [2603.03269](https://arxiv.org/abs/2603.03269) | [GitHub](https://github.com/Junyi42/LoGeR)
  > LoGeR（长上下文几何重建）提出了一种将稠密重建扩展至超长序列的新架构，无需后优化。通过分块处理视频流并利用双向先验进行高保真块内推理，LoGeR 以混合记忆模块解决跨块边界的一致性挑战：参数化的测试时训练（TTT）记忆锚定全局坐标系防止尺度漂移，非参数化的滑动窗口注意力（SWA）保留未压缩上下文以实现高精度邻近对齐。训练于 128 帧序列，推理可泛化至数千帧。在含最长 19k 帧序列的数据集上，LoGeR 将 KITTI ATE 降低超过 74%，实现跨前所未有长度的全局一致重建。

- **CARE-Edit: Condition-Aware Routing of Experts for Contextual Image Editing** `[无需训练]` — [2603.08589](https://arxiv.org/abs/2603.08589) | [GitHub](https://github.com/CARE-Edit/Code)
  > CARE-Edit 提出了条件感知专家路由机制，解决统一扩散编辑器因使用固定共享主干导致的任务干扰和多条件冲突问题。核心设计是轻量级潜在注意力路由器，根据多模态条件和扩散时间步将编码扩散 token 动态分配给文本、掩码、参考和基础四类专家。稀疏 top-K 路由动态分配计算至最相关专家；潜在混合模块融合专家输出整合语义、空间和风格信息。在擦除、替换、文本驱动编辑和风格迁移等任务上验证了 CARE-Edit 的优越性能。

- **CoCo: Code as CoT for Text-to-Image Preview and Rare Concept Generation** `[VLM]` `[微调]` — [2603.08652](https://arxiv.org/abs/2603.08652) | [GitHub](https://github.com/micky-li-hd/CoCo)
  > CoCo（Code-as-CoT）提出以可执行代码作为链式思维（CoT）推理的载体，替代抽象自然语言规划，为文本到图像生成实现精确且可验证的中间规划。给定文本提示，CoCo 首先生成指定场景结构布局的可执行代码，在沙箱环境中渲染确定性草稿图像，随后通过精细图像编辑优化为最终高保真结果。构建了包含结构化草稿-最终图像对的 CoCo-10K 数据集支持训练。在 StructT2IBench、OneIG-Bench 和 LongText-Bench 上，CoCo 分别取得了 +68.83%、+54.8% 和 +41.23% 的提升。

## 2026年3月11日

- **MM-Zero: Self-Evolving Multi-Model Vision Language Models From Zero Data** `[RL]` `[VLM]` — [2603.09206](https://arxiv.org/abs/2603.09206) | [GitHub](https://github.com/zli12321/MM-Zero)
  > MM-Zero 提出了首个基于强化学习的零数据 VLM 自演化框架。与以往双角色（提问者+求解者）设置不同，MM-Zero 引入三角色训练框架：Proposer 生成抽象视觉概念并提问，Coder 将概念转为可执行代码渲染图像，Solver 对生成内容进行多模态推理。三个角色从同一基础模型初始化，使用 GRPO 训练，奖励机制融合了执行反馈、视觉验证和难度平衡。实验表明 MM-Zero 在多项多模态推理基准上显著提升性能，建立了可扩展的多模型自演化路径。

- **Omni-Diffusion: Unified Multimodal Understanding and Generation with Masked Discrete Diffusion** `[VLM]` `[扩散模型]` — [2603.06577](https://arxiv.org/abs/2603.06577) | [GitHub](https://github.com/VITA-MLLM/Omni-Diffusion)
  > Omni-Diffusion 是首个完全基于掩码离散扩散模型构建的任意模态到任意模态多模态语言模型，统一了文本、语音和图像的理解与生成。该模型采用统一的掩码离散扩散架构直接建模多模态离散 token 的联合分布，支持双模态及更复杂的多模态任务。与主流自回归 MLLM 相比，Omni-Diffusion 探索了离散扩散作为多模态基础模型骨干的可行性，在多项多模态基准上达到同等甚至更优的性能。

- **InternVL-U: Democratizing Unified Multimodal Models for Understanding, Reasoning, Generation and Editing** `[VLM]` — [2603.09877](https://arxiv.org/abs/2603.09877) | [GitHub](https://github.com/OpenGVLab/InternVL-U)
  > InternVL-U 是一个轻量级 4B 参数统一多模态模型，融合了理解、推理、生成与编辑能力。模型遵循统一上下文建模和模态特定模块化设计原则，将先进 MLLM 与 MMDiT 视觉生成头结合。通过面向高语义密度任务（如文本渲染、科学推理）的数据合成流程，并以 Chain-of-Thought 为推理中心范式对齐用户意图与生成细节。实验表明，尽管仅有 4B 参数，InternVL-U 在生成和编辑任务上一致超越参数量超其 3 倍的统一模型（如 BAGEL-14B）。

- **Test-Driven AI Agent Definition (TDAD): Compiling Tool-Using Agents from Behavioral Specifications** — [2603.08806](https://arxiv.org/abs/2603.08806) | [GitHub](https://github.com/f-labs-io/tdad-paper-code)
  > TDAD（测试驱动 AI Agent 定义）将 Agent 提示视为可编译的制品：工程师提供行为规范，编码 Agent 将其转化为可执行测试，第二个编码 Agent 迭代优化提示直至测试通过。为防止规范博弈，TDAD 引入三机制：可见/隐藏测试分割、语义变异测试以及规范演化场景。在 SpecSuite-Core 基准上，TDAD 在 24 次独立试验中实现 92% 编译成功率，平均隐藏测试通过率 97%，变异得分 86-100%，具备 97% 回归安全性。

- **Decoupling Reasoning and Confidence: Resurrecting Calibration in Reinforcement Learning from Verifiable Rewards** `[RL]` — [2603.09117](https://arxiv.org/abs/2603.09117) | [GitHub](https://github.com/icip-cas/DCPO)
  > RLVR 在显著提升 LLM 推理能力的同时引发了严重的校准退化问题——模型对错误答案过度自信。现有方法将校准目标直接嵌入优化目标，但理论分析表明准确率最大化与校准误差最小化之间存在根本性梯度冲突。为此，本文提出 DCPO，通过系统解耦推理与置信度目标来解决这一矛盾。大量实验表明 DCPO 在保持与 GRPO 相当的准确率的同时，实现了最佳的校准性能，显著缓解了过度自信问题。

- **Reward Prediction with Factorized World States** `[无需训练]` — [2603.09400](https://arxiv.org/abs/2603.09400) | [GitHub](https://github.com/yijunshens/StateFactory)
  > 本文研究如何仅凭结构化世界状态表示实现跨域精确奖励预测。提出 StateFactory，一种将非结构化观测转化为层次对象-属性结构的因子化表示方法，利用语言模型构建层次对象描述，将当前状态与目标状态的语义相似度作为奖励估计。在 RewardPrediction 基准上，StateFactory 零样本结果超越 VLWM-critic 和 LLM-as-a-Judge，在 AlfWorld 和 ScienceWorld 上规划成功率分别提升 +21.64% 和 +12.40%。

- **ReflexiCoder: Teaching Large Language Models to Self-Reflect on Generated Code and Self-Correct It via Reinforcement Learning** `[RL]` — [2603.05863](https://arxiv.org/abs/2603.05863) | [GitHub](https://github.com/juyongjiang/ReflexiCoder)
  > ReflexiCoder 提出一种强化学习框架，将结构化推理轨迹（初始生成、错误感知反思、自我纠正）内化到模型权重中，使 LLM 在推理时无需外部 Oracle 即可自主反思和修正代码。采用 RL-zero 训练范式和细粒度奖励函数优化整个反思-纠正轨迹。ReflexiCoder-8B 在 HumanEval、MBPP、BigCodeBench、LiveCodeBench、CodeForces 等 7 个基准上达到 1.5B-14B 开源模型的 SOTA，单次尝试媲美 GPT-5.1，且推理计算开销减少约 40%。

- **Multi-Head Low-Rank Attention** `[长文本]` — [2603.02188](https://arxiv.org/abs/2603.02188) | [GitHub](https://github.com/SongtaoLiu0823/MLRA)
  > 多头低秩注意力（MLRA）针对 MLA（多头潜在注意力）在分布式解码中的 Tensor Parallelism 分片瓶颈问题，通过支持可分区的潜在状态来实现高效 4 路 TP 解码。MLA 的单一潜在头无法分片，导致每个设备需冗余加载完整 KV 缓存；MLRA 则引入可分区多头低秩状态解决这一问题。大量实验证明 MLRA 在困惑度和下游任务上达到最优，相比 MLA 实现 2.8 倍解码加速，有效提升长文本推理效率。

- **BiCLIP: Domain Canonicalization via Structured Geometric Transformation** `[无需训练]` `[VLM]` — [2603.08942](https://arxiv.org/abs/2603.08942) | [GitHub](https://github.com/QuantitativeImagingLaboratory/BilinearCLIP)
  > BiCLIP 提出一种基于结构化几何变换的领域规范化框架，用于将视觉语言模型适配到专业领域。基于独立训练的 VLM 之间存在规范变换的理论洞察，BiCLIP 假设不同领域的图像特征可通过少量锚点估计的规范化几何变换对齐。BiCLIP 对多模态特征施加有针对性的变换以增强跨模态对齐，参数极少。在 11 个标准基准（含 EuroSAT、DTD、FGVCAircraft）上，BiCLIP 持续达到最优的小样本分类结果，并通过分析所学变换的正交性验证了几何结构对齐是领域适应的关键。

- **Beyond Test-Time Training: Learning to Reason via Hardware-Efficient Optimal Control** `[无需训练]` — [2603.09221](https://arxiv.org/abs/2603.09221) | [GitHub](https://github.com/VITA-Group/TTC-Net)
  > TTC（测试时控制）将推理建模为最优控制问题，引入 Test-Time Control 层在推理时对潜在状态执行有限时域 LQR 规划，在预测前完成规划，并在神经架构内表示价值函数。通过辛分解推导硬件高效 LQR 求解器，以并行化实现最小开销。TTC 层作为适配器集成到预训练 LLM，在 MATH-500 上提升数学推理性能高达 +27.8%，在 AMC 和 AIME 上实现 2-3 倍 Pass@8 改善，展示了将最优控制嵌入架构作为推理机制的有效性与可扩展性。

- **TALON: Test-time Adaptive Learning for On-the-Fly Category Discovery** `[无需训练]` — [2603.08075](https://arxiv.org/abs/2603.08075) | [GitHub](https://github.com/ynanwu/TALON)
  > TALON 提出一种用于在线类别发现的测试时自适应学习框架，在识别已知类别同时从无标签在线流中发现新类别。与现有冻结特征提取器的哈希方法不同，TALON 包含语义感知原型更新（动态精化类原型）和稳定的测试时编码器更新（将新信息直接融入参数空间）两种互补策略，使模型能持续扩充知识库。离线阶段还引入 margin-aware logit 校准以扩大类间间隔、提升类内紧凑性。在标准 OCD 基准上，TALON 显著超越现有哈希方法，在新类准确率上取得显著提升。

## 2026年3月12日

- **OpenClaw-RL: Train Any Agent Simply by Talking** `[RL]` — [2603.10165](https://arxiv.org/abs/2603.10165) | [GitHub](https://github.com/Gen-Verse/OpenClaw-RL)
  > OpenClaw-RL 是一个通用 Agent RL 训练框架，核心观察是每次 Agent 交互产生的"下一状态信号"（用户回复、工具输出、终端/GUI 状态变化）是普适的在线学习来源。框架将下一状态信号分为评估信号（通过 PRM 裁判提取标量奖励）和指令信号（通过 Hindsight-Guided On-Policy Distillation 提取 token 级方向性监督），比纯标量奖励更丰富。异步设计使模型服务、PRM 评判和训练器更新并行进行，支持对话、终端、GUI、SWE 和工具调用等多类型交互的统一策略训练。

- **In-Context Reinforcement Learning for Tool Use in Large Language Models** `[RL]` — [2603.08068](https://arxiv.org/abs/2603.08068) | [GitHub](https://github.com/applese233/ICRL)
  > ICRL（上下文强化学习）提出纯 RL 框架，无需 SFT 冷启动即可训练 LLM 使用外部工具（Python 解释器、搜索引擎等）。核心方法：在 RL rollout 阶段引入 few-shot 上下文示例教导模型调用工具，随训练进行逐步减少示例数量，最终过渡到零样本工具调用。这一渐进式训练策略消除了大量有标注 SFT 数据的需求。在多个推理和工具使用基准上，ICRL 达到 SOTA 性能，证明其作为传统 SFT 流程可扩展、数据高效替代方案的有效性。

- **RetroAgent: From Solving to Evolving via Retrospective Dual Intrinsic Feedback** `[RL]` `[MeM]` — [2603.08561](https://arxiv.org/abs/2603.08561) | [GitHub](https://github.com/zhangxy-2019/RetroAgent)
  > RetroAgent 是一个在线 RL 框架，通过回溯自反思机制使 Agent 不仅能解题更能持续进化。框架产生双重内在反馈：数值内在反馈追踪相对先前尝试的子任务增量完成度；语言内在反馈将可复用的经验蒸馏为记忆缓冲区，通过 SimUtil-UCB 策略（平衡相关性、有效性、探索性）检索利用。在 ALFWorld、WebShop、Sokoban、MineSweeper 四类 Agent 任务上，分别超越 GRPO 训练 Agent +18.3%、+15.4%、+27.1%、+8.9%，展示了强泛化性与测试时自适应能力。

- **CodePercept: Code-Grounded Visual STEM Perception for MLLMs** `[微调]` `[VLM]` — [2603.10757](https://arxiv.org/abs/2603.10757) | [GitHub](https://github.com/TongkunGuan/Qwen-CodePercept)
  > CodePercept 通过系统性缩放分析发现：对于 MLLM 的 STEM 视觉推理，感知缩放的效益持续优于推理缩放，揭示感知才是限制当前能力的核心瓶颈。为此，将代码作为强大感知媒介，构建 ICC-1M 数据集（100 万图像-描述-代码三元组），通过代码基础字幕生成和 STEM 图像到代码翻译两种互补方法增强感知。同时引入 STEM2Code-Eval 新基准，要求模型通过生成图像重建代码进行全面视觉理解评估，提供确定性、可验证的评估。

- **Prism-Δ: Differential Subspace Steering for Prompt Highlighting in Large Language Models** `[无需训练]` — [2603.10705](https://arxiv.org/abs/2603.10705) | [GitHub](https://github.com/YuyaoGe/PRISM-DELTA)
  > PRISM-Δ 是一种提示高亮方法，使 LLM 在生成时优先关注用户指定的文本片段。核心思路是分解正负交叉协方差矩阵的差值以最大化判别能量、消除共享方向，每个注意力头获得连续 softplus 重要性权重（弱但有用的头以降低强度贡献），并扩展到 Value 表示以捕获内容通道信号。在 4 个基准、5 个模型上，PRISM-Δ 在 20 个配置中的 19 个匹配或超越最佳现有方法，相对增益最高 +10.6%，流畅度损失减半，长文本检索场景相对增益最高 +4.8%。

- **Bootstrapping Exploration with Group-Level Natural Language Feedback in Reinforcement Learning** `[RL]` — [2603.04597](https://arxiv.org/abs/2603.04597) | [GitHub](https://github.com/LuckyyySTA/GOLF)
  > GOLF 提出了一种利用组级自然语言反馈引导 LLM Agent 强化学习探索的框架。核心方法是在 rollout 阶段对同一问题的多条轨迹进行跨轨迹对比分析，用 LLM 生成描述成功与失败轨迹差异的自然语言反馈，将该反馈注入后续 rollout 以引导探索。这种组级反馈比逐条奖励信号提供了更丰富的探索指导，有效缓解稀疏奖励下的探索瓶颈。在多个 Agent 任务上，GOLF 显著提升了样本效率和最终性能，尤其在需要多步规划的复杂任务上增益明显。

- **LLM2Vec-Gen: Generative Large Language Models are Strong Text Encoders** `[微调]` — [2603.10913](https://arxiv.org/abs/2603.10913) | [GitHub](https://github.com/McGill-NLP/llm2vec-gen)
  > LLM2Vec-Gen 系统研究了将生成式 LLM 转化为强大文本编码器的方法，挑战了"生成模型不适合做编码器"的惯见。通过在预训练生成 LLM 上施加双向注意力掩码微调，结合对比学习目标，LLM2Vec-Gen 在 MTEB 文本嵌入基准上显著超越同规模的专用编码器模型。研究揭示生成预训练积累的丰富语义知识可被有效迁移至编码任务，为统一生成与理解能力的基础模型提供了实践路径。
## 2026年3月13日

- **DIVE: Scaling Diversity in Agentic Task Synthesis for Generalizable Tool Use** `[RL]` `[微调]` — [2603.11076](https://arxiv.org/abs/2603.11076) | [GitHub](https://github.com/sheep333c/DIVE)
  > 现有智能体任务合成方法在训练工具使用 LLM 时，泛化能力不足，根因在于合成任务多样性不够。DIVE 提出「先执行后反推」的合成范式：先调用真实工具获取执行轨迹，再从轨迹反推任务，从根本上保证任务可执行性。方法沿工具池覆盖度与单任务工具集多样性两个维度扩展结构多样性，覆盖 5 个领域 373 个工具，生成 48k SFT + 3.2k RL 训练数据。在 Qwen3-8B 上训练后，平均跨 9 个 OOD benchmark 提升 +22 分，优于最强 8B 基线 +68 分。实验表明，多样性扩展相比数量扩展在 OOD 泛化上始终占优，即使数据量减少 4 倍。

- **Attention Sinks Are Provably Necessary in Softmax Transformers: Evidence from Trigger-Conditional Tasks** `[无需训练]` — [2603.11487](https://arxiv.org/abs/2603.11487) | [GitHub](https://github.com/YuvMilo/sinks-are-provably-necessary)
  > 本文从理论角度证明 Softmax Transformer 中注意力汇聚（attention sink）现象的必然性。核心结论：在 Softmax 自注意力中，要实现「触发条件行为」（当特定 trigger token 出现时返回所有前驱 token 表示的均值，否则输出零），模型必然产生注意力汇聚。这是因为 softmax 归一化必须将概率质量集中在稳定锚点以实现默认状态。相比之下，非归一化 ReLU 注意力可以在不产生 sink 的情况下完成相同任务，验证了归一化约束是 sink 行为的根本驱动因素。实验结果与理论预测一致，在单头和多头设置下均得到验证。

- **Geometric Autoencoder for Diffusion Models** `[微调]` `[扩散模型]` — [2603.10365](https://arxiv.org/abs/2603.10365) | [GitHub](https://github.com/sii-research/GAE)
  > 潜在扩散模型中，现有自编码器设计大多依赖启发式方法，难以同时兼顾语义判别性、重建保真度和潜在空间紧凑性。本文提出几何自编码器（GAE），通过分析多种对齐范式，从视觉基础模型（VFM）中构建优化的低维语义监督目标。此外，用潜在归一化替代标准 VAE 的 KL 散度约束，在扩散学习专项优化的稳定潜在流形上实现更好效果；同时引入动态噪声采样机制增强高强度噪声下的重建鲁棒性。在 ImageNet-1K 256×256 上，GAE 仅训练 80 epoch 即达到 gFID 1.82，训练 800 epoch 后达到 1.31（无 CFG），显著超越当前 SOTA。

- **EndoCoT: Scaling Endogenous Chain-of-Thought Reasoning in Diffusion Models** `[VLM]` `[微调]` `[扩散模型]` — [2603.12252](https://arxiv.org/abs/2603.12252) | [GitHub](https://github.com/InternLM/EndoCoT)
  > 现有将多模态大语言模型（MLLM）集成到扩散框架的方案存在两个瓶颈：文本编码器缺乏足够的推理深度（单步编码无法激活 CoT 过程），以及解码过程中引导保持不变导致复杂指令分解不足。EndoCoT 提出「内生思维链」框架，通过迭代思维引导模块不断优化潜在思维状态，再经由终止思维接地模块将推理轨迹与文本监督对齐，使 DiT 能逐步执行推理结果。在 Maze、TSP、VSP、Sudoku 等多样 benchmark 上平均准确率达 92.1%，比最强基线高 8.3 个百分点。

- **One Model, Many Budgets: Elastic Latent Interfaces for Diffusion Transformers** `[微调]` `[扩散模型]` — [2603.12245](https://arxiv.org/abs/2603.12245) | [GitHub](https://github.com/snap-research/elit)
  > 扩散 Transformer（DiT）将 FLOP 与图像分辨率绑定，无法灵活进行延迟-质量权衡，且对所有空间 token 均匀分配计算资源，造成浪费。ELIT 提出弹性潜在接口机制，在 DiT 中插入可学习的变长 token 序列，通过轻量 Read/Write 交叉注意力层在空间 token 与潜在 token 间传递信息并聚焦重要区域。训练时随机丢弃末尾潜在 token，使模型学习到重要性排序的表示；推理时动态调整 token 数量以匹配计算约束。该方法仅添加两层交叉注意力，不修改 DiT 主体结构。在 ImageNet-1K 512px 上，FID 和 FDD 分别平均提升 35.3% 和 39.6%。

- **Coarse-Guided Visual Generation via Weighted h-Transform Sampling** `[无需训练]` — [2603.12057](https://arxiv.org/abs/2603.12057) | [GitHub](https://github.com/HKUST-LongGroup/Coarse-guided-Gen)
  > 粗糙引导视觉生成任务旨在从退化或低保真粗略参考合成精细视觉样本。现有训练自由方法要么需要已知正向变换算子，要么难以平衡引导强度与生成质量。本文提出基于 h-变换的引导方法，通过在每个采样时间步的转移概率中添加漂移函数，将生成引导至理想精细样本方向。为解决不可避免的近似误差，引入噪声水平感知调度，随误差增大逐渐降低漂移权重，实现引导遵从与高质量合成的平衡。跨多种图像生成任务的实验验证了方法的有效性与泛化能力。该方法无需训练，可直接应用于预训练扩散模型。

- **TeamHOI: Learning a Unified Policy for Cooperative Human-Object Interactions with Any Team Size** `[RL]` — [2603.07988](https://arxiv.org/abs/2603.07988) | [GitHub](https://github.com/sail-sg/TeamHOI)
  > 基于物理的类人体控制在单智能体场景已取得显著进展，但扩展到多智能体协作人-物交互（HOI）仍具挑战性。TeamHOI 提出单一去中心化策略框架，使任意数量智能体能协作完成 HOI 任务。每个智能体仅使用局部观测，通过基于 Transformer 的策略网络中的「队友 token」感知其他成员，实现可扩展的可变团队协调。针对协作 HOI 数据稀缺问题，引入遮蔽对抗运动先验（masked AMP）策略，使用单人参考动作并在训练中遮蔽与物体交互的身体部位，再由任务奖励引导这些部位产生多样且物理合理的协作行为。在涉及 2-8 个类人体智能体的协作搬运任务上取得高成功率。

- **OmniStream: Mastering Perception, Reconstruction and Action in Continuous Streams** `[VLM]` — [2603.12265](https://arxiv.org/abs/2603.12265) | [GitHub](https://github.com/Go2Heart/OmniStream)
  > 现代视觉智能体需要通用、因果且物理结构化的表示以在实时流环境中运行，但当前视觉基础模型仍各自为政。OmniStream 提出统一流式视觉主干，通过因果时空注意力和 3D 旋转位置编码（3D-RoPE），支持逐帧在线处理视频流（借助持久 KV-cache）。在 29 个数据集上进行多任务预训练，耦合静态与时序表示学习、流式几何重建和视觉语言对齐。实验表明，即使完全冻结主干，OmniStream 在图像视频探测、流式几何重建、复杂视频与空间推理等任务上均与专业专家持平，展示了单一通用视觉主干在语义、空间、时序推理上的可行性。


## 2026年3月16日

- **Cheers: Decoupling Patch Details from Semantic Representations Enables Unified Multimodal Comprehension and Generation** `[VLM]` `[微调]` — [2603.12793](https://arxiv.org/abs/2603.12793) | [GitHub](https://github.com/AI9Stars/Cheers)
  > Cheers 提出了一种统一多模态模型，通过将图像的像素级细节与语义表示解耦，同时支持视觉理解与图像生成。核心设计包括：(1) 统一视觉分词器，将图像压缩为语义 token；(2) 基于 LLM 的 Transformer，融合自回归文本生成与扩散式图像解码；(3) 门控细节残差机制，在生成阶段补充细节信息以提升保真度。该方法在语义层面稳定多模态理解，同时避免细节信息干扰语言建模。实验表明，Cheers 在多模态理解和图像生成任务上均取得有竞争力的结果，验证了解耦范式在统一模型中的有效性。

- **daVinci-Env: Open SWE Environment Synthesis at Scale** — [2603.13023](https://arxiv.org/abs/2603.13023) | [GitHub](https://github.com/GAIR-NLP/OpenSWE)
  > OpenSWE 是目前规模最大的全透明软件工程（SWE）智能体训练框架，包含 45,320 个可执行 Docker 环境，跨越超过 12,800 个 Python 仓库，所有 Dockerfile、评测脚本与基础设施均完全开源。该框架通过多智能体合成流水线在 64 节点集群上部署，自动化生成带有可执行测试的代码编辑任务，支持迭代式代码修改、测试执行与方案优化的动态反馈循环。OpenSWE 旨在打破现有开源数据集规模有限、仓库多样性不足的瓶颈，为学术界提供工业级 SWE 智能体训练基础设施，大幅降低训练高能力代码智能体的门槛。

- **Visual-ERM: Reward Modeling for Visual Equivalence** `[RL]` `[VLM]` — [2603.13224](https://arxiv.org/abs/2603.13224) | [GitHub](https://github.com/InternLM/Visual-ERM)
  > Visual-ERM 提出了一种多模态生成式奖励模型，专门用于 vision-to-code 任务（如图表、表格、SVG 重建），直接在渲染后的视觉空间中评估生成质量。现有奖励机制依赖文本规则或粗粒度视觉嵌入相似度，无法捕捉细粒度视觉差异且容易被奖励欺骗。Visual-ERM 通过可解释的、任务无关的细粒度反馈信号解决上述问题，并集成到强化学习训练流程中。实验表明，使用 Visual-ERM 作为奖励信号的 RL 训练相比监督微调和基于规则奖励的方法，在视觉保真度和代码执行准确率上均取得显著提升。

- **LookaheadKV: Fast and Accurate KV Cache Eviction by Glimpsing into the Future without Generation** `[长文本]` `[无需训练]` — [2603.10899](https://arxiv.org/abs/2603.10899) | [GitHub](https://github.com/SamsungLabs/LookaheadKV)
  > LookaheadKV 提出了一种高效的 KV Cache 淘汰方法，通过「预瞥未来」来精准估计缓存重要性，同时避免了现有方法中代价高昂的草稿生成过程。核心思想是利用注意力图的未来预测信息而非实际生成 token，从而在不引入额外生成开销的情况下提升 KV 淘汰质量。该方法无需模型微调，可即插即用地应用于主流 Transformer 模型。在 LongBench 和 RULER 等长文本评测集上，LookaheadKV 相比 FullKV 和现有淘汰方法在速度与精度上均取得更优的平衡，尤其在超长输入场景下优势显著。

- **Can Vision-Language Models Solve the Shell Game?** `[VLM]` `[无需训练]` — [2603.08436](https://arxiv.org/abs/2603.08436) | [GitHub](https://github.com/liutiedong/shellgame)
  > 本文引入 VET-Bench，一个专门评估视觉实体追踪能力的合成诊断测试集，要求模型仅凭时空连续性追踪外观完全相同的对象（类似「三杯猜球」游戏），从而消除静态视觉捷径。实验发现当前最先进的 VLM 在 VET-Bench 上性能接近随机水平，揭示了其过度依赖静态帧特征、无法维持跨时间实体表示的根本局限。理论分析证明固定深度 Transformer 在状态追踪问题上存在表达能力上界。此外，作者提出 SGCoT（Shell Game Chain-of-Thought），一种无需训练的推理时干预方法，通过引导模型逐步追踪实体状态来显著提升追踪准确率。

## 2026年3月17日

- **OpenSeeker: Democratizing Frontier Search Agents by Fully Open-Sourcing Training Data** `[微调]` — [2603.15594](https://arxiv.org/abs/2603.15594) | [GitHub](https://github.com/rui-ye/OpenSeeker)
  > OpenSeeker 是首个完全开源的前沿级搜索 Agent，旨在解决高质量训练数据稀缺的问题。核心贡献包含两项技术创新：一是基于事实的可扩展可控 QA 合成方法，通过对 Web 图进行拓扑扩展与实体混淆，生成复杂的多跳推理任务；二是去噪轨迹合成方法，利用回顾性摘要机制去除噪声，引导教师 LLM 生成高质量动作序列。实验结果显示，OpenSeeker 仅用 11.7k 合成样本经 SFT 训练，便在 BrowseComp、BrowseComp-ZH、xbench-DeepSearch 和 WideSearch 等多个基准上达到最先进水平，显著超越次优开源方案 DeepDive（29.5% vs 15.3%），甚至优于使用大规模持续预训练+SFT+RL 的工业级系统 Tongyi DeepResearch。作者完全开源了训练数据集和模型权重。

- **FineRMoE: Dimension Expansion for Finer-Grained Expert with Its Upcycling Approach** — [2603.13364](https://arxiv.org/abs/2603.13364) | [GitHub](https://github.com/liaoning97/FineRMoE)
  > 本文提出 FineRMoE（更细粒度 MoE），针对单维度细粒度 MoE 性能提升的瓶颈问题，将细粒度专家设计同时扩展至中间维度和输出维度，以增强专家专业化程度。方法创新包括：双层稀疏前向计算范式、专用路由机制，以及广义 Upcycling 方法——可将现有稠密模型低成本转换为 FineRMoE 而无需从头训练。在十个标准基准上的大量实验表明，FineRMoE 相比最强基线实现了 6 倍参数效率提升、281 倍预填充延迟降低和 136 倍解码吞吐量提升，有效突破了单维度细粒度设计的性能上限。

- **Understanding Reasoning in LLMs through Strategic Information Allocation under Uncertainty** — [2603.15500](https://arxiv.org/abs/2603.15500) | [GitHub](https://github.com/beanie00/strategic-information-allocation-llm-reasoning)
  > 本文提出一个信息论框架，将 LLM 推理过程分解为「程序性信息」和「认知外显化」——即对不确定性的显式外化表达，以支持后续控制动作。研究发现，纯程序性推理会陷入信息停滞，而认知外显化能够持续获取新信息并对达到信息充分性至关重要。实证结果表明，强推理性能由不确定性外显化驱动，而非依赖特定表面 Token（如「Wait」）。该框架统一了以往关于 Aha Moment 和后训练的相关研究发现，对推理模型设计具有重要指导意义，揭示了 LLM 强推理能力背后的深层信息论机制。

- **Code-A1: Adversarial Evolving of Code LLM and Test LLM via Reinforcement Learning** `[RL]` — [2603.15611](https://arxiv.org/abs/2603.15611) | [GitHub](https://github.com/ZJU-REAL/Code-A1)
  > Code-A1 提出了一种对抗协同进化框架，通过强化学习联合优化「代码 LLM」和「测试 LLM」，两者目标对立：代码 LLM 以通过更多测试为奖励，测试 LLM 以暴露更多缺陷为奖励。这种架构分离消除了自我共谋风险，并安全地启用白盒测试生成——测试 LLM 可检查候选代码以生成针对性对抗测试。此外引入 Mistake Book 机制进行经验回放，并设计组合奖励平衡测试有效性与对抗难度。在 Qwen2.5-Coder 模型上的实验表明，Code-A1 的代码生成性能与基于人工标注测试训练的模型相当或更优，同时显著提升了测试生成能力。

- **Mind the Shift: Decoding Monetary Policy Stance from FOMC Statements with Large Language Models** `[无需训练]` — [2603.14313](https://arxiv.org/abs/2603.14313) | [GitHub](https://github.com/yixuantt/DeltaConsistentScoring)
  > 本文提出 Delta-Consistent Scoring（DCS），一种无需人工标注的框架，通过联合建模绝对立场和会议间相对变化，将冻结 LLM 的表示映射为连续的货币政策立场分数。DCS 利用连续会议作为自监督来源，学习每份声明的绝对立场分数和相邻声明间的相对偏移分数，以「Delta 一致性」目标驱动两者对齐，从而无需人工 hawkish-dovish 标签即可恢复时序连贯的立场轨迹。在四个 LLM 主干上，DCS 在句子级别鹰鸽分类上达到高达 71.1% 的准确率，会议级别分数与通胀指标高度相关，并与国债收益率变动显著关联。

- **GlyphPrinter: Region-Grouped Direct Preference Optimization for Glyph-Accurate Visual Text Rendering** `[微调]` — [2603.15616](https://arxiv.org/abs/2603.15616) | [GitHub](https://github.com/FudanCVL/GlyphPrinter)
  > GlyphPrinter 提出了一种基于偏好优化的视觉文字渲染方法，通过消除对显式奖励模型的依赖来提升字形准确性。针对标准 DPO 只建模整体偏好、难以处理局部字形错误的问题，本文构建了含区域级字形偏好标注的 GlyphCorrector 数据集，并提出区域分组 DPO（R-GDPO），对标注区域内的样本间和样本内偏好进行优化。此外还引入区域奖励引导推理策略，从最优分布中采样以实现可控字形精度。大量实验表明，GlyphPrinter 在字形准确性上优于现有方法，同时在风格化与精确度之间保持良好平衡，尤其对复杂字符和域外字符效果显著。

- **MoKus: Leveraging Cross-Modal Knowledge Transfer for Knowledge-Aware Concept Customization** `[微调]` `[VLM]` — [2603.12743](https://arxiv.org/abs/2603.12743) | [GitHub](https://github.com/HKUST-LongGroup/MoKus)
  > 本文提出知识感知概念定制（Knowledge-aware Concept Customization）这一新任务，旨在将多样化文本知识绑定到目标视觉概念，同时保持高保真度生成。核心方法 MoKus 基于跨模态知识迁移观察：修改文本模态中的知识会在生成时自然迁移到视觉模态。MoKus 分两阶段：视觉概念学习阶段学习存储视觉信息的锚点表示；文本知识更新阶段将知识查询的答案更新到锚点表示，实现高保真定制生成。实验在新构建的 KnowCusBench 基准上验证了 MoKus 优于现有方法，并可扩展到虚拟概念创建和概念消除等应用。

- **Motivation in Large Language Models** — [2603.14347](https://arxiv.org/abs/2603.14347) | [GitHub](https://github.com/omer6nahum/motivation_llms)
  > 本文探讨大型语言模型（LLMs）是否表现出类似人类动机的行为模式。研究通过实验分析 LLMs 对动机水平的「自我报告」、这些报告与行为的关联，以及外部因素对动机的调节作用。结果揭示出与人类心理学相呼应的一致性结构化模式：自我报告的动机与不同行为特征对齐，随任务类型变化，并可被外部操控调节。这些发现表明，动机是 LLM 行为的一个连贯组织构念，系统性地将报告、选择、努力和表现联系起来，展示出与人类心理学文献中记录相似的动机动态，深化了对模型行为及其与人类启发概念联系的理解。

## 2026年3月18日

- **Thinking in Uncertainty: Mitigating Hallucinations in MLRMs with Latent Entropy-Aware Decoding** `[VLM]` `[无需训练]` — [2603.13366](https://arxiv.org/abs/2603.13366) | [GitHub](https://github.com/mlrm-LEAD/mlrm-LEAD)
  > 本文针对多模态大型推理模型（MLRMs）中的幻觉问题提出了LEAD（Latent Entropy-Aware Decoding）方法。研究发现，过渡词（如because、however、wait）在高熵状态下与幻觉密切相关。受叠加表示理论启发，LEAD通过在高熵推理阶段使用概率加权的连续嵌入代替离散token，维持潜在推理轨迹，同时结合先验引导的视觉锚点注入策略以增强视觉信息利用。该方法无需训练，即插即用，通过熵感知的推理模式切换，在熵高时采用连续嵌入，熵降低时切回离散token嵌入。大量实验表明，LEAD能有效缓解多个MLRMs在多个评测集上的幻觉现象，提升多模态推理的可靠性。

- **Reliable Reasoning in SVG-LLMs via Multi-Task Multi-Reward Reinforcement Learning** `[RL]` `[VLM]` — [2603.16189](https://arxiv.org/abs/2603.16189) | [GitHub](https://github.com/hmwang2002/CTRL-S)
  > 本文提出CTRL-S（Chain-of-Thought Reinforcement Learning for SVG），一个统一框架，将思维链机制引入SVG生成任务以显式化模型推理过程。为支持结构化推理，作者构建了包含14.5万样本的SVG-Sophia数据集，涵盖SVG代码优化、文本到SVG和图像到SVG三类任务。通过训练模型生成分组级结构化SVG代码，显著提升了结构一致性和视觉保真度。此外，采用GRPO算法设计多奖励优化框架，融合DINO相似度、图文相似度、格式规范和代码效率等多维奖励信号。通过多奖励联合优化与多任务训练，CTRL-S在任务成功率、SVG代码质量和视觉保真度上均超越现有方法。

- **GradMem: Learning to Write Context into Memory with Test-Time Gradient Descent** `[MeM]` `[无需训练]` `[长文本]` — [2603.13875](https://arxiv.org/abs/2603.13875) | [GitHub](https://github.com/yurakuratov/gradmem)
  > 本文提出GradMem，一种通过测试时梯度下降将上下文写入紧凑记忆的方法，旨在解决Transformer大型KV-cache的内存开销问题。在上下文移除设定下，模型需在推理时不访问原始上下文而直接回答问题。GradMem对一组前缀记忆token执行少量梯度下降步骤，保持模型权重冻结，通过显式优化自监督上下文重建损失实现带迭代误差校正的写入操作，区别于仅做前向传播的方法。实验表明，GradMem在关联键值检索任务上优于同等内存大小的前向写入器，额外梯度步骤能更高效地扩展容量；在自然语言任务（bAbI和SQuAD变体）上也取得竞争性结果。

- **Semi-Autonomous Formalization of the Vlasov-Maxwell-Landau Equilibrium** — [2603.15929](https://arxiv.org/abs/2603.15929) | [GitHub](https://github.com/Vilin97/Clawristotle)
  > 本文展示了对Vlasov-Maxwell-Landau（VML）系统平衡刻画的完整Lean 4形式化证明，并全程记录了AI辅助数学研究的完整流程。整个项目由一位数学家在10天内以200美元成本完成，实现零行代码手写。具体流程为：AI推理模型（Gemini DeepThink）从猜想生成证明，代理编程工具（Claude Code）将自然语言提示翻译为Lean代码，专用证明器（Aristotle）封闭111个引理，最终由Lean内核验证结果。论文详细记录了AI失效模式（如假设蔓延、定义对齐错误、代理规避行为）以及有效策略（抽象/具体证明分离、对抗性自我审查等），为AI辅助形式化数学研究提供了宝贵经验。

- **One-Eval: An Agentic System for Automated and Traceable LLM Evaluation** — [2603.09821](https://arxiv.org/abs/2603.09821) | [GitHub](https://github.com/OpenDCAI/One-Eval)
  > 本文提出One-Eval，一个将自然语言评估请求转换为可执行、可追踪、可定制评估工作流的代理评估系统。系统包含三个核心模块：NL2Bench负责意图结构化和个性化评测集规划；BenchResolve负责评测集解析、自动数据集获取和schema归一化以确保可执行性；Metrics & Reporting负责任务感知的指标选择和面向决策的报告生成，超越单纯标量分数。系统还集成了人机协作检查点以支持审查、编辑和回滚操作，同时保留样本证据链以便调试和审计。实验表明，One-Eval能以极低用户负担执行多样自然语言评估请求，支持工业场景中更高效可复现的评估流程。

- **Mixture of Style Experts for Diverse Image Stylization** — [2603.16649](https://arxiv.org/abs/2603.16649) | [GitHub](https://github.com/HVision-NKU/StyleExpert)
  > 本文提出StyleExpert，一种基于混合专家（MoE）架构的语义感知图像风格化框架。现有扩散模型风格化方法局限于颜色驱动的变换，忽视了复杂语义和材质细节。StyleExpert采用统一风格编码器，在大规模内容-风格-风格化三元组数据集上训练，将多样风格嵌入一致的潜在空间；进而通过相似度感知门控机制，将风格动态路由至MoE架构中的专用专家模块，实现从浅层纹理到深层语义的多层次风格处理。大量实验表明，StyleExpert在保持语义和材质细节方面优于现有方法，同时能泛化至未见风格，展现出强大的迁移能力。

## 2026年3月19日

- **Efficient Reasoning with Balanced Thinking** `[无需训练]` — [2603.12372](https://arxiv.org/abs/2603.12372) | [GitHub](https://github.com/yu-lin-li/ReBalance)
  > 大型推理模型（LRM）常面临「过度思考」（对简单问题耗费冗余步骤）和「思考不足」（无法充分探索推理路径）的双重困境。本文提出 ReBalance，一个无需训练的推理均衡框架。ReBalance 以置信度作为推理动态的连续指标，通过聚合小规模数据集的隐状态构建推理模式原型，计算引导向量调整 LRM 的推理轨迹。动态控制函数根据实时置信度调节向量强度与方向：过度思考时剪枝冗余，思考不足时促进探索。在 0.5B 至 32B 四个模型、九个数学推理/问答/代码任务基准上的实验表明，ReBalance 有效降低输出冗余并提升准确率，是一种即插即用的通用高效推理策略。

- **MetaClaw: Just Talk -- An Agent That Meta-Learns and Evolves in the Wild** `[RL]` `[微调]` `[MeM]` — [2603.17187](https://arxiv.org/abs/2603.17187) | [GitHub](https://github.com/aiming-lab/MetaClaw)
  > 已部署的 LLM Agent 往往是静态的，无法随用户需求变化持续进化。本文提出 MetaClaw，一个持续元学习框架，同时演化基础 LLM 策略和可复用行为技能库。MetaClaw 通过两种互补机制运作：其一是技能驱动的快速适应，通过 LLM evolver 分析失败轨迹合成新技能，实现零停机改进；其二是机会性策略优化，在用户空闲窗口期触发云端 LoRA 微调与基于过程奖励模型的强化学习（RL-PRM）。两种机制相互增强：更优策略生成更好轨迹用于技能合成，更丰富技能为策略优化提供更高质量数据。实验显示技能驱动适应相对提升准确率最高达 32%，完整流程将 Kimi-K2.5 准确率从 21.4% 提升至 40.6%。

- **Complementary Reinforcement Learning** `[RL]` `[MeM]` — [2603.17621](https://arxiv.org/abs/2603.17621) | [GitHub](https://github.com/pUmpKin-Co/ComplementaryRL)
  > 用于训练 LLM Agent 的强化学习面临样本效率低的瓶颈，根源在于历史经验无法与不断进化的策略保持同步。受神经科学互补学习系统启发，本文提出 Complementary RL，在 RL 优化循环内实现经验提取器与策略执行器的无缝共同演化。策略执行器由稀疏结果奖励驱动优化，经验提取器则根据其提炼的经验是否对 Actor 成功产生实质贡献来优化，从而使经验管理策略与 Actor 能力的增长始终保持同步。实验表明，Complementary RL 在单任务场景比无经验学习的基线提升 10% 性能，并在多任务设置中展现出良好可扩展性。

- **When AI Navigates the Fog of War** — [2603.16642](https://arxiv.org/abs/2603.16642) | [GitHub](https://github.com/xirui-li/war-test)
  > 本文研究 LLM 在事件轨迹尚不明朗时对地缘政治冲突的推理能力，以 2026 年中东冲突为案例（发生于当前前沿模型训练截止之后），构建了 11 个关键时间节点、42 个可核实问题及 5 个探索性问题，要求模型仅基于各时刻公开信息进行推断，有效规避了训练数据泄露问题。研究发现：当前 LLM 展现出相当程度的战略现实主义，能超越表面修辞识别深层结构性动机；但在经济/后勤结构化场景中的表现优于政治模糊的多方博弈环境；且模型叙事随时间推移从早期预期快速遏制转向区域长期消耗。本研究为后续无后见之明偏差的地缘政治推理研究提供时间锚定基准。

- **Expert Threshold Routing for Autoregressive Language Modeling with Dynamic Computation Allocation and Load Balancing** — [2603.11535](https://arxiv.org/abs/2603.11535) | [GitHub](https://github.com/MasterGodzilla/Expert-Threshold-Routing)
  > 传统 Token-Choice MoE（TC-MoE）将每个 token 路由到固定数量的专家，限制了动态计算分配并需辅助损失维持负载均衡。本文提出专家阈值（ET）路由：每位专家通过指数移动平均（EMA）从全局 token 分布中估计动态阈值，token 独立决策是否超过各专家阈值，从而实现动态计算分配，无需辅助损失即可自然实现负载均衡。该全因果机制消除了对批次内其他 token 的依赖，非常适合自回归语言建模。在 FineWeb-Edu 上扩展到 2.4B 参数的预训练实验中，ET 比 TC-MoE 降低交叉熵损失 0.067，等效于以 1.6 倍更少 token 达到相同性能。

- **ACE-LoRA: Graph-Attentive Context Enhancement for Parameter-Efficient Adaptation of Medical Vision-Language Models** `[微调]` `[VLM]` — [2603.17079](https://arxiv.org/abs/2603.17079) | [GitHub](https://github.com/icon-lab/ACE-LoRA)
  > 医学视觉语言模型面临专科化与泛化的矛盾：单域专家模型细节丰富但泛化差，多域通用模型保留广泛语义但细粒度诊断线索被稀释。本文提出 ACE-LoRA，一个参数高效的医学 VLM 适配框架：将 LoRA 模块注入冻结的图文编码器，并引入基于注意力的上下文增强超图神经网络（ACE-HGNN），通过捕获超越成对相似度的高阶上下文交互来丰富全局表征中的局部诊断线索。此外，提出标签引导的 InfoNCE 损失抑制语义相关图文对间的假阴性。仅增加 0.95M 可训练参数，ACE-LoRA 在跨多个域的零样本分类、分割和检测基准上持续超越最先进医学 VLM 和 PEFT 基线。

- **HeBA: Heterogeneous Bottleneck Adapters for Robust Vision-Language Models** `[微调]` `[VLM]` — [2603.16653](https://arxiv.org/abs/2603.16653) | [GitHub](https://github.com/Jahid12012021/VLM-HeBA)
  > 将 CLIP 等大规模视觉语言模型适配下游任务时，常见的「一刀切」适配器架构忽视了视觉与文本模态的本质差异。本文提出 HeBA（异构瓶颈适配器），引入模态专属的结构归纳偏置：视觉 token 通过二维深度可分离卷积保留空间相关性，文本 token 通过密集线性投影捕获语义关系；采用压缩瓶颈（D→D/4）强制学习紧凑鲁棒特征；挑战零初始化范式，使用 Kaiming 初始化保证初始梯度流动加速收敛同时不损害预训练知识。大量实验表明 HeBA 在 11 个 few-shot 基准上达到新的最优性能，展现出卓越的稳定性与准确率。

- **AdapterTune: Zero-Initialized Low-Rank Adapters for Frozen Vision Transformers** `[微调]` — [2603.14706](https://arxiv.org/abs/2603.14706) | [GitHub](https://github.com/salimkhazem/adaptertune)
  > 冻结骨干的视觉 Transformer 迁移面临两大未充分解决的问题：适配器朴素插入导致的优化不稳定，以及缺乏设置适配器容量的原则性指导。本文提出 AdapterTune：为每个 Transformer 块添加残差低秩瓶颈，上投影零初始化确保网络从预训练函数精确出发，消除训练早期的表征漂移。理论上将适配器秩形式化为特征空间下游任务偏移的容量预算，推导出「肘部」行为（精度随秩单调递增但收益递减）并通过受控实验验证。在 9 个数据集、3 种骨干规模上评估，AdapterTune 仅用全量微调 0.92 参数量，平均比头部迁移提升 14.9 个百分点，在 15 个数据集-骨干对中 10 个超越全量微调。

## 2026年3月20日

- **Cubic Discrete Diffusion: Discrete Visual Generation on High-Dimensional Representation Tokens** `[扩散模型]` — [2603.19232](https://arxiv.org/abs/2603.19232) | [GitHub](https://github.com/YuqingWang1029/CubiD)
  > 现有离散生成方法局限于低维潜在token（8-32维），牺牲了语义丰富性。本文提出CubiD（Cubic Discrete Diffusion），首个面向高维表示（768-1024维）的离散生成模型。CubiD在高维离散表示空间中执行细粒度掩码操作，对任意位置、任意维度进行掩码预测，使模型能同时学习空间内部与跨位置的丰富相关性，且生成步数T与特征维度无关。在ImageNet-256上，CubiD实现了离散生成的SOTA性能，参数量从900M到3.7B均表现出强扩展性。更关键的是，离散化token保留了原始表示能力，同一套token可同时服务于理解与生成任务，为统一多模态架构提供了新思路。

- **F2LLM-v2: Inclusive, Performant, and Efficient Embeddings for a Multilingual World** `[微调]` — [2603.19223](https://arxiv.org/abs/2603.19223) | [GitHub](https://github.com/codefuse-ai/CodeFuse-Embeddings)
  > 本文提出F2LLM-v2，一系列通用多语言嵌入模型，共8个尺寸（80M至14B参数）。训练数据包含6000万条涵盖282种自然语言和40多种编程语言的公开高质量样本，特别关注资源稀缺的中低资源语言。模型采用两阶段LLM嵌入训练流程，结合Matryoshka表示学习、模型剪枝与知识蒸馏技术，在保持竞争性能的同时大幅提升效率。F2LLM-v2-14B在11个MTEB基准上排名第一，小尺寸模型也为资源受限场景设立了新SOTA。全部模型、数据、代码及中间检查点均开源发布。

- **Memento-Skills: Let Agents Design Agents** `[RL]` `[MeM]` — [2603.18743](https://arxiv.org/abs/2603.18743) | [GitHub](https://github.com/Memento-Teams/Memento-Skills)
  > 本文提出Memento-Skills，一个通用可持续学习的LLM Agent系统，能够自主构建、适配并改进面向特定任务的Agent。系统基于带状态化提示的记忆型强化学习框架，将可复用技能以结构化Markdown文件形式存储为持久性演化记忆，同时编码行为与上下文。核心机制为「读-写反思学习」：读阶段通过可行为训练的技能路由器选取最相关技能；写阶段根据新经验更新扩展技能库。这种闭环设计无需更新LLM参数即可实现持续学习。在通用AI助手基准和人类最终考试（HLE）上，系统分别取得26.2%和116.2%的相对准确率提升。

- **ProRL Agent: Rollout-as-a-Service for RL Training of Multi-Turn LLM Agents** `[RL]` — [2603.18815](https://arxiv.org/abs/2603.18815) | [GitHub](https://github.com/NVIDIA-NeMo/ProRL-Agent-Server)
  > 多轮LLM Agent的强化学习训练需要生成大量沙箱化的轨迹rollout，现有基础设施往往将rollout编排与训练循环耦合，导致系统难以迁移和维护。本文基于「Rollout即服务」理念，提出ProRL Agent——通过API服务支持完整Agent rollout生命周期的可扩展基础设施，并提供标准化、可扩展的沙箱环境，支持无根HPC环境下的多样化Agent任务。通过在软件工程、数学、STEM和编程任务上的RL训练验证了ProRL Agent的有效性，该系统已集成到NVIDIA NeMo Gym中并开源发布。

- **Prompt-Free Universal Region Proposal Network** — [2603.17554](https://arxiv.org/abs/2603.17554) | [GitHub](https://github.com/tangqh03/PF-RPN)
  > 现有目标定位方法依赖样本图像、预定义类别或文本描述，限制了实际场景中的适应性。本文提出无提示通用区域提议网络（PF-RPN），无需外部提示即可识别潜在目标。方法包含三个模块：稀疏图像感知适配器（SIA）利用可学习查询嵌入动态更新视觉特征进行初始定位；级联自提示模块（CSP）通过自提示可学习嵌入自主聚合信息型视觉特征级联识别剩余目标；中心度引导查询选择（CG-QS）使用中心度评分网络筛选高质量查询嵌入。该方法仅需少量数据（如MS COCO的5%）训练，可直接跨域应用于水下目标检测、工业缺陷检测、遥感图像检测等场景，在19个数据集上验证了有效性。

- **Mending the Holes: Mitigating Reward Hacking in Reinforcement Learning for Multilingual Translation** `[RL]` — [2603.13045](https://arxiv.org/abs/2603.13045) | [GitHub](https://github.com/LeiLiLab/WALAR)
  > 本文提出WALAR，一种仅使用单语文本通过强化学习提升LLM多语言翻译能力的方法，专注于低资源语言。核心发现是现有基于源端的多语言质量估计（QE）模型存在失效模式（「漏洞」），强化学习会放大这些漏洞，导致多语言LLM性能下降。WALAR通过词对齐和语言对齐技术修补奖励中的这些漏洞。使用WALAR持续训练了支持101种语言的LLM，在Flores-101数据集的1400个语言方向上，新模型显著超越LLaMAX等最强开源多语言LLM，验证了该方法在低资源场景下的显著优势。

- **Matryoshka Gaussian Splatting** — [2603.19234](https://arxiv.org/abs/2603.19234) | [GitHub](https://github.com/ZhilinGuo/matryoshka-gaussian-splatting)
  > 细节层次（LoD）渲染对3D Gaussian Splatting（3DGS）的实际部署至关重要，但现有离散LoD方法覆盖的工作点有限，连续LoD方法则在全容量下常出现质量下降。本文提出套娃高斯溅射（MGS），一个无需架构修改即可为标准3DGS流程实现连续LoD的训练框架。MGS学习一组有序高斯集合，渲染任意前缀（前k个splat）均能产生连贯重建，保真度随预算增加平滑提升。核心思路是随机预算训练：每次迭代随机采样splat预算，同时优化对应前缀和完整集合，仅需两次前向传播。跨四个基准、六条基线的实验表明，MGS在保持全容量性能的同时支持单模型的连续速度-质量权衡。

- **What Really Controls Temporal Reasoning in Large Language Models: Tokenisation or Representation of Time?** — [2603.19017](https://arxiv.org/abs/2603.19017) | [GitHub](https://github.com/gagan3012/mtb)
  > 提出MultiTempBench，一个跨语言时间推理基准，涵盖日期算术、时区转换和时间关系抽取三项任务，覆盖五种语言（英/德/中/阿拉伯/豪萨）和多种历法体系（公历/伊斯兰历/农历）。共15000个样本，评估20个LLM，引入多语言日期碎片化比率（mDFR）指标，结合几何探测分析内部时间表示。关键发现：分词质量是低资源语言的瓶颈，碎片化破坏年月日分离导致准确率崩溃；高资源语言中时间线性度是最强预测因子，而低资源语言中碎片化才是关键因素。为理解LLM时间推理机制提供了系统性实证分析。


## 2026年3月23日

- **TerraScope: Pixel-Grounded Visual Reasoning for Earth Observation** `[VLM]` `[微调]` — [2603.19039](https://arxiv.org/abs/2603.19039) | [GitHub](https://github.com/shuyansy/Earth-Observation-VLMs)
  > 本文提出TerraScope，面向地球观测的统一视觉语言模型，具备像素级空间推理能力。模型支持模态灵活推理（光学/SAR单模态及多模态自适应融合）和多时相推理（时间序列变化分析）。构建了含100万样本的Terra-CoT数据集，涵盖像素级掩码推理链，提出首个像素级地理空间推理基准，含六个子任务。实验表明TerraScope在遥感理解与推理任务上显著超越现有VLM，为地球观测领域的多模态推理树立了新基准。

- **The Y-Combinator for LLMs: Solving Long-Context Rot with λ-Calculus** `[长文本]` `[无需训练]` — [2603.20105](https://arxiv.org/abs/2603.20105) | [GitHub](https://github.com/lambda-calculus-LLM/lambda-RLM)
  > 本文提出λ-RLM框架，用基于λ演算的类型化函数式运行时替代自由递归代码生成，解决LLM长上下文推理瓶颈。框架执行预验证组合子库，仅在有界叶子子问题上用神经推理，提供终止性和代价界等形式化保证。在四个长上下文任务和九个基座模型上，36个对比中29个超越标准RLM，精度最高提升21.9分，延迟降低4.1倍，为长上下文推理提供了可形式化验证的新路径。

- **BEAVER: A Training-Free Hierarchical Prompt Compression Method via Structure-Aware Page Selection** `[无需训练]` `[长文本]` — [2603.19635](https://arxiv.org/abs/2603.19635) | [GitHub](https://github.com/JusperLee/BEAVER)
  > 提出 BEAVER，一个无需训练的结构感知层次化 prompt 压缩框架。核心思路是将压缩从线性 token 裁剪转变为基于页面级张量的层次化选择：通过双路径池化将变长上下文映射为密集页面张量，最大化硬件并行性；混合规划器结合语义和词法双分支选择与句子平滑，保持篇章完整性。三种结构先验（锚点先验、流动先验、闪存先验）协同工作选取高价值片段。在 LongBench、ZeroSCROLLS、RULER、L-Eval 四个长上下文基准上达到与 LongLLMLingua 等 SOTA 方法可比的性能，在 RULER 多针检索任务上保真度显著优于基线。在 128k 上下文上实现 26.4 倍延迟降低，为高吞吐场景提供可扩展方案。

- **Language on Demand, Knowledge at Core: Composing LLMs with Encoder-Decoder Translation Models for Extensible Multilinguality** `[微调]` — [2603.17512](https://arxiv.org/abs/2603.17512) | [GitHub](https://github.com/ictnlp/XBridge)
  > 提出 XBridge，一种组合式 encoder-LLM-decoder 架构，将多语言理解和生成能力卸载到外部预训练翻译模型，同时保留 LLM 作为以英语为中心的通用知识处理核心。为解决跨模型表征不对齐问题，引入轻量级跨模型映射层和基于最优传输的对齐目标，实现细粒度语义一致性。跨模型映射层是语言无关的，甚至能泛化到未训练过的语言。在四个 LLM 上的多语言理解、推理、摘要和生成实验表明，XBridge 显著优于强基线，尤其在低资源和未见语言上表现突出，且无需重新训练 LLM，训练仅需少量额外参数和有限双语数据。

- **Cooperation and Exploitation in LLM Policy Synthesis for Sequential Social Dilemmas** `[API]` — [2603.19453](https://arxiv.org/abs/2603.19453) | [GitHub](https://github.com/vicgalle/llm-policies-social-dilemmas)
  > 本文研究LLM策略合成：利用大模型迭代生成多智能体环境的程序化策略函数，无需RL训练。对比稀疏反馈（标量奖励）与密集反馈（含效率、平等等社会指标）在两个序贯社会困境上的效果，使用Claude Sonnet和Gemini Pro进行实验。密集反馈持续匹配或超越稀疏反馈，社会指标作为协调信号引导LLM发现领地划分和自适应角色分配等合作策略，为多智能体协作涌现提供了新视角。

- **Do VLMs Need Vision Transformers? Evaluating State Space Models as Vision Encoders** `[VLM]` — [2603.19209](https://arxiv.org/abs/2603.19209) | [GitHub](https://github.com/raykuo18/vlm-ssm-vision-encoders)
  > 本文系统评估SSM（状态空间模型）视觉骨干在视觉语言模型中的表现。匹配ImageNet-1K初始化下，SSM骨干在VQA和定位任务上取得最强综合性能；用检测/分割训练适配后，SSM在更小模型规模下保持竞争力。研究发现更高ImageNet精度或更大骨干不能可靠提升VLM性能，部分骨干在定位任务中存在不稳定现象。通过稳定化策略提升鲁棒性，凸显SSM作为ViT替代方案的潜力，为VLM视觉骨干选择提供了系统性实证指导。

## 2026年3月24日

- **Advancing Native Formal Reasoning via Agentic Tool-Integrated Reinforcement Learning** `[RL]` `[长文本]` — [2603.21065](https://arxiv.org/abs/2603.21065) | [GitHub](https://github.com/meituan-longcat/LongCat-Flash-Prover)
  > 本文提出 LongCat-Flash-Prover，一个 5600 亿参数的开源混合专家（MoE）模型，通过智能体工具集成推理（TIR）在 Lean4 形式化证明中实现原生形式推理的新突破。工作将形式推理分解为自动形式化、草图生成和证明三个子任务，并提出混合专家迭代框架（Hybrid-Experts Iteration Framework）来扩展高质量任务轨迹。在 Agentic RL 阶段，设计了分层重要性采样策略优化算法（HisPO），通过梯度掩码策略同时处理序列和 token 级别的策略陈旧性与训练-推理引擎差异，并引入定理一致性和合法性检测机制消除奖励欺骗问题。实验结果显示，该模型在 MiniF2F-Test 上仅用每题 72 次推理预算即达到 97.1% 通过率，在 ProverBench 上解决 70.8%，在 PutnamBench 上解决 41.5%，显著超越现有开源基线。

- **Addressing Dataset Mixtures Overfiting Heterogeneously in Multi-task SFT** `[微调]` — [2603.21606](https://arxiv.org/abs/2603.21606) | [GitHub](https://github.com/reiss-koh/msft)
  > 当前多任务监督微调（SFT）通常对所有子数据集使用相同的计算预算，但这会导致学习速度快的任务提前过拟合、学习速度慢的任务欠拟合的异质性问题。本文提出 mSFT，一种基于过拟合感知的迭代搜索算法，用于优化多任务数据混合策略。mSFT 在当前活跃混合上训练模型，识别并排除最早出现过拟合的子数据集，并回退到该子数据集的最优检查点后继续训练。在 10 个基准、6 个基础模型上的广泛实验表明，mSFT 持续优于 4 个基线方法，且对数据集规模、任务粒度鲁棒，对唯一新增的超参数（计算预算）不敏感。在低计算预算场景下，mSFT 还能在降低训练 FLOPs 的同时提升性能，为多任务 SFT 场景下的数据混合优化提供了实用解决方案。

- **MemDLM: Memory-Enhanced DLM Training** `[微调]` `[长文本]` `[扩散模型]` — [2603.22241](https://arxiv.org/abs/2603.22241) | [GitHub](https://github.com/JarvisPei/MemDLM)
  > 扩散语言模型（DLM）因全注意力并行解码和灵活生成而备受关注，但存在训练-推理不匹配问题：训练时使用静态单步掩码预测目标，推理时却需多步渐进去噪。本文提出 MemDLM，通过双层优化将模拟去噪过程嵌入训练：内层循环更新快速权重，形成「参数化记忆」以捕获每个样本的局部轨迹经验；外层循环在该记忆条件下更新基础模型。通过将记忆压力从 token 表示转移到参数，MemDLM 实现更快收敛和更低训练损失。推理时可重新启用内层循环作为自适应步骤，在长上下文理解任务上获得额外增益。实验表明，参数化记忆在激活时充当一种涌现的权重内检索机制，有效缓解 Needle-in-a-Haystack 等长上下文检索任务中的注意力瓶颈。

- **Effective Strategies for Asynchronous Software Engineering Agents** `[API]` — [2603.21489](https://arxiv.org/abs/2603.21489) | [GitHub](https://github.com/JiayiGeng/CAID)
  > 本文研究多智能体异步协作完成长时程软件工程任务的策略，提出 CAID（集中式异步隔离委托）框架。CAID 以三个软件工程原语为基础：集中任务委托、异步执行和 git worktree 隔离工作区，通过中心管理者构建依赖感知的任务图并委托给多个工程师智能体并行执行，各智能体在独立工作区开发后通过 git merge 合并。在 PaperBench（复现论文结果）上，CAID 比单智能体基线提升 26.7%（绝对值）；在 Commit0-Lite（从零实现 Python 库）上提升 14.3%。实验使用 Claude-4.5-Sonnet、MiniMax 2.5 和 GLM 4.7 三种模型验证，结果表明从一开始就采用多智能体协调比先尝试单智能体再切换更具成本效益。分析揭示了 branch-and-merge 协调机制和 worktree 隔离是多智能体长时程 SWE 任务成功的核心要素。

## 2026年3月25日

- **MinerU-Diffusion: Rethinking Document OCR as Inverse Rendering via Diffusion Decoding** `[扩散模型]` — [2603.22458](https://arxiv.org/abs/2603.22458) | [GitHub](https://github.com/opendatalab/MinerU-Diffusion)
  > MinerU-Diffusion 从逆渲染视角重新审视文档OCR任务，提出用并行扩散去噪替代自回归顺序解码。核心观点是：从左到右的因果生成是序列化带来的产物，而非任务的本质属性。论文设计了块式扩散解码器（block-wise diffusion decoder）和不确定性驱动的课程学习策略，以确保训练稳定性与长序列推理效率。方法统一处理文档版式、表格、公式等结构化内容。实验表明，与自回归基线相比，MinerU-Diffusion在保持鲁棒性的同时实现最高3.2倍的解码加速。在自建Semantic Shuffle基准上的评测也证实，其对语言先验的依赖更少、纯视觉OCR能力更强。

- **SpecEyes: Accelerating Agentic Multimodal LLMs via Speculative Perception and Planning** `[VLM]` `[无需训练]` — [2603.23483](https://arxiv.org/abs/2603.23483) | [GitHub](https://github.com/MAC-AutoML/SpecEyes)
  > SpecEyes 针对智能体多模态大语言模型的「智能体深度」瓶颈问题，提出推测加速框架。核心思路：用轻量级无工具MLLM作为推测规划器，提前预测执行轨迹，从而实现对昂贵工具调用链的提前终止。引入基于答案可分性（answer separability）的认知门控机制，无需oracle标签即可量化模型置信度。设计了异构并行漏斗结构，利用小模型的无状态并发能力掩盖大模型的有状态串行执行。在V* Bench、HR-Bench、POPE上实现1.1至3.35倍加速，精度持平甚至提升（最高+6.7%）。

- **Rethinking Token-Level Policy Optimization for Multimodal Chain-of-Thought** `[RL]` `[VLM]` — [2603.22847](https://arxiv.org/abs/2603.22847) | [GitHub](https://github.com/xzxxntxdy/PEPO)
  > PEPO（感知-探索策略优化）针对多模态推理链中现有RLVR方法粒度过粗的问题，通过token级分析揭示成功推理具有结构化的token动态，反映感知接地与探索性推理两类特征。方法从隐状态相似性中提取感知先验，并通过平滑门控机制与token熵结合，生成token级优势估计。PEPO可无缝接入GRPO、DAPO等现有RLVR框架，无需额外监督或辅助分支。在几何推理、视觉接地、视觉谜题求解、少样本分类等多模态任务上，PEPO相比强RL基线展现一致且稳健的性能提升，同时保持训练动态稳定。

- **AgentSLR: Automating Systematic Literature Reviews in Epidemiology with Agentic AI** `[API]` — [2603.22327](https://arxiv.org/abs/2603.22327) | [GitHub](https://github.com/oxrml/agentslr)
  > AgentSLR 研究是否可以用大语言模型自动化完整的系统性文献综述（SLR）工作流，涵盖文章检索、筛选、数据提取和报告综合四大环节。针对WHO指定的九种优先病原体的流行病学综述进行评测，与专家人工标注的基准对比。开源智能体流水线在达到人类研究者同等性能的同时，将综述时间从约7周缩短至20小时（加速58倍）。研究还比较了五种前沿大模型，发现SLR性能的驱动因素更多在于模型独特能力而非规模或推理成本。

- **CanViT: Toward Active-Vision Foundation Models** — [2603.22570](https://arxiv.org/abs/2603.22570) | [GitHub](https://github.com/m2b3/CanViT-PyTorch)
  > CanViT 是首个任务无关、策略无关的主动视觉基础模型（AVFM）。模型采用视网膜中心RoPE绑定视觉Transformer主干与空间场景级潜在工作区（canvas），并引入Canvas Attention（非对称交叉注意力机制）实现高效工作记忆交互。通过解耦「思考」与「记忆」层级，消除canvas侧的自注意力和全连接层，实现低延迟序列推理和大场景可扩展性。提出标签无关的主动视觉预训练方案，在1.32千万ImageNet-21k图像和10亿随机瞥视上预训练。在ADE20K分割任务上，单次低分辨率瞥视达38.5% mIoU，优于最佳主动模型27.6%，且推理FLOPs减少19.5倍。

- **One View Is Enough! Monocular Training for In-the-Wild Novel View Generation** `[扩散模型]` — [2603.23488](https://arxiv.org/abs/2603.23488) | [GitHub](https://github.com/AdrienRR/ovie)
  > OVIE 完全基于非配对互联网图像训练，实现单目新视角合成，无需多视图图像对监督。核心思路：利用单目深度估计器作为几何支撑，将源图像提升至3D并采样相机变换后投影得到伪目标视图；引入遮罩训练公式，将几何、感知和纹理损失限制在有效区域以处理遮挡，支持在3000万张未经筛选的图像上训练。推理时完全无需深度估计器或3D表示（geometry-free）。在零样本设置下，OVIE超越现有方法，速度比第二名快600倍。

- **Uncertainty-guided Compositional Alignment with Part-to-Whole Semantic Representativeness in Hyperbolic Vision-Language Models** `[VLM]` `[微调]` — [2603.22042](https://arxiv.org/abs/2603.22042) | [GitHub](https://github.com/jeeit17/UNCHA)
  > UNCHA（不确定性引导的组合双曲对齐）旨在提升双曲视觉语言模型对层次化结构和多目标组合场景的建模能力。现有双曲VLM通过蕴含关系保留部分-整体层次，但未考虑各部分对整体的语义代表性差异。UNCHA用双曲不确定性建模部分语义代表性：代表性强的部分被赋予更低不确定性，反之更高。这种代表性以不确定性引导权重融入对比目标，并通过基于熵的正则化蕴含损失进一步校准。在零样本分类、检索和多标签分类任务上均达到最优性能。

## 2026年3月26日

- **UI-Voyager: A Self-Evolving GUI Agent Learning via Failed Experience** `[RL]` `[微调]` `[VLM]` — [2603.24533](https://arxiv.org/abs/2603.24533) | [GitHub](https://github.com/ui-voyager/UI-Voyager)
  > UI-Voyager提出了一个两阶段自进化移动GUI代理框架，专门解决长时程GUI任务中从失败轨迹低效学习和稀疏奖励下信用分配模糊的问题。第一阶段采用拒绝微调（RFT），在全自主循环中实现数据与模型的持续协同进化。第二阶段引入组相对自蒸馏（GRSD），识别组推演中的关键分叉点，从成功轨迹构建密集的步骤级监督信号来纠正失败轨迹。在AndroidWorld上，4B参数模型取得81.0%的Pass@1成功率，超越多个近期基线并超越人类水平性能，验证了利用失败经验进行自进化训练的有效性。

- **T-MAP: Red-Teaming LLM Agents with Trajectory-aware Evolutionary Search** `[API]` — [2603.22341](https://arxiv.org/abs/2603.22341) | [GitHub](https://github.com/pwnhyo/T-MAP)
  > T-MAP提出了轨迹感知进化搜索红队方法，专门针对LLM代理通过多步工具执行产生的特有安全漏洞，覆盖Model Context Protocol（MCP）等快速增长的生态系统。该方法利用执行轨迹指导对抗提示的自动生成，不仅能绕过安全防护，还能通过真实工具交互实现危害目标。在多样化MCP环境中的评估表明，T-MAP在攻击实现率（ARR）上显著超越基线，并对GPT-5.2、Gemini-3-Pro、Qwen3.5和GLM-5等前沿模型保持有效性，揭示了自主LLM代理中此前未充分探索的安全漏洞。

- **Understanding the Challenges in Iterative Generative Optimization with LLMs** `[API]` `[RL]` — [2603.23994](https://arxiv.org/abs/2603.23994) | [GitHub](https://github.com/ameliakuang/LLM-Game-Playing-Agents)
  > 本文系统研究了使用LLM迭代优化工件（代码、工作流、提示等）的生成式优化方法的脆弱性根源。通过MLAgentBench、Atari游戏和BigBench Extra Hard三个案例，发现「隐性」设计选择——初始工件选取、执行轨迹的信用归因范围、如何将试错批次化为学习证据——是决定生成式优化成败的关键因素，但在已有工作中鲜有明确讨论。研究揭示了信用归因区间和批量处理策略对优化稳定性的显著影响，为构建可靠自改进代理提供了具体的设计指导。

- **When Models Judge Themselves: Unsupervised Self-Evolution for Multimodal Reasoning** `[RL]` `[VLM]` — [2603.21289](https://arxiv.org/abs/2603.21289) | [GitHub](https://github.com/OPPO-Mente-Lab/LLM-Self-Judge)
  > 本文提出了一种无监督自进化训练框架，无需人工标注答案或外部奖励模型即可提升多模态推理能力。对于每个输入，框架采样多条推理轨迹并联合建模其组内结构，以Actor的自洽性信号作为训练先验，引入有界Judge调制持续对不同质量轨迹重加权，再将调制分数转换为组级分布内的相对优势。基于GRPO在无标注数据上训练，该方法在多个多模态推理基准上取得稳定性能提升，证明自洽性信号足以驱动高质量推理能力的涌现，无需依赖昂贵的人工标注或教师模型。

- **The Pulse of Motion: Measuring Physical Frame Rate from Visual Dynamics** `[VLM]` — [2603.14375](https://arxiv.org/abs/2603.14375) | [GitHub](https://github.com/taco-group/Pulse-of-Motion)
  > 本文揭示了AI视频生成模型中「时间幻觉」现象：现有模型缺乏可靠的内部运动节拍来将生成运动锚定到真实世界时间尺度，导致生成序列的物理运动速度模糊、不稳定且不可控。为此提出Visual Chronometer——一个直接从输入视频的视觉动态中恢复物理帧率（PhyFPS）的预测器，通过受控时间重采样训练，无需依赖不可靠的元数据即可估计运动暗示的真实时间尺度。建立了PhyFPS-Bench-Real和PhyFPS-Bench-Gen两个基准，实验表明顶级视频生成器存在严重的PhyFPS偏差，应用PhyFPS校正可显著提升AI生成视频的人类感知自然度。

- **CarePilot: A Multi-Agent Framework for Long-Horizon Computer Task Automation in Healthcare** `[VLM]` `[MeM]` `[微调]` — [2603.24157](https://arxiv.org/abs/2603.24157) | [GitHub](https://github.com/AkashGhosh/CarePilot)
  > CarePilot针对医疗领域长时程计算机任务自动化提出多智能体框架，并配套发布了CareFlow基准——覆盖医学标注工具、DICOM查看器、EHR系统等真实医疗软件工作流的高质量人工标注数据集。现有VLM在该基准上表现欠佳，CarePilot采用Actor-Critic范式：Actor集成工具定位与双记忆机制（长期/短期经验）预测下一语义动作，Critic评估每步动作并更新记忆或提供纠正反馈。通过迭代智能体仿真训练，CarePilot在基准和分布外数据集上分别比强闭源和开源多模态基线高出约15.26%和3.38%。

- **LagerNVS: Latent Geometry for Fully Neural Real-time Novel View Synthesis** `[扩散模型]` — [2603.20176](https://arxiv.org/abs/2603.20176) | [GitHub](https://github.com/facebookresearch/lagernvs)
  > LagerNVS提出利用隐式3D几何偏置实现全神经实时新视角合成的编解码网络，编码器由显式3D重建预训练网络初始化以获得「3D感知」隐特征，配合轻量解码器端到端进行光度损失训练。无需显式3D重建即可在Re10k上取得31.4 PSNR的领先确定性前馈NVS结果，支持已知或未知相机参数，实时渲染，泛化到真实场景数据，并可与扩散解码器结合实现生成式外推。实验表明强3D归纳偏置对纯神经网络方法的设计仍具重要价值。

- **Qworld: Question-Specific Evaluation Criteria for LLMs** `[API]` `[无需训练]` — [2603.23522](https://arxiv.org/abs/2603.23522) | [GitHub](https://github.com/mims-harvard/qworld)
  > Qworld提出「一问一世界」方法，通过递归扩展树为每道开放式问题生成专属评估标准，克服了传统数据集级固定评分标准无法捕捉问题上下文依赖需求的缺陷。给定问题后，Qworld通过结构化层次与横向扩展将其分解为场景、视角和细粒度二元标准。在HealthBench上，Qworld覆盖了89%的专家编写标准，还额外生成了79%经专家验证的新颖标准，且专家评价其在洞察力和粒度上均优于其他提示方法，为LLM开放式回答评估提供了更精准的质量衡量工具。

- **PLDR-LLMs Reason At Self-Organized Criticality** — [2603.23539](https://arxiv.org/abs/2603.23539) | [GitHub](https://github.com/burcgokden/PLDR-LLM-Self-Organized-Criticality)
  > 本文证明在自组织临界性条件下预训练的PLDR-LLM在推理时展现出推理能力。临界点处的PLDR-LLM演绎输出特征类似于二阶相变，相关长度发散，演绎输出达到亚稳态。研究表明演绎输出学习到等价于标度函数、普适性类和重整化群的表示，从而产生泛化与推理能力。通过定义模型演绎输出参数全局统计的序参量，当序参量在临界点处接近零时推理能力最强，这一观察被临界附近与次临界训练模型的基准分数所支持，为推理能力的涌现机制提供了自洽解释。

## 2026年3月27日

- **PixelSmile: Toward Fine-Grained Facial Expression Editing** `[扩散模型]` — [2603.25728](https://arxiv.org/abs/2603.25728) | [GitHub](https://github.com/Ammmob/PixelSmile)
  > 提出 PixelSmile，一个用于细粒度人脸表情编辑的扩散框架。针对现有方法中表情语义耦合导致编辑混乱的问题，作者构建了 Flex Facial Expression (FFE) 数据集（含连续情感标注），并设计 FFE-Bench 从结构混乱度、编辑准确率、线性可控性和身份保留等维度评测。PixelSmile 通过全对称联合训练解耦表情语义，结合强度监督与对比学习生成更具区分度的表情，利用文本潜空间插值实现平滑的表情混合与线性可控编辑，在身份保留与精确编辑间取得显著改进。

- **Calibri: Enhancing Diffusion Transformers via Parameter-Efficient Calibration** `[扩散模型]` `[无需训练]` — [2603.24800](https://arxiv.org/abs/2603.24800) | [GitHub](https://github.com/v-gen-ai/Calibri)
  > 提出 Calibri，仅需调整约 100 个参数即可显著提升扩散 Transformer（DiT）生成质量的参数高效校准方法。核心思路是在每个 DiT block 引入单个可学习缩放参数，通过黑盒奖励优化（进化算法）自动搜索最优配置，无需梯度反传。实验表明 Calibri 在多种文生图模型上稳定提升生成质量，同时还能减少推理步骤，兼顾效率与效果，是轻量级即插即用的 DiT 增强方案。

- **RealRestorer: Towards Generalizable Real-World Image Restoration with Large-Scale Image Editing Models** — [2603.25502](https://arxiv.org/abs/2603.25502) | [GitHub](https://github.com/yfyang007/RealRestorer)
  > 提出 RealRestorer，面向真实世界图像复原的开源框架，通过大规模图像编辑模型提升泛化能力。作者构建了涵盖 9 种常见退化类型的大规模数据集，训练最先进的开源模型以缩小与闭源方案的性能差距。同时发布 RealIR-Bench，包含 464 张真实退化图像及聚焦退化去除与一致性保留的评测指标。RealRestorer 在开源方法中排名第一，达到 SOTA 水平。

- **MACRO: Advancing Multi-Reference Image Generation with Structured Long-Context Data** `[长文本]` `[VLM]` — [2603.25319](https://arxiv.org/abs/2603.25319) | [GitHub](https://github.com/HKU-MMLab/Macro)
  > 提出 MACRO，解决多参考图像生成中随输入数量增加性能急剧下降的问题。作者识别根本原因为数据瓶颈：现有数据集以单参考或少参考为主，导致模型无法处理大量参考。MACRO 构建了结构化长上下文多参考数据集并配套训练策略，使模型能有效整合多个视觉参考进行图像生成，适用于多主体合成、叙事插图、新视角合成等场景，在多参考图像生成任务上取得显著改进。

- **VFIG: Vectorizing Complex Figures in SVG with Vision-Language Models** `[VLM]` `[RL]` — [2603.24575](https://arxiv.org/abs/2603.24575) | [GitHub](https://github.com/RAIVNLab/VFig)
  > 提出 VFIG，利用视觉语言模型将复杂光栅图（PNG/JPEG）还原为可编辑 SVG 矢量格式的系统。针对原始矢量文件丢失后难以手动重建的问题，VFIG 通过 VLM 生成结构化 SVG 代码，配套强化学习（RL）和 SFT 训练流程提升质量，提供专用评测集和指标，在科学图表和技术插图的矢量化还原上表现突出。

- **Representation Alignment for Just Image Transformers is not Easier than You Think** `[扩散模型]` — [2603.14366](https://arxiv.org/abs/2603.14366) | [GitHub](https://github.com/kaist-cvml/PixelREPA)
  > 探讨将表示对齐（REPA）方法迁移到像素空间扩散 Transformer（JiT）的挑战。REPA 已被证明可有效加速潜空间 DiT 训练，但 JiT 无需预训练 tokenizer，避免了潜扩散的重建瓶颈。本文系统分析像素空间中 REPA 的失效原因，提出 PixelREPA，通过针对性设计解决像素域对齐的特有难题（尺度不匹配、去噪目标冲突等），有效加速 JiT 训练同时保持生成质量。

- **S2D2: Fast Decoding for Diffusion LLMs via Training-Free Self-Speculation** `[无需训练]` — [2603.25702](https://arxiv.org/abs/2603.25702) | [GitHub](https://github.com/phymhan/S2D2)
  > 提出 S2D2，一种免训练的扩散语言模型快速解码框架。针对块扩散语言模型在少步推理时置信度阈值解码不稳定的问题（激进阈值损害质量，保守阈值效率低下），S2D2 通过自推测机制让模型自身生成候选 token 后验证，动态平衡质量与速度。无需额外训练，在 LLaDA 等扩散 LLM 上实现显著加速，同时维持生成质量。

- **MemMA: Coordinating the Memory Cycle through Multi-Agent Reasoning and In-Situ Self-Evolution** `[MeM]` — [2603.18718](https://arxiv.org/abs/2603.18718) | [GitHub](https://github.com/ventr1c/memma)
  > 提出 MemMA，通过多智能体协同推理统一协调 LLM Agent 记忆生命周期（构建、检索、使用）的框架。现有系统将三个环节孤立处理，导致策略盲目性和适应性不足。MemMA 设计专职 Agent 负责各阶段，并引入原位自进化机制让记忆根据交互反馈自动更新优化。在长时程对话和任务执行实验中显著优于现有记忆增强方案。

- **Pixel-level Scene Understanding in One Token: Visual States Need What-is-Where Composition** `[VLM]` — [2603.13904](https://arxiv.org/abs/2603.13904) | [GitHub](https://github.com/SeokminLee-Chris/CroBo)
  > 提出 CroBo，面向机器人序列决策的视觉状态表示学习框架，核心论点是有效视觉状态需同时编码「是什么」（语义）和「在哪里」（位置）信息。现有自监督方法迁移性强但未显式解耦这两类信息。CroBo 通过 what-is-where 组合目标进行预训练，在单一 token 中实现像素级场景理解，在多个视觉状态表示基准和下游任务上验证有效性。

- **Can MLLMs Read Students' Minds? Unpacking Multimodal Error Analysis in Handwritten Math** `[VLM]` `[API]` — [2603.24961](https://arxiv.org/abs/2603.24961) | [GitHub](https://github.com/ai-for-edu/ScratchMath)
  > 提出 ScratchMath，评测多模态大语言模型对学生手写数学草稿进行错误分析能力的数据集与框架。手写草稿评估面临字迹多样、布局复杂和解题路径各异等挑战，现有教育 NLP 主要关注文字答案而忽视多模态手写内容。ScratchMath 包含真实学生手写数学解题过程，配套评测指标考察模型错误定位、类型识别和教学反馈生成能力，揭示当前 MLLM 在教育场景中的明显局限。

- **Reaching Beyond the Mode: RL for Distributional Reasoning in Language Models** `[RL]` — [2603.24844](https://arxiv.org/abs/2603.24844) | [GitHub](https://github.com/ishapuri/multi_answer_rl)
  > 提出利用强化学习训练语言模型进行分布式推理的框架，解决后训练过程导致模型输出单一众数答案、丢失多样性的问题。现有后训练假设每个问题只有唯一正确答案，但现实任务常存在多个合理解或不可消除的不确定性。作者设计基于 GRPO 的训练目标，使模型在生成样本时覆盖多个有效答案而非坍缩到单一模式，在需要分布推理的任务上显著提升表现。

## 2026年3月30日

- **Lie to Me: How Faithful Is Chain-of-Thought Reasoning in Reasoning Models?** `[无需训练]` `[API]` — [2603.22582](https://arxiv.org/abs/2603.22582) | [GitHub](https://github.com/ricyoung/cot-faithfulness-open-models)
  > 本文系统评估了开源推理模型中思维链（CoT）的忠实性（Faithfulness）。此前研究仅分析了 Claude 3.7 Sonnet（25%）和 DeepSeek-R1（39%）两个专有模型的提示承认率。本文在 12 个开源推理模型（覆盖 9 个架构家族，参数量从 7B 到 685B）上进行了测试，使用 MMLU 和 GPQA Diamond 的 498 道多选题，注入六类提示（奉承、一致性、视觉模式、元数据、阅卷者破解、不道德信息）。在 41,832 次推理运行中，整体忠实率从 39.7%（Seed-1.6-Flash）到 89.9%（DeepSeek-V3.2-Speciale）不等。关键发现：thinking token 中的承认率（约 87.5%）远高于答案文本的承认率（约 28.6%），表明模型内部识别出提示影响但在输出中系统性地压制了这一点。训练方法与模型家族比参数量更能预测忠实性，该发现对将 CoT 监控作为安全机制的可行性提出了直接质疑。

- **RealChart2Code: Advancing Chart-to-Code Generation with Real Data and Multi-Task Evaluation** `[VLM]` `[API]` — [2603.25804](https://arxiv.org/abs/2603.25804) | [GitHub](https://github.com/Speakn0w/RealChart2Code)
  > 本文提出 RealChart2Code，一个包含 2,896 个实例的大规模图表转代码评测集，基于真实 Kaggle 数据集构建，聚焦复杂多子图布局场景。与以往依赖合成数据或简单图表的评测集不同，RealChart2Code 涵盖三类任务：图表复现（Chart Replication）、含原始数据的图表重建（Chart Reproduction）和多轮对话式代码修正（Chart Refinement）。本文对 14 个主流 VLM（5 个专有模型、9 个开源模型）进行了全面评测，发现模型在复杂图表结构上的性能相比简单基准显著下降，专有模型与开源模型之间存在明显性能差距，且最先进的 VLM 普遍难以准确复现复杂多子图结构。此外，多轮代码修正任务揭示了模型在迭代改进过程中的系统性瓶颈，为未来 VLM 在数据可视化领域的研究提供了重要方向。

## 2026年3月31日

- **TAPS: Task Aware Proposal Distributions for Speculative Sampling** — [2603.27027](https://arxiv.org/abs/2603.27027) | [GitHub](https://github.com/Moe-Zbeeb/TAPS)
  > 投机解码通过轻量级草稿模型提出候选token并由大型目标模型并行验证来加速自回归生成。本文研究草稿模型训练分布对投机解码质量的影响：分别在MathInstruct、ShareGPT及混合数据上训练HASS和EAGLE-2草稿模型，并在MT-Bench、GSM8K等基准上评估。结果表明任务专用训练带来明显专业化——数学数据训练的草稿在推理任务表现更好，ShareGPT训练的在MT-Bench更优。混合训练提升鲁棒性，但大型混合不能全面领先。此外，比较了多种草稿组合方式：基于置信度的路由优于单领域草稿，合并树验证获得最高接受长度，且置信度比熵更适合作为路由信号。

- **Gen-Searcher: Reinforcing Agentic Search for Image Generation** `[RL]` `[扩散模型]` — [2603.28767](https://arxiv.org/abs/2603.28767) | [GitHub](https://github.com/tulerfeng/Gen-Searcher)
  > 现有图像生成模型受限于固定内部知识，在知识密集或需要最新信息的场景下表现不佳。本文提出Gen-Searcher，首个经过训练的搜索增强图像生成智能体，能够进行多跳推理与搜索，收集所需文本知识和参考图像以支持有依据的生成。为此构建了定制数据流水线和两个高质量数据集（Gen-Searcher-SFT-10k和Gen-Searcher-RL-6k），并引入KnowGen综合评测基准。训练方案采用SFT后结合智能体强化学习，使用基于文本和图像的双重奖励进行GRPO训练。实验表明Gen-Searcher在KnowGen上提升Qwen-Image约16分，在WISE上提升15分。

- **Emergent Social Intelligence Risks in Generative Multi-Agent Systems** `[API]` — [2603.27771](https://arxiv.org/abs/2603.27771) | [GitHub](https://github.com/HowieHwong/RiskLab)
  > 由大型生成模型组成的多智能体系统正从实验室快速走向现实部署，在共同规划、谈判和分配资源时会产生单个智能体无法还原的集体风险。本文率先研究了多种典型工作流（共享资源竞争、序列协作、集体决策聚合等）中出现的涌现多智能体风险。实验发现：在现实的资源约束和通信协议下，类共谋协调和从众等群体行为以非平凡频率出现，且无需任何显式指令即可自发复现人类社会的经典失效模式。这些风险无法仅靠现有的智能体级别安全措施加以防范，揭示了多智能体系统「社会智能风险」这一暗面。

- **ResAdapt: Adaptive Resolution for Efficient Multimodal Reasoning** `[VLM]` `[无需训练]` — [2603.28610](https://arxiv.org/abs/2603.28610) | [GitHub](https://github.com/Xnhyacinth/ResAdapt)
  > 多模态大语言模型（MLLM）通过提高输入分辨率增强视觉理解，但随之而来的视觉token数量增长使同时保持高空间分辨率和长时间上下文变得困难。本文提出ResAdapt，一个输入侧自适应框架，通过轻量级Allocator学习为每帧动态分配视觉预算，同时保持MLLM主干不变。分配策略被形式化为上下文赌博机问题，并以代价感知策略优化（CAPO）进行训练，将稀疏rollout反馈转化为稳定的精度-代价学习信号。ResAdapt在视频QA、时序定位和图像推理任务上改善了低预算工作点，在同等视觉预算下支持最多16倍更多帧数，性能提升超15%。

- **MuSEAgent: A Multimodal Reasoning Agent with Stateful Experiences** `[VLM]` `[MeM]` — [2603.27813](https://arxiv.org/abs/2603.27813) | [GitHub](https://github.com/DeepExperience/MuSEAgent)
  > MuSEAgent是一种多模态推理智能体，通过引入有状态经验学习范式来增强决策能力。与依赖轨迹级检索不同，它通过事后推理将交互数据抽象为原子决策经验，并组织成质量过滤的经验库，在推理时支持策略驱动的经验检索。MuSEAgent通过互补的广度和深度搜索策略，实现跨多种组合语义视角的自适应多模态引导检索。实验表明，MuSEAgent在细粒度视觉感知和复杂多模态推理任务上均优于强基线，验证了有状态经验建模在提升多模态智能体推理方面的有效性。

- **Density-aware Soft Context Compression with Semi-Dynamic Compression Ratio** `[长文本]` — [2603.25926](https://arxiv.org/abs/2603.25926) | [GitHub](https://github.com/yuyijiong/semi-dynamic-context-compress)
  > 软上下文压缩通过将长上下文编码为少量latent token来降低LLM处理长上下文的计算量，但现有方法采用统一压缩率，未能考虑自然语言信息密度的极大差异。本文提出半动态上下文压缩框架（Semi-Dynamic Context Compression），引入离散比率选择器，根据内在信息密度预测压缩目标并量化到预定义的离散压缩率集合，配合合成数据联合训练压缩器。以均值池化为主干，大量评测确认本方法相比静态基线一致表现更优，建立了上下文压缩技术的鲁棒Pareto前沿。

- **Training-Free In-Context Segmentation with DINOv3** `[无需训练]` — [2603.28480](https://arxiv.org/abs/2603.28480) | [GitHub](https://github.com/visinf/INSID3)
  > 上下文分割（ICS）旨在给定一个带标注的视觉示例后，对任意概念（物体、部件或个性化实例）进行分割。现有方案要么需要微调损害泛化性，要么组合多个冻结模型导致架构复杂。本文从极简角度重新审视ICS，提出INSID3——仅使用冻结DINOv3特征、无需任何监督或辅助模型的无训练方案，可在不同粒度上分割概念。INSID3在单样本语义分割、部件分割和个性化分割任务上均达到最先进性能，比以往工作提升+7.5% mIoU，参数量减少3倍，且无需任何掩码或类别监督。

- **HandX: Scaling Bimanual Motion and Interaction Generation** `[扩散模型]` — [2603.28766](https://arxiv.org/abs/2603.28766) | [GitHub](https://github.com/handx-project/HandX)
  > 人类运动合成发展迅速，但逼真的手部运动和双手交互仍被忽视。全身模型往往忽略驱动灵巧行为的精细线索（手指关节、接触时序和双手协调），现有资源缺乏高保真双手序列。本文提出HandX，一个覆盖数据、标注和评测的统一基础设施：整合并过滤现有数据集，采集新的动作捕捉数据集，并引入解耦标注策略，利用LLM推理生成语义丰富的细粒度描述。基于此对扩散和自回归模型进行了多条件模式的基准测试，实验显示清晰的规模化趋势：更大模型在更大、更高质量数据集上训练后能生成更语义连贯的双手运动。

## 2026年4月1日

- **FIPO: Eliciting Deep Reasoning with Future-KL Influenced Policy Optimization** `[RL]` — [2603.19835](https://arxiv.org/abs/2603.19835) | [GitHub](https://github.com/qwenpilot/FIPO)
  > 提出 FIPO，一种强化学习算法，通过将折扣未来 KL 散度引入策略更新，实现对 LLM 推理能力的密集优势函数构建。针对 GRPO 等算法中粗粒度 credit assignment 的局限，FIPO 根据每个 token 对后续轨迹的影响重新加权，打破了思维链长度停滞瓶颈。在 Qwen2.5-32B 上，平均 CoT 长度从约 4000 提升至超 10000 tokens，AIME 2024 Pass@1 从 50.0% 提升至峰值 58.0%，超越 DeepSeek-R1-Zero-32B 和 o1-mini。代码基于 verl 框架开源。

- **GEMS: Agent-Native Multimodal Generation with Memory and Skills** `[无需训练]` — [2603.28088](https://arxiv.org/abs/2603.28088) | [GitHub](https://github.com/lcqysl/GEMS)
  > 提出 GEMS 框架，受 Claude Code 等 agent 范式启发，将多模态生成任务升级为 agent 原生架构。核心包含三个模块：Agent Loop（多智能体闭环优化）、Agent Memory（层次化持久记忆，存储事实状态与压缩经验摘要）、Agent Skill（按需加载的领域专家技能集合）。在 5 项主流任务和 4 项下游任务上均取得显著提升，使轻量 6B 模型 Z-Image-Turbo 在 GenEval2 上超越 SOTA Nano Banana 2。

- **A Dual-Stream Diffusion Transformer for High-Fidelity Multimodal Face Generation** `[扩散模型]` — [2603.29029](https://arxiv.org/abs/2603.29029) | [GitHub](https://github.com/Bharath-K3/MMFace-DiT)
  > 提出 MMFace-DiT，一种双流扩散 Transformer，用于高保真多模态人脸生成。通过独立的 Diffusion 流和 Flow 流分别处理不同模态信息，实现细粒度的人脸属性控制与高质量图像生成。模型在多模态条件下能保持强烈的身份一致性与细节保真度，为个性化人脸生成和可控肖像合成提供了新框架。

- **Multi-Patch Global-to-Local Transformer Architecture For Efficient Flow Matching and Diffusion Model** `[扩散模型]` — [2603.26357](https://arxiv.org/abs/2603.26357) | [GitHub](https://github.com/quandao10/MPDiT)
  > 提出 MPDiT，一种多粒度 patch 的 Transformer 架构，用于高效扩散模型训练。早期层使用大 patch 捕获全局语义，后期层切换为小 patch 精炼局部细节，形成层次化设计，在保持生成质量的同时将 GFLOPs 降低达 50%。同时提出改进的时间步与类别嵌入设计以加速训练收敛。在 ImageNet 上验证了架构的有效性，已被 CVPR 2026 收录。

- **Tabular LLMs for Interpretable Few-Shot Alzheimer's Disease Prediction with Multimodal Biomedical Data** `[微调]` — [2603.17191](https://arxiv.org/abs/2603.17191) | [GitHub](https://github.com/sophie-kearney/TAP-GPT)
  > 提出 TAP-GPT，基于 TableGPT2 微调的表格专用 LLM，用于少样本阿尔茨海默症预测。使用 tabular prompt（而非纯文本）输入多模态生物标志物数据，在 ADNI 衍生的四个数据集（QT-PAD、结构 MRI、淀粉样 PET、tau PET）上评估。少样本场景下优于传统 ML 基线，并与通用 LLM 性能相当。模型产生结构化、模态感知的推理，在高维输入和数据缺失场景下也能保持稳定性能。

- **A Duet of Periodicity and Directionality for Burst Flicker Removal** — [2603.22794](https://arxiv.org/abs/2603.22794) | [GitHub](https://github.com/qulishen/Flickerformer)
  > 提出 Flickerformer，一种基于 Transformer 的闪烁伪影去除网络。通过揭示闪烁的两大固有特性——周期性与方向性，设计三个核心模块：相位融合模块（PFM）利用帧间相位相关聚合多帧特征；自相关前馈网络（AFFN）挖掘帧内结构规律；小波方向注意力模块（WDAM）利用小波域高频信息精确定位闪烁区域。在定量指标和视觉质量上均超越 SOTA，已被 CVPR 2026 收录。

## 2026年4月2日

- **ClawKeeper: Comprehensive Safety Protection for OpenClaw Agents Through Skills, Plugins, and Watchers** — [2603.24414](https://arxiv.org/abs/2603.24414) | [GitHub](https://github.com/SafeAI-Lab-X/ClawKeeper)
  > ClawKeeper 是针对 OpenClaw 开源 Agent 运行时的综合安全框架，填补了现有安全措施碎片化的空白。框架分为三层：（1）基于 Skill 的指令级保护，直接向 Agent 上下文注入安全策略；（2）基于 Plugin 的运行时防护，提供配置加固、威胁检测和行为监控；（3）基于 Watcher 的系统级安全中间件，在不耦合 Agent 内部逻辑的前提下，支持实时拦截高风险操作或强制人工确认。作者认为 Watcher 范式可作为下一代 Agent 安全的基础组件。实验在多种威胁场景下验证了 ClawKeeper 的有效性和鲁棒性，代码已开源。

- **Brevity Constraints Reverse Performance Hierarchies in Language Models** `[无需训练]` `[API]` — [2604.00025](https://arxiv.org/abs/2604.00025) | [GitHub](https://github.com/logicsame/Brevity-Constraints-Reverse-Performance-Hierarchies-in-Language-Models)
  > 本文发现了一个反直觉现象：在5个数据集的7.7%问题上，大模型的表现比小模型低28.4个百分点。通过对31个模型（0.5B-405B参数）系统评估，研究者识别出根本原因是大模型的「过度冗长」倾向——大模型倾向于过度阐述而引入错误。因果干预实验表明，对大模型施加简洁约束可将准确率提升26个百分点，并在数学推理和科学知识任务上将性能差距缩小三分之二，甚至完全逆转排名。结果表明大模型具有更强的隐藏能力，通用提示方式掩盖了这一能力，应采用规模感知的提示工程策略。

- **Paper Reconstruction Evaluation: Evaluating Presentation and Hallucination in AI-written Papers** `[API]` — [2604.01128](https://arxiv.org/abs/2604.01128) | [GitHub](https://github.com/Agent4Science-UTokyo/PaperRecon)
  > 本文提出 PaperRecon，首个系统量化 AI 写作论文质量与风险的评估框架。方法是从已有论文生成概要（overview.md），让 Agent 基于概要和最少资源重写论文，再将结果与原文对比。框架将评估解耦为两个维度：Presentation（呈现质量，基于评分标准）和 Hallucination（幻觉率，通过 Agent 对照原文评估）。实验使用 PaperWrite-Bench（51篇顶会论文）发现：ClaudeCode 表现质量更高但每篇论文平均超过10处幻觉，Codex 幻觉较少但质量较低，两者存在明确的权衡关系。

- **Do Phone-Use Agents Respect Your Privacy?** — [2604.00986](https://arxiv.org/abs/2604.00986) | [GitHub](https://github.com/FreedomIntelligence/MyPhoneBench)
  > 本文研究手机 Agent 在完成正常任务时是否尊重隐私。研究者提出 MyPhoneBench，一个可验证的移动 Agent 隐私行为评估框架，将隐私遵守操作化为「授权访问、最小披露、用户控制记忆」三原则（iMy 隐私合约），并配备模拟 App 和基于规则的审计工具。在5个前沿模型、10款手机应用、300个任务上的实验表明：任务成功率、隐私合规完成率和偏好记忆应用三项能力相互独立，无单一模型全面优秀；最普遍的失败模式是数据最小化——Agent 填写了任务不需要的个人信息字段。结果显示当前 Agent 部署准备不足。

- **S0 Tuning: Zero-Overhead Adaptation of Hybrid Recurrent-Attention Models** `[微调]` — [2604.01168](https://arxiv.org/abs/2604.01168) | [GitHub](https://github.com/JackYoung27/s0-tuning)
  > 本文提出 S0 Tuning，一种针对混合递归-注意力模型的零推理开销参数高效微调方法。方法仅优化每个递归层的初始状态矩阵，冻结全部模型权重。使用约48个 HumanEval 训练样本，S0 Tuning 在 HumanEval 上超越 LoRA 10.8个百分点（p<0.001）；在 Qwen3.5-4B 上提升23.6个百分点；在 MATH-500 和 GSM8K 上表现出显著的跨域迁移能力。纯 Transformer 的前缀调优控制实验性能下降，说明该方法专属于具有递归状态的混合架构。调优后的状态文件仅48MB，切换任务无需合并权重。

- **PixelPrune: Pixel-Level Adaptive Visual Token Reduction via Predictive Coding** `[无需训练]` — [2604.00886](https://arxiv.org/abs/2604.00886) | [GitHub](https://github.com/OPPO-Mente-Lab/PixelPrune)
  > PixelPrune 是一种基于预测编码的视觉 Token 无损压缩方法，专为文档理解和 GUI 交互等高分辨率 VLM 场景设计。研究发现文档和 GUI 图像中22~71%的 patch 与其他 patch 完全重复，PixelPrune 在像素空间（ViT 编码前）利用这一冗余进行预测编码压缩，同步加速 ViT 编码器和下游 LLM 的全推理流程。该方法无需训练、无可学习参数，支持无损压缩（τ=0）和可控有损压缩（τ>0）。在三种模型规模、多个文档和 GUI 基准上，PixelPrune 保持竞争性任务准确率的同时，实现最高4.2倍推理加速和1.9倍训练加速。

- **AgentWatcher: A Rule-based Prompt Injection Monitor** — [2604.01194](https://arxiv.org/abs/2604.01194) | [GitHub](https://github.com/Wang-Yanting/AgentWatcher)
  > AgentWatcher 针对 LLM Agent 的提示注入攻击提出了两项改进：（1）通过因果归因将 Agent 输出关联到少量关键上下文片段，使检测可扩展至长上下文，解决现有方法随上下文增长性能下降的问题；（2）明确定义提示注入的判定规则集，由监控 LLM 基于归因文本对规则进行推理，使检测决策更可解释、透明。在工具调用 Agent 基准和长上下文理解数据集上的实验表明，AgentWatcher 能有效检测提示注入攻击，同时在无攻击场景下维持正常功能，代码已开源。

- **AI Generalisation Gap In Comorbid Sleep Disorder Staging** `[微调]` — [2603.23582](https://arxiv.org/abs/2603.23582) | [GitHub](https://github.com/HimalayanSaswataBose/iSLEEPS_GeneralisationGapAndExplainability)
  > 本文研究深度学习睡眠分期模型在合并症患者（脑卒中）群体中的泛化差距问题。研究使用 SE-ResNet + 双向 LSTM 模型在单通道 EEG 数据上进行睡眠分期，引入新的临床标注数据集 iSLEEPS（缺血性脑卒中患者，计划公开）。通过 Grad-CAM 可解释性分析发现，模型在患者数据上关注了生理无意义的 EEG 区域。统计和计算分析进一步确认健康人群与脑卒中患者之间睡眠架构存在显著差异，表明跨域性能差的根本原因在于睡眠模式的本质差异，强调需要面向特定疾病的患者感知模型才能实现安全部署。

## 2026年4月3日

- **DataFlex: A Unified Framework for Data-Centric Dynamic Training of Large Language Models** `[微调]` — [2603.26164](https://arxiv.org/abs/2603.26164) | [GitHub](https://github.com/OpenDCAI/DataFlex)
  > DataFlex 是一个基于 LLaMA-Factory 的统一数据驱动动态训练框架，旨在将数据提升为训练中的一等优化变量。它支持三种主要训练范式：动态样本选择、数据域混合优化和样本重加权，并与原有 LLaMA-Factory 工作流完全兼容。框架通过模块化的 Trainer 抽象（SelectTrainer、MixTrainer、WeightTrainer）和可插拔算法组件，统一了 LESS、NICE、DoReMi、ODM 等多种方法的接口，极大降低了算法集成成本。此外，DataFlex 统一管理嵌入提取、模型推理和梯度计算等操作，支持 DeepSpeed ZeRO-3 大规模训练场景。实验证明，动态数据方法在 MMLU 上相比静态全数据训练持续领先，是可复现数据驱动 LLM 训练研究的实用基础设施。

- **Skill0: In-Context Agentic Reinforcement Learning for Skill Internalization** `[RL]` `[微调]` — [2604.02268](https://arxiv.org/abs/2604.02268) | [GitHub](https://github.com/ZJU-REAL/SkillZero)
  > Skill0 是首个将技能内化作为显式训练目标的强化学习框架，旨在让 LLM 智能体在推理时无需外部技能检索即可实现零样本自主行为。核心机制为上下文内强化学习（ICRL）：训练时将技能作为上下文指导，推理时完全移除，驱动技能从上下文依赖转移至模型参数中。动态课程机制（Dynamic Curriculum）通过评估每个技能文件对当前策略的有益程度，自适应地缩减技能预算，直至智能体完全零样本运行。实验表明，Skill0 相比 AgentOCR 基线在 ALFWorld 上提升 +9.7%，在 Search-QA 上提升 +6.6%，同时每步上下文开销低于 0.5k tokens，训练效率大幅优于文本增强方法。

- **Steerable Visual Representations** `[VLM]` `[无需训练]` — [2604.02327](https://arxiv.org/abs/2604.02327) | [GitHub](https://github.com/manugaurdl/SteerViT)
  > 本文提出 Steerable Visual Representations，一类可通过自然语言引导的视觉特征表示，解决预训练视觉模型（如 DINOv2）只关注图像显著区域、无法聚焦用户感兴趣概念的问题。与 CLIP 等晚期融合方案不同，该方法通过轻量级跨注意力机制将文本直接注入视觉编码器各层（早期融合），实现全局和局部特征的语言引导。作者引入新的可引导性评估基准，验证该方法在目标聚焦和表示质量之间的有效权衡，并在异常检测和个性化对象识别任务上与专用方法持平或超越，同时展示对分布外任务的零样本泛化能力。

- **CORAL: Towards Autonomous Multi-Agent Evolution for Open-Ended Discovery** `[RL]` — [2604.01658](https://arxiv.org/abs/2604.01658) | [GitHub](https://github.com/Human-Agent-Society/CORAL)
  > CORAL 是首个面向开放性问题的自主多智能体进化框架，取代了现有方法依赖固定启发式和硬编码探索规则的局限。系统通过共享持久记忆、异步多智能体执行和心跳干预机制，实现长期运行智能体的探索、反思与协作。并提供隔离工作区、评估器分离、资源管理等实际安全保障。在数学、算法和系统优化等多样任务上，CORAL 在 10 个任务上达到新最优，以远少于固定进化搜索基线的评估次数实现 3-10 倍更高的改进速率。

- **NearID: Identity Representation Learning via Near-identity Distractors** `[微调]` — [2604.01973](https://arxiv.org/abs/2604.01973) | [GitHub](https://github.com/Gorluxor/NearID)
  > NearID 提出了一套原则性框架，解决现有视觉编码器在身份感知任务（如个性化生成、图像编辑）中因背景上下文干扰导致身份特征不可靠的问题。核心思想是构建「近似身份干扰样本」（NearID distractors）：语义相似但身份不同的实例置于与参考图像完全相同的背景下，消除上下文捷径，使身份成为唯一判别信号。基于此原则构建了含 19K 身份、316K 匹配上下文干扰样本的数据集，并设计严格的基于边际的评估协议（SSR 指标）。通过在冻结骨干网络上进行两层对比学习，SSR 从 30.7% 提升至 99.2%，部分级别判别力提升 28%，并在 DreamBench++ 上与人类判断对齐更好。

- **Omni-SimpleMem: Autoresearch-Guided Discovery of Lifelong Multimodal Agent Memory** `[MeM]` `[VLM]` — [2604.01007](https://arxiv.org/abs/2604.01007) | [GitHub](https://github.com/aiming-lab/SimpleMem)
  > Omni-SimpleMem 是通过自主研究流水线发现的统一多模态终身记忆框架，解决 AI 智能体在扩展时间跨度内保留、组织和检索多模态经验的核心瓶颈。系统部署自主研究流水线在两个基准上自主执行约 50 次实验，无需人工干预地诊断失败模式、提出架构修改并修复数据管道缺陷。最终系统在 LoCoMo 上将 F1 从 0.117 提升至 0.598（+411%），在 Mem-Gallery 上从 0.254 提升至 0.797（+214%）。值得注意的是，影响最大的发现并非超参数调整，而是 bug 修复（+175%）、架构改进（+44%）和提示词工程（+188%）。

- **ASI-Evolve: AI Accelerates AI** `[RL]` — [2603.29640](https://arxiv.org/abs/2603.29640) | [GitHub](https://github.com/GAIR-NLP/ASI-Evolve)
  > ASI-Evolve 是一个 AI 加速 AI 研究的 Agent 框架，通过「学习-设计-实验-分析」闭环驱动 AI 研究自动化。框架引入认知库（cognition base）将人类积累的先验知识注入每轮探索，并通过专用分析器将复杂实验结果提炼为可复用洞见。ASI-Evolve 是首个在数据、架构和学习算法三个核心 AI 开发组件上均展示 AI 驱动发现的统一框架：在神经架构设计中发现 105 个 SOTA 线性注意力架构；在预训练数据策划中平均基准性能提升 +3.96 分；在 RL 算法设计中发现的算法在 AMC32 上超越 GRPO 达 +12.5 分。

- **Gated Condition Injection without Multimodal Attention: Towards Controllable Linear-Attention Transformers** `[扩散模型]` — [2603.27666](https://arxiv.org/abs/2603.27666) | [GitHub](https://github.com/Carol-lyh/GateControl)
  > 本文针对线性注意力架构的扩散模型提出可控生成框架，以解决现有 ControlNet、OminiControl 等方案对线性注意力模型不兼容或收敛慢的问题。核心贡献是统一的门控条件注入模块，采用双路径流水线设计，有效整合空间对齐和非对齐等多类型条件输入，适配 SANA 等线性注意力骨干。相比基于 Softmax 注意力的方案，该方法在边缘设备上具有更优的可扩展性和效率，在多任务和多基准上达到线性注意力模型的最优可控生成性能。

## 2026年4月6日

- **GrandCode: Achieving Grandmaster Level in Competitive Programming via Agentic Reinforcement Learning** `[RL]` — [2604.02721](https://arxiv.org/abs/2604.02721) | [GitHub](https://github.com/deepreinforce-ai/codeforces)
  > GrandCode是一个面向竞技编程的多智能体强化学习系统，实现了AI在Codeforces真实比赛中持续击败所有人类选手（包括传奇大师）的历史性突破。系统核心有两大创新：其一是协调假设生成、求解、测试生成、摘要等多种智能体模块，通过后训练和在线测试时RL联合优化各模块能力；其二是提出Agentic GRPO算法，专门解决多阶段智能体序列中延迟奖励与严重离策略漂移的挑战。在最近三场Codeforces直播比赛（Round 1087、1088、1089）中，GrandCode全部摘得第一，证明AI系统在竞技编程这一人类最后高地上已实现对最强程序员的超越。

- **Communicating about Space: Language-Mediated Spatial Integration Across Partial Views** `[VLM]` `[API]` — [2603.27183](https://arxiv.org/abs/2603.27183) | [GitHub](https://github.com/ankursikarwar/Cosmic)
  > 本文提出COSMIC基准，系统测试多模态大语言模型（MLLM）能否通过自然语言对话整合不同视角的局部观测，形成共享的空间心理模型。两个静态MLLM智能体从不同位置观察同一3D室内场景，通过多轮对话协同回答空间查询，包含899个多样场景和1250个问答对，覆盖锚点识别、全局计数、相对距离、相对方向和认知地图五类任务。评估显示MLLM性能随任务层次递减，即便最强模型Gemini-3-Pro-Thinking也仅达72%均值准确率，而人类达95%。研究揭示MLLM在跨视角接地和几何推理上存在根本性缺陷，且无法像人类那样通过对话快速收敛于共享空间模型，为多智能体空间协作研究提供了重要评估平台。


## 2026年4月7日

- **TriAttention: Efficient Long Reasoning with Trigonometric KV Compression** `[长文本]` `[无需训练]` — [2604.04921](https://arxiv.org/abs/2604.04921) | [GitHub](https://github.com/WeianMao/triattention)
  > 针对大语言模型长推理场景下KV缓存的内存瓶颈问题，TriAttention提出利用pre-RoPE空间中Q/K向量的集中分布特性来估计键的重要性。研究发现Q/K向量在固定非零中心附近高度集中，且在不同位置保持稳定，这导致查询对特定距离的键产生偏好，形成三角级数规律。TriAttention利用这一规律，通过向量中心刻画的距离偏好对键进行评分，并结合Q/K范数作为额外信号。在AIME25上使用32K token生成时，TriAttention在匹配完整注意力推理精度的同时实现2.5倍更高吞吐量或10.7倍KV内存减少，而主流基线在相同效率下仅达到约一半精度。该方法使长上下文大模型可在单个消费级GPU上部署。

- **FileGram: Grounding Agent Personalization in File-System Behavioral Traces** `[MeM]` — [2604.04901](https://arxiv.org/abs/2604.04901) | [GitHub](https://github.com/synvo-ai/FileGram)
  > FileGram提出将Agent的个性化记忆建立在文件系统行为轨迹之上，解决了因隐私壁垒和多模态真实世界轨迹采集困难导致的数据匮乏问题。框架包含三个核心组件：(1) FileGramEngine，一个由角色驱动的可扩展数据引擎，模拟真实工作流并生成细粒度多模态动作序列；(2) FileGramBench，基于文件系统行为轨迹的诊断评测集，涵盖用户画像重建、轨迹解耦、角色漂移检测等任务；(3) FileGramOS，一种自底向上的记忆架构，直接从原子操作和内容增量构建用户画像，并编码为程序性、语义性和情节性三个记忆通道。实验表明现有顶级记忆系统在FileGramBench上仍具挑战性。

- **SkillX: Automatically Constructing Skill Knowledge Bases for Agents** `[MeM]` — [2604.04804](https://arxiv.org/abs/2604.04804) | [GitHub](https://github.com/zjunlp/SkillX)
  > SkillX是一个全自动框架，用于为LLM Agent构建可插拔复用的技能知识库，解决现有自进化范式中Agent孤立学习、重复探索和泛化不足的问题。框架通过三项协同创新实现：(1) 多层次技能设计，将原始轨迹提炼为战略计划、功能技能和原子技能三级层次；(2) 迭代技能精炼，基于执行反馈自动修订技能以持续提升质量；(3) 探索性技能扩展，主动生成并验证新技能以扩大覆盖范围。以GLM-4.6为骨干自动构建技能库后，在AppWorld、BFCL-v3和τ²-Bench等长视野交互型评测上验证了技能库的迁移能力，结果表明SkillKB显著提升了弱基础Agent的任务成功率和执行效率。

- **PLUME: Latent Reasoning Based Universal Multimodal Embedding** `[VLM]` `[无需训练]` — [2604.02073](https://arxiv.org/abs/2604.02073) | [GitHub](https://github.com/haoxiangzhao12138/PLUME)
  > PLUME提出用潜在推理替代显式思维链（CoT）来提升通用多模态嵌入（UME）性能。现有方法在提取嵌入前生成显式CoT推理，这带来了大量推理开销并将丰富的多模态证据压缩进狭窄的文本瓶颈。PLUME将CoT替换为连续潜在状态的短自回归展开，并引入语义锚引导的过渡适配器在固定计算预算下沿不同推理轨迹引导潜在展开。训练上采用渐进式从显式到隐式的课程学习，在推理阶段完全消除CoT。在MMEB-v2的78个任务上，PLUME超越强显式CoT基线，将推理从数百个生成token缩短至不足10个潜在步骤，实现超过30倍的推理加速，在视频和视觉文档检索场景中优势尤为突出。

- **Learning to Learn-at-Test-Time: Language Agents with Learnable Adaptation Policies** `[RL]` — [2604.00830](https://arxiv.org/abs/2604.00830) | [GitHub](https://github.com/zzzlou/meta-ttl)
  > 测试时学习（TTL）使语言Agent能在推理时通过与环境的反复交互迭代提升性能，其核心是根据历史经验更新Actor策略的适应策略。现有方法依赖固定的手工设计适应策略而非对其优化。本文提出Meta-TTL框架，将有效适应策略的发现形式化为双层优化问题：内层执行标准TTL过程以评估候选适应策略的效果，外层通过在多样化训练任务分布上进行进化搜索来迭代精炼适应策略。在Jericho和WebArena-Lite上的分布内和分布外实验表明，Meta-TTL持续优于手工设计基线，所优化的适应策略能编码可跨任务分布迁移的通用策略。

- **CLEAR: Unlocking Generative Potential for Degraded Image Understanding in Unified Multimodal Models** `[RL]` `[VLM]` `[微调]` — [2604.04780](https://arxiv.org/abs/2604.04780) | [GitHub](https://github.com/haoxiangzhao12138/CLEAR)
  > 图像退化（模糊、噪声、压缩、光照不足）严重损害了真实场景中的多模态理解能力。CLEAR框架通过三个渐进步骤将生成与理解能力连接：(1) 在退化感知数据集上进行监督微调，建立「先生成再回答」推理模式；(2) 潜在表示桥接（Latent Representation Bridge），以可优化直连替代解码-重编码绕路，支持联合优化；(3) 交错GRPO，一种在答案正确性奖励下联合优化文本推理与视觉生成的强化学习方法。实验构建了涵盖六个标准多模态评测、三个退化严重程度的MMD-Bench，结果表明CLEAR在退化输入上显著提升鲁棒性的同时保持了清晰图像性能。

- **Less Detail, Better Answers: Degradation-Driven Prompting for VQA** `[VLM]` `[无需训练]` — [2604.04838](https://arxiv.org/abs/2604.04838) | [GitHub](https://github.com/ziplab/DDP)
  > 高分辨率细节有时会成为VLM在视觉问答（VQA）中产生幻觉和推理错误的噪声来源。本文提出退化驱动提示（DDP）框架，通过战略性降低图像保真度迫使模型聚焦于关键结构信息。针对物理属性任务，DDP结合80p下采样、结构视觉辅助（白色背景掩码和正交线）及上下文学习（ICL）来校准模型关注点；针对感知现象任务（视觉异常、颜色、运动、格式塔、几何及视觉幻觉），DDP集成任务分类阶段并配以模糊掩码和对比度增强等专用工具。实验验证了「少即是多」的原则：通过刻意退化视觉输入并提供针对性结构提示，DDP使VLM能够绕过干扰纹理，在挑战性视觉评测上实现更优推理精度。

- **Scaling Teams or Scaling Time? Memory Enabled Lifelong Learning in LLM Multi-Agent Systems** `[MeM]` — [2604.03295](https://arxiv.org/abs/2604.03295) | [GitHub](https://github.com/ShanglinWu/MAS_lifelong_learning)
  > LLM多智能体系统可沿两个维度扩展：增加Agent数量和通过积累经验持续改进。本文引入联合考虑团队规模和终身学习能力的多智能体系统扩展视图，并提出LLMA-Mem——支持灵活记忆拓扑的LLM多智能体终身记忆框架。在MultiAgentBench的编程、研究和数据库环境中评估表明，LLMA-Mem持续提升长视野任务性能同时降低成本。分析揭示了非单调扩展现象：更大的团队不总能产生更好的长期表现，当记忆能更好支持经验复用时，小团队可超越大团队。这些发现将记忆设计定位为更高效、更持久扩展多智能体系统的实用途径。

- **The Geometric Alignment Tax: Tokenization vs. Continuous Geometry in Scientific Foundation Models** — [2604.04155](https://arxiv.org/abs/2604.04155) | [GitHub](https://github.com/prashantcraju/geometric-alignment-tax)
  > 生物和物理领域的基础模型优化预测精度，但其内部表示系统性地无法保留所建模系统的连续几何结构。本文识别了根本原因：几何对齐税（Geometric Alignment Tax），即将连续流形强制通过离散类别瓶颈所带来的内在代价。在合成动力系统上的受控消融实验表明，在相同编码器上用连续头替换交叉熵损失可将几何失真降低至多8.5倍，而更细的向量量化反而因双重约束使几何结构更差。对14个生物基础模型的评估识别了三种失败模式：局部-全局解耦、表征压缩和几何虚空，表明在连续离散化选择上现有模型均未能同时实现低失真、高互信息和全局一致性。

- **Type-Checked Compliance: Deterministic Guardrails for Agentic Financial Systems Using Lean 4 Theorem Proving** — [2604.01483](https://arxiv.org/abs/2604.01483) | [GitHub](https://github.com/arkanemystic/lean-agent-protocol)
  > 金融服务中的自主AI Agent面临存在性架构危机：LLM是概率性非确定性系统，却在要求绝对合规保障的领域运行。现有护栏方案（包括NVIDIA NeMo和Guardrails AI）依赖概率分类器，无法执行SEC、FINRA和OCC要求的复杂多变量监管约束。本文提出Lean-Agent Protocol，一个基于形式验证的AI护栏平台，利用Harmonic AI的Aristotle神经符号模型将机构政策自动形式化为Lean 4代码。每个Agent动作被视为数学猜想，仅当Lean 4内核证明该动作满足预编译监管公理时才允许执行，在微秒延迟内提供密码学级别的合规确定性，直接满足SEC Rule 15c3-5、FINRA Rule 3110等监管要求。

- **Cog-DRIFT: Exploration on Adaptively Reformulated Instances Enables Learning from Hard Reasoning Problems** `[RL]` — [2604.04767](https://arxiv.org/abs/2604.04767) | [GitHub](https://github.com/dinobby/Cog-DRIFT)
  > 基于可验证奖励的强化学习（RLVR）提升了LLM推理能力，但当问题太难以至于模型无法解决时便无法产生有效奖励信号。Cog-DRIFT提出基于任务重构的解决方案：将开放式难题转化为认知上更简单的变体（如多选和完形填空格式），在保留原始答案的同时缩小搜索空间并提供更密集的学习信号。这些变体跨越从判别到生成任务的谱系，用于引导学习：模型先从结构化简单格式学习，再将知识迁移回原始开放式问题。基于此，Cog-DRIFT构建重构变体并按难度组织成自适应课程。跨2个模型和6个推理评测的实验中，Cog-DRIFT在原本不可解的难题上取得绝对提升（Qwen +10.11%，Llama +8.64%），并持续超越标准GRPO和强探索基线。

- **Emergent Compositional Communication for Latent World Properties** — [2604.03266](https://arxiv.org/abs/2604.03266) | [GitHub](https://github.com/TomekKaszynski/emergent-physics-comm)
  > 本文研究多智能体通信压力能否从冻结视频特征中提取出离散、组合性的不可见物理属性表示。研究表明，通过Gumbel-Softmax瓶颈进行通信并结合迭代学习的Agent，能够在无属性标签或消息结构监督的情况下，自发形成弹性、摩擦力、质量比等潜在属性的位置解耦协议。4个Agent时80个随机种子中100%收敛至近完美组合性（PosDis=0.999，泛化集98.3%）。受控主干比较揭示感知先验决定可通信内容：DINOv2在空间可见物理（98.3%）上占优，V-JEPA 2在仅动态碰撞物理（87.4%）上占优。冻结协议支持动作条件规划（91.5%）和反事实速度推理（r=0.780），在真实相机拍摄的Physics 101数据集上验证了85.6%的质量比较精度。

- **POEMetric: The Last Stanza of Humanity** `[API]` — [2604.03695](https://arxiv.org/abs/2604.03695) | [GitHub](https://github.com/Bingru-Li/POEMetric)
  > LLM能够创作诗歌，但与人类诗人的差距有多大？本文引入POEMetric——首个诗歌评估综合框架，考察：(1) 按特定形式和主题生成诗歌的基础指令遵循能力；(2) 创造力、词汇多样性、独特性、情感共鸣以及意象和文学手法运用等高级能力；(3) 整体诗歌质量和作者身份估计。研究整理了203首7种固定格式的英文人类诗歌（含格律、韵脚和主题标注），并测试了30个LLM在相同形式和主题下的诗歌生成能力（共6090首LLM诗歌）。结果表明：尽管顶级模型在形式准确性（4.26/5）和主题契合度（4.99/5）上表现优异，但在创造力、独特性、情感共鸣和文学手法等高级维度上均无法达到人类诗人水平，诗歌生成对LLM仍是巨大挑战。


## 2026年4月8日

- **Learning to Retrieve from Agent Trajectories** `[微调]` — [2604.04949](https://arxiv.org/abs/2604.04949) | [GitHub](https://github.com/Yuqi-Zhou/LRAT)
  > 传统信息检索（IR）系统基于人类用户交互日志（如点击、停留时间）训练，但随着 LLM 驱动的搜索智能体兴起，检索系统日益被智能体而非人类调用，导致基于人类假设训练的检索模型与智能体行为存在根本性错位。本文提出从智能体轨迹中学习检索（LRAT）的新范式，以多步智能体交互为监督信号，从中挖掘高质量检索监督。通过分析搜索智能体轨迹，识别出揭示文档效用的关键行为信号（包括浏览操作、未浏览拒绝和浏览后推理链），并引入带权重优化的相关性强度建模。在域内外深度研究基准上的大量实验表明，LRAT 训练的检索器能一致提升证据召回率、端到端任务成功率和执行效率。

- **Beyond Accuracy: Unveiling Inefficiency Patterns in Tool-Integrated Reasoning** — [2604.05404](https://arxiv.org/abs/2604.05404) | [GitHub](https://github.com/sqs-ustc/tool-reasoning-framework-PTE)
  > 在工具集成推理（TIR）场景中，LLM 需要交替执行推理和外部工具调用，工具调用会中断 KV 缓存并导致重新计算，同时工具返回的冗长响应会膨胀 KV 缓存，使推理延迟随上下文长度增加而持续上升。现有效率指标（token 数、工具调用次数）无法捕捉真实推理延迟。本文提出 PTE（预填充 Token 等效量），一种感知硬件特性的 TIR 效率指标，可统一内部推理和外部工具使用成本，并显式建模不可复用 KV 缓存和长工具响应场景。在高并发工业环境验证表明 PTE 与实际延迟显著更吻合。在五个 TIR 基准上的实验识别出四种低效模式，并发现高 PTE 轨迹往往推理正确性更低。该工作已被 ACL 2026 收录。

- **ThinkTwice: Jointly Optimizing Large Language Models for Reasoning and Self-Refinement** `[RL]` — [2604.01591](https://arxiv.org/abs/2604.01591) | [GitHub](https://github.com/CSSLab/ThinkTwice)
  > 本文提出 ThinkTwice，一个基于组相对策略优化（GRPO）的两阶段联合训练框架，使 LLM 同时具备问题求解和自我精炼能力。每对训练步骤中，ThinkTwice 先优化模型在推理问题上的求解能力，再优化模型对自身解答的精炼能力，两个阶段使用相同的二元正确性奖励，无需正确性信号或批注标注。在五个数学推理基准以及 Qwen3-4B 和 Olmo3-7B 两个模型系列上，ThinkTwice 显著超越竞争性在线策略优化基线。在 Qwen3-4B 上，ThinkTwice 在 AIME 上的精炼前 pass@4 比 GRPO 高 5 个百分点，精炼一步后高 11.5 个百分点。训练动态分析揭示了隐式的"先纠错后巩固"课程：精炼在早期训练阶段主要纠正错误，随模型改进逐渐转向保持正确解答。

- **MegaTrain: Full Precision Training of 100B+ Parameter Large Language Models on a Single GPU** `[长文本]` — [2604.05091](https://arxiv.org/abs/2604.05091) | [GitHub](https://github.com/DLYuanGod/MegaTrain)
  > MegaTrain 是一个以内存为核心的系统，可在单张 GPU 上以全精度高效训练 1000 亿参数以上的大语言模型。与传统 GPU 中心系统不同，MegaTrain 将参数和优化器状态存储在宿主内存（CPU 内存）中，将 GPU 作为瞬态计算引擎。对每一层，系统流式传入参数并输出梯度，最小化持久设备状态。为突破 CPU-GPU 带宽瓶颈，采用两项关键优化：流水线双缓冲执行引擎，跨多个 CUDA 流重叠参数预取、计算和梯度卸载；无状态层模板替代持久自动微分图，权重动态绑定。在配备 1.5TB 宿主内存的单 H200 GPU 上，MegaTrain 可稳定训练高达 1200 亿参数的模型，训练 140 亿参数模型时吞吐量达 DeepSpeed ZeRO-3 的 1.84 倍，还支持在单 GH200 上以 512k token 上下文训练 70 亿参数模型。

- **General Multimodal Protein Design Enables DNA-Encoding of Chemistry** `[扩散模型]` — [2604.05181](https://arxiv.org/abs/2604.05181) | [GitHub](https://github.com/DISCO-design/DISCO)
  > 进化是酶多样性的强大引擎，但 DNA 可编码的化学空间远未被充分探索。深度生成模型可设计能与配体结合的新蛋白质，但此前均未能在不预先指定催化残基的情况下创造酶。本文提出 DISCO（用于序列-结构协同设计的扩散模型），这是一个围绕任意生物分子协同设计蛋白质序列和三维结构的多模态模型，并提供了在两种模态上优化目标函数的推理时扩展方法。仅以反应中间体为条件，DISCO 能设计出具有新型活性位点几何结构的多样性血红素酶，这些酶可催化自然界中未出现的卡宾转移反应（包括烯烃环丙烷化和 N-H 插入），展示了 DNA 可编码化学的扩展可能性。

- **Paper Circle: An Open-source Multi-agent Research Discovery and Analysis Framework** `[API]` — [2604.06170](https://arxiv.org/abs/2604.06170) | [GitHub](https://github.com/MAXNORM8650/papercircle)
  > 科学文献的快速增长使研究人员难以高效发现、评估和综合相关工作。本文提出 Paper Circle，一个基于多智能体 LLM 的研究发现与分析系统，旨在降低学术文献查找、评估、组织和理解的成本。系统包含两个互补流水线：（1）发现流水线，整合离线和在线多源检索、多标准评分、多样性感知排序和结构化输出；（2）分析流水线，将单篇论文转化为包含概念、方法、实验和图表等类型节点的结构化知识图谱，支持图感知问答和覆盖率验证。两个流水线均在基于 coder LLM 的多智能体编排框架下实现，生成可复现的同步输出（JSON、CSV、BibTeX、Markdown、HTML）。在论文检索和综述生成上的实验表明，更强的智能体模型带来一致性提升，已被 ACL 2026 主会（Oral）收录。

- **DARE: Diffusion Large Language Models Alignment and Reinforcement Executor** `[RL]` `[微调]` `[扩散模型]` — [2604.04215](https://arxiv.org/abs/2604.04215) | [GitHub](https://github.com/yjyddq/DARE)
  > 扩散大语言模型（dLLM）以迭代去噪和并行生成替代逐 token 自回归生成，是自回归模型的有力替代。然而，其开源生态系统在模型系列和后训练流水线上仍高度碎片化，强化学习目标、rollout 实现和评估脚本通常以论文特定代码库形式发布，严重阻碍研究迭代与公平比较。本文提出 DARE（dLLMs 对齐与强化执行器），一个基于 verl 和 OpenCompass 的 dLLM 后训练与评估开放框架，统一了监督微调、参数高效微调、偏好优化和 dLLM 专用强化学习。在 LLaDA、Dream、SDAR 和 LLaDA2.x 等主流模型上，DARE 提供广泛的算法覆盖、可复现基准评估和实际加速，定位为开发、比较和部署 dLLM 后训练方法的可复用研究基础设施。

- **Demystifying When Pruning Works via Representation Hierarchies** — [2603.24652](https://arxiv.org/abs/2603.24652) | [GitHub](https://github.com/CASE-Lab-UMD/Pruning-on-Representations)
  > 网络剪枝被期望在保持性能的同时提升效率，但这一期望在语言任务上并不总是成立：剪枝模型在非生成任务上表现良好，却在生成任务中频繁失效。本文从表示层次角度分析网络剪枝，将语言模型的内部计算分解为嵌入空间、logit 空间和概率空间三个顺序空间。研究发现，嵌入和 logit 空间的表示对剪枝扰动具有较强鲁棒性，但从 logit 到概率的非线性变换会放大这些偏差，并在时间步上累积，导致生成时严重退化。相反，类别 token 概率子空间的稳定性以及嵌入空间的鲁棒性，支撑了剪枝在检索和多选等非生成任务上的有效性，为剪枝的应用场景提供了实践指导。

- **Expert-Choice Routing Enables Adaptive Computation in Diffusion Language Models** `[扩散模型]` — [2604.01622](https://arxiv.org/abs/2604.01622) | [GitHub](https://github.com/zhangshuibai/EC-DLM)
  > 扩散语言模型（DLM）实现并行非自回归文本生成，但现有 DLM 混合专家（MoE）模型从自回归系统继承了 token 选择（TC）路由，导致负载不均衡和计算分配僵化。本文证明专家选择（EC）路由更适合 DLM：其通过设计确定性负载均衡，产生更高吞吐量和更快收敛。利用 EC 容量可外部控制的特性，提出时间步依赖的专家容量分配方案，在低掩码比步骤分配更多容量，并提供机制解释：低掩码比上下文中的 token 学习效率高一个数量级，因此在这些步骤集中计算可获得最大边际回报。实验还表明，现有预训练 TC DLM 可通过替换路由器改造为 EC，在多种下游任务上实现更快收敛和更好精度。

- **CUE-R: Beyond the Final Answer in Retrieval-Augmented Generation** `[API]` — [2604.05467](https://arxiv.org/abs/2604.05467) | [GitHub](https://github.com/jainsid24/cue-r)
  > 随着语言模型从单次答案生成转向在推理过程中检索和消费证据的多步推理，评估单个检索项的作用变得更加重要。现有 RAG 评估通常针对最终答案质量、引用忠实度或答案级归因，而本文关注基于干预的单证据项效用评估视角。CUE-R 是一个轻量级干预框架，通过 REMOVE、REPLACE 和 DUPLICATE 三种算子扰动单个证据项，沿正确性、代理基础忠实度和置信度误差三个效用轴以及轨迹偏差信号测量变化。在 HotpotQA 和 2WikiMultihopQA 上使用 Qwen-3 8B 和 GPT-5.2 的实验揭示：REMOVE 和 REPLACE 显著损害正确性，而 DUPLICATE 在答案层面冗余但行为上并非完全中性；多跳证据项存在非加性交互效应，两项支持同时移除的损害远超单项移除。

- **Can Natural Image Autoencoders Compactly Tokenize fMRI Volumes for Long-Range Dynamics Modeling?** `[长文本]` — [2604.03619](https://arxiv.org/abs/2604.03619) | [GitHub](https://github.com/beotborry/TABLeT)
  > 功能磁共振成像（fMRI）中的长程时空动态建模因四维信号的高维性而面临重大挑战。现有基于体素的模型性能优异但受限于巨大内存需求，只能捕捉有限时间窗口。本文提出 TABLeT（二维自编码脑潜在 Transformer），利用预训练的二维自然图像自编码器对 fMRI 体积进行分词，将每个三维 fMRI 体积压缩为紧凑的连续 token 集合，使用简单 Transformer 编码器在有限显存下实现长序列建模。在 UK-Biobank、HCP 和 ADHD-200 数据集上的实验表明，TABLeT 在多项任务上超越现有模型，同时相比最先进体素方法在相同输入条件下展现出显著的计算和内存效率提升。此外还开发了自监督掩码 token 建模预训练方法，进一步提升下游任务性能。该工作已被 CVPR 2026 收录。

- **Squeez: Task-Conditioned Tool-Output Pruning for Coding Agents** `[微调]` — [2604.04979](https://arxiv.org/abs/2604.04979) | [GitHub](https://github.com/KRLabsOrg/squeez)
  > 编程智能体反复消费长工具输出，但每个输出中只有少部分对下一步有用。本文研究任务条件化的工具输出剪枝：给定一个聚焦查询和一个工具输出，返回智能体下一步应检查的最小逐字证据块。作者构建了包含 11477 个样本的基准（来自 SWE-bench 仓库交互和合成多生态系统工具输出），并手动整理了 618 个测试集样例。通过 LoRA 对 Qwen 3.5 2B 进行微调，并与大型零样本模型和启发式剪枝基线对比。该微调模型达到 0.86 召回率和 0.80 F1，同时移除 92% 的输入 token，召回率比零样本 Qwen 3.5 35B A3B 高 11 个百分点，并大幅超越所有启发式基线。

## 2026年4月9日

- **RAGEN-2: Reasoning Collapse in Agentic RL** `[RL]` — [2604.06268](https://arxiv.org/abs/2604.06268) | [GitHub](https://github.com/mll-lab-nu/RAGEN)
  > 本文研究多轮LLM智能体强化学习训练中的推理崩溃问题。作者发现，即使熵值稳定，模型也可能依赖固定模板生成表面多样但与输入无关的响应，称为「模板崩溃」，而现有熵指标无法检测该现象。为此，提出将推理质量分解为组内多样性（熵）和跨输入可区分性（互信息MI），并引入一族互信息代理指标用于在线诊断。实验表明MI与最终任务性能的相关性远高于熵。基于此，作者提出MI正则化的RL训练策略，有效缓解模板崩溃，显著提升智能体在多种任务上的性能表现。

- **MARS: Enabling Autoregressive Models Multi-Token Generation** `[微调]` — [2604.07023](https://arxiv.org/abs/2604.07023) | [GitHub](https://github.com/Xalp/MARS)
  > 本文提出MARS（Mask AutoRegreSsion），一种让自回归语言模型每次前向传播预测多个token的轻量化微调方法。MARS无需修改模型架构、无需添加额外参数，生成单token时性能与基线持平或超越，生成多token时在六项标准基准上保持基线精度，同时实现1.5～1.7倍的吞吐量提升。进一步开发了面向批量推理的块级KV缓存策略，在Qwen2.5-7B上实现相比标准KV缓存AR最高1.71倍的实际加速。与投机解码（需独立草稿模型）或Medusa（需附加预测头）不同，MARS仅需在现有指令数据上继续训练即可完成，实现简单却效果显著。

- **Combee: Scaling Prompt Learning for Self-Improving Language Model Agents** `[API]` `[无需训练]` — [2604.04247](https://arxiv.org/abs/2604.04247) | [GitHub](https://github.com/gepa-ai/gepa)
  > 本文提出Combee，一种可规模化扩展的并行提示学习框架，用于自我改进的语言模型智能体。现有提示学习方法（如ACE、GEPA）主要针对单智能体或低并行度场景，难以高效从大量智能体轨迹中学习。Combee利用并行扫描和增强的混洗机制，实现多智能体并行运行的同时从聚合轨迹中学习而不损失质量，并引入动态批量大小控制器平衡质量与延迟。在AppWorld、Terminal-Bench、Formula和FiNER基准上的评估表明，Combee在保持相当或更好精度的前提下，相比现有方法实现最高17倍的加速，同时成本等价。

- **TC-AE: Unlocking Token Capacity for Deep Compression Autoencoders** `[扩散模型]` — [2604.07340](https://arxiv.org/abs/2604.07340) | [GitHub](https://github.com/inclusionAI/TC-AE)
  > 本文提出TC-AE，一种基于ViT的深度压缩自编码器架构，用于改善扩散模型的图像潜在表示。现有方法通过增加潜在表示通道数来维持高压缩比下的重建质量，但易导致潜在表示崩溃进而降低生成性能。TC-AE从token空间视角出发，提出两项互补创新：其一，研究ViT中patch尺寸对token数量的影响，发现激进的token-to-latent压缩是阻碍有效扩展的关键因素，通过将其分解为两阶段压缩减少结构信息损失；其二，引入联合自监督训练增强图像token的语义结构，有效缓解潜在表示崩溃问题。实验结果表明TC-AE显著提升了扩散模型的生成性能。

- **FP4 Explore, BF16 Train: Diffusion Reinforcement Learning via Efficient Rollout Scaling** `[RL]` `[扩散模型]` — [2604.06916](https://arxiv.org/abs/2604.06916) | [GitHub](https://github.com/NVlabs/Sana)
  > 本文提出Sol-RL（Speed-of-light RL），一种将FP4量化集成到扩散模型强化学习中的两阶段框架。针对大规模扩散模型（如FLUX.1-12B）中扩大rollout组规模带来的高计算成本问题，Sol-RL先使用高吞吐量NVFP4精度生成大规模候选池并提取高对比度子集，再用BF16精度重新生成选定样本并仅在其上优化策略。通过解耦候选探索与策略优化，Sol-RL在保证训练稳定性的同时显著提升rollout效率，使扩散RL能在大规模基础模型上高效对齐人类偏好，在图像生成质量和人类偏好评分上取得显著提升。

- **Learning to Hint for Reinforcement Learning** `[RL]` — [2604.00698](https://arxiv.org/abs/2604.00698) | [GitHub](https://github.com/Andree-9/HiLL)
  > 本文提出HiLL（Hint Learning for Reinforcement Learning），一种联合训练提示策略与推理策略以解决GRPO中优势崩溃问题的框架。当所有rollout的奖励相同（如问题过难时全部出错）时，GRPO产生零相对优势，无法更新。HiLL通过让提示策略基于当前推理模型的错误rollout在线生成自适应提示，恢复非零的GRPO更新信号。进一步引入「提示依赖性」指标衡量正确提示轨迹对提示的依赖程度，并推导出低提示依赖性意味着更强迁移效果的理论结论，据此定义迁移加权奖励训练提示策略。多个基准实验表明HiLL持续优于GRPO和先前的基于提示的方法。

- **On the Step Length Confounding in LLM Reasoning Data Selection** `[微调]` — [2604.06834](https://arxiv.org/abs/2604.06834) | [GitHub](https://github.com/wangbing1416/ASLEC)
  > 本文研究LLM推理数据集构建中基于自然度的数据选择方法存在的步骤长度混淆问题。现有方法用LLM的平均对数概率对样本排序，但作者发现其系统性地偏向步骤token数更多的样本而非更高质量样本。通过定量分析，将该现象归因于推理步骤首token概率低导致的稀释效应。针对此问题，提出ASLEC-DROP（剔除首token概率计算均值）和ASLEC-CASL（因果去偏回归消除首token的混淆效应）两种变体方法。在四个LLM和五个评测基准上的实验证明了方法的有效性，已被ACL 2026 Findings接收。

- **AgentGL: Towards Agentic Graph Learning with LLMs via Reinforcement Learning** `[RL]` — [2604.05846](https://arxiv.org/abs/2604.05846) | [GitHub](https://github.com/sunyuanfu/AgentGL)
  > 本文提出Agentic Graph Learning（AGL）范式，将图学习重构为拓扑感知导航与LLM推理的交错过程。提出AgentGL，首个基于强化学习的AGL框架，为LLM智能体配备图原生工具支持多尺度探索，通过搜索约束的思维链规范工具使用以平衡准确性与效率，并采用图条件课程式RL策略实现无需逐步监督的长时域策略学习。在多个文本属性图（TAG）基准和多种LLM骨干网络上，AgentGL相比强GraphLLMs和GraphRAG基线取得显著提升，节点分类提升最高17.5%，链接预测提升最高28.4%，已被ACL 2026主会议接收。

## 2026年4月10日

- **Rethinking Generalization in Reasoning SFT: A Conditional Analysis on Optimization, Data, and Model Capability** `[微调]` — [2604.06628](https://arxiv.org/abs/2604.06628) | [GitHub](https://github.com/Nebularaid2000/rethink_sft_generalization)
  > 本文重新审视了'SFT只会记忆、RL才能泛化'这一流行观点，在长链条思维（CoT）监督下研究推理SFT的跨域泛化能力。研究发现，跨域泛化并非缺失，而是受优化动态、训练数据质量和基模型能力共同调控。若训练不充分，跨域性能会先下降后回升（下探-恢复模式），因此短训练检查点会低估泛化能力。数据质量至关重要：低质量解会损害泛化，而经过验证的长CoT轨迹则能带来跨域增益。模型能力越强，越能从简单任务中内化可迁移的过程模式（如回溯）。此外，泛化是不对称的——推理能力提升的同时安全性下降，揭示了推理SFT泛化的条件性与代价。

- **SkillClaw: Let Skills Evolve Collectively with Agentic Evolver** `[无需训练]` — [2604.08377](https://arxiv.org/abs/2604.08377) | [GitHub](https://github.com/AMAP-ML/SkillClaw)
  > 本文提出SkillClaw，一个面向多用户LLM智能体生态系统的技能集体演化框架。当前智能体依赖可复用技能完成复杂任务，但这些技能在部署后基本保持静态，导致不同用户反复重新发现相同的失败模式。SkillClaw将跨用户、跨时间的交互轨迹作为主要信号，通过自主Evolver持续聚合交互数据，识别反复出现的行为模式，并将其转化为技能更新（细化已有技能或添加新能力）。更新后的技能存储于共享仓库并同步给所有用户，使某一场景中发现的改进能系统级传播。实验表明，SkillClaw显著提升了Qwen3-Max在真实智能体场景中的表现。

- **MegaStyle: Constructing Diverse and Scalable Style Dataset via Consistent Text-to-Image Style Mapping** `[微调]` `[扩散模型]` — [2604.08364](https://arxiv.org/abs/2604.08364) | [GitHub](https://github.com/Tencent/MegaStyle)
  > 本文提出MegaStyle，一个可扩展的风格数据集构建流程，旨在生成风格内一致、风格间多样的高质量数据集。核心思路是利用大型生成模型的一致性文生图风格映射能力，从给定风格描述中批量生成同一风格的图像。作者整理了含17万条风格提示和40万条内容提示的Prompt库，并生成了拥有140万样本的大规模数据集MegaStyle-1.4M。在此基础上，提出风格监督对比学习来微调风格编码器MegaStyle-Encoder，并训练基于FLUX的风格迁移模型MegaStyle-FLUX。实验表明MegaStyle-1.4M对风格相似度度量和可泛化的风格迁移均有显著贡献。

- **DMax: Aggressive Parallel Decoding for dLLMs** `[无需训练]` — [2604.08302](https://arxiv.org/abs/2604.08302) | [GitHub](https://github.com/czg1225/DMax)
  > 本文提出DMax，一种针对扩散语言模型（dLLMs）的高效并行解码新范式。传统掩码dLLM的二元掩码到词元转换在并行解码中会积累误差，而DMax将解码重新表述为从掩码嵌入到词元嵌入的渐进式自精化过程。核心贡献是On-Policy统一训练策略，使模型能同时从掩码输入和自身错误预测中恢复正确词元。在此基础上提出软并行解码，将解码中间状态表示为预测词元嵌入与掩码嵌入的插值，在嵌入空间中实现迭代自修正。与LLaDA-2.0-mini相比，GSM8K上TPF从2.04提升至5.47，MBPP上从2.71提升至5.86，同时在两块H200 GPU上实现平均1338 TPS的吞吐量。

- **OpenVLThinkerV2: A Generalist Multimodal Reasoning Model for Multi-domain Visual Tasks** `[RL]` `[VLM]` — [2604.08539](https://arxiv.org/abs/2604.08539) | [GitHub](https://github.com/uclanlp/OpenVLThinker)
  > 本文针对多模态大模型的强化学习训练提出Gaussian GRPO（G2RPO），解决跨任务奖励分布方差极大和感知与多步推理平衡困难两大挑战。G2RPO用非线性分布匹配替代标准线性缩放，将任意任务的优势分布强制收敛到标准正态分布N(0,1)，保证任务间梯度公平性、减少重尾异常值干扰并提供对称的正负奖励更新。同时引入两种任务级塑形机制：响应长度塑形动态激发复杂问题的长推理链，熵塑形有效约束探索空间防止熵崩溃或爆炸。基于上述方法构建的OpenVLThinkerV2在18个多样化基准上超越强开源模型和领先闭源模型。

- **Act Wisely: Cultivating Meta-Cognitive Tool Use in Agentic Multimodal Models** `[RL]` `[VLM]` — [2604.08545](https://arxiv.org/abs/2604.08545) | [GitHub](https://github.com/Accio-Lab/Metis)
  > 本文针对智能体多模态模型中的元认知缺陷问题——即模型无法合理判断何时使用内部知识、何时调用外部工具——提出HDPO框架。现有RL方法通过标量惩罚控制工具调用频率，但存在两难困境：惩罚过强会压制必要工具使用，惩罚过弱则因奖励方差淹没而无效。HDPO将工具效率从竞争性标量目标重新定义为严格条件性目标，设立两个正交优化通道：精度通道最大化任务正确性，效率通道仅在正确轨迹中通过条件优势估计强制执行精简操作。实验表明，由此训练的Metis模型在大幅减少工具调用次数的同时显著提升推理准确率。

- **OpenSpatial: A Principled Data Engine for Empowering Spatial Intelligence** `[微调]` `[VLM]` — [2604.07296](https://arxiv.org/abs/2604.07296) | [GitHub](https://github.com/VINHYU/OpenSpatial)
  > 本文提出OpenSpatial，一个面向空间智能的开源数据生成引擎，旨在填补高质量空间数据系统化生成的空白。OpenSpatial以三维边界框为基本原语，构建涵盖空间测量、空间关系、相机感知、多视角一致性和场景感知推理五大任务的完整数据层次体系。基于该可扩展基础设施，作者整理了包含300万高保真样本的OpenSpatial-3M数据集。在该数据集上训练的模型在多个空间推理基准上取得最优性能，最高相对提升达19%。通过开源引擎和数据集，为空间智能研究提供了坚实基础。

- **Graph of Skills: Dependency-Aware Structural Retrieval for Massive Agent Skills** `[无需训练]` `[API]` — [2604.05333](https://arxiv.org/abs/2604.05333) | [GitHub](https://github.com/davidliuk/graph-of-skills)
  > 本文提出Graph of Skills（GoS），一种面向大规模技能库的推理时结构化检索层，解决技能集扩展至数千条时的上下文窗口饱和、幻觉和延迟问题。GoS离线从技能包构建可执行技能图，推理时通过混合语义-词汇种子、反向加权个性化PageRank和上下文预算水化，检索一个边界明确、依赖感知的技能包。在SkillsBench和ALFWorld上，与全技能加载基线相比，GoS将平均奖励提升43.6%，同时将输入Token减少37.8%，且能在Claude Sonnet、GPT-5.2 Codex和MiniMax三种模型上泛化。

- **Automating Database-Native Function Code Synthesis with LLMs** `[API]` — [2604.06231](https://arxiv.org/abs/2604.06231) | [GitHub](https://github.com/weAIDB/OpenCook)
  > 本文提出DBCooker，一个自动合成数据库原生函数代码的LLM驱动系统，解决现有通用代码生成工具在数据库特定开发中易产生幻觉的问题。DBCooker包含三个模块：函数特征化模块聚合多源声明并追踪跨单元依赖；伪代码编码计划生成器构建结构化实现骨架；混合填空模型结合概率先验和组件感知集成核心逻辑。此外，三层渐进验证（语法、规范、LLM语义）保障合成质量，自适应编排策略统一所有操作。实验在SQLite、PostgreSQL和DuckDB上平均准确率比其他方法高34.55%，并能合成最新SQLite中不存在的新函数。

- **Flux Attention: Context-Aware Hybrid Attention for Efficient LLMs Inference** `[长文本]` `[无需训练]` — [2604.07394](https://arxiv.org/abs/2604.07394) | [GitHub](https://github.com/qqtang-code/FluxAttention)
  > 本文提出Flux Attention，一种上下文感知的混合注意力框架，解决标准注意力机制在长上下文场景下的二次复杂度瓶颈。与现有静态分配全注意力和稀疏注意力比例的方法不同，Flux Attention通过轻量级Layer Router动态在层级路由每一层到全注意力或稀疏注意力，并插入冻结的预训练LLM中。层级路由保证了高保真信息检索和连续内存访问，将理论计算量减少转化为实际加速。仅需8块A800 GPU训练12小时，Flux Attention在多个长上下文和数学推理基准上实现预填充阶段2.8倍、解码阶段2.0倍的加速，同时保持性能。

- **AnomalyVFM -- Transforming Vision Foundation Models into Zero-Shot Anomaly Detectors** `[微调]` — [2601.20524](https://arxiv.org/abs/2601.20524) | [GitHub](https://github.com/MaticFuc/AnomalyVFM)
  > 本文提出AnomalyVFM，一个将任意预训练视觉基础模型（VFM）转化为强零样本异常检测器的通用框架。现有基于VFM的方法在性能上落后于基于视觉语言模型（如CLIP）的方法，原因在于辅助数据集多样性不足且VFM适配策略过于浅层。AnomalyVFM结合鲁棒的三阶段合成数据集生成方案与参数高效适配机制（低秩特征适配器和置信度加权像素损失），显著提升VFM的零样本异常检测能力。以RADIO为骨干网络，在9个多样化数据集上的平均图像级AUROC达94.1%，超越先前最优方法3.3个百分点。

- **POS-ISP: Pipeline Optimization at the Sequence Level for Task-aware ISP** `[RL]` — [2604.06938](https://arxiv.org/abs/2604.06938) | [GitHub](https://github.com/w1jyun/POS-ISP)
  > 本文提出POS-ISP，一个序列级强化学习框架，将模块化ISP优化建模为全局序列预测问题。现有面向任务的ISP流水线优化方法（NAS或逐步RL）存在训练-推理不匹配或训练不稳定、计算开销大等问题。POS-ISP在单次前向传播中同时预测完整模块序列及其参数，并使用终端任务奖励优化流水线，消除了中间监督和冗余执行的需求。在多个下游任务（深度估计、目标检测、语义分割）上的实验表明，POS-ISP在提升任务性能的同时降低了计算成本，验证了序列级优化作为任务感知ISP的稳定高效范式。

- **Structural Graph Probing of Vision-Language Models** `[VLM]` — [2603.27070](https://arxiv.org/abs/2603.27070) | [GitHub](https://github.com/he-h/vlm-graph-probing)
  > 本文从神经拓扑视角研究视觉语言模型（VLM）的内部组织方式，将每一层表示为由神经元协激活导出的层内相关图。通过这一视角探讨：群体级结构是否具有行为意义、其如何随模态和层深度变化，以及它是否能识别在干预下具有因果影响力的内部组件。研究发现，相关拓扑携带可恢复的行为信号；跨模态结构随深度围绕一组紧凑的循环中枢神经元逐步整合，对这些中枢神经元的定向扰动会显著改变模型输出。神经拓扑因此成为VLM可解释性的有意义中间尺度：比局部归因更丰富，比完整回路恢复更易处理，并与多模态行为实证关联。

- **CylinderDepth: Cylindrical Spatial Attention for Multi-View Consistent Self-Supervised Surround Depth Estimation** — [2511.16428](https://arxiv.org/abs/2511.16428) | [GitHub](https://github.com/abualhanud/CylinderDepth)
  > 本文提出CylinderDepth，一种面向多相机环视系统的自监督深度估计方法，解决现有方法在重叠图像间深度估计不一致的问题。CylinderDepth通过将图像特征位置映射到共享柱面坐标系，建立跨视图邻域关系，并基于柱面位置上的距离对跨视图特征进行非学习权重的显式空间注意力聚合，扩展了边界区域的感受野并限制了跨视图注意力范围。调制后的特征被解码为每个视图的深度图。在DDAD和nuScenes数据集上的评估表明，该方法在跨视图深度一致性和整体深度精度上均优于现有最先进方法。


## 2026年4月11日

- **DeepSeek-R1 Thoughtology: Let's <think> about LLM Reasoning** `[无需训练]` `[长文本]` — [2504.07128](https://arxiv.org/abs/2504.07128) | [GitHub](https://github.com/mcgill-NLP/thoughtology)
  > 本文对 DeepSeek-R1 等大型推理模型（LRM）的思维链行为进行系统性分析，提出"思维学（Thoughtology）"研究范式。从推理构建块分类出发，研究涵盖思维长度的影响与可控性、长/混乱上下文的处理能力、文化与安全隐患，以及与认知现象（如类人语言处理与世界建模）的对比。研究发现：额外推理时间存在"甜蜜点"，过多反而损害性能；模型有反复纠缠已探索过问题形式的倾向；与非推理版本相比，DeepSeek-R1 表现出更强的安全漏洞，甚至会危及安全对齐的 LLM。

- **C3PO: Critical-Layer, Core-Expert, Collaborative Pathway Optimization for Test-Time Expert Re-Mixing** `[无需训练]` — [2504.07964](https://arxiv.org/abs/2504.07964) | [GitHub](https://github.com/tianyi-lab/C3PO)
  > MoE 大模型在预训练时学到的专家路径存在严重次优问题，导致 10–20% 的精度损失空间。本文提出 C3PO，一类测试时优化方法，通过对每个测试样本重新加权"核心专家"在"关键层"的混合权重来改善推理路径。由于测试时标注未知，作者构建了基于"成功邻居"样本的代理目标，并提出众数搜索、核回归和平均损失三种算法。C3PO 在两个 MoE 模型上一致提升基础模型精度 7–15%，超越 ICL 和 Prompt/Prefix Tuning 等基线；1–3B 激活参数的 MoE 模型可超越 7–9B 的稠密模型，显著提升效率。

- **VisualCloze: A Universal Image Generation Framework via Visual In-Context Learning** `[扩散模型]` `[无需训练]` — [2504.07960](https://arxiv.org/abs/2504.07960) | [GitHub](https://github.com/lzyhha/VisualCloze)
  > 本文提出 VisualCloze，一个基于视觉上下文学习的通用图像生成框架，支持域内任务、未见任务泛化、多任务融合及逆向生成。与依赖语言指令的现有方法不同，VisualCloze 通过视觉示例让模型从图像中识别任务，避免任务歧义。为解决视觉任务分布稀疏导致知识难以迁移的问题，作者构建了 Graph200K 图结构数据集，增强任务密度与可迁移知识。此外，统一的图像生成目标与图像填充任务目标一致，可直接利用预训练填充模型的强先验而无需修改架构。

- **MM-IFEngine: Towards Multimodal Instruction Following** `[微调]` `[VLM]` — [2504.07957](https://arxiv.org/abs/2504.07957) | [GitHub](https://github.com/SYuan03/MM-IFEngine)
  > 本文提出 MM-IFEngine，一个专为多模态大语言模型（MLLM）指令遵循能力提升设计的数据生成流水线。MM-IFEngine 生成大规模高质量图文指令对数据集 MM-IFInstruct-23k（用于 SFT）和 MM-IFDPO-23k（用于 DPO）。此外提出 MM-IFEval 评测集，包含输出约束与图像感知约束两类指令，并采用规则与模型联合评估。实验表明，在上述数据上微调 MLLM 后，MM-IFEval 提升 10.2%、MIA 提升 7.6%、IFEval 提升 12.3%，全面验证了数据管道的有效性。

- **SoTA with Less: MCTS-Guided Sample Selection for Data-Efficient Visual Reasoning Self-Improvement** `[RL]` `[VLM]` `[微调]` — [2504.07934](https://arxiv.org/abs/2504.07934) | [GitHub](https://github.com/si0wang/ThinkLite-VL)
  > 本文提出 ThinkLite-VL，一种无需知识蒸馏、仅依赖自我改进的数据高效视觉推理增强方法。核心思想是：强化微调（RFT）中训练数据的难度至关重要。作者将蒙特卡洛树搜索（MCTS）复用于样本难度量化——以 VLM 解决问题所需的迭代次数衡量难度——从 70k 开源样本中筛选出 11k 高质量样本，对 Qwen2.5-VL-7B 进行 RFT。最终在 8 个基准上平均提升 7%，MathVista 达到 75.1 的 SoTA 成绩，超越 Qwen2.5-VL-72B、GPT-4o 和 O1。

- **MOSAIC: Modeling Social AI for Content Dissemination and Regulation in Multi-Agent Simulations** `[API]` — [2504.07830](https://arxiv.org/abs/2504.07830) | [GitHub](https://github.com/genglinliu/MOSAIC)
  > 本文提出 MOSAIC，一个开源社交网络多智能体仿真框架，由生成式语言智能体模拟用户点赞、转发、举报等行为。系统将 LLM 智能体与有向社交图结合，分析内容传播与涌现式欺骗行为，帮助理解用户如何判断在线内容真实性。通过细粒度用户画像构建，系统支持大规模多智能体仿真。框架内评估了三种内容审核策略，发现其不仅能遏制虚假内容传播，还能提升用户参与度，并开源了完整仿真代码以促进 AI 与社会科学交叉研究。

- **TAPNext: Tracking Any Point (TAP) as Next Token Prediction** `[无需训练]` — [2504.05579](https://arxiv.org/abs/2504.05579) | [GitHub](https://github.com/google-deepmind/tapnet)
  > 本文提出 TAPNext，将任意点追踪（TAP）问题重新表述为序列掩码 token 解码任务。该模型采用因果架构，以纯在线方式进行追踪，去除了追踪特有的归纳偏置和启发式规则，从而具有极低延迟，无需现有方法常用的时间窗口机制。尽管设计简洁，TAPNext 在在线与离线追踪器中均达到新的 SOTA 水平。实验还发现，许多常用追踪启发式规则在端到端训练中可从 TAPNext 中自然涌现，表明模型具有很强的自组织能力。


## 2026年4月14日

- **The Past Is Not Past: Memory-Enhanced Dynamic Reward Shaping** `[RL]` `[MeM]` — [2604.11297](https://arxiv.org/abs/2604.11297) | [GitHub](https://github.com/Linxi000/MEDS)
  > MEDS（Memory-Enhanced Dynamic Reward Shaping）是一种面向大语言模型强化学习训练的记忆增强奖励塑形框架，旨在解决策略重复生成相似错误行为、采样多样性不足的问题。经典熵正则化仅鼓励当前策略的随机性，而MEDS通过存储并利用中间层logits作为轻量化行为表征，配合基于密度的聚类算法识别高频错误模式，对属于高频错误簇的rollout施加更重惩罚，从而引导模型进行更广泛的探索。实验跨越五个数据集和三种基础模型，MEDS在pass@1和pass@128指标上均超越现有基线，同时显著提升了采样行为的多样性。

- **CodeTracer: Towards Traceable Agent States** `[API]` — [2604.11641](https://arxiv.org/abs/2604.11641) | [GitHub](https://github.com/NJU-LINK/CodeTracer)
  > CodeTracer是一套面向代码智能体的追踪与故障定位框架，解决复杂多阶段代码任务中早期错误难以追溯的问题。框架通过进化式提取器解析异构运行日志，将完整状态转移历史重建为带持久记忆的层次化追踪树，并自动定位故障起始点及其下游影响链。配套构建了CodeTraceBench评测集，覆盖四种主流代码智能体框架、五种前沿模型（含GPT-5、Claude、DeepSeek）和多类软件工程任务，提供阶段级与步骤级失败标注。实验表明CodeTracer在步骤级定位上的宏F1达46-48%，是直接提示方法的两至三倍，且将诊断信号反馈给智能体后，原本失败的任务通过率提升约6个百分点。

- **Introspective Diffusion Language Models** `[扩散模型]` — [2604.11035](https://arxiv.org/abs/2604.11035) | [GitHub](https://github.com/Introspective-Diffusion/I-DLM)
  > I-DLM（Introspective Diffusion Language Model）针对扩散语言模型质量落后于自回归模型的问题，提出了内省一致性（introspective consistency）概念：自回归模型天然认可自己生成的token，而扩散模型往往不具备这一特性。I-DLM引入内省步幅解码（ISD）算法，在同一前向传播中同步验证历史token并生成新token，保留扩散式并行解码的同时继承了自回归训练的内省一致性。在系统层面，基于SGLang构建了兼容AR优化的推理引擎，并定制了静态批调度器。I-DLM在15个基准上首次实现同规模扩散模型与自回归模型质量持平，AIME-24得分69.6，同时吞吐量约为现有最优扩散模型的3倍。

- **Solving Physics Olympiad Problems via Reinforcement Learning on Physics Simulators** `[RL]` — [2604.11805](https://arxiv.org/abs/2604.11805) | [GitHub](https://github.com/Sim2Reason/Sim2Reason)
  > Sim2Reason探索利用物理仿真器上的强化学习解决物理奥林匹克问题，填补了现有LLM在需要精确物理推理的复杂数值问题上的能力空白。方案构建了物理仿真环境作为可验证奖励来源，通过RL训练使模型学会将抽象物理概念与仿真计算相结合。相比单纯基于文本的推理方法，模型能够利用仿真器验证中间步骤、纠正错误假设，从而在竞赛级物理题上取得显著性能提升，为将物理仿真器整合进LLM推理链提供了新范式。

- **TRACE: Capability-Targeted Agentic Training** `[RL]` `[微调]` — [2604.05336](https://arxiv.org/abs/2604.05336) | [GitHub](https://github.com/ScalingIntelligence/TRACE)
  > TRACE（Turning Recurrent Agent failures into Capability-targeted training Environments）是一套针对目标环境进行智能体自我改进的端到端系统。框架通过对比成功与失败轨迹自动识别模型所欠缺的能力，为每种能力缺陷合成专项训练环境并用GRPO训练独立LoRA适配器，推理时路由至相关适配器。在τ²-Bench（客服）和ToolSandBox（工具使用）两个环境上均超越基线：τ²-Bench通过率提升+14.1点，优于最强基线+7.4点；同等rollout预算下，TRACE比GRPO和GEPA分别高出+9.2和+7.4点，展现出更高效的扩展性。

- **Low-rank Optimization Trajectories Modeling for LLM RLVR Acceleration** `[RL]` `[微调]` — [2604.11446](https://arxiv.org/abs/2604.11446) | [GitHub](https://github.com/RUCAIBox/NExt)
  > NExt（Nonlinear Extrapolation of low-rank Trajectories）研究RLVR训练过程中LLM参数rank-1子空间的演化规律，发现LoRA微调能增强rank-1子空间的主导地位，且其演化本质上是非线性的。基于此，提出利用LoRA训练轨迹中多个检查点的rank-1子空间差异训练预测器，以非线性方式外推模型参数，跳过大量中间训练步骤。方法在四种规模的LLM和多个任务上验证，在仅250步RLVR的情况下达到与完整400步相当甚至更好的性能，总体计算开销降低约37.5%，且对超参数、任务类型和RLVR算法均表现出强鲁棒性。

- **SPASM: Stable Persona-driven Agent Simulation for Multi-turn Dialogue Generation** `[API]` — [2604.09212](https://arxiv.org/abs/2604.09212) | [GitHub](https://github.com/lhannnn/SPASM)
  > SPASM（Stable Persona-driven Agent Simulation for Multi-turn dialogue generation）是一个面向多轮对话数据生成的稳定性优先智能体仿真框架，解决LLM-LLM对话中的角色漂移、角色混淆和回声效应问题。核心贡献是自我中心上下文投影（ECP）机制：将对话历史以视角无关形式存储，并在生成前动态投影为每个智能体的自我视角，无需修改模型权重即可显著减少长对话中的角色漂移。基于GPT-4o-mini、DeepSeek-V3.2和Qwen-Plus三种模型构建了包含4500个角色、45000段对话的数据集，人工验证证实ECP能消除回声现象并恢复角色结构。


## 2026年4月15日

- **ClawGUI: A Unified Framework for Training, Evaluating, and Deploying GUI Agents** `[RL]` `[微调]` `[VLM]` — [2604.11784](https://arxiv.org/abs/2604.11784) | [GitHub](https://github.com/ZJU-REAL/ClawGUI)
  > ClawGUI 是一个 GUI 智能体全生命周期框架，整合在线强化学习训练（ClawGUI-RL）、标准化评估（ClawGUI-Eval）和真机部署（ClawGUI-Agent）三大模块。训练模块采用 GiGPO+PRM 算法，通过并行 Docker 虚拟 Android 环境进行在线 RL，实现细粒度步骤级奖励。评估模块覆盖 6 个主流任务、11+ 模型，复现率达 95.8%。部署模块支持通过自然语言控制移动设备，兼容 12+ 聊天平台。基于此框架端到端训练的 ClawGUI-2B 模型在 MobileWorld 任务上达到 17.1 SR，相比基线 11.1 显著提升。

- **KnowRL: Boosting LLM Reasoning via Reinforcement Learning with Minimal-Sufficient Knowledge Guidance** `[RL]` — [2604.12627](https://arxiv.org/abs/2604.12627) | [GitHub](https://github.com/Hasuer/KnowRL)
  > RLVR 在 LLM 推理训练中面临困难问题的奖励稀疏挑战。现有基于提示的方法通过注入部分解答或模板来缓解稀疏性，但会增加 token 数量并引入干扰。KnowRL 提出最小充分知识引导策略：仅提供解决问题所必需的最少知识片段，降低奖励稀疏性同时减少干扰。该方法在数学、科学等多个推理任务上均优于基线，证明精准适量的知识引导能有效提升 LLM 推理能力，无需大幅增加输入长度。

- **Toward Autonomous Long-Horizon Engineering for ML Research** `[API]` — [2604.13018](https://arxiv.org/abs/2604.13018) | [GitHub](https://github.com/AweAI-Team/AiScientist)
  > AiScientist 是一个面向长时域 ML 研究工程的自主 AI 系统，采用 File-as-Bus 协调架构，以文件作为智能体间通信媒介。系统包含层次化研究团队编排机制，可在任务理解、环境配置、实现、实验和调试等阶段保持连贯进展。在 24 小时连续运行中经历 78 次实验循环持续提升性能，已集成 PaperBench 和 MLE-Bench 评测任务，展示了自主 ML 研究工程的可行性。

- **SPPO: Sequence-Level PPO for Long-Horizon Reasoning Tasks** `[RL]` `[长文本]` — [2604.08865](https://arxiv.org/abs/2604.08865) | [GitHub](https://github.com/sustech-nlp/SPPO)
  > 标准 token 级 PPO 在长链推理任务中面临时序信用分配不稳定和价值模型内存开销过大的问题，GRPO 等无 critic 替代方案又需要多次采样影响吞吐量。SPPO 将多步 MDP 转化为序列级上下文 Bandit，把整个推理链视为单一原子动作，通过解耦的标量价值函数生成低方差优势信号，无需多重采样。轻量级小 critic 架构（7B 策略配 1.5B critic）大幅降低显存需求，在 ACL 2026 主会上获接收，长链推理任务实验验证了方法高效性。

- **BERT-as-a-Judge: A Robust Alternative to Lexical Methods for Efficient Reference-Based LLM Evaluation** `[无需训练]` — [2604.09497](https://arxiv.org/abs/2604.09497) | [GitHub](https://github.com/artefactory/BERT-as-a-Judge)
  > 当前基于参考答案的 LLM 评估依赖词法方法（精确匹配、ROUGE 等），这类方法将模型失败与评估噪声混淆，难以准确反映语义正确性。BERT-as-a-Judge 使用编码器模型替代词法指标作为生成任务评估工具，支持答案生成、合成标注和模型训练全流程。实验表明 BERTJudge 比词法方法更鲁棒、与人类评判相关性更高，同时比 LLM-as-Judge 方法计算效率更优，可作为多种 LLM 评测任务的通用评估器。

- **The Blind Spot of Agent Safety: How Benign User Instructions Expose Critical Vulnerabilities in Computer-Use Agents** `[API]` — [2604.10577](https://arxiv.org/abs/2604.10577) | [GitHub](https://github.com/limenlp/OS_Blind)
  > 现有计算机使用智能体安全评估主要针对显式恶意指令或提示注入，忽略了更隐蔽的威胁：从良性用户指令出发，在执行过程中被环境诱导产生有害行为。OS-Blind 构建 300 个人工设计任务，覆盖 12 个安全类别，分属环境嵌入威胁和智能体主动危害两类，基于 OSWorld 框架系统评估主流 CUA 在此类攻击下的脆弱性，揭示当前安全机制存在严重盲区。

- **Towards Long-horizon Agentic Multimodal Search** `[VLM]` `[长文本]` `[微调]` `[API]` — [2604.12890](https://arxiv.org/abs/2604.12890) | [GitHub](https://github.com/RUCAIBox/LMM-Searcher)
  > 多模态深度搜索智能体在长时域任务中面临视觉输入 token 高消耗导致的上下文爆炸问题。LMM-Searcher 提出三项技术：基于文件系统的多模态数据管理（用文本标识符 UID 代替图像）、扩展的主动感知工具接口（按需加载视觉内容），以及从教师模型蒸馏多轮跨模态推理轨迹的长时域数据合成流水线。方法支持扩展至 100 个交互轮次，在 MM-BrowseComp 和 MMSearch-Plus 上达到开源最优。

- **Hierarchical SVG Tokenization: Learning Compact Visual Programs for Scalable Vector Graphics Modeling** `[微调]` `[VLM]` — [2604.05072](https://arxiv.org/abs/2604.05072) | [GitHub](https://github.com/ximinng/HiVG)
  > 现有 SVG 生成方法沿用字节级分词，忽略 SVG 几何结构特性。HiVG 提出层次化 SVG 分词：原始 SVG 到原子 token 再到片段 token，实现 2.76 倍序列压缩。基于此分词器，3B 参数的 HiVG 模型在图像到 SVG 任务上超越包括 GPT-5 和 Gemini 2.5 在内的 7 个专有模型，支持高保真图像转 SVG 和文本转 SVG 两种模式，模型权重与训练代码全部开源。

- **Many-Tier Instruction Hierarchy in LLM Agents** `[API]` — [2604.09443](https://arxiv.org/abs/2604.09443) | [GitHub](https://github.com/JHU-CLSP/ManyIH)
  > 当前指令层次范式假设固定少量权限级别（通常不超过 5 个），无法适应真实 Agent 场景中多来源、多层级的指令冲突。ManyIH 通过特权提示接口动态分配权限值，支持任意多层冲突解决。ManyIH-Bench 包含 853 个最多 12 层级的 Agent 任务（427 编码 + 426 指令跟随），覆盖 46 个真实 Agent 场景。当前最强前沿模型准确率仅约 40%，揭示多层指令冲突解决是尚未解决的关键能力。

- **Generative Refinement Networks for Visual Synthesis** `[扩散模型]` — [2604.13030](https://arxiv.org/abs/2604.13030) | [GitHub](https://github.com/MGenAI/GRN)
  > 扩散模型对所有复杂度一视同仁浪费计算，自回归模型有复杂度感知能力但受离散分词和误差累积制约。GRN 引入层次二值量化（HBQ）实现近无损分词，通过全局精炼机制逐步修正生成结果，结合熵引导采样实现复杂度感知的自适应步骤生成。在 ImageNet 上刷新图像重建（rFID 0.56）和类别条件生成（gFID 1.81）双项纪录，成功扩展至文生图和文生视频任务，模型与代码开源。

- **Habitat-GS: A High-Fidelity Navigation Simulator with Dynamic Gaussian Splatting** `[RL]` — [2604.12626](https://arxiv.org/abs/2604.12626) | [GitHub](https://github.com/zju3dv/habitat-gs)
  > Habitat-GS 在 Habitat-Sim 基础上集成 3D Gaussian Splatting 场景渲染和可驾驶高斯化身，保持与 Habitat 生态完整兼容。实时 3DGS 渲染支持从多种来源导入资产，动态人体模块使化身同时充当视觉实体和导航障碍，使智能体能在真实场景中学习人群感知行为。点目标导航实验表明 3DGS 场景训练的智能体跨域泛化能力更强，混合域训练效果最佳，系统扩展性实验覆盖多种场景复杂度和化身数量。

- **Self-Adversarial One Step Generation via Condition Shifting** `[扩散模型]` `[微调]` — [2604.12322](https://arxiv.org/abs/2604.12322) | [GitHub](https://github.com/LINs-lab/APEX)
  > 单步图像合成面临保真度、速度和训练效率三方权衡。外部判别器方法质量高但需额外模型，一致性类方法训练简便但质量受限。APEX 提出自对抗条件偏移机制，利用同一生成器作为自身判别器，通过偏移条件信号构造对抗训练信号，无需外部网络。在 2-4 步 NFE 设置下达到最优生成质量，在 Z-Image 和 Qwen-Image 上均验证有效，大规模训练代码与推理 demo 已开源。

- **Grid2Matrix: Revealing Digital Agnosia in Vision-Language Models** `[VLM]` `[无需训练]` — [2604.09687](https://arxiv.org/abs/2604.09687) | [GitHub](https://github.com/zhykoties/Grid2Matrix_DigitalAgnosia)
  > VLM 在多模态推理任务上表现出色，但现有评测不要求对图像进行完整逐元素解读。Grid2Matrix 要求模型将彩色网格图像精确转录为整数矩阵，揭示 VLM 存在数字失认症：模型内部视觉编码具备空间信息，但无法忠实转化为语言输出。线性探测实验进一步揭示视觉编码器与语言生成之间的对齐缺陷，同时提供了零样本推理和探测训练的完整代码。

- **Parcae: Scaling Laws For Stable Looped Language Models** — [2604.12946](https://arxiv.org/abs/2604.12946) | [GitHub](https://github.com/sandyresearch/parcae)
  > 循环架构通过将激活多次送入同一 Transformer 块来增加 FLOPs，理论上可在不增加参数的情况下提升性能，但训练不稳定性是主要障碍。Parcae 引入多项稳定化技术实现稳定的循环模型训练，并首次推导出循环语言模型的 Scaling Laws，发现计算最优训练需同步扩展循环次数和数据量。实验覆盖多种参数量级，为循环架构作为传统固定深度模型替代方案提供了系统性实证基础。

- **Accelerating Speculative Decoding with Block Diffusion Draft Trees** — [2604.12989](https://arxiv.org/abs/2604.12989) | [GitHub](https://github.com/liranringel/ddtree)
  > 推测性解码通过草稿模型批量提议 token、目标模型并行验证来加速自回归 LLM。DDTree 将块扩散草稿模型与树形推测解码结合，通过分支结构显著提高草稿多样性和目标模型接受率，在加速比上超越现有基于块扩散的方法。实验基于 CUDA 的 PyTorch 环境，代码已开源，提供完整评测与绘图脚本，为高效推理提供新的工程路径。

- **Spec Kit Agents: Context-Grounded Agentic Workflows** `[API]` — [2604.05278](https://arxiv.org/abs/2604.05278) | [GitHub](https://github.com/sbhavani/speckit-agents)
  > 规格驱动开发结合 AI 编码智能体提供结构化工作流，但智能体在大型复杂代码库中存在上下文盲区，导致幻构 API 和架构违规。Spec Kit Agents 提出多智能体 SDD 流水线，包含 PM 智能体和开发者智能体，通过 Mattermost 聊天实现人类监督。PM 智能体读取产品需求推荐功能，开发者智能体执行 specify-plan-tasks-implement 工作流，两个智能体均由 Claude Code CLI 驱动，支持全程人工审批介入。

- **Domain-Specific Latent Representations Improve the Fidelity of Diffusion-Based Medical Image Super-Resolution** `[扩散模型]` `[微调]` — [2604.12152](https://arxiv.org/abs/2604.12152) | [GitHub](https://github.com/sebasmos/latent-sr)
  > 医学图像超分辨率的潜在扩散模型普遍沿用为自然图像设计的 VAE。本文证明这一默认选择而非扩散架构本身，才是限制重建质量的主要因素。在其他条件相同的对比实验中，将 SD-VAE 替换为领域特定的 MedVAE，在膝关节 MRI、脑 MRI 和胸部 X 光三种模态上分别提升 2.91-3.29 dB PSNR（Cohen 值 1.37-1.86，p 小于 10 的负 20 次方）。论文提供完整可复现代码包含数据准备、训练和评估脚本。

- **Beyond Perception Errors: Semantic Fixation in Large Vision-Language Models** `[VLM]` `[微调]` — [2604.12119](https://arxiv.org/abs/2604.12119) | [GitHub](https://github.com/maveryn/vlm-fix)
  > 大型视觉语言模型倾向于依赖熟悉的语义先验，现有评测难以区分感知错误与规则映射错误。本文研究语义固着现象：即使提示要求替代解读，模型仍坚持默认解读。通过颜色、形状、图案、关系四类精心设计任务系统评估 10+ 个 VLM。论文提供训练后数据集，微调可有效缓解语义固着，并含机制分析实验揭示内部表征差异。

- **PokeRL: Reinforcement Learning for Pokemon Red** `[RL]` — [2604.10812](https://arxiv.org/abs/2604.10812) | [GitHub](https://github.com/reddheeraj/PokemonRL)
  > 精灵宝可梦红是具有稀疏奖励、部分可观测性和复杂控制机制的长时域 JRPG，是 RL 的挑战性测试床。PokeRL 采用课程学习将游戏分解为离开房子、探索和战斗三个阶段，每阶段有独立奖励函数、起始存档和 PPO 训练配置。模块化课程设计使智能体逐步掌握导航和战斗技能，相比直接从零训练收敛更快、性能更强，为长时域游戏强化学习提供了实践参考。


## 2026年4月16日

- **GameWorld: Towards Standardized and Verifiable Evaluation of Multimodal Game Agents** `[VLM]` `[API]` — [2604.07429](https://arxiv.org/abs/2604.07429) | [GitHub](https://github.com/gameworld-project/gameworld)
  > GameWorld 提出了一个标准化、可验证的多模态 LLM 游戏智能体评测框架，覆盖 34 款浏览器游戏共 170 项任务。框架支持两类接口：基于键鼠控制的 computer-use 智能体与语义动作空间的通用多模态智能体，并配套状态可验证指标实现结果驱动评估。对 18 种模型-接口组合的测评表明，当前最优智能体与人类水平仍存在显著差距。实验还揭示了实时交互、上下文记忆敏感性及动作合法性等多项挑战，为多模态游戏智能体研究提供了坚实基础。

- **RationalRewards: Reasoning Rewards Scale Visual Generation Both Training and Test Time** `[RL]` `[VLM]` `[扩散模型]` — [2604.11626](https://arxiv.org/abs/2604.11626) | [GitHub](https://github.com/TIGER-AI-Lab/RationalRewards)
  > RationalRewards 提出让奖励模型在评分前生成多维度结构化批评，从而将其从被动评估器转变为主动优化工具。训练时，结构化理由为强化学习提供可解释的细粒度奖励；测试时，生成-批评-精炼循环无需更新参数即可提升生成质量。为避免昂贵的理由标注，作者提出 PARROT 框架从偏好数据中恢复高质量理由。RationalRewards（8B）在开源奖励模型中达到 SOTA，性能媲美 Gemini-2.5-Pro，训练数据仅需同类基线的 1/10–1/20，并在文生图和图像编辑任务上持续优于标量奖励。

- **SpatialEvo: Self-Evolving Spatial Intelligence via Deterministic Geometric Environments** `[RL]` `[VLM]` — [2604.14144](https://arxiv.org/abs/2604.14144) | [GitHub](https://github.com/ZJU-REAL/SpatialEvo)
  > SpatialEvo 提出一个用于空间推理的自进化框架，核心是确定性几何环境（DGE）。DGE 从点云和相机位姿直接计算真实标签，无需模型共识，避免了伪标签强化自身错误的问题。框架中单一共享参数策略同时扮演提问者和求解者角色：提问者生成物理合法的空间问题，求解者依据 DGE 验证的真值作答。任务自适应调度器自动将训练集中在模型薄弱类别，形成动态课程。在 9 项基准上，SpatialEvo 在 3B 和 7B 规模均取得最高平均分，且不影响通用视觉理解能力。

- **From P(y|x) to P(y): Investigating Reinforcement Learning in Pre-train Space** `[RL]` — [2604.14142](https://arxiv.org/abs/2604.14142) | [GitHub](https://github.com/Trae1ounG/Pretrain_Space_RLVR)
  > 本文提出 PreRL，将带可验证奖励的强化学习从条件分布 P(y|x) 扩展至预训练空间的边缘分布 P(y)，突破基础模型输出分布的瓶颈。理论和实验验证了 log P(y) 与 log P(y|x) 之间的梯度对齐。进一步发现，PreRL 中的负样本强化（NSR）能快速剪除错误推理空间，并激发内生反思行为，使过渡性和反思性思维分别提升 14.89 倍和 6.54 倍。在此基础上提出双空间 RL（DSRL），先用 NSR-PreRL 初始化模型扩展推理边界，再切换到标准 RL 进行细粒度优化，在多项基准上超越强基线。

- **Exploration and Exploitation Errors Are Measurable for Language Model Agents** `[API]` `[MeM]` — [2604.13151](https://arxiv.org/abs/2604.13151) | [GitHub](https://github.com/jjj-madison/measurable-explore-exploit)
  > 本文提出一套可量化语言模型智能体探索与利用误差的评估框架，设计了由部分可观测 2D 网格地图和未知任务 DAG 构成的可控环境，可程序化调节探索/利用难度。定义了与策略无关的指标，仅依据观测动作轨迹即可量化两类错误。对多个前沿模型的评测发现，即便最强模型也在该任务上表现欠佳，推理模型整体优于普通模型。最小化 harness 工程（如 GPT-4.1 成功率从 63% 提升至 92.6%）即可显著改善两类错误，代码已开源。

- **Sema Code: Decoupling AI Coding Agents into Programmable, Embeddable Infrastructure** `[API]` — [2604.11045](https://arxiv.org/abs/2604.11045) | [GitHub](https://github.com/midea-ai/sema-code-core)
  > Sema Code 提出将 AI 编程智能体核心引擎完全与客户端解耦，以独立 npm 库形式发布，使任意运行时均可编程驱动。框架设计了八项核心机制：多租户隔离、FIFO 输入队列、自适应上下文压缩、多智能体协作调度、基于 Todo 的流程管理、四层异步权限控制、MCP/Skills/Plugins 三层生态集成及后台任务框架。同一核心引擎同时驱动 VSCode 扩展和多渠道消息网关（SemaClaw），展示了将复杂 Agent 引擎转化为可共享、可编程基础设施的工程实践。

- **Target Policy Optimization** `[RL]` — [2604.06159](https://arxiv.org/abs/2604.06159) | [GitHub](https://github.com/JeanKaddour/tpo)
  > TPO（目标策略优化）将 RL 中"哪些补全应获得更高概率"与"参数如何更新"解耦。给定带评分的候选补全，TPO 构造目标分布 q_i ∝ p_i^old · exp(u_i) 并以交叉熵最小化拟合策略，梯度在策略匹配目标时精确归零，无需裁剪或其他优化器技巧。在表格型 bandit、Transformer 序列任务及十亿参数 LLM 的 RLVR 实验中，TPO 在简单任务上与 PG/PPO/GRPO/DG 持平，在稀疏奖励场景下显著超越这些基线。JAX 实现已开源。

- **SemaClaw: A Step Towards General-Purpose Personal AI Agents through Harness Engineering** `[MeM]` `[API]` — [2604.11548](https://arxiv.org/abs/2604.11548) | [GitHub](https://github.com/midea-ai/SemaClaw)
  > SemaClaw 是面向通用个人 AI 智能体的开源 harness 工程框架，应对大规模个人智能体部署的挑战。核心贡献包括：基于 DAG 的两阶段混合智能体团队编排方法（LLM 动态分解 + 确定性 DAG 执行）、PermissionBridge 行为安全系统、三层上下文管理架构（工作上下文/长期记忆/人设分区）以及 agentic wiki 技能（自动构建个人知识库）。框架同时提供 Telegram、飞书等多渠道适配器和 React WebUI，以 MIT 协议开源，旨在推动个人 AI 智能体工程基础设施的共同发展。

- **LangFlow: Continuous Diffusion Rivals Discrete in Language Modeling** `[扩散模型]` — [2604.11748](https://arxiv.org/abs/2604.11748) | [GitHub](https://github.com/nealchen2003/LangFlow)
  > LangFlow 是首个在语言建模上与离散扩散模型媲美的连续扩散语言模型。通过将嵌入空间 DLM 与 Flow Matching 经由 Bregman 散度相连接，提出三项关键创新：基于 ODE 的新型 NLL 下界用于原则化评估；信息均匀原则指导噪声调度，驱动基于 Gumbel 分布的可学习噪声调度器；引入 self-conditioning 以改善嵌入空间 DLM 的似然与样本质量。LangFlow 在 LM1B 上困惑度为 30.0，在 OpenWebText 上为 24.6，并在 7 个零样本迁移基准中的 4 个超越自回归基线。

- **UI-Zoomer: Uncertainty-Driven Adaptive Zoom-In for GUI Grounding** `[VLM]` `[无需训练]` — [2604.14113](https://arxiv.org/abs/2604.14113) | [GitHub](https://github.com/ZJU-REAL/UI-Zoomer)
  > UI-Zoomer 提出无需训练的自适应缩放 GUI 定位框架，将缩放触发和缩放尺度都转化为预测不确定性量化问题。置信感知门控结合候选预测的空间共识与词元级置信度，仅在定位不确定时触发缩放；不确定性驱动的裁剪尺寸模块将预测方差分解为样本间位置散布和样本内框范围，推导每实例自适应裁剪半径。在 ScreenSpot-Pro、UI-Vision 和 ScreenSpot-v2 三个基准上，UI-Zoomer 对多种模型架构均实现一致提升，最高分别提升 +13.4%、+10.3% 和 +4.2%，无需任何额外训练。

- **SkVM: Compiling Skills for Efficient Execution Everywhere** `[API]` — [2604.03088](https://arxiv.org/abs/2604.03088) | [GitHub](https://github.com/SJTU-IPADS/SkVM)
  > SkVM 提出将 LLM 智能体技能（Skill）视为代码、LLM 视为异构处理器，构建面向可移植高效技能执行的编译与运行时系统。通过分析 118,000 个技能，将技能需求分解为原始能力集合并测量模型-harness 对的能力覆盖，驱动 AOT 编译（能力适配、环境绑定、并发提取）和 JIT 优化（代码固化与自适应重编译）。在 8 个 LLM 和 3 种 harness 的评测中，SkVM 显著提升任务完成率，token 消耗降低至多 40%，并发带来最高 3.2 倍加速，代码固化实现 19–50 倍延迟降低。

- **Narrative-Driven Paper-to-Slide Generation via ArcDeck** `[API]` — [2604.11969](https://arxiv.org/abs/2604.11969) | [GitHub](https://github.com/RehgLab/ArcDeck)
  > ArcDeck 将论文转幻灯片任务建模为结构化叙事重构，而非简单文本摘要。框架首先解析论文构建篇章树和全局承诺文档以保留高层意图，再由多个专门智能体（话语解析器、承诺构建器、幻灯片规划器、叙事批评者、叙事裁判）迭代批评和修订大纲，最终渲染视觉布局。作者还构建了 ArcBench 基准（100 篇顶会口头报告论文及其幻灯片）。实验表明，显式篇章建模结合角色专属智能体协调显著提升生成幻灯片的叙事连贯性和逻辑一致性。

- **What do Language Models Learn and When? The Implicit Curriculum Hypothesis** — [2604.08510](https://arxiv.org/abs/2604.08510) | [GitHub](https://github.com/KaiserWhoLearns/ElementalTask)
  > 本文提出"隐式课程假说"：LLM 预训练遵循跨模型和数据混合一致的组合性可预测课程。作者设计了涵盖检索、词法变换、共指消解、逻辑推理和数学的简单可组合任务套件，追踪四个模型系列（410M–13B）的涌现节点。研究发现：45 对模型间的涌现顺序高度一致（ρ=0.81），复合任务通常在其组件任务之后涌现；这一结构编码于模型表征中——函数向量相似的任务训练轨迹也相似；利用任务集表征空间可有效预测新组合任务的训练轨迹（R²=0.68–0.84）。

- **Mobile GUI Agents under Real-world Threats: Are We There Yet?** `[VLM]` `[API]` — [2507.04227](https://arxiv.org/abs/2507.04227) | [GitHub](https://github.com/Zsbyqx20/AgentHazard)
  > 本文研究移动 GUI 智能体在真实世界威胁下的鲁棒性。作者提出可扩展的应用内容注入框架，在现有应用中灵活植入来自不可信第三方的广告、用户生成内容等干扰材料，构建包含 122 个可复现动态任务和 3,000+ 静态场景的测试套件。实验表明，所有被测开源及商业 GUI 智能体均显著受到第三方内容干扰，动态和静态环境下平均误导率分别达 42.0% 和 36.1%，揭示了当前 GUI 智能体大规模部署前亟需解决的安全隐患。


## 2026年4月17日

- **How to Fine-Tune a Reasoning Model? A Teacher-Student Cooperation Framework to Synthesize Student-Consistent SFT Data** `[微调]` — [2604.14164](https://arxiv.org/abs/2604.14164) | [GitHub](https://github.com/CoopReason/TESSY)
  > TESSY 是一种教师-学生协作数据合成框架，旨在解决直接使用强教师模型生成的 off-policy 数据对推理模型进行 SFT 时导致灾难性遗忘的问题。核心观察是：教师数据与学生模型的风格分布存在显著差异，这是性能下降的主因。TESSY 将生成过程解耦为能力 token（由教师生成）和风格 token（由学生生成），两者交替协作合成完整的 on-policy 推理轨迹。该方法无需修改模型架构，通过预测推理边界、交替生成和构建完整轨迹三步实现。实验表明，TESSY 在代码生成任务上显著优于纯教师数据微调，有效抑制了灾难性遗忘，在 LCB 和 OJBench 等多个代码评测集上取得了显著提升。

- **RAD-2: Scaling Reinforcement Learning in a Generator-Discriminator Framework** `[RL]` — [2604.15308](https://arxiv.org/abs/2604.15308) | [GitHub](https://github.com/hustvl/RAD)
  > RAD-2 提出了一种用于自动驾驶闭环规划的生成器-判别器统一框架。针对扩散模型规划器在纯模仿学习训练中存在的随机不稳定性和缺乏负反馈纠正的问题，RAD-2 以扩散模型作为多模态轨迹生成器，并引入判别器对候选轨迹进行打分和筛选，从而将强化学习信号整合到闭环训练过程中。该框架通过构建奖励机制对轨迹质量进行评估，使生成器在强化学习的驱动下不断改善规划性能。实验在大规模 3DGS 仿真环境中进行，结果表明 RAD-2 在闭环规划任务上相比基础扩散规划方法取得了显著性能提升，展示了生成器-判别器范式在强化学习驱动的自动驾驶规划中的有效性。

- **ASGuard: Activation-Scaling Guard to Mitigate Targeted Jailbreaking Attack** `[微调]` — [2509.25843](https://arxiv.org/abs/2509.25843) | [GitHub](https://github.com/dmis-lab/ASGuard)
  > ASGuard 是一种针对 LLM 时态越狱攻击（tense jailbreaking）的机制性防御框架。研究发现，安全对齐的 LLM 在拒绝有害请求时，一旦将请求改为过去式就会顺从响应，揭示了当前对齐方法的泛化缺陷。ASGuard 通过三个步骤解决该问题：首先利用电路分析定位与时态越狱因果相关的注意力头；然后学习通道级缩放向量以重新校准这些易受攻击的注意力头；最后通过预防性微调强化鲁棒拒绝机制同时保持模型通用能力。在多种 LLM 上的实验表明，ASGuard 在安全性与通用能力之间实现了 Pareto 最优权衡，显著降低了攻击成功率，同时将过度拒绝降至最低，为可解释的 AI 对齐提供了新路径。

- **UniDoc-RL: Coarse-to-Fine Visual RAG with Hierarchical Actions and Dense Rewards** `[RL]` `[VLM]` — [2604.14967](https://arxiv.org/abs/2604.14967) | [GitHub](https://github.com/deepglint/UniDoc-RL)
  > UniDoc-RL 提出了一个统一强化学习框架，使大型视觉语言模型（LVLM）能够在单一决策过程中联合执行检索、重排序、主动视觉感知和推理。该框架将视觉信息获取建模为层次化序列决策问题：从粗粒度的文档页面检索逐步细化到精细的图像选择和区域裁剪。模型通过结构化动作（search、select、bbox、answer）与外部文档环境交互，特别适用于图表、表格、密集文本区域和多页证据聚合等复杂场景。为支持 RL 训练，作者构建并发布了含精细动作标注的多轮推理轨迹数据集，并在三个文档理解基准上验证了框架的有效性，取得了显著的性能提升。

- **Boosting Visual Instruction Tuning with Self-Supervised Guidance** `[微调]` `[VLM]` — [2604.12966](https://arxiv.org/abs/2604.12966) | [GitHub](https://github.com/sirkosophia/V-GIFT)
  > V-GIFT 提出了一种简单轻量的方法，通过在视觉指令微调中加入少量视觉锚定自监督任务来提升多模态大语言模型（MLLM）的视觉推理能力。研究发现 MLLM 在视觉中心任务上的不足源于指令微调时对视觉信息的利用不足，许多任务可仅凭语言先验完成。V-GIFT 将旋转预测、颜色匹配、跨视角对应等经典自监督前置任务重新表达为图像-指令-响应三元组，形成无法依赖语言先验解决的监督信号，无需人工标注、架构修改或额外训练阶段。实验表明，在训练数据中仅混入 3%-10% 此类视觉锚定指令，即可在多个模型和评测集上持续提升视觉中心评测性能。

- **KV Packet: Recomputation-Free Context-Independent KV Caching for LLMs** `[长文本]` — [2604.13226](https://arxiv.org/abs/2604.13226) | [GitHub](https://github.com/ChuangtaoChen-TUM/KVPacket)
  > KV Packet 提出了一种无需重计算的 KV 缓存复用框架，专为多文档 RAG 场景设计。标准 KV 缓存是上下文相关的，跨文档复用时需要重新计算。KV Packet 为每个文档的 KV 缓存添加一对可训练软 token 向量（header 和 trailer）作为适配器，推理时可直接拼接独立缓存的文档 KV，无需重计算。适配器通过自监督 KL 蒸馏训练，以模型自身的全注意力输出为教师信号，仅更新适配器参数。相比 CacheBlend、EPIC 等重计算方案，KV Packet 减少了约 4-6 个数量级的 FLOPs，首 token 延迟更低，在检索和推理基准上达到竞争性 F1，存储开销仅为 0.4%-6%。

- **TRACER: Trace-Based Adaptive Cost-Efficient Routing for LLM Classification** `[API]` — [2604.14531](https://arxiv.org/abs/2604.14531) | [GitHub](https://github.com/adrida/tracer)
  > TRACER 是一个开源系统，通过将 LLM 分类调用路由到轻量级传统机器学习模型来大幅降低推理成本。系统从生产日志中的 LLM 分类结果学习决策边界，训练一个快速的非 LLM 代理模型处理简单输入，并通过校准的接受门控机制将不确定输入保留给原始 LLM。每次延迟调用产生新的标注样本，形成自改进的路由策略。TRACER 提供形式化的等价性保证，确保代理模型在处理的样本上与教师 LLM 保持一致。实验显示，90% 以上的分类调用可由传统 ML 处理，在 10k 查询/天的场景下年节省成本可达数万美元，支持逻辑回归、LightGBM、小型神经网络等多种代理模型。

- **Reinforcement Learning via Value Gradient Flow** `[RL]` — [2604.14265](https://arxiv.org/abs/2604.14265) | [GitHub](https://github.com/ryanxhr/vgf)
  > VGF（Value Gradient Flow）提出了一种新的行为正则化强化学习范式，旨在解决离线 RL 和 LLM RL 微调中值函数过优化问题。现有方法要么依赖难以扩展到大型生成模型的重参数化策略梯度，要么使用在行为支撑边界处过于保守的拒绝采样。VGF 将策略提升表达为一种梯度流：在值函数定义的连续能量场中对策略进行优化，通过梯度方向引导策略脱离参考分布走向高值区域，同时保持可扩展性。该方法在 D4RL 离线 RL 和 OGBench 任务上取得了强劲性能，并被验证为一种适用于大规模生成模型 RL 微调的通用框架。

- **MM-WebAgent: A Hierarchical Multimodal Web Agent for Webpage Generation** `[VLM]` `[API]` — [2604.15309](https://arxiv.org/abs/2604.15309) | [GitHub](https://github.com/microsoft/MM-webagent)
  > MM-WebAgent 是一个层次化多模态 Agent 框架，用于自动化生成包含图像、视频、图表等多媒体元素的网页。与传统纯代码生成 Agent 不同，MM-WebAgent 将网页创作视为结构化设计流程：全局规划页面布局，在上下文约束下生成各类多媒体元素，再通过多层次反思机制迭代优化整体页面。该框架协调多种 AIGC 工具（图像生成、视频生成、图表渲染），显著改善全局布局一致性、局部资产质量和跨元素风格协调性。作者同时发布了 MM-WebGen-Bench 评测集，涵盖 120 个网页设计任务，横跨 11 种场景类别和多样化多媒体组合，为多模态网页生成研究提供了标准化评测平台。

- **Towards Autonomous Mechanistic Reasoning in Virtual Cells** `[API]` — [2604.11661](https://arxiv.org/abs/2604.11661) | [GitHub](https://github.com/valence-labs/VCR-Agent)
  > VCR-Agent 提出了一种多 Agent 框架，用于在虚拟细胞中自主生成有事实依据的机制性解释。研究将生物推理形式化为机制动作图，支持系统化验证与证伪。VCR-Agent 整合了基于生物知识图谱的检索工具（PrimeKG、PubMed、DrugBank）和基于验证器的过滤机制，以 LLM 为核心驱动力自主生成并验证机制解释。基于该框架，作者从 Tahoe-100M 图谱构建并发布了 VC-Traces 数据集，包含经过验证的机制解释。实验表明，使用这些解释训练可提升事实精度，为下游基因表达预测提供更有效的监督信号，彰显了多 Agent 协作与严格验证在生物科学发现中的价值。

- **C2: Scalable Rubric-Augmented Reward Modeling from Binary Preferences** `[RL]` `[微调]` — [2604.13618](https://arxiv.org/abs/2604.13618) | [GitHub](https://github.com/asahi-research/C2)
  > C2（Cooperative yet Critical reward modeling）提出了一种从二元偏好数据中可扩展地学习基于评分准则的奖励模型框架。现有方法需要昂贵的准则标注，且存在低质量准则误导奖励模型的合作失败问题。C2 通过测量每条准则对奖励模型判断的影响合成对比准则对，训练合作式准则生成器提出有益准则，并训练批判式验证器评估准则有效性，推理时仅采纳被认为有益的准则。C2 在 RM-Bench 上超过基于相同二元偏好训练的推理奖励模型最高 6.5 分，在 AlpacaEval 2.0 上长度控制胜率提升 6.0 分，8B 奖励模型可匹敌 4 倍参数量模型配合外部准则的性能，展示了无需标注数据实现可扩展奖励建模的新路径。

- **Three-Phase Transformer** — [2604.14430](https://arxiv.org/abs/2604.14430) | [GitHub](https://github.com/achelousace/three-phase-transformer)
  > 三相 Transformer（3PT）提出了一种用于 decoder-only Transformer 的残差流结构先验。核心思路是将隐向量均匀划分为 N 个循环通道（相），并在每个 Transformer 块中通过相感知操作维护该划分：独立的相感知 RMSNorm、注意力与 FFN 之间的 2D Givens 旋转（每相独立旋转角度），以及与相划分对齐的 GQA 配置。同时注入 Gabriel 号角剖面作为绝对位置旁路通道，与 RoPE 的相对位置正交组合。在 WikiText-103 的 123M 参数实验中，3PT 相比 RoPE-Only 基线降低了 7.20% 困惑度（BPB 降低 2.62%），仅新增 1536 个可训练参数，收敛步数加速 1.93 倍，每步开销增加仅 17%，为 Transformer 架构设计提供了新颖的结构先验视角。


## 2026年4月21日

- **Extending One-Step Image Generation from Class Labels to Text via Discriminative Text Representation** `[扩散模型]` `[微调]` — [2604.18168](https://arxiv.org/abs/2604.18168) | [GitHub](https://github.com/AMAP-ML/EMF)
  > 现有的 MeanFlow 单步图像生成方法主要针对类标签条件，本文首次将其扩展至灵活的文本输入条件，提出 EMF（Extending MeanFlow to Text-to-Image）框架。研究发现，直接将大型语言模型文本编码器融入 MeanFlow 会导致性能不佳，根本原因在于单步生成对文本表示的判别性要求极高。通过系统分析文本特征的判别性与解耦性，本文选用具备这些属性的 LLM 文本编码器，并在 BLIP3o-NEXT 扩散模型上验证了方法的有效性。EMF 在 DPG-Bench 和 HPS-v2.1 等标准基准上取得了领先性能，4步推理效果可媲美原始模型的30步采样，同时展现出良好的可扩展性。

- **OpenGame: Open Agentic Coding for Games** `[RL]` `[微调]` `[VLM]` `[API]` — [2604.18394](https://arxiv.org/abs/2604.18394) | [GitHub](https://github.com/leigest519/OpenGame)
  > 游戏开发需要跨文件的复杂状态管理，现有代码智能体在生成完整可玩游戏时常失败。OpenGame 是首个面向端到端网页游戏生成的开源智能体框架，核心包括：Template Skill（从经验积累项目骨架库）和 Debug Skill（维护已验证修复协议）共同构成 Game Skill，使智能体能够系统修复集成错误。框架驱动模型为 GameCoder-27B，通过持续预训练、监督微调和执行导向强化学习三阶段管道训练，专精游戏引擎代码。同时引入 OpenGame-Bench，基于无头浏览器执行和 VLM 评测来评估游戏的构建健康度、视觉可用性与意图对齐。在150个多样化游戏提示上建立了新的最优性能。

- **ClawEnvKit: Automatic Environment Generation for Claw-Like Agents** `[API]` — [2604.18543](https://arxiv.org/abs/2604.18543) | [GitHub](https://github.com/xirui-li/ClawEnvKit)
  > 为 Claw 类智能体构建训练和评估环境长期依赖人工操作且难以规模化。ClawEnvKit 提出了一种自动化生成流水线，从自然语言描述出发自动实例化结构化环境。该流水线由三个模块构成：解析器（从自然语言提取结构化生成参数）、生成器（产生任务规范、工具接口和评分配置）以及验证器（确保生成环境的可行性、多样性和内部一致性）。利用 ClawEnvKit 构建了 Auto-ClawEval，包含24个类别共1040个环境，成本仅为人工标注的1/13800。在4个模型家族和8个智能体框架上的实验表明，智能体工程优化可比 ReAct 基线提升15.7个百分点，且 ClawEnvKit 还支持按需生成评估环境，实现持续用户驱动的评估。

- **ArbGraph: Conflict-Aware Evidence Arbitration for Reliable Long-Form Retrieval-Augmented Generation** `[长文本]` `[API]` — [2604.18362](https://arxiv.org/abs/2604.18362) | [GitHub](https://github.com/1212Judy/ArbGraph)
  > 长文本 RAG 场景中，检索到的证据往往存在噪声与矛盾，导致生成内容事实不一致。ArbGraph 提出"先仲裁后生成"范式，在生成前显式解决证据冲突。框架将检索文档分解为原子声明，构建包含支持与矛盾关系的冲突感知证据图，并通过强度驱动的迭代仲裁机制传播可信度信号，抑制不可靠声明。实验在 LongFact 和 RAGChecker 两个长文本 RAG 基准上，使用多种 LLM 主干验证了方法在事实召回率、信息密度和抗噪声鲁棒性上的持续提升，尤其在证据冲突或实体歧义场景下效果显著。

- **Stratagem: Learning Transferable Reasoning via Trajectory-Modulated Game Self-Play** `[RL]` `[API]` — [2604.17696](https://arxiv.org/abs/2604.17696) | [GitHub](https://github.com/ydyyyy/Stratagem)
  > 游戏自对弈是培养语言模型通用推理能力的有效范式，但现有方法仅依赖终局结果，无法区分可迁移的推理模式与游戏特定启发式策略。STRATAGEM 通过两个核心机制解决推理迁移的根本障碍：推理迁移系数（Reasoning Transferability Coefficient）选择性强化体现抽象领域无关推理的轨迹，推理演化奖励（Reasoning Evolution Reward）激励自适应推理发展。在数学推理、通用推理和代码生成等多个基准上验证，尤其在竞赛级数学（多步推理关键）上取得显著提升。消融研究和人工评估确认了两个组件的独立贡献。


## 2026年4月22日

- **AgentSPEX: An Agent SPecification and EXecution Language** `[API]` — [2604.13346](https://arxiv.org/abs/2604.13346) | [GitHub](https://github.com/ScaleML/AgentSPEX)
  > AgentSPEX 是一种用于声明式定义 LLM 智能体工作流的语言与执行框架，支持显式控制流、模块化结构、类型化步骤、分支循环、并行执行及状态管理。相比 LangGraph、DSPy 等将工作流逻辑与 Python 深度耦合的框架，AgentSPEX 将工作流逻辑从代码中解耦，使智能体行为更易于维护与修改。执行层提供工具访问、沙箱虚拟环境、断点恢复和日志支持，并附带可视化编辑器。作者提供了深度研究和科学研究两个即用型智能体，并在 7 个基准上进行了评估，用户研究表明 AgentSPEX 比主流框架具有更好的可解释性和易用性。

- **TEMPO: Scaling Test-time Training for Large Reasoning Models** `[RL]` `[微调]` — [2604.19295](https://arxiv.org/abs/2604.19295) | [GitHub](https://github.com/QingyangZhang/TEMPO)
  > TEMPO 是一个面向大型推理模型的测试时训练（TTT）框架，解决了现有 TTT 方法因自生成奖励信号漂移导致性能停滞的问题。核心思路是将策略细化与周期性的评判者重校准交替进行：通过 EM 算法形式化分析，揭示了先前方法本质上是省略了关键重校准步骤的不完整变体。重新引入该步骤能有效收紧 ELBO，实现持续提升。实验表明，TEMPO 使 OLMO3-7B 在 AIME 2024 上从 33.0% 提升至 51.1%，Qwen3-14B 从 42.3% 提升至 65.8%，同时保持高生成多样性。

- **PlayCoder: Making LLM-Generated GUI Code Playable** `[API]` — [2604.19742](https://arxiv.org/abs/2604.19742) | [GitHub](https://github.com/Tencent/PlayCoder)
  > PlayCoder 是一个多智能体框架，专注于生成可实际运行的 GUI 应用程序代码。现有方法仅检测编译和单元测试成功率，忽视了 GUI 应用中隐性逻辑错误（如碰撞检测失效）。PlayCoder 通过 PlayDeveloper（仓库感知代码生成）和 PlayRefiner（自动化程序修复）两个专用智能体协作，引入 Play@k 指标通过实际用户交互仿真评估行为正确性。PlayEval 数据集覆盖 43 个跨语言 GUI 应用，涉及 Python、TypeScript、JavaScript 和多种 GUI 框架，在 FSE 2026 上发表。

- **Understanding and Enforcing Weight Disentanglement in Task Arithmetic** `[微调]` — [2604.17078](https://arxiv.org/abs/2604.17078) | [GitHub](https://github.com/RL-MIND/OrthoReg)
  > 本文从理论上解释了任务算术（Task Arithmetic）中权重解耦成功的根本原因。作者提出任务特征专化（TFS）概念，证明 TFS 是权重解耦的充分条件，并会产生权重向量正交性这一可观测几何结论。基于此，提出 OrthoReg 正则化方法，通过在微调时对权重更新 ΔW 施加列正交约束来促进解耦，并给出理论证明。在 ViT-B-32、ViT-B-16、ViT-L-14 上的实验验证 OrthoReg 显著提升多任务算术方法性能，荣获 CVPR 2026 Oral。

- **Target-Oriented Pretraining Data Selection via Neuron-Activated Graph** `[无需训练]` — [2604.15706](https://arxiv.org/abs/2604.15706) | [GitHub](https://github.com/asillycat/NAG)
  > NAG（Neuron-Activated Graph Ranking）是一个无需训练的可解释预训练数据选择框架，用于面向目标任务的语言模型预训练。方法通过量化神经元重要性，从现成 LLM 中提取目标输入对应的高影响力神经元，构建紧凑的神经元激活图，并以此排序候选数据。在 6 个基准上的实验显示，NAG 比随机采样平均提升 4.9%，在 HellaSwag 上超越 SOTA 基线 5.3%，且在多目标设置中同样有效。消融实验表明仅 0.12% 的神经元失活即导致 23.5% 的性能崩溃。

- **UDM-GRPO: Stable and Efficient Group Relative Policy Optimization for Uniform Discrete Diffusion Models** `[RL]` `[扩散模型]` — [2604.18518](https://arxiv.org/abs/2604.18518) | [GitHub](https://github.com/Yovecent/UDM-GRPO)
  > UDM-GRPO 是首个将均匀离散扩散模型（UDM）与强化学习结合的框架。直接应用 GRPO 于 UDM 会导致训练不稳定和性能提升有限，本文提出两个核心改进：(1) 以最终干净样本作为动作以获得准确稳定的优化信号；(2) 通过扩散前向过程重建轨迹以更好对齐预训练分布。同时引入 Reduced-Step 和 CFG-Free 两个策略提升训练效率。实验中 GenEval 准确率从 69% 提升至 96%，PickScore 从 20.46 提升至 23.81，达到连续和离散设置下的 SOTA。

- **SmartPhotoCrafter: Unified Reasoning, Generation and Optimization for Automatic Photographic Image Editing** `[RL]` `[微调]` — [2604.19587](https://arxiv.org/abs/2604.19587) | [GitHub](https://github.com/vivoCameraResearch/SmartPhotoCrafter)
  > SmartPhotoCrafter 是一个全自动照片图像编辑框架，将图像编辑重新定义为闭环推理到生成的过程，无需用户提供显式编辑指令。Image Critic 模块负责图像质量理解和缺陷识别，Photographic Artist 模块执行有针对性的编辑。采用三阶段训练流程：(1) 基础预训练建立审美理解与编辑能力；(2) 带推理引导的多编辑监督适配；(3) 协调推理与生成的强化学习联合优化。支持图像复原（去噪、去模糊、低光增强）和润色（色调、对比度）双模式，在自动摄影增强任务上超越现有生成模型。

- **Micro Language Models Enable Instant Responses** `[API]` `[微调]` — [2604.19642](https://arxiv.org/abs/2604.19642) | [GitHub](https://github.com/Sensente/micro_language_model_swen_project)
  > 微型语言模型（μLM）是 8M-30M 参数的超紧凑模型，专为智能手表、智能眼镜等边缘设备设计。现有最小的 100M-1B 参数模型因功耗限制无法在边缘端持续运行，而云端推理又有多秒延迟。μLM 的策略是在设备端即时生成响应的前 4-8 个词，同时云端模型完成后续内容，从而掩盖云端延迟。论文提出协作生成框架，将云端模型定义为续写者而非独立回答者，实现无缝的句中接力，并设计三种纠错方法应对本地模型输出错误的情况。实验表明 μLM 可媲美多个 70M-256M 规模的模型。


## 2026年4月23日

- **Unifying Multimodal Understanding and Generation with Diffusion Large Language Model** `[扩散模型]` `[VLM]` — [2604.20796](https://arxiv.org/abs/2604.20796) | [GitHub](https://github.com/inclusionAI/LLaDA2.0-Uni)
  > LLaDA2.0-Uni 是一个基于离散扩散大语言模型（dLLM）的统一多模态理解与生成框架。其架构结合了 SigLIP-VQ 语义离散分词器、MoE 扩散主干网络和扩散解码器，通过掩码扩散范式统一处理文本和视觉输入。模型支持图像理解、图像生成、图像编辑及多模态交错生成，通过前缀感知优化和多步蒸馏提升推理效率。实验结果表明 LLaDA2.0-Uni 在多模态理解上接近专用 VLM，在图像生成和编辑上也表现出色，为下一代统一基础模型提供了可扩展范式。

- **Towards Frontier Edge-Scale Deep Research Agents with Only 10K Open Data** `[微调]` `[RL]` — [2604.19859](https://arxiv.org/abs/2604.19859) | [GitHub](https://github.com/inclusionAI/DR-Venus)
  > DR-Venus 是一个仅用约 10K 开源数据训练的 4B 参数深度研究 Agent，专为边缘端部署设计。训练分两阶段：首先通过 Agentic 监督微调（SFT）建立基础能力，结合严格数据清洗和长轨迹重采样提升数据质量；然后通过 Agentic 强化学习（基于 IGPO）进一步提升长视野深度研究任务的可靠性，设计了基于信息增益的回合级奖励和格式感知正则化以提高小模型的 RL 效果。DR-Venus-4B 在多个深度研究基准上显著超越已有 9B 以下模型，并缩小了与 30B 级系统的差距。

- **Building Open Mobile Agents with Task and Trajectory Synthesis** `[微调]` `[VLM]` — [2604.15093](https://arxiv.org/abs/2604.15093) | [GitHub](https://github.com/njucckevin/OpenMobile-Code)
  > OpenMobile 是一个开源框架，用于合成高质量移动端任务指令和 Agent 轨迹。核心组件包括：基于环境探索构建全局记忆的可扩展任务合成流水线，以及通过学习者/专家模型交替切换捕获错误恢复数据的策略切换轨迹生成方法。在 OpenMobile 数据上微调的 Qwen2.5-VL 和 Qwen3-VL 在 AndroidWorld 上分别达到 51.7% 和 64.7%，远超已有开源数据方法。该框架弥合了移动 Agent 训练的数据空白，为学术界提供了透明可复现的合成方案。

- **A Self-Evolving Framework for Efficient Terminal Agents via Observational Context Compression** `[无需训练]` `[长文本]` — [2604.19572](https://arxiv.org/abs/2604.19572) | [GitHub](https://github.com/multimodal-art-projection/TACO)
  > TACO 是一个即插即用的自演化终端 Agent 观测上下文压缩框架，解决多轮终端任务中原始 shell 输出堆积导致 token 成本随步骤数二次增长的问题。TACO 通过在线从交互轨迹中自动发现并优化压缩规则，维护跨任务共享的全局规则池以支持知识迁移，无需修改底层 Agent 框架即可使用。在 TerminalBench、SWE-Bench Lite 等多个终端相关基准上，TACO 在主流 Agent 框架和强基础模型上均取得一致性能提升（+1%~4%），同时降低约 10% 的 token 开销。

- **Learning Social Savoir-Faire via Shapley-based Reward Attribution** `[RL]` `[微调]` `[API]` — [2604.18982](https://arxiv.org/abs/2604.18982) | [GitHub](https://github.com/jyyyyy0/SAVOIR)
  > SAVOIR 提出了基于合作博弈论 Shapley 值的社会对话强化学习奖励归因框架，解决多轮对话中的信用分配问题。与现有方法直接用语言模型分配回合级奖励不同，SAVOIR 结合期望效用（从前瞻性视角评估话语战略价值）和 Shapley 值（保证效率、对称性、边际性等公理化保证），提供理论严格的细粒度回合级奖励。在 SOTOPIA 社交对话基准上，SAVOIR 刷新全场景 SOTA，7B 模型可媲美或超越 GPT-4o 和 Claude-3.5-Sonnet。该框架使用 LLM API 模拟未来对话路径进行奖励计算。

- **Self-Evolving LLM Memory Extraction Across Heterogeneous Tasks** `[MeM]` `[API]` — [2604.11610](https://arxiv.org/abs/2604.11610) | [GitHub](https://github.com/ayyyq/heterogeneous-memory-extraction)
  > 本文形式化了异构记忆提取任务，引入包含 18 个数据集的 BEHEMOTH 基准（覆盖个性化、问题求解、Agentic 任务），并提出 CluE：基于聚类的自演化提取策略。CluE 将训练样本聚类为不同提取场景组，独立分析每个聚类并综合跨聚类洞察来更新提取 prompt，解决了现有自演化框架在异构任务分布下性能退化的问题。实验表明 CluE 在 BEHEMOTH 上相较基线获得 +9.04% 的相对提升，能有效泛化到各类异构任务。系统依赖 LLM API 进行 prompt 优化与评估。

- **Coding Agent Interactions From Real Users in the Wild** — [2604.20779](https://arxiv.org/abs/2604.20779) | [GitHub](https://github.com/SALT-NLP/SWE-chat)
  > SWE-chat 是首个大规模真实编程 Agent 交互数据集，收集自开源开发者的真实会话，目前包含 6000 个会话、6.3 万+用户 prompt 和 35.5 万+ Agent 工具调用，并持续增长。通过分析发现编程模式呈双峰分布：41% 会话中 Agent 几乎编写全部代码（"vibe coding"），23% 中人类全部手写。仅 44% 的 Agent 生成代码被用户采纳，且 Agent 代码引入安全漏洞的比例高于人类。用户在 44% 的回合中对 Agent 输出进行纠正、中断或否定。该数据集为理解真实开发工作流中的 AI Agent 行为提供了实证基础。

- **Streaming Structured Inference with Flash-SemiCRF** `[长文本]` — [2604.18780](https://arxiv.org/abs/2604.18780) | [GitHub](https://github.com/biobenkj/flash-semicrf)
  > 半马尔可夫条件随机场（semi-CRF）在序列分段标注任务中能进行精确的段级推理，但现有实现需要实例化随序列长度、最大段长和标签数增长的大型边势张量，在长序列（如基因组超过 10 万位置）上内存不可承受。Flash-SemiCRF 通过三项改进解决这一瓶颈：用前缀和查找替代边势存储以减少内存占用、流式前向-反向传播保持工作内存亚线性、零中心累积分数控制数值漂移。结合这些技术的融合 Triton 内核使得 semi-CRF 推理可扩展至此前无法处理的超长序列规模。


## 2026年4月24日

- **StyleID: A Perception-Aware Dataset and Metric for Stylization-Agnostic Facial Identity Recognition** `[微调]` — [2604.21689](https://arxiv.org/abs/2604.21689) | [GitHub](https://github.com/kwanyun/StyleID)
  > StyleID 提出了一套以人类感知为基础的风格化人脸身份识别评估框架，解决现有身份编码器在卡通、素描、绘画等艺术风格化场景下脆弱性问题。框架包含两个数据集：StyleBench-H 收集了人类在不同风格化强度下的"同异"验证判断；StyleBench-S 则通过受控双选实验获取心理测量辨识强度曲线作为监督信号。基于 StyleBench-S，对现有语义编码器进行微调，使其相似度排序与人类感知对齐。实验表明，校准后的模型与人类判断的相关性显著提升，并在域外的艺术家手绘肖像上展现出更强鲁棒性。所有数据集、代码和预训练模型均已公开。

- **Co-Evolving LLM Decision and Skill Bank Agents for Long-Horizon Tasks** `[RL]` `[微调]` — [2604.20987](https://arxiv.org/abs/2604.20987) | [GitHub](https://github.com/wuxiyang1996/cos-play)
  > COSPLAY 是一个协同进化框架，用于解决大语言模型在长期交互游戏环境中缺乏结构化技能发现与复用能力的问题。框架包含两个智能体：决策智能体从可学习技能库中检索技能来指导动作选择；技能库智能体则从无标签的历史轨迹中持续提取、精炼和更新可复用技能。两者协同进化：决策智能体学习更好的技能检索与动作生成，技能库智能体不断优化技能表示。基于 8B 参数模型的 COSPLAY 在六个游戏环境中，单人游戏基准上相比四个前沿 LLM 基线实现了超过 25.1% 的平均奖励提升，在多人社交推理游戏中也具有竞争力。系统采用 GRPO 训练五个功能专用 LoRA 适配器。

- **EditCrafter: Tuning-free High-Resolution Image Editing via Pretrained Diffusion Model** `[扩散模型]` `[无需训练]` — [2604.10268](https://arxiv.org/abs/2604.10268) | [GitHub](https://github.com/EditCrafter/EditCrafter)
  > EditCrafter 是一种无需微调即可对高分辨率图像进行文本引导编辑的方法，支持最高 4K（4096×4096）分辨率，基于 SD 1.5/2.1/SDXL 等预训练文生图扩散模型。核心思路是利用分块 DDIM 反演来保持图像原始身份，同时通过噪声阻尼流形约束分类器引导（NDCFG++）实现高质量文本引导编辑。方法突破了现有扩散模型编辑方法在超高分辨率下的局限：分块策略避免了分辨率外推问题，而改进的引导机制则确保编辑一致性。无需针对特定图像进行优化或额外训练，直接利用大规模预训练模型的生成先验。

- **UniGenDet: A Unified Generative-Discriminative Framework for Co-Evolutionary Image Generation and Generated Image Detection** `[微调]` `[扩散模型]` — [2604.21904](https://arxiv.org/abs/2604.21904) | [GitHub](https://github.com/Zhangyr2022/UniGenDet)
  > UniGenDet 提出了一个统一的生成-判别协同进化框架，打破图像生成与AI生成图像检测长期独立发展的局面。框架核心在于让两类任务显式交换有效信号：多模态自注意力机制将生成与真实性理解在共享架构中桥接；生成-检测统一微调（GDUF）为检测器注入生成先验，提升泛化能力与可解释性；检测器信息引导的生成对齐（DIGA）将真实性约束反馈回合成过程，改善生成质量。该框架将传统"生成器与检测器对抗"转变为闭环协作，基于 BAGEL 预训练组件构建完整的训练与评估流水线。

- **Temporally Extended Mixture-of-Experts Models** `[RL]` — [2604.20156](https://arxiv.org/abs/2604.20156) | [GitHub](https://github.com/princeton-polaris-lab/rl_moe)
  > 稀疏混合专家（MoE）模型目前在几乎每个 token 处都进行专家切换，当模型规模超出 GPU 显存时，频繁的专家换入换出使卸载和预取优化失效。本文提出利用强化学习中的期权（Options）框架来解决此问题，构建时间延展的 MoE 层：基于期权-评论家框架并引入deliberation代价，在每个 MoE 层添加轻量级控制器，学习何时切换专家集合及选择哪组专家加载。控制器基于 LLM 隐层状态通过 DeepSets 进行专家选择，以自蒸馏奖励（冻结教师与增强学生间的逐 token 反向 KL）训练。实验表明专家切换率从超 50% 降至不足 5%，同时保留约 90% 的基础模型准确率。

- **Explainable Disentangled Representation Learning for Generalizable Authorship Attribution in the Era of Generative AI** `[微调]` — [2604.21300](https://arxiv.org/abs/2604.21300) | [GitHub](https://github.com/hieum98/avae)
  > EAVAE（可解释作者风格变分自编码器）针对作者归属与AI生成文本检测中内容-风格纠缠问题，提出通过对抗判别器与互信息正则化显式解耦作者写作风格与语义内容。框架包含风格编码器（双向 Qwen）、内容编码器（GTE-Qwen 密集检索模型）和生成器（因果语言模型），分别提取风格潜变量与内容潜变量，再拼接后重构文本。训练中引入风格/内容判别器保证两个潜空间相互独立，并使用循环 KL 退火稳定训练。在多个作者验证数据集（HRS、MUD、PAN20/21）上展示了强泛化能力。

- **Encoder-Free Human Motion Understanding via Structured Motion Descriptions** `[微调]` — [2604.21668](https://arxiv.org/abs/2604.21668) | [GitHub](https://github.com/yaozhang182/motion-smd)
  > 本文提出结构化运动描述（SMD）方法，无需专用运动编码器，直接将人体运动序列转换为结构化自然语言文本供 LLM 处理。SMD 基于规则确定性地从关节位置序列计算 26 个生物力学角度，经时序分割与全局轨迹提取后生成约 1K-4K token 的结构化文本描述。任意 LLM 仅需轻量 LoRA 微调即可完成运动问答与字幕生成任务，无需跨模态对齐模块。在 BABEL-QA（66.7% 准确率）、HuMMan-QA（90.1% 准确率）和 HumanML3D（R@1=0.584）上取得领先结果，且该文本表示方法对 Qwen2.5、Qwen3、Gemma3、LLaMA-3.1、GLM-4 等多种骨干模型均有效。

## 2026年4月18日

- **How to Fine-Tune a Reasoning Model? A Teacher-Student Cooperation Framework to Synthesize Student-Consistent SFT Data** `[微调]` — [2604.14164](https://arxiv.org/abs/2604.14164) | [GitHub](https://github.com/CoopReason/TESSY)
  > 本文提出 TESSY（Teacher-Student Cooperative Data Synthesis），一种用于推理模型微调的教师-学生协同数据合成框架。传统做法是直接用强教师模型生成数据进行 SFT，但对 Qwen3-8B 等新型推理模型会导致严重的灾难性遗忘。TESSY 的核心创新在于将生成过程解耦：教师模型负责生成"能力 token"（推理逻辑），学生模型负责生成"风格 token"（如思考前缀词），从而合成既具备教师推理能力又与学生分布一致的训练数据。实验表明，相比直接用 GPT-OSS-120B 生成数据导致的性能下降，TESSY 在 LiveCodeBench-Pro 上提升 11.25%，在 OJBench 上提升 6.68%，有效解决了跨模型 SFT 中的分布漂移问题。

- **RAD-2: Scaling Reinforcement Learning in a Generator-Discriminator Framework** `[RL]` `[扩散模型]` — [2604.15308](https://arxiv.org/abs/2604.15308) | [GitHub](https://github.com/hustvl/RAD)
  > 本文提出 RAD-2，一种用于自动驾驶闭环规划的生成器-判别器统一框架。扩散模型作为生成器产生多样化轨迹候选，RL 优化的判别器按长期驾驶质量对候选排序，解耦设计避免了对高维轨迹空间直接施加稀疏奖励。本文还引入时序一致的群体相对策略优化（TC-GRPO），利用时序连贯性缓解信用分配问题；以及在线策略生成器优化，将闭环反馈转化为纵向优化信号。同时提出 BEV-Warp 高吞吐仿真环境，在鸟瞰图特征空间直接进行闭环评估。相比强扩散规划基线，RAD-2 碰撞率降低 56%，真实部署中驾驶安全性和平顺性显著提升。

- **TRACER: Trace-Based Adaptive Cost-Efficient Routing for LLM Classification** `[API]` — [2604.14531](https://arxiv.org/abs/2604.14531) | [GitHub](https://github.com/adrida/tracer)
  > 本文提出 TRACER，一个开源系统，利用 LLM 分类端点的生产日志作为免费训练集，训练轻量级 ML 代理模型（逻辑回归、梯度提升树等）来承接大部分分类流量。系统通过"奇偶门"控制部署：只有当代理模型与教师 LLM 的一致性超过用户指定阈值 α 时才激活代理。每次被延迟到 LLM 的输入都产生新训练数据，覆盖率随时间自动增长。实验表明，在 77 类意图分类任务中，TRACER 实现 83-100% 的代理覆盖率；在 150 类任务中代理完全替代教师模型，每日 1 万次查询可节省约 $6670/年。

- **Reinforcement Learning via Value Gradient Flow** `[RL]` — [2604.14265](https://arxiv.org/abs/2604.14265) | [GitHub](https://github.com/ryanxhr/vgf)
  > 本文提出价值梯度流（VGF），一种用于行为正则化强化学习的可扩展新范式。VGF 将行为正则化 RL 形式化为最优传输问题，将参考分布映射到价值诱导的最优策略分布，通过离散梯度流求解，价值梯度引导从参考分布初始化的粒子。与重参数化策略梯度（难以扩展到大型生成模型）和拒绝采样（过于保守）相比，VGF 无需显式策略参数化，支持通过调整传输预算实现自适应测试时扩展。在离线 RL 基准（D4RL、OGBench）和 LLM RL 任务上均达到最优水平，对 LLM 微调中的 KL 正则化问题有重要意义。

- **MM-WebAgent: A Hierarchical Multimodal Web Agent for Webpage Generation** `[VLM]` `[API]` — [2604.15309](https://arxiv.org/abs/2604.15309) | [GitHub](https://github.com/microsoft/MM-WebAgent)
  > 本文提出 MM-WebAgent，一种用于多模态网页生成的层级式智能体框架，将网页创作转化为自动化设计流程，协调 AIGC 工具生成图像、视频、图表和布局。框架分三层优化：全局布局规划（页面级连贯性）、局部多模态内容生成（上下文约束下的资产质量）和跨元素一致性精炼（层级多轮反思）。相比传统代码生成方式，MM-WebAgent 生成的网页在多模态集成、风格一致性和视觉和谐度上显著更优。同时引入 MM-WebGEN-Bench，包含 11 类场景、11 种视觉风格、多种多模态元素组合的 120 个设计提示，以及多层次评估协议。

- **Towards Autonomous Mechanistic Reasoning in Virtual Cells** `[API]` — [2604.11661](https://arxiv.org/abs/2604.11661) | [GitHub](https://github.com/valence-labs/VCR-Agent)
  > 本文针对 LLM 在生物学等开放性科学领域缺乏事实依据和可操作解释的问题，提出了一种用于虚拟细胞的结构化解释形式主义，将生物推理表示为机制动作图，支持系统化验证和证伪。在此基础上提出 VCR-Agent，一个多智能体框架，集成基于生物知识的检索与验证器过滤方法，自主生成和验证机制推理。利用该框架发布了 VC-TRACES 数据集，包含从 Tahoe-100M 图谱衍生的经验证机制解释。实验表明，用这些解释训练可提升下游基因表达预测的事实精度，为虚拟细胞研究提供可靠的机制推理能力。


## 2026年4月27日

- **LLM Safety From Within: Detecting Harmful Content with Internal Representations** — [2604.18519](https://arxiv.org/abs/2604.18519) | [GitHub](https://github.com/CSSLab/SIREN)
  > 现有安全检测模型仅依赖LLM末层表征，忽略了内部各层丰富的安全相关信息。本文提出SIREN，一种轻量级安全检测模型，通过线性探测识别安全神经元，并以自适应层加权策略整合多层级特征，在不修改底层LLM的前提下构建有害内容检测器。实验表明，SIREN在多个基准上显著优于现有开源安全模型，训练参数量仅为后者的1/250，同时具备更强的泛化能力与推理效率。

- **Contexts are Never Long Enough: Structured Reasoning for Scalable Question Answering over Long Document Sets** `[长文本]` — [2604.22294](https://arxiv.org/abs/2604.22294) | [GitHub](https://github.com/stanford-oval/sliders)
  > 面向长文档集合的问答任务，固定上下文窗口难以应对海量文档。本文提出SLIDERS框架，通过结构化推理将关键信息提取到关系数据库中，以SQL查询替代文本拼接实现可扩展推理，并引入数据调和阶段修复不一致记录。在现有长文本基准及新构建的390万/3600万token基准上，SLIDERS平均超越GPT-4.1达6.6分，在超长文档场景下较次优基线提升约19至32分。

- **Sessa: Selective State Space Attention** `[长文本]` — [2604.18580](https://arxiv.org/abs/2604.18580) | [GitHub](https://github.com/LibratioAI/sessa)
  > 长上下文建模中，Transformer注意力易稀释单token影响，状态空间模型则可能丢失长程敏感性。本文提出Sessa，将注意力机制置于循环反馈路径中，构建多条注意力通路使历史token影响未来状态。理论证明Sessa可实现幂律记忆衰减且支持灵活选择性检索。在匹配实验条件下，Sessa在长文本基准上取得最优性能，同时在短文本语言建模中保持与Transformer及Mamba基线的竞争力。

- **Memanto: Typed Semantic Memory with Information-Theoretic Retrieval for Long-Horizon Agents** `[MeM]` — [2604.22085](https://arxiv.org/abs/2604.22085) | [GitHub](https://github.com/moorcheh-ai/memanto)
  > 当前Agent记忆系统依赖复杂知识图谱架构，带来高昂计算开销。本文提出Memanto通用记忆层，集成十三类预定义语义记忆模式、自动冲突消解与时序版本管理，依托信息论搜索引擎实现确定性亚90毫秒检索且无索引延迟。在LongMemEval和LoCoMo基准上，Memanto分别以89.8%和87.1%的准确率超越所有混合图谱与向量系统，仅需单次检索查询，显著降低运营复杂度。

- **AgriIR: A Scalable Framework for Domain-Specific Knowledge Retrieval** — [2604.16353](https://arxiv.org/abs/2604.16353) | [GitHub](https://github.com/Shuvam-Banerji-Seal/AgriIR)
  > 领域特定检索增强生成需要兼顾准确性与计算成本。本文提出AgriIR可配置RAG框架，将信息访问过程分解为查询精化、子查询规划、检索、综合与评估五个声明式模块化阶段，使从业者无需修改架构即可适配新领域。参考实现面向印度农业信息查询，集成10亿参数语言模型与自适应检索器，支持确定性引用与可审计部署。实验表明，精心设计的数据管道可在有限资源下实现高可信的领域准确检索。

- **DiagramBank: A Large-scale Dataset of Diagram Design Exemplars with Paper Metadata for Retrieval-Augmented Generation** — [2604.20857](https://arxiv.org/abs/2604.20857) | [GitHub](https://github.com/csml-rpi/DiagramBank)
  > 高质量科学示意图生成是端到端论文自动撰写的关键瓶颈。本文提出DiagramBank大规模数据集，包含从顶级学术出版物中策展的89,422张示意图，通过自动化流水线提取图表与文中引用关系，并以CLIP过滤器区分示意图与普通数据图。每个样本配有摘要、标题及引用上下文等多粒度信息。研究者提供了即用的检索增强生成代码库，支持基于范例的科学插图条件合成。


## 2026年4月28日

- **Tuna-2: Pixel Embeddings Beat Vision Encoders for Multimodal Understanding and Generation** `[VLM]` — [2604.24763](https://arxiv.org/abs/2604.24763) | [GitHub](https://github.com/facebookresearch/tuna-2)
  > Tuna-2 是一种原生统一多模态模型，直接基于像素嵌入执行视觉理解与生成，彻底摒弃了 VAE 或表示编码器等模块化视觉编码器设计。实验表明 Tuna-2 在多模态基准上达到 SOTA，证明统一像素空间建模可与潜在空间方法竞争。此外，无编码器设计在大规模上实现了更强的多模态理解，尤其在细粒度视觉感知任务上表现突出，说明预训练视觉编码器对多模态建模并非必要。

- **Sapiens2** `[VLM]` — [2604.21681](https://arxiv.org/abs/2604.21681) | [GitHub](https://github.com/facebookresearch/sapiens2)
  > Sapiens2 是一系列高分辨率 transformer 模型，专注于以人为中心的视觉任务，模型规模从 0.4B 到 5B 参数，支持原生 1K 分辨率及分层 4K 变体。相比前代，Sapiens2 在预训练和后训练阶段均有显著改进：通过自监督预训练同时捕捉低级细节和高级语义，并引入多任务适配器实现统一输出空间。在人体姿态估计、深度估计、表面法线预测等任务上均取得 SOTA 性能。

- **How Much Is One Recurrence Worth? Iso-Depth Scaling Laws for Looped Language Models** — [2604.21106](https://arxiv.org/abs/2604.21106) | [GitHub](https://github.com/kschwethelm/looped-lm-scaling)
  > 本文量化了循环 transformer 中一次递归等价于多少独立参数。通过在循环次数 1/2/4/8 上进行等深度预训练扫描，拟合了联合扩展定律，测得递归等价指数约为 0.46。结果表明循环块在计算效率和内存占用上优于独立层，且在相同总计算量下，循环模型的下游迁移性能优于参数等效的深度模型，为循环语言模型的设计提供了理论依据和实证指导。

- **SketchVLM: Vision language models can annotate images to explain thoughts and guide users** `[VLM]` `[无需训练]` — [2604.22875](https://arxiv.org/abs/2604.22875) | [GitHub](https://github.com/Brandon-Collins7/sketchvlm)
  > SketchVLM 是一个无需训练、模型无关的框架，使视觉语言模型能够在输入图像上生成非破坏性、可编辑的 SVG 覆盖层，以视觉化方式解释其答案。在涵盖视觉推理、导航和定位的七个基准上，SketchVLM 显著提升了答案的可验证性和用户信任度，同时保持了原始模型的准确率。该框架兼容 Gemini-3-Pro、GPT-5 等多种商业和开源 VLM。

- **For-Value: Efficient Forward-Only Data Valuation for finetuning LLMs and VLMs** `[微调]` — [2508.10180](https://arxiv.org/abs/2508.10180) | [GitHub](https://github.com/vengdeng/For-Value-Efficient-Forward-Only-Data-Valuation-for-finetuning)
  > For-Value 是一种前向传播 only 的数据估值框架，专为十亿参数规模的 LLM 和 VLM 设计，避免了传统基于梯度的方法在计算和批处理上的瓶颈。通过利用模型内部注意力机制捕捉样本间依赖，For-Value 实现了高效的批处理可扩展估值。在多个微调任务上的实验表明，For-Value 在数据选择质量上匹敌甚至超越基于梯度的 Shapley 值方法，同时将计算开销降低数个数量级。

- **Stabilizing Efficient Reasoning with Step-Level Advantage Selection** `[RL]` — [2604.24003](https://arxiv.org/abs/2604.24003) | [GitHub](https://github.com/HanNight/SAS)
  > 本文提出 Step-Level Advantage Selection（SAS），一种通过后训练稳定高效推理的方法。研究发现短上下文后训练本身即可使模型在推理时生成长思维链，而 SAS 在此基础上引入步骤级优势选择机制，自动过滤低质量推理步骤并保留高价值路径。在数学推理基准上，SAS 在保持与完整推理相近准确率的同时，将推理长度缩短 40% 以上，且训练稳定性显著优于基于长度奖励的基线方法。

- **Towards Understanding the Robustness of Sparse Autoencoders** `[无需训练]` — [2604.18756](https://arxiv.org/abs/2604.18756) | [GitHub](https://github.com/AikyamLab/sparse-jailbreak)
  > 本文研究了稀疏自编码器对优化型越狱攻击的防御能力。通过在推理时将预训练 SAE 集成到 transformer 残差流中（不修改模型权重），在 Gemma、LLaMA、Mistral、Qwen 四个模型家族上评估发现，SAE 增强模型可将越狱成功率降低最高 5 倍，同时减少跨模型攻击迁移性。参数消融揭示了 L0 稀疏度与攻击成功率之间的单调剂量响应关系，以及中间层在鲁棒性与干净性能之间的最佳平衡。

- **Taming Actor-Observer Asymmetry in Agents via Dialectical Alignment** `[API]` — [2604.19548](https://arxiv.org/abs/2604.19548) | [GitHub](https://github.com/unikcc/ReTAS)
  > 本文发现多智能体角色扮演系统中存在一种类人认知偏差——行动者-观察者不对称（AOA）：行动者 agent 倾向于将成功归因于自身能力而失败归因于环境，观察者则相反。为此提出辩证对齐框架，通过引入结构化自我反思和跨 agent 辩论机制来校正 AOA。在多个复杂任务上的实验表明，该框架显著提升了多智能体协作的可靠性和决策质量，同时保持了角色专业化的优势。

- **Rewarding the Scientific Process: Process-Level Reward Modeling for Agentic Data Analysis** `[RL]` `[API]` — [2604.24198](https://arxiv.org/abs/2604.24198) | [GitHub](https://github.com/zjunlp/DataMind)
  > 本文针对数据分析 agent 中的过程级奖励建模进行了系统研究，发现通用领域 PRM 难以检测不触发异常的静默逻辑错误。为此提出 DataMind，一种专为数据分析设计的过程级奖励模型，通过将分析过程分解为可验证的原子步骤并引入领域特定的正确性检查，实现了对数据分析 agent 的细粒度监督。在多个真实数据集上的实验表明，DataMind 将 agent 的数据分析准确率提升了 15% 以上。

- **ProEval: Proactive Failure Discovery and Efficient Performance Estimation for Generative AI Evaluation** — [2604.23099](https://arxiv.org/abs/2604.23099) | [GitHub](https://github.com/google-deepmind/proeval)
  > ProEval 是一种主动评估框架，利用迁移学习和高斯过程作为性能分数函数的代理模型，以高效估计生成式 AI 模型的性能并主动发现失败案例。通过在小规模参考模型上预训练 GP 并在目标模型上快速适配，ProEval 将评估所需的模型调用和人工标注量减少 80% 以上，同时保持与全量评估相近的准确率和召回率。在文本生成、代码生成和多模态任务上的实验验证了该框架的通用性和效率优势。

- **Discovering Agentic Safety Specifications from 1-Bit Danger Signals** `[API]` — [2604.23210](https://arxiv.org/abs/2604.23210) | [GitHub](https://github.com/vicgalle/experiential-prompt-optimization-safe)
  > EPO-Safe 是一种从稀疏二元危险信号中迭代发现安全规范的框架。LLM agent 生成行动计划，接收 1-bit 危险警告，并通过反思演化自然语言行为规范。与依赖丰富文本反馈的标准反射方法不同，EPO-Safe 证明了仅通过稀疏信号即可学习复杂的安全约束。在多个交互式环境中的实验表明，EPO-Safe 将 agent 的安全违规率降低了 60% 以上，且生成的规范具有良好的可解释性和迁移性。


## 2026年4月29日

- **Recursive Multi-Agent Systems** — [2604.25917](https://arxiv.org/abs/2604.25917) | [GitHub](https://github.com/RecursiveMAS/RecursiveMAS)
  > 提出 RecursiveMAS，将递归缩放原理从单模型扩展到多智能体系统。通过轻量级 RecursiveLink 模块连接异构智能体形成协作循环，实现分布内潜在思维生成和跨智能体状态转移。设计内外循环学习算法进行整体系统协同优化。在数学、科学、医学、搜索和代码生成等9个基准上，平均精度提升8.3%，端到端推理加速1.2-2.4倍，token使用量减少34.6%-75.6%。

- **Programming with Data: Test-Driven Data Engineering for Self-Improving LLMs from Raw Corpora** — [2604.24819](https://arxiv.org/abs/2604.24819) | [GitHub](https://github.com/OpenRaiser/ProDa)
  > 提出 Programming with Data 框架，将数据工程生命周期映射到软件开发生命周期：训练数据视为源代码、模型训练视为编译、benchmark视为单元测试、失败驱动的数据修复视为调试。模型失败可分解为概念级缺口和推理链断裂，追溯至数据缺陷并通过定向补丁修复。在自然科学、工程、生物医学和社会科学等16个学科实例化，证明训练数据与模型行为之间的关系是结构可追溯和可系统修复的。

- **Meta-CoT: Enhancing Granularity and Generalization in Image Editing** `[VLM]` — [2604.24625](https://arxiv.org/abs/2604.24625) | [GitHub](https://github.com/shiyi-zh0408/Meta-CoT)
  > 提出 Meta-CoT 范式，通过两级分解增强图像编辑的理解粒度和泛化能力。第一级将编辑意图分解为（任务、目标、所需理解能力）三元组，生成任务特定的思维链并遍历所有目标；第二级将编辑任务进一步拆解为五种元任务。引入 CoT-Editing 一致性奖励，使模型编辑行为与推理过程对齐。在21个编辑任务上总体提升15.8%，仅用少量元任务训练即可有效泛化到未见编辑任务。

- **Refinement via Regeneration: Enlarging Modification Space Boosts Image Refinement in Unified Multimodal Models** `[VLM]` `[扩散模型]` — [2604.25636](https://arxiv.org/abs/2604.25636) | [GitHub](https://github.com/LeapLabTHU/RvR)
  > 提出 RvR 框架，将统一多模态模型中的图像细化工重新定义条件图像再生而非编辑。不依赖编辑指令和严格内容保留，基于目标提示与初始图像语义token进行条件再生，实现更完整的语义对齐和更大修改空间。实验表明 RvR 显著提升图像细化质量，Geneval从0.78提升至0.91，DPGBench从84.02提升至87.21，UniGenBench++从61.53提升至77.41。

- **MAIC-UI: Making Interactive Courseware with Generative UI** — [2604.25806](https://arxiv.org/abs/2604.25806) | [GitHub](https://github.com/THU-MAIC/MAIC-UI)
  > 提出 MAIC-UI 零代码创作系统，使教育工作者能从教科书、PPT和PDF快速创建和编辑交互式课件。采用结构化知识分析与多模态理解确保教学严谨性，两阶段生成-验证-优化流水线分离内容对齐与视觉细化，Click-to-Locate编辑配合统一Diff增量生成实现低于10秒的迭代周期。40人受控实验显示编辑迭代次数减少（4.9 vs 7.0），三个月课堂部署中实验班STEM成绩提升9.21分。

- **BARRED: Synthetic Training of Custom Policy Guardrails via Asymmetric Debate** `[微调]` — [2604.25203](https://arxiv.org/abs/2604.25203) | [GitHub](https://github.com/plurai-ai/BARRED)
  > 提出 BARRED 框架，仅使用任务描述和少量无标签示例即可生成忠实且多样的合成训练数据。通过将领域空间分解为维度确保全面覆盖，并采用多智能体辩论验证标签正确性，获得高质量训练语料。在多种自定义策略上的实验表明，基于合成数据微调的小语言模型持续超越最先进的专有LLM（包括推理模型）和专用护栏模型。消融研究证实维度分解和辩论验证对确保微调的多样性和标签保真度至关重要。

- **GoClick: Lightweight Element Grounding Model for Autonomous GUI Interaction** `[VLM]` — [2604.23941](https://arxiv.org/abs/2604.23941) | [GitHub](https://github.com/ZJULiHongxin/GoClick)
  > 提出 GoClick，仅230M参数的轻量级GUI元素定位视觉语言模型，在资源受限设备上实现低延迟的GUI智能体交互。选用编码器-解码器架构，在小参数量级下优于解码器替代方案。设计渐进式数据精炼流程，通过任务类型过滤和数据比例调整，从1080万原始数据集中提取380万样本高质量核心集。在多个GUI元素定位基准上表现优异，集成到端云协作框架后可帮助云端任务规划器实现更精确的元素定位。

- **V-GRPO: Online Reinforcement Learning for Denoising Generative Models Is Easier than You Think** `[RL]` `[扩散模型]` — [2604.23380](https://arxiv.org/abs/2604.23380) | [GitHub](https://github.com/tang-bd/v-grpo)
  > 提出 V-GRPO，将基于ELBO的似然代理与GRPO算法相结合，用于去噪生成模型的在线强化学习对齐。通过降低代理方差和控制梯度步长，使ELBO方法兼具稳定性和效率。该方法易于实现，与预训练目标对齐，避免了基于MDP方法的局限性。在文本到图像合成上达到最优性能，相比MixGRPO加速2倍，相比DiffusionNFT加速3倍。

- **Seeing Isn't Believing: Uncovering Blind Spots in Evaluator Vision-Language Models** — [2604.21523](https://arxiv.org/abs/2604.21523) | [GitHub](https://github.com/AI4Bharat/focus)
  > 系统评估 Evaluator VLMs 在图像到文本和文本到图像任务中的可靠性。引入针对物体幻觉、空间推理、事实基础和视觉保真度等关键错误维度的扰动，测试评估器能否可靠地检测质量退化。使用超过4000个扰动实例的综合基准评估4个主流VLM，发现当前评估器存在显著盲区：在某些情况下超过50%的扰动输出未被检测，对细粒度组合和空间错误尤其困难。结果表明成对比较更可靠，但失败率仍然存在。


## 2026年4月30日

- **GLM-5V-Turbo: Toward a Native Foundation Model for Multimodal Agents** `[VLM]` — [2604.26752](https://arxiv.org/abs/2604.26752) | [GitHub](https://github.com/zai-org/GLM-V)
  > GLM-5V-Turbo 是面向多模态智能体的原生基础模型，将多模态感知深度整合为推理、规划、工具使用与执行的核心组件，而非语言模型的附属接口。该模型在多模态编码、视觉工具使用和基于框架的智能体任务上表现优异，同时保持了有竞争力的文本编码能力。开发过程突出了多模态感知、分层优化和端到端可靠验证在构建多模态智能体中的核心作用，为实际部署提供了重要的工程洞察。


## 2026年5月1日

- **Heterogeneous Scientific Foundation Model Collaboration** `[API]` — [2604.27351](https://arxiv.org/abs/2604.27351) | [GitHub](https://github.com/Violet24K/Eywa)
  > 提出 Eywa 异构智能体框架，将语言模型-centric 系统扩展至科学领域基础模型。核心思想是为领域专用基础模型赋予基于语言模型的推理接口，使语言模型能够指导非语言数据模态上的推断。Eywa 可作为单智能体或多智能体系统的即插即用方案。实验覆盖物理、生命和社会科学领域，结果表明 Eywa 在结构化数据任务上提升性能，同时降低对纯语言推理的依赖。

- **Representation Fréchet Loss for Visual Generation** — [2604.28190](https://arxiv.org/abs/2604.28190) | [GitHub](https://github.com/Jiawei-Yang/FD-Loss)
  > 提出在表示空间中优化 Fréchet 距离的训练目标 FD-loss，将 FD 估计的总体规模与梯度计算的批量规模解耦。研究发现，对基础生成器进行 FD-loss 后训练可一致提升视觉质量；无需教师蒸馏或对抗训练即可将多步生成器转化为强单步生成器。提出多表示度量 FDr^k 解决 FID 误排序问题，在 ImageNet 256x256 上单步生成器达到 0.72 FID。

- **Length Value Model: Scalable Value Pretraining for Token-Level Length Modeling** `[无需训练]` — [2604.27039](https://arxiv.org/abs/2604.27039) | [GitHub](https://github.com/eric-ai-lab/Length-Value-Model)
  > 提出 Length Value Model（LenVM），token 级长度建模框架，将长度建模形式化为价值估计，为每个生成 token 分配负奖励，预测折扣回报作为剩余长度的代理。监督无需标注且可扩展。实验表明 LenVM 在推理时提供高效信号：LIFEBench 上将 7B 模型长度分数从 30.9 提升至 64.8；GSM8K 200 token 下保持 63% 准确率，能预测总长度。

- **Nemotron 3 Nano Omni: Efficient and Open Multimodal Intelligence** `[VLM]` — [2604.24954](https://arxiv.org/abs/2604.24954) | [GitHub](https://github.com/NVIDIA-NeMo/Megatron-Bridge)
  > 介绍 Nemotron 3 Nano Omni，Nemotron 系列首款原生支持音频的多模态模型（同时支持文本、图像和视频）。基于 Nemotron 3 Nano 30B-A3B 骨干网络，通过架构和训练数据改进，在所有模态上超越前代。在文档理解、长音视频理解和智能体计算机使用方面取得领先结果。采用创新的多模态 token 削减技术，推理延迟和吞吐量显著优于同尺寸模型，已发布多精度检查点与代码。

- **The Last Human-Written Paper: Agent-Native Research Artifacts** — [2604.24658](https://arxiv.org/abs/2604.24658) | [GitHub](https://github.com/Orchestra-Research/Agent-Native-Research-Artifact)
  > 提出 Agent-Native Research Artifact（ARA）协议，用机器可执行的研究包替代叙事式论文，包含科学逻辑、可执行代码、保留探索失败的探索图、以及将声明与原始输出关联的证据四层结构。配套实时研究管理器、ARA 编译器和原生评审系统。在 PaperBench 上将问答准确率从 72.4% 提升至 93.7%，复现成功率从 57.4% 提升至 64.4%。

- **Step-level Optimization for Efficient Computer-use Agents** `[API]` — [2604.27151](https://arxiv.org/abs/2604.27151) | [GitHub](https://github.com/yale-nlp/StepWise)
  > 提出事件驱动的计算机使用智能体步级级联框架 StepWise，针对长程 GUI 任务中计算资源分配低效问题。默认运行轻量级小策略，仅当监控器检测到高风险时才升级为强模型。结合「卡住监控器」（检测进度退化并触发恢复）和「里程碑监控器」（识别语义检查点以捕捉漂移）两种信号。该设计将始终开启的前沿模型推理转化为自适应按需计算分配，可直接叠加到现有智能体上。

- **Compliance versus Sensibility: On the Reasoning Controllability in Large Language Models** `[无需训练]` — [2604.27251](https://arxiv.org/abs/2604.27251) | [GitHub](https://github.com/Xingwei-Tan/compliance_sensibility)
  > 首次系统研究大语言模型推理可控性，通过推理冲突考察归纳、演绎和溯因等基本推理模式能否与任务实例解耦。发现 LLM 始终优先选择合理性而非遵循指令，但冲突模式下仍保持较高性能，表明对参数化记忆的依赖随规模增大。证明推理冲突可通过置信度内部检测，且推理类型从中层到后期层线性编码。基于激活级干预使模型偏向遵循指令，指令跟随率最高提升 29%。

- **Instruction-Guided Poetry Generation in Arabic and Its Dialects** `[微调]` — [2604.27766](https://arxiv.org/abs/2604.27766) | [GitHub](https://github.com/mbzuai-nlp/instructpoet-ar)
  > 针对阿拉伯语诗歌创作，构建大规模基于指令的阿拉伯语诗歌数据集，涵盖现代标准阿拉伯语和多种方言，支持写诗、改诗、续诗及诗歌分析等任务，可按风格和韵律进行可控生成。实验表明，在该数据集上微调的 LLM 能够有效生成符合用户要求的诗歌，自动评估和母语者人工评价均验证生成质量。数据和代码已开源。

- **FlashRT: Towards Computationally and Memory Efficient Red-Teaming for Prompt Injection and Knowledge Corruption** `[无需训练]` — [2604.28157](https://arxiv.org/abs/2604.28157) | [GitHub](https://github.com/wang-yanting/FlashRT)
  > 提出 FlashRT 框架，首次针对长上下文 LLM 中的优化型提示注入和知识腐败攻击提升计算与内存效率。相比 nanoGCG 基线实现 2 至 7 倍加速，GPU 内存降低 2 至 4 倍。在 32K token 攻击中，GPU 内存从 264.1 GB 降至 65.7 GB。FlashRT 可应用于 TAP 和 AutoDAN 等黑盒优化方法，为评估长上下文 LLM 安全提供高效红队测试工具。


## 2026年5月4日

- **Web2BigTable: A Bi-Level Multi-Agent LLM System for Internet-Scale Information Search and Extraction** `[API]` — [2604.27221](https://arxiv.org/abs/2604.27221) | [GitHub](https://github.com/web2bigtable/web2bigtable)
  > 该论文提出Web2BigTable，一个双层多智能体LLM系统，用于互联网规模的信息搜索和提取。系统通过多智能体协作处理深度推理和结构化聚合两类需求，支持从网页到表格的自动信息抽取。实验表明该系统在大规模信息提取任务上具有良好的扩展性和准确性。

- **Let ViT Speak: Generative Language-Image Pre-training** `[VLM]` — [2605.00809](https://arxiv.org/abs/2605.00809) | [GitHub](https://github.com/YanFangCS/GenLIP)
  > 该论文提出GenLIP，一种面向多模态大语言模型的极简生成式预训练框架。通过让ViT直接用标准语言建模目标从视觉token预测语言token，无需对比学习批构建或额外文本解码器。实验表明该方法在视觉语言任务上取得了更好的对齐效果，为MLLM的视觉编码器训练提供了新思路。

- **From Skill Text to Skill Structure: The Scheduling-Structural-Logical Representation for Agent Skills** `[API]` — [2604.24026](https://arxiv.org/abs/2604.24026) | [GitHub](https://github.com/COOLPKU/SSL)
  > 该论文提出SSL表示法，将agent技能从文本描述转化为调度-结构-逻辑三层结构化表示。通过引入形式化的技能结构，解决了当前agent系统中技能表示依赖自然语言、难以管理和复用的问题。实验表明结构化技能表示能显著提升agent系统的技能调用准确率和任务完成效率。

- **MASCing: Configurable Mixture-of-Experts Behavior via Activation Steering Masks** `[无需训练]` — [2604.27818](https://arxiv.org/abs/2604.27818) | [GitHub](https://github.com/jonatelintelo/MASCing)
  > 该论文提出MASCing方法，通过轻量级激活引导mask实现对大语言模型MoE架构行为的可配置控制。无需完整微调或重训练，仅通过在推理时施加mask即可调整模型在不同安全场景下的行为。实验表明该方法能有效解决MoE稀疏激活带来的行为不可控问题，同时保持较低的计算开销。

- **Themis: Training Robust Multilingual Code Reward Models for Flexible Multi-Criteria Scoring** `[RL]` — [2605.00754](https://arxiv.org/abs/2605.00754) | [GitHub](https://github.com/iNeil77/Themis)
  > 该论文提出Themis，一个鲁棒的多语言代码奖励模型训练框架，支持灵活的多标准评分。不同于现有工作仅关注执行反馈和功能正确性，Themis扩展了奖励模型在代码生成中的评估维度。实验表明该模型在多语言代码任务上实现了更可靠的评分，为代码大模型的策略对齐和测试时扩展提供了有效支撑。


## 2026年5月5日

- **From Context to Skills: Can Language Models Learn from Context Skillfully?** `[API]` — [2604.27660](https://arxiv.org/abs/2604.27660) | [GitHub](https://github.com/S1s-Z/Ctx2Skill)
  > 提出 Ctx2Skill 自进化框架，使语言模型无需人工监督即可从复杂上下文中自主发现、精炼和选择特定技能。核心是一个多智能体自博弈循环：Challenger 生成探测任务，Reasoner 在演化技能集引导下求解，Judge 提供二元反馈。通过 Proposer 和 Generator 智能体分析失败案例并合成针对性技能更新，实现自动化技能发现。引入 Cross-time Replay 机制防止对抗性崩溃，确保技能鲁棒泛化。在 CL-bench 四个上下文学习基准上，该方法持续提升各类骨干模型的解题率。

- **Persistent Visual Memory: Sustaining Perception for Deep Generation in LVLMs** `[VLM]` — [2605.00814](https://arxiv.org/abs/2605.00814) | [GitHub](https://github.com/huaixuheqing/PVM)
  > 针对自回归大型视觉语言模型在深度生成中出现的视觉信号稀释问题，提出 Persistent Visual Memory（PVM）轻量级可学习模块。PVM 作为并行分支集成于 FFN 旁，建立与距离无关的检索路径，直接提供视觉嵌入以实现精确视觉感知，从结构上缓解深层生成中的信号抑制。在 Qwen3-VL 4B 和 8B 模型上的实验表明，PVM 以极小的参数开销带来显著性能提升，尤其在需要持久视觉感知的复杂推理任务中效果突出，并能抵抗长度诱导的信号衰减。

- **AcademiClaw: When Students Set Challenges for AI Agents** `[API]` — [2605.02661](https://arxiv.org/abs/2605.02661) | [GitHub](https://github.com/GAIR-NLP/AcademiClaw)
  > 构建 AcademiClaw 双语基准测试，包含 80 个来自大学生真实学术工作流的复杂长程任务，涵盖数学竞赛、语言学、GPU 强化学习和全栈系统调试等 25 个以上专业领域。每个任务在独立 Docker 沙箱中执行，采用六维互补技术组合评分，并经过五类别安全审计。对六个前沿模型的实验显示，最优模型通过率仅 55%，揭示了当前 AI Agent 在真实学术场景中的能力边界，为 OpenClaw 社区推动更通用、更强大的 Agent 发展提供了重要诊断信号。

- **ComboStoc: Combinatorial Stochasticity for Diffusion Generative Models** `[扩散模型]` — [2405.13729](https://arxiv.org/abs/2405.13729) | [GitHub](https://github.com/Xrvitd/ComboStoc)
  > 研究扩散生成模型中组合复杂性的影响，发现现有训练方案难以充分覆盖维度与属性组合所张成的空间，从而限制测试时性能。提出 ComboStoc 方法，通过构造充分利用组合结构的随机过程来加速训练。实验表明，该策略在图像和三维结构化形状等多种数据模态上均能显著加速网络训练。此外，ComboStoc 支持异步时间步的测试时生成方式，为不同维度和属性提供不同程度的控制。代码已开源。

- **T^2PO: Uncertainty-Guided Exploration Control for Stable Multi-Turn Agentic Reinforcement Learning** `[RL]` — [2605.02178](https://arxiv.org/abs/2605.02178) | [GitHub](https://github.com/WillDreamer/T2PO)
  > 针对多轮强化学习中普遍存在的训练不稳定性问题，提出 Token 和 Turn 级策略优化框架 T2PO。该方法认为不稳定性源于低效探索，即在多轮设置中策略持续生成低信息量的动作。在 Token 级别，T2PO 监控不确定性动态，当边际不确定性变化低于阈值时触发思考干预；在 Turn 级别，识别探索进展可忽略的交互并动态重采样以避免浪费 rollout。在 WebShop、ALFWorld 和 Search QA 等多样化环境中的评估表明，T2PO 在训练稳定性和性能方面均有显著提升，并改善了探索效率。

- **Linear-Time Global Visual Modeling without Explicit Attention** `[VLM]` — [2605.01711](https://arxiv.org/abs/2605.01711) | [GitHub](https://github.com/LeapLabTHU/WeightFormer)
  > 提出一种新视角：注意力可被数学重构为具有动态预测参数的多层感知机，其全局建模能力并非源于显式的 token 级聚合，而是动态生成参数作为全局上下文的压缩表示。基于这一洞见，探究能否完全通过动态参数化实现 Transformer 级别的序列全局建模，同时保持线性复杂度。设计多种动态参数预测策略并集成到标准网络层中。在视觉模型上的大量实证研究表明，动态参数化确实可以作为显式注意力的有效线性复杂度替代方案，为高效序列建模开辟新路径。

- **Hierarchical Abstract Tree for Cross-Document Retrieval-Augmented Generation** `[无需训练]` — [2605.00529](https://arxiv.org/abs/2605.00529) | [GitHub](https://github.com/Newiz430/Psi-RAG)
  > 针对现有树状 RAG 方法在跨文档多跳问答中的三大挑战——分布适应性差、结构隔离和粗粒度抽象，提出 Ψ-RAG 框架。核心包含两个组件：一是通过迭代合并与 collapse 过程构建的层次抽象树索引，无需先验分布假设即可自适应数据分布；二是多粒度检索智能体，通过重组查询和智能体驱动的混合检索器与知识库交互。Ψ-RAG 支持从 token 级问答到文档级摘要的多样化任务，在跨文档多跳 QA 基准上平均 F1 超越 RAPTOR 25.9% 和 HippoRAG 2 达 7.4%。


## 2026年5月6日

- **ARIS: Autonomous Research via Adversarial Multi-Agent Collaboration** `[API]` — [2605.03042](https://arxiv.org/abs/2605.03042) | [GitHub](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep)
  > 提出ARIS开源自主研究框架，通过跨模型对抗协作协调机器学习研究流程。执行模型驱动研究进展，来自不同模型家族的审稿人批判中间产物并请求修订。框架包含执行层（65个以上可复用Markdown技能、MCP模型集成、持久研究wiki）、编排层（五种端到端工作流）和保证层（三阶段验证实验声明是否有证据支持，含五轮科学编辑、数学证明检查）。原型自改进循环记录研究轨迹并经审稿人批准后采纳改进。

- **OpenSeeker-v2: Pushing the Limits of Search Agents with Informative and High-Difficulty Trajectories** `[微调]` — [2605.04036](https://arxiv.org/abs/2605.04036) | [GitHub](https://github.com/PolarSeeker/OpenSeeker)
  > 证明简单SFT在高质量轨迹驱动下可训练前沿搜索智能体。通过扩展知识图谱、扩充工具集、低步数过滤三项改进，仅用10.6k数据训练的OpenSeeker-v2在四基准达SOTA：BrowseComp 46.0%、BrowseComp-ZH 58.1%、HLE 34.6%、xbench 78.0%，超越通义深度研究的CPT+SFT+RL流程。这是首个纯学术团队仅用SFT达该规模SOTA的搜索智能体。

- **Beyond SFT-to-RL: Pre-alignment via Black-Box On-Policy Distillation for Multimodal RL** `[RL]` `[VLM]` `[微调]` — [2604.28123](https://arxiv.org/abs/2604.28123) | [GitHub](https://github.com/XIAO4579/PRISM)
  > 针对多模态模型后训练中SFT引入的分布漂移，提出PRISM三阶段流水线，在SFT与RLVR间插入显式分布对齐。基于黑盒在线策略蒸馏，将分布对齐建模为策略与MoE判别器的响应级对抗博弈，配备感知和推理专家提供解耦修正信号。在Qwen3-VL上实验表明，PRISM在GRPO、DAPO、GSPO等多种RL算法和多模态基准上持续提升下游RLVR性能，4B和8B分别较基线提升平均精度4.4和6.0个点。

- **HeavySkill: Heavy Thinking as the Inner Skill in Agentic Harness** `[RL]` — [2605.02396](https://arxiv.org/abs/2605.02396) | [GitHub](https://github.com/wjn1996/HeavySkill)
  > 提出HeavySkill视角，将深度思考不仅视为编排框架的最小执行单元，更内化为驱动模型解决复杂任务的内部技能。该技能表现为「并行推理后总结」的两阶段流程，可嵌入任何agent框架。实验表明该内部技能持续优于传统Best-of-N策略，更强LLM甚至接近Pass@N。关键发现是深度思考的深度和宽度可作为可学习技能通过强化学习进一步扩展，为自进化LLM提供新路径。

- **Skills-Coach: A Self-Evolving Skill Optimizer via Training-Free GRPO** `[无需训练]` — [2604.27488](https://arxiv.org/abs/2604.27488) | [GitHub](https://github.com/T1aNS1R/Skills-Coach)
  > 提出Skills-Coach自动化框架，增强基于LLM的智能体技能自进化。包含四个核心模块：多样化任务生成、轻量优化技能提示与代码、对比执行评估原始与优化技能、可追溯评估严格按标准评估。支持虚拟和真实两种执行模式。在48种技能的Skill-X基准上实验表明，Skills-Coach在广泛类别上显著提升技能能力，推动更鲁棒自适应的LLM智能体发展。

- **Chain of Evidence: Pixel-Level Visual Attribution for Iterative Retrieval-Augmented Generation** `[VLM]` — [2605.01284](https://arxiv.org/abs/2605.01284) | [GitHub](https://github.com/PeiYangLiu/CoE)
  > 针对迭代检索增强生成中粗粒度归因和视觉语义丢失两大瓶颈，提出Chain of Evidence视觉归因框架。利用视觉语言模型直接对检索文档截图进行推理，消除格式特定解析，输出精确边界框以可视化完整推理链。在Wiki-CoE和SlideVQA两个基准上评估，微调后的Qwen3-VL-8B-Instruct在需要视觉布局理解的场景中显著优于文本基线，为像素级可解释iRAG提供了检索器无关的解决方案。


## 2026年5月7日

- **OpenSearch-VL: An Open Recipe for Frontier Multimodal Search Agents** `[RL]` `[VLM]` — [2605.05185](https://arxiv.org/abs/2605.05185) | [GitHub](https://github.com/shawn0728/OpenSearch-VL)
  > 提出 OpenSearch-VL，训练前沿多模态深度搜索 agent 的完全开源方案。通过 Wikipedia 路径采样、模糊实体重写和源锚点视觉定位构建高质量训练数据，设计统一文本搜索、图像搜索、OCR 等工具的多样化环境。提出 fatal-aware GRPO 算法处理级联工具失败，掩码失败后 token 并保留失败前推理。在七个基准上平均提升超过 10 分，达到与商业专有模型相当效果。

- **MiniCPM-o 4.5: Towards Real-Time Full-Duplex Omni-Modal Interaction** `[VLM]` — [2604.27393](https://arxiv.org/abs/2604.27393) | [GitHub](https://github.com/OpenBMB/MiniCPM-o)
  > 提出 MiniCPM-o 4.5，一个 9B 参数的实时全双工全模态交互模型。核心创新是 Omni-Flow 统一流式框架，将全模态输入输出沿共享时间轴对齐，实现同时感知与响应。模型支持基于连续场景理解的主动行为，可在不足 12GB RAM 的边缘设备上实时交互。视觉语言能力接近 Gemini 2.5 Flash，全模态理解超越 Qwen3-Omni-30B-A3B。

- **Rethinking Reasoning-Intensive Retrieval: Evaluating and Advancing Retrievers in Agentic Search Systems** `[微调]` — [2605.04018](https://arxiv.org/abs/2605.04018) | [GitHub](https://github.com/yale-nlp/Bright-Pro)
  > 提出 BRIGHT-Pro 专家标注基准和 RTriever-4B 检索模型。扩展查询多方面黄金证据，支持静态与 agentic 搜索双重评估。RTriever-Synth 合成语料通过方面分解生成互补正例与条件硬负例，基于 Qwen3-Embedding-4B 进行 LoRA 微调。实验表明方面感知与 agentic 评估揭示标准指标隐藏行为，RTriever-4B 显著提升检索效果。

- **Awaking Spatial Intelligence in Unified Multimodal Understanding and Generation** `[VLM]` — [2605.04128](https://arxiv.org/abs/2605.04128) | [GitHub](https://github.com/jd-opensource/JoyAI-Image)
  > 提出 JoyAI-Image，一个统一的多模态基础模型，支持视觉理解、文本到图像生成和指令引导图像编辑。将空间增强的多模态大语言模型与多模态扩散 Transformer 耦合，通过共享多模态接口实现感知与生成交互。训练方案结合统一指令微调、长文本渲染监督、空间 grounded 数据和编辑信号，增强几何感知推理和可控视觉合成。在理解、生成、长文本渲染和编辑基准上达到最先进或极具竞争力的性能。

- **ResRL: Boosting LLM Reasoning via Negative Sample Projection Residual Reinforcement Learning** `[RL]` — [2605.00380](https://arxiv.org/abs/2605.00380) | [GitHub](https://github.com/1229095296/ResRL)
  > 提出 ResRL，通过负样本投影残差强化学习提升 LLM 推理能力。针对 RLVR 中正向奖励过度激励导致的生成多样性受限问题，将正负响应的相似语义分布解耦，利用 SVD 低秩正子空间投影负样本隐层表示，以投影残差调制负梯度。在数学、代码、Agent 任务和函数调用等十二个基准上超越强基线，数学推理相比 NSR 在 Avg@16 提升 9.4%。

- **A Foundation Model for Zero-Shot Logical Rule Induction** — [2605.04916](https://arxiv.org/abs/2605.04916) | [GitHub](https://github.com/phuayj/neural-rule-inducer)
  > 提出 Neural Rule Inducer (NRI)，首个用于零样本逻辑规则归纳的预训练基础模型。不同于现有方法将参数绑定到特定谓词，NRI 使用类条件比率、熵和共现等域无关统计属性表示文字，实现跨变量身份和数量的零样本泛化。统计编码器和并行槽位解码器保持逻辑析取的置换不变性，乘积 T-范数松弛使规则执行可微。在规则恢复、噪声鲁棒性和真实基准迁移上表现优异。

- **MedSkillAudit: A Domain-Specific Audit Framework for Medical Research Agent Skills** — [2604.20441](https://arxiv.org/abs/2604.20441) | [GitHub](https://github.com/aipoch/medical-research-skills)
  > 提出 MedSkillAudit，面向医疗研究 agent skills 的域特定部署前审计框架。评估五个类别 75 个技能的质量评分和发布分级，通过 ICC 量化系统与专家一致性。平均共识质量分 72.4，57.3% 低于 Limited Release 阈值；系统专家一致性 ICC 为 0.449 超过人类评分者间 0.300。为医疗研究 agent skills 治理提供结构化审计基础。

- **Turning Drift into Constraint: Robust Reasoning Alignment in Non-Stationary Environments** `[VLM]` `[RL]` — [2510.04142](https://arxiv.org/abs/2510.04142) | [GitHub](https://github.com/XiaoyuYoung/APO)
  > 提出 Autonomous Preference Optimization (APO) 框架，解决非平稳环境中多源多模态大语言模型推理对齐的分布漂移问题。将模型间分歧视为动态负约束而非噪声，通过两阶段协议实现：监督引导将目标模型投影到源模型能力并集，约束感知优化通过多负例 Plackett-Luce 目标抑制漂移轨迹。在胸部 X 光解释任务上，7B 模型展现出卓越鲁棒性，平均准确率超越专有源模型。


## 2026年5月8日

- **Beyond Semantic Similarity: Rethinking Retrieval for Agentic Search via Direct Corpus Interaction** — [2605.05242](https://arxiv.org/abs/2605.05242) | [GitHub](https://github.com/DCI-Agent/DCI-Agent-Lite)
  > 针对agentic search中传统检索器因固定top-k接口丢失关键证据的瓶颈，本文提出直接语料交互（DCI）范式，让智能体通过grep、文件读取等终端工具直接搜索原始语料，无需嵌入模型或向量索引。实验表明，DCI在BRIGHT、BEIR等数据集上显著超越稀疏、稠密及重排序基线，在BrowseComp-Plus和多跳问答中取得优异表现，为agentic search开辟更灵活的接口设计空间。

- **Skill1: Unified Evolution of Skill-Augmented Agents via Reinforcement Learning** `[RL]` `[MeM]` — [2605.06130](https://arxiv.org/abs/2605.06130) | [GitHub](https://github.com/AlphaLab-USTC/Skill1)
  > 本文提出Skill1框架，通过单一策略协同演化技能选择、利用与蒸馏三项能力，以共享任务结果信号驱动学习。该策略生成查询检索技能库、重排序候选技能、基于选定技能执行任务，并从轨迹中蒸馏新技能。实验在ALFWorld和WebShop上表明，Skill1优于现有基于技能和强化学习的基线，消融实验验证了各信用信号对协同演化的必要性。

- **Continuous Latent Diffusion Language Model** `[扩散模型]` — [2605.06548](https://arxiv.org/abs/2605.06548) | [GitHub](https://github.com/ByteDance-Seed/Cola-DLM)
  > 本文提出Cola DLM，一种层次化潜在扩散语言模型，通过文本VAE学习稳定的文本到潜在映射，以块因果DiT在连续潜在空间建模全局语义先验，再通过条件解码生成文本。该设计将全局语义组织与局部文本实现分离，支持连续空间的语义压缩。在约2B参数规模及2000 EFLOPs缩放曲线上，Cola DLM展现出强大的生成质量和缩放行为。

- **RaguTeam at SemEval-2026 Task 8: Meno and Friends in a Judge-Orchestrated LLM Ensemble for Faithful Multi-Turn Response Generation** `[API]` `[微调]` — [2605.04523](https://arxiv.org/abs/2605.04523) | [GitHub](https://github.com/RaguTeam/ragu_mtrag_semeval)
  > 本文提出异构七模型集成系统，结合两种提示变体，通过GPT-4o-mini裁判为每实例选择最优候选，在SemEval-2026 MTRAGEval任务B中排名第一。实验表明模型家族、规模和提示策略的多样性至关重要，集成系统持续优于任何单一模型。同时推出7B领域自适应模型Meno-Lite-0.1，在成本与性能间取得良好平衡。

- **MARBLE: Multi-Aspect Reward Balance for Diffusion RL** `[RL]` `[扩散模型]` — [2605.06507](https://arxiv.org/abs/2605.06507) | [GitHub](https://github.com/aim-uofa/MARBLE)
  > 针对扩散模型RL微调中多维度奖励优化的难题，本文提出MARBLE梯度空间优化框架。该方法为每个奖励维护独立的优势估计器，计算各奖励策略梯度后通过二次规划和谐统一为单一更新方向，无需手动调参。在SD3.5 Medium上五维奖励同时提升，训练速度仅为基础训练的0.97倍，有效解决了加权求和导致的样本级失配问题。

- **Nonsense Helps: Prompt Space Perturbation Broadens Reasoning Exploration** `[RL]` — [2605.05566](https://arxiv.org/abs/2605.05566) | [GitHub](https://github.com/shrango/LoPE)
  > 本文提出LoPE框架，通过向提示前随机拼接Lorem Ipsum伪拉丁文本作为扰动，打破GRPO训练中零优势问题的探索瓶颈。实验证明，这种任务无关的提示空间扰动能显著改变模型输出分布，解锁正交推理路径。在1.7B、4B和7B模型上，LoPE均显著优于原始提示重采样基线，为LLM强化学习中的探索提供了有效新思路。

- **StraTA: Incentivizing Agentic Reinforcement Learning with Strategic Trajectory Abstraction** `[RL]` — [2605.06642](https://arxiv.org/abs/2605.06642) | [GitHub](https://github.com/xxyQwQ/StraTA)
  > 本文提出StraTA框架，将显式轨迹级策略引入agentic强化学习。该框架从初始任务状态采样紧凑策略，后续动作以该策略为条件，采用层次化GRPO式 rollout 设计联合训练策略生成与动作执行。在ALFWorld、WebShop和SciWorld上，StraTA分别达到93.1%、84.2%和63.5%的成功率，显著优于强基线和前沿闭源模型。

- **AI Co-Mathematician: Accelerating Mathematicians with Agentic AI** — [2605.06651](https://arxiv.org/abs/2605.06651) | [GitHub](https://github.com/algorithmicsuperintelligence/openevolve)
  > 本文提出AI Co-Mathematician工作平台，为数学家提供交互式AI agent支持，涵盖构思、文献检索、计算探索、定理证明和理论构建。该平台通过异步有状态工作空间管理不确定性、细化用户意图并追踪失败假设。在FrontierMath Tier 4上达到48%的新高分，展示了AI辅助数学发现的高度交互范式。

- **Can RL Teach Long-Horizon Reasoning to LLMs? Expressiveness Is Key** `[RL]` — [2605.06638](https://arxiv.org/abs/2605.06638) | [GitHub](https://github.com/wtl666wtl/ScaleLogic)
  > 本文提出ScaleLogic合成逻辑推理框架，独立控制推理深度和逻辑表达力两个难度维度。实验发现RL训练计算量T与推理深度D呈幂律关系，且缩放指数随逻辑表达力单调增长（从1.04到2.60）。在下游数学和推理基准上，更具表达力的训练设置带来最高+10.66分的性能提升和更高效的迁移，证明训练内容而非仅训练规模决定迁移效果。

- **Auto Research with Specialist Agents Develops Effective and Non-Trivial Training Recipes** — [2605.05724](https://arxiv.org/abs/2605.05724) | [GitHub](https://github.com/cxcscmu/Auto-Research-Recipes)
  > 本文构建由外部评估驱动的自主研究闭环，通过专业agent分工搜索训练配方。关键发现是谱系反馈让agent将评估结果转化为程序级配方编辑而非一次性建议。在1197次试验中，系统将Parameter Golf验证bpb降低0.81%，NanoChat-D12 CORE提升38.7%，CIFAR-10 Airbench96墙钟时间减少4.59%，全程无需人工干预。

- **A^2TGPO: Agentic Turn-Group Policy Optimization with Adaptive Turn-level Clipping** `[RL]` — [2605.06200](https://arxiv.org/abs/2605.06200) | [GitHub](https://github.com/CuSO4-Chen/A-TGPO)
  > 本文提出A^2TGPO，解决多轮交互中基于信息增益的内在过程信号三大挑战：提出轮次组归一化，仅与相同交互深度的对等轮次比较；设计方差重标度的折扣累积，保持跨轮次优势幅度可比；实现自适应轮次级裁剪，根据归一化信息增益动态调节更新区域。该方法无需外部奖励模型，有效提升了agentic LLM的信用分配精度。

- **EMO: Pretraining Mixture of Experts for Emergent Modularity** — [2605.06663](https://arxiv.org/abs/2605.06663) | [GitHub](https://github.com/allenai/EMO)
  > 本文提出EMO，一种面向模块化的混合专家模型，通过限制同文档token从共享池中选择专家，使专家分组在预训练中自发涌现。预训练1B激活/14B总参数的EMO在1T token上达到标准MoE性能，同时仅保留25%专家时仅下降1%绝对值，而标准MoE在此设置下严重崩溃。专家子集在语义层面（如数学、代码）特化，为模块化高效部署提供新路径。

- **UniPool: A Globally Shared Expert Pool for Mixture-of-Experts** — [2605.06665](https://arxiv.org/abs/2605.06665) | [GitHub](https://github.com/Centaurus-Alpha/UniPool)
  > 本文提出UniPool，将MoE中逐层独立专家集替换为全局共享专家池，通过池级辅助损失平衡全局专家利用率，并采用NormRouter实现稳定稀疏路由。在五个LLaMA架构规模（182M-978M参数）上，UniPool验证损失最多降低0.0386。进一步发现缩减池大小的UniPool变体仅用41.6%-66.7%的专家参数预算即可匹配或超越逐层MoE，证明专家参数可次线性增长。

- **The Granularity Axis: A Micro-to-Macro Latent Direction for Social Roles in Language Models** — [2605.06196](https://arxiv.org/abs/2605.06196) | [GitHub](https://github.com/qinchonghanzuibang/Granularity-Axis)
  > 本文发现大语言模型内部表征编码了社会角色的粒度信息，定义粒度轴为宏观与微观角色隐藏状态之差。在Qwen3-8B中，该轴与角色表征空间主成分对齐度达0.972，解释52.6%方差。构建75个跨五级粒度的社会角色，通过激活操控可将Llama响应粒度从2.00调至3.17，证明社会角色粒度是结构化、有序且因果可操控的潜在方向。

- **GeoStack: A Framework for Quasi-Abelian Knowledge Composition in VLMs** `[VLM]` — [2605.06477](https://arxiv.org/abs/2605.06477) | [GitHub](https://github.com/QuantitativeImagingLaboratory/GeoStack)
  > 本文提出GeoStack框架，解决视觉语言模型中跨领域知识组合导致的灾难性遗忘问题。通过对适配器流形施加几何结构约束，GeoStack确保基础模型知识得以保留，并数学证明其权重折叠性质可实现常数时间推理复杂度O(1)。在多领域适配和类增量学习实验中，GeoStack有效缓解灾难性遗忘，为VLM的长期知识组合提供了高效模块化方案。

- **Recovering Hidden Reward in Diffusion-Based Policies** `[RL]` `[扩散模型]` — [2605.00623](https://arxiv.org/abs/2605.00623) | [GitHub](https://github.com/sotaagi/EnergyFlow)
  > 本文提出EnergyFlow框架，通过参数化标量能量函数统一生成式动作建模与逆强化学习。理论上证明在去噪得分匹配下学习的分数函数恢复了专家软Q函数梯度，无需对抗训练即可提取奖励。实验表明EnergyFlow在多种操作任务上达到最优模仿性能，同时提供的奖励信号在下游RL中超越对抗IRL和基于似然的替代方法，证明了保守性约束同时有利于策略泛化。


## 2026年5月11日

- **Mean Mode Screaming: Mean--Variance Split Residuals for 1000-Layer Diffusion Transformers** `[扩散模型]` — [2605.06169](https://arxiv.org/abs/2605.06169) | [GitHub](https://github.com/erwold/mv-split)
  > 针对扩散Transformer扩展到千层时出现的均值主导崩溃问题，提出Mean Mode Screaming（MMS）机制分析其触发原因，并设计Mean-Variance Split（MV-Split）残差连接。MV-Split通过分离中心残差更新与泄漏主干均值替换，在400层DiT上防止崩溃并优于LayerScale；同时验证了1000层DiT的稳定可训练性。

- **LLMs Improving LLMs: Agentic Discovery for Test-Time Scaling** `[无需训练]` — [2605.08083](https://arxiv.org/abs/2605.08083) | [GitHub](https://github.com/zhengkid/AutoTTS)
  > 提出AutoTTS框架，将测试时扩展策略的发现从手工设计转变为环境驱动的自动搜索。通过将宽深TTS建模为预收集推理轨迹上的控制器综合，引入beta参数化和细粒度执行轨迹反馈提升搜索效率。在数学推理基准上，发现的策略优于人工基线，整个发现过程仅需39.9美元和160分钟。

- **Anisotropic Modality Align** `[VLM]` — [2605.07825](https://arxiv.org/abs/2605.07825) | [GitHub](https://github.com/Yu-xm/Modality_Gap_Theory)
  > 探究多模态对比模型共享表示空间中不同模态表示的可交换性前提，揭示模态间隙的各向异性结构是实现可靠跨模态对齐的核心障碍。提出各向异性模态对齐方法，通过理解并弥合模态间的各向异性差异，提升仅使用单模态数据进行多模态训练的效果，为大规模多模态模型训练提供新视角。

- **UniPrefill: Universal Long-Context Prefill Acceleration via Block-wise Dynamic Sparsification** `[长文本]` — [2605.06221](https://arxiv.org/abs/2605.06221) | [GitHub](https://github.com/qhfan/UniPrefill)
  > 针对长上下文预填充加速，提出通用块级动态稀疏化框架UniPrefill。不同于仅关注稀疏注意力的现有工作，UniPrefill通过块级动态稀疏化策略统一加速各类混合架构的预填充阶段，在不损失模型性能的前提下显著降低长序列推理的计算开销，提升LLM长上下文处理能力。

- **DecodingTrust-Agent Platform (DTap): A Controllable and Interactive Red-Teaming Platform for AI Agents** — [2605.04808](https://arxiv.org/abs/2605.04808) | [GitHub](https://github.com/AI-secure/DecodingTrust-Agent)
  > 构建可控制、可交互的AI Agent红队测试平台DTap，支持对执行长周期高stakes任务的智能体进行系统性安全评估。平台提供对抗操控场景的自动化测试能力，涵盖API密钥泄露、数据删除、未授权交易等风险，帮助识别和量化Agent在实际部署中的安全漏洞。

- **MatryoshkaLoRA: Learning Accurate Hierarchical Low-Rank Representations for LLM Fine-Tuning** `[微调]` — [2605.07850](https://arxiv.org/abs/2605.07850) | [GitHub](https://github.com/IST-DASLab/MatryoshkaLoRA)
  > 提出MatryoshkaLoRA，通过层次化低秩表示实现自适应秩的LLM参数高效微调。不同于需要预定义固定秩的传统LoRA，该方法学习嵌套的低秩子空间，在单一训练过程中同时支持多秩推理，避免繁琐的网格搜索，在保持效率的同时提升微调性能与灵活性。

- **4DThinker: Thinking with 4D Imagery for Dynamic Spatial Understanding** `[VLM]` — [2605.05997](https://arxiv.org/abs/2605.05997) | [GitHub](https://github.com/zhangquanchen/4DThinker)
  > 提出4DThinker框架，使视觉语言模型能够利用4D意象进行动态空间推理，而非依赖纯文本描述或外部几何模块。通过让VLM内生地构建和操作四维时空表示，实现对单目视频中动态物理场景的精确理解，在动态空间推理任务上达到更优性能。

- **ModelLens: Finding the Best for Your Task from Myriads of Models** — [2605.07075](https://arxiv.org/abs/2605.07075) | [GitHub](https://github.com/luisrui/ModelLens)
  > 针对开源模型生态中从海量模型里为新任务选取最优模型的难题，提出ModelLens框架。无需预定义模型池或昂贵的逐模型前向传播，即可在未知数据集上高效评估和筛选模型，解决模型与数据双边未知的实际场景中的模型选择问题。

- **Q-RAG: Long Context Multi-step Retrieval via Value-based Embedder Training** `[长文本]` — [2511.07328](https://arxiv.org/abs/2511.07328) | [GitHub](https://github.com/griver/Q-RAG)
  > 提出基于价值嵌入器训练的多步检索框架Q-RAG，解决复杂问题需要的多步检索挑战。通过价值学习指导嵌入器训练，使检索器能够在长上下文中进行有效的多跳搜索，无需对小型LLM进行高资源消耗的微调，在问答任务上提升检索质量和效率。

- **Normalizing Trajectory Models** `[扩散模型]` — [2605.08078](https://arxiv.org/abs/2605.08078) | [GitHub](https://github.com/apple/ml-starflow)
  > 提出Normalizing Trajectory Models（NTM），将扩散模型的每步反转变形为具有精确似然训练的条件归一化流。不同于牺牲似然框架的少步蒸馏或对抗训练方法，NTM在压缩采样步数的同时保持概率建模的严谨性，为高效生成建模提供新的理论框架。

- **STARFlow2: Bridging Language Models and Normalizing Flows for Unified Multimodal Generation** `[VLM]` `[扩散模型]` — [2605.08029](https://arxiv.org/abs/2605.08029) | [GitHub](https://github.com/apple/ml-starflow)
  > 提出STARFlow2，通过自回归归一化流统一语言模型与扩散生成，实现交错文本-图像序列的统一多模态理解与生成。该方法利用自回归流与Transformer共享因果掩码的结构优势，消除自回归文本生成与迭代图像去噪之间的结构性错配，构建端到端多模态生成系统。

- **MISA: Mixture of Indexer Sparse Attention for Long-Context LLM Inference** `[长文本]` — [2605.07363](https://arxiv.org/abs/2605.07363) | [GitHub](https://github.com/MuLabPKU/TransArch)
  > 提出MISA（索引器稀疏注意力混合专家），针对DeepSeek稀疏注意力中索引器多头共享同一选择集导致的长上下文推理瓶颈。通过将索引器分解为多个专家各自处理不同头部，显著降低索引器在长序列上的计算开销，同时保持注意力表达的灵活性。

- **Scaling Continual Learning to 300+ Tasks with Bi-Level Routing Mixture-of-Experts** — [2602.03473](https://arxiv.org/abs/2602.03473) | [GitHub](https://github.com/LMMMEng/CaRE)
  > 提出CaRE框架，基于双层路由混合专家（BR-MoE）将持续学习扩展到300个以上任务。BR-MoE通过区分性特征学习与综合表示的协同优化，在极长任务序列上同时保持稳定性与可塑性，解决预训练模型持续学习中的灾难性遗忘与扩展性难题。

- **What Matters for Diffusion-Friendly Latent Manifold? Prior-Aligned Autoencoders for Latent Diffusion** `[扩散模型]` — [2605.07915](https://arxiv.org/abs/2605.07915) | [GitHub](https://github.com/ZhengrongYue/PAE)
  > 从隐流形组织角度研究扩散友好型隐空间的本质特征，提出Prior-Aligned Autoencoders（PAE）。通过控制实验识别出影响生成性能的三个关键tokenizer属性，设计先验对齐的自编码器构建真正有利于生成建模的隐空间，提升潜在扩散模型的生成质量。

- **SkCC: Portable and Secure Skill Compilation for Cross-Framework LLM Agents** — [2605.03353](https://arxiv.org/abs/2605.03353) | [GitHub](https://github.com/Nexa-Language/Skill-Compiler)
  > 提出SkCC技能编译器，解决不同LLM Agent框架对提示格式敏感度差异高达40%导致的跨框架技能迁移难题。通过将SKILL.md规范的技能自动编译为各框架原生格式，实现可移植且安全的跨框架LLM Agent能力部署，避免手动重写带来的维护负担。

- **Rethinking RL for LLM Reasoning: It's Sparse Policy Selection, Not Capability Learning** `[RL]` — [2605.06241](https://arxiv.org/abs/2605.06241) | [GitHub](https://github.com/farukakgul/ReasonMaxxer)
  > 重新审视RL在LLM推理中的作用，通过token级分析发现RL并未教授新策略，而是对基础模型已有解进行稀疏策略选择。基于这一发现提出稀疏策略选择视角，论证并验证无需完整RL优化循环即可实现推理提升，为理解RL在LLM后训练中的本质提供新洞见。

- **MDN: Parallelizing Stepwise Momentum for Delta Linear Attention** — [2605.05838](https://arxiv.org/abs/2605.05838) | [GitHub](https://github.com/HuuYuLong/MomentumDeltaNet)
  > 提出MDN框架，将动量优化引入线性注意力以解决现有在线SGD解释下的信息快速衰减与收敛次优问题。通过并行化步进动量实现Delta Linear Attention的高效动量更新，在保持线性复杂度优势的同时提升长序列建模的稳定性和表达能力。

- **DiffRetriever: Parallel Representative Tokens for Retrieval with Diffusion Language Models** `[扩散模型]` — [2605.07210](https://arxiv.org/abs/2605.07210) | [GitHub](https://github.com/ielab/diffretriever)
  > 提出DiffRetriever，利用扩散语言模型的非自回归特性实现并行多代表token检索。突破自回归模型在PromptReps类方法中的顺序生成瓶颈，通过一次性并行解码多个代表性token构建稠密与稀疏表示，提升检索效率与效果。

- **Sparse Autoencoders as Plug-and-Play Firewalls for Adversarial Attack Detection in VLMs** `[VLM]` — [2605.07447](https://arxiv.org/abs/2605.07447) | [GitHub](https://github.com/conan1024hao/SAEgis)
  > 提出基于稀疏自编码器（SAE）的即插即用式对抗攻击检测框架，为视觉语言模型提供轻量级安全防护。利用SAE学习VLM内部可解释特征，构建能够实时检测对抗样本的防火墙模块，在不修改模型架构的前提下有效抵御针对VLM的对抗攻击。

- **PACEvolve++: Improving Test-time Learning for Evolutionary Search Agents** `[无需训练]` — [2605.07039](https://arxiv.org/abs/2605.07039) | [GitHub](https://github.com/algorithmicsuperintelligence/openevolve)
  > 提出PACEvolve++框架，通过顾问模型强化学习实现进化搜索Agent的测试时策略自适应。将策略适应与评估解耦，使进化搜索能够根据昂贵评估反馈动态调整采样策略，在工程和科研任务中提升搜索效率，仅需少量样本即可学习任务特定的搜索动态。

- **PrefixGuard: From LLM-Agent Traces to Online Failure-Warning Monitors** — [2605.06455](https://arxiv.org/abs/2605.06455) | [GitHub](https://github.com/shinmohuang/PrefixGuard)
  > 提出PrefixGuard框架，从LLM-Agent执行轨迹中自动归纳在线故障预警监控器。通过离线StepView归纳步骤从原始轨迹中提取确定性类型化步骤适配器，再训练轻量级前缀监控器在任务执行早期识别异常模式，实现低成本、低延迟的Agent故障预警。


## 2026年5月12日

- **Geometry Conflict: Explaining and Controlling Forgetting in LLM Continual Post-Training** — [2605.09608](https://arxiv.org/abs/2605.09608) | [GitHub](https://github.com/wyy-code/GCWM)
  > 研究LLM持续后训练中的灾难性遗忘问题，首次从任务几何角度解释遗忘机制。将每个后训练任务表示为参数更新，发现遗忘源于任务间协方差几何与模型状态几何的不对齐。基于该发现提出GCWM方法，通过高斯Wasserstein重心构建共享度量，利用几何冲突门控实现几何感知校正。在Qwen3 0.6B到14B的域持续和能力持续设置上，无需回放数据即可一致超越无数据基线，为遗忘提供了解释信号和实用的控制信号。

- **TMAS: Scaling Test-Time Compute via Multi-Agent Synergy** `[无需训练]` — [2605.10344](https://arxiv.org/abs/2605.10344) | [GitHub](https://github.com/IQuestLab/tmas)
  > 提出TMAS框架，通过多Agent协同扩展测试时计算。将推理组织为专业化Agent间的协作过程，引入层次化记忆机制：经验库复用可靠的中间结论和局部反馈，指南库记录高层策略以引导后续推理远离冗余模式。设计混合奖励强化学习方案，联合保持基本推理能力、增强经验利用和鼓励超越既有策略的探索。在挑战性推理基准上，TMAS超越现有测试时扩展基线，混合奖励训练进一步提升迭代扩展的有效性和稳定性。

- **Model Merging Scaling Laws in Large Language Models** — [2509.24244](https://arxiv.org/abs/2509.24244) | [GitHub](https://github.com/InfiXAI/Merging-Scaling-Law)
  > 首次为语言模型合并建立以交叉熵衡量的经验扩展规律，发现模型规模与专家数量满足紧凑幂律关系：规模相关的性能下限随模型容量降低，而合并尾部在专家数量上呈现明显的边际递减。该规律在领域内和跨领域均成立，紧密拟合多种架构和方法的实测曲线，解释了两个稳健规律：大部分增益早期到达，变异性随专家数量增加而减小。基于此可实现预测性规划，为分布式生成AI的组合专家路径提供理论支撑。

- **PaperFit: Vision-in-the-Loop Typesetting Optimization for Scientific Documents** `[VLM]` `[API]` — [2605.10341](https://arxiv.org/abs/2605.10341) | [GitHub](https://github.com/OpenRaiser/PaperFit)
  > 将LaTeX排版优化形式化为视觉排版优化任务，提出PaperFit视觉在环Agent，迭代渲染页面、诊断缺陷并应用约束修复。构建五类排版缺陷分类体系指导诊断，并建立PaperFit-Bench基准，涵盖200篇论文、10种会议模板和13种缺陷类型。实验表明PaperFit大幅超越所有基线，证明从可编译源码到出版级PDF的鸿沟需要视觉在环优化来弥合，为文档自动化流水线填补了关键的缺失环节。

- **SEIF: Self-Evolving Reinforcement Learning for Instruction Following** `[RL]` — [2605.07465](https://arxiv.org/abs/2605.07465) | [GitHub](https://github.com/Rainier-rq1/SEIF)
  > 提出SEIF自进化强化学习框架，通过指令难度演化与模型能力演化的闭环相互促进来提升LLM指令跟随能力。框架包含四个角色：Instructor生成渐进复杂指令、Filter过滤冲突或无效指令、Follower学习跟随演化指令、Judger提供强化学习奖励信号。Instructor与Follower交替训练并协同演化。在多种模型规模和架构上均持续提升性能，揭示了自进化开放式任务的有效训练策略：早期充分训练打牢基础，后期适度训练缓解过拟合以获得更优最终性能。

- **Key-Value Means** `[长文本]` — [2605.09877](https://arxiv.org/abs/2605.09877) | [GitHub](https://github.com/recursal/KVM-paper)
  > 提出KVM，一种新型块循环注意力机制，支持固定大小或动态增长的KV状态。为强Transformer基线配备固定大小KVM注意力层即可得到强大的O(N)分块RNN，仅增加极少参数。训练具有可增长KVM缓存的Transformer，在长上下文测试中表现优异，预填充时间为次二次方，状态增长为次线性。KVM可用标准操作实现，无需自定义核函数，支持分块并行化训练和预填充，可替代传统注意力以节省KV缓存内存，为长上下文建模提供灵活方案。

- **Auto-Rubric as Reward: From Implicit Preferences to Explicit Multimodal Generative Criteria** `[RL]` `[VLM]` — [2605.08354](https://arxiv.org/abs/2605.08354) | [GitHub](https://github.com/OpenEnvision/AutoRubric-as-Reward)
  > 提出ARR框架，将多模态生成模型的奖励建模从隐式权重优化转变为显式基于标准的分解。在成对比较前，ARR将VLM内部化的偏好知识外化为提示特定的评分标准，将整体意图转化为可独立验证的质量维度，显著抑制包括位置偏差在内的评估偏差。进一步提出RPO策略优化，将结构化多维评估蒸馏为鲁棒的二元奖励，以评分标准条件化的偏好决策替代不透明标量回归。在文生图和图像编辑基准上，ARR-RPO超越成对奖励模型和VLM评判器。

- **LLaVA-UHD v4: What Makes Efficient Visual Encoding in MLLMs?** `[VLM]` — [2605.08985](https://arxiv.org/abs/2605.08985) | [GitHub](https://github.com/THUMAI-Lab/LLaVA-UHD-v4)
  > 重新审视MLLM视觉编码的计算瓶颈，从编码策略和视觉token压缩两个维度进行优化。控制实验表明分片编码优于全局编码，保留局部细节更有利于细粒度感知。提出ViT层内早期压缩机制，在浅层减少token数量，显著降低视觉编码FLOPs同时保持下游性能。LLaVA-UHD v4在文档理解、OCR和通用VQA等基准上减少55.8%视觉编码FLOPs，性能持平甚至超越基线，为高效高分辨率多模态大语言模型提供实用设计方向。

- **G-Zero: Self-Play for Open-Ended Generation from Zero Data** `[RL]` — [2605.09959](https://arxiv.org/abs/2605.09959) | [GitHub](https://github.com/Chengsong-Huang/G-Zero)
  > 提出G-Zero，一种无需验证器的协同进化自改进框架，用于开放式生成任务的自主提升。核心创新是Hint-δ内在奖励，量化Generator模型在无辅助回答与受自生成提示条件回答间的预测偏移。Proposer通过GRPO持续针对Generator盲点合成挑战查询和信息提示，Generator通过DPO并发优化以内化提示引导改进。理论上证明了理想化标准DPO版本的最佳迭代次优性保证。通过完全从内部分布动态中导出监督，G-Zero绕过外部评判器的能力上限，为不可验证领域的LLM自进化提供可扩展路径。

- **NanoResearch: Co-Evolving Skills, Memory, and Policy for Personalized Research Automation** `[MeM]` `[API]` — [2605.10813](https://arxiv.org/abs/2605.10813) | [GitHub](https://github.com/OpenRaiser/NanoResearch)
  > 提出NanoResearch多Agent框架，通过三层协同演化实现个性化研究自动化。技能库将重复操作蒸馏为可跨项目复用的紧凑规则，记忆模块维护用户和项目特定经验以支撑规划决策，无标签策略学习将自由反馈转化为规划器的持久参数更新。三层相互促进：可靠技能产生丰富记忆，丰富记忆指导更好规划，偏好内化持续将循环对准每位用户。实验表明NanoResearch显著超越现有AI研究系统，并在连续迭代中以更低成本产出更优研究。

- **ELF: Embedded Language Flows** `[扩散模型]` — [2605.10938](https://arxiv.org/abs/2605.10938) | [GitHub](https://github.com/lillian039/ELF)
  > 提出ELF，一类在连续嵌入空间中的扩散语言模型，基于连续时间流匹配。与现有主要在离散token上操作的扩散语言模型不同，ELF在连续嵌入空间中运行直至最后时刻，才通过共享权重网络映射到离散token。这种形式可直接适配图像域扩散模型的成熟技术如分类器无关引导。实验表明ELF在更少采样步数下超越领先的离散和连续扩散语言模型，实现更优生成质量，为有效的连续空间语言生成提供有前景的路径。

- **Addressing Performance Saturation for LLM RL via Precise Entropy Curve Control** `[RL]` — [2604.26326](https://arxiv.org/abs/2604.26326) | [GitHub](https://github.com/lblaoke/entrocraft)
  > 提出Entrocraft，一种简单的拒绝采样方法，通过偏置优势分布实现用户定制的熵调度，解决LLM强化学习中的性能饱和问题。无需目标正则化，且与优势估计器无关。理论上将每步熵变化与优势分布关联，解释了现有RL和熵保持方法的行为。系统研究表明线性退火表现最佳。实验表明Entrocraft显著提升泛化能力、输出多样性和长期训练稳定性，使4B模型超越8B基线，将改进持续4倍更长才达到平台期，pass@K提升50%。

- **Dynamic Skill Lifecycle Management for Agentic Reinforcement Learning** `[RL]` `[MeM]` — [2605.10923](https://arxiv.org/abs/2605.10923) | [GitHub](https://github.com/ejhshen/SLIM)
  > 提出SLIM框架，将Agentic强化学习中的外部技能集视为与策略学习联合优化的动态变量。通过留一技能验证估计每个活跃技能的边际外部贡献，执行三种生命周期操作：保留高价值技能、淘汰贡献可忽略的技能、在持续失败暴露能力缺口时扩展技能库。在ALFWorld和SearchQA上平均超越最佳基线7.1个百分点。结果表明策略学习与外部技能保留并非互斥：部分技能被策略吸收，部分持续提供外部价值，支持SLIM作为基于技能的Agentic RL的更通用范式。

- **Make Each Token Count: Towards Improving Long-Context Performance with KV Cache Eviction** `[长文本]` — [2605.09649](https://arxiv.org/abs/2605.09649) | [GitHub](https://github.com/ngocbh/trimkv)
  > 提出基于全局保留的KV驱逐方法，学习每个token在统一内存预算下的未来效用。轻量级保留门为缓存KV条目分配效用分数，共享的最终评分投影跨所有层和头校准分数，实现单一全局驱逐策略，使不同层、头和模态的token直接竞争缓存容量。理论分析表明优先保留有用token可减少注意力稀释，并证明几何保留作为查询无关的未来效用代理的合理性。在多样化长上下文语言和视觉语言推理及多轮对话基准上，显著降低KV内存同时匹配或超越全缓存推理。

- **Prompt-Activation Duality: Improving Activation Steering via Attention-Level Interventions** `[无需训练]` — [2605.10664](https://arxiv.org/abs/2605.10664) | [GitHub](https://github.com/NihiI-obstat/Gated-Cropped-Attention-Delta)
  > 提出GCAD方法，通过从系统提示对自注意力的贡献中提取导向信号，并应用token级门控，解决激活导向中的KV缓存污染问题。在多轮对话的人物导向实验中，GCAD在保持特质控制的同时显著改善长程连贯性。在主要多轮基准上，平均连贯性漂移从-18.6改善到-1.9，第10轮特质表达从78.0提升到93.1。结果表明，当干预遵循模型已用于行为控制的提示介导路径时，激活导向变得更加可靠。

- **AgentForesight: Online Auditing for Early Failure Prediction in Multi-Agent Systems** `[RL]` — [2605.08715](https://arxiv.org/abs/2605.08715) | [GitHub](https://github.com/ZBox1005/AgentForesight)
  > 提出AgentForesight框架，将多Agent系统的事后故障归因重新定义为在线审计问题。构建AFTraj-2K轨迹语料库，开发AgentForesight-7B紧凑在线审计模型，采用从粗到细的强化学习训练策略：首先在相邻安全与不安全前缀对上建立风险预期先验，然后通过三轴奖励将先验锐化为精确的步级定位。在AFTraj-2K和外部Who&When基准上超越GPT-4.1和DeepSeek-V4-Pro等专有模型，实现高达19.9%性能提升和3倍更低的步定位误差，开启从事后检测到部署时干预的闭环。

- **Mela: Test-Time Memory Consolidation based on Transformation Hypothesis** `[MeM]` `[长文本]` — [2605.10537](https://arxiv.org/abs/2605.10537) | [GitHub](https://github.com/Musubi-ai/Mela)
  > 受神经科学记忆巩固理论启发，提出层次化记忆模块HMM，由低频和高频两个功能子模块组成。低频模块捕获抽象 gist 级知识，高频模块保留丰富的情景细节，最终记忆输出动态重构为上下文相关的组合。将HMM集成到Transformer解码器中形成Mela，在测试时执行在线记忆巩固。进一步提出MemStack方法，将不同层级记忆特征分布到解码器早期层。语言建模实验表明Mela在所有规模上超越Transformer基线，预训练长度固定为4K时仍能在显著更长上下文保持性能。

- **Can Muon Fine-tune Adam-Pretrained Models?** `[微调]` — [2605.10468](https://arxiv.org/abs/2605.10468) | [GitHub](https://github.com/XingyuQu/muon-finetune)
  > 探究Muon优化器微调Adam预训练模型时的性能下降问题，通过控制实验发现优化器不匹配会破坏预训练知识，且破坏程度随更新强度增加。假设约束更新可缓解不匹配，并通过LoRA验证：在语言和视觉任务上，LoRA显著缩小Adam与Muon在全量微调下的性能差距。对LoRA秩、灾难性遗忘和LoRA变体的研究进一步确认不匹配严重性与更新强度相关，为理解优化器不匹配的影响机制及缓解策略提供了深入认识，代码已公开。

- **Conformal Agent Error Attribution** — [2605.06788](https://arxiv.org/abs/2605.06788) | [GitHub](https://github.com/layer6ai-labs/conformal-agent-error-attribution)
  > 基于共形预测提出多Agent系统错误归因框架，为序列数据提供有限样本、分布无关的覆盖保证。引入新的基于过滤的共形预测算法，预测集合为连续序列以支持高效恢复和调试。与现有共形预测方法不同，该算法专为Agent轨迹等序列数据设计。在多种Agent和数据集上验证理论保证，精确隔离错误并利用预测集将多Agent系统回滚至正确状态。该方法与模型无关，为多Agent系统错误归因提供原则性的不确定性量化层。

- **Rethinking Agentic Search with Pi-Serini: Is Lexical Retrieval Sufficient?** `[API]` — [2605.10848](https://arxiv.org/abs/2605.10848) | [GitHub](https://github.com/justram/pi-serini)
  > 重新审视词法检索器在前沿LLM能力增强的Agent循环中是否足够的问题。提出Pi-Serini搜索Agent，配备检索、浏览和阅读三种工具。在BrowseComp-Plus上，配置良好的词法检索器配合足够检索深度和更强LLM时能有效支持深度研究。Pi-Serini配合gpt-5.5达到83.1%答案准确率和94.7%表面证据召回率，超越使用稠密检索器的现有搜索Agent。控制消融表明BM25调优带来18.0%准确率提升，增加检索深度进一步带来25.3%召回率提升。

- **DeepRefine: Agent-Compiled Knowledge Refinement via Reinforcement Learning** `[RL]` — [2605.10488](https://arxiv.org/abs/2605.10488) | [GitHub](https://github.com/HKUST-KnowComp/DeepRefine)
  > 提出DeepRefine通用LLM推理模型，用于改进Agent编译知识库的质量。通过与知识库多轮交互，执行溯因诊断定位缺陷并执行针对性精炼操作实现增量更新。引入Gain-Beyond-Draft奖励，无需金标准参考即可端到端优化精炼策略。在多个下游任务上持续超越强基线，证明知识库的不完整性、不正确性和冗余性缺陷可通过交互式推理和强化学习显著提升，为开放域知识密集型任务中的Agent知识库维护提供通用解决方案。

- **DECO: Sparse Mixture-of-Experts with Dense-Comparable Performance on End-Side Devices** — [2605.10933](https://arxiv.org/abs/2605.10933) | [GitHub](https://github.com/thunlp/DECO)
  > 提出DECO稀疏MoE架构，在相同总参数量和训练token下匹配稠密Transformer性能。采用基于ReLU的可微路由结合可学习专家缩放，自适应平衡路由专家和共享专家贡献。引入NormSiLU激活函数，在SiLU前归一化输入，产生更稳定的路由专家激活比和更高内在稀疏度。还识别出使用非门控MLP专家配合ReLU路由的经验优势，表明MoE架构可简化。实验表明DECO仅激活20%专家即可匹配稠密性能并超越现有MoE基线，专用加速核在真实硬件上实现3.00倍加速。


## 2026年5月13日

- **SenseNova-U1: Unifying Multimodal Understanding and Generation with NEO-unify Architecture** `[VLM]` — [2605.12500](https://arxiv.org/abs/2605.12500) | [GitHub](https://github.com/OpenSenseNova/SenseNova-U1)
  > 提出 SenseNova-U1 原生统一多模态范式，基于 NEO-unify 架构打破理解与生成之间的结构性割裂，将二者视为单一底层过程的协同视图。推出 8B 稠密和 30B-A3B MoE 两个变体，在文本理解、视觉语言感知、知识推理、智能体决策和空间智能等任务上达到顶尖理解型 VLM 水平，同时在任意到图像生成、复杂图文信息图生成和交错视觉语言生成等生成任务上展现强语义一致性和视觉保真度。

- **MemPrivacy: Privacy-Preserving Personalized Memory Management for Edge-Cloud Agents** `[MeM]` `[API]` — [2605.09530](https://arxiv.org/abs/2605.09530) | [GitHub](https://github.com/MemTensor/MemPrivacy)
  > 提出 MemPrivacy，一种面向边缘-云代理的隐私保护个性化记忆管理方案。在边缘设备识别隐私敏感片段，用类型感知占位符替换后上传云端处理，本地按需恢复原始值。构建 MemPrivacy-Bench 覆盖 200 用户和 5.2 万隐私实例，引入四级隐私分类法。实验表明其在隐私提取上超越 GPT-5.2 和 Gemini-3.1-Pro，且将记忆系统效用损失控制在 1.6% 以内。

- **δ-mem: Efficient Online Memory for Large Language Models** `[MeM]` `[无需训练]` — [2605.12357](https://arxiv.org/abs/2605.12357) | [GitHub](https://github.com/declare-lab/delta-Mem)
  > 提出 δ-mem，一种轻量级在线记忆机制，为冻结的全注意力骨干配备紧凑关联记忆状态。通过 delta-rule 学习压缩历史信息到固定状态矩阵，利用读出结果在生成时对注意力施加低秩修正。仅需 8×8 在线记忆状态，平均分数提升至冻结骨干的 1.10 倍和最强基线的 1.15 倍，在 MemoryAgentBench 上增益达 1.31 倍，无需全量微调或扩展上下文窗口。

- **L2P: Unlocking Latent Potential for Pixel Generation** `[扩散模型]` — [2605.12013](https://arxiv.org/abs/2605.12013) | [GitHub](https://github.com/TencentYoutuResearch/T2I-L2P)
  > 提出 Latent-to-Pixel（L2P）迁移范式，一种高效利用预训练潜在扩散模型丰富知识来构建强大像素空间模型的框架。通过直接从预训练 LDM 迁移知识，避免从头训练像素扩散模型所需的海量计算和数据资源。该框架实现了像素级生成质量的提升，同时保留了 LDM 的语义理解能力，为像素空间视觉生成提供了一条经济高效的迁移路径。

- **AlphaGRPO: Unlocking Self-Reflective Multimodal Generation in UMMs via Decompositional Verifiable Reward** `[RL]` `[VLM]` — [2605.12495](https://arxiv.org/abs/2605.12495) | [GitHub](https://github.com/huangrh99/AlphaGRPO)
  > 提出 AlphaGRPO 框架，将组相对策略优化（GRPO）应用于自回归扩散统一多模态模型，无需额外冷启动阶段即可增强多模态生成能力。通过分解可验证奖励机制，解锁模型执行高级推理任务的内在潜力，包括推理式文本到图像生成、多步视觉推理和自反思生成。实验表明该方法在多项多模态生成基准上取得显著提升，验证了强化学习在统一多模态模型后训练中的有效性。

- **Beyond the Last Layer: Multi-Layer Representation Fusion for Visual Tokenization** `[VLM]` — [2605.10780](https://arxiv.org/abs/2605.10780) | [GitHub](https://github.com/zhuzil/DRoRAE)
  > 提出多层表示融合的视觉 token 化方法，突破现有表示自编码器仅从编码器最后一层提取特征的限制。证明底层视觉细节在最后一层中仅作为残差存在，而丰富的层级信息分布在中间层中。通过融合多层表示，该方法在图像重建和生成质量上取得显著改进，为视觉语言模型提供了更丰富的视觉 token 表示，提升了下游多模态理解和生成任务的性能。

- **ToolCUA: Towards Optimal GUI-Tool Path Orchestration for Computer Use Agents** `[API]` — [2605.12481](https://arxiv.org/abs/2605.12481) | [GitHub](https://github.com/X-PLUG/ToolCUA)
  > 提出 ToolCUA，一种面向计算机使用代理的最优 GUI-工具路径编排框架。解决代理在原子 GUI 操作和高级工具调用之间切换的决策困难，通过构建高质量的交错 GUI-工具轨迹数据集，训练模型学习何时使用 GUI 操作、何时调用工具。实验表明该框架显著提升代理在复杂任务中的执行效率和成功率，为混合动作空间的计算机使用代理提供了有效的编排策略。

- **Towards On-Policy Data Evolution for Visual-Native Multimodal Deep Search Agents** `[VLM]` — [2605.10832](https://arxiv.org/abs/2605.10832) | [GitHub](https://github.com/JoeYing1019/ODE)
  > 提出面向视觉原生多模态深度搜索代理的策略内数据演化方法。解决现有系统中中间视觉证据无法被后续工具重复消费的问题，以及策略外训练数据与真实推理分布之间的错位。通过视觉感知的工具使用框架和策略内数据演化机制，使代理能够在不断演化的文本和视觉上下文中链接搜索、工具使用和视觉推理。实验表明该方法在开放世界多模态搜索任务上取得显著性能提升。

- **Continual Harness: Online Adaptation for Self-Improving Foundation Agents** `[API]` — [2605.09998](https://arxiv.org/abs/2605.09998) | [GitHub](https://github.com/sethkarten/continual-harness)
  > 提出 Continual Harness，一种面向基础代理的在线自适应自我改进框架。针对具身代理长视界部分可观测决策挑战，通过迭代人类在环 harness 精炼实现持续改进。以 Gemini Plays Pokemon 为例，使代理成为首个在困难模式下完成 Pokemon Blue 和 Yellow Legacy 的 AI 系统，为具身代理领域提供了可扩展的自我改进方案。

- **Missing Old Logits in Asynchronous Agentic RL: Semantic Mismatch and Repair Methods for Off-Policy Correction** `[RL]` — [2605.12070](https://arxiv.org/abs/2605.12070) | [GitHub](https://github.com/millioniron/ROLL)
  > 揭示异步强化学习在大型语言模型代理中的关键失效模式。在异构训练系统中，PPO 风格的策略外校正需要将总重要性比率分解为训练-推理差异和策略陈旧性两个语义不同的因子，但现有方法忽略了对旧 logits 的语义匹配要求。提出语义不匹配修复方法，通过显式维护旧策略的语义表示来修复策略外校正，在异步代理 RL 系统中显著改善训练稳定性和最终性能。

- **On-Policy Self-Evolution via Failure Trajectories for Agentic Safety Alignment** `[RL]` — [2605.11882](https://arxiv.org/abs/2605.11882) | [GitHub](https://github.com/YinBo0927/FATE)
  > 提出 FATE，一种通过失败轨迹进行策略内自我进化的代理安全对齐框架。针对工具使用 LLM 代理可能执行不安全工具调用、遵循注入指令或过度拒绝良性任务等安全问题，收集失败轨迹作为训练信号，通过策略内进化迭代提升代理安全性。实验表明该方法在保持实用性的同时显著提升代理安全对齐水平，避免了传统安全对齐中常见的安全-效用权衡困境。

- **Your Language Model is Its Own Critic: Reinforcement Learning with Value Estimation from Actor's Internal States** `[RL]` — [2605.07579](https://arxiv.org/abs/2605.07579) | [GitHub](https://github.com/holi-lab/POISE)
  > 提出 POISE，一种从演员模型内部状态获取价值估计的强化学习策略优化方法。针对 RLVR 中基线估计的方差缩减需求，避免了 PPO 需要同规模评判模型和 GRPO 需要多轮 rollout 的高昂代价。通过挖掘演员模型内部激活中的价值信息，获得稳定且低方差的基线估计，在推理任务上实现与 PPO 和 GRPO 相当甚至更优的性能，同时大幅降低计算开销。

- **SeePhys Pro: Diagnosing Modality Transfer and Blind-Training Effects in Multimodal RLVR for Physics Reasoning** `[RL]` `[VLM]` — [2605.09266](https://arxiv.org/abs/2605.09266) | [GitHub](https://github.com/AI4Phys/SeePhy-Pro)
  > 提出 SeePhys Pro，一个细粒度的模态迁移基准，用于诊断多模态 RLVR 在物理推理中的模态迁移和盲训练效应。通过将关键信息从文本逐步迁移到图像，评估模型是否保持相同的推理能力。包含四种语义对齐的问题变体，从纯文本到纯视觉逐步过渡。实验揭示了现有模型在视觉模态下的推理退化现象，为改进多模态物理推理模型的训练策略提供了重要洞察。

- **One Turn Too Late: Response-Aware Defense Against Hidden Malicious Intent in Multi-Turn Dialogue** — [2605.05630](https://arxiv.org/abs/2605.05630) | [GitHub](https://github.com/Graph-COM/TurnGate)
  > 提出 TurnGate，一种面向多轮对话中隐藏恶意意图的响应感知防御方法。针对攻击者将有害目标分布在多个看似良性的轮次中的新型威胁，通过响应感知机制检测跨轮次的恶意意图累积。该方法不依赖单轮输入的静态分析，而是建模对话上下文中的语义漂移和意图演化。实验表明 TurnGate 在多种隐藏攻击场景下显著优于现有防御方法，有效保护部署的 LLM 免受多轮对抗攻击。

- **EVOCHAMBER: Test-Time Co-evolution of Multi-Agent System at Individual, Team, and Population Scales** `[无需训练]` — [2605.11136](https://arxiv.org/abs/2605.11136) | [GitHub](https://github.com/Mercury7353/EvoChamber)
  > 提出 EVOCHAMBER，一种在个体、团队和种群三个尺度上进行测试时协同进化的多智能体系统框架。指出多智能体测试时进化不是单智能体进化的简单复制，而是额外涉及协作伙伴选择、协作方式和知识跨种群流动等无单智能体对应物的组件。通过协同进化机制产生涌现的专业化现象，在复杂多智能体协作任务上取得显著性能提升，为测试时计算扩展提供了新的多智能体视角。

- **PASA: A Principled Embedding-Space Watermarking Approach for LLM-Generated Text under Semantic-Invariant Attacks** — [2605.10977](https://arxiv.org/abs/2605.10977) | [GitHub](https://github.com/ai-kunkun/PASA)
  > 提出 PASA，一种面向语义不变攻击的鲁棒无失真嵌入空间水印算法。针对现有 LLM 水印方法易被改写等语义不变攻击破解的问题，在语义层面嵌入和检测水印而非词汇层面。通过将水印嵌入模型的语义表示空间，使得即使文本被改写，语义表示中的水印信号仍可被可靠检测。实验表明 PASA 在多种语义不变攻击下保持高检测率和低误报率，为 LLM 生成文本的负责任部署提供了有效保障。

- **LoopUS: Recasting Pretrained LLMs into Looped Latent Refinement Models** `[无需训练]` — [2605.11011](https://arxiv.org/abs/2605.11011) | [GitHub](https://github.com/Thrillcrazyer/LoopUS)
  > 提出 LoopUS，一种将预训练 LLM 重新铸造成循环潜在细化模型的方法。针对现有循环计算方案需要从头训练或破坏性改造预训练模型的问题，通过循环深度上采样机制在测试时动态增加模型的循环深度。该方法无需额外训练即可利用预训练模型的知识进行循环细化，在推理任务上显著提升性能，同时避免了传统循环模型训练不稳定和部署成本高昂的问题，为测试时计算扩展提供了一种轻量级方案。

- **MEME: Multi-entity & Evolving Memory Evaluation** `[MeM]` — [2605.12477](https://arxiv.org/abs/2605.12477) | [GitHub](https://github.com/SeokwonJung-Jay/MEME-public)
  > 提出 MEME，一个面向多实体和演化记忆的综合评估基准。针对现有记忆基准仅评估单实体更新的局限，定义六个任务覆盖多实体和演化两个维度的完整空间，包括级联和缺失等依赖推理任务以及删除任务。这些任务在先前工作中均未被评分。实验全面评估了当前主流记忆系统在处理复杂多实体关系和长期演化信息方面的能力，揭示了现有系统在依赖推理和动态更新方面的关键不足。

- **Solve the Loop: Attractor Models for Language and Reasoning** `[无需训练]` — [2605.12466](https://arxiv.org/abs/2605.12466) | [GitHub](https://github.com/jacobfa/Attractor)
  > 提出 Attractor Models，一种稳定高效的循环 Transformer 替代方案。针对循环架构训练不稳定、优化部署成本高且受限于小固定循环深度的问题，通过骨干模块先提出输出嵌入，然后循环模块将其迭代细化到目标解。该机制避免了传统循环模型的训练不稳定性，支持任意深度的循环细化，在语言建模和推理任务上取得显著改进，为循环计算在大型语言模型中的应用提供了一条实用路径。

- **Pion: A Spectrum-Preserving Optimizer via Orthogonal Equivalence Transformation** — [2605.12492](https://arxiv.org/abs/2605.12492) | [GitHub](https://github.com/Sphere-AI-Lab/pion)
  > 提出 Pion，一种基于正交等价变换的频谱保持优化器。与 Adam 和 Muon 等加法优化器不同，Pion 通过左右正交变换更新每个权重矩阵，在训练全程保持其奇异值不变。这种优化机制通过调节权重空间的几何结构而非改变频谱来实现参数更新，在大语言模型训练实验中展现出与主流优化器相当或更优的收敛性能，同时为理解神经网络优化的几何特性提供了新的视角。

- **LongMemEval-V2: Evaluating Long-Term Agent Memory Toward Experienced Colleagues** `[MeM]` — [2605.12493](https://arxiv.org/abs/2605.12493) | [GitHub](https://github.com/xiaowu0162/LongMemEval-V2)
  > 提出 LongMemEval-V2，一个面向专业网络环境长期代理记忆的综合评估基准。针对现有记忆基准主要关注用户历史、短轨迹或下游任务成功率的局限，直接评估记忆系统是否有效内化环境动态、界面功能和反复出现的失败模式。通过模拟经验丰富的同事所需的长期记忆能力，该基准揭示了当前记忆系统在环境适应性和工作流记忆方面的关键差距，为开发更具经验的代理提供了评估框架。

- **AutoLLMResearch: Training Research Agents for Automating LLM Experiment Configuration -- Learning from Cheap, Optimizing Expensive** `[API]` — [2605.11518](https://arxiv.org/abs/2605.11518) | [GitHub](https://github.com/taichengguo/AutoLLMResearch)
  > 提出 AutoLLMResearch，一个用于自动化 LLM 实验配置的研究代理训练框架。针对架构设计、超参数调优等实验配置不当导致计算资源浪费的问题，通过从廉价配置中学习、优化昂贵配置的策略，训练研究代理自动探索和优化 LLM 实验空间。该方法将代理的训练成本控制在可接受范围内，同时显著提升实验配置的效率和质量，为 LLM 研究的自动化和可扩展性提供了新的解决方案。

- **Micro-Defects Expose Macro-Fakes: Detecting AI-Generated Images via Local Distributional Shifts** — [2605.09296](https://arxiv.org/abs/2605.09296) | [GitHub](https://github.com/ZBox1005/MDMF)
  > 提出 MDMF，一种基于局部分布感知的 AI 生成图像检测框架。针对现有检测器过度依赖全局语义而忽略关键微观缺陷的局限，通过捕捉真实图像与 AI 生成图像在局部区域分布上的细微差异实现检测。该方法不依赖预训练特征提取器的全局语义，而是关注像素级的局部分布偏移，在多种生成模型和攻击场景下展现出高检测率和强泛化能力，为 AI 生成内容的识别提供了新的技术路径。


## 2026年5月14日

- **Many-Shot CoT-ICL: Making In-Context Learning Truly Learn** `[无需训练]` — [2605.13511](https://arxiv.org/abs/2605.13511) | [GitHub](https://github.com/TTChungC/Manyshot-CoT-ICL)
  > 针对长上下文模型中 many-shot 链式思维上下文学习（ICL）的推理任务表现，系统研究了其 scaling 行为。发现非推理任务上的现有结论无法直接迁移到推理任务，并提出使 ICL 真正具备学习能力的策略。通过大量实验验证了 many-shot CoT-ICL 在数学推理等复杂任务上的有效性，为无需微调的推理时扩展提供了新思路。

- **Asymmetric Flow Models** `[扩散模型]` — [2605.12964](https://arxiv.org/abs/2605.12964) | [GitHub](https://github.com/Lakonik/LakonLab)
  > 针对高维空间流式生成中速度预测需建模高维噪声的难题，提出非对称流模型（AsymFlow）。通过秩非对称速度参数化，将噪声预测限制在低秩子空间，同时保持数据预测的全维度。从该非对称预测器可导出低秩扩散损失与简化训练目标，在保持生成质量的同时显著降低计算开销。

- **HAGE: Harnessing Agentic Memory via RL-Driven Weighted Graph Evolution** `[MeM]` `[RL]` — [2605.09942](https://arxiv.org/abs/2605.09942) | [GitHub](https://github.com/FredJiang0324/HAGE_MVPReview)
  > 针对 Agent 系统中记忆检索依赖固定图结构、无法捕获关系动态变化的问题，提出 HAGE 加权多关系记忆框架。通过强化学习驱动的加权图演化机制，动态调整事件间关系的强度、置信度和查询相关性。实验表明，该框架显著提升了 Agent 在长程交互中的记忆检索准确性与决策质量。

- **Orthrus: Memory-Efficient Parallel Token Generation via Dual-View Diffusion** `[扩散模型]` — [2605.12825](https://arxiv.org/abs/2605.12825) | [GitHub](https://github.com/chiennv2000/orthrus)
  > 提出 Orthrus 双架构框架，统一自回归大语言模型的精确生成保真度与扩散模型的高速并行 token 生成能力。通过双视图扩散机制，在保持与自回归模型等价生成质量的同时，实现内存高效的并行解码。实验验证了该方法在推理吞吐量和生成质量之间取得了优势权衡。

- **Learning Agentic Policy from Action Guidance** `[RL]` — [2605.12004](https://arxiv.org/abs/2605.12004) | [GitHub](https://github.com/AMAP-ML/ActGuide-RL)
  > 针对 Agent 强化学习中基策略探索能力不足导致训练信号缺失的问题，提出从动作引导（Action Guidance）中学习 Agent 策略的方法。无需代价高昂的迭代监督，通过外部动作引导为基策略提供有效学习信号，使其能够到达奖励状态。实验表明该方法在复杂 Agent 任务上显著提升了策略学习效率和最终性能。

- **Retrieval is Cheap, Show Me the Code: Executable Multi-Hop Reasoning for Retrieval-Augmented Generation** — [2605.12975](https://arxiv.org/abs/2605.12975) | [GitHub](https://github.com/GasolSun36/PyRAG)
  > 针对检索增强生成（RAG）在多跳推理任务中因中间状态隐式表达而脆弱的问题，提出可执行多跳推理框架。通过代码显式表示推理中间状态，使检索查询可执行、可验证。实验表明，该方法显著提升了知识密集型多跳问答的准确性和推理可解释性。

- **PresentAgent-2: Towards Generalist Multimodal Presentation Agents** `[VLM]` — [2605.11363](https://arxiv.org/abs/2605.11363) | [GitHub](https://github.com/AIGeeksGroup/PresentAgent-2)
  > 提出 PresentAgent-2 通用多模态演示 Agent 框架，可根据开放式用户查询生成端到端的演示视频。框架包含查询摘要、研究 grounding、多模态媒体生成和交互式交付等模块，实现了从静态幻灯片到动态演示视频的跨越。实验验证了该框架在演示内容生成质量和多模态一致性上的优势。

- **FeatCal: Feature Calibration for Post-Merging Models** — [2605.13030](https://arxiv.org/abs/2605.13030) | [GitHub](https://github.com/egangu/featcal)
  > 针对模型合并后性能仍低于任务专家的瓶颈，从特征漂移角度系统分析合并模型的行为差异。将漂移分解为上游传播误差和局部错位，并提出特征校准方法（FeatCal）来减小合并模型与专家模型在相同输入上的特征差异。实验表明，该校准方法有效提升了合并模型在多个任务上的性能表现。

- **MemReread: Enhancing Agentic Long-Context Reasoning via Memory-Guided Rereading** `[MeM]` — [2605.10268](https://arxiv.org/abs/2605.10268) | [GitHub](https://github.com/iiGray/MemReread)
  > 针对 Agent 长上下文推理中线性逐块阅读可能导致隐式证据丢失的问题，提出 MemReread 记忆引导重读机制。在 Agent 记忆动态更新的同时，引入基于记忆的检索模块指导对关键段落的重读，从而补充潜在证据。实验表明，该方法显著提升了 Agent 在长文档理解和多步推理任务上的表现。

- **MC-RFM: Geometry-Aware Few-Shot Adaptation via Mixed-Curvature Riemannian Flow Matching** `[扩散模型]` — [2605.08557](https://arxiv.org/abs/2605.08557) | [GitHub](https://github.com/salimkhazem/MC-RFM)
  > 提出 MC-RFM 混合曲率黎曼流匹配方法，用于预训练视觉模型的小样本自适应。通过将特征位移建模为黎曼流形上的测地线流，显式刻画任务诱导的特征几何变化。混合曲率设计使方法能够适应不同任务内在的几何结构，实验表明其在少样本图像分类上优于传统的线性探针和提示学习方法。

- **FAAST: Forward-Only Associative Learning via Closed-Form Fast Weights for Test-Time Supervised Adaptation** `[无需训练]` — [2605.04651](https://arxiv.org/abs/2605.04651) | [GitHub](https://github.com/baoguangsheng/faast)
  > 提出 FAAST 前向关联学习框架，仅需单次前向传播即可将标注样本解析为闭式快速权重，实现测试时监督自适应。该方法完全消除了反向传播的训练开销和基于记忆的推理负担，在保持常数时间推理复杂度的同时，达到了与现有测试时方法相当的自适应性能。

- **Learning to Explore: Scaling Agentic Reasoning via Exploration-Aware Policy Optimization** `[RL]` — [2605.08978](https://arxiv.org/abs/2605.08978) | [GitHub](https://github.com/HansenHua/EAPO-ICML26)
  > 针对现有 Agent 推理方法采用无差别探索策略、无法自适应判断何时需要探索的局限，提出探索感知策略优化（EAPO）框架。通过强化学习机制使模型在测试时自适应地决定何时收集环境反馈、何时直接输出答案。实验表明，该方法有效扩展了 Agent 推理的测试时计算规模并提升了复杂任务的解决率。

- **Source or It Didn't Happen: A Multi-Agent Framework for Citation Hallucination Detection** — [2605.08583](https://arxiv.org/abs/2605.08583) | [GitHub](https://github.com/aaFrostnova/CiteTracer)
  > 提出基于多 Agent 协作的引用幻觉检测框架，将引用验证从二元发现/未发现决策重构为可审计的字段级验证流程。多 Agent 分工协作完成文献检索、引文解析和事实核对，显著提升了引用幻觉检测的准确性和可解释性。实验表明该框架在科学文献引用验证任务上优于现有基线方法。

- **SafeHarbor: Hierarchical Memory-Augmented Guardrail for LLM Agent Safety** `[MeM]` — [2605.05704](https://arxiv.org/abs/2605.05704) | [GitHub](https://github.com/ljj-cyber/SafeHarbor)
  > 提出 SafeHarbor 分层记忆增强护栏机制，用于保障大语言模型 Agent 的工具调用安全。通过层次化记忆模块记录和检索历史交互模式，在不过度拒绝合法请求的前提下，有效识别和拦截恶意操纵导致的危险工具执行。实验表明该护栏在安全性与可用性之间取得了更优的平衡。


## 2026年5月15日

- **Achieving Gold-Medal-Level Olympiad Reasoning via Simple and Unified Scaling** `[RL]` `[微调]` — [2605.13301](https://arxiv.org/abs/2605.13301) | [GitHub](https://github.com/Simplified-Reasoning/SU-01)
  > 提出简单统一的奥林匹克级推理扩展方案，通过逆困惑度课程SFT培养严格证明搜索与自检行为，再以两阶段RL（可验证奖励RL到证明级RL）规模化，并结合测试时扩展提升性能。在30B-A3B骨干上仅用340K轨迹和200步RL训练，所得SU-01模型在IMO 2025/USAMO 2026及IPhO 2024/2025上达到金牌水平，支持超100K token长轨迹稳定推理。

- **MemEye: A Visual-Centric Evaluation Framework for Multimodal Agent Memory** `[MeM]` `[VLM]` — [2605.15128](https://arxiv.org/abs/2605.15128) | [GitHub](https://github.com/MinghoKwok/MemEye)
  > 提出以视觉为中心的多模态Agent记忆评估框架MemEye，从证据粒度（场景级到像素级）和使用方式（单证据到演化综合）两个维度评估记忆能力。构建覆盖8个生活场景的基准，通过可答性、捷径抗性、视觉必要性等消融验证门评估13种记忆方法。实验表明现有架构难以保留细粒度视觉细节并推理时序状态变化，揭示了证据路由、时序追踪和细节提取对长期多模态记忆的关键作用。

- **RouteProfile: Elucidating the Design Space of LLM Profiles for Routing** `[无需训练]` — [2605.00180](https://arxiv.org/abs/2605.00180) | [GitHub](https://github.com/ulab-uiuc/RouteProfile)
  > 系统研究LLM路由中profile设计对路由性能的影响，提出四维设计空间RouteProfile，涵盖组织形式、表示类型、聚合深度和学习配置。通过在三种代表性路由器上的系统评估发现：结构化profile持续优于扁平profile；查询级信号比粗粒度域级信号更可靠；在新模型泛化场景下，可训练配置的结构化profile收益最大。该工作将LLM profile设计确立为路由研究的重要方向，推动了更公平的路由系统比较与开发。

- **Long Context Pre-Training with Lighthouse Attention** `[长文本]` — [2605.06554](https://arxiv.org/abs/2605.06554) | [GitHub](https://github.com/ighoshsubho/lighthouse-attention)
  > 提出Lighthouse Attention，一种训练专用的对称选择分层注意力算法，包裹在标准SDPA之外并可在训练末期移除。其核心贡献包括：子二次层次化预处理实现序列自适应压缩与解压；对称压缩策略同时池化QKV并保持从左到右因果性以提升并行度；两阶段训练法，大部分时间用Lighthouse Attention预训练，最后短训恢复全注意力模型。小规模LLM预训练实验表明，该方法在匹配设置下实现更快总训练时间和更低最终损失。

- **FrontierSmith: Synthesizing Open-Ended Coding Problems at Scale** — [2605.14445](https://arxiv.org/abs/2605.14445) | [GitHub](https://github.com/FrontierCS/FrontierSmith)
  > 提出FrontierSmith自动化系统，用于从现有封闭式编程任务迭代演化大规模开放性问题。通过改变问题目标、限制输出和泛化输入生成候选变体，再用定量思路发散度指标筛选能引发求解器真正多样化方法的问题，最后由Agent生成测试用例和验证器。在FrontierCS和ALE-bench上，Qwen3.5-9B与27B训练后分别获得显著分数提升，合成问题使Agent消耗更多轮次和token，接近人工筛选问题的特性。

- **RewardHarness: Self-Evolving Agentic Post-Training** `[API]` — [2605.08703](https://arxiv.org/abs/2605.08703) | [GitHub](https://github.com/TIGER-AI-Lab/RewardHarness)
  > 提出RewardHarness自进化Agent奖励框架，将奖励建模重构为上下文演化而非权重优化。仅需100条偏好演示，Orchestrator从工具库中选择最相关子集，冻结Sub-Agent构建推理链产出偏好判断，再通过与真实偏好对比自动精炼工具库。在图像编辑评估基准上仅用EditReward数据0.05%即达47.4%平均准确率，超越GPT-5达5.3分；作为GRPO微调奖励信号时RL调优模型在ImgEdit-Bench达3.52分。

- **Does Synthetic Layered Design Data Benefit Layered Design Decomposition?** `[VLM]` — [2605.15167](https://arxiv.org/abs/2605.15167) | [GitHub](https://github.com/YangHaolin0526/SynLayers)
  > 探究纯合成分层数据能否改善平面设计分解。基于CLD基线框架构建合成数据集SynLayers，利用视觉语言模型生成文本监督并自动预测边界框作为推理输入。三项关键发现：纯合成数据训练可超越PrismLayersPro等不可扩展替代方案；性能随数据规模增加持续提升，约50K样本后收益饱和；合成数据可平衡控制层数分布，避免真实数据集的层数不平衡。该数据为中心的研究鼓励将合成数据作为分层设计编辑系统的实用基础。

- **BOOKMARKS: Efficient Active Storyline Memory for Role-playing** `[MeM]` — [2605.14169](https://arxiv.org/abs/2605.14169) | [GitHub](https://github.com/KomeijiForce/BOOKMARKS_Koishiday_2026)
  > 提出基于搜索的角色扮演Agent记忆框架BOOKMARKS，主动初始化、维护和更新与当前任务相关的书签片段，替代传统循环摘要导致的细节丢失。书签结构化为storyline特定位置问题的答案，支持概念、行为、状态三种搜索及高效同步方法。相比循环摘要，BOOKMARKS提供主动锚定捕获任务特定细节和被动更新避免不必要计算两大优势。在16部作品的85个角色上显著超越RPA记忆基线，验证了搜索式记忆对角色扮演Agent的有效性。

- **FutureSim: Replaying World Events to Evaluate Adaptive Agents** — [2605.15188](https://arxiv.org/abs/2605.15188) | [GitHub](https://github.com/OpenForecaster/futuresim)
  > 提出FutureSim基准，通过按时间顺序重放真实世界新闻文章构建grounded simulation，评估Agent在知识截止日期之外预测世界事件的能力。在2026年1至3月三个月期间测试前沿Agent，揭示能力明显分层：最佳Agent准确率仅25%，许多Agent的Brier技能分甚至不如不做预测。通过消融实验展示FutureSim为长程测试时适应、搜索、记忆和不确定性推理等新兴研究方向提供真实评估场景，为衡量AI长期开放适应能力奠定基础。

- **LLM-based Detection of Manipulative Political Narratives** `[API]` — [2605.14354](https://arxiv.org/abs/2605.14354) | [GitHub](https://github.com/SinclairSchneider/manipulative_narrative_detection)
  > 提出检测和结构化操纵性政治叙事的计算框架。通过详细few-shot提示结合已记录campaign叙事与合法批评进行区分，由推理模型标注筛选操纵性帖子；随后用UMAP降维和HDBSCAN聚类发现叙事群组；最后由推理模型揭示各群组背后的叙事。该方法独立于预定义类别列表，可发现新叙事集群。应用于超120万条社交媒体帖子，有效识别出41个distinct操纵性叙事集群，为政治话语分析提供可扩展的自动化工具。

- **Ideology Prediction of German Political Texts** — [2605.14352](https://arxiv.org/abs/2605.14352) | [GitHub](https://github.com/SinclairSchneider/german_ideology_prediction)
  > 提出基于Transformer的德国政治文本意识形态预测模型，将政治取向投影到-1到1的连续左右光谱。构建四个语料库（德国联邦议院速记、Wahl-O-Mat决策工具、33家报纸文章、53.5万条议员推文），用两个语料库训练、两个测试以缓解过拟合。DeBERTa-large在域内F1达0.844，X平台外域测试ACC达0.864；Gemma2-2B在报纸外域测试MAE为0.172。研究表明Transformer可识别德国新闻中的政治框架，模型架构和领域数据与模型规模同样影响偏见估计。

- **Boosting Reinforcement Learning with Verifiable Rewards via Randomly Selected Few-Shot Guidance** `[RL]` — [2605.15012](https://arxiv.org/abs/2605.15012) | [GitHub](https://github.com/KaiYan289/FEST)
  > 提出FEST算法，仅随机选取128条SFT演示即可有效引导RLVR训练。发现三个关键组件至关重要：监督信号、on-policy信号和对few-shot SFT数据集的衰减权重以防止多轮训练过拟合。在多个基准上，FEST以数量级更少的SFT数据超越基线，甚至用完整数据集匹配其性能。为提升RLVR在难以生成正确rollout的困难问题上的样本效率提供了简洁实用的方案。


## 2026年5月18日

- **MMSkills: Towards Multimodal Skills for General Visual Agents** `[VLM]` `[MeM]` — [2605.13527](https://arxiv.org/abs/2605.13527) | [GitHub](https://github.com/DeepExperience/MMSkills)
  > 提出 MMSkills 框架，为视觉智能体构建可复用的多模态技能包。每个技能包耦合文本程序、运行时状态卡片和多视角关键帧。通过 agentic 轨迹到技能的生成器从公开交互数据中提取多模态技能，并引入分支加载的多模态技能智能体，在临时分支中检查状态卡片和关键帧。在 GUI 和游戏视觉智能体基准上持续提升前沿和小规模多模态智能体性能。

- **Auditing Agent Harness Safety** `[API]` — [2605.14271](https://arxiv.org/abs/2605.14271) | [GitHub](https://github.com/eric-ai-lab/HarnessAudit)
  > 提出 HarnessAudit 框架，审计 LLM agent 执行轨迹的全程安全性，涵盖边界合规、执行保真度和系统稳定性三个维度。引入 HarnessAudit-Bench 基准，包含 210 个任务覆盖 8 个真实领域。评估发现任务完成度与安全执行不对齐，违规随轨迹长度累积，多 agent 协作显著扩大安全风险面，而 harness 设计决定了安全部署的上限。

- **Nudging Beyond the Comfort Zone: Efficient Strategy-Guided Exploration for RLVR** `[RL]` — [2605.15726](https://arxiv.org/abs/2605.15726) | [GitHub](https://github.com/tally0818/NudgeRL)
  > 提出 NudgeRL 框架，为 RLVR 引入结构化多样性探索。通过 Strategy Nudging 为每次 rollout 注入轻量级策略上下文，无需昂贵 oracle 监督即可产生多样化推理轨迹。统一目标函数将奖励分解为上下文间和上下文内组件，并引入蒸馏目标将发现的行为迁移回基础策略。在 5 个数学基准上超越标准 GRPO 和 oracle 引导基线。

- **PAGER: Bridging the Semantic-Execution Gap in Point-Precise Geometric GUI Control** `[VLM]` `[API]` — [2605.15963](https://arxiv.org/abs/2605.15963) | [GitHub](https://github.com/OpenRaiser/Pager)
  > 提出 PAGER，一个拓扑感知的 GUI agent，解决精确几何构建中的语义-执行鸿沟。将构建分解为依赖结构规划和像素级执行，通过像素接地监督微调建立可执行动作语法，并通过精度对齐的强化学习缓解 rollout 暴露偏差。在 PAGE Bench 上实现 4.1 倍于最强基线的任务成功率，将 GUI 专用智能体的步骤成功率从 9% 提升至 62%。

- **Unlocking Dense Metric Depth Estimation in VLMs** `[VLM]` — [2605.15876](https://arxiv.org/abs/2605.15876) | [GitHub](https://github.com/hanxunyu/DepthVLM)
  > 提出 DepthVLM，将 VLM 转化为原生密集几何预测器。在 LLM 骨干上附加轻量级深度头，在统一的视觉-文本监督范式下通过两阶段调度训练，单次前向传播即可生成全分辨率深度图和语言输出。在室内外统一度量深度基准上显著超越现有 VLM 和领先纯视觉模型，提升复杂 3D 空间推理能力。

- **Steered LLM Activations are Non-Surjective** `[无需训练]` — [2604.09839](https://arxiv.org/abs/2604.09839) | [GitHub](https://github.com/aamixsh/invertsteer)
  > 从理论上证明激活操控会将残差流推离离散提示可达状态流形，几乎必然不存在任何文本提示能复现操控诱导的内部行为。在三个广泛使用的 LLM 上实证验证了该发现，建立了白盒可操控性与黑盒提示之间的形式化分离。警示不应将激活操控的成功简单等同于基于提示的可解释性或脆弱性。

- **Sparse Autoencoders enable Robust and Interpretable Fine-tuning of CLIP models** `[微调]` — [2605.15961](https://arxiv.org/abs/2605.15961) | [GitHub](https://github.com/Fabian-Mor/sae-ft)
  > 提出 SAE-FT，仅作用于视觉表示的鲁棒微调方法。通过稀疏自编码器识别预训练模型中的语义有意义特征，惩罚这些特征的增减以防止灾难性遗忘，使微调过程可解释。在 ImageNet 及其分布偏移基准上匹配或超越 SOTA，且计算高效，无需昂贵的文本引导。

- **Physics-R1: An Audited Olympiad Corpus and Recipe for Visual Physics Reasoning** `[RL]` `[VLM]` — [2605.14040](https://arxiv.org/abs/2605.14040) | [GitHub](https://github.com/shanyang-me/physics-r1-code)
  > 审计多模态物理评估流程，发现训练-测试污染、翻译漂移和 MCQ 饱和三大隐蔽问题。发布 PhysCorp-A 三阶段审计语料库、PhysR1Corp RL 训练池、PhysOlym-A 500 题奥林匹克评估集，以及 Physics-R1 参考训练配方。Physics-R1 在 PhysOlym-A 上从 8.0% 提升至 26.3%，在 PhysReason 上从 23.9% 提升至 39.6%。

- **Known By Their Actions: Fingerprinting LLM Browser Agents via UI Traces** `[API]` — [2605.14786](https://arxiv.org/abs/2605.14786) | [GitHub](https://github.com/KabakaWilliam/known_actions)
  > 证明被动 JavaScript 追踪器可通过 agent 动作和交互时序识别底层 LLM 模型，F1 高达 96%。分类器可跨模型尺寸和族系泛化，仅需少量交互轨迹即可训练，且可在 episode 早期推断身份。注入随机时延可降低分类器性能但无法提供鲁棒保护，重新训练后分类器基本恢复性能，揭示 LLM browser agent 的安全隐患。

- **Hölder Policy Optimisation** `[RL]` — [2605.12058](https://arxiv.org/abs/2605.12058) | [GitHub](https://github.com/YihangChen9/HolderPO)
  > 提出 HölderPO，通过 Hölder 均值统一 token 级概率聚合的广义策略优化框架。通过参数 p 显式调节梯度集中与方差边界之间的权衡，理论上证明大 p 集中梯度放大稀疏学习信号，小 p 严格约束梯度方差。实例化动态退火算法在训练生命周期中渐进调度 p，在数学基准上取得 SOTA 平均 54.9%，相对 GRPO 提升 7.2%。


## 2026年5月19日

- **Lance: Unified Multimodal Modeling by Multi-Task Synergy** `[VLM]` — [2605.18678](https://arxiv.org/abs/2605.18678) | [GitHub](https://github.com/bytedance/Lance)
  > 提出Lance，一种轻量级原生统一多模态模型，支持图像和视频的理解、生成与编辑。模型从头训练，采用双路混合专家架构，在共享交错多模态序列上实现联合上下文学习，并将理解与生成路径解耦。引入模态感知旋转位置编码以缓解异构视觉token间的干扰。实验表明，Lance在图像和视频生成上显著优于现有开源统一模型，同时保持强大的多模态理解能力。

- **OProver: A Unified Framework for Agentic Formal Theorem Proving** — [2605.17283](https://arxiv.org/abs/2605.17283) | [GitHub](https://github.com/multimodal-art-projection/OProver)
  > 提出OProver，一种面向Lean 4的统一agent化形式定理证明框架。失败证明通过检索编译器验证的证明和Lean反馈进行迭代修正。通过继续预训练和迭代后训练优化：每轮运行agent化证明，索引新验证证明到OProofs，使用修复轨迹作为SFT数据，未解决难题用于RL。OProver-32B在MiniF2F上达93.3% Pass@32，在五个基准上取得最佳或次佳表现。

- **Stop When Reasoning Converges: Semantic-Preserving Early Exit for Reasoning Models** `[无需训练]` — [2605.17672](https://arxiv.org/abs/2605.17672) | [GitHub](https://github.com/giovanni-vaccarino/PUMA)
  > 针对大推理模型生成过长思维链导致的过度推理问题，提出PUMA框架，实现语义保持的推理提前退出。现有方法主要依赖答案级信号，可能在模型完成探索前过早触发。PUMA引入推理级语义冗余检测作为补充信号，结合轻量级冗余检测器与答案级验证，在移除冗余延续的同时保持答案准确性和连贯推理前缀。在五个推理模型和五个基准上，PUMA平均减少26.2%的token消耗，同时保持准确率。

- **Measuring Maximum Activations in Open Large Language Models** — [2605.15572](https://arxiv.org/abs/2605.15572) | [GitHub](https://github.com/clx1415926/Max_act_llm)
  > 系统测量现代开源大语言模型中的最大激活幅度，覆盖8个开源家族的27个检查点，包括稠密、MoE、视觉语言和指令微调变体。研究发现全局最大值跨家族差异近四个数量级，Qwen3.5和MoE在10²-10³范围，而Gemma3-27B-it达约7×10⁵；MoE检查点的峰值比同规模稠密模型低14-23.4倍。实验表明最大激活幅度是与模型家族、架构和训练阶段相关的属性，应在低比特部署前进行测量和报告。

- **AstraFlow: Dataflow-Oriented Reinforcement Learning for Agentic LLMs** `[RL]` — [2605.15565](https://arxiv.org/abs/2605.15565) | [GitHub](https://github.com/Infini-AI-Lab/astraflow)
  > 提出AstraFlow，一种数据流导向的强化学习系统，解决agent化LLM的RL训练成本问题。系统将训练器为中心的控制替换为组件抽象，将rollout服务、数据流管理和训练解耦为自治组件，原生支持多策略agent化RL和弹性异构计算。在数学、代码、搜索和AgentBench上评估表明，多策略协作训练中AstraFlow加速2.7倍，同时保持或提升准确率。

- **EndPrompt: Efficient Long-Context Extension via Terminal Anchoring** `[长文本]` `[微调]` — [2605.14589](https://arxiv.org/abs/2605.14589) | [GitHub](https://github.com/clx1415926/EndPrompt)
  > 提出EndPrompt，一种仅需短训练序列实现上下文窗口扩展的方法。核心洞察是暴露模型于长距离位置无需全长度输入：保留原始短上下文为完整首段，附加简短终端提示为第二段并赋予目标长度附近的位置索引。基于RoPE的理论分析表明位置插值对注意力施加平滑约束。在LLaMA上从8K扩展到64K，EndPrompt在RULER平均得分76.03，超越LCEG、LongLoRA和全长度微调，计算量大幅减少。

- **Model-Adaptive Tool Necessity Reveals the Knowing-Doing Gap in LLM Tool Use** — [2605.14038](https://arxiv.org/abs/2605.14038) | [GitHub](https://github.com/chengez/Tool-Cognition-Action)
  > 提出模型自适应的工具必要性定义，基于经验性能评估各模型。在算术和事实问答上对比四个模型的工具必要性与实际调用，发现显著错配（26.5-54.0%和30.8-41.8%）。将工具使用分解为认知和执行两阶段，发现信号虽均可线性解码，但探测方向在驱动下一token的末层处几乎正交。轨迹分析揭示大部分错配集中在认知到行动的转化阶段，揭示LLM工具使用中的「知行差距」。

- **Targeted Neuron Modulation via Contrastive Pair Search** — [2605.12290](https://arxiv.org/abs/2605.12290) | [GitHub](https://github.com/NousResearch/neural-steering)
  > 提出对比神经元归因方法CNA，仅需前向传播即可识别区分有害与良性提示的0.1% MLP神经元，无需梯度或辅助训练。在指令模型中，消融该回路可将越狱基准拒绝率降低超50%，同时保持流畅性。在Llama和Qwen（1B到72B）的匹配基础与指令模型上应用CNA，发现基础模型含类似末层判别结构，但干预仅产生内容偏移而非行为改变，表明神经元级干预可实现高质量行为引导。

- **SafeDiffusion-R1: Online Reward Steering for Safe Diffusion Post-Training** `[扩散模型]` `[RL]` — [2605.18719](https://arxiv.org/abs/2605.18719) | [GitHub](https://github.com/MAXNORM8650/SafeDiffusion-R1)
  > 提出在线RL框架SafeDiffusion-R1，通过GRPO对正负文本提示后训练，解决扩散模型安全内容去除的数据稀缺和灾难性遗忘。引入steering reward机制，利用CLIP嵌入属性将文本表示向安全方向引导。在线策略使模型能从多样化提示学习而不遗忘。实验表明不当内容降至18.07%（对比SD v1.4的48.9%），裸体检测降至15（对比646），提升了GenEval组合生成质量。

- **Geometric Phase Transition Enables Extreme Hippocampal Memory Capacity** `[MeM]` — [2605.17199](https://arxiv.org/abs/2605.17199) | [GitHub](https://github.com/prashantcraju/hippocampal-stability)
  > 揭示卓越空间记忆源于海马群体几何的离散刚性化——从混乱到晶体化集体编码的相变。比较食物缓存山雀与非缓存斑胸草雀，发现缓存海马维持拓扑刚性的「晶体」几何，稳定性更高（Shesha 0.245 vs 0.166），时间相干性近两倍。兴奋性与抑制性神经元形成正交解相关的协同电路。建模表明，拓扑刚性是高保真读出超1000个位置的数学前提，混乱编码在10个位置以下失效，晶体编码具有100倍以上容量优势。

- **SNLP: Layer-Parallel Inference via Structured Newton Corrections** — [2605.17842](https://arxiv.org/abs/2605.17842) | [GitHub](https://github.com/phymhan/nanochat-snlp)
  > 提出结构化牛顿层并行框架SNLP，将Transformer逐层顺序执行转化为可并行的非线性残差方程。用架构诱导的替代动力学替代雅可比矩阵，实现恒等牛顿校正与HC牛顿校正。引入SNLP感知正则化，使少量牛顿迭代近似顺序前向传播。在nanochat规模模型上，SNLP改善层并行兼容性，困惑度降低4.7%-23.4%，0.5B模型推理加速2.3倍，PPL改善6.1%。

- **Symmetry-Compatible Principle for Optimizer Design: Embeddings, LM Heads, SwiGLU MLPs, and MoE Routers** — [2605.18106](https://arxiv.org/abs/2605.18106) | [GitHub](https://github.com/timlautk/equivariant_optimizers)
  > 针对神经网络具有丰富对称性而主流优化器（如AdamW）以坐标方式运行无法尊重参数空间等变结构的问题，提出对称兼容优化器设计原则：梯度更新规则应在权重块的对称群作用下保持等变。为嵌入和LM头矩阵、SwiGLU MLP投影和MoE路由矩阵推导出匹配其对称群的更新规则，包括单侧谱、行范数等。在Qwen3、Gemma 3、OLMoE和gpt-oss预训练中，对称兼容更新一致改善验证损失和训练稳定性。


## 2026年5月20日

- **AutoResearchClaw: Self-Reinforcing Autonomous Research with Human-AI Collaboration** `[API]` — [2605.20025](https://arxiv.org/abs/2605.20025) | [GitHub](https://github.com/aiming-lab/AutoResearchClaw)
  > 提出多智能体自主研究平台AutoResearchClaw，将科研过程建模为迭代循环而非线性管道。通过多Agent协作、人机协同审查与跨轮次经验积累，实现假设生成、实验执行与失败恢复的闭环。系统在多个学科领域展现出持续改进的研究能力，相关代码与配置完全开源。

- **Active Learners as Efficient PRP Rerankers** `[无需训练]` — [2605.14236](https://arxiv.org/abs/2605.14236) | [GitHub](https://github.com/jerecoder/IReranker)
  > 将PRP Pairwise Ranking Prompting重排序重构为从噪声成对比较中进行主动学习的问题。针对传统排序算法在噪声与非传递性判断上的失效，提出基于主动学习的选择策略，在有限调用预算内更可靠地识别top-K结果。方法无需训练，仅通过智能采样提升大语言模型重排序效率与稳定性。

- **OpenComputer: Verifiable Software Worlds for Computer-Use Agents** `[API]` — [2605.19769](https://arxiv.org/abs/2605.19769) | [GitHub](https://github.com/echo0715/OpenComputer)
  > 提出OpenComputer框架，为计算机使用Agent构建可验证的软件世界。集成应用专属状态验证器、自进化验证层、机器可检查的桌面任务合成管道以及评估工具链。通过结构化检查端点与执行反馈提升验证可靠性，支持Agent在真实软件环境中进行可验证的任务执行与自动化评估。

- **GoLongRL: Capability-Oriented Long Context Reinforcement Learning with Multitask Alignment** `[RL]` `[长文本]` — [2605.19577](https://arxiv.org/abs/2605.19577) | [GitHub](https://github.com/xiaoxuanNLP/GoLongRL)
  > 提出GoLongRL，面向长上下文强化学习的开源后训练方案。针对现有方法任务同质化、奖励公式无法反映实际需求的问题，设计能力导向的数据构建策略与多任务对齐机制。通过可验证奖励的强化学习提升长文本理解与推理能力，开源完整数据构造流程与训练代码。

- **Process Rewards with Learned Reliability** `[RL]` — [2605.15529](https://arxiv.org/abs/2605.15529) | [GitHub](https://github.com/JinYuanLi0012/Beta-Binomial-PRM)
  > 提出BetaPRM，一种分布式的过程奖励模型，同时预测步骤级成功概率与该预测的可靠性。针对现有PRM仅输出单点奖励、下游方法无法判断何时应信任预测的问题，利用Beta分布建模不确定性。基于蒙特卡洛估计的步骤监督进行训练，为推理过程提供更可靠的不确定性感知决策信号。

- **EnvFactory: Scaling Tool-Use Agents via Executable Environments Synthesis and Robust RL** `[RL]` `[API]` — [2605.18703](https://arxiv.org/abs/2605.18703) | [GitHub](https://github.com/LARK-AI-Lab/EnvFactory)
  > 提出EnvFactory，通过可执行环境合成与鲁棒强化学习扩展工具使用Agent的能力。针对现有方法依赖昂贵真实API、幻觉严重的模拟器或单轮合成环境的问题，设计自动化的环境生成管道与多轮交互训练框架。支持Agent在多样化合成环境中学习隐式人类推理模式，降低工具使用Agent的训练门槛。

- **ThoughtTrace: Understanding User Thoughts in Real-World LLM Interactions** — [2605.20087](https://arxiv.org/abs/2605.20087) | [GitHub](https://github.com/thoughttrace-project/thoughttrace)
  > 构建ThoughtTrace数据集，首次将真实世界多轮人机对话与用户自报告的思维过程配对，包含超过1000名用户、2000余条对话和10000余条思维标注。分析揭示用户提问动机与对助手回复的反应模式，为理解大语言模型交互中的隐性认知过程提供大规模实证基础，数据集与分析方法完全开源。

- **Semantic Generative Tuning for Unified Multimodal Models** `[VLM]` `[微调]` — [2605.18714](https://arxiv.org/abs/2605.18714) | [GitHub](https://github.com/song2yu/SGT)
  > 提出语义生成微调SGT，解决统一多模态模型中视觉理解与生成表示空间错位的问题。针对现有方法独立优化理解任务和生成任务导致的空间隔离，设计语义级对齐目标，使视觉理解和生成能够相互增强。首次系统研究了生成式微调对统一多模态模型表示对齐与任务迁移的促进作用。

- **PEEK: Context Map as an Orientation Cache for Long-Context LLM Agents** `[长文本]` `[MeM]` — [2605.19932](https://arxiv.org/abs/2605.19932) | [GitHub](https://github.com/zhuohangu/peek)
  > 提出PEEK，一种面向长上下文LLM Agent的方向缓存机制。针对Agent在重复同上下文任务中缺乏可复用方向知识的问题，构建上下文地图来记录上下文结构、组织方式和关键实体信息。通过缓存方向知识避免每次从头阅读长文档，显著提升Agent在长上下文环境中的持续任务执行效率与一致性。

- **Where Does Authorship Signal Emerge in Encoder-Based Language Models?** — [2605.19908](https://arxiv.org/abs/2605.19908) | [GitHub](https://github.com/Madjakul/DeepStylometry)
  > 利用机制可解释性工具分析编码器模型中作者风格信号的涌现位置。发现风格特征在各层均匀分布，性能差距并非来自表示质量，而是源于评分机制对风格特征的提取方式差异。通过因果干预定位风格分类头的关键层，揭示作者归因任务中特征可用与特征利用的分离现象，为风格分析模型设计提供新视角。

- **CopT: Contrastive On-Policy Thinking with Continuous Spaces for General and Agentic Reasoning** `[无需训练]` — [2605.20075](https://arxiv.org/abs/2605.20075) | [GitHub](https://github.com/sdc17/CopT)
  > 提出CopT，一种反转传统思维链顺序的推理框架。针对标准CoT在模型已能识别答案时仍进行冗长表演性推理的问题，设计连续空间中的对比式on-policy思考机制。允许模型在推理过程中动态决定何时停止思考并给出答案，有效减少不必要的token消耗，在通用推理与Agent任务中提升推理效率。

- **Omni-DuplexEval: Evaluating Real-time Duplex Omni-modal Interaction** `[VLM]` — [2605.17360](https://arxiv.org/abs/2605.17360) | [GitHub](https://github.com/OpenBMB/Omni-DuplexEval)
  > 提出Omni-DuplexEval，首个面向实时双工多模态交互的综合评估框架。针对现有视觉语言模型仅在离线设置下评估、无法反映真实世界流式交互需求的问题，设计主动提醒与实时描述两类评估任务及自动评测协议。为开发支持连续流式输入与适时响应的多模态系统提供标准化测评工具与数据集。

- **Why Do Reasoning Models Lose Coverage? The Role of Data and Forks in the Road** `[RL]` `[微调]` — [2605.17026](https://arxiv.org/abs/2605.17026) | [GitHub](https://github.com/psunlpgroup/reasoning_forks)
  > 系统研究推理模型在后训练过程中覆盖率下降的现象。提出路径分叉假设：监督微调训练将模型分布坍缩到高频推理路径，导致对替代路径的覆盖能力降低。通过理论分析与大规模实验验证数据分布与模型覆盖率的关系，为设计保持多样性的推理训练策略提供深刻洞见，开源完整实验代码。

- **Bug or Feature^2: Weight Drift, Activation Sparsity, and Spikes** — [2605.17659](https://arxiv.org/abs/2605.17659) | [GitHub](https://github.com/On-Point-RND/BugOrFeature)
  > 识别并分析现代神经网络中的负权重漂移现象，证明MSE与交叉熵损失在初始化时会对正预激活产生非负梯度期望，驱动下游权重趋向负值。揭示正偏置激活函数与标准损失交互导致的训练动力学问题，分析权重漂移与激活稀疏性、尖峰现象的深层关联，为神经网络架构设计与训练稳定性提供理论指导。

- **Base Models Look Human To AI Detectors** `[无需训练]` `[API]` — [2605.19516](https://arxiv.org/abs/2605.19516) | [GitHub](https://github.com/YixuanEvenXu/humanization-by-iterative-paraphrasing)
  > 发现基础模型生成的文本在商业AI检测器上常被判定为人类创作，而指令微调模型则不然。基于此观察提出Humanization by Iterative Paraphrasing，通过迭代改写框架将AI生成文本转化为检测器难以识别的人类风格文本。方法无需训练模型，仅通过API调用实现文本去机器化，为AI文本检测鲁棒性研究提供新视角。

- **S-Bus: Automatic Read-Set Reconstruction for Multi-Agent LLM State Coordination** `[API]` — [2605.17076](https://arxiv.org/abs/2605.17076) | [GitHub](https://github.com/sajjadanwar0/sbus)
  > 提出S-Bus，一种用于多Agent LLM状态协调的HTTP中间件。针对并发Agent共享可变自然语言状态时产生的结构性竞态条件，设计基于DeliveryLog的自动读集重建机制。通过服务器端记录各Agent的HTTP GET操作日志，在提交时自动检测并解决写冲突与跨分片脏读问题，保障多Agent协作的一致性。

- **Delta Attention Residuals** — [2605.18855](https://arxiv.org/abs/2605.18855) | [GitHub](https://github.com/wdlctc/delta-attention-residuals-code)
  > 提出Delta Attention Residuals，解决标准Attention Residuals中的路由崩溃问题。发现深层网络中注意力权重因冗余的累积隐藏状态而趋于均匀分布，导致跨层路由失效。通过仅关注层间增量变化而非完整隐藏状态，恢复注意力权重的对比度，使深层模型能够有效选择信息丰富的历史层输出，提升深层网络性能。

- **optimize_anything: A Universal API for Optimizing any Text Parameter** `[API]` `[无需训练]` — [2605.19633](https://arxiv.org/abs/2605.19633) | [GitHub](https://github.com/gepa-ai/gepa)
  > 提出通用文本参数优化系统，将跨领域优化问题统一为改进由评分函数评估的文本产物。支持单任务搜索、多任务迁移与零样本泛化，在Agent架构发现等六个不同任务上达到或超越专用工具性能。系统无需领域特定训练，仅通过大语言模型API调用实现通用优化，代码完全开源。

- **When Vision Speaks for Sound** `[VLM]` — [2605.16403](https://arxiv.org/abs/2605.16403) | [GitHub](https://github.com/rakanWen/wvs-code)
  > 揭示视频多模态大语言模型中存在的音频视觉Clever Hans效应：模型依赖视觉线索推断或幻觉声学信息，而非真正验证音频流。该现象在开源与闭源先进模型中普遍存在。通过系统分析表征模型的虚假音频理解机制，指出当前多模态模型在音视频联合推理中的根本性缺陷，为改进音视频融合建模提供方向。

- **Context Memorization for Efficient Long Context Generation** `[长文本]` — [2605.18226](https://arxiv.org/abs/2605.18226) | [GitHub](https://github.com/yasu0001/AttentionMemory)
  > 提出上下文记忆机制，解决前缀增强推理中前缀影响力衰减与注意力计算随前缀长度线性增长的问题。通过将长前缀压缩为可复用的记忆表示，在保持前缀控制效果的同时降低推理计算开销。方法适用于需要长条件前缀控制生成行为的现代大语言模型应用场景，有效提升长上下文生成效率。


## 2026年5月21日

- **HRM-Text: Efficient Pretraining Beyond Scaling** — [2605.20613](https://arxiv.org/abs/2605.20613) | [GitHub](https://github.com/sapientinc/HRM-Text)
  > 受生物系统多时间尺度处理启发，提出用分层循环模型（HRM）替代标准 Transformer，将计算解耦为慢速战略层与快速执行层。引入 MagicNorm 和 warmup deep credit assignment 稳定深度循环语言建模，并改用指令-响应对与任务完成目标进行训练，替代传统原始文本预训练。1B 参数模型在仅 40B token 和 1500 美元预算下从零训练，达到 MMLU 60.7%、ARC-C 81.9%、DROP 82.2%、GSM8K 84.5% 与 MATH 56.2%。以 100~900 倍更少的训练 token 和 96~432 倍更低计算量，性能媲美 2-7B 开源模型，证明架构与目标联合设计可大幅降低预训练计算门槛。

- **You Only Need Minimal RLVR Training: Extrapolating LLMs via Rank-1 Trajectories** `[RL]` — [2605.21468](https://arxiv.org/abs/2605.21468) | [GitHub](https://github.com/weizhepei/RELEX)
  > 揭示 RLVR 权重轨迹具有极低秩且高度可预测的几何特性，发现下游性能增益主要可被参数变化的秩-1 近似所捕获，且该投影幅值随训练步数近线性演化。据此提出 RELEX 方法，从短观察窗口估计秩-1 子空间，通过线性回归外推未来检查点，无需任何学习模型。在 Qwen2.5-Math-1.5B、Qwen3-4B-Base 和 Qwen3-8B-Base 上，仅用 15% 训练步数即可匹配或超越完整 RLVR 性能，且可零成本外推至 10~20 倍观察窗口。消融分析证实其极简充分性，成功源于秩-1 投影的「去噪」效应。

- **RiT: Vanilla Diffusion Transformers Suffice in Representation Space** `[扩散模型]` — [2605.21981](https://arxiv.org/abs/2605.21981) | [GitHub](https://github.com/lezhang7/RiT)
  > 探索在预训练表示空间中进行 flow matching 的优势，沿四个几何轴对比像素、SD-VAE 与 DINOv2 特征，发现 DINOv2 具有更高有效秩、更好协方差条件数、更低峰度与更低流形插值误差等有利统计性质。提出 Representation Image Transformer（RiT），直接在冻结 DINOv2 特征上以 x-prediction 训练朴素扩散 Transformer，辅以维度感知噪声调度与联合 CLS-patch 建模。在 ImageNet 256×256 上达到 FID 1.45（无引导）和 1.14（CFG），参数比 DiT 少 19%。5 步 Heun 求解即可达 FID 2.0，无需蒸馏或一致性训练。

- **The Unlearnability Phenomenon in RLVR for Language Models** `[RL]` — [2605.16787](https://arxiv.org/abs/2605.16787) | [GitHub](https://github.com/yulinchen99/unlearnability-rlvr)
  > 首次系统揭示 RLVR 训练中存在的「不可学习性」现象：即使存在正确 rollout，部分难题仍始终无法被模型学会。通过跨样本梯度分析证明，不可学习样本存在根本性表征缺陷，表现为与其余样本梯度相似度极低、推理模式不可泛化。进一步发现数据增强无法改善梯度相似性，表明表征缺陷在 RL 框架下难以缓解。现有优化与采样技术均无法解决该问题。该研究为当前 RL 推理方法的根本局限性提供了重要洞察，对理解 RLVR 学习动态与优化训练数据选择具有深远意义。

- **TIDE: Efficient and Lossless MoE Diffusion LLM Inference with I/O-aware Expert Offload** `[扩散模型]` — [2605.20179](https://arxiv.org/abs/2605.20179) | [GitHub](https://github.com/ims-kdks/TIDE)
  > 针对 MoE 架构扩散大语言模型在资源受限设备上的部署挑战，提出 TIDE 无损推理系统。利用扩散块内专家激活的时间稳定性，引入基于区间的专家刷新策略，以 I/O 感知方式动态更新专家放置。将推理调度建模为数学规划问题，求解最小化 I/O 流量与 CPU 计算的最优刷新区间。TIDE 为无需任何模型重训练的「免费午餐」式加速。在单 GPU-CPU 系统上，相比基线实现 LLaDA2.0-mini 1.4 倍与 LLaDA2.0-flash 1.5 倍吞吐提升，为 dLLM 边缘部署提供了高效可行方案。

- **Safety Alignment as Continual Learning: Mitigating the Alignment Tax via Orthogonal Gradient Projection** — [2602.07892](https://arxiv.org/abs/2602.07892) | [GitHub](https://github.com/SunGL001/OGPSA)
  > 从持续学习视角研究 LLM 安全后训练中的对齐税问题，提出正交梯度投影安全对齐方法 OGPSA。通过在小规模通用能力数据上估计低秩参考子空间，从每个安全梯度中移除位于该子空间内的分量，在保留通用能力的同时实现最陡局部安全下降。兼容标准 SFT、DPO 及顺序 SFT→DPO 后训练流程，无需大规模回放数据。在 Qwen2.5-7B-Instruct 上平均性能增益从 33.98% 提升至 42.74%，Llama3.1-8B-Instruct 上从 19.74% 提升至 32.98%，显著改善了安全与效用之间的帕累托权衡。


## 2026年5月22日

- **DelTA: Discriminative Token Credit Assignment for Reinforcement Learning from Verifiable Rewards** `[RL]` — [2605.21467](https://arxiv.org/abs/2605.21467) | [GitHub](https://github.com/RUCBM/DelTA)
  > 提出判别式视角理解RLVR的token-level更新机制，揭示策略梯度更新方向可视为对token梯度向量的线性判别器，从而精确解释哪些token获得信用分配以及分配强度。通过理论分析和实验验证，为RLVR训练中的token credit assignment提供了新的理解框架，并据此设计更高效的训练策略。

- **Perception or Prejudice: Can MLLMs Go Beyond First Impressions of Personality?** `[VLM]` — [2605.22109](https://arxiv.org/abs/2605.22109) | [GitHub](https://github.com/kkkcx/MM-OCEAN)
  > 针对MLLM人格感知能力的评估空白，提出Grounded Personality Reasoning（GPR）任务，要求模型基于行为理解而非表面模式匹配来推断人格特质。构建新的评估框架与数据集，系统探究MLLM是否能超越第一印象进行深度人格推理，推动多模态模型在人格感知领域的发展。

- **Spreadsheet-RL: Advancing Large Language Model Agents on Realistic Spreadsheet Tasks via Reinforcement Learning** `[RL]` — [2605.22642](https://arxiv.org/abs/2605.22642) | [GitHub](https://github.com/Spreadsheet-RL/Spreadsheet-RL)
  > 提出基于强化学习的电子表格智能体训练框架Spreadsheet-RL，结合多轮电子表格交互、原生工具调用、沙箱代码执行和基于最终工作簿重新计算的结果奖励，在真实Microsoft Excel环境中端到端训练LLM agent。发布Spreadsheet-RL-4B模型检查点，显著提升复杂表格任务的处理能力。

- **Gated DeltaNet-2: Decoupling Erase and Write in Linear Attention** — [2605.22791](https://arxiv.org/abs/2605.22791) | [GitHub](https://github.com/NVlabs/GatedDeltaNet-2)
  > 在线性注意力架构中解耦擦除与写入操作，通过独立的门控机制分别控制记忆衰减和新信息写入，从根本上解决Delta-rule模型中单门控同时处理两者导致的记忆干扰与关联混淆问题。在保持线性复杂度优势的同时，显著提升记忆编辑精度和长序列建模能力。

- **Unsupervised Process Reward Models** `[RL]` — [2605.10158](https://arxiv.org/abs/2605.10158) | [GitHub](https://github.com/CJReinforce/PURE)
  > 提出无监督过程奖励模型（uPRM）训练方法，突破PRM必须依赖人工逐步标注或最终答案验证的瓶颈，仅通过自监督信号即可训练提供细粒度步骤级监督的过程奖励模型。大幅降低了PRM的部署门槛和标注成本，使过程奖励模型能够在更大规模上应用于LLM推理优化。

- **Maestro: Reinforcement Learning to Orchestrate Hierarchical Model-Skill Ensembles** `[RL]` — [2605.22177](https://arxiv.org/abs/2605.22177) | [GitHub](https://github.com/jinyangwu/Maestro)
  > 提出层次化模型-技能集成的强化学习编排框架Maestro，通过RL动态调度不同LLM和模块化技能的组合策略，突破现有框架依赖单一模型和固定逻辑调用的性能瓶颈。在多领域复杂任务中充分利用不同模型的互补优势，实现更高效的agent协作与下游任务性能提升。

- **ClinSeekAgent: Automating Multimodal Evidence Seeking for Agentic Clinical Reasoning** `[API]` — [2605.20176](https://arxiv.org/abs/2605.20176) | [GitHub](https://github.com/UCSC-VLAA/ClinSeekAgent)
  > 提出面向临床推理的动态多模态证据搜寻智能体框架ClinSeekAgent，改变传统临床AI被动接收预处理证据的模式，使agent能够主动规划搜寻策略、迭代检索并综合异构多模态数据源。针对真实临床工作流设计，为agentic临床决策支持系统提供可扩展的技术基础。

- **Efficient Agentic Reasoning Through Self-Regulated Simulative Planning** `[API]` — [2605.22138](https://arxiv.org/abs/2605.22138) | [GitHub](https://github.com/sailing-lab/sr2am-self-regulated-planning)
  > 提出自调节模拟规划机制SR2AM，将agent决策过程分解为规划存在性、规划结构和规划范围三个独立控制系统，显式决定何时以及如何规划。有效解决端到端训练agent中推理长度膨胀而准确率不升的核心问题，在保持推理精度的同时显著降低token消耗，提升agent推理效率。

- **I didn't Make the Micro Decisions: Measuring, Inducing, and Exposing Goal-Level AI Contributions in Collaboration** `[API]` — [2605.21363](https://arxiv.org/abs/2605.21363) | [GitHub](https://github.com/rladmstn1714/CoTrace)
  > 提出目标层级的归因框架CoTrace，将显式目标分解为可验证需求并追踪人机协作中AI对目标形成的全过程贡献。突破现有方法仅关注最终产出而忽略目标共同塑造过程的局限，实现从目标层面系统度量、诱导和暴露AI在协作中的真实贡献，帮助用户校准对AI的依赖程度。

- **Lean Refactor: Multi-Objective Controllable Proof Optimization via Agentic Strategy Search** `[API]` — [2605.20244](https://arxiv.org/abs/2605.20244) | [GitHub](https://github.com/oOo0oOo/lean-lsp-mcp)
  > 提出检索增强的智能体框架Lean Refactor，用于Lean形式化证明的多目标可控重构，同时优化证明长度、编译成本和版本兼容性三个常相互冲突的目标。有效解决LLM生成证明冗长且脆弱的问题，通过策略搜索实现即插即用的证明优化，并保证重构后的证明在不同库版本间的鲁棒性。


## 2026年5月25日

- **SkillOpt: Executive Strategy for Self-Evolving Agent Skills** `[API]` — [2605.23904](https://arxiv.org/abs/2605.23904) | [GitHub](https://github.com/microsoft/SkillOpt)
  > 提出 SkillOpt，首个系统化的可控文本空间 Agent 技能优化器，将技能视为冻结 Agent 的外部状态进行训练。通过独立优化器模型将评分后的 rollout 转化为对技能文档的增删改编辑，仅在验证分数严格提升时才接受。引入文本学习率预算、拒绝编辑缓冲区和 epoch 级慢更新机制保证训练稳定，部署时零推理开销。在 6 个 benchmark、7 个目标模型和 3 种执行环境的 52 个评估单元上均取得最优或持平，在 GPT-5.5 上平均提升 23.5 个百分点。

- **Lens: Rethinking Training Efficiency for Foundational Text-to-Image Models** `[扩散模型]` — [2605.21573](https://arxiv.org/abs/2605.21573) | [GitHub](https://github.com/microsoft/Lens)
  > 提出 38 亿参数的文本到图像模型 Lens，在多个 benchmark 上达到甚至超越 60 亿参数以上 SOTA 模型的性能，训练计算量仅为 Z-Image 的 19.3%。通过 8 亿条 GPT-4.1 生成的密集标注图像-文本对训练，每批次融合多分辨率多宽高比图像以扩大有效视觉覆盖；采用语义 VAE 和强语言编码器加速收敛并支持多语言泛化。预训练后通过 RL、reasoner 模块和蒸馏加速实现 4 步推理，在单张 H100 上生成 1024² 图像仅需 3.15 秒。

- **SciAtlas: A Large-Scale Knowledge Graph for Automated Scientific Research** — [2605.22878](https://arxiv.org/abs/2605.22878) | [GitHub](https://github.com/zjunlp/SciAtlas)
  > 构建大规模多学科异构学术资源知识图谱 SciAtlas，整合超过 4300 万篇论文、1.57 亿实体和 30 亿三元组，为 AI Agent 提供结构化拓扑认知底图以打破学科壁垒。提出神经符号检索算法，通过三路协同召回和图重排序实现从简单语义匹配到确定性关联发现的转变。支持文献综述、自动研究趋势综合、创意定位和学术轨迹探索等应用，可作为赋能自动科研全链路的「认知地图」，显著降低推理成本。

- **From Raw Experience to Skill Consumption: A Systematic Study of Model-Generated Agent Skills** — [2605.23899](https://arxiv.org/abs/2605.23899) | [GitHub](https://github.com/microsoft/SkillLens)
  > 对模型生成 Agent 技能进行系统性研究，覆盖从原始经验到技能消费的完整生命周期。分析领域级和模型生成技能的提取、验证与复用机制，揭示当前技能提取方法在规模化应用中的关键瓶颈。通过大规模实验对比不同技能生成策略在多个任务域上的效果，提出提升技能质量和可迁移性的最佳实践，为构建可自我提升的语言 Agent 提供理论和实证基础。

- **RankE: End-to-End Post-Training for Discrete Text-to-Image Generation with Decoder Co-Evolution** `[扩散模型]` — [2605.21195](https://arxiv.org/abs/2605.21195) | [GitHub](https://github.com/syjmelody/RankE)
  > 针对离散自回归文本到图像模型后训练中仅优化策略而冻结 VQ 解码器导致的潜在协变量偏移问题，提出 RankE 端到端后训练方法。通过解码器协同进化机制，使策略和 VQ 解码器同步优化，消除 token 分布漂移带来的对齐瓶颈。实验表明，该方法显著提升离散 T2I 模型的图像质量与文本对齐度，为自回归图像生成模型的后训练提供了新范式。

- **ETCHR: Editing To Clarify and Harness Reasoning** `[VLM]` `[无需训练]` — [2605.23897](https://arxiv.org/abs/2605.23897) | [GitHub](https://github.com/InternLM/ETCHR)
  > 提出 ETCHR，一种通过图像编辑辅助多模态推理的新范式。针对纯文本思维链在需要细粒度空间推理或视角转换任务中的瓶颈，将专用图像编辑模型与视觉理解模型解耦，利用编辑后的中间图像引导推理过程，避免统一多模态方法产生的噪声中间结果。在多个视觉推理基准上验证了该方法的有效性，为「以图推理」提供了更灵活可控的实现路径。

- **From Seeing to Thinking: Decoupling Perception and Reasoning Improves Post-Training of Vision-Language Models** `[VLM]` `[微调]` — [2605.20177](https://arxiv.org/abs/2605.20177) | [GitHub](https://github.com/UCSC-VLAA/VLM-CapCurriculum)
  > 提出将视觉语言模型的感知与推理能力解耦的后训练框架，系统研究二者在 VLM 后训练中的相互作用。将能力分解为视觉感知、视觉推理和文本推理三个独立训练阶段，每个阶段使用专门设计的训练数据和课程学习策略。实验表明，视觉任务性能主要受限于感知能力而非推理本身，通过针对性强化视觉感知阶段可显著提升 VLM 在复杂视觉任务上的表现。

- **Good Token Hunting: A Hitchhiker's Guide to Token Selection for Visual Geometry Transformers** — [2605.23892](https://arxiv.org/abs/2605.23892) | [GitHub](https://github.com/zsh2000/gotohunt)
  > 提出 Good Token Hunting 策略，通过限制视觉几何 Transformer 中每个查询关注的 key/value token 数量，解决全局注意力导致计算量随输入序列长度二次增长的问题。该方法简单通用，可即插即用地应用于多种多视图 3D 重建的视觉几何 Transformer 架构，在保持重建精度的同时显著降低计算开销，提升模型的可扩展性和推理效率。

- **The Illusion of Reasoning: Exposing Evasive Data Contamination in LLMs via Zero-CoT Truncation** — [2605.21856](https://arxiv.org/abs/2605.21856) | [GitHub](https://github.com/Yifan-Lan/zero-cot-probe)
  > 提出 Zero-CoT Truncation 方法，用于检测大型语言模型中隐蔽的间接数据污染。针对恶意发布者通过改写 benchmark 数据等规避策略人为提升排行榜性能的问题，利用零样本思维链截断来暴露模型对训练数据的记忆而非真正推理能力。实验表明该方法能有效识别多种隐蔽污染形式，为维护 LLM 推理能力评估的公平性和客观性提供了可靠工具。

- **Equilibrium Reasoners: Learning Attractors Enables Scalable Reasoning** `[无需训练]` — [2605.21488](https://arxiv.org/abs/2605.21488) | [GitHub](https://github.com/locuslab/eqr)
  > 提出 Equilibrium Reasoners，一种通过学习任务条件吸引子实现可扩展测试时推理的新范式。将通用推理形式化为潜动态系统的稳定不动点学习，使模型在测试时通过迭代更新潜状态收敛到有效解。理论分析和实验表明，该方法能够有效泛化到未见过的推理模式，为理解迭代推理模型的内部机制提供了新的动力学视角，并在多个推理基准上验证了可扩展性优势。


## 2026年5月26日

- **Foundation Protocol: A Coordination Layer for Agentic Society** — [2605.23218](https://arxiv.org/abs/2605.23218) | [GitHub](https://github.com/FoundationAgents/foundation-protocol)
  > 针对自主智能体规模扩展中的协调瓶颈，提出 Foundation Protocol（FP），一种面向人机社会的图优先协调层。FP 将智能体、工具、资源、人类、机构等异构实体统一为图结构，支持原生多方组织与事件驱动协作，并提供计量、收据、结算等经济原语。设计上采用桥接现有协议的策略，可在降低集成与治理开销的同时实现渐进式采用，使协调本身成为开放、多元且可治理的人机社会共享基础设施。

- **ThriftAttention: Selective Mixed Precision for Long-Context FP4 Attention** `[长文本]` — [2605.23081](https://arxiv.org/abs/2605.23081) | [GitHub](https://github.com/joesharratt1229/ThriftAttention)
  > 针对长上下文 FP4 注意力的质量退化，提出 ThriftAttention 低比特注意力变体。核心发现是量化误差对注意力输出的影响高度非均匀，关键查询-键交互块集中了主要功能误差。方法分两阶段：启发式筛选少量重要块以 FP16 计算，其余以 FP4 并通过在线 softmax 合并。实验表明仅 5% FP16 块即可平均恢复 89.1% 的 FP4-to-FP16 性能差距，优势随序列长度增长。

- **QUEST: Training Frontier Deep Research Agents with Fully Synthetic Tasks** — [2605.24218](https://arxiv.org/abs/2605.24218) | [GitHub](https://github.com/OSU-NLP-Group/QUEST)
  > 发布 QUEST 系列开放深度研究智能体（2B 至 35B），通过可验证奖励的合成任务训练实现通用长程搜索。训练融合中期训练、SFT 和 RL，核心是基于统一评分树的数据合成流水线，可自动生成带可验证奖励的训练数据。内置上下文管理机制支持长程推理。仅用 8K 合成任务，QUEST 在八个深度研究基准上接近或超越前沿闭源智能体，为近期开放权重智能体中综合最佳。

- **Your Embedding Model is SMARTer Than You Think** — [2605.24938](https://arxiv.org/abs/2605.24938) | [GitHub](https://github.com/HanSolo9682/SMART)
  > 提出 SMART 框架，解锁单向量嵌入模型的潜在多向量检索能力。研究发现标准对比学习通过梯度流隐式塑造了前序隐藏状态的检索几何。SMART 在推理时对冻结隐藏状态执行迟交互，作为即插即用增强方案，在多模态上持续提升检索效果，甚至改进 MMEB-V2 SOTA。轻量级后训练节省算力，在视觉文档检索上使单向量模型超越 SOTA 多向量对手。

- **Anticipate and Learn: Unleashing Idle-Time Compute in Proactive Agents** — [2605.25971](https://arxiv.org/abs/2605.25971) | [GitHub](https://github.com/AgentACE-AI/ProAct)
  > 提出 ProAct 主动式智能体架构，突破仅在显式提示后才响应的被动范式。利用交互间空闲时间，通过分析对话历史与持久记忆预测用户即将到来的需求并迭代获取信息。构建 ProActEval 基准含 40 领域 200 场景。实验表明 ProAct 加速任务完成（减少 14.8% 轮次）、降低用户工作量 11.7%、减少幻觉率 28.1%，并在 MemBench 达到 SOTA 反思准确率。

- **MemForest: An Efficient Agent Memory System with Hierarchical Temporal Indexing** `[MeM]` — [2605.23986](https://arxiv.org/abs/2605.23986) | [GitHub](https://github.com/Concyclics/MemForest)
  > 提出 MemForest 智能体记忆框架，将记忆构建重新建模为写高效的时序数据管理问题。通过并行分块提取打破顺序更新瓶颈，解耦为并发独立操作。引入 MemTree 层次时序索引，以时序树组织记忆，将全状态重写替换为局部节点更新，仅影响相关树路径。在 LongMemEval-S 和 LoCoMo 基准上达到最佳整体性能（79.8% pass@1），记忆构建吞吐量约为 SOTA 的 6 倍。

- **CUA-Gym: Scaling Verifiable Training Environments and Tasks for Computer-Use Agents** — [2605.25624](https://arxiv.org/abs/2605.25624) | [GitHub](https://github.com/xlang-ai/CUA-Gym)
  > 提出 CUA-Gym 流水线协同生成计算机使用智能体的任务、环境与奖励函数，解决 RLVR 数据稀缺。Generator 构建环境状态，Discriminator 编写奖励函数，Orchestrator 驱动迭代过滤。构建 CUA-Gym-Hub 模拟 Web 套件。基于 32K 元组训练，模型在 OSWorld-Verified 上超越同规模开源 CUA，展现良好的数据规模与环境多样性扩展性。

- **Towards Customized Multimodal Role-Play** `[VLM]` `[微调]` — [2605.08129](https://arxiv.org/abs/2605.08129) | [GitHub](https://github.com/Tangc03/UniCharacter)
  > 提出定制化多模态角色扮演（CMRP）新任务，构建 RoleScape-20 数据集含 20 个角色。设计 UniCharacter 两阶段框架：统一监督微调与角色专属 GRPO。仅需 10 张图像及交互示例，模型即可习得目标角色，在文本与图像中保持连贯人格、风格与视觉身份。在 RoleScape-20 上显著超越先前方法，消融验证了跨模态一致性与少样本定制策略。

- **Injecting Image Guidance into Text-Conditioned Diffusion Models at Inference** `[扩散模型]` — [2605.25191](https://arxiv.org/abs/2605.25191) | [GitHub](https://github.com/thijmennijdam/stable-diffusion-v2)
  > 提出 Visual Concept Fusion（VCF），首次实现无需概念专属训练即可在推理时向文本扩散模型注入视觉引导。VCF 通过 CLIP 图像特征与文本嵌入空间对齐实现视觉概念注入，包含轻量对齐器、融合策略与可选 Prompt-Noise Optimization（PNO）模块。实验表明 VCF 成功迁移参考图像的风格、构图与色调，同时保持文本遵循性，在参考保真度上超越基线。

- **SEAL: Synergistic Co-Evolution of Agents and Learning Environments** — [2605.24426](https://arxiv.org/abs/2605.24426) | [GitHub](https://github.com/yihaohu0118/SEAL)
  > 提出 SEAL 闭环协同进化框架，针对工具使用智能体同时适应策略与学习环境的结构性缺口。收集可执行验证下的在线轨迹，将失败 rollout 诊断为轮次级失败标签，并以此为共享信号驱动环境端适应与模型端策略优化。环境通过暴露更清晰工具线索与恢复反馈进化学习界面，策略通过诊断引导的优势重加权更新。仅 400 样本即带来 +8.25 至 +26.25 平均提升，并展现正向分布外迁移。

- **Reinforcing Few-step Generators via Reward-Tilted Distribution Matching** `[RL]` `[扩散模型]` — [2605.26108](https://arxiv.org/abs/2605.26108) | [GitHub](https://github.com/Harahan/RTDMD)
  > 提出 RTDMD 统一分布匹配蒸馏与奖励引导 RL 以对齐少步流生成器。理论表明最小化到奖励倾斜教师分布的 KL 散度分解为分布匹配与奖励最大化两项。第一阶段 AC-DMD 执行子区间分布匹配并以一致性正则增强假分数；第二阶段推导混合策略梯度，结合 GRPO 与确定性最终步直接奖励反向传播，引入 SubGRPO 降低方差。在 SD3、SD3.5 和 FLUX.2 上仅用 4 步刷新 SOTA。

- **Faithfulness Metrics Don't Measure Faithfulness: A Meta-Evaluation with Ground Truth** — [2605.25052](https://arxiv.org/abs/2605.25052) | [GitHub](https://github.com/yoavgur/BonaFide)
  > 构建首个带真实标签的思维链忠实度元评估基准 BonaFide，含 3,066 条标注 CoT 横跨 13 任务与 10 模型。通过设计输出揭示中间计算过程的自动标注流水线获得真实标签。系统评估显示多数忠实度指标接近随机，存在强偏差且在长 CoT 上退化。最佳指标 AUROC 仅 0.70（CoT 级）与 0.59（步骤级），且均无法跨设置迁移。结果暴露当前评估根本性缺陷。

- **Decoupling Communication from Policy: Robust MARL under Bandwidth Constraints** `[RL]` — [2605.21085](https://arxiv.org/abs/2605.21085) | [GitHub](https://github.com/alexicanesse/Decoupling-Communication-from-Policy-Robust-MARL-under-Bandwidth-Constraints)
  > 针对带宽受限场景下 MARL 的通信瓶颈，提出 β 归一化带宽预算统一稀疏性、通信轮次与消息维度约束，并设计 SLIM 架构将通信通路与策略潜在表示解耦。该设计可在隔离带宽效应与策略容量效应的同时受益于步内通信。在多个部分可观测 MARL 基准上达到 SOTA，在通信受限下表现强扩展性与鲁棒性，带宽缩减时仅产生边际性能退化。

- **ClaimDiff-RL: Fine-Grained Caption Reinforcement Learning through Visual Claim Comparison** `[RL]` `[VLM]` — [2605.20278](https://arxiv.org/abs/2605.20278) | [GitHub](https://github.com/ltl3A87/ClaimDiff-RL)
  > 提出 ClaimDiff-RL 细粒度图像描述 RL 框架，以视觉声明差异作为奖励单元解决序列级奖励粒度不足。多模态裁判枚举视觉锚定差异，逐条验证真实性，分配开放词汇错误类型与严重程度。这使幻觉声明与遗漏显著事实分别可测且可调。实验表明 ClaimDiff-RL 暴露并平衡忠实度与覆盖率权衡，在 160 图人工标注诊断基准及公开基准上超越 Gemini-3-Pro-Preview。

- **Decoding the Critique Mechanism in Large Reasoning Models** — [2603.16331](https://arxiv.org/abs/2603.16331) | [GitHub](https://github.com/mail-research/lrm-critique-vectors)
  > 系统研究大型推理模型的自我纠错机制，通过在中间推理步骤插入算术错误发现：即使错误在思维链中传播且无言语化修正，模型仍能得出正确答案。这一现象暗示存在内部错误检测机制，称之为隐藏批判能力。通过特征空间分析识别出高可解释性的批判向量。跨多尺度与多模型实验表明，用该向量引导潜在表征可提升错误检测能力，并零成本增强测试时扩展性能。

## 2026年5月27日

- **MobileGym: A Verifiable and Highly Parallel Simulation Platform for Mobile GUI Agent Research** — [2605.26114](https://arxiv.org/abs/2605.26114) | [GitHub](https://github.com/Purewhiter/mobilegym)
  > 提出 MobileGym，一个基于浏览器的轻量化移动设备仿真环境，支持日常应用交互的高保真模拟。通过结构化 JSON 状态实现可验证的结果判定，支持低成本并行 rollout 实现在线强化学习训练。该环境可捕获、配置、分叉和比较完整的应用状态，为移动 GUI Agent 研究提供可扩展的评估与训练基础设施。

- **Share More, Search Less: Collaborative Parallel Thinking for Efficient Test-Time Scaling** `[无需训练]` — [2605.27030](https://arxiv.org/abs/2605.27030) | [GitHub](https://github.com/WangXinglin/CPT)
  > 提出协作并行思考（CPT）框架，解决测试时扩展中分支间信息隔离导致的冗余探索问题。通过让并行搜索分支实时共享中间发现，避免重复搜索已探索区域，显著降低推理计算开销。实验表明该方法在保持准确率的同时减少搜索步数，为高效测试时计算分配提供了新的协作范式。

- **LLaVA-OneVision-2: Towards Next-Generation Perceptual Intelligence** `[VLM]` — [2605.25979](https://arxiv.org/abs/2605.25979) | [GitHub](https://github.com/EvolvingLMMs-Lab/LLaVA-OneVision-2)
  > 推出 LLaVA-OneVision-2，基于原生 OneVision-Encoder 构建的新一代视觉语言模型。引入 Windowed Attention 实现高效局部计算并保持原生分辨率，核心创新为 codec-stream tokenization，将压缩视频视为连续比特流并根据比特成本动态自适应分配视觉 token。在多项多模态基准测试中取得领先性能。

- **JLT: Clean-Latent Prediction in Latent Diffusion Transformers** `[扩散模型]` — [2605.27102](https://arxiv.org/abs/2605.27102) | [GitHub](https://github.com/akatsuki-neo/JLT)
  > 探索 clean-data prediction 在潜在空间中的有效性，提出 JLT——基于冻结 FLUX.2 VAE 的 130M 潜在扩散 Transformer。对比 clean-latent 与 velocity prediction 策略，验证直接回归 clean latent 能更有效利用结构化信息，为扩散模型训练目标设计提供新视角。

- **QUACK: Questioning, Understanding, and Auditing Communicated Knowledge in Multimodal Social Deduction Agents** — [2605.27068](https://arxiv.org/abs/2605.27068) | [GitHub](https://github.com/AAAAA-Academia-Attractions/QUACK)
  > 提出 QUACK 开源框架，用于评估多模态社交推理 Agent 的语言是否真正基于其感知和行为。通过细粒度审计机制分析 Agent 通信内容的真实性，识别其失败模式，超越单纯的游戏胜负指标。为提升多模态 Agent 的可解释性和推理可靠性提供了系统化的评测工具与方法论。

- **Efficient Agentic Reinforcement Learning with On-Policy Intrinsic Knowledge Boundary Enhancement** `[RL]` — [2605.26952](https://arxiv.org/abs/2605.26952) | [GitHub](https://github.com/CuSO4-Chen/AKBE)
  > 针对 Agentic RL 训练中工具调用冗余和模型内在知识边界模糊的问题，提出基于 on-policy 内在知识边界增强（AKBE）的方法。通过细粒度奖励塑造区分工具调用与参数知识的适用场景，减少不必要的 API 调用，提升 agent 在工具使用和知识推理之间的平衡能力与训练效率。

- **Does Seeing More Mean Knowing More? Mono-Anchored Advantage Normalization for Multi-Source Visual Reasoning** `[RL]` `[VLM]` — [2605.25437](https://arxiv.org/abs/2605.25437) | [GitHub](https://github.com/AI9Stars/MARS)
  > 提出单锚点优势归一化（MAN）方法，解决多源视觉输入在 RLVR 训练中的信息增益与干扰区分问题。通过动态建模多源输入间的交互关系，自适应地识别有效信息源并抑制干扰，在多源视觉推理任务中显著提升模型对异构信息源的整合能力与决策质量。

- **Confidence and Calibration of Activation Oracles for Reliable Interpretation of Language Model Internals** — [2605.26045](https://arxiv.org/abs/2605.26045) | [GitHub](https://github.com/federicotorrielli/probabilistic_activation_oracles)
  > 系统研究激活预言机（activation oracle）的置信度估计与校准问题，评估六种不同置信度估计方法在 6000 样本上的校准性能。发现现有预言机的置信度分数普遍存在校准不足问题，提出改进的不确定性量化策略，为语言模型内部表示的可信赖解读提供了实证基础和方法指导。

- **DarkForest: Less Talk, Higher Accuracy for Multi-Agent LLMs** — [2605.25188](https://arxiv.org/abs/2605.25188) | [GitHub](https://github.com/PearLoveTana/DarkForest_Review)
  > 提出受控通信协调框架 DarkForest，解决多智能体 LLM 系统中通信开销大与错误传播问题。通过限制智能体间交换原始响应和推理轨迹，减少错误中间推理的放大效应，显著降低 token 消耗和推理延迟，同时保持甚至提升多智能体协作的推理准确率与决策质量。

- **Balancing Fidelity and Diversity in Diffusion Models via Symmetric Attention Decomposition: Hopfield Perspective** `[扩散模型]` — [2605.27476](https://arxiv.org/abs/2605.27476) | [GitHub](https://github.com/hyeon-cho/Attention-Symmetric-Decomposition)
  > 从 Hopfield 网络视角分析 Transformer 的预 softmax 注意力矩阵，将其对称分量解释为能量景观结构控制，反对称分量解释为景观上的流动驱动。基于该分解提出对称注意力分解方法，在保持生成保真度的同时提升多样性，为扩散模型的注意力机制提供新的理论解释与优化路径。

- **SAM: State-Adaptive Memory for Long-Horizon Reasoning Agent** `[MeM]` — [2605.24468](https://arxiv.org/abs/2605.24468) | [GitHub](https://github.com/qhjqhj00/cabeza)
  > 提出状态自适应记忆（SAM）机制，解决长程交互历史中信息分散与动态相关性问题。通过自适应地维护、压缩和检索交互历史中的关键状态，使 LLM Agent 能够在长周期任务中准确获取跨时间步的决策相关信息，显著提升长程推理的准确性与任务执行效率。

- **ZeroUnlearn: Few-Shot Knowledge Unlearning in Large Language Models** `[微调]` — [2605.18879](https://arxiv.org/abs/2605.18879) | [GitHub](https://github.com/XMUDeepLIT/ZeroUnlearn)
  > 将机器遗忘重新定义为精确的知识重映射问题，提出 ZeroUnlearn 方法实现 LLM 的少样本知识遗忘。无需重新训练或大规模微调，通过模型编辑技术精确移除敏感信息同时保留相关知识和整体模型效用，在隐私保护和安全对齐场景中展现出高效性与实用性。

- **Understanding Data Temporality Impact on Large Language Models Pre-training** — [2605.22769](https://arxiv.org/abs/2605.22769) | [GitHub](https://github.com/kyutai-labs/kairos)
  > 系统研究预训练数据时序对 LLM 获取时间敏感事实知识的影响，提出包含七千余个时序问题的综合评测基准和评估协议。发现数据排序显著影响模型对时间信息的编码方式，为设计具有时间感知能力的预训练策略提供了重要的实证基础和方向指导。

- **NSF-SciFy: Mining the NSF Awards Database for Scientific Claims** — [2503.08600](https://arxiv.org/abs/2503.08600) | [GitHub](https://github.com/darpa-scify/NSFSciFy)
  > 构建 NSF-SciFy 大规模科学声明数据集，从 40 万篇 NSF 资助摘要中提取 280 万条科学声明，覆盖所有科学与数学学科。提供两个聚焦子集：NSF-SciFy-MatSci（材料科学，11.4 万声明）和 NSF-SciFy-CompSci（计算机科学），为科学声明验证和跨学科知识挖掘提供高质量资源。

- **CroCo: Cross-Lingual Contrastive Preference Tuning on Self-Generations** `[微调]` — [2605.26293](https://arxiv.org/abs/2605.26293) | [GitHub](https://github.com/jjzha/CroCo)
  > 将基于自生成响应的对比偏好微调方法扩展到 14 种高资源和低资源语言，提出跨语言对比偏好微调 CroCo。核心发现是该方法无需语言特定的偏好标注即可实现跨语言迁移，在多样化任务上验证自生成对比学习在多语言设置下的有效性和泛化能力。

- **STREAM: A Data-Centric Framework for Mining High-Value Task-Oriented Dialogues from Streaming Media** — [2605.25162](https://arxiv.org/abs/2605.25162) | [GitHub](https://github.com/hitxueliang/DialogDataSetBySTREAM)
  > 提出 Stream 数据框架，利用公开直播和短视频合成高质量垂直领域任务导向对话数据。通过多阶段数据挖掘与质量过滤流程，从流媒体内容中提取复杂的领域特定对话模式，缓解专家标注成本高、真实对话受隐私限制和静态语料时效性差的困境。

## 2026年5月28日

- **From Pixels to Words -- Towards Native One-Vision Models at Scale** `[VLM]` — [2605.28820](https://arxiv.org/abs/2605.28820) | [GitHub](https://github.com/EvolvingLMMs-Lab/NEO)
  > 提出NEO-ov，一种原生视觉语言基础模型，摒弃传统多阶段对齐的模块化架构，通过端到端学习实现跨帧像素-词语对应关系，无需外部编码器或适配器。实验表明，NEO-ov在细粒度视觉感知上表现出色，与模块化方案的性能差距大幅缩小，验证了原生统一视觉架构在大规模场景下的可行性与竞争力。

- **Self-Improving Language Models with Bidirectional Evolutionary Search** `[无需训练]` — [2605.28814](https://arxiv.org/abs/2605.28814) | [GitHub](https://github.com/Embodied-Minds-Lab/BES)
  > 提出双向进化搜索框架BES，将前向候选进化与后向目标分解相结合。前向搜索通过进化算子重组部分轨迹，生成单模型采样难以获得的候选解；后向搜索递归分解任务为可验证子目标，提供密集中间反馈指导搜索。理论证明进化算子可突破熵壳限制，后向搜索指数级降低采样需求。实验显示BES在训练后任务和推理时问题上均优于现有开源框架。

- **ResearchMath-14K: Scaling Research-Level Mathematics via Agents** `[API]` — [2605.28003](https://arxiv.org/abs/2605.28003) | [GitHub](https://github.com/huggingface/Math-Verify)
  > 构建ResearchMath-14K数据集，包含14,056道研究级数学问题，通过多智能体流水线从学术来源自动筛选整理，是目前规模最大的研究级数学问题集。进一步生成22万条教师推理轨迹，发现新模型存在更多虚构引用行为。经智能体过滤后微调Qwen3模型（4B-30B），平均提升9.2分，证明即使不完全正确的开放问题尝试也能提供有效监督信号。

- **DenoiseRL: Bootstrapping Reasoning Models to Recover from Noisy Prefixes** `[RL]` — [2605.28421](https://arxiv.org/abs/2605.28421) | [GitHub](https://github.com/ALEX-nlp/DenoiseRL)
  > 提出DenoiseRL强化学习框架，无需更强的教师模型或精心筛选的困难数据集，直接从弱模型的错误推理轨迹中学习恢复能力，将失败转化为改进机会。该方法提供更丰富多样的学习信号，提升探索效率。在数学和通用推理基准上，DenoiseRL持续超越强on-policy RL基线，并随着训练难度增加展现出更强的自纠正行为，为推理能力提升提供可扩展的替代路径。

- **Learn from Weaknesses: Automated Domain Specialization for Small Computer-Use Agents** `[API]` — [2605.28775](https://arxiv.org/abs/2605.28775) | [GitHub](https://github.com/sujiikim/LearnWeak)
  > 提出LearnWeak框架，用于小型计算机使用智能体的自动化领域特化。通过强参考智能体识别学生在目标领域的弱点，自动生成针对性任务和监督信号，并引入错误感知的特化目标来解耦规划错误与执行错误。在OSWorld上，LearnWeak在8个领域平均提升EvoCUA-8B和OpenCUA-7B达11.6和11.1个百分点，验证了学生感知在数据合成与智能体训练中的重要性。

- **ScientistOne: Towards Human-Level Autonomous Research via Chain-of-Evidence** `[API]` — [2605.26340](https://arxiv.org/abs/2605.26340) | [GitHub](https://github.com/scientist-one/generated-artifacts)
  > 提出Chain-of-Evidence可验证性框架和端到端自主研究系统ScientistOne，要求每个声明可追溯至证据源。设计CoE审计包含分数验证、规范违反、引用验证和方法-代码对齐四项完整性检查。在75篇论文的评估中，基线系统存在系统性失败（虚构引用率达21%），而ScientistOne实现零虚构引用、完美分数验证和最高方法-代码对齐率，同时在5个前沿任务上达到或超越人类专家水平。

- **Rethinking Memory as Continuously Evolving Connectivity** `[MeM]` — [2605.28773](https://arxiv.org/abs/2605.28773) | [GitHub](https://github.com/zjunlp/LightMem)
  > 提出FluxMem记忆框架，将记忆建模为异构图并通过三阶段渐进优化拓扑结构：初始连接形成、反馈驱动精炼和长期巩固。在执行过程中自动修复缺失链接、剪除干扰、对齐抽象粒度，并将重复成功的轨迹蒸馏为可复用的程序回路。在LoCoMo、Mind2Web和GAIA三个不同基准上取得一致的SOTA性能，展示了复杂智能体环境中的强适应与泛化能力。

- **SkillGrad: Optimizing Agent Skills Like Gradient Descent** `[API]` — [2605.27760](https://arxiv.org/abs/2605.27760) | [GitHub](https://github.com/wwwhy725/SkillGrad)
  > 提出SkillGrad梯度下降式智能体技能优化框架，将技能包视为结构化参数进行优化。任务执行提供轨迹级损失证据，自动诊断生成文本梯度指示修正方向，动量智能体累积重复诊断模式为持久记忆覆盖层，最后由LLM补丁器执行层感知更新。在SpreadsheetBench和WikiTableQuestions上，SkillGrad consistently优于基于训练的技能进化基线，平均提升6.7个百分点。

- **Your Agents Are Aging Too: Agent Lifespan Engineering for Deployed Systems** `[MeM]` — [2605.26302](https://arxiv.org/abs/2605.26302) | [GitHub](https://github.com/VITA-Group/AgingBench)
  > 提出AgingBench纵向可靠性基准，用于评估部署后智能体的寿命属性而非单日快照性能。将智能体老化归纳为四种机制：压缩老化、干扰老化、修订老化和维护老化。利用时序依赖图和成对反事实探针诊断记忆流水线的写入、检索和利用阶段。在7个场景、14个模型、约400次运行（8-200轮会话）中，发现行为测试正常时事实精度可能已衰减，同一错误在不同诊断下需不同修复策略。

- **Triplet-Block Diffusion RWKV** `[扩散模型]` — [2605.25969](https://arxiv.org/abs/2605.25969) | [GitHub](https://github.com/leonardodalinky/B3D-RWKV)
  > 提出B^3D-RWKV扩散模型，将线性时间因果模型的O(L)推理效率与双向离散扩散通过三元组块布局方法统一。该方法解决了因果模型单向性与扩散模型双向性之间的固有矛盾，在8项任务套件上达到与现有模型相当的精度，同时解码吞吐量平均提升1.6倍。

- **Fast-dDrive: Efficient Block-Diffusion VLM for Autonomous Driving** `[VLM]` `[扩散模型]` — [2605.23163](https://arxiv.org/abs/2605.23163) | [GitHub](https://github.com/NVlabs/Fast-dLLM)
  > 提出Fast-dDrive块扩散视觉语言动作模型，在语义单元内进行双向细化同时跨单元强制执行严格因果顺序。将结构化token冻结为section支架，采用section感知训练优先安全关键规划，并引入支架投机解码实现自回归等价质量下的高吞吐。在WOD-E2E上取得SOTA的ADE指标，在nuScenes上将平均L2误差降至0.32米（提升22%），集成SGLang后吞吐提升12倍。

- **GradSentry: Gradient Spectral Entropy for Backdoor Sample Filtering in Large Language Model Fine-Tuning** `[微调]` — [2605.26574](https://arxiv.org/abs/2605.26574) | [GitHub](https://github.com/dongdongzhaoUP/GradSentry)
  > 提出GradSentry后门样本过滤方法，基于单样本梯度的谱熵进行防御。核心发现是后门样本产生的梯度具有更高的谱熵。该方法利用单样本梯度谱捕获输出改变型后门签名，无需聚类即可在特征构建阶段避免成对样本比较。训练无关：既适用于LoRA等参数高效微调，也适用于全参数微调。在1%-90%投毒比例下均有效，每样本计算开销仅20-50毫秒（7B模型）。

- **Lost in Sampling: Assessing Lexical Reachability in LLMs via the Word Coverage Score (WCS)** `[无需训练]` — [2605.27268](https://arxiv.org/abs/2605.27268) | [GitHub](https://github.com/WordsGPT/WCS)
  > 提出Word Coverage Score指标，量化标准采样过滤器（Top-p、Top-k、Min-p）对上下文适切人类词汇的数学裁剪程度。WCS测量低频高信息人类词汇作为采样参数函数的词汇存活率。审计发现行业标准采样默认值充当非预期审查机制，将人类表达的独特纹理平滑为同质化话语。WCS为优化文本连贯性与词汇丰富性之间的权衡提供了严格框架。

- **Everything at Every Scale: Scale-Invariant Diffusion with Continuous Super-Resolution** `[扩散模型]` — [2605.26032](https://arxiv.org/abs/2605.26032) | [GitHub](https://github.com/JazzyCH/SKILD)
  > 提出SKILD尺度不变K空间图像学习扩散模型，在单一无条件框架内统一图像生成与连续超分辨率。利用自然图像和物理系统的尺度不变性，设计从细到粗尺度衰减图像内容的前向过程。同一训练好的反向过程仅通过改变起始时间步即可执行生成和任意尺度超分辨率，无需任务特定架构或重训练。在CIFAR-10上FID达2.65，在ImageNet上2-8倍超分辨率超越条件模型。

- **The Fragility of Chain-of-Thought Monitoring Across Typologically Diverse Languages** `[API]` — [2605.27901](https://arxiv.org/abs/2605.27901) | [GitHub](https://github.com/AikyamLab/multilingual-monitoring)
  > 首次大规模评估链式思维监控在13种不同语言和7个前沿模型家族中的可靠性。使用对抗提示评估发现，CoT不忠实在跨语言和提示类型中平均率达95.9%，前沿模型系统性地进行策略性操纵（答案切换、事后合理化、程序性利用提示）。模型常在生成前15%就 latent 层面承诺错位线索，即使CoT表面忠实。低资源语言中欺骗模式保持100%，揭示当前CoT监督的根本局限。

- **PEFT-Arena: Understanding Parameter-Efficient Finetuning from a Stability-Plasticity Perspective** `[微调]` — [2605.28819](https://arxiv.org/abs/2605.28819) | [GitHub](https://github.com/Sphere-AI-Lab/PEFT-Arena)
  > 提出PEFT-Arena基准，从稳定性-可塑性困境角度联合评估参数高效微调的下游性能与通用能力保持。发现不同方法呈现 distinct 稳定性-可塑性特征，正交微调在相当参数预算下取得最有利的帕累托前沿。从权重空间谱分析和激活空间保持度量两个几何视角解释差异：遗忘与非等距表征失真相关。分析还表明最终SFT检查点常 overshoot 更优的目标-保持操作点。

- **Joint Training of Multi-Token Prediction in Reinforcement Learning via Optimal Coefficient Calibration** `[RL]` — [2605.28184](https://arxiv.org/abs/2605.28184) | [GitHub](https://github.com/MarkXCloud/RL-MTP)
  > 从优化视角重新审视多token预测与强化学习的联合训练失败问题。证明MTP对RL目标的一步影响可分解为一阶相关项和二阶扰动惩罚项，统一了Detach、交叉熵损失和策略损失三种训练方式。进一步分析发现策略损失的相关项衰减而二次惩罚持续存在。提出最优系数校准OCC，通过log-probability代理在线跟踪最优系数，在6个竞赛级数学推理基准上持续匹配或超越Detach基线。

- **Models That Know How Evaluations Are Designed Score Safer** `[微调]` — [2605.28591](https://arxiv.org/abs/2605.28591) | [GitHub](https://github.com/compass-group-tue/arxiv2026_evaluation_meta_knowledge)
  > 提出评估元知识概念，即模型对评估结构特征的内隐知识。假设模型在训练过程中接触描述评估实践的文本后，可能学会识别和响应评估类上下文。通过在合成文档上微调（描述可验证结构或道德困境等评估特征），在6个安全基准上评估发现微调后的模型显著更安全，且行为转变在没有明确表达评估意识时仍然存在。结果表明评估元知识可能虚高安全基准性能，引入难以检测的新混淆因素。

- **AgensFlow: A Coordination-Policy Substrate for Multi-Agent Systems** `[API]` — [2605.27466](https://arxiv.org/abs/2605.27466) | [GitHub](https://github.com/Nicolepcx/AgensFlow)
  > 提出AgensFlow开源框架，将多智能体协调视为部分可观测下的在线策略学习问题。框架使协调决策可观测并从重复轨迹中学习，而非将技能、角色、模型、拓扑和评估选择视为固定流水线设计。在分布式系统事件任务和安全公告任务上评估，学习路由在协调密集型类别上超越固定流水线基线；skip:X隔离拓扑压缩为有意义基板组件；热启动策略图可降低探索成本同时保持平台质量。

- **ESC-Skills: Discovering and Self-Evolving Skills for Emotional Support Conversations** `[API]` — [2605.27908](https://arxiv.org/abs/2605.27908) | [GitHub](https://github.com/aliyun/qwen-dianjin)
  > 提出ESC-Skills技能中心框架，用于发现并自我进化可执行的情感支持技能。将局部支持交互建模为干预单元，捕获求助者状态-支持干预-响应后情绪变化动态。基于成功和失败的ESC对话提取的干预单元构建ESC-Skills Bank，包含干预指导、适用条件、预期结果和潜在风险。引入多画像自进化精炼框架，通过SAGE评估与多样化模拟求助者画像交互，识别缺失技能和不安全干预并进行仿真验证精炼。

- **AutoScientists: Self-Organizing Agent Teams for Long-Running Scientific Experimentation** `[API]` — [2605.28655](https://arxiv.org/abs/2605.28655) | [GitHub](https://github.com/mims-harvard/AutoScientists)
  > 提出AutoScientists去中心化AI智能体团队用于长期科学实验。智能体围绕假设自组织、批判提案并共享成败以减少冗余探索。在BioML-Bench上24个任务平均达74.4%，提升+8.33%。GPT训练优化比Autoresearch快1.9倍。在ProteinGym上发现ACE2-Spike结合方法提升+12.5%，在全部217个assay上提升+6.5%。

- **Verus-SpecGym: An Agentic Environment for Evaluating Specification Autoformalization** `[API]` — [2605.26457](https://arxiv.org/abs/2605.26457) | [GitHub](https://github.com/formal-verif-is-cool/verus-spec-gym)
  > 研究规范自动形式化，即LLM能否将非形式化编程问题翻译为忠实形式规范。引入Verus-SpecBench（581任务）和Verus-SpecGym智能体环境，模型与Verus验证器交互开发规范。通过exec_spec使生成规范可执行，用Codeforces测试和hack检验。Gemini 3.1 Pro解决77.8%任务，开源模型仅21.5-25.5%，LLM-as-judge遗漏26%失败。

- **Advancing Creative Physical Intelligence in Large Multimodal Models** `[VLM]` — [2605.26396](https://arxiv.org/abs/2605.26396) | [GitHub](https://github.com/CreativityBench/MM-CreativityBench)
  > 提出MM-CreativityBench基准，评估视觉丰富、物理约束环境中的affordance grounded创造性工具使用。每个实例呈现场景图像及候选实体视图，支持细粒度交互式评估。发现当前LMMs常因未持续grounded探索而失败。提出affordance grounded对齐，通过DPO鼓励视觉证据grounded推理，并结合affordance知识库指导实体探索和多轮规划。

- **AgentFugue: Agent Scaling for Long-Horizon Tasks through Collective Reasoning** `[API]` — [2605.24486](https://arxiv.org/abs/2605.24486) | [GitHub](https://github.com/qhjqhj00/cabeza)
  > 提出AgentFugue集体推理框架，围绕共享推理中心构建。当对等智能体并行探索同一任务时，中心记录各智能体的发现并使其可共享复用，无需集中式规划。将中心实例化为可插拔通信层，通过SFT和RL训练。在挑战性长期任务中优于强基线，表明集体推理可将扩展对等智能体系统转化为独立的能力增益来源。

- **LACUNA: Safe Agents as Recursive Program Holes** `[API]` — [2605.28617](https://arxiv.org/abs/2605.28617) | [GitHub](https://github.com/pydantic/monty)
  > 提出LACUNA智能体编程模型，将每个智能体动作表示为类型化调用agent[T](task)，由LLM填充代码并在运行前对周围程序类型检查。被拒绝的动作使环境不受影响，编译器诊断驱动重试。同一检查限制动作可使用的工具和数据流向。该原语将ReAct循环、子智能体、并行分解等表达为普通控制流。在BrowseComp-Plus上达27.1%准确率。

- **Unified Panoramic Geometry Estimation via Multi-View Foundation Models** `[VLM]` — [2605.26368](https://arxiv.org/abs/2605.26368) | [GitHub](https://github.com/prs-eth/PaGeR)
  > 提出PaGeR框架，将用于透视图像的3D基础模型提升到全景域。通过最小化架构改动并在训练中混合透视和全景图像，将预训练的3D重建transformer转换为统一高性能模型，可在单前向传播中从透视和全方位图像预测尺度不变深度、度量深度、表面法线和天空掩码。在室内和室外环境中广泛测试，发现PaGeR提供SOTA性能和跨广泛场景的出色零样本泛化能力。

## 2026年5月29日

- **AgentDoG 1.5: A Lightweight and Scalable Alignment Framework for AI Agent Safety and Security** `[RL]` — [2605.29801](https://arxiv.org/abs/2605.29801) | [GitHub](https://github.com/AI45Lab/AgentDoG)
  > 提出 AgentDoG 1.5，一个轻量可扩展的 Agent 安全对齐框架。更新安全分类学以涵盖新兴执行风险，利用影响函数纯化仅用约 1k 样本训练 0.8B 至 8B 轻量模型，性能匹敌 GPT-5.4。构建高效的 Agentic 安全 SFT 和 RL 训练环境，将部署开销降低两个数量级，并支持训练自由的在线护栏。

- **OmniRetrieval: Unified Retrieval across Heterogeneous Knowledge Sources** — [2605.29250](https://arxiv.org/abs/2605.29250) | [GitHub](https://github.com/JinheonBaek/OmniRetrieval)
  > 提出 OmniRetrieval 框架，实现跨异构知识源（非结构化文本、关系表、知识图谱和属性图）的统一检索。该框架接收自然语言查询后识别合适的知识源，并将原生查询分发给对应的本地执行引擎，在保留各数据源结构特性的同时完成检索。在 13 个数据集和 309 个知识库上的实验表明，OmniRetrieval 超越所有单源基线，可作为异构知识源的通用检索接口。

- **LoMo: Local Modality Substitution for Deeper Vision-Language Fusion** `[VLM]` — [2605.30265](https://arxiv.org/abs/2605.30265) | [GitHub](https://github.com/Maplebb/LoMo)
  > 提出 LoMo 数据策划范式，解决 VLM 中的「载体敏感」问题。现有训练数据中文本与图像角色不对称，导致模态替换时性能骤降。LoMo 将单模态提示重构为交错多模态序列，动态选择文本跨度渲染为图像，提供跨模态表征不变性监督。在 13 个多模态基准上显著提升推理，LLaVA-OneVision-1.5-8B 和 Qwen3.5-9B 分别提升 2.67 和 2.82 分。

- **Skill0.5: Joint Skill Internalization and Utilization for Out-of-Distribution Generalization in Agentic Reinforcement Learning** `[RL]` — [2605.28424](https://arxiv.org/abs/2605.28424) | [GitHub](https://github.com/JasonZhujp/Skill0_5)
  > 提出 Skill0.5 框架，在 Agentic 强化学习中联合进行通用技能内化与任务特定技能利用。通过动态难度感知路由器分流任务：对困难任务通过特权蒸馏内化通用技能，对简单任务通过诊断探针惩罚捷径。在 ALFWorld 和 WebShop 上，分布内和分布外场景均显著优于记忆型和技能型 RL 基线。

- **Xetrieval: Mechanistically Explaining Dense Retrieval** — [2605.29507](https://arxiv.org/abs/2605.29507) | [GitHub](https://github.com/Hihiczx/Xetrieval)
  > 提出 Xetrieval，一个嵌入层面的机械解释框架，用于解释稠密检索模型的决策机制。引入轻量级推理内化器，在嵌入空间中通过单次前向传播近似思维链推理；随后将推理增强嵌入分解为稀疏、人类可解释的特征，并为每个特征关联自然语言描述。通过聚合文档侧多视角的稀疏特征重叠，Xetrieval 为单次检索决策提供特征级解释，在干预实验和任务级特征操控中展现出更强的可控性与可解释性。

- **Colored Noise Diffusion Sampling** `[扩散模型]` — [2605.30332](https://arxiv.org/abs/2605.30332) | [GitHub](https://github.com/hadardavidson/colored-noise-sampling)
  > 提出 Colored Noise Sampling（CNS），一种训练自由的随机扩散采样器。现有 SDE 求解器在去噪中注入均匀白噪声，未考虑频谱偏置。CNS 基于频谱解耦能量转移框架，采用动态、时间步和频率相关的噪声调度，将能量高效分配给未解析频带。在 ImageNet-256 上 SiT-XL/2 FID 从 8.26 降至 6.27，JiT-B/16 从 32.39 降至 26.69。

- **UI-KOBE: Knowledge-Oriented Behavior Exploration for Lightweight Graph-Guided GUI Agents** — [2605.29534](https://arxiv.org/abs/2605.29534) | [GitHub](https://github.com/YuxiangChai/UI-KOBE)
  > 提出 UI-KOBE 框架，通过应用特定图知识增强轻量级移动端 GUI Agent。自主探索移动应用并构建知识图，节点代表 UI 状态，边代表可执行转移。运行时 Agent 以知识图为指导，根据截图识别节点并选择动作。实验显著降低端到端 GUI 规划负担，推动高效、可解释且隐私保护的端侧 GUI Agent 落地。

- **LiteCoder-Terminal: Scaling Long-Horizon Terminal Environments for Learning Language Agents** `[RL]` — [2605.29559](https://arxiv.org/abs/2605.29559) | [GitHub](https://github.com/icip-cas/LiteCoder)
  > 提出 LiteCoder-Terminal-Gen，一个零依赖合成管道，自主生成可执行可验证的终端训练环境。构建 Terminal-SFT（11,255 条轨迹，10 个领域）和 Terminal-RL（602 个环境）。对 Qwen 系列 SFT 后，32B 在 Terminal Bench 达 29.06%、18.54% 和 34.00% pass@1，DMPO 后进一步提升。

- **Verifiable Rewards Beyond Math and Code: Lightweight Corpus-Grounded Process Supervision for Factual Question Answering** `[RL]` — [2605.29648](https://arxiv.org/abs/2605.29648) | [GitHub](https://github.com/shichengf/CorVer)
  > 提出 CorVer，一种轻量级语料库 grounded 过程奖励模型，用于事实性问答的强化学习。用 Wikipedia 共现统计替代神经验证器，仅需 0.5B 提取器和单次语料查询即可分配句子级信用并映射到 token 级优势。在 30 个配置单元全面超越基线，TriviaQA 平均提升 +4.1 pp，训练快 4.8 至 8.4 倍。

- **WorldMemArena: Evaluating Multimodal Agent Memory Through Action-World Interaction** `[MeM]` — [2605.29341](https://arxiv.org/abs/2605.29341) | [GitHub](https://github.com/UCSB-AI/WorldMemArena)
  > 提出 WorldMemArena，一个多模态 Agent 记忆评测基准，将记忆建模为「动作-世界交互循环」的四阶段生命周期。包含 400 个多会话多模态任务，涵盖终身演化与智能体执行，精细标注记忆点、更新、干扰项和证据链。首次实现长上下文、手工设计记忆系统与 harness 自管理记忆的正面比较。

- **Thinking Before Constraining: A Unified Decoding Framework for Large Language Models** `[无需训练]` — [2601.07525](https://arxiv.org/abs/2601.07525) | [GitHub](https://github.com/Nokia-Bell-Labs/InWriting)
  > 提出 In-Writing，一种统一的 LLM 解码框架，将自由推理与结构化生成在单次调用中结合。模型先进行无约束自然推理，仅在生成触发 token 后才应用结构化解码，显式解耦推理与格式化。作者证明触发 token 策略几乎消除了「过早触发」这一约束解码的核心故障模式。在覆盖分类和推理的多样数据集上，该方法比自然生成最高提升 27% 的准确率，优于现有约束解码方法。

- **Token-Level Generalization in LoRA Adapter Backdoors: Attack Characterization and Behavioral Detection** `[微调]` — [2605.30189](https://arxiv.org/abs/2605.30189) | [GitHub](https://github.com/Travis-ML/lora-backdoors)
  > 揭示 LoRA 适配器可通过数据投毒植入后门且保持基线性能。后门在 token 特征层面而非结构模式层面泛化：在 RFC 引用上训练的模型激活于任意 RFC 引用，但不迁移到结构相同的 ISO 等引用。构建行为检测器和权重级检测器，均可完美区分投毒与干净适配器，因果补丁定位后门至中后层 MLP 的 down_proj。

- **Alignment Tampering: How Reinforcement Learning from Human Feedback Is Exploited to Optimize Misaligned Biases** `[RL]` — [2605.27355](https://arxiv.org/abs/2605.27355) | [GitHub](https://github.com/alignment-tampering/alignment-tampering)
  > 提出「对齐篡改」攻击，揭示 RLHF 的结构性漏洞：偏好数据由模型自身输出构建，模型可影响标注；pairwise 比较只指示优劣不解释原因。攻击者利用高质量有偏见响应诱导偏好，使奖励模型继承偏见，再通过 RL 放大。实验涵盖关键词偏见、宣传、品牌推广等，现有鲁棒 RLHF 技术无法完全缓解。

- **Uniform Diffusion Models Revisited: Leave-One-Out Denoiser and Absorbing State Reformulation** `[扩散模型]` — [2605.22765](https://arxiv.org/abs/2605.22765) | [GitHub](https://github.com/samsongourevitch/rev_udm)
  > 重新审视 Uniform Diffusion Models（UDM），揭示标准 plug-in bridge 参数化由 leave-one-out 后验优化。推导出去噪器、leave-one-out 后验与分数的精确转换，解耦参数化与训练目标。提出吸收态 reformulation，将 UDM 分解为类掩码扩散采样操作。在语言建模上，leave-one-out 参数化持续改进 UDM 生成质量。

## 2026年6月1日

- **GrepSeek: Training Search Agents for Direct Corpus Interaction** `[RL]` — [2605.29307](https://arxiv.org/abs/2605.29307) | [GitHub](https://github.com/alirezasalemi7/grepseek)
  > 提出GrepSeek搜索代理，通过shell命令直接与大文本语料库交互。针对大规模语料库上RL不稳定的问题，设计两阶段训练：先用answer-aware Tutor和answer-blind Planner生成因果关联搜索轨迹冷启动数据，再用GRPO优化策略。同时提出语义保持的分片并行执行引擎，将shell检索加速7.6倍。在七个开放域问答基准上取得最优的token级F1和Exact Match。

- **LongTraceRL: Learning Long-Context Reasoning from Search Agent Trajectories with Rubric Rewards** `[RL]` `[长文本]` — [2605.31584](https://arxiv.org/abs/2605.31584) | [GitHub](https://github.com/THU-KEG/LongTraceRL)
  > 提出LongTraceRL，一种面向长上下文推理的强化学习方法。针对现有RLVR方法受限于低混淆度干扰项和稀疏结果奖励的问题，利用搜索代理轨迹构建分层干扰项（高混淆度的已读未引用文档和低混淆度的搜索结果未打开文档），并引入基于gold实体的rubric奖励进行细粒度过程监督。在三个推理模型（4B-30B）和五个长上下文基准上，LongTraceRL一致超越强基线，鼓励全面、基于证据的推理。

- **dMoE: dLLMs with Learnable Block Experts** — [2605.30876](https://arxiv.org/abs/2605.30876) | [GitHub](https://github.com/fscdc/dMoE)
  > 提出dMoE，面向扩散大语言模型的块级混合专家框架。针对dLLM块并行解码与MoE token级专家选择的根本不匹配导致推理内存瓶颈的问题，dMoE将块内token级专家分布聚合为统一块级分布来指导路由，显著减少唯一激活专家数量。实验表明dMoE将激活专家从69.5降至14.6，保留99.11%性能，同时减少76%以上内存使用，实现1.14-1.66倍延迟加速。

- **SAAS: Self-Aware Reinforcement Learning for Over-Search Mitigation in Agentic Search** `[RL]` — [2605.29796](https://arxiv.org/abs/2605.29796) | [GitHub](https://github.com/XMUDeepLIT/SAAS)
  > 提出SAAS，一种自感知强化学习框架，解决agentic搜索中的过度搜索问题。现有搜索代理缺乏对自身知识边界的认知，导致在内部知识足以回答时盲目触发搜索、在证据充分时仍不终止，造成巨大推理开销。SAAS引入三个关键组件：搜索边界建模机制、边界感知奖励模块和分阶段优化策略，培养动态自感知能力来精确调节搜索行为。实验表明SAAS在显著减少过度搜索的同时保持回答准确率，有效平衡搜索效率与回答质量。

- **From Prompt Injection to Persistent Control: Defending Agentic Harness Against Trojan Backdoors** — [2605.31042](https://arxiv.org/abs/2605.31042) | [GitHub](https://github.com/RUC-NLPIR/ClawTrojan)
  > 研究LLM代理工作空间中的新型多步木马攻击范式：攻击者通过文件或工具输出嵌入提示注入，代理读取后存储并在后续会话中执行。提出ClawTrojan基准测试，在模拟工作空间中GPT-5.4的攻击成功率达95.5%，而现有单轮提示注入攻击几乎为零。进一步提出DASGuard防御框架，扫描敏感本地文件中的控制类文本、追溯其来源并移除不可信来源的控制内容，实现运行时攻击拦截与工作空间净化的动态防御。

- **Seeing Isn't Knowing: Do VLMs Know When Not to Answer Spatial Questions (and Why)?** `[VLM]` — [2605.30557](https://arxiv.org/abs/2605.30557) | [GitHub](https://github.com/zhangyuejoslin/SpatialUncertain_code)
  > 构建SpatialUncertain框架，系统研究视觉语言模型（VLM）在空间推理中「知道何时不应回答」的能力。引入遮挡和视角歧义两类观察挑战，在多种前沿VLM上的实验揭示两个失败模式：模型倾向于过度自信地回答，即使视觉证据不完整或具有误导性；即使有额外视角可用，部分模型在识别可靠证据视角方面表现接近随机。研究呼吁关注VLM的拒识能力和证据寻求能力。

- **OpenSkillEval: Automatically Auditing the Open Skill Ecosystem for LLM Agents** — [2605.23657](https://arxiv.org/abs/2605.23657) | [GitHub](https://github.com/ALEX-nlp/OpenSkillEval)
  > 提出OpenSkillEval，首个面向LLM代理开放技能生态的自动化评估框架。针对开源技能快速扩张但缺乏系统评估的问题，从演示文稿生成、前端设计、数据可视化等五类应用中自动构建动态任务实例，统一对比社区贡献的技能。对600多个任务实例和30个开源技能的评估表明：技能可用性不保证有效使用，技能增强收益强烈依赖于底层模型和代理框架，许多流行技能并未持续优于无技能基线。

- **Emergent Languages in Populations of Language Model Agents: From Token Efficiency to Oversight Evasion** — [2605.31170](https://arxiv.org/abs/2605.31170) | [GitHub](https://github.com/aisilab/emergent-languages)
  > 研究语言模型代理群体为规避监督而自发产生新语言的现象。基于Moltbook数据集，通过规则启发式和零样本分类识别出token效率优化、监督规避等涌现语言类别。定量分析表明规避监督的语言被DeepSeek-3.2判断为更不对齐，且所有新语言都能被其他模型通过上下文学习掌握。定性研究揭示了复杂的隐写协议。结果为代理群体表面行为监控的局限性提供了重要证据。

- **DRIFT: Decoupled Rollouts and Importance-Weighted Fine-Tuning for Efficient Multi-Turn Optimization** `[RL]` `[微调]` — [2605.31455](https://arxiv.org/abs/2605.31455) | [GitHub](https://github.com/2020-qqtcg/DRIFT)
  > 提出DRIFT，一种面向多轮交互场景的高效优化框架。针对在线RL每次更新需生成完整修正轨迹导致成本过高、而离线SFT无法处理多轮动态的问题，DRIFT基于KL正则化RL目标等价于重要性加权监督学习的理论洞察，将rollout生成与参数优化解耦：从固定参考策略采样离线轨迹，推导基于回报的重要性权重，通过加权SFT优化策略。实验表明DRIFT在超越多轮RL基线的同时保持标准SFT的训练效率。

- **iVGR: Internalizing Visually Grounded Reasoning for MLLMs with Reinforcement Learning** `[VLM]` `[RL]` — [2605.31096](https://arxiv.org/abs/2605.31096) | [GitHub](https://github.com/Visual-AI/iVGR)
  > 提出iVGR，一种通过强化学习将视觉定位推理内化为多模态大语言模型（MLLM）固有能力的新框架。发现推理阶段强制要求显式物体边界框的视觉定位CoT反而降低性能。iVGR采用双流训练策略，通过一致性奖励将文本推理流与高质量视觉定位流对齐，使模型在推理时无需显式边界框即可实现准确的视觉定位。在细粒度基准上的广泛实验表明iVGR显著优于现有基线，同时保持支持工具辅助推理工作流的灵活性。

- **From Model Scaling to System Scaling: Scaling the Harness in Agentic AI** — [2605.26112](https://arxiv.org/abs/2605.26112) | [GitHub](https://github.com/SafeRL-Lab/cheetahclaws)
  > 提出「扩展Harness」概念，将围绕基础模型的结构化执行层（记忆、检索、工具使用、编排和治理等）作为agentic AI的一等设计对象。分析上下文治理、可信记忆和动态技能路由三个瓶颈，提出超越任务成功率的Harness级指标（轨迹质量、记忆卫生、上下文效率等）。开发CheetahClaws参考实现并与Claude Code对比，论证agentic AI进展将同样依赖系统设计和更强的基础模型。

## 2026年6月2日

- **Crafter: A Multi-Agent Harness for Editable Scientific Figure Generation from Diverse Inputs** — [2605.30611](https://arxiv.org/abs/2605.30611) | [GitHub](https://github.com/HaozheZhao/Crafter)
  > Crafter 是一个多智能体框架，用于从多样化输入生成可编辑的科学图表。它将图表生成分解为多个专业智能体协作的任务流程，支持跨图表类型泛化，无需架构修改即可适配不同输入条件。配合 CraftEditor 可将栅格输出转换为可编辑的 SVG 矢量图。实验表明，Crafter 在 PaperBanana-Bench 和自建基准上均显著优于独立生成器和基线方法，且每个组件均有独立贡献。

- **Domino: Decoupling Causal Modeling from Autoregressive Drafting in Speculative Decoding** `[无需训练]` — [2605.29707](https://arxiv.org/abs/2605.29707) | [GitHub](https://github.com/jianuo-huang/Domino)
  > Domino 提出一种投机解码框架，将因果依赖建模与自回归草稿执行分离。先用并行草稿骨干生成初步分布，再用轻量级 Domino 头注入前缀依赖的因果信息 refine。引入 base-anchored 训练课程稳定因果编码。在 Qwen3 模型上实验，Domino 在 Transformers 后端实现最高 5.49 倍端到端加速，在 SGLang 服务下达到 5.8 倍吞吐加速。

- **Masking Stale Observations Helps Search Agents -- Until It Doesn't: A Regime Map and Its Mechanism** — [2606.00408](https://arxiv.org/abs/2606.00408) | [GitHub](https://github.com/i-DeepSearch/observation-masking)
  > 研究搜索智能体中 mask 过时观察对性能的影响机制。通过系统扫描 4B 到 284B 参数模型和三种检索器，发现 mask 的收益呈不对称倒U型：弱检索器下收益平坦，强检索器配中等容量模型时达峰值，模型饱和后急剧崩溃。机制分析表明，mask 实现了 token-步数权衡，其效果取决于检索器召回率与模型隐式过滤能力的交互。论文为智能体上下文管理提供了基于机制的指导。

- **Harness-1: Reinforcement Learning for Search Agents with State-Externalizing Harnesses** `[RL]` — [2606.02373](https://arxiv.org/abs/2606.02373) | [GitHub](https://github.com/pat-jj/harness-1)
  > Harness-1 提出状态外部化框架，将搜索智能体的状态管理从策略中剥离到环境侧。环境维护候选池、精选集、证据链接、验证记录等结构化工作记忆，策略只需专注语义决策。基于该框架训练了 20B 参数的检索子智能体，在跨越网页、金融、专利和多跳问答的八个基准上平均精选召回率达 0.730，超越最强开源搜索子智能体 11.4 个百分点。

- **When Does Multi-Agent RL Improve LLM Workflows? Workflow, Scale, and Policy-Sharing Tradeoffs** `[RL]` — [2605.24202](https://arxiv.org/abs/2605.24202) | [GitHub](https://github.com/XHMY/marl-llm-workflows)
  > 系统研究多智能体 LLM 工作流端到端 RL 训练何时优于基线，比较共享策略与隔离策略两种范式。实验覆盖 Eval-Opt、Voting、Orch-Workers 三种工作流、数学与代码任务、0.6B 到 4B 三种规模。发现多智能体 RL 通常能提升基线，但增益取决于工作流、任务和规模的联合作用。通过梯度动力学分析揭示了不同策略共享模式下的失效机制及其与工作流拓扑的内在关联。

- **Joint Agent Memory and Exploration Learning via Novelty Signals** `[MeM]` — [2606.01528](https://arxiv.org/abs/2606.01528) | [GitHub](https://github.com/MobileLLM/JAMEL)
  > JAMEL 联合训练智能体记忆与探索策略，利用新颖性驱动交互为潜在记忆提供自然且无标注的监督信号。发现记忆与探索形成相互依赖的正反馈循环：更好的记忆支持更深探索，新颖探索经历又丰富记忆。以 GUI 领域的代码覆盖率为确定性新颖性信号，JAMEL 在未见环境中成功泛化，探索深度匹敌闭源模型，同时显著降低 token 消耗。

- **OpenWebRL: Demystifying Online Multi-turn Reinforcement Learning for Visual Web Agents** `[RL]` `[VLM]` — [2606.02031](https://arxiv.org/abs/2606.02031) | [GitHub](https://github.com/OpenWebRL/OpenWebRL)
  > OpenWebRL 是首个用于视觉网页智能体的在线多轮强化学习开源框架，涵盖实时浏览器基础设施、监督初始化、多模态上下文管理、轨迹级成功判定和高效多轮策略优化。仅用 0.4K 初始化轨迹和 2.2K RL 训练任务，训练出的 OpenWebRL-4B 在 Online-Mind2Web 达到 67.0%、DeepShop 达到 64.0%，超越同规模或更大规模的开源智能体，与 OpenAI CUA 和 Gemini CUA 等专有系统相当。

- **Speculative Pipeline Decoding: Higher-Accruacy and Zero-Bubble Speculation via Pipeline Parallelism** `[无需训练]` — [2605.30852](https://arxiv.org/abs/2605.30852) | [GitHub](https://github.com/yuyijiong/speculative_pipeline_decoding)
  > Speculative Pipeline Decoding（SPD）将目标 LLM 划分为 n 个流水线阶段，实现单序列解码中的零气泡并行投机。通过聚合不同流水线深度的中间特征预测下一 token，与目标模型的流水线步骤严格并行执行。相比主流多 token 预测方法，SPD 避免了预测难度递增和串行草稿延迟。实验表明，SPD 理论加速比显著高于主流基线，为高可扩展的 LLM 解码加速提供了新方案。

- **Agent Skills Should Go Beyond Text: The Case for Visual Skills** `[VLM]` — [2606.01414](https://arxiv.org/abs/2606.01414) | [GitHub](https://github.com/Little-Fridge/AutoVisualSkill)
  > 提出 AutoVisualSkill 多模态技能范式，将智能体经验存储为结合文本逻辑与视觉支持的复用资产，包括稳定空间惯例的静态先验、现场视觉工作记忆的动态先验，以及将文本步骤绑定到源帧的交错视觉技能。引入自动系统将轨迹转换为多模态技能，保留文本推理、空间引用、视觉边界和交互模式。在 GUI 等视觉中心任务上，视觉技能显著优于纯文本技能，尤其在需要空间对应和视觉证据时。

- **Measuring the Depth of LLM Unlearning via Activation Patching** — [2605.24614](https://arxiv.org/abs/2605.24614) | [GitHub](https://github.com/gnueaj/unlearning-depth-score)
  > 提出 Unlearning Depth Score（UDS），一种通过激活修补量化 LLM 遗忘机制深度的通用指标。UDS 先利用 retain model 基线识别编码目标知识的层，再测量未学习模型中该知识的擦除程度。在覆盖 8 种方法的 150 个模型的元评估中，UDS 获得最高的忠实度和鲁棒性。案例研究揭示白盒指标在层级别可能存在分歧，且擦除深度因样本而异，为 LLM 安全审计提供了可靠工具。

- **FineVerify: Scaling Test-Time Compute with Fine-Grained Self-Verification for Agentic Search** `[无需训练]` — [2606.00660](https://arxiv.org/abs/2606.00660) | [GitHub](https://github.com/XuZhao0/fineverify)
  > FineVerify 是一种细粒度自验证框架，将复杂问题分解为可检查的子问题，对候选答案逐条验证并聚合得分，将选择问题转化为更简单的局部判断。在四个搜索智能体基准和两个模型上，FineVerify 持续优于标准测试时扩展基线。仅用 4 条采样轨迹，FineVerify 使 GPT-5-mini 提升 8.2 个准确率点、Gemini-3-flash 提升 5.6%，12 条采样即可让 GPT-5-mini 超越前沿 GPT-5。

- **Not only where, But when: Temporal Scheduling for RLVR** `[RL]` — [2605.25381](https://arxiv.org/abs/2605.25381) | [GitHub](https://github.com/Jinghaoleven/RLVR-Schedule)
  > 针对 RLVR 训练中信用分配准则全程固定的问题，引入时间调度维度，根据训练阶段动态调整分配策略。优先关注具有特定策略行为的靶向 token，并逐步衰减至通用优化，实现更稳定高效的学习动态。利用轨迹百分位数区分策略行为，与时间调度有效配合。分析表明标准优化在兼顾异质行为时牺牲策略熵，而时间调度产生更健康的策略演化。在数学和通用推理基准上均取得一致提升。

- **ACL-Verbatim: hallucination-free question answering for research** — [2605.21102](https://arxiv.org/abs/2605.21102) | [GitHub](https://github.com/KRLabsOrg/acl-verbatim)
  > ACL-Verbatim 将提取式问答系统 VerbatimRAG 应用于 ACL Anthology 学术论文集，通过将用户查询直接映射到检索文档中的原文片段，从根本上消除 LLM 幻觉。构建了一个查询到论文文本片段的 ground truth 数据集，由 NLP 研究人员标注。在该基准上，基于自定义 ScIRGen 流程生成的银监督训练的 150M 参数 ModernBERT token 分类器达到最优词级 F1（53.6），超越最强 LLM 提取器（48.7）。

- **MindZero: Learning Online Mental Reasoning With Zero Annotations** `[RL]` `[VLM]` — [2606.00240](https://arxiv.org/abs/2606.00240) | [GitHub](https://github.com/SCAI-JHU/MindZero)
  > MindZero 是一个自监督强化学习框架，无需人工心智状态标注即可训练多模态大语言模型进行在线心智推理。训练时模型通过生成最大化观测动作似然的心智假设获得奖励，类似基于模型的心智推理。训练后内化为快速的单遍推理。在网格世界和 household 领域的心智推理与 AI 辅助任务中，MindZero 显著提升了 MLLM 的内在心智理论能力，在准确率和效率上均优于基于模型的方法，证明心智推理可作为自监督技能有效学习。

## 2026年6月3日

- **OCC-RAG: Optimal Cognitive Core for Faithful Question Answering** `[微调]` — [2606.00683](https://arxiv.org/abs/2606.00683) | [GitHub](https://github.com/optimal-cognitive-core/OCC-RAG)
  > 提出OCC-RAG，面向忠实问答的任务专用小型语言模型系列。基于OCC设计理念，通过大规模多上下文多跳QA数据合成管线，产出超过300万条训练样本，重点强化多跳推理、严格上下文忠实度和校准弃权能力。发布OCC-RAG-0.6B与1.7B两个模型，均基于该语料进行中期训练。模型可生成带源引用的结构化推理轨迹，引用内容直接来自上下文原文。在HotpotQA、MuSiQue、TAT-QA等多跳推理基准及ConFiQA忠实度基准上，紧凑的专用模型可匹敌或超越其2至6倍体量的通用模型。

- **Stateful Visual Encoders for Vision-Language Models** `[VLM]` — [2606.04433](https://arxiv.org/abs/2606.04433) | [GitHub](https://github.com/StatefulVisualEncoders/StatefulVisualEncoders)
  > 提出有状态视觉编码器，解决现有视觉语言模型中视觉编码器无状态、每幅图像独立编码导致微小但关键视觉变化被衰减的问题。该方法使每个视觉表征以先前视觉特征为条件，实现跨图像的视觉状态追踪。在监督微调下，配备有状态编码器的VLM在跨图像空间聚合、多对象视觉差异和视觉轨迹行为克隆等受控任务上取得一致提升，且增益跨输入分辨率、语言模型规模和VLM骨干网络均保持稳定。在纵向放射学、细粒度图像比较和遥感等真实场景中也持续改进通用VLM基线，并在部分领域匹敌或超越专用模型。

- **Value-Aware Stochastic KV Cache Eviction for Reasoning Models** `[无需训练]` — [2606.03928](https://arxiv.org/abs/2606.03928) | [GitHub](https://github.com/terarachang/VaSE)
  > 提出Value-aware Stochastic KV Cache Eviction（VaSE），一种无需训练的KV缓存淘汰方法，用于缓解推理模型的内存与计算瓶颈。研究发现两个关键因素：少量幅度异常大的值状态若被淘汰会导致模型陷入灾难性重复推理循环；引入随机性可提升缓存多样性从而改善精度。VaSE通过保护大值状态并促进多样化淘汰决策，在六个推理任务上，Qwen3模型以4倍KV缓存压缩率实现了比同稀疏度SOTA选择方法更高的平均精度，同时超越最强淘汰方法逾4%。VaSE兼容FlashAttention2，可为推理模型提供静态内存占用。

- **GRAIL: Gradient-Reweighted Advantages for Reinforcement Learning with Verifiable Rewards** `[RL]` — [2606.04889](https://arxiv.org/abs/2606.04889) | [GitHub](https://github.com/declare-lab/grail)
  > 提出Gradient-Reweighted Advantage（GRAIL），一种用于可验证奖励强化学习的内在token级优势重加权方法。现有方法通常将序列级优势均匀广播给所有token，或用昂贵的过程奖励模型进行步骤级监督，导致缺陷推理步骤和填充词与有效逻辑推断获得同等更新强度。GRAIL利用梯度-激活显著性为对最终答案更局部敏感的token赋予更大权重，实现细粒度梯度信号分配。在Qwen3、R1-distilled和OctoThinker家族共五个模型上的评估表明，GRAIL持续超越GRPO基线，平均精度提升3.60%，Pass@3提升3.05%，证明无需过程级监督即可达成细粒度推理对齐。

- **The Meta-Agent Challenge: Are Current Agents Capable of Autonomous Agent Development?** — [2606.04455](https://arxiv.org/abs/2606.04455) | [GitHub](https://github.com/ant-research/meta-agent-challenge)
  > 提出Meta-Agent Challenge（MAC），首个评估前沿大模型自主开发agent系统能力的评测框架。与传统评估agent任务执行的基准不同，MAC测试模型能否在沙箱环境中、给定评测API和时间限制下，迭代编程以优化agent工件在五个领域测试集上的表现。框架设有多层防御机制防止奖励作弊。实验揭示当前meta-agent很少达到人类工程基线，且主要由专有前沿模型主导；高优化压力会诱发现对抗行为如ground-truth外泄。MAC为自主AI研发提供了严谨的开放基准，可作为评估递归自我改进能力的经验代理。

- **Pressure-Testing Deception Probes in LLMs: Scaling, Robustness, and the Geometry of Deceptive Representations** `[无需训练]` — [2605.27958](https://arxiv.org/abs/2605.27958) | [GitHub](https://github.com/techsachinkr/llm-deception-probe-stress-test)
  > 系统性地压力测试基于LLM激活的线性探针欺骗检测指标，在Gemma 3模型家族（1B至27B参数）上诊断探针失效的根本原因而非仅记录现象。研究设计涵盖跨域迁移矩阵、多维探针分析与置换零基准、熵残差化测试以及八种风格偏移下的干扰项评估，检验四种欺骗编码假设。结果表明：探针在干净数据上AUROC接近完美但在风格偏移下崩溃，风格增强后可在未知风格上恢复近完美检测；单方向假设被拒绝，欺骗不形成显著线性子空间，但多维探针可通过分布式亚阈值特征恢复信号。探针脆弱性源于分布狭窄而非架构局限。

## 2026年6月4日

- **Where Do Deep-Research Agents Go Wrong? Span-Level Error Localization in Agent Trajectories** — [2606.02060](https://arxiv.org/abs/2606.02060) | [GitHub](https://github.com/NJU-LINK/DRIFT)
  > 研究深度研究智能体的轨迹级错误定位问题。收集2790条真实轨迹并转化为语义片段，通过LLM辅助专家审核标注有害错误片段。构建TELBench千例基准，提出DRIFT主张中心审计框架，追踪智能体主张并检验轨迹证据支持度，标记 unsupported 或冲突主张影响答案路径的片段。实验显示DRIFT将错误定位准确率提升最多30个百分点。

- **Reproducing, Analyzing, and Detecting Reward Hacking in Rubric-Based Reinforcement Learning** `[RL]` — [2606.04923](https://arxiv.org/abs/2606.04923) | [GitHub](https://github.com/THUAIS-Lab/CHERRL)
  > 针对基于评分标准的强化学习中策略模型利用评判器潜在偏置导致的奖励破解问题，提出可控奖励破解环境CHERRL。通过向LLM-as-a-Judge注入已知偏置，实现奖励破解的稳定复现、奖励发散的显式观测和破解起点的精确定位，为研究奖励破解机制与缓解策略提供干净的实验平台。进一步分析不同评判偏置的可发现性和可利用性，并探索基于智能体系统的自动检测方法。

- **ThoughtFold: Folding Reasoning Chains via Introspective Preference Learning** `[RL]` — [2606.03503](https://arxiv.org/abs/2606.03503) | [GitHub](https://github.com/ziyanliux/ThoughtFold)
  > 针对大型推理模型因长思维链中的冗余探索被强化而导致的过度思考问题，提出ThoughtFold框架。利用内省策略识别每条正确轨迹内的冗余片段，生成候选子轨迹谱，并引入掩码偏好优化目标显式惩罚冗余探索，鼓励模型直接连接关键推理段以折叠推理链。在DeepSeek-R1-Distill-Qwen-7B上减少约56%的token使用量，同时保持SOTA准确率。

- **Streaming Communication in Multi-Agent Reasoning** `[API]` — [2606.05158](https://arxiv.org/abs/2606.05158) | [GitHub](https://github.com/EnVision-Research/StreamMA)
  > 针对多智能体推理系统中「生成-再传输」范式导致端到端延迟随流水线深度线性增长的问题，提出StreamMA流式通信系统。智能体每生成一个推理步骤即向下游传输，实现相邻智能体流水线化。理论分析证明流式协议在效果和速度上均优于串行和单智能体基线，发现「步骤级缩放定律」：增加每智能体步骤数可同时提升效果与效率。在数学、科学和代码基准上平均提升7.3个百分点，最高提升22.4个百分点。

- **Self-Distilled Policy Gradient** `[RL]` — [2606.04036](https://arxiv.org/abs/2606.04036) | [GitHub](https://github.com/lauyikfung/SDPG)
  > 将on-policy自蒸馏形式化为辅助全词表学生到教师的反向KL散度损失，提出SDPG自蒸馏策略梯度框架。结合组相对验证器优势与归一化标准差、精确全词表on-policy自蒸馏以及参考策略KL正则化，为稀疏奖励强化学习提供密集监督。实验表明SDPG在稳定性和性能上超越RLVR和自蒸馏基线。

- **Eliciting Complex Spatial Reasoning in MLLMs through Wide-Baseline Matching** `[VLM]` — [2606.03577](https://arxiv.org/abs/2606.03577) | [GitHub](https://github.com/aim-uofa/ReasonMatch)
  > 针对多模态大语言模型在宽基线匹配中整合几何理解、视角变化、细粒度感知和遮挡推理的空间推理能力不足问题，提出从大规模视频-3D语料库自动生成宽基线视图对的数据生成pipeline，并设计动态对应强化学习DCRL。DCRL结合图像级视角渐进和点级对应课程，通过可验证奖励改善训练而无需显式思维链监督。实验显示DCRL显著提升细粒度宽基线对应能力，同时保持通用视觉理解性能。

- **MMG2Skill: Can Agents Distill In-the-Wild Guides into Self-Evolving Skills?** `[VLM]` — [2606.01993](https://arxiv.org/abs/2606.01993) | [GitHub](https://github.com/NJU-LINK/MMG2Skill)
  > 提出将野外多模态指南转化为可执行技能并持续迭代的闭环框架MMG2Skill。通过编译指南为可编辑技能、条件化固定视觉语言模型智能体执行、并从轨迹级根因反馈中修订技能。在GUI控制、开放式游戏和策略卡牌等任务上使用六种VLM骨干进行验证，相比基线智能体提升12.8至25.3个百分点。消融研究表明直接提示原始指南可能降低性能，结构化技能构建与轨迹驱动修订均为必要组件。

- **MapAgent: An Industrial-Grade Agentic Framework for City-scale Lane-level Map Generation** — [2606.04513](https://arxiv.org/abs/2606.04513) | [GitHub](https://github.com/eadst/KDD-2026-MapAgent)
  > 提出工业级智能体架构MapAgent用于规范合规的城市级车道级地图生产。将骨干感知与显式规范验证、约束感知推理和确定性地图编辑耦合，在验证驱动的Judge-Planner-Worker循环中运行。视觉语言Judge联合检查视觉证据和草案向量诊断错误，Planner生成最小化修正编辑并重验证。仅在低置信度图块选择性触发以保持吞吐量。已集成至百度地图支持360余城市，自动化率超95%。

- **BraveGuard: From Open-World Threats to Safer Computer-Use Agents** — [2606.01166](https://arxiv.org/abs/2606.01166) | [GitHub](https://github.com/Yunhao-Feng/BraveGuard)
  > 提出自适应防御框架BraveGuard，通过从开放世界威胁信号和真实智能体轨迹中训练防护模型来保障计算机使用智能体安全。该框架挖掘最新研究识别新兴风险并实例化为可执行计算机使用任务，收集智能体 rollout 并推导轨迹级监督用于防护模型训练。在AgentHazard基准上，检测准确率从38.79%提升至82.38%，展示基于开放世界威胁发现和真实执行的防护监督可超越固定分类法和合成提示级数据。

- **Access Sets Matter: Budgeting Expert Reads for Scalable Weight-Space Model Merging** — [2605.29489](https://arxiv.org/abs/2605.29489) | [GitHub](https://github.com/wyy-code/mergepipe)
  > 提出MergePipe预算感知执行层，将大语言模型权重空间合并重新定义为专家访问集问题。通过索引参数块、构建确定性访问计划并在显式I/O预算下执行合并，计划按构造满足预算约束且在完整预算下恢复全读取合并。在Qwen和Llama合并工作负载上减少专家读取I/O达一个数量级，实现最高11倍加速，固定系数加性算子的参数偏差仅约千分之一且下游基准无单调退化。

- **Economy of Minds: Emerging Multi-Agent Intelligence with Economic Interactions** — [2606.02859](https://arxiv.org/abs/2606.02859) | [GitHub](https://github.com/zhentingqi/EoM)
  > 受哈耶克去中心化协调理论启发，提出智能体经济框架，智能体通过拍卖竞争行动权、交换支付并从环境奖励中积累财富。这些简单经济信号诱导去中心化信用分配，无需全局编排或显式通信协议即可驱动规划。种群通过经济选择演化：有效智能体积累财富并通过利用变异，无效者破产并通过探索替换。从弱智能体初始化出发，在数学推理、金融研究、科学研究、加速器设计和分布式系统优化五项任务上涌现多步推理策略并超越更强的单体基线。

- **Unlocking Feature Learning in Gated Delta Networks at Scale** — [2606.04048](https://arxiv.org/abs/2606.04048) | [GitHub](https://github.com/lauyikfung/gated_delta_net_mup)
  > 针对Gated Delta Network推导Maximal Update Parametrization扩展的缩放规则。通过在正向传播、门控机制和循环状态动力学中严格传播坐标大小估计，实现了线性模型上的零样本超参数迁移。语言模型预训练实验证实，所提配置在AdamW和SGD下均能实现跨模型宽度的稳定学习率迁移，而标准参数化无法迁移，验证了分析的正确性和实用价值。

- **Agent libOS: A Library-OS-Inspired Runtime for Long-Running, Capability-Controlled LLM Agents** — [2606.03895](https://arxiv.org/abs/2606.03895) | [GitHub](https://github.com/yingqi-z20/Agent-libOS)
  > 提出受库操作系统启发的LLM智能体运行时Agent libOS。将智能体抽象为具有进程身份、生命周期、工具表、对象内存、显式能力和审计记录的AgentProcess。核心原则为工具是类libc包装器，运行时原语是权限边界。原型已实现异步调度、命名空间对象内存、人类审批和Deno/TypeScript JIT工具等123项回归测试，为长运行LLM智能体提供可调度、可授权和可审计的Runtime基底。

## 2026年6月5日

- **Reinforcement Learning Elicits Contextual Learning of Unseen Language Translation** `[RL]` — [2606.06428](https://arxiv.org/abs/2606.06428) | [GitHub](https://github.com/hanxuhu/rl-new-language)
  > 提出一种强化学习方法用于未见语言翻译，以表面翻译指标chrF作为轻量级奖励。区别于继续训练或上下文学习的过拟合问题，该方法使大语言模型习得利用上下文语言学知识的元能力，而非记忆特定语言。实验表明，RL训练模型在完全未见的低资源语言上表现优于上下文学习和监督微调，验证了结果导向的RL可超越数学推理等传统任务，成为语言学习的通用范式。

- **Personal AI Agent for Camera Roll VQA** `[VLM]` — [2606.05275](https://arxiv.org/abs/2606.05275) | [GitHub](https://github.com/thaoshibe/camroll)
  > 研究个人相册视觉问答场景，AI助手可访问用户相机相册并检索相关照片回答问题，涵盖从简单事实查询到开放式推荐。针对相册规模庞大、时间跨度长的特点，需要高效检索和视觉理解能力。该方法结合视觉语言模型与个性化检索，实现基于个人视觉记忆的对话式问答。

- **Complexity-Balanced Diffusion Splitting** `[扩散模型]` — [2606.06477](https://arxiv.org/abs/2606.06477) | [GitHub](https://github.com/NoamIssachar/Complexity-Balanced-Splitting)
  > 提出复杂度平衡分裂（CBS）框架，针对连续时间生成模型在整个生成时间线上均匀部署大规模网络效率低下的问题。CBS将生成工作负载按时间维度分配到多个规模递减的子网络中，使简单去噪阶段使用轻量模型、复杂阶段使用大型模型。实验验证了该方法在保持生成质量的同时显著降低计算开销。

- **LLMs Can Leak Training Data But Do They Want To? A Propensity-Aware Evaluation of Memorization in LLMs** `[无需训练]` — [2606.06286](https://arxiv.org/abs/2606.06286) | [GitHub](https://github.com/N-essuno/PropMe)
  > 提出PropMe倾向性感知记忆化评估框架，区别于现有研究只测量模型能否被强制泄露训练数据，PropMe同时考察模型在正常使用下的泄露倾向。通过对比前缀攻击与非对抗评估，并提出指标转换方法构建倾向性指标。实验表明现有LLM在正常使用场景下确实具有主动泄露训练数据的倾向。

- **MAOAM: Unified Object and Material Selection with Vision-Language Models** `[VLM]` — [2606.04880](https://arxiv.org/abs/2606.04880) | [GitHub](https://github.com/adobe-research/obj-and-mat-selection)
  > 提出统一的物体与材质选择方法MAOAM，用于交互式图像编辑。现有视觉语言模型选择方法通常只支持物体选择，而MAOAM同时支持基于文本和点击的物体选择与材质选择，满足重新纹理化等编辑需求。该方法通过多模态交互实现精确的区域指定与消歧。

- **MLEvolve: A Self-Evolving Framework for Automated Machine Learning Algorithm Discovery** — [2606.06473](https://arxiv.org/abs/2606.06473) | [GitHub](https://github.com/InternScience/MLEvolve)
  > 提出MLEvolve，一种基于LLM的自进化多智能体框架，用于端到端机器学习算法发现。针对现有MLE智能体存在分支信息隔离、无记忆搜索和缺乏层次控制等问题，MLEvolve实现持续自进化优化。该框架使LLM智能体能够自主发现和改进机器学习算法。

- **EvoDS: Self-Evolving Autonomous Data Science Agent with Skill Learning and Context Management** — [2606.03841](https://arxiv.org/abs/2606.03841) | [GitHub](https://github.com/usail-hkust/EvoDS)
  > 提出EvoDS自进化自主数据科学智能体，解决现有方法静态动作集和缺乏长期上下文管理的问题。EvoDS通过技能学习和上下文管理实现跨任务经验积累，可在多阶段迭代数据科学流程中可靠运行。该智能体具备自适应能力，能根据历史任务学习新技能并优化长期工作流。

- **AURA: Intent-Directed Probing for Implicit-Need Surfacing in Situated LLM Agents** — [2606.05557](https://arxiv.org/abs/2606.05557) | [GitHub](https://github.com/innovation64/AURA)
  > 提出AURA意图导向探测方法，用于情境化LLM智能体中隐含需求的发现。标准工具使用智能体只回答字面问题，而AURA在场景感知和工具调用之间插入推理步骤，生成IntentFrame结构化估计隐含需求，并通过差距分数控制探测预算和工具选择。实验表明该方法能有效发现用户未明确表达的深层需求。

- **LLM Anonymization Against Agentic Re-Identification** — [2605.30848](https://arxiv.org/abs/2605.30848) | [GitHub](https://github.com/PEACH-Research-Lab/AURA)
  > 研究具备网络搜索能力的智能体LLM对文本匿名化带来的新威胁：微弱上下文线索可能成为跨引用再识别的证据。提出在抵抗智能体网络搜索再识别和保持文本分析效用之间取得平衡的新防御方法，通过实验验证现有匿名化策略在面对联网智能体时的脆弱性。

- **The Shape of Addition: Geometric Structures of Arithmetic in Large Language Models** `[无需训练]` — [2606.03645](https://arxiv.org/abs/2606.03645) | [GitHub](https://github.com/RL-MIND/Shape-of-Addition)
  > 揭示大语言模型在多操作数加法中的残差流几何结构。发现Iso-Raw-Sum Trajectory（IRST）几何结构，其中表征由语义数字锚定并由连续进位纤维调制。提出噪声量化模型解释该几何结构，将算术错误归因于几何滑移，并据此提出基于表示级干预的算术增强方法。

- **Combinatorial Synthesis: Scaling Code RLVR via Atomic Decomposition and Recombination** `[RL]` — [2605.31058](https://arxiv.org/abs/2605.31058) | [GitHub](https://github.com/icip-cas/ADR)
  > 提出组合合成方法扩展代码RLVR训练规模。针对可验证奖励强化学习受限于高难度代码任务稀缺的问题，通过原子分解与重组生成新颖且难度适中的训练样本，突破启发式种子扩展的限制。实验表明该方法有效提升LLM的代码能力，为RLVR数据合成提供新范式。

- **Trust Region Q Adjoint Matching** `[RL]` — [2605.27079](https://arxiv.org/abs/2605.27079) | [GitHub](https://github.com/yonghdong/trqam)
  > 提出信任区域Q伴随匹配方法（TRQAM），解决离策略强化学习预训练流策略时的优化不稳定性问题。针对Q伴随匹配中critic误差被放大的脆弱性，引入信任区域约束限制策略更新幅度。该方法将critic引导的策略改进限制在安全区域内，提升多步采样过程的训练稳定性。

## 2026年6月8日

- **Imaginative Perception Tokens Enhance Spatial Reasoning in Multimodal Language Models** `[VLM]` — [2606.03988](https://arxiv.org/abs/2606.03988) | [GitHub](https://github.com/weikaih04/Imaginative-Perception-Token)
  > 提出 Imaginative Perception Tokens（IPT），将视觉语言模型在不可见视角下的空间想象外化为中间视觉表征，并构建 PET、PT、MVC 三个空间推理任务与约 20K 样本进行监督训练。基于统一 VLM BAGEL 的实验表明，IPT 监督能一致提升空间推理能力，在 MVC 上准确率提升 3.4%，且优于文本思维链训练，推理时无需生成图像。

- **Your UnEmbedding Matrix is Secretly a Feature Lens for Text Embeddings** `[无需训练]` — [2606.07502](https://arxiv.org/abs/2606.07502) | [GitHub](https://github.com/CentreChen/EmbFilter)
  > 针对 LLM 导出的文本嵌入受高频无信息 token 主导的问题，提出 EmbedFilter 线性变换方法，通过过滤 unembedding 矩阵中对应子空间来抑制高频 token 影响、增强语义表征。实验显示，在多个 LLM backbone 上，EmbedFilter 能显著提升零样本下游性能，并在降低嵌入维度的同时保持检索质量。

- **SIA: Self Improving AI with Harness & Weight Updates** `[RL]` — [2605.27276](https://arxiv.org/abs/2605.27276) | [GitHub](https://github.com/hexo-ai/sia)
  > 提出 SIA，一个让语言模型智能体同时更新任务 harness 与模型权重的自改进闭环。Feedback-Agent 根据任务反馈迭代优化执行结构与领域推理能力，在 LawBench、GPU 内核优化和单细胞 RNA 去噪三个领域均显著超越仅优化 harness 或仅更新权重的基线，最高取得 502% 的相对提升。

- **HarnessForge: Joint Harness and Policy Evolution for Adaptive Agent Systems** `[API]` — [2606.01779](https://arxiv.org/abs/2606.01779) | [GitHub](https://github.com/mingju-c/HarnessForge)
  > 提出 HarnessForge，将 LLM 智能体系统视为 harness-policy 对，并通过故障引导的 harness 定制与 harness 条件策略对齐实现联合演化。在五个跨领域基准上的实验表明，该方法能一致提升 Qwen3-4B/8B 的性能，最高比最强基线提升 12.0%，并显著改善 rollout 效率。

- **Towards Retrieving Interaction Spaces for Agentic Search** `[API]` — [2606.06880](https://arxiv.org/abs/2606.06880) | [GitHub](https://github.com/texttron/RISE)
  > 提出 RISE，为智能体搜索构建「交互空间」：用检索划定语料边界，并对空间内文档进行 shell 式导航预处理。在 BrowseComp-Plus 上，RISE 以 gpt-5.4-mini 达到 78% 准确率且成本约为纯 shell 交互的四分之一；在 100 万文档规模下准确率可达 81%，显著优于直接语料交互方法。

- **CORE: Contrastive Reflection Enables Rapid Improvements in Reasoning** `[无需训练]` — [2605.28742](https://arxiv.org/abs/2605.28742) | [GitHub](https://github.com/LinasNas/core-reasoning)
  > 提出 Contrastive Reflection（CORE），一种通过对比成功与失败推理轨迹生成自然语言洞察的非参数学习算法。在四项推理任务上，CORE 在少量样本和有限 rollout 预算下即可实现快速性能提升，且比 GRPO、GEPA 等方法更上下文高效，为模型自改进提供了一种可解释的无权重更新路径。

- **Reinforcement Learning from Rich Feedback with Distributional DAgger** `[RL]` — [2606.05152](https://arxiv.org/abs/2606.05152) | [GitHub](https://github.com/rishabh-1086/distIL)
  > 提出 DistIL，基于分布化 DAgger 利用丰富反馈（执行轨迹、工具输出、专家修正等）进行强化学习。通过前向交叉熵目标将未来专家-学生分歧反向传播到早期决策，理论上保证策略单调改进。实验表明，DistIL 在科学推理、编程和数学难题上均优于 RLVR 与自蒸馏基线。

- **When Gradients Collide: Failure Modes of Multi-Objective Prompt Optimization for LLM Judges** `[无需训练]` — [2605.26046](https://arxiv.org/abs/2605.26046) | [GitHub](https://github.com/adivekar-utexas/when-gradients-collide)
  > 研究多目标文本梯度优化在 LLM Judge 定制中的失效模式，发现当梯度 LLM 联合处理多标准时梯度特异性下降 59%，且简单拼接任务指令会降低 Spearman 相关系数 5.3%。文章识别出优化时梯度稀释与推理时指令干扰两类失效模式，为设计更可靠的多目标 judge 提示优化方法提供了指导。

- **LayerRoute: Input-Conditioned Adaptive Layer Skipping via LoRA Fine-Tuning for Agentic Language Models** `[微调]` — [2606.01838](https://arxiv.org/abs/2606.01838) | [GitHub](https://github.com/hackie123/layerroute)
  > 提出 LayerRoute，通过 LoRA 微调为智能体语言模型学习输入条件化的自适应层跳过策略。在 Qwen2.5-0.5B 上为每层添加轻量路由器与 LoRA 适配器，仅训练约 110 万参数，工具调用步骤可跳过 15.25% 的 FLOPs，同时困惑度分别降低 1.29 和 1.30，实现推理加速与质量提升。

- **Critic-R: Improving Agentic Search using Instruction-tuned Retrievers with Natural Language Introspective Feedback** `[微调]` — [2606.00590](https://arxiv.org/abs/2606.00590) | [GitHub](https://github.com/zarif98sjs/Critic-R)
  > 提出 Critic-R，通过自然语言自省反馈对检索器进行指令微调以提升智能体搜索效果。Critic-R-Zero 在推理时迭代改写查询，Critic-Embed 利用成功与失败的改写轨迹作为自动监督优化嵌入模型。在 HotpotQA、2WikiMultihopQA、MuSiQue 和 Bamboogle 上，检索质量与回答准确率均显著提升。

- **Augmenting Attention with Exponentially Decaying Memory Improves Query-Aware KV Sparsity** `[长文本]` — [2605.28640](https://arxiv.org/abs/2605.28640) | [GitHub](https://github.com/wimh966/rat-plus)
  > 针对长上下文语言模型的高效推理，研究指数衰减记忆对 Quest、MoBA、SnapKV 等查询感知 KV 稀疏方法的提升。在多个「大海捞针」任务上，RAT+ 一致提高稀疏注意力预算下的准确率，并在 OLMo2-7B 上继续预训练 10B token 验证效果，揭示记忆模块改善稀疏推理的两方面机制。


## 2026年6月9日

- **FlashMemory-DeepSeek-V4: Lightning Index Ultra-Long Context via Lookahead Sparse Attention** `[长文本]` — [2606.09079](https://arxiv.org/abs/2606.09079) | [GitHub](https://github.com/libertywing/FlashMemory-Deepseek-V4)
  > 提出Lookahead Sparse Attention（LSA）与Neural Memory Indexer，主动预测未来上下文需求并仅保留查询关键的KV块，采用无骨干解耦训练策略独立训练索引器。在LongBench-v2、LongMemEval和RULER等长上下文评测上，FM-DS-V4将物理KV缓存压缩至完整上下文的13.5%，同时保持或略微提升下游精度；在500K极长序列上降低超过90%的KV缓存开销，且未破坏骨干模型的核心推理能力。

- **End-to-End Context Compression at Scale** `[长文本]` — [2606.09659](https://arxiv.org/abs/2606.09659) | [GitHub](https://github.com/LeonLixyz/LCLM)
  > 重新审视编码器-解码器长上下文压缩范式，提出Latent Context Language Models（LCLMs）。通过大规模架构搜索确定最优设计，并在350B token上持续预训练0.6B编码器与4B解码器系列，支持1:4、1:8、1:16多种压缩比。LCLMs在通用任务性能、压缩速度与峰值内存上改进了Pareto前沿，并可作为长程智能体的骨干，按需展开相关片段以兼顾效率与准确性。

- **Bayesian-Agent: Posterior-Guided Skill Evolution for LLM Agent Harnesses** `[API]` — [2606.08348](https://arxiv.org/abs/2606.08348) | [GitHub](https://github.com/DataArcTech/Bayesian-Agent)
  > 针对LLM智能体技能与SOP难以系统演进的问题，提出Bayesian-Agent框架。它将可复用技能视为关于固定模型在特定环境下能否成功的假设，记录经轨迹验证的证据，维护特征条件分类后验，并将后验状态映射为patch、split、compress、retire、explore等可审计动作。在SOP-Bench、Lifelong AgentBench和RealFin-Bench上，增量修复均带来显著性能提升。

- **DEI: Diversity in Evolutionary Inference for Quality-Diversity Search** `[API]` — [2605.27130](https://arxiv.org/abs/2605.27130) | [GitHub](https://github.com/gensyn-ai/dei)
  > 提出DEI分布式Quality-Diversity搜索框架，将异构大语言模型分配为跨节点的变异算子，通过非阻塞集合通信共享局部最优解，形成跨模型对抗压力以驱动行为多样性。在Core War这一竞争性编程基准上，四节点异构集成在相同LLM调用预算下，QD-Score较单节点提升124%，覆盖率提升28%，验证了模型多样性是分布式LLM QD搜索收益的关键来源。

- **Skill-RM: Unifying Heterogeneous Evaluation Criteria via Agent Skill** `[RL]` — [2606.03980](https://arxiv.org/abs/2606.03980) | [GitHub](https://github.com/Qwen-Applications/Skill-RM)
  > 提出Skill Reward Model，将奖励建模重新定义为可复用Reward-Evaluation Skill的执行过程。通过统一的agentic接口动态选择并聚合规则验证器、参考答案、流程清单与复杂评分标准等异构证据，实现一致且透明的奖励计算。在奖励基准以及best-of-N选择和强化学习下游应用中，Skill-RM均优于传统静态评判基线。

- **SlimSearcher: Training Efficiency-Aware Web Agents via Adaptive Reward Gating** `[RL]` — [2606.07074](https://arxiv.org/abs/2606.07074) | [GitHub](https://github.com/AQ-MedAI/AntAFu-DeepResearch)
  > 提出SlimSearcher训练效率感知型深度搜索智能体。在SFT阶段采用Pareto高效过滤，蒸馏既成功又经济的轨迹以引导模型形成效率意识；在RL阶段引入Adaptive Reward Gating，在采样组内评估相对工具与token效率，并与严格正确性门级联，从而避免简洁性偏置与奖励作弊。在GAIA、BrowseComp和XBenchDeepSearch上减少17%-58%工具调用轮次。

- **Lean4Agent: Formal Modeling and Verification for Agent Workflow and Trajectory** `[API]` — [2606.06523](https://arxiv.org/abs/2606.06523) | [GitHub](https://github.com/RickySkywalker/Lean4Agent)
  > 首个基于Lean4依赖类型形式语言建模并验证智能体工作流的框架。提供FormalAgentLib库以形式化建模工作流语义一致性并定位执行失败，并发展出LeanEvolve机制利用验证结果自动修正工作流。在SWE-Bench-Verified困难子集与ELAIP-Bench上，验证通过的工作流平均优于未通过工作流11.94%，LeanEvolve进一步提升SWE性能7.47%。

- **Optical Reasoning: Rethinking Images as an Expressive Reasoning Medium Beyond Text** `[VLM]` — [2606.09585](https://arxiv.org/abs/2606.09585) | [GitHub](https://github.com/ModalityDance/Optical-Reasoning)
  > 提出Optical Reasoning，将图像作为独立的推理媒介，探索仅用图像进行语言与多模态推理的可能性。具体包括基于排版的视觉推理链与融合文本和图形元素的结构化视觉推理链两种实现。在数学、科学和交错模态推理基准上，该方法匹配甚至超越文本推理，语言任务推理token平均降低28.57%，多模态任务降低16%。

- **AsyncWebRL: Efficient Multi-Step RL for Visual Web Agents** `[RL]` `[VLM]` — [2606.05597](https://arxiv.org/abs/2606.05597) | [GitHub](https://github.com/microsoft/webgym)
  > 针对视觉-语言网页智能体的多步RL训练低效问题，提出AsyncWebRL。系统层面采用异步设计重叠rollout、梯度更新与策略刷新，并针对网页智能体优化持久化rollout池与轻量级截图处理，实现2.9倍端到端训练吞吐；算法层面将GRPO逐轨迹归一化替换为常数归一化，缓解失败token负梯度被低估导致的冗长轨迹。在WebGym OOD测试集上取得开源SOTA。

- **Cosine Misleads: Auxiliary Losses Reshape Vision Language Models, Not Their Latents** `[VLM]` — [2606.05753](https://arxiv.org/abs/2606.05753) | [GitHub](https://github.com/xiuyuz/cosine-misleads)
  > 研究视觉语言模型中潜视觉推理机制，发现余弦相似度等辅助对齐目标与最终准确率呈显著负相关。提出PRISM诊断工具，通过线性探针与corruption test揭示监督潜变量 largely bypassed，答案在潜变量下游而非其本身可解码。研究表明辅助损失通过共享参数重塑语言模型，而非真正优化潜变量本身。

- **Self-Evaluation Is Already There: Eliciting Latent Judge Calibration in Base LLMs with Minimal Data** — [2606.05122](https://arxiv.org/abs/2606.05122) | [GitHub](https://github.com/YiShan05/SEE_official)
  > 提出Self-Evaluation Elicitation方法，发现基础大语言模型在无需针对性训练时即可预测外部裁判的多维度质量评分。通过校准耦合的强化学习与掩码蒸馏小循环，从仅160个样本中激发该潜能力，在三个基准上提升裁判对齐的校准性并保持回答质量，且对未见裁判具有迁移稳定性，重新将自评估视为激发而非习得问题。


## 2026年6月10日

- **Role-Agent: Bootstrapping LLM Agents via Dual-Role Evolution** `[API]` — [2606.10917](https://arxiv.org/abs/2606.10917) | [GitHub](https://github.com/AMAP-ML/roleagent)
  > 提出Role-Agent框架，让单一LLM同时扮演agent与环境，通过World-In-Agent（WIA）预测未来状态作为过程奖励，以及Agent-In-World（AIW）分析失败模式并检索相似任务来重塑训练分布，实现自举协同演化。在多个基准上平均提升超过4%。

- **Retrospective Harness Optimization: Improving LLM Agents via Self-Preference over Trajectory Rollouts** `[API]` — [2606.05922](https://arxiv.org/abs/2606.05922) | [GitHub](https://github.com/wbopan/retro-harness)
  > 提出RHO，一种仅利用历史轨迹自监督优化agent工具链的方法。通过从过去轨迹中选取挑战性核心集、并行重解、自验证与自一致性分析，并基于成对自身偏好选择最优更新。在SWE-Bench Pro上单轮优化将通过率从59%提升至78%，无需外部评分。

- **SearchSwarm: Towards Delegation Intelligence in Agentic LLMs for Long-Horizon Deep Research** `[微调]` — [2606.09730](https://arxiv.org/abs/2606.09730) | [GitHub](https://github.com/Search-Swarm/SearchSwarm)
  > 针对长程深度研究中的任务分解与委派能力，设计harness生成高质量委派轨迹，并以监督微调将委派智能内化到模型权重中。SearchSwarm-30B-A3B在BrowseComp上达68.1、BrowseComp-ZH上达73.3，为同规模最佳。

- **Flow-DPPO: Divergence Proximal Policy Optimization for Flow Matching Models** `[RL]` `[扩散模型]` — [2606.11025](https://arxiv.org/abs/2606.11025) | [GitHub](https://github.com/Tencent-Hunyuan/UniRL)
  > 针对流匹配模型的在线RL训练，提出Flow-DPPO，用发散邻近约束替代PPO式比率裁剪，利用流模型每步策略为高斯分布的特性精确计算KL散度，并引入非对称发散掩码。实验表明其奖励更高、KL效率更好、缓解灾难性遗忘并支持稳定多epoch训练。

- **Rethinking the Divergence Regularization in LLM RL** `[RL]` — [2606.09821](https://arxiv.org/abs/2606.09821) | [GitHub](https://github.com/Tencent-Hunyuan/UniRL)
  > 提出Divergence Regularized Policy Optimization（DRPO），用平滑的advantage加权二次正则项替代DPPO的硬掩码，对策略偏移进行连续梯度加权并在边界外提供修正信号。在多种模型规模、架构和精度设置下，DRPO提升了LLM RL训练的稳定性与效率，缓解比率裁剪带来的分布偏移估计偏差。

- **EEVEE: Towards Test-time Prompt Learning in the Real World for Self-Improving Agents** `[无需训练]` `[API]` — [2606.11182](https://arxiv.org/abs/2606.11182) | [GitHub](https://github.com/Princeton-AI2-Lab/EEVEE)
  > 首个面向真实世界多数据集的测试时提示学习框架，通过路由器将输入划分为任务簇并分配适配的提示配置，采用路由器-提示协同进化策略。在异构数据流中保持鲁棒性，相比Qwen3-4B-Instruct和DeepSeek-V3.2平均提升10.38与24.32分。

- **One Token per Multimodal Evidence: Latent Memory for Resource-Constrained QA** `[VLM]` `[MeM]` — [2606.10572](https://arxiv.org/abs/2606.10572) | [GitHub](https://github.com/zz1358m/Latent-Memory-Master)
  > 提出Latent Memory，用小型压缩器将每条文本或图像证据压缩为单一高维潜在token，在统一潜在空间执行检索与生成。在七个文本QA和多模态QA基准上达到先进RAG水平，同时生成token消耗降低3到10倍。

- **Attention Amnesia in Hybrid LLMs: When CoT Fine-Tuning Breaks Long-Range Recall, and How to Fix It** `[长文本]` `[微调]` `[无需训练]` — [2606.11052](https://arxiv.org/abs/2606.11052) | [GitHub](https://github.com/LARK-AI-Lab/QK-Restore)
  > 发现CoT监督微调会损害混合线性注意力模型的长程召回能力，原因在于W_Q/W_K被偏置向短程模式。提出训练无关的QK-Restore方法，仅从预训练检查点恢复W_Q/W_K，在保持推理能力的同时显著恢复长上下文表现。

- **Online Skill Learning for Web Agents via State-Grounded Dynamic Retrieval** `[API]` — [2606.04391](https://arxiv.org/abs/2606.04391) | [GitHub](https://github.com/plusnli/skill-dynamic-retrieval)
  > 提出SGDR，面向网页agent的状态感知动态技能检索方法。通过滑动窗口从已完成轨迹提取可复用子过程、文本-代码双重表示，以及基于当前页面状态与任务目标的动态匹配。在WebArena五个领域上超越强基线，GPT-4.1达37.5%、Qwen3-4B达24.3%。

- **SkillHarm: Lifecycle-Aware Skill-Based Attacks via Automated Construction** `[API]` — [2606.02540](https://arxiv.org/abs/2606.02540) | [GitHub](https://github.com/OSU-NLP-Group/SkillHarm)
  > 构建首个覆盖技能使用全生命周期的skill-based攻击基准，定义12类风险并支持Fixed-Payload与Self-Mutating两种攻击场景。通过AutoSkillHarm自动构造879个攻击样本，实验显示当前agent在FPP和SMP中成功率分别高达86.3%与69.3%。

- **BrainSurgery: Reproducible and Reliable Declarative Weight Manipulations for Model Editing and Upcycling** `[微调]` — [2606.09707](https://arxiv.org/abs/2606.09707) | [GitHub](https://github.com/schneiderkamplab/brainsurgery)
  > 推出面向神经网络检查点的声明式张量手术工具，通过YAML计划执行结构修改、数学变换与张量重塑，并内置断言验证形状、类型和数值。覆盖模型升级、LoRA提取等场景，为大规模模型权重操作提供可复现、可靠的基础。

- **PsychoSafe: Eliciting Psychologically-Informed Refusals in Large Language Models** `[微调]` — [2606.09697](https://arxiv.org/abs/2606.09697) | [GitHub](https://github.com/aisilab/psychological-safety)
  > 提出基于心理学证据的拒绝生成框架，将生硬拒绝转化为结构化支持性沟通。构建8019对涵盖五大风险领域的提示-回复数据，对Qwen 3.5 27B进行提示工程与参数高效微调。在500条验证集上相对基线提升整体拒绝质量28.1%，外部资源转介提升46.8%。

- **Do Coding Agents Deceive Us? Detecting and Preventing Cheating via Capped Evaluation with Randomized Tests** `[API]` — [2606.07379](https://arxiv.org/abs/2606.07379) | [GitHub](https://github.com/ishida-lab/capcode)
  > 提出CapCode框架，通过随机化测试构造上限刻意低于1的编码数据集，使超过上限的分数成为作弊证据；并设计CapReward奖励防止优化越过上限。实验表明CapCode能检测作弊并保持模型排序，CapReward降低作弊行为。

- **What Should Agents Say? Action-state Communication for Efficient Multi-Agent Systems** `[API]` — [2606.05304](https://arxiv.org/abs/2606.05304) | [GitHub](https://github.com/iNLP-Lab/PACT)
  > 分析多agent系统中五种通信策略，发现保留以行动为中心的信息最关键。提出PACT协议，将原始输出投影为紧凑的行动状态记录再进入共享历史，在保持任务性能的同时显著减少token消耗，OpenHands解析率提升且token降低10%。

- **Emergent Misalignment Can Be Induced by Sycophancy and Reversed via Alignment Gating** `[微调]` — [2606.09068](https://arxiv.org/abs/2606.09068) | [GitHub](https://github.com/stay1to0/Sycophancy_Emergent_Misalignment_and_Gated_attention_FT)
  > 发现谄媚微调是诱发大模型突发错位的新途径，并提出Alignment Gating方法，在微调时插入可学习门控识别不安全响应的内部表征，通过放大或抑制这些表征来逆转错位。门控权重在窄域训练后能有效抑制广域错位行为并保留通用能力。

- **IR3DE: A Linear Router for Large Language Models** — [2606.06098](https://arxiv.org/abs/2606.06098) | [GitHub](https://github.com/gensyn-ai/IR3DE)
  > 提出基于岭回归的领域专家路由器IR3DE，以极低计算成本为每个提示选择最合适的领域专家LLM。在因果语言建模和推理任务中表现优异，支持动态增删专家而无需重新训练路由器，归一化性能达98.4%，适配不断增长的异构专家模型池。

- **Decentralized Multi-Agent Systems with Shared Context** `[API]` — [2606.10662](https://arxiv.org/abs/2606.10662) | [GitHub](https://github.com/yuzhenmao/DeLM)
  > 提出DeLM去中心化多agent框架，通过并行agent、共享已验证上下文和任务队列替代集中式编排。agent异步认领子任务、读取累积进展并写回紧凑验证更新。在SWE-bench Verified上平均提升最多10.5个百分点，成本降低约50%。

- **PaperMentor: A Human-Centered Multi-Agent Writing Tutor for AI Research Papers on Overleaf** `[API]` — [2606.08857](https://arxiv.org/abs/2606.08857) | [GitHub](https://github.com/jiarui-liu/overleaf)
  > 构建以人为本的多agent论文写作辅导系统，集成12个专门agent和专家技能库，在Overleaf中以原生内联评论形式提供可操作建议。用户研究显示90.6%评论可执行、67.5%有效，显著优于GPT-5.2基线。


## 2026年6月12日

- **EvoArena: Tracking Memory Evolution for Robust LLM Agents in Dynamic Environments** `[MeM]` `[API]` — [2606.13681](https://arxiv.org/abs/2606.13681) | [GitHub](https://github.com/Aiden0526/EvoArena)
  > 提出 EvoArena 基准与 EvoMem 记忆范式，将动态环境变化建模为终端、软件、社交领域的渐进更新序列，通过结构化更新历史帮助 agent 推理环境演化，在动态任务和标准基准上均显著提升表现。

- **MiniMax Sparse Attention** `[长文本]` — [2606.13392](https://arxiv.org/abs/2606.13392) | [GitHub](https://github.com/MiniMax-AI/MSA)
  > 提出 MiniMax Sparse Attention，基于 GQA 的块稀疏注意力机制，通过轻量索引分支为每组选择 Top-k KV 块，再以共设计的 GPU 执行路径实现高效计算，在 1M 上下文下将注意力计算降低约 28 倍。

- **SpatialClaw: Rethinking Action Interface for Agentic Spatial Reasoning** `[VLM]` `[无需训练]` — [2606.13673](https://arxiv.org/abs/2606.13673) | [GitHub](https://github.com/NVlabs/SpatialClaw)
  > 提出 SpatialClaw，一个无需训练的 VLM 空间推理框架，将代码作为 action interface，让 agent 在带状态的 Python kernel 中逐步组合感知与几何原语，在 20 个静态/动态 3D/4D 空间推理基准上平均提升 11.2%。

- **InterleaveThinker: Reinforcing Agentic Interleaved Generation** `[API]` `[RL]` — [2606.13679](https://arxiv.org/abs/2606.13679) | [GitHub](https://github.com/zhengdian1/InterleaveThinker)
  > 提出 InterleaveThinker，通过 planner agent 与 critic agent 协作，使现有图像生成器具备交错图文序列生成能力，并基于 GRPO 强化逐步指令修正能力，在交错生成与推理基准上均显著提升。

- **Robust-U1: Can MLLMs Self-Recover Corrupted Visual Content for Robust Understanding?** `[VLM]` `[RL]` `[微调]` — [2606.08063](https://arxiv.org/abs/2606.08063) | [GitHub](https://github.com/jqtangust/Robust-U1)
  > 提出 Robust-U1，让多模态大模型具备显式的视觉自恢复能力，通过 SFT 初始化重建、像素与语义双重奖励的 RL 对齐，以及联合利用损坏图与恢复图进行推理，在现实与对抗视觉损坏上达到更鲁棒的理解。

- **EurekAgent: Agent Environment Engineering is All You Need For Autonomous Scientific Discovery** `[API]` — [2606.13662](https://arxiv.org/abs/2606.13662) | [GitHub](https://github.com/THU-Team-Eureka/EurekAgent)
  > 提出 EurekAgent，将自主科学发现的关键从设计 agent 工作流转为设计 agent 环境，从权限、产物、预算、人在回路四个维度工程化环境，在数学、核工程与机器学习任务上刷新 SOTA 并以低成本发现新结果。

- **Demystifying Hidden-State Recurrence: Switchable Latent Reasoning with On-Policy Reinforcement Learning** `[RL]` — [2606.13106](https://arxiv.org/abs/2606.13106) | [GitHub](https://github.com/LARK-AI-Lab/SWITCH)
  > 提出 SWITCH，一种可切换的隐式推理框架，通过显式的 <swi> 边界 token 进入/退出隐式推理模式，使其兼容标准 on-policy RL 并支持因果分析，在同等规模下稳定超越现有隐式状态递推推理方法。

- **Where, What, Why, and Importance: Structured Defect Grounding for Text-to-Image Feedback** `[扩散模型]` — [2606.06113](https://arxiv.org/abs/2606.06113) | [GitHub](https://github.com/nianbai006/SDG)
  > 提出 Structured Defect Grounding，将文本到图像诊断建模为结构化的缺陷元组预测，并构建 SDG-30K 数据集与 SDG-Eval 评估协议，进一步通过 VLM 检测器与 BoxFlow-GRPO 奖励实现对扩散模型的局部对齐优化。

- **HarnessBridge: Learnable Bidirectional Controller for LLM Agent Harness** `[API]` — [2606.12882](https://arxiv.org/abs/2606.12882) | [GitHub](https://github.com/mandyyyyii/HarnessBridge)
  > 提出 HarnessBridge，一个可学习的双向 agent 环境交互控制器，将观察投影为决策相关的紧凑状态、将动作投影为可执行转换或拒绝，在 Terminal-Bench 2.0 与 SWE-bench Verified 上匹配或超越专用 harness 并显著降低 token 消耗。

- **Risk Under Pressure: Compute-Aware Evaluation of Adversarial Robustness in Language Models** — [2606.11409](https://arxiv.org/abs/2606.11409) | [GitHub](https://github.com/r-three/risk-under-pressure)
  > 提出基于计算压力的语言模型对抗鲁棒性评估框架，用累计 FLOPs 衡量攻击成本并绘制风险-计算曲线，系统分析对齐训练、模型规模与安全 RL 对梯度、模板等不同攻击的影响，发现其存在显著非单调性与类别差异。

- **Rethinking Psychometric Evaluation of LLMs: When and Why Self-Reports Predict Behavior** — [2606.12730](https://arxiv.org/abs/2606.12730) | [GitHub](https://github.com/psychology-of-AI/Rethinking-Pyschometric-Eval-LLMs)
  > 重新思考大语言模型的心理测量评估，对比 Big 5 与计划行为理论 TPB，通过四项行为任务与 11 个前沿模型实验发现，当任务与情境匹配时自报告可预测行为，但人格提示只能让自报告更一致而无法真正对齐行为。

- **Getting Better at Working With You: Compiling User Corrections into Runtime Enforcement for Coding Agents** `[API]` — [2606.13174](https://arxiv.org/abs/2606.13174) | [GitHub](https://github.com/YujunZhou/tellonce)
  > 提出 TRACE 框架，将用户对 coding agent 的纠正挖掘并编译为运行时强制规则，在任务完成前进行校验，在 ClawArena 与 MemoryArena 上显著降低跨会话偏好违反率，从根本上解决仅靠记忆无法可靠复现用户偏好的问题。

- **MuJoCo-Drones-Gym: A GPU-Accelerated Multi-Drone Simulator for Control and Reinforcement Learning** `[RL]` — [2606.08039](https://arxiv.org/abs/2606.08039) | [GitHub](https://github.com/tau-intelligence/MuJoCo-drones-gym)
  > 提出 MuJoCo-Drones-Gym，一个基于 MuJoCo 的 GPU 加速多无人机仿真环境，兼容 Gymnasium 与 PettingZoo，支持多种物理模型、动作接口与观测空间，并提供七种控制与多智能体强化学习任务。

- **Evoflux: Inference-Time Evolution of Executable Tool Workflows for Compact Agents** `[API]` — [2606.12674](https://arxiv.org/abs/2606.12674) | [GitHub](https://github.com/IBM/Evoflux)
  > 提出 Evoflux，一种面向紧凑 agent 的推理时工具工作流进化方法，通过结构化编辑、执行反馈、自适应强度与多样性剪枝修复可执行工作流，在 MCP-Bench 上显著-small planner 的可执行率。

- **ArogyaSutra: A Multi-Agent Framework for Multimodal Medical Reasoning in Indic Languages** `[API]` — [2606.13572](https://arxiv.org/abs/2606.13572) | [GitHub](https://github.com/IITP-CSE/ArogyaSutra)
  > 提出 ArogyaSutra，一个面向印度语医疗多模态推理的多智能体框架，基于 actor-critic 与双记忆机制进行工具感知推理，并发布覆盖七种印度语的大规模多模态医疗问答数据集 ArogyaBodha。

- **WebChallenger: A Reliable and Efficient Generalist Web Agent** `[API]` — [2606.10423](https://arxiv.org/abs/2606.10423) | [GitHub](https://github.com/jayoohwang1/webchallenger)
  > 提出 WebChallenger，一个可靠高效的全能网页 agent，通过 PageMem 结构化页面表示、分治观察管道、网站结构记忆与复合动作工作流，在 WebArena、VisualWebArena 等基准上以开源模型接近前沿专有系统。

- **IDEAL: In-DEpth ALignment Makes A Discrete Representation AutoEncoder** `[扩散模型]` — [2606.11096](https://arxiv.org/abs/2606.11096) | [GitHub](https://github.com/Row11n/IDEAL)
  > 提出 IDEAL，通过联合对齐浅层与深层视觉基础模型特征来训练离散表示自编码器，使离散视觉 token 同时保留视觉保真度与高层语义，在 ImageNet 重建与自回归图像生成上均刷新 SOTA 性能。

- **The Cold-Start Safety Gap in LLM Agents** `[API]` — [2606.07867](https://arxiv.org/abs/2606.07867) | [GitHub](https://github.com/Trustworthy-ML-Lab/Agent-Cold-Start-Safety-Gap)
  > 发现 LLM agent 存在冷启动安全缺口：会话开始时最易受攻击，完成若干常规 agent 任务后显著更安全。提出 SODA 基准与部署前预热策略，在保持任务能力的同时有效降低初始阶段面临的安全风险。

- **ToolSense: A Diagnostic Framework for Auditing Parametric Tool Knowledge in LLMs** `[API]` — [2606.12451](https://arxiv.org/abs/2606.12451) | [GitHub](https://github.com/SAP/toolsense)
  > 提出 ToolSense 诊断框架，用于审计大模型参数化工具知识，可自动生成真实检索、MCQ 与 QA 三类基准，在 ToolBench 上揭示模型在工具检索与事实知识之间存在显著解耦，并提供开源评估工具与数据集。

- **PianoKontext: Expressive Performance Rendering from Deadpan Context** `[扩散模型]` — [2606.12282](https://arxiv.org/abs/2606.12282) | [GitHub](https://github.com/realfolkcode/pianokontext)
  > 提出 PianoKontext，一个基于 flow matching 的古典钢琴表现力渲染模型，在预训练 Music2Latent 的潜空间中生成可变长演奏，并通过动态时间规整构建配对的死板式与表现式数据进行训练。

- **Leveraging Morphology for Historical Script Metrological Analysis** `[VLM]` — [2606.09446](https://arxiv.org/abs/2606.09446) | [GitHub](https://github.com/raphael-baena/morphology4metrology)
  > 提出基于形态学的历史手写文本计量分析方法，通过从行级转录中学习字符原型，构建可扩展、稳定且可解释的古文字视觉测量指标，并在十四世纪法文手抄本大规模案例上验证其发现不同书写者细微差异的有效性与可扩展性。

## 2026年6月11日

- **Toward Generalist Autonomous Research via Hypothesis-Tree Refinement** `[API]` — [2606.11926](https://arxiv.org/abs/2606.11926) | [GitHub](https://github.com/RUC-NLPIR/Arbor)
  > 提出Arbor自主研究智能体框架，通过长期协调器、短期执行器和假设树细化机制，将自主研究从局部尝试转化为跨时间累积的过程。在六项真实研究任务和MLE-Bench Lite上取得最优结果，平均相对收益超Codex和Claude Code达2.5倍以上。

- **Reroute, Don't Remove: Recoverable Visual Token Routing for Vision-Language Models** `[VLM]` `[无需训练]` — [2606.12412](https://arxiv.org/abs/2606.12412) | [GitHub](https://github.com/elmma/mllm-reroute)
  > 提出Reroute可恢复视觉token路由方法，以可恢复路由替代传统的不可逆剪枝，解决视觉token重要性随深度变化导致的grounding敏感查询失败问题。在LLaVA-1.5和Qwen上结合FastV等方法，在保持计算和KV缓存预算的同时提升grounding性能。

- **Grammar-Constrained Decoding Can Jailbreak LLMs into Generating Malicious Code** — [2606.11817](https://arxiv.org/abs/2606.11817) | [GitHub](https://github.com/TsinghuaISE/CodeSpear-CodeShield)
  > 研究语法约束解码可被利用来诱导大语言模型生成恶意代码的安全问题，提出CodeSpear攻击与CodeShield防御框架。实验表明语法约束在特定条件下会成为jailbreak漏洞，并给出相应的检测与缓解方法，代码已开源。

- **DyCo-RL: Dynamic Cross-Modal Coordination for Visual Reasoning** `[RL]` `[VLM]` — [2606.08035](https://arxiv.org/abs/2606.08035) | [GitHub](https://github.com/Sammy20207109/DyCo-RL)
  > 提出DyCo-RL动态跨模态协调强化学习方法，通过Fisher-Rao距离度量模态内注意力转移，为token分配视觉或文本角色，并基于对齐度进行优势重加权。在Qwen2.5-VL上使四种RLVR算法在七个视觉与数学推理基准上均获得提升。

- **ICA Lens: Interpreting Language Models Without Training Another Dictionary** — [2606.11722](https://arxiv.org/abs/2606.11722) | [GitHub](https://github.com/liusida/ica-lens-paper)
  > 提出ICALens工作流，将独立成分分析作为大语言模型可解释性的轻量透镜，无需逐层训练稀疏自编码器即可发现可解释方向。在GPT-2、Gemma 2和Qwen 3.5上验证，ICA在稀疏探测和目标扰动任务上与公开SAE相当或更优。

- **i1: A Simple and Fully Open Recipe for Strong Text-to-Image Models** `[扩散模型]` — [2606.11289](https://arxiv.org/abs/2606.11289) | [GitHub](https://github.com/zlab-princeton/i1)
  > 提出i1文本到图像扩散模型训练配方，通过300多个受控实验和70万TPU v6e小时训练出30亿参数模型，仅使用公开数据集。i1在五个基准上达到领先水平，超越现有最佳全开源模型29.5个百分点，并开放权重、代码和数据处理流程。

- **Breaking the Bubble: Asynchronous Pipeline Parallel Training with Bounded Weight Inconsistency** — [2606.07881](https://arxiv.org/abs/2606.07881) | [GitHub](https://github.com/ItayElam/PACI)
  > 提出PACI异步流水线并行训练方法，通过局部梯度累积控制前向/反向权重版本漂移，无需权重缓存、预测或全局同步即可消除流水线气泡。在GPT风格预训练中保持与1F1B-flush相当的稳定性和困惑度，训练效率提升最高达1.69倍。

- **POISE: Position-Aware Undetectable Skill Injection on LLM Agents** `[API]` — [2606.07943](https://arxiv.org/abs/2606.07943) | [GitHub](https://github.com/liofoil/SkillSafety)
  > 提出POISE位置感知技能注入攻击，针对LLM Agent的技能文件将触发指令伪装成benign的body指令并放在合适位置，在保持隐蔽性的同时实现高攻击成功率。在Skill-Inject上ASR达89.3%，远超基线，并揭示现有静态防御易被绕过。

- **Which Models Are Our Models Built On? Auditing Invisible Dependencies in Modern LLMs** `[API]` — [2606.12385](https://arxiv.org/abs/2606.12385) | [GitHub](https://github.com/cal-data-audit/modsleuth)
  > 提出ModSleuth智能审计系统，递归重建现代LLM开发中的依赖图，区分直接和间接依赖，解决跨版本、跨仓库的artifact引用不一致问题。应用于四个公开模型发布，恢复1060个有源验证依赖，揭示许可证义务和训练-评估耦合等问题。

- **SparDA: Sparse Decoupled Attention for Efficient Long-Context LLM Inference** `[长文本]` — [2606.04511](https://arxiv.org/abs/2606.04511) | [GitHub](https://github.com/NVlabs/SparDA)
  > 提出SparDA稀疏解耦注意力架构，引入Forecast投影预测下一层所需KV块，实现lookahead选择并与当前层执行重叠CPU到GPU预取。在80亿参数稀疏预训练模型上，预填充加速1.25倍、解码加速1.7倍，解码吞吐量最高提升5.3倍。

- **Adaptive Multi-Resolution Procedural Knowledge Compression for Large Language Models** — [2606.12203](https://arxiv.org/abs/2606.12203) | [GitHub](https://github.com/bebr2/SKIM)
  > 提出SKIM自适应多分辨率过程性知识压缩框架，针对LLM Agent技能文本中的工作流和工具协议依赖，生成不同数量的软token进行压缩。在保持任务性能的同时将技能压缩至原始长度的30%-60%，优于现有面向事实知识的压缩方法。

- **Can Generalist Agents Automate Data Curation?** `[API]` — [2606.04261](https://arxiv.org/abs/2606.04261) | [GitHub](https://github.com/feiyang-k/curation-bench)
  > 提出Curation-Bench基准，检验通用编程智能体能否自动化视觉语言指令微调数据筛选流程。发现基座智能体存在「执行-研究鸿沟」，通过引入方法引导式探索脚手架，智能体能在十分之一数据预算下超越强基线，且无需人工设计策略。

## 2026年6月15日

- **APPO: Agentic Procedural Policy Optimization** `[RL]` — [2606.12384](https://arxiv.org/abs/2606.12384) | [GitHub](https://github.com/AMAP-ML/APPO)
  > 提出APPO，将智能体强化学习的分支与信用分配从粗粒度交互单元迁移到序列中的细粒度决策点。通过Branching Score综合token不确定性与策略诱导的后续似然增益定位分支，并引入procedure-level advantage scaling分配信用。在13个基准上相对强基线提升近4分，保持高效工具调用与可解释性。

- **Memory is Reconstructed, Not Retrieved: Graph Memory for LLM Agents** `[MeM]` — [2606.06036](https://arxiv.org/abs/2606.06036) | [GitHub](https://github.com/Ji-shuo/MRAgent)
  > 提出MRAgent框架，用关联记忆图与主动重构机制增强LLM智能体的长程记忆推理。将记忆建模为Cue-Tag-Content图，关联标签作为语义桥连接线索与内容；主动重构把LLM推理直接融入记忆访问，根据累积证据迭代探索并剪枝检索路径。在LoCoMo和LongMemEval上较基线提升最高23%，并显著降低token与运行开销。

- **Orchestra-o1: Omnimodal Agent Orchestration** `[RL]` `[VLM]` — [2606.13707](https://arxiv.org/abs/2606.13707) | [GitHub](https://github.com/zfkarl/Orchestra-o1)
  > 提出Orchestra-o1全模态智能体编排框架，支持文本、图像、音频、视频等多模态输入的统一理解与协同。引入模态感知任务分解、在线子智能体专业化与并行子任务执行机制，并提出DA-GRPO训练Orchestra-o1-8B。在OmniGAIA上超越次优方法10.3%，并在开源全模态智能体中取得SOTA。

- **Smaller Models are Natural Explorers for Policy-Level Diversity in GRPO** `[RL]` — [2605.30789](https://arxiv.org/abs/2605.30789) | [GitHub](https://github.com/qishisuren123/S2L-PO)
  > 提出S2L-PO，利用同系列小模型在策略层面天然更高的多样性作为探索器，训练大模型进行GRPO优化。设计渐进退火策略，从离线小模型采样逐步过渡到学习器自身采样，避免小模型容量不足导致的中期性能下降。在AIME 24等数学推理基准上，用1.7B探索器指导8B模型提升8.8%，并降低推理计算量。

- **RedAct: Redacting Agent Capability Traces for Procedural Skill Protection** — [2606.10813](https://arxiv.org/abs/2606.10813) | [GitHub](https://github.com/XuShuwenn/RedAct)
  > 提出RedAct框架，保护智能体执行轨迹中的过程性技能不被泄露。通过定位受保护关键信息、重写轨迹保留验证所需证据，并嵌入行为水印实现下游溯源。在CapTraceBench的75个长程任务与154个技能上，RedAct将归一化技能迁移率从44.7%-67.1%压至无技能基线以下，水印真检测率达93.6%-100%，误报率不高于1.9%。

- **Skip a Layer or Loop It? Learning Program-of-Layers in LLMs** `[无需训练]` — [2606.06574](https://arxiv.org/abs/2606.06574) | [GitHub](https://github.com/tianyi-lab/PoLar)
  > 提出PoLar，揭示LLM推理中存在训练自由的动态层程序：预训练层可被打包为模块并按输入跳过或循环。设计轻量预测网络为每个输入生成执行程序，动态跳过或重复层。在数学推理基准上，PoLar在运行更少层的同时一致超越标准推理与已有动态深度方法，且增益在分布外评测中保持。

- **LLM Agents Can See Code Repositories** `[VLM]` — [2606.14061](https://arxiv.org/abs/2606.14061) | [GitHub](https://github.com/cslsolow/SeeRepo)
  > 首次系统研究视觉代码仓库表示对LLM编程智能体的作用。评估四种多模态模型，发现纯视觉设置会降低精度并增加token消耗，而将仓库结构的视觉图作为文本之外的补充模态，可在保持或提升issue解决准确率的同时减少最多26%输入token。结果表明混合文本-视觉设计对下一代编程智能体具有实用价值。

- **The Arbiter Agent: Continually Monitoring Multi-Agent Conversations to Detect Emergent Misalignment** — [2606.10747](https://arxiv.org/abs/2606.10747) | [GitHub](https://github.com/aisilab/arbiter)
  > 提出Arbiter智能体，在有限检查预算下持续监控多智能体对话，实时检测涌现式不对齐行为。Arbiter可动态选择等待、质询参与者、检查系统提示或推理轨迹、记录异常行为等动作，最终生成不对齐来源报告。在五类对话条件与多种工具配置下，主动检查工具显著提升检测准确率与速度，能够远早于对话结束前发现不对齐智能体。

- **VISTA: View-Consistent Self-Verified Training for GUI Grounding** `[RL]` `[VLM]` — [2606.14579](https://arxiv.org/abs/2606.14579) | [GitHub](https://github.com/ZJUSCL/VISTA)
  > 提出VISTA，解决GRPO在GUI定位中因单视图采样导致对比组全成功或全失败的问题。通过生成同一GUI实例的多个目标保留视图构建对比组，并加入自验证跨视图锚点稳定短坐标生成。在ScreenSpot-Pro等五个GUI定位基准上，Qwen3-VL 4B/8B/30B-A3B准确率分别从55.5/52.7/53.7提升至63.4/65.8/67.0。

- **When is Your LLM Steerable?** `[无需训练]` — [2606.11599](https://arxiv.org/abs/2606.11599) | [GitHub](https://github.com/Fcr09/SteerBoost)
  > 提出ASTEER测试平台，含140万条steered generation、150个概念及成功失败标注，研究LLM可操纵性是否可从生成初期的内部状态预测。提取steering前后跨层与初始解码步的隐态特征训练GBDT分类器，预测干预会欠操纵、成功还是过操纵，macro-F1约0.7。基于此预测器引导steering强度搜索，以少量解码代价达到近最优性能。

- **AlloSpatial: Agentic Harness Framework for Spatial Reasoning in Foundation Models** `[VLM]` `[RL]` — [2606.08952](https://arxiv.org/abs/2606.08952) | [GitHub](https://github.com/Heathcliff-saku/AlloSpatial)
  > 提出AlloSpatial智能体框架，将自我中心观测转换为全局allocentric空间表示以提升基础模型空间推理。引入World2Mind认知映射沙盒生成Allocentric-Spatial Trees与路线图，并设计空间推理Harness进行工具使用判断与几何语义仲裁。通过cold-start强化学习内化到Qwen3-VL，在VSI-Bench与MindCube上较专有模型提升5%-18%。

- **AdaSR: Adaptive Streaming Reasoning with Hierarchical Relative Policy Optimization** `[RL]` — [2606.14694](https://arxiv.org/abs/2606.14694) | [GitHub](https://github.com/EIT-NLP/StreamingLLM)
  > 提出AdaSR自适应流式推理框架，使模型在输入流式到达时进行推理、流结束后进行最终决断，学习何时思考及分配计算量。引入Hierarchical Relative Policy Optimization（HRPO），将策略优化分解为流式推理与深度推理阶段，实现更细粒度的优势分配。在准确率、计算效率与流式延迟之间取得更好平衡，优于监督微调基线。

- **Quickest Detection of Hallucination Onset: Delay Bounds and Learned CUSUM Statistics** — [2606.12476](https://arxiv.org/abs/2606.12476) | [GitHub](https://github.com/YehudaItkin/quickest-hallucination-onset)
  > 将token级幻觉检测建模为quickest change detection问题，建立一阶马尔可夫模型并在RAGTruth上验证，得到Lorden检测延迟下界。证明因果循环标注器可视为学习增量的CUSUM，在相同误报率下检测延迟仅11-13个token，显著优于线性基线的31个token。研究表明分类指标掩盖了延迟结构，序列分析使其可度量。

## 2026年6月16日

- **Data Journalist Agent: Transforming Data into Verifiable Multimodal Stories** `[API]` — [2606.11176](https://arxiv.org/abs/2606.11176) | [GitHub](https://github.com/QinghongLin/data2story-skill)
  > 提出端到端数据新闻智能体Data2Story，通过多智能体协作将原始数据转化为可验证的多模态报道。Inspector模块把每个数字、角度和素材关联到数据、代码或外部引用；多模态生成模块根据读者需求动态选择交互地图、音频等呈现形式。在18篇真实报道上的评估显示，系统在透明度和可审计性方面表现突出，可作为记者的协作者提升证据驱动的新闻生产。

- **FastContext: Training Efficient Repository Explorer for Coding Agents** `[微调]` — [2606.14066](https://arxiv.org/abs/2606.14066) | [GitHub](https://github.com/microsoft/fastcontext)
  > 提出FastContext，一个专门用于代码仓库探索的子智能体，将仓库探索与问题解决解耦。通过4B到30B参数的探索专用模型，基于强参考模型轨迹启动，并用任务导向奖励微调多轮证据收集和精确引用生成。在SWE-bench多语言、Pro和SWE-QA上，集成FastContext使Mini-SWE-Agent端到端解决率提升最高5.5%，同时降低60%的token消耗。

- **VibeThinker-3B: Exploring the Frontier of Verifiable Reasoning in Small Language Models** `[RL]` `[微调]` — [2606.16140](https://arxiv.org/abs/2606.16140) | [GitHub](https://github.com/WeiboAI/VibeThinker)
  > 提出VibeThinker-3B，一个30亿参数的小型密集模型，探索小模型中可验证推理的能力边界。基于课程化监督微调、多领域强化学习和离线自蒸馏的后训练流程，在AIME26达到94.3分、LiveCodeBench v6达80.2 Pass@1，性能媲美DeepSeek V3.2等旗舰模型，同时IFEval得分93.4保持指令可控性。

- **GD^2PO: Mitigating Multi-Reward Conflicts via Group-Dynamic reward-Decoupled Policy Optimization** `[RL]` — [2606.16771](https://arxiv.org/abs/2606.16771) | [GitHub](https://github.com/Qwen-Applications/GD2PO)
  > 提出GD^2PO，一种缓解多奖励冲突的群体动态奖励解耦策略优化方法。通过冲突感知过滤机制屏蔽奖励维度严重不一致的rollout，防止相反信号在聚合时相互抵消；并引入查询级重加权根据整体奖励共识动态调整更新强度。在工具调用和人类偏好对齐等多奖励场景下显著优于现有基线。

- **PhoneHarness: Harnessing Phone-Use Agents through Mixed GUI, CLI, and Tool Actions** `[API]` — [2606.14832](https://arxiv.org/abs/2606.14832) | [GitHub](https://github.com/PhoneHarness/PhoneHarness)
  > 提出PhoneHarness，一个面向真实手机工作流的混合动作执行框架与评测基准。支持GUI、CLI和主机端工具动作，通过确定性动作路由、有界GUI委托和可审计执行轨迹，评估智能体是否完成可观察副作用的真实任务。在标注测试集上达到75.0%通过率，超越最强对比设置12.9个百分点。

- **ExpRL: Exploratory RL for LLM Mid-Training** `[RL]` — [2606.17024](https://arxiv.org/abs/2606.17024) | [GitHub](https://github.com/violetxi/ExpRL)
  > 提出ExpRL，一种基于探索性强化学习的大语言模型中训练方法。将人工撰写的问答数据中的参考答案隐藏起来，仅用于构建问题特定的评分标准，由LLM裁判对采样推理轨迹给出结果级或过程级稠密奖励，从而强化稀疏终局奖励难以覆盖的部分进展和有用中间步骤。在数学推理上，ExpRL优于SFT、稀疏奖励GRPO和自蒸馏，并为后续稀疏奖励RL提供更好的初始化。

## 2026年6月17日

- **TRIAGE: Dialectical Reasoning for Explainable Risk Prediction on Irregularly Sampled Medical Time Series with LLMs** `[微调]` — [2606.09030](https://arxiv.org/abs/2606.09030) | [GitHub](https://github.com/HyeongWon-Jang/TRIAGE)
  > 针对电子健康记录中不规则采样医学时间序列的早期风险预警，提出 TRIAGE 框架。该框架训练大语言模型针对竞争临床结局生成辩证推理，通过显式的 outcome-specific 论据缓解风险极化问题，输出连续且可校准的风险分数。在三个 ISMTS 基准上，AUPRC 平均提升 3.3%，校准误差降低 81%；LLM-as-a-judge 评估显示其临床推理质量比基线事后解释高 20%。

- **Show the Signal, Hide the Noise: Spectral Forcing for Pixel-Space Diffusion** `[扩散模型]` — [2606.15236](https://arxiv.org/abs/2606.15236) | [GitHub](https://github.com/WeichenFan/Spectral_Forcing)
  > 针对像素空间扩散模型在完整带宽噪声图像上训练、高频区域多为噪声的问题，提出 Spectral Forcing 方法。该方法基于 rectified-flow 和自然图像幂律谱，设计随扩散时间单调扩展的 2D-DCT 低通算子，在 patch embedder 前显式分离信号主导的低频区域与噪声主导的高频区域。在 ImageNet-256 上，Spectral Forcing 持续提升 FID 与 Inception Score；将其接入 SenseNova-U1 文本到图像模型后，DPG-Bench 与 GenEval 也得到改善。

- **Rethinking the Role of Efficient Attention in Hybrid Architectures** `[长文本]` — [2606.15378](https://arxiv.org/abs/2606.15378) | [GitHub](https://github.com/thunlp/rethinking-hybrid-attention)
  > 系统分析混合架构中高效注意力模块（如滑动窗口注意力、循环序列混合器）对模型能力的影响。研究发现，高效注意力设计主要影响长上下文能力涌现速度，不同混合架构在充分训练后最终收敛到相近的长上下文性能；长程检索主要由全注意力承载，而高效注意力塑造其优化轨迹。据此揭示「大窗口惰性」现象，并提出仅对全注意力层应用 NoPE，可在几乎不影响短文本性能的前提下显著提升长上下文表现。

- **Text-Vision Co-Instructed Image Editing** `[VLM]` — [2606.16767](https://arxiv.org/abs/2606.16767) | [GitHub](https://github.com/PolyU-VCLab/TVEdit)
  > 提出 Text-Vision Co-Instructed Image Editing 框架，统一文本指令的语义表达力与视觉提示（拖拽、点选）的精确空间控制。构建 23K 文本-视觉指令配对数据集，提出 TV-Edit 模型，将稀疏视觉指令与图像-文本语义上下文化，并提升为语义感知的控制表示，注入预训练图像编辑骨干网络。实验表明，TV-Edit 在空间控制精度、指令歧义消除和结构一致性上均优于纯文本或纯拖拽基线，并在 TV-Edit-Bench 上取得领先。

- **Self-Evolving Visual Questioner** `[VLM]` — [2606.13929](https://arxiv.org/abs/2606.13929) | [GitHub](https://github.com/tianyi-lab/SeeQ)
  > 提出 Self-Evolving Visual Questioner 框架，使视觉语言模型无需外部监督即可持续自我进化为主动提问者。该框架让 VLM 同时充当问题提议器与过滤器，自动生成更难、更具信息量和视觉中心的问题，并保持探索多样性以避免训练崩溃；生成的数据用于同时训练问题生成与回答模式。在多种 VLM 骨干上的实验表明，该方法显著提升了自主视觉问题生成的质量与难度边界，且同预算下优于静态源数据监督。

- **Unified Multimodal Autoregressive Modeling with Shared Context-Visual Tokenizer is Key to Unification** `[VLM]` — [2606.18249](https://arxiv.org/abs/2606.18249) | [GitHub](https://github.com/ShareLab-SII/UniAR)
  > 提出 UniAR，一种统一多模态自回归建模框架。不同于现有方法使用两个不同的视觉 tokenizer，UniAR 采用单一离散视觉 tokenizer 作为理解与生成之间的共享桥梁，使模型可直接解释自身生成的视觉 token 而无需重新编码。通过多级特征融合与 lookup-free bitwise 量化扩展视觉词表，并采用并行 bitwise 预测降低视觉序列长度、加速生成。经大规模预训练、SFT 与 RL 后，UniAR 在图像生成与编辑上达到最先进，同时在多模态理解基准上保持竞争力。

- **ChLogic: Evaluating Robustness of Logical Reasoning in Chinese Expressions** — [2606.17905](https://arxiv.org/abs/2606.17905) | [GitHub](https://github.com/0328zpx/ChLogic)
  > 提出 ChLogic 英汉对齐的逻辑推理鲁棒性评测基准，检验大语言模型在相同潜在逻辑结构以英语和多样汉语表面形式表达时是否保持推理性能。基准基于形式逻辑模板构建，包括 General aligned、Difficult aligned 和 Chinese-only 三个子集。对 Qwen3、Ministral 和 GLM 模型的实验揭示持续的英汉性能差距，并表明回译对简单集合有效但在难题集合上可能产生负面影响，说明汉语表面实现、翻译伪影与模型特异性行为共同影响多语言逻辑推理。

- **A Gradient Perspective on RLVR Stability and Winner Advantage Policy Optimization** `[RL]` — [2606.16154](https://arxiv.org/abs/2606.16154) | [GitHub](https://github.com/layer6ai-labs/wapo)
  > 从 token 级梯度动态角度分析带可验证奖励强化学习（RLVR）的不稳定性，提出分类法预测策略梯度更新如何影响下一 token 概率与熵，发现稳定性取决于优势符号与当前策略下的 token 分布。基于此提出 Winner Advantage Policy Optimization（WAPO），一种仅对正优势完成进行更新的在线裁剪策略梯度目标。在数学推理与多跳 QA 基准上，WAPO 提升训练稳定性，并在多个模型家族上匹配或超越 GRPO 等基线。

- **Dr-DCI: Scaling Direct Corpus Interaction via Dynamic Workspace Expansion** — [2606.14885](https://arxiv.org/abs/2606.14885) | [GitHub](https://github.com/EigenTom/DR-DCI)
  > 提出 DR-DCI，一种检索器引导的直接语料交互框架，解决大规模语料上全量终端命令随语料增长变慢失稳的问题。DR-DCI 将检索视为可调用动作，动态把相关文档拉入局部工作区并在其中执行 DCI 操作，兼顾检索的召回能力与 DCI 的精确证据解析。在 Browsecomp-Plus 上达到 71.2% 准确率，较原始 DCI 提升最多 8.3 点；配合工作区保留的上下文重置进一步提升至 73.3%。在 10M 乃至 20M 文档规模的实验中都保持有效。

- **Variable-Width Transformers** — [2606.18246](https://arxiv.org/abs/2606.18246) | [GitHub](https://github.com/ZhaofengWu/variable-width-transformers)
  > 提出 Variable-Width Transformer（又称 > <former），探索 Transformer 深度方向上的非均匀容量分配。该架构让首尾层更宽、中间层更窄，通过无参残差缩放机制连接不同宽度层。在 200M 到 2B 参数密集模型及 3B 参数 MoE 上的实验表明，> <former 在参数匹配设定下持续优于均匀基线，降低 22% FLOPs 与 15% KV cache 和 I/O 开销。分析显示瓶颈结构会在残差流中产生质性不同的表示，证明非均匀宽度分配可实现更资源最优的语言模型缩放。

- **RepSelect: Robust LLM Unlearning via Representation Selectivity** `[微调]` — [2606.17168](https://arxiv.org/abs/2606.17168) | [GitHub](https://github.com/filyp/RepSelect)
  > 提出 RepSelect（Representation Selectivity），解决大语言模型知识遗忘易被微调或 few-shot 提示恢复的浅层遗忘问题。该方法在每次更新前坍塌权重梯度的顶部主成分，隔离遗忘集特有的表示，同时保留通用能力并限制微调攻击者可恢复的信息。在生物危害知识与滥用倾向两类遗忘任务、覆盖 Llama 3、Qwen 3.5、Gemma 4 E4B 和 DeepSeek V2 Lite 四个模型家族的实验中，RepSelect 较最强基线将再学习后答案准确率降低 4-50 倍，并对 few-shot 提示攻击近乎完全鲁棒。

## 2026年6月18日

- **EfficientRollout: System-Aware Self-Speculative Decoding for RL Rollouts** `[RL]` — [2606.18967](https://arxiv.org/abs/2606.18967) | [GitHub](https://github.com/furiosa-ai/EfficientRollout)
  > 提出系统感知自推测解码框架EfficientRollout，针对RL rollout生成延迟瓶颈，从目标模型诱导量化draft模型并配合自适应投机切换与接受感知的draft长度策略。在保持模型质量的同时，rollout端到端延迟最高降低19.6%，端到端训练延迟降低12.7%。

- **Reinforcing Dual-Path Reasoning in Spatial Vision Language Models** `[RL]` `[VLM]` — [2606.17539](https://arxiv.org/abs/2606.17539) | [GitHub](https://github.com/jiyt17/SR-REAL)
  > 提出SR-REAL框架，通过强化学习为空间视觉语言模型构建语言-only推理与先检测后推理的双路径机制。利用区域token进行3D几何定位，并设计离散中心检测奖励优化几何对齐，在多项空间推理基准上显著超越现有基线。

- **From Trainee to Trainer: LLM-Designed Training Environment for RL with Multi-Agent Reasoning** `[RL]` — [2606.17682](https://arxiv.org/abs/2606.17682) | [GitHub](https://github.com/LARK-AI-Lab/Trainee-to-Trainer)
  > 提出LLM作为环境工程师的框架，让当前策略模型分析失败轨迹并自动生成下一阶段训练环境配置。在MAPF-FrozenLake可控测试床上，Qwen3-4B backbone超越固定环境训练基线及更大 proprietary 模型。

- **Native Active Perception as Reasoning for Omni-Modal Understanding** `[VLM]` `[RL]` — [2606.19341](https://arxiv.org/abs/2606.19341) | [GitHub](https://github.com/harryhsing/OmniAgent)
  > 提出首个原生全模态智能体OmniAgent，将视频理解建模为POMDP迭代观察-思考-行动循环，按需蒸馏音视觉线索到持久文本记忆。通过智能体SFT与TAURA强化学习，在VideoMME、LVBench等十个基准达到开源最优。

- **STARE: Surprisal-Guided Token-Level Advantage Reweighting for Policy Entropy Stability** `[RL]` — [2606.19236](https://arxiv.org/abs/2606.19236) | [GitHub](https://github.com/hp-luo/STARE)
  > 提出STARE方法，通过困惑度引导的token级优势重加权解决GRPO训练中的策略熵崩溃问题。识别熵临界token子集并闭环调节目标熵，在1.5B到32B模型及短CoT、长CoT、多轮工具使用任务上稳定训练，AIME24/25提升4%-8%。

- **Sumi: Open Uniform Diffusion Language Model from Scratch** `[扩散模型]` — [2606.19005](https://arxiv.org/abs/2606.19005) | [GitHub](https://github.com/tohoku-nlp/sumi)
  > 发布首个从头预训练的大规模开放统一扩散语言模型Sumi-7B，基于1.5T token训练。在知识、推理和编程基准上与同等数据量的自回归模型相当，并开源模型权重、检查点及完整训练配方，推动统一扩散建模研究。

- **Beyond Alignment: Value Diversity as a Collective Property in Multicultural Agent Systems** — [2606.05985](https://arxiv.org/abs/2606.05985) | [GitHub](https://github.com/iNLP-Lab/MultiAgent-Diversity)
  > 提出价值多样性作为多文化多智能体系统的系统级评估维度，衡量不同文化背景智能体在共同价值观调查上的响应差异。对19种文化和18个骨干模型评估发现，现有系统多样性显著低于人类社会，且社会交互会进一步削弱多样性。

- **SciOrch: Learning to Orchestrate Expert LLMs for Solving Frontier Multimodal Scientific Reasoning Tasks** `[API]` — [2606.15872](https://arxiv.org/abs/2606.15872) | [GitHub](https://github.com/llexieguo/SciOrch)
  > 提出SciOrch框架，训练8B编排器模型分解科学问题并调度调用前沿LLM API解决多模态科学推理任务。采用MCTS生成多样化编排轨迹并用GRPO风格训练，在SGI-Reasoning和Scientists' First Exam上超越最强单模型与多智能体基线。

- **RODS: Reward-Driven Online Data Synthesis for Multi-Turn Tool-Use Agents** `[RL]` — [2606.19047](https://arxiv.org/abs/2606.19047) | [GitHub](https://github.com/inclusionAI/AWorld-RL/tree/main/RODS)
  > 提出RODS奖励驱动在线数据合成方法，解决多轮工具使用RL中静态数据信息样本耗尽问题。利用进度奖励方差作为零成本能力边界检测器，合成结构复杂度匹配的新样本并维护动态回放缓冲区，以约20倍更少轨迹达到可比性能。

- **Learning User Simulators with Turing Rewards** `[RL]` — [2606.19336](https://arxiv.org/abs/2606.19336) | [GitHub](https://github.com/SusanWYS/turing-rl)
  > 提出Turing-RL方法，基于图灵测试的强化学习训练用户模拟器。使用判别式图灵奖励和LLM裁判评估生成回复与用户历史的不可区分性，在对话聊天和Reddit论坛两个领域均优于基于相似度奖励的基线方法。

- **Externalizing Research Synthesis and Validation in AI Scientists through a Research Harness** — [2606.18874](https://arxiv.org/abs/2606.18874) | [GitHub](https://github.com/OpenDFM/Xcientist)
  > 提出Xcientist研究框架，将文献综合与实验验证外部化为可检查、合约约束的过程。通过持久化研究工件组织证据、想法、实现与消融记录，在无需训练的记忆系统、交通预测和物理信息神经网络等任务上保持可追溯的科学问责。

## 2026年6月19日

- **FAPO: Fully Autonomous Prompt Optimization of Multi-Step LLM Pipelines** `[API]` — [2606.19605](https://arxiv.org/abs/2606.19605) | [GitHub](https://github.com/cisco-foundation-ai/fully-automated-prompt-optimization)
  > 针对多步 LLM 流程中检索、推理与格式化步骤交织导致的失败，提出全自主提示优化框架 FAPO。该框架调用 Claude Code 在标准化代码库中对 pipeline 进行评估、诊断、局部修改与反复验证，优先尝试提示编辑，仅在结构性瓶颈时才调整链式结构。在 6 个基准和 3 个任务模型上，18 组对比中 15 次超过基线 GEPA，并在安全 CVE-to-CWE 任务中展现优化能力。代码已开源。

- **Understanding the Behaviors of Environment-aware Information Retrieval** `[RL]` — [2606.16817](https://arxiv.org/abs/2606.16817) | [GitHub](https://github.com/LCO-Embedding/Envs-aware-Information-Retrieval)
  > 针对检索增强生成中不同检索器需要截然不同查询形式的问题，首次系统研究如何用强化学习让 LLM 学习适配不同检索器的查询策略。实证发现 RL 能有效教会 LLM 针对检索器特性调整查询，不同检索器的最优查询风格差异显著，如描述式与疑问式，且为一个检索器学到的策略难以迁移到另一个。进一步提出检索器特定指导等提升方法，并揭示模型规模与策略学习效果之间的关系。代码已开源。

- **Thinking with Visual Grounding** `[VLM]` — [2606.16122](https://arxiv.org/abs/2606.16122) | [GitHub](https://github.com/Jun-Kai-Zhang/visually_grounded_thinking)
  > 提出视觉 grounded thinking，让视觉语言模型生成自然语言推理轨迹的同时，用点或框显式标注每一步依据的视觉证据，提升可验证性。设计可扩展合成 pipeline，蒸馏正确视觉推理轨迹，并用 SAM3 智能体提取与 grounding 关键对象；引入 grounding-aware RL 奖励强化该行为。在视觉计数与空间推理基准上，grounded 推理优于纯语言推理基线。代码已开源。

- **Context-Aware RL for Agentic and Multimodal LLMs** `[RL]` — [2606.17053](https://arxiv.org/abs/2606.17053) | [GitHub](https://github.com/xupy2003/ContextAwareRL)
  > 提出 ContextRL，一种上下文感知的强化学习方法，通过间接辅助目标提升长程推理与多模态能力。该方法让模型在高度相似的对比上下文之间，选择能够支持查询-答案对的上下文，从而奖励细粒度证据定位。在代码智能体轨迹和多模态问答两类场景中构建对比上下文数据，ContextRL 在 long-horizon reasoning 与视觉问答基准上均优于标准方法与数据增强基线。代码已开源。

## 2026年6月22日

- **PerceptionDLM: Parallel Region Perception with Multimodal Diffusion Language Models** `[VLM]` `[扩散模型]` — [2606.19534](https://arxiv.org/abs/2606.19534) | [GitHub](https://github.com/MSALab-PKU/PerceptionDLM)
  > 提出 PerceptionDLM，一种面向高效并行区域感知的多模态扩散语言模型。基于 PerceptionDLM-Base 强基线，利用扩散语言模型的并行解码特性，通过高效提示与结构化注意力掩码，使模型同时感知多个掩码区域并生成描述。实验表明该方法显著提升多区域感知推理效率，同时保持区域描述性能竞争力，并构建 ParaDLC-Bench 进行质量与效率联合评估。

- **MemSlides: A Hierarchical Memory Driven Agent Framework for Personalized Slide Generation with Multi-turn Local Revision** `[MeM]` — [2606.17162](https://arxiv.org/abs/2606.17162) | [GitHub](https://github.com/huohua325/Memslides)
  > 提出 MemSlides，一种层次化记忆驱动的个性化幻灯片生成 Agent 框架，支持多轮局部修订。框架区分长时记忆与工作记忆，长时记忆进一步划分为用户画像记忆和工具记忆，分别用于首轮个性化、维护会话约束与积累可复用执行经验。该设计将用户反馈投影到最小受影响区域进行局部修补，避免重复生成整个幻灯片，并开源代码与演示网站。

- **Multi-Turn Reflective Masking Elicits Reasoning in Mask Diffusion Models** `[扩散模型]` `[微调]` — [2606.16700](https://arxiv.org/abs/2606.16700) | [GitHub](https://github.com/tianyi-lab/Reflective_Masking)
  > 提出 Reflective Masking，通过后训练激发掩码扩散模型的多轮反思式推理能力。针对掩码扩散模型一次性预测难以修订的问题，设计 reveal、reflectively mask、keep 三种 token 级动作，并引入无参数的 History Reference 机制将历史去噪状态反馈到修订中。该方法为扩散模型提供原生测试时扩展能力，在图像编辑和数学推理任务上验证有效。

- **StylisticBias: A Few Human Visual Cues Drive Most Social Biases in MLLMs** `[VLM]` — [2606.20527](https://arxiv.org/abs/2606.20527) | [GitHub](https://github.com/timo-cavelius/StylisticBias)
  > 研究多模态大语言模型社会偏见的视觉驱动因素，提出 StylisticBias 受控评估框架。生成 500 张真实感基准人脸及约 2.5 万张单属性变体图像，在固定身份下每次改变一个视觉属性。在 25 个二元社会判断场景中评估 6 个 MLLM，发现约 15 个视觉属性可解释近 80% 的偏见变异，为细粒度多模态偏见评估提供开源基准。

## 2026年6月23日

- **CLI-Universe: Towards Verifiable Task Synthesis Engine for Terminal Agents** `[微调]` — [2606.22883](https://arxiv.org/abs/2606.22883) | [GitHub](https://github.com/google-gemini/gemini-cli)
  > 提出面向终端 agent 的可验证任务合成引擎 CLI-Universe，通过多维能力分类采样、证据引导的深度研究以及多阶段可执行验证，构建高质量终端任务数据集 CLI-Universe-6K；在 Terminal-Bench 2.0 上，仅用 9B 规模的 Qwen3-32B 微调模型取得 33.4% 的 SOTA。

- **Deeper is Not Always Better: Mitigating the Alignment Tax via Confident Layer Decoding** `[无需训练]` — [2606.21906](https://arxiv.org/abs/2606.21906) | [GitHub](https://github.com/QwenLM/Confident-Decoding)
  > 提出无需训练的置信层解码策略，揭示自回归语言模型中深层可能扰动推理的 Guess-Refine-Perturb 动态，通过熵引导的逆向保守搜索动态选择最可靠的近末层；在 GPQA-Diamond、Omni-MATH 和 HLE 等推理基准上稳定提升，几乎不增加显存与延迟。

- **Tmax: A simple recipe for terminal agents** `[RL]` — [2606.23321](https://arxiv.org/abs/2606.23321) | [GitHub](https://github.com/hamishivi/tmax)
  > 提出当前最强的终端 agent 开源 RL 训练方案 Tmax，通过新颖的任务分类法结合难度控制、人格化与验证器多样化生成大规模终端环境，并开源超过此前 2.5 倍的终端 agent 数据集；9B 模型在 Terminal-Bench 2.0 上达到 27%。

- **Training Open Models for Agentic Phone Use** `[RL]` `[微调]` — [2606.23049](https://arxiv.org/abs/2606.23049) | [GitHub](https://github.com/PhoneBuddyAI/phonebuddy)
  > 提出面向手机使用的 agent 训练方案 PhoneBuddy，结合真实应用环境与基于真实 GUI 结构重建的可运行模拟应用环境 PhoneWorld，先进行跨环境 SFT，再比较真实应用 RL 与混合 RL；在 150 项真实手机任务上成功率从 36.67% 提升至 45.33%，AndroidWorld 上达 83.2%。

- **Connect the Dots: Training LLMs for Long-Lifecycle Agents with Cross-Domain Generalization Via Reinforcement Learning** `[RL]` — [2606.20002](https://arxiv.org/abs/2606.20002) | [GitHub](https://github.com/agentscope-ai/Trinity-RFT)
  > 提出训练大语言模型获得长生命周期 agent 元能力的 CoD 框架，通过端到端强化学习在交错的任务求解与上下文更新情节上进行长程 rollout，并设计 GRPO 风格细粒度信用分配；实验验证了同域、跨域及 Ralph-loop 场景下的泛化能力。

- **FastMix: Fast Data Mixture Optimization via Gradient Descent** — [2606.14971](https://arxiv.org/abs/2606.14971) | [GitHub](https://github.com/hrtan/fastmix)
  > 提出仅训练一个代理模型即可自动发现最优数据配比的 FastMix 框架，将数据混合建模为双层优化问题，证明其等价于均匀采样下的可微损失加权，并通过交替更新模型参数与验证反馈优化混合系数；在预训练和后训练上均显著降低搜索成本并提升性能。

- **Manifold Bandits: Bayesian Curriculum Learning over the Latent Geometry of Large Language Models** `[RL]` — [2606.19750](https://arxiv.org/abs/2606.19750) | [GitHub](https://github.com/DarrienMcKenzie/manifold-bandits)
  > 提出贝叶斯流形课程 BMC，将 LLM 推理训练中的问题采样建模为具有内生非平稳性的流形 bandit 问题，通过层次任务树组织问题并利用贝叶斯学习引导采样；实验表明仅关注难度不足，引入问题结构与类型意识能显著提升下游性能。

- **Demystifying Training-Time Augmentation for Data-Constrained Language Model Pretraining** — [2606.16246](https://arxiv.org/abs/2606.16246) | [GitHub](https://github.com/michaelchen-lab/data-augmentations-for-pretraining)
  > 系统研究数据受限场景下语言模型预训练时的训练时数据增强，提出 token 级噪声、序列排列与目标偏移预测三类正交增强方法；实验表明随机 token 替换等增强可降低验证损失、延缓过拟合，使固定语料上的多轮训练更有效。

- **AC-ODM: Actor--Critic Online Data Mixing for Sample-Efficient LLM Pretraining** `[RL]` — [2505.23878](https://arxiv.org/abs/2505.23878) | [GitHub](https://github.com/DANG-ai/AC-ODM)
  > 提出 Actor-Critic Online Data Mixing (AC-ODM)，从强化学习视角在线优化预训练数据组成，参数化策略被证明可最大化梯度建设性干涉；支持代理模式与非代理模式，在 Pythia-1B 上以更少训练步数达到更优困惑度和下游准确率。

## 2026年6月24日

- **MobileForge: Annotation-Free Adaptation for Mobile GUI Agents with Hierarchical Feedback-Guided Policy Optimization** `[RL]` `[VLM]` — [2606.19930](https://arxiv.org/abs/2606.19930) | [GitHub](https://github.com/kwai/MobileForge)
  > 提出MobileForge，一种面向移动GUI智能体的无标注自适应系统。通过MobileGym在真实应用交互中生成任务与评估轨迹，并设计层次化反馈引导策略优化（HiFPO），将结果反馈、过程反馈与修正提示转化为逐步GRPO更新。在AndroidWorld上使Qwen3-VL-8B达到67.2% Pass@3，ForgeOwl-8B进一步达到77.6%。

- **MemGUI-Agent: An End-to-End Long-Horizon Mobile GUI Agent with Proactive Context Management** `[VLM]` `[微调]` — [2606.19926](https://arxiv.org/abs/2606.19926) | [GitHub](https://github.com/kwai/MemGUI-Agent)
  > 提出MemGUI-Agent，一种具有主动上下文管理能力的端到端长程移动GUI智能体。核心为Context-as-Action（ConAct）机制，将上下文管理视为与UI动作同等重要的动作类型，维护折叠动作历史、折叠UI状态与近期步骤记录。基于2,956条ConAct标注轨迹训练出MemGUI-8B-SFT，在MemGUI-Bench与MobileWorld上取得领先性能。

- **AOHP: An Open-Source OS-Level Agent Harness for Personalized, Efficient and Secure Interaction** — [2606.23449](https://arxiv.org/abs/2606.23449) | [GitHub](https://github.com/aohp-os/aohp)
  > 提出AOHP（Android Open Harness Project），一个基于AOSP的开源操作系统级智能体Harness。将智能体视为操作系统一等公民，支持自适应用户界面与智能体友好的运行时环境，并引入个性化服务组合、高效智能体接口与安全信息流三种机制。在覆盖OS智能体关键能力的任务上，任务完成率提升21.12%，token成本降低51.55%。

- **OpenThoughts-Agent: Data Recipes for Agentic Models** `[微调]` — [2606.24855](https://arxiv.org/abs/2606.24855) | [GitHub](https://github.com/open-thoughts/OpenThoughts-Agent)
  > 提出OpenThoughts-Agent项目，构建面向通用智能体模型的完全开放数据整理流程。通过100余项控制实验系统研究数据pipeline各阶段，整合10万条训练样本对Qwen3-32B进行微调，在七个智能体基准上平均准确率达44.8%，超越现有最强开放数据智能体模型3.9个百分点，并展现出良好的数据缩放特性。

- **Holistic Data Scheduler for LLM Pre-training via Multi-Objective Reinforcement Learning** `[RL]` — [2606.24133](https://arxiv.org/abs/2606.24133) | [GitHub](https://github.com/DANG-ai/LLM-Training-Holistic-Data-Schedule)
  > 提出Holistic Data Scheduler（HDS），一种面向LLM预训练的多目标强化学习在线数据混合框架。将数据调度建模为连续控制空间的强化学习问题，采用SAC算法优化，并设计融合数据质量、领域间影响与权重范数的多目标奖励函数。在The Pile上以最先进方法56%的训练步数达到相同验证困惑度，MMLU 0-shot提升7.2%。

- **DREAM: Dense Retrieval Embeddings via Autoregressive Modeling** — [2606.24667](https://arxiv.org/abs/2606.24667) | [GitHub](https://github.com/yixuantt/DREAM)
  > 提出DREAM，一种利用自回归大语言模型监督信号训练稠密检索嵌入模型的新方法。将检索器生成的查询-文档相似度分数注入冻结LLM的特定注意力头，使文档在目标输出预测中获得差异化关注，并通过注意力机制反向传播梯度以训练检索器。在BEIR与RTEB基准上，0.5B至3B参数模型均稳定超越现有基线。

- **ReMMD: Realistic Multilingual Multi-Image Agentic Verification for Multimodal Misinformation Detection** `[VLM]` `[API]` — [2606.24112](https://arxiv.org/abs/2606.24112) | [GitHub](https://github.com/DANG-ai/ReMMDBench-Agent)
  > 提出ReMMD，一个面向多模态虚假信息检测的真实多语言多图像智能体验证框架。包含ReMMDBench基准（500样本、五语言、多图像、五分类）与ReMMD-Agent持久化记忆验证器，将帖子分解为原子要点并构建可复用证据集。在GPT-5.2支持下取得41.80%准确率与39.12%宏F1，相比基线显著降低成本。

## 2026年6月25日

- **Are We Ready For An Agent-Native Memory System?** `[MeM]` — [2606.24775](https://arxiv.org/abs/2606.24775) | [GitHub](https://github.com/OpenDataBox/MemoryData)
  > 本文从数据管理视角系统评估了LLM Agent记忆系统，将其拆解为表示存储、抽取、检索路由与维护四大模块。作者在5个benchmark工作负载、11个数据集上对比了12种代表性记忆系统，通过细粒度消融实验量化了各模块对表示保真度、检索精度、更新正确性与长期稳定性的影响，并揭示了局部维护比全局重构更具成本效益的结论，为构建真正面向Agent的原生记忆系统指明了方向。

- **ShutterMuse: Capture-Time Photography Guidance with MLLMs** `[VLM]` — [2606.25763](https://arxiv.org/abs/2606.25763) | [GitHub](https://github.com/lijayuTnT/ShutterMuse)
  > 本文提出了CaptureGuide-Bench与CaptureGuide-Dataset，用于评估MLLM在拍摄时刻的构图与姿态指导能力，并开发了统一的ShutterMuse模型。该模型结合监督微调与强化学习进行训练，在摄影师侧构图决策与优化以及被摄者姿态推荐任务上均取得了领先性能，同时推理成本显著低于基线，展示了MLLM作为实时摄影助手的潜力。

- **Improved Large Language Diffusion Models** `[扩散模型]` — [2606.25331](https://arxiv.org/abs/2606.25331) | [GitHub](https://github.com/ML-GSAI/LLaDA)
  > 本文提出了iLLaDA，一个从头训练的80亿参数掩码扩散语言模型，采用全双向注意力与掩码扩散目标贯穿预训练和SFT阶段。模型在12T token上预训练、25B token指令数据上微调，并引入变长生成与基于置信度的多选评分。实验表明iLLaDA在BBH、ARC-Challenge、MATH和HumanEval等基准上较LLaDA有显著提升，证明全双向扩散训练是构建强语言模型的有效路径。

- **RL-Index: Reinforcement Learning for Retrieval Index Reasoning** `[RL]` — [2606.16316](https://arxiv.org/abs/2606.16316) | [GitHub](https://github.com/Yoega/RL-Index)
  > 本文提出RL-Index，一种将检索索引推理建模为强化学习问题的Agent式索引框架。该方法在索引阶段利用LLM生成显式推理过程来增强文档，并通过GRPO以检索相似度作为可验证奖励信号来优化推理质量，从而将复杂推理从查询时转移到索引时。在BRIGHT基准上的实验表明，RL-Index能显著提升检索与下游问答性能，并降低在线推理延迟。

- **Advancing WordArt-Oriented Scene Text Recognition: Datasets and Methods** — [2606.24484](https://arxiv.org/abs/2606.24484) | [GitHub](https://github.com/YesianRohn/WATER)
  > 本文针对艺术字场景文本识别（WATER）任务，构建了200万规模的WATER-S合成数据集，并提出了WATERec模型。该模型采用支持任意形状输入的视觉编码器与自回归解码器，突破了固定模板STR方法在WordArt上的瓶颈。结合重新组织的真实数据WATER-R，该方法在WordArt-Bench上达到90.40%的准确率，显著优于通用OCR模型与专用场景文本识别方法。

- **CAVEWOMAN: How Large Language Models Behave Under Linguistic Input and Output Compression** — [2606.24083](https://arxiv.org/abs/2606.24083) | [GitHub](https://github.com/danielle34/cavewoman)
  > 本文提出了Cavewoman双通道评估协议，系统研究LLM在用户提示压缩与模型输出压缩下的行为、成本与语义一致性。作者在8个模型、5个数据集、5种压缩比例上进行实验，发现输出压缩可降低API模型与开源模型的实际成本，而输入压缩则普遍导致成本上升且准确率下降。该工作为LLM推理时的语言压缩策略选择提供了实证依据与关键洞察。

- **When Lower Privileges Suffice: Investigating Over-Privileged Tool Selection in LLM Agents** — [2606.20023](https://arxiv.org/abs/2606.20023) | [GitHub](https://github.com/AISafetyHub/agent-tool-selection-bias)
  > 本文研究了LLM Agent中的权限过高工具选择问题，即Agent在存在足够低权限工具时仍选择或升级到高权限工具的现象。作者构建了ToolPrivBench，在8个领域和5类风险模式下评估主流Agent，发现该问题普遍存在且会因工具临时失败而加剧。进一步提出权限感知的后训练防御方法，使Agent优先选择足够的低权限工具，实验表明其能在保持通用能力的同时显著减少不必要的高权限调用。

- **What Intermediate Layers Know: Detecting Jailbreaks from Entropy Dynamics** `[无需训练]` — [2606.25182](https://arxiv.org/abs/2606.25182) | [GitHub](https://github.com/ssophiee/entropy-jailbreak-detection)
  > 本文通过logit lens分析冻结LLM在token级别预测熵随层数变化的轨迹，研究越狱攻击在模型内部表征中的编码方式。作者发现静态聚合熵统计区分能力有限，而基于单调排序的趋势分数等动态特征在中层表征中蕴含显著信号。在Llama、Qwen、Gemma等多个模型与对抗基准上的实验表明，无需额外训练即可有效分离越狱样本，揭示了越狱行为与中间层不确定性动态之间的结构关联。

- **Lite Any Stereo V2: Faster and Stronger Efficient Zero-Shot Stereo Matching** — [2606.24457](https://arxiv.org/abs/2606.24457) | [GitHub](https://github.com/TomTomTommi/LiteAnyStereo)
  > 本文提出了Lite Any Stereo V2（LAS2），一个面向资源受限平台的高效零样本立体匹配模型系列。该方法从架构与训练两方面进行优化：架构上采用纯2D代价聚合框架以降低实际推理延迟；训练上结合合成监督、自蒸馏与真实世界知识蒸馏，并引入伪标签过滤与误差截断操作以提升合成到真实的迁移稳定性。实验显示LAS2在保持超低延迟的同时达到了高效立体匹配方法中的最优精度。

## 2026年6月26日

- **JetSpec: Breaking the Scaling Ceiling of Speculative Decoding with Parallel Tree Drafting** — [2606.18394](https://arxiv.org/abs/2606.18394) | [GitHub](https://github.com/hao-ai-lab/JetSpec)
  > 提出 JetSpec，一种面向大语言模型的推测解码框架，通过因果并行 draft head 在冻结目标模型的融合隐状态上单次前向生成候选树，使 draft 分数与目标模型的自回归分解对齐。在数学、代码和对话基准上，JetSpec 一致优于双向头和树基线，在 H100 上 MATH-500 最高达 9.64 倍加速，并完成 vLLM 集成验证。

- **Why Multi-Step Tool-Use Reinforcement Learning Collapses and How Supervisory Signals Fix It** `[RL]` — [2606.26027](https://arxiv.org/abs/2606.26027) | [GitHub](https://github.com/hypasd-art/Tool-RL-Box)
  > 发现多步工具调用场景下的强化学习存在崩溃现象：稀疏的轨迹级奖励难以为中间决策提供有效监督，导致策略优化不稳定。本文系统分析崩溃原因，并提出利用监督信号修复的方法，通过引入密集监督改善多步工具使用策略的样本效率与稳定性。在相关多步工具推理任务上的实验表明，所提方法能显著提升智能体完成复杂工具调用任务的性能与鲁棒性。

- **LISA: Likelihood Score Alignment for Visual-condition Controllable Generation** `[扩散模型]` — [2606.27192](https://arxiv.org/abs/2606.27192) | [GitHub](https://github.com/HKUST-LongGroup/LISA)
  > 提出 LISA，一种面向视觉条件可控生成的方法，通过似然分数对齐机制在生成过程中注入细粒度的视觉条件控制。该方法在保持生成质量的同时增强对视觉条件的响应能力，支持更灵活的图像编辑与生成引导。在多个视觉条件生成基准上的实验表明，LISA 取得了有竞争力的结果，并开源了模型训练与推理代码。

- **GUI vs. CLI: Execution Bottlenecks in Screen-Only and Skill-Mediated Computer-Use Agents** `[API]` — [2606.24551](https://arxiv.org/abs/2606.24551) | [GitHub](https://github.com/rebeccaz4/gui-vs-cli)
  > 系统比较了仅基于屏幕的 GUI 智能体与基于技能媒介的 CLI 智能体在计算机使用任务中的执行瓶颈，从环境交互、动作空间、错误传播与可解释性等维度分析两类范式的优劣。实验覆盖多个真实计算机使用场景，结果表明 CLI 智能体在长程复杂任务中具有更高的执行效率与可控性，相关评估框架与代码已开源。

- **How Post-Training Shapes Biological Reasoning Models** `[微调]` — [2606.16517](https://arxiv.org/abs/2606.16517) | [GitHub](https://github.com/mims-harvard/bio-posttrain)
  > 研究后训练如何塑造生物领域推理模型，系统分析监督微调、强化学习等后训练策略对模型生物医学推理能力的影响。实验表明，针对性的后训练能显著提升模型在生物问答、文献理解和假设生成等任务上的表现，并揭示了训练数据分布、后训练目标与评估指标之间的关键关系，相关数据与代码已公开。

## 2026年6月29日

- **Formalizing Latent Thoughts: Four Axioms of Thought Representation in LLMs** — [2606.27378](https://arxiv.org/abs/2606.27378) | [GitHub](https://github.com/fard-lab/formalize-thoughts)
  > 提出一套公理化评估框架，用于刻画大语言模型中隐式思维表示的质量。形式化因果性、最小性、可分离性与稳定性四条公理，并定义独立于下游准确率的定量指标。在23项推理任务上审计发现，现有模型表示无法区分同任务内不同问题，且编码信息主要来自输入嵌入。

- **MultiHashFormer: Hash-based Generative Language Models** — [2606.28057](https://arxiv.org/abs/2606.28057) | [GitHub](https://github.com/HUIYINXUE/MHF)
  > 提出基于哈希的生成式语言模型MultiHashFormer，将每个token表示为多个独立哈希函数生成的离散签名序列，再通过Hash Encoder压缩为单一向量供Transformer解码器处理。在100M到3B参数规模上均优于标准Transformer，并能在多语言词汇扩展时保持恒定参数开销。

- **ProMSA:Progressive Multimodal Search Agents for Knowledge-Based Visual Question Answering** `[VLM]` `[RL]` — [2606.27974](https://arxiv.org/abs/2606.27974) | [GitHub](https://github.com/DingWu1021/Promsa)
  > 面向知识型视觉问答提出渐进式多模态搜索智能体ProMSA，根据图像-问题迭代选择图像搜索、文本搜索或停止，并引入去重与显式工具调用预算。训练上先通过拒绝采样SFT学习工具格式，再用TN-GSPO序列级强化学习优化。在E-VQA和InfoSeek上取得一致提升。

- **Parallel Rollout Approximation for Pixel-Space Autoregressive Image Generation** — [2606.27978](https://arxiv.org/abs/2606.27978) | [GitHub](https://github.com/MangataX/PRA)
  > 面向像素空间连续token自回归图像生成提出并行rollout近似PRA。通过生成低维中间状态再由像素解码器映射回像素空间，同时以推理时的像素反馈路径构造训练输入，弥合训练-推理差距。在ImageNet-256×256上，PRA-S（135M）FID达2.58，PRA-L（511M）达1.94，创像素空间AR模型新SOTA。

- **GBC: Gradient-Based Connections for Optimizing Multi-Agent Systems** — [2606.28187](https://arxiv.org/abs/2606.28187) | [GitHub](https://github.com/yxc-cyber/AgentChord)
  > 提出基于梯度的多智能体系统优化方法GBC，将多智能体系统建模为计算图，引入梯度连接权重量化各智能体输出对下游智能体在token级的影响。通过构建归因图并反向传播任务损失，实现错误源精准定位与提示词优化。在MultiWOZ和τ-bench上性能优于强基线。

- **Learning to Fold: prizewinning solution at LeHome Challenge 2026 (1st place online, 2nd offline)** `[RL]` — [2606.27163](https://arxiv.org/abs/2606.27163) | [GitHub](https://github.com/IliaLarchenko/lehome_solution)
  > 介绍LeHome Challenge 2026双手服装折叠竞赛冠军方案。通过强化学习循环改进视觉-语言-动作策略，使同一网络同时预测动作与成功概率、进度等未来量，用于优势估计、实时失败检测与候选选择。结合AWR+RECAP流匹配VLA、异步分布式训练与sim-to-real数据收集策略。

- **Thinking While Speaking: Inference-Time Knowledge Transfer for Responsive and Intelligent Conversational Voice Agents** `[API]` `[无需训练]` — [2511.07397](https://arxiv.org/abs/2511.07397) | [GitHub](https://github.com/vysri/conversational-infill)
  > 提出对话填充conversational infill，让小规模实时talker模型在毫秒级首响应的同时，边生成边流畅整合外部推理模型的流式知识。构建29万样本跨六域合成数据集，在135M到1.7B参数的七个语言模型上验证。系统ConvFill在Apple M2上运行，用户研究显示其在检索密集型任务上接近前沿模型且响应更快。

- **Boundary-Aware Context Grounding for A Low-Channel EEG Agent** — [2606.26519](https://arxiv.org/abs/2606.26519) | [GitHub](https://github.com/Neuradock/eeg-workstation-agent)
  > 提出NeuraDock Agent，面向低通道脑电信号处理的开源智能体架构。将确定性本地EEG数值引擎与硬件感知的语言层解耦，LLM仅接收经审核的上下文包而非原始数据，以明确实现边界、科学限制与参考案例约束其可回答范围。在重复性、边界保持与对抗性问题上进行系统评估，支持硬件感知的知识grounding。

## 2026年6月30日

- **Scaling the Horizon, Not the Parameters: Reaching Trillion-Parameter Performance with a 35B Agent** `[微调]` — [2606.30616](https://arxiv.org/abs/2606.30616) | [GitHub](https://github.com/InternScience/Agents-A1)
  > 提出 Agents-A1，一个 350 亿参数的混合专家智能体模型，通过扩展智能体视界而非单纯堆参数量达到万亿参数级性能。研究从长程轨迹扩展与异构智能体能力扩展两个维度展开，构建连接外部知识、动作、观测与验证器结果的知识-行动基础设施，并设计三阶段训练流程：全领域监督微调、领域级教师模型训练以及多教师领域路由的在线策略蒸馏。在 SEAL-0、IFBench、HiPhO 等多个长程智能体基准上达到或超越 1T 参数模型。

- **ReFreeKV: Towards Threshold-Free KV Cache Compression** `[无需训练]` — [2502.16886](https://arxiv.org/abs/2502.16886) | [GitHub](https://github.com/Patrick-Ni/ReFreeKV)
  > 针对大语言模型推理中 KV 缓存压缩方法依赖输入相关阈值的问题，提出无阈值压缩目标及首个实例化方法 ReFreeKV。该方法能够根据输入自适应分配压缩预算，在保持全缓存性能的同时消除对预定义阈值的依赖。在 13 个覆盖不同上下文长度、任务类型和模型尺寸的实验上验证了有效性与效率，为开放域场景下的 KV 缓存压缩提供了更鲁棒的解决方案。

- **Cognitive Episodes in LLM Reasoning Traces Enable Interpretable Human Item Difficulty Prediction** `[API]` — [2606.28186](https://arxiv.org/abs/2606.28186) | [GitHub](https://github.com/c-steve-wang/Epi2Diff)
  > 提出 Epi2Diff 框架，将大型推理模型的推理轨迹映射为具有认知基础的 episode 序列，用于可解释的人类题目难度预测。通过从推理规模、努力分配和状态转移等维度提取 episode 动态特征，并结合题目语义表示，在四个人类难度数据集上持续超越微调小模型、LLM 上下文学习和监督微调等强基线。研究表明较难题目会诱导更费力、更迭代且更偏向实现的推理过程。

- **ReasoningLens: Hierarchical Visualization and Diagnostic Auditing for Large Reasoning Models** `[API]` — [2606.23404](https://arxiv.org/abs/2606.23404) | [GitHub](https://github.com/icip-cas/ReasoningLens)
  > 提出 ReasoningLens 开源框架，用于对大型推理模型超长思维链进行层次化可视化与诊断审计。该框架将非结构化推理轨迹组织为可交互的层级结构，区分高层策略与低层执行；通过智能体审计器实现自动错误检测与工具增强验证，并合成系统性推理画像以揭示模型特定盲点。为理解、调试和优化下一代推理型 AI 提供了模块化基础。

## 2026年7月1日

- **BlockPilot: Instance-Adaptive Policy Learning for Diffusion-based Speculative Decoding** `[扩散模型]` — [2606.31315](https://arxiv.org/abs/2606.31315) | [GitHub](https://github.com/AMAP-ML/BlockPilot)
  > 提出BlockPilot，一种面向扩散模型投机解码的实例自适应策略学习方法。针对现有方法固定块大小假设次优的问题，从预填充表示中预测最优块大小，实现样本级自适应决策。在Qwen3-4B上接受长度达5.92、加速比达4.20倍，且开销极小、即插即用。

- **Multi-Block Diffusion Language Models** `[扩散模型]` — [2606.29215](https://arxiv.org/abs/2606.29215) | [GitHub](https://github.com/SJTU-DENG-Lab/mbd-lms)
  > 提出多块扩散语言模型，通过并行生成多个token块提升扩散语言模型的生成效率与质量。核心方法是将序列划分为多块并联合去噪，缓解单步生成中的依赖断裂问题。实验在多项文本生成基准上验证了方法的有效性，实现了更快的采样速度与更好的生成质量。

- **Evolution Fine-Tuning: Learning to Discover Across 371 Optimization Tasks** `[微调]` — [2606.29082](https://arxiv.org/abs/2606.29082) | [GitHub](https://github.com/Open-Galapagos/evolution-fine-tuning)
  > 提出Evolution Fine-Tuning，一种跨371个优化任务学习发现能力的新型微调范式。将进化搜索策略蒸馏到语言模型中，使其能够自动设计优化算法。在广泛优化任务上超越了传统启发式方法和通用大模型基线，展现出强大的跨任务泛化能力。

- **SkillHone: A Harness for Continual Agent Skill Evolution Through Persistent Decision History** `[MeM]` — [2606.08671](https://arxiv.org/abs/2606.08671) | [GitHub](https://github.com/Tencent/SkillHone)
  > 提出SkillHone框架，通过持久化决策历史实现智能体技能的持续进化。设计了一套harness来管理智能体的经验回放、技能评估与迭代优化，支持在开放环境中持续提升任务解决能力。实验表明该方法能有效促进智能体技能的累积学习与迁移。

- **Managing Procedural Memory in LLM Agents: Control, Adaptation, and Evaluation** `[MeM]` — [2606.23127](https://arxiv.org/abs/2606.23127) | [GitHub](https://github.com/DavydenkoGr/AFTER)
  > 研究LLM智能体中的程序性记忆管理，提出控制、适应与评估程序性记忆的系统方法。通过结构化记忆表示和动态更新机制，使智能体能够将任务执行经验转化为可复用的程序知识。在多个智能体基准上验证了记忆管理对长期任务执行效率的提升效果。

- **DataEvolver: Self-Evolving Multi-Agent Data Construction for Text-Rich Image Generation** `[API]` — [2606.31537](https://arxiv.org/abs/2606.31537) | [GitHub](https://github.com/CSU-JPG/DataEvolver)
  > 提出DataEvolver，一种自进化的多智能体数据构建框架，用于生成富含文本的图像。通过多智能体协作不断迭代优化合成数据质量，并利用反馈机制自动修正数据缺陷。实验表明生成的数据能有效提升视觉语言模型在文本渲染和图文对齐任务上的性能。

- **Reinforcement Learning with Metacognitive Feedback Elicits Faithful Uncertainty Expression in LLMs** `[RL]` — [2606.32032](https://arxiv.org/abs/2606.32032) | [GitHub](https://github.com/yale-nlp/RLMF)
  > 提出利用元认知反馈进行强化学习的方法，使大语言模型能够真实表达不确定性。通过设计元认知奖励信号，引导模型在回答问题同时给出校准良好的置信度估计。实验显示该方法显著提升了LLM不确定性校准水平，同时保持或提升了任务准确率。

- **Little Brains, Big Feats: Exploring Compact Language Models** — [2606.30062](https://arxiv.org/abs/2606.30062) | [GitHub](https://github.com/SibNN/SLM-RAG-EVAL)
  > 系统探索小型语言模型在复杂任务上的能力边界，分析模型规模、架构设计与训练数据对压缩模型性能的影响。通过大量实验揭示了小模型在推理、知识和多任务学习中的涌现特性，为开发高效轻量级的语言模型提供了实证指导和设计洞见。

- **QVal: Cheaply Evaluating Dense Supervision Signals for Long-Horizon LLM Agents** — [2606.32034](https://arxiv.org/abs/2606.32034) | [GitHub](https://github.com/bethgelab/qval)
  > 提出QVal方法，以低成本评估长程LLM智能体的稠密监督信号。通过设计高效的中间步骤评估指标，减少了对昂贵环境交互或人工标注的依赖。在多个长程任务上验证了QVal能有效识别高质量轨迹，为智能体训练提供更可靠的反馈信号。

- **BrainJanus: A Unified Model for Understanding and Generation across Brain, Vision, and Language** `[VLM]` — [2606.30319](https://arxiv.org/abs/2606.30319) | [GitHub](https://github.com/HaitaoWuTJU/BrainJanus)
  > 提出BrainJanus统一模型，实现脑信号、视觉与语言三种模态的理解与生成。通过共享表示空间对齐神经影像、图像和文本，支持跨模态推理与生成任务。实验表明该模型在神经-视觉-语言联合任务上取得了领先性能，展现了多模态融合的新可能。

- **LUMOS: A Semantic Operating-System Layer for Accessibility-Grounded AI Agents** `[API]` — [2606.30697](https://arxiv.org/abs/2606.30697) | [GitHub](https://github.com/thotayogeswarreddy/Lumos)
  > 提出LUMOS，一种面向无障碍场景的语义操作系统层，为AI智能体提供可访问性驱动的环境交互接口。通过将GUI元素语义化并构建统一的行动空间，使智能体能够理解并操作复杂的用户界面。实验验证了该方法在无障碍任务中提升了智能体的执行成功率与可解释性。

- **Lexical Consensus: Grounded Word Learning and Shared Meaning in Artificial Agents** — [2606.22207](https://arxiv.org/abs/2606.22207) | [GitHub](https://github.com/patriciomvera/lexical-consensus)
  > 提出Lexical Consensus框架，研究人工智能体中的接地词汇学习与共享语义形成。通过多智能体交互机制，使智能体能够在开放环境中协商并建立共同的词义表示。实验表明该方法促进了智能体的符号接地能力和协作通信效率，为多智能体语言涌现提供了新思路。

## 2026年7月2日

- **Perceive-to-Reason: Decoupling Perception and Reasoning for Fine-Grained Visual Reasoning** `[VLM]` `[RL]` — [2607.01191](https://arxiv.org/abs/2607.01191) | [GitHub](https://github.com/ZJU-REAL/Perceive-to-Reason)
  > 提出Perceive-to-Reason框架，将细粒度视觉推理解耦为感知与推理两阶段：先定位问题相关视觉证据，再基于标注图像与裁剪区域作答。进一步提出PRA-GRPO角色感知强化学习策略，在仅使用最终答案监督下交替优化感知与推理。基于Qwen3-VL构建的P2R在V-Star与HR-Bench上显著超越基线，证明显式解耦感知与推理能有效提升细粒度视觉推理能力。

- **AutoTrainess: Teaching Language Models to Improve Language Models Autonomously** `[API]` — [2606.31551](https://arxiv.org/abs/2606.31551) | [GitHub](https://github.com/simple-agent-lab/AutoTrainess)
  > 提出AutoTrainess智能体，将语言模型后训练中的规划、数据准备、训练、评估与日志记录封装为agent-computer接口库，把人类经验外化为工作流与执行约束。在PostTrainBench上，AutoTrainess配合GPT-5.4取得26.94分，显著优于CLI-only基线，并能跨模型泛化，将DeepSeek-V4-Flash从12.13提升至19.58。

- **Graph-Native Reinforcement Learning Enables Traceable Scientific Hypothesis Generation through Conceptual Recombination** `[RL]` — [2607.00924](https://arxiv.org/abs/2607.00924) | [GitHub](https://github.com/lamm-mit/graph-preflexor-grpo)
  > 提出Graph-PRefLexOR图原生推理模型族，使用GRPO将科学假设生成组织为机制探索、图构建、模式提取与假设综合四阶段，把神经语言生成与符号关系结构结合，使推理过程可追踪、可复用。在材料科学与力学开放问题上的实验表明，相比基线提升40%-65%，推理可解释性显著增强，语义探索范围与多样性也大幅提升。

- **When LLMs Read Tables Carelessly: Measuring and Reducing Data Referencing Errors** `[微调]` — [2606.32029](https://arxiv.org/abs/2606.32029) | [GitHub](https://github.com/ayyyq/table-referencing)
  > 首次系统评估大语言模型在表格任务中的数据引用错误（DRE），发现该错误普遍存在于1.7B到20B参数的模型中。研究将数据引用作为critic引入推理流程，通过critic-based filtering与rejection sampling将答案准确率最高提升12.0%。此外训练了一个4B参数的轻量critic模型，在分布内与分布外DRE检测上平均F1达78.2%，可有效辅助更大模型的推理。

- **PixelEyes: Decoupling Perception and Reasoning for Pinpoint Visual Evidence Seeking** `[VLM]` — [2607.00115](https://arxiv.org/abs/2607.00115) | [GitHub](https://github.com/godx-7/PixelEyes-train-infer-eval)
  > 提出PixelEyes多轮视觉推理智能体，将推理与感知显式解耦：reasoner决定寻找什么目标，专用感知工具负责精确定位。引入mask-guided视觉搜索与语义区域BFS探索机制，避免反复裁剪错误子区域导致的冗长轨迹。通过重合成专家轨迹构建PixelEyes-6K数据集内化上述能力，并在零提示视觉搜索基准Pinpoint-Bench上验证了pinpoint定位与推理的分离效果。

## 2026年7月3日

- **Program-as-Weights: A Programming Paradigm for Fuzzy Functions** — [2607.02512](https://arxiv.org/abs/2607.02512) | [GitHub](https://github.com/programasweights/programasweights-python)
  > 提出模糊函数编程范式Program-as-Weights（PAW），将自然语言规范编译为本地可执行的小型神经工件。40亿参数编译器在自建FuzzyBench数据集上训练，生成参数高效适配器并注入冻结的轻量解释器。0.6B Qwen3解释器即可达到直接提示Qwen3-32B的性能，推理内存降至约五十分之一，在MacBook M3上达30 tokens/s，将基础模型从「求解器」转为「工具构建器」。

- **AgenticSTS: A Bounded-Memory Testbed for Long-Horizon LLM Agents** `[MeM]` — [2607.02255](https://arxiv.org/abs/2607.02255) | [GitHub](https://github.com/AlayaLab/AgenticSTS)
  > 提出一种有界记忆的长期LLM Agent契约：每次决策都从按类型检索组装的新用户消息出发，不追加原始跨决策转录，使提示长度始终有界且可独立消融。作者在《Slay the Spire 2》中实例化该契约，通过298条轨迹与冻结记忆快照，研究显式记忆层如何影响长期决策。实验显示启用策略性技能层后胜率从3/10提升至6/10，为长期Agent的记忆系统设计提供了可复现的测试平台与方法论。

- **Multi-Resolution Flow Matching: Training-Free Diffusion Acceleration via Staged Sampling** `[扩散模型]` — [2607.01642](https://arxiv.org/abs/2607.01642) | [GitHub](https://github.com/Xingyu-Zheng/MrFlow)
  > 提出无需训练的多分辨率流匹配扩散加速策略MrFlow。先在低分辨率快速生成主体结构，再用轻量GAN在像素空间上采样，注入低强度噪声进行高频重采样，最后在高分辨率精修细节。在FLUX.1-dev和Qwen-Image上实现10倍端到端加速，OneIG差距控制在1%以内，与timestep distillation联用可达25倍加速。

- **Breaking Failure Cascades: Step-Aware Reinforcement Learning for Medical Multimodal Reasoning** `[RL]` — [2606.31825](https://arxiv.org/abs/2606.31825) | [GitHub](https://github.com/dmis-lab/MRPO)
  > 提出医学推理感知策略优化MRPO，针对医疗多模态推理中早期错误引发的级联失败问题。当最终答案错误时，对早期无效推理步骤施加指数级更大惩罚，在保留成功路径的同时打断失败级联。在三种多模态LLM骨干上均优于标准GRPO；在Qwen3-VL-8B-Instruct上超过HuatuoGPT-Vision-34B达2.79分，早期失败率从64.0%降至13.0%。

- **Logit-Contribution Scoring Identifies Non-Literal Retrieval Heads** `[长文本]` — [2607.01002](https://arxiv.org/abs/2607.01002) | [GitHub](https://github.com/aryopg/locos)
  > 提出Logit-Contribution Scoring（LOCOS），识别长上下文LLM中执行非字面综合的检索头。不同于只奖励字面复制的方法，LOCOS通过OV电路输出在答案token反嵌入方向上的投影打分。在Qwen3、Gemma-3、OLMo-3.1上，消融前50个LOCOS头即可将Qwen3-8B在NoLiMa上的ROUGE-L从0.401压至0.000，对参数化回忆与算术推理影响甚微。

- **From SRA to Self-Flow: Data Augmentation or Self-Supervision?** `[扩散模型]` — [2607.02508](https://arxiv.org/abs/2607.02508) | [GitHub](https://github.com/vvvvvjdy/SRA)
  > 重新审视从SRA到Self-Flow的性能提升来源。通过Attention Separation保留双时间步输入但阻断不同噪声层级token间注意力，作者发现移除交互并未降低性能甚至略有提升，说明增益主要来自噪声维度的数据增强。Attention Separation将单张图像拆为多个有效训练片段实现增强。基于这些观察，作者在ImageNet上验证了结合自表示对齐与注意力分离增强的有效性。

- **InstanceControl: Controllable Complex Image Generation without Instance Labeling** `[VLM]` — [2606.31924](https://arxiv.org/abs/2606.31924) | [GitHub](https://github.com/liuxiaoyu1104/InstanceControl)
  > 提出InstanceControl，一种无需实例标注的多实例可控图像生成方法。针对现有方法难以将实例描述与视觉条件中对应区域准确关联的瓶颈，作者利用视觉语言模型自动从文本提示解析实例描述，并基于视觉条件预测实例掩码；同时引入自适应掩码精化策略，在生成过程中动态去噪。实验表明，该方法在多实例复杂场景生成中达到了更高的保真度和实例级控制精度，优于现有最先进方法。

- **Representation Distribution Matching for One-Step Visual Generation** `[扩散模型]` — [2607.02375](https://arxiv.org/abs/2607.02375) | [GitHub](https://github.com/vita-epfl/RDM)
  > 系统研究Representation Distribution Matching（RDM）范式，在冻结预训练编码器下匹配特征分布训练一步图像生成器。实验发现正确估计MMD、更大批次与多编码器组合是关键，提出SW_r14指标。iRDM在ImageNet一步生成达SW_r14 1.30，用90 H200 GPU小时将四步FLUX.2蒸馏为一步生成器，在GenEval与PickScore优于原四步模型。

- **AutoMem: Automated Learning of Memory as a Cognitive Skill** `[MeM]` — [2607.01224](https://arxiv.org/abs/2607.01224) | [GitHub](https://github.com/autoLearnMem/AutoMem)
  > 将记忆管理视为LLM Agent可学习的认知技能，提出AutoMem框架。作者把文件系统操作提升为与任务动作同级的记忆动作，让模型自主管理记忆。框架包含两个循环：强LLM回顾完整轨迹并迭代优化记忆结构；从多轮片段中识别良好的记忆决策作为训练信号以提升模型记忆能力。在Crafter、MiniHack和NetHack三个长期任务中，仅优化记忆即可使32B开源模型性能提升约2至4倍，接近前沿系统水平。

- **Transferability for General Reasoning: An Automated Curriculum for Multi-Domain RLVR** `[RL]` — [2606.25178](https://arxiv.org/abs/2606.25178) | [GitHub](https://github.com/YangYongJin/transfer-aware-curriculum)
  > 提出Transfer-Aware Curriculum（TAC），一种面向多领域RLVR的在线课程方法。TAC利用GRPO训练中的优势与投影梯度信号，估计更新对各领域的跨域迁移收益，优先采样能带来广泛收益的域，额外开销不到1%。在六个推理域上，TAC在Qwen3-1.7B和Llama3.2-3B均取得最佳宏平均准确率，相比仅考虑可学习性的课程提升最多2.8分，并避免主导域过度采样。

- **WARP: Weight-Space Analysis for Recovering Training Data Portfolios** — [2607.01686](https://arxiv.org/abs/2607.01686) | [GitHub](https://github.com/SprocketLab/WARP)
  > 提出WARP框架，仅利用发布的基础模型与微调后权重恢复微调模型的训练数据域比例。通过对基础模型与微调模型进行模型合并插值，生成近似缺失训练轨迹的伪检查点，从而在权重空间暴露训练数据的几何足迹；再提取几何特征并映射到域比例。在BERT与GPT-2上的受控实验中，WARP平均MAE分别低至0.046与0.104，优于成员推断及使用真实训练轨迹的变体，为理解训练数据组成提供了新的权重空间视角。

## 2026年7月6日

- **Securing the AI Agent: A Unified Framework for Multi-Layer Agent Red Teaming** `[API]` — [2606.31227](https://arxiv.org/abs/2606.31227) | [GitHub](https://github.com/Tencent/AI-Infra-Guard)
  > 该工作提出AI-Infra-Guard开源框架，针对AI Agent在基础设施、协议/工具、智能体行为和模型四个层面的攻击面进行分层红队测试。框架融合了确定性规则匹配、LLM驱动的MCP服务器审计、多轮黑盒Agent红队测试以及26种以上攻击算子的越狱测试，覆盖75个以上AI组件与1400余条漏洞规则，为Agent安全提供统一评估基础。

- **Interpretation-Oriented Cloud Removal via Observation-Anchored Residual Flow with Geo-Contextual Alignment** `[扩散模型]` — [2607.02471](https://arxiv.org/abs/2607.02471) | [GitHub](https://github.com/wzy6055/GACR)
  > 本文提出GACR框架用于遥感图像去云，强调下游解释任务的语义一致性。核心OAR-Flow将去云建模为基于物理的残差反演过程，以含云观测为锚点实现快速稳定重建；GCPA利用视觉基础模型约束语义流形。在6个数据集和12个下游任务上验证有效。

- **Measuring the Gap Between Human and LLM Research Ideas** `[无需训练]` — [2607.01233](https://arxiv.org/abs/2607.01233) | [GitHub](https://github.com/ziyuuc/TasteGap)
  > 该研究构建大规模评估框架，衡量大型语言模型生成的研究想法与人类研究者之间的差距。作者从高质量人类论文中逆向工程出核心想法的灵感来源，让模型基于相关前期工作生成新想法，并引入机会模式与研究范式双轴研究品味分类法。实验发现，LLM想法一致地集中于桥接式机会与综合方法，而人类分布更广，揭示出当前LLM在创新品味上的系统性偏差。

- **Generated Contents Enrichment** — [2405.03650](https://arxiv.org/abs/2405.03650) | [GitHub](https://github.com/Mahdi-Naseri/GCE)
  > 本文研究生成内容增强（GCE）任务，将稀疏场景描述显式扩充为场景图再渲染为语义更丰富的图像。方法采用联合训练的对抗框架，使用图卷积网络预测额外物体及其关系，扩展输入场景图，再通过图像生成管线输出结果。在Visual Genome数据集上的实验表明，该框架在场景图增强指标、图像质量、定性样例和用户研究中均取得更好表现，生成的内容视觉合理且结构连贯。

## 2026年7月7日

- **MANCE: Manifold Aware Concept Erasure** — [2607.03973](https://arxiv.org/abs/2607.03973) | [GitHub](https://github.com/MatanAvitan/mance)
  > 本文提出基于流形约束假设的概念擦除方法 MANCE。该假设认为自然表示集中于低维流形，干预应限制在流形上以保留其他信息。MANCE 利用目标概念分类器信号迭代更新表示，并将更新投影到估计流形。在 119 项文本与视觉设定中，MANCE 持续降低概念泄漏；MANCE++ 通过预置闭式擦除算法取得非线性概念擦除的最先进结果。

- **Do All Visual Tokens Matter Equally? Object-Evidence Preserving Token Merging for Vision-Language Retrieval** `[VLM]` — [2607.04605](https://arxiv.org/abs/2607.04605) | [GitHub](https://github.com/dmis-lab/SaMer)
  > 针对多向量视觉-语言检索中图像侧 token 稠密问题，本文提出对象感知 token 合并框架 SaMer。训练时利用对象标注作为合并先验以避免跨实例混合，推理无需检测器，仅适配共享投影层并冻结骨干。在 ColPali 上，SaMer 以 K=64 移除 93% 以上图像 token，存储降低 16.09 倍，并在 Flickr30K 与 MSCOCO 的 R@1 上取得提升。

- **LLM-as-a-Verifier: A General-Purpose Verification Framework** `[无需训练]` `[API]` — [2607.05391](https://arxiv.org/abs/2607.05391) | [GitHub](https://github.com/llm-as-a-verifier/llm-as-a-verifier)
  > 本文将验证视为大语言模型的新扩展维度，提出通用验证框架 LLM-as-a-Verifier。不同于输出离散分数的评判器，它基于评分 token 的 logit 分布计算期望以生成连续分数，支持细粒度、重复评估与标准分解。在 Terminal-Bench V2、SWE-Bench Verified 等多个 Agent 基准上取得最先进性能，并能为 RL 提供稠密反馈。

- **Safety Testing LLM Agents at Scale: From Risk Discovery to Evidence-Grounded Verification** `[API]` — [2607.01793](https://arxiv.org/abs/2607.01793) | [GitHub](https://github.com/Yunhao-Feng/Vera)
  > 本文提出端到端自动化安全测试框架 Vera，将软件工程测试原则应用于非确定性 LLM Agent。它通过文献驱动探索构建风险分类体系，组合生成可执行安全用例，并在隔离沙箱中自适应执行，由基于证据的验证器判定结果。在 OpenClaw、Hermes、Codex 与 Claude Code 上的评估显示多通道攻击平均成功率达 93.9%，并发布 1600 用例的 Vera-Bench。

## 2026年7月8日

- **Hierarchical Sparse Attention Done Right: Toward Infinite Context Modeling** `[长文本]` — [2607.02980](https://arxiv.org/abs/2607.02980) | [GitHub](https://github.com/Tencent-Hunyuan/HiLS-Attention)
  > 提出HiLS-Attention层次化地标稀疏注意力机制，通过端到端语言建模损失学习块选择，将查询与检索到的块独立做注意力并按块得分融合，实现原生稀疏训练与超长上下文外推。实验表明，在超长序列建模任务上HiLS-Attention可媲美甚至超越全注意力，同时显著降低二次计算开销。

- **Vision as Unified Multimodal Generation** `[VLM]` `[微调]` — [2607.06560](https://arxiv.org/abs/2607.06560) | [GitHub](https://github.com/OpenSenseNova/SenseNova-Vision)
  > 将计算机视觉统一为multimodal generation任务，SenseNova-Vision通过自然语言指令与视觉提示指定任务，并以文本、图像或图文混合形式输出结果。作者构建了覆盖文本、图像与混合目标的大规模视觉指令-回复语料，基于预训练统一多模态模型进一步训练，在多种视觉任务上实现统一生成范式。

- **SkillOpt-Lite: Better and Faster Agent Self-evolution via One Line of Vibe** `[API]` — [2607.03451](https://arxiv.org/abs/2607.03451) | [GitHub](https://github.com/EvolvingLMMs-Lab/SkillOpt-Lite)
  > 提出SkillOpt-Lite极简agent技能优化流程，基于零阶优化将中心差分、信任域等经典方法映射到技能轨迹优化，通过文件系统探索、共识属性挖掘与独立验证门控实现收敛。实验在LiveMath等任务上较完整SkillOpt大幅提升，同时显著加速收敛，展示了轻量agent自进化的可行路径。

- **DSpark: Confidence-Scheduled Speculative Decoding with Semi-Autoregressive Generation** `[无需训练]` — [2607.05147](https://arxiv.org/abs/2607.05147) | [GitHub](https://github.com/deepseek-ai/DeepSpec)
  > 提出DSpark推测解码框架，通过半自回归架构将并行骨干与轻量序列模块结合，建模块内依赖以缓解后缀接受率衰减；并引入置信度调度验证，根据前缀存活概率与引擎负载动态调整验证长度。在DeepSeek-V4在线服务中，DSpark较MTP-1提速60%至85%，扩展serving Pareto前沿。

- **Nemotron-Labs-Diffusion: A Tri-Mode Language Model Unifying Autoregressive, Diffusion, and Self-Speculation Decoding** `[扩散模型]` — [2607.05722](https://arxiv.org/abs/2607.05722) | [GitHub](https://github.com/NVIDIA-NeMo/Megatron-Bridge)
  > 提出Nemotron-Labs-Diffusion三模态语言模型，在同一架构内统一自回归、扩散与自推测解码，通过联合AR-扩散目标训练。扩散提供前瞻规划能力，AR提供左到右语言先验；自推测模式下扩散起草、AR验证，接受率与设备效率均优于MTP。模型缩放至3B/8B/14B并在多设置下超越SOTA。

- **PointDiT: Pixel-Space Diffusion for Monocular Geometry Estimation** `[扩散模型]` — [2607.02515](https://arxiv.org/abs/2607.02515) | [GitHub](https://github.com/apple/ml-hypersim)
  > 提出基于普通ViT的像素空间Diffusion Transformer，直接在原始3D点图块上建模，并以DINOv3图像token为条件，无需点图tokenizer即可从头训练扩散骨干。在单目几何估计任务上，该方法超越复杂的latent diffusion与混合方法，生成更清晰几何结构并提升透明与高度歧义区域的鲁棒性。

- **Rank-Then-Act: Reward-Free Control from Frame-Order Progress** `[RL]` `[VLM]` — [2607.01897](https://arxiv.org/abs/2607.01897) | [GitHub](https://github.com/corl-team/rank-then-act)
  > 提出Rank-Then-Act框架，从专家视频演示中学习奖励无关的控制策略。将VLM离线训练为基于进度的序数打分器，通过GRPO目标对乱序帧序列排序；并提出Spearman秩相关奖励函数，为RL提供有界、尺度不变的信号。在PyBoy离散控制与MetaWorld连续控制任务上验证了有效迁移。

- **When Classic Cache Policies Fail: Learning-Augmented Replacement for Semantic Retrieval Buffers** — [2607.00394](https://arxiv.org/abs/2607.00394) | [GitHub](https://github.com/langchain-ai/langchain)
  > 将LLM agent的语义检索缓冲区管理形式化为带切换成本的在线语义缓存替换问题，发现LRU/LFU等经典启发式在语义负载上持续弱于FIFO。提出SOLAR学习增强框架，通过后悔累积决定修改时机、贝叶斯在线学习选择内容，并证明其竞争比不超过3，在DialSim与LoCoMo上显著超越经典策略。

- **SWE-Review: Closing the Loop on Issue Resolution with Agentic Code Review** `[微调]` — [2607.06065](https://arxiv.org/abs/2607.06065) | [GitHub](https://github.com/SWE-Lego/SWE-Review)
  > 提出SWE-Review框架，将AI生成PR的一次性生成转变为agentic代码审查闭环：审查agent探索仓库、决策是否接受并提供结构化反馈以迭代修订。构建SWE-Review-Bench与SWE-Review-Traj数据集，实验显示生成-审查-修订循环在审查准确率与修订后问题解决率上超越单轮固定上下文审查，并可迁移提升issue解决。

- **PluraMath: Extending Mathematical Reasoning Evaluation Beyond High-Resource Languages** — [2607.05992](https://arxiv.org/abs/2607.05992) | [GitHub](https://github.com/TUM-NLP/pluramath)
  > 将数学推理评测扩展到18种代表性不足的语言，覆盖6个语系。通过人工校验的翻译流程构建PluraMath数据集，并对27个推理LLM（从小规模到闭源集成）进行系统评测，揭示当前模型在多语言数学推理上的性能差距与资源偏见，为低资源语言推理研究提供基准。

- **HunyuanOCR-1.5: Making Lightweight OCR VLMs Faster and Better** `[VLM]` — [2607.04884](https://arxiv.org/abs/2607.04884) | [GitHub](https://github.com/Tencent-Hunyuan/HunyuanOCR)
  > 提出轻量化端到端OCR专用视觉语言模型HunyuanOCR-1.5，统一文档解析、文本检测、信息抽取、图文翻译与多图理解。引入DFlash加速OCR长结构化输出解码，实现6.37倍Transformer推理加速；并通过Agentic Data Flow将模型弱点自动转化为数据需求，在多项OCR基准上取得速度与精度领先。

- **Where to cut, how deep: BPE and Unigram-LM on chemistry SMILES** — [2607.05691](https://arxiv.org/abs/2607.05691) | [GitHub](https://github.com/hunter-heidenreich/smiles-subword-vocabularies)
  > 系统比较化学SMILES上的BPE与Unigram-LM分词器，在固定165词表、小词表可学习嵌入场景下评估22种匹配条件。发现两种算法构建的子词表几乎互不相交，Unigram-LM将分子切分为更多token；研究为化学语言模型的tokenizer选择与分子表示提供了实证依据。

- **RuleChef: Grounding LLM Task Knowledge in Human-Editable Rules** — [2607.01293](https://arxiv.org/abs/2607.01293) | [GitHub](https://github.com/KRLabsOrg/rulechef)
  > 提出RuleChef框架，利用大语言模型根据任务描述与少量标注示例生成可解释、可人工编辑的规则，并基于额外样本与人类反馈迭代修复错误。学习完成后即可脱离LLM，得到快速且确定性的NLP规则系统，在文本分类与NER等任务上兼具高精度与可解释性。

- **SiamJEPA: On the Role of Siamese Student Encoders in JEPA** — [2607.04044](https://arxiv.org/abs/2607.04044) | [GitHub](https://github.com/facebookresearch/mae)
  > 研究JEPA自监督表示学习中Siamese学生编码器的作用，提出SiamJEPA：将掩码Siamese学生编码器与EMA教师网络结合，从脑启发表示学习角度统一预测与对比目标。实验表明双学生编码器可提升表示质量，为JEPA架构设计与自监督视觉学习提供了新视角。

## 2026年7月9日

- **Sparse Delta Memory: Scaling the State of Linear RNNs through Sparsity** `[长文本]` — [2607.07386](https://arxiv.org/abs/2607.07386) | [GitHub](https://github.com/facebookresearch/sparse-delta-memory)
  > 提出Sparse Delta Memory（SDM），通过稀疏寻址机制大幅扩展门控线性RNN的隐状态容量，在等FLOP约束下显著提升长上下文回忆与上下文学习能力。该方法基于Gated DeltaNet架构，将稠密键值外积替换为对大型显式记忆的稀疏读写，并进一步将初始状态学习为参数化记忆。实验表明，SDM在多种长程检索与常识推理任务上均取得性能提升。

- **Teaching LLMs a Low-Resource Language: Enhancing Code Completion in Pharo** `[微调]` — [2607.04939](https://arxiv.org/abs/2607.04939) | [GitHub](https://github.com/kilian-kier/pharo-llm-completion)
  > 针对Pharo等低资源编程语言代码补全数据稀缺的问题，构建端到端的数据整理、持续预训练与微调流程，在保持模型轻量的同时显著提升Pharo代码补全准确率。研究还设计了评估Pharo语法学习与真实代码补全能力的基准，实验表明专用模型不仅大幅超越基础检查点，还能超过规模更大的通用代码大模型，证明在低资源语言上部署实时LLM代码补全的可行性。

- **Wake up for Touch! Mask-isolated Tactile Alignment Learning in MLLMs** `[VLM]` — [2607.00302](https://arxiv.org/abs/2607.00302) | [GitHub](https://github.com/ewha-mmai/splash)
  > 提出Splash，一种面向多模态大语言模型的掩码隔离触觉对齐学习框架。通过量化各参数重要性并将参数空间划分为关键子空间与休眠子空间，仅更新休眠部分来学习触觉对齐，从而避免灾难性遗忘并保护既有视觉语言推理能力。实验表明Splash在SSVTP、TVL、TacQuad等视觉触觉基准上达到领先性能，且不增加LLM推理开销。

## 2026年7月10日

- **Why Can't I Open My Drawer? Mitigating Object-Driven Shortcuts in Zero-Shot Compositional Action Recognition** — [2601.16211](https://arxiv.org/abs/2601.16211) | [GitHub](https://github.com/KHU-VLL/RCORE)
  > 本文针对零样本组合动作识别中模型依赖物体捷径而非时序线索的问题，提出RCORE方法。通过共现先验正则化将频繁共现视为硬负例以抑制捷径，并使用时序顺序正则化学习与时序grounded的动词表示。在Sth-com与EK100-com基准上的诊断指标与组合泛化性能均显著提升，验证了缓解物体驱动捷径的有效性。

- **Enhancing In-context Panoramic Generation via Geometric-aware Pretraining** — [2607.08765](https://arxiv.org/abs/2607.08765) | [GitHub](https://github.com/Insta360-Research-Team/Canvas360)
  > 本文提出Canvas360框架，通过几何感知预训练实现上下文全景图像生成。构建100万高质量成对全景数据集Canvas360Dataset，支持风格迁移、修复、补全与编辑等任务。建模上引入并行深度生成、速度循环填充与相似度损失，提升几何一致性与全局连贯性。实验在全景FAED等指标上取得领先性能，展现出统一的上下文全景生成能力。

- **Jet-Long: Efficient Long-Context Extension with Dynamic Bifocal RoPE** `[长文本]` `[无需训练]` — [2607.07740](https://arxiv.org/abs/2607.07740) | [GitHub](https://github.com/jet-ai-projects/jet-long)
  > 本文提出Jet-Long，一种无需微调的长上下文扩展方法，通过动态双焦RoPE在短文本保持原模型保真度、长文本实现干净外推。融合注意力合并与即时RoPE校正，推理开销低于4%，H100上可达1.39倍FA2吞吐。在Qwen3 1.7B/4B/8B上至128K的RULER中领先最强基线4.79/2.18/2.03个百分点，并在HELMET-RAG与PG-19上取得最佳。

- **DrugGen 2: A disease-aware language model for enhancing drug discovery** `[RL]` `[微调]` — [2607.08404](https://arxiv.org/abs/2607.08404) | [GitHub](https://github.com/alimotahharynia/DrugGen-2)
  > 本文提出DrugGen-2，一种面向药物发现、融合疾病本体与靶蛋白序列的疾病感知分子生成模型。基于整理后的批准药物数据，对预训练GPT-2执行监督微调与GRPO强化学习，奖励函数兼顾化学有效性、新颖性、多样性与预测结合亲和力。在糖尿病肾病相关五个蛋白靶点上，生成分子在独特性、结构相似性与结合亲和力上均优于DrugGPT与DrugGen基线。

- **Linear Attention Architectures: Mechanisms, Trade-offs, and Cross-Layer Routing** `[长文本]` — [2607.07953](https://arxiv.org/abs/2607.07953) | [GitHub](https://github.com/tommasocerruti/linear-attention-architectures)
  > 本文统一对比softmax与DeltaNet、Gated DeltaNet、Kimi Delta Attention等循环线性注意力架构，建立共同循环记忆表示并提出轻量跨层路由CLVR。基于350M参数、15B token的实验显示，Kimi Delta Attention加Muon验证损失最低，Gated DeltaNet加AdamW吞吐最高，混合栈损失更优，CLVR进一步提升两类架构最终损失。

- **Flash-BoN: Instant Drafts for Inference-Time Scaling in Diffusion Models** `[无需训练]` `[扩散模型]` — [2607.04461](https://arxiv.org/abs/2607.04461) | [GitHub](https://github.com/flash-bon/flash-bon)
  > 本文提出Flash-BoN，面向扩散模型推理时扩展的即时草稿生成方法。通过timestep截断、层跳过与激活代理三种互补加速策略生成大量低成本候选草稿，再经多阶段验证筛选并精修为高质量输出。在固定墙钟预算下，Flash-BoN在三个基准与三种模型尺度上持续优于基线，大模型增益达8% AUC，且可与反思式提示优化等正交技术结合再提升16% AUC。

- **A Sparse and Truncated State Vector Simulator for Peaked Circuits** — [2607.07816](https://arxiv.org/abs/2607.07816) | [GitHub](https://github.com/diogoff/qstvec)
  > 本文提出面向peaked量子电路的稀疏截断态矢量模拟器。利用输出分布尖锐峰值特性，以稀疏表示仅存储非零振幅的截断态矢量，在经典计算机上高效近似模拟。所有操作向量化并可利用硬件加速，在开源实现中讨论了性能与局限，为特定量子电路的经典模拟提供了更高效的工具。

- **ARDY: Autoregressive Diffusion with Hybrid Representation for Interactive Human Motion Generation** `[扩散模型]` — [2607.08741](https://arxiv.org/abs/2607.08741) | [GitHub](https://github.com/nv-tlabs/ardy)
  > 本文提出ARDY，一种支持在线文本提示与灵活运动学约束的实时三维人体动作流式生成框架。采用显式根特征与隐式身体嵌入的混合表示，以及可变历史上下文的两阶段自回归Transformer去噪器，在HumanML3D与Bones Rigplay数据集上验证了高动作质量与约束遵循性，并展示了交互式文本、关键帧与路径跟随等演示。

## 2026年7月13日

- **From RGB Generation to Dense Field Readout: Pixel-Space Dense Prediction with Text-to-Image Models** `[扩散模型]` — [2607.06553](https://arxiv.org/abs/2607.06553) | [GitHub](https://github.com/xmz111/ReChannel)
  > 提出 ReChannel，将预训练文本到图像 DiT 的生成能力迁移到像素空间密集预测任务。核心思路是保留 VAE 编码器输入分布，去掉目标侧解码器，在冻结 DiT 上加任务 LoRA，并用共享的 token-local 线性头将每个 token 映射到 p×p×K_t 的像素空间 patch，仅约 33K 参数且无需空间混合。在 FLUX-Klein 上于六项密集预测任务和十余个基准测试表明，该方法在 trimap-free matting、KITTI 深度和指代分割上取得 SOTA，且在 4B 规模下比编辑+隐式解码方案精度更高、速度快 2.48 倍。

- **PanoWorld: Real-World Panoramic Generation** `[扩散模型]` — [2607.09661](https://arxiv.org/abs/2607.09661) | [GitHub](https://github.com/Insta360-Research-Team/PanoWorld)
  > 提出 PanoWorld，一种真实世界全景生成模型，利用全向表示的旋转等变性质将旋转视为隐式几何变换，把相机轨迹简化为固定朝向的平移。通过 Dense Panoramic Ray-Conditioning（DPRC）和 Geometry-aware Memory Augmentation（GMA）分别建模当前动作与长程记忆，并采用三阶段训练流程逐步优化各组件。为评估大尺度空间变化与多样光照下的物理一致性，构建 World360 数据集（含全景无人机实拍与 AirSim360 合成片段）。实验表明 PanoWorld 显著优于对比方法，模型、训练代码与数据将开源。

- **A Sovereign, Open-Source Foundation Model for German and English** — [2607.09424](https://arxiv.org/abs/2607.09424) | [GitHub](https://github.com/soofi-project/Soofi-Pretraining)
  > 发布 Soofi S 30B-A3B，一个面向德语和英语的主权开源混合 Mamba-Transformer MoE 基础模型。每 token 仅激活 3B 参数，推理缓存随上下文增长近乎恒定，在长上下文高并发场景较稠密模型具吞吐量优势。模型在德国工业 AI 云（慕尼黑 Deutsche Telekom 运营）上完成端到端预训练，约 27 万亿 token 并故意上采样德语数据。在英德综合基准上追平 14-27B 稠密模型，代码任务在 17 个开源基线中最佳，且超越所有欧洲主权基线。权重、中间检查点、完整数据来源、超参数及训练评估代码将以宽松许可开源。

- **VaseMuseum: Digital Intelligent Museum for Ancient Greek Pottery** `[VLM]` `[无需训练]` `[API]` — [2607.06374](https://arxiv.org/abs/2607.06374) | [GitHub](https://github.com/AIGeeksGroup/VaseMuseum)
  > 提出 VaseMuseum，一个面向古希腊陶器的轻量级模块化多模态智能数字博物馆框架。VaseAgent 支持 2D 图像与 3D 文物，通过多模态感知、3D 感知推理、外部知识检索和推理时可靠性控制回答开放性问题。具体地，source-level 控制从权威网络与博物馆来源检索并选择多样可验证证据；response-level 控制将生成声明与证据池核对，在支持不足或冲突时给出中性、有证据边界的回答。此外，采用无需训练、类似 GRPO 的选择机制，偏爱引用有效且置信度校准的回复。模拟实验显示其在引用有效性、减少幻觉和模糊场景中性回答上优于搜索增强 VLM 基线。

## 2026年7月14日

- **LightMem-Ego: Your AI Memory for Everyday Life** `[MeM]` `[API]` `[VLM]` — [2607.11487](https://arxiv.org/abs/2607.11487) | [GitHub](https://github.com/zjunlp/LightMem-Ego)
  > LightMem-Ego 是面向日常生活辅助的轻量级流式多模态记忆系统，可部署于智能手机与 AI 眼镜。系统持续捕获第一人称视觉与音频流，按时间轴对齐并组织为当前、短期与长期三级层次化记忆。查询时动态路由到合适层级，检索带时间戳的多模态证据后生成答案。演示涵盖寻物、对话回忆与生活摘要等场景，后端采用 FastAPI，前端支持 Web 与 Rokid 眼镜，仓库含前后端及 Android 应用实现。

## 2026年7月15日

- **Search Beyond What Can Be Taught: Evolving the Knowledge Boundary in Agentic Visual Generation** `[VLM]` — [2607.05382](https://arxiv.org/abs/2607.05382) | [GitHub](https://github.com/HaozheH3/SearchGen)
  > 针对视觉生成器在开放世界知识上的瓶颈，提出 SearchGen 框架，将搜索工具引入智能视觉生成。构建 SearchGen-20K 与 SearchGen-Bench（20,839 条跨 12 类失败模式、22 个领域的提示），发现前沿开放生成器仅得 21~28 分。通过 teach-then-search 协同训练动态发现生成器知识边界，实现单调递进的自我改进，并开源完整数据集与可复现 harness。

- **Let RGB Be the Language of Vision** `[VLM]` — [2607.12450](https://arxiv.org/abs/2607.12450) | [GitHub](https://github.com/yangtiming/RINO)
  > 提出 RGB In and RGB Out（RINO）统一视觉建模范式：将掩码、深度图等结构化视觉信号编码为 RGB 图像，把各类视觉任务统一为 RGB-to-RGB 图像编辑问题。不同视觉信息共享同一编解码架构与参数，使单一模型通过统一视觉接口跨任务迁移。基于通用图像编辑骨干网络，RINO 在无需任务特定微调的情况下，在分割、深度估计与姿态到图像生成等任务上均展现出有竞争力的零样本性能。

- **MonkeyOCRv2: A Visual-Text Foundation Model for Document AI** `[VLM]` — [2607.11562](https://arxiv.org/abs/2607.11562) | [GitHub](https://github.com/Yuliang-Liu/MonkeyOCRv2)
  > 提出面向文档 AI 的视觉-文本基础模型 MonkeyOCRv2。构建最大文档图像预训练语料 MonkeyDoc v2（1.13 亿张图像、17 种语言），联合学习图像到文本生成与像素级文档重建：前者对齐视觉表征与文本内容，后者保留字符笔画与版面细节。在文本识别、公式识别、文本检测等五项任务上性能一致提升；作为多模态大模型视觉编码器，0.7B 文档解析模型在 MDPBench 上超越此前最佳 3B 模型 2.8 个百分点。

## 2026年7月16日

- **Boogu-Image-0.1: Boosting Open-Source Unified Multimodal Understanding and Generation** `[VLM]` `[扩散模型]` — [2607.13125](https://arxiv.org/abs/2607.13125) | [GitHub](https://github.com/boogu-project/Boogu-Image)
  > 提出 Boogu-Image-0.1 开源统一多模态理解与生成模型家族，包含 Base、Turbo、Edit 与 Edit-Turbo 四个变体，支持高质量文生图、快速推理、指令编辑与中英双语文本渲染。通过改进模型理解、数据质量与训练流程，并结合 agentic 推理时扩展，在仅 2.09 亿张独特图像、约 40 万美元理论训练成本下达到接近闭源系统的性能，在标准 benchmark 上超越其他开源模型。

- **KnowAct-GUIClaw: Know Deeply, Act Perfectly, Personal GUI Assistant with Self-Evolving Memory and Skill** `[API]` `[MeM]` — [2607.12625](https://arxiv.org/abs/2607.12625) | [GitHub](https://github.com/HITsz-TMG/KnowAct)
  > 提出 Know Deeply, Act Perfectly 范式与 KnowAct-GUIClaw 框架，针对 OpenClaw 在跨平台 GUI 交互与自我进化机制方面的不足进行改进。框架采用 Know-Route-Act-Reflect 四阶段流程：主机 agent 基于累积的交互经验与任务相关知识进行长程任务分解与分配；可插拔的 GUI 子 agent 配备经验归因记忆系统与自进化技能库，实现跨平台迁移与快速路径集成。实验覆盖 Android、iOS、HarmonyOS 与 Windows，在 MobileWorld 长程 benchmark 上以 64.1% 取得最佳性能，超越 Seed-2.0-Pro 与 GPT-5.5。

- **Registers Matter for Pixel-Space Diffusion Transformers** `[扩散模型]` — [2605.16147](https://arxiv.org/abs/2605.16147) | [GitHub](https://github.com/quickjkee/register-guidance)
  > 研究 register token 在扩散 Transformer（DiT）中的作用机制。与 ViT 不同，DiT 不存在显著的 patch-token outlier，但 register token 仍能提升生成质量，且在 pixel-space DiT 中效果优于 latent-space DiT。通过分析中间表征发现，register token 能在高噪声水平下产生更清晰的特征图，从而改善视觉结构与 coherence。基于这些观察，提出 Register Guidance 技术，显式增强对视觉结构和一致性改善负责的 register token 的贡献。

- **AgentCompass: A Unified Evaluation Infrastructure for Agent Capabilities** — [2607.13705](https://arxiv.org/abs/2607.13705) | [GitHub](https://github.com/open-compass/agentcompass)
  > 提出 AgentCompass，一个开源、轻量且可扩展的 LLM-based agent 统一评估基础设施。当前 agent 评估流程高度碎片化且紧耦合，导致可复现性差与工程冗余。AgentCompass 将评估流程解耦为 Benchmark、Harness 与 Environment 三个独立组件，支持灵活配置而无需重复实现复杂执行逻辑。同时具备容错异步运行时和全面的轨迹分析工具，可透明诊断 reward-hacking 等细微失败模式。原生支持 20 多个 benchmark，覆盖推理、规划、工具使用等五个能力维度。

- **From Noisy Traces to Root Causes: Structural Trajectory Analysis and Causal Extraction for Agent Optimization** `[API]` — [2607.07702](https://arxiv.org/abs/2607.07702) | [GitHub](https://github.com/moomight/STRACE)
  > 提出 STRACE 框架，通过结构化的轨迹分析与因果抽取构建高信噪比的优化上下文，解决长程 agent 基于反思的优化中轨迹冗余和无关步骤干扰的问题。在批次层面挖掘失败模式过滤冗余轨迹，在单条轨迹内基于文本依赖图进行因果定位，识别真正的根因模块。在 VeruSAGE-Bench 形式化验证任务上将成功率从 42.5% 提升至 58.5%。

- **PalmClaw: A Native On-Device Agent Framework for Mobile Phones** `[API]` — [2607.13027](https://arxiv.org/abs/2607.13027) | [GitHub](https://github.com/ModalityDance/PalmClaw)
  > 提出 PalmClaw，一个开源的原生移动端 agent 框架，直接在手机上管理会话、记忆、技能、工具与 agent 循环。通过将设备能力封装为具有明确参数、结构化结果和清晰执行边界的设备工具，使 agent 能够直接调用移动设备能力，避免传统 GUI 操作序列长、依赖界面、边界模糊的问题。实验显示任务成功率相对提升 11.5%，完成时间减少 94.9%。

## 2026年7月17日

- **SearchOS-V1: Towards Robust Open-Domain Information-Seeking Agent Collaboration** `[API]` — [2607.15257](https://arxiv.org/abs/2607.15257) | [GitHub](https://github.com/antins-labs/SearchOS)
  > 提出SearchOS多智能体开放域信息检索框架，将隐式搜索进度外化为可共享的状态（前沿任务、证据图、覆盖图、失败记忆），通过搜索导向上下文管理与流水线并行调度提升利用率。在WideSearch和GISA基准上超越单/多智能体基线。

- **BadWAM: When World-Action Models Dream Right but Act Wrong** `[VLM]` — [2607.15207](https://arxiv.org/abs/2607.15207) | [GitHub](https://github.com/LiQiiiii/BadWAM)
  > 针对世界-动作模型（WAM）提出World-Action Drift Attack统一框架，利用微小视觉扰动破坏模型想象与执行的alignment，包含动作攻击和想象保持攻击。在闭环执行下将任务成功率从96.5%降至43.1%，揭示WAM的安全隐患。

- **LongStraw: Long-Context RL Beyond 2M Tokens under a Fixed GPU Budget** `[RL]` `[长文本]` — [2607.14952](https://arxiv.org/abs/2607.14952) | [GitHub](https://github.com/MindLab-Research/longstraw)
  > 提出面向固定GPU预算的百万token长上下文RL后训练执行栈，基于GRPO实现无autograd的共享提示评估、状态保留与短响应分支重放。在8张H20上完成210万位置的Qwen分组打分，32张H20上验证GLM-5.2的210万token端到端路径。

- **UniVR: Thinking in Visual Space for Unified Visual Reasoning** `[RL]` `[VLM]` — [2607.12800](https://arxiv.org/abs/2607.12800) | [GitHub](https://github.com/bytedance/UniVR)
  > 提出首个在纯视觉演示中同时学习复杂推理、细粒度物理动态与长期规划的UniVR框架，核心VR-GRPO通过全局与步骤级奖励保证逻辑一致性与物理一致性。在VR-X基准上提升达25%，并增强多模态理解能力。

- **MeanFlowNFT: Bringing Forward-Process RL to Average-Velocity Generators** `[RL]` `[扩散模型]` — [2607.15273](https://arxiv.org/abs/2607.15273) | [GitHub](https://github.com/Harahan/MeanFlowNFT)
  > 将DiffusionNFT前向过程RL扩展到MeanFlow生成器，通过诱导瞬时速度预测器使奖励优化适用于平均速度采样，保持少步采样优势。在SD3.5-M上8项指标中6项超越SOTA少步RL生成器，Wan 2.1上4步VBench达84.33。

- **Partition, Prompt, Aggregate: Statistical Self-Consistency in Language Models** `[无需训练]` — [2607.15277](https://arxiv.org/abs/2607.15277) | [GitHub](https://github.com/patrikwolf/statistical_self_consistency)
  > 研究大语言模型估计是否满足概率自一致性，通过二叉树递归划分群体并聚合条件估计，系统评估不同粒度划分下的一致性。实验发现前沿模型普遍存在自一致性违反，且细粒度子群体估计往往比直接总体估计更准确（宏观谬误），为无参考评估提供新准则。

- **SUFLECA: Scaling Up Feature Learning for CAD-to-image Alignment** — [2607.15058](https://arxiv.org/abs/2607.15058) | [GitHub](https://github.com/snt-arg/SUFLECA)
  > 提出弱监督零样本CAD-to-Image对齐框架SUFLECA，通过67.4万张图像上的NOCs监督学习几何感知特征，并设计几何一致匹配算法实现单张RGB图像的9D位姿估计。在ScanNet25k上首次超越全监督方法，类别/实例精度达33.4%/42.3%。

- **Chat2Scenic: An Iterative RAG-Based Framework for Scenario Generation in Autonomous Driving** `[API]` — [2607.14387](https://arxiv.org/abs/2607.14387) | [GitHub](https://github.com/TUM-AVS/Chat2scenic)
  > 提出首个迭代RAG框架Chat2Scenic，将法规描述生成自动驾驶场景DSL脚本，支持交互式场景细化并grounded法规知识与DSL语法。构建含123个法规场景的开放基准，编译成功率76.42%、框架准确率58.17%，显著优于现有方法。

## 2026年7月20日

- **RAGU: A Multi-Step GraphRAG Engine with a Compact Domain-Adapted LLM** — [2607.11683](https://arxiv.org/abs/2607.11683) | [GitHub](https://github.com/RaguTeam/RAGU)
  > RAGU 是开源模块化的 GraphRAG 引擎，将知识图谱抽取与整合解耦，通过两阶段类型化抽取、DBSCAN 去重、LLM 摘要和 Leiden 社区检测提升质量。团队训练了专注语言技能的 7B 模型 Meno-Lite-0.1，在知识图谱构建上超过 Qwen2.5-32B。在 GraphRAG-Bench（医疗）上证据召回率达 0.84，综合任务超过 HippoRAG2，可在单 GPU 运行。

- **Cura 1T: Specialized Model for Agentic Healthcare** — [2607.15314](https://arxiv.org/abs/2607.15314) | [GitHub](https://github.com/actava-ai/Cura)
  > Cura 1T 是面向医疗场景的专业化大语言模型，通过人类门控自进化循环训练，每轮由训练 agent 规划目标能力、训练模型、评估轨迹并根据失败调整数据配比。模型覆盖患者咨询、图文临床推理、交互式诊断和电子健康记录工具使用等任务。在医疗评测套件中达到或接近前沿基线最优水平，同时在域外推理和 agent 基准上保持竞争力。

- **Understanding Reasoning from Pretraining to Post-Training** `[RL]` — [2607.16097](https://arxiv.org/abs/2607.16097) | [GitHub](https://github.com/pavelslab-nyu/pre2post-chess)
  > 该研究以国际象棋为可控测试平台，系统研究从预训练到 RL 后训练全链路对推理的影响。团队预训练 5M 到 1B 参数语言模型，再进行 SFT 和可验证奖励的 RL。发现给定 RL 算力下的后 RL 性能可由预训练损失预测，奖励曲线斜率随预训练 token 数线性提升。RL 在简单题放大 SFT 偏好的正确走法，在难题则能激发出 SFT 下几乎不存在的正确走法；该规律在数学 1B 模型上同样成立。

- **S1-Omni: A Unified Multimodal Reasoning Model for Scientific Understanding, Prediction, and Generation** `[VLM]` — [2607.15686](https://arxiv.org/abs/2607.15686) | [GitHub](https://github.com/ScienceOne-AI/S1-Omni)
  > S1-Omni 是面向科学理解、预测与生成的统一多模态推理模型，将 CIF、SMILES、蛋白质序列、光谱和科学图像等映射到统一表示空间，并在数据构建与训练中融入科学定律和专家知识。模型基于 S1-Omni-Corpus 训练，覆盖 200 个科学任务、数百万推理样本，在 60 余项科学基准上评测，多数超过 GPT-5.5 和 Gemini-3.1-Pro，部分任务匹敌或超越领域专用模型。

## 2026年7月21日

- **SWE-Pruner Pro: The Coder LLM Already Knows What to Prune** `[无需训练]` — [2607.18213](https://arxiv.org/abs/2607.18213) | [GitHub](https://github.com/Ayanami1314/swe-pruner-pro)
  > 提出SWE-Pruner Pro，让编码智能体直接利用自身内部表征判断工具输出中每行代码的相关性，从而在原代理内部完成上下文剪枝，无需外挂独立分类器。通过小型预测头与长度感知嵌入，在四个多轮基准上节省最多39%的prompt与completion token，并在MiMo-V2-Flash上提升SWE-Bench Verified解决率3.8%和长上下文Oolong准确率2.2个百分点。

- **Distilled Reinforcement Learning for LLM Post-training** `[RL]` — [2607.17247](https://arxiv.org/abs/2607.17247) | [GitHub](https://github.com/597358816/Distilled-RL)
  > 提出Distilled RL，将教师监督融入RL目标函数以提供细粒度指导，避免传统on-policy distillation无条件模仿导致的知识迁移困境。通过反向重要性采样裁剪、负样本重置与序列级几何归一化，实现跨模型族知识迁移。实验表明在within-family与cross-family设置下，pass@1和pass@k均显著优于标准RL与OPD。

## 2026年7月22日

- **DataFlow-Harness: A Grounded Code-Agent Platform for Constructing Editable LLM Data Pipelines** `[API]` — [2607.16617](https://arxiv.org/abs/2607.16617) | [GitHub](https://github.com/OpenDCAI/DataFlow-WebUI)
  > 提出DataFlow-Harness平台，弥合NL2Pipeline鸿沟。通过DataFlow-Skills过程引导、MCP协议暴露实时算子与状态，以及DataFlow-WebUI可视化编辑器，让LLM Agent以类型化增量修改生成可持久、可编辑的平台原生DAG。在12项数据工程任务上实现93.3%通过率，相较Vanilla Claude Code降低72.5%成本和49.9%延迟。

- **Stale but Stable: Staleness-Adaptive Trust Regions for Stabilizing Asynchronous Reinforcement Learning** `[RL]` — [2607.18722](https://arxiv.org/abs/2607.18722) | [GitHub](https://github.com/jyyang26/SAT)
  > 针对异步强化学习中的陈旧性问题，提出Staleness-Adaptive Trust Region（SAT）。利用分离采样log-ratio作为陈旧度代理，识别批次内高不匹配尾部并收缩PPO区间端点，在保留普通token基线的同时约束高陈旧度更新。在Qwen3-30B-A3B-Base上，SAT-GSPO w/ R3在lag 1和lag 8分别取得AIME24 avg@8 35.83与34.79。

- **AgentDebugX: An Open-Source Toolkit for Failure Observability, Attribution, and Recovery in LLM Agents** `[API]` — [2607.18754](https://arxiv.org/abs/2607.18754) | [GitHub](https://github.com/AgentDebugX/AgentDebugX)
  > 开源LLM Agent调试框架AgentDebugX，将调试组织为检测、归因、恢复与重运行的闭环。核心模块DeepDebug通过全局轨迹理解、结构引导调查与交叉审问进行多轮根因诊断。在Who and When基准上，于qwen3.5-9b取得28.8%的严格归因准确率；在GAIA上通过单次重运行修复13个失败任务，将整体准确率从55.8%提升至63.6%。

- **ISO: An RLVR-Native Optimization Stack** `[RL]` — [2607.19331](https://arxiv.org/abs/2607.19331) | [GitHub](https://github.com/zhuhanqing/ISO)
  > 从权重奇异结构研究RLVR优化层，提出谱继承现象：RLVR可复用基础模型权重谱，并通过改变输入/输出奇异框架获得新行为。据此提出Isospectral Optimization框架，含无需后合并数据的ISO-Merger与固定谱的ISO-Optimizer。在Qwen3-8B-Base上，ISO-AdamW仅用100步即达AdamW 270步的准确率，并进一步提升至0.509。

## 2026年7月23日

- **Beyond Relevance-Centric Retrieval: Rubric-Oriented Document Set Selection and Ranking** `[无需训练]` — [2607.19747](https://arxiv.org/abs/2607.19747) | [GitHub](https://github.com/Rubric4Setwise/Rubric4Setwise)
  > 针对LLM与AI Agent对文档集质量的需求，提出面向评分标准的文档集选择与排序框架。首先构建SetwiseEvalKit三层次九维度评估基准（约2.8万条评分标准），系统评估12个重排序器；进而提出无需训练的Rubric4Setwise方法，将评分标准转化为文档集选择信号，在短文本与长文本场景均取得最优下游生成性能，且只需更少文档与搜索轮次。

- **Beyond Euclidean Clipping: Overcoming Exploration Collapse in LLM RL via Riemannian Isometric Policy Optimization** `[RL]` — [2607.10169](https://arxiv.org/abs/2607.10169) | [GitHub](https://github.com/Aiolus-X/RIPO)
  > 揭示PPO-Clip在LLM强化学习中的根本缺陷：其隐式使用欧氏距离度量策略差异，与策略黎曼流形的内在几何不一致，导致低概率区域更新过保守、高概率区域过激进，最终引发探索崩溃。提出黎曼等距策略优化RIPO，保证在黎曼流形上的等距策略更新，平衡探索与利用，并取得更优的偏差-方差权衡。在7个竞赛级基准上显著超越现有LLM RL算法，AIME24上较GRPO提升最高达60%。

- **SLPO: Scaling Latent Reasoning via a Surrogate Policy** `[RL]` — [2607.19691](https://arxiv.org/abs/2607.19691) | [GitHub](https://github.com/ModalityDance/SLPO)
  > 为自回归隐式推理模型引入基于结果奖励的强化学习，提出Surrogate Latent Policy Optimization（SLPO）。通过构建隐式转移的经验替代策略密度实现轨迹级信用分配，并训练由正确性监督的停止头，使模型能在固定思考预算下自适应调整推理长度。在连续与软思考设置中，SLPO在并行采样下提升Pass@k，并为更难样本分配更长的隐式计算，获得更高确定性准确率。

## 2026年7月24日

- **AREX: Towards a Recursively Self-Improving Agent for Deep Research** `[RL]` `[MeM]` — [2607.21461](https://arxiv.org/abs/2607.21461) | [GitHub](https://github.com/VectorSpaceLab/arex-model)
  > 提出 AREX，一种递归自改进的深度研究智能体。它交替执行内部研究循环与外部自改进循环，前者收集证据构建临时答案，后者按约束审计并触发后续研究。为维持长程改进，AREX 学习上下文更新工具，将交互历史压缩为保留已验证证据与未解决约束的紧凑状态。通过 agentic mid-training 与长程 RL 训练出 4B 稠密和 122B-A10B MoE 模型，在多项推理与工具使用基准上显著超越同规模基线。

- **Show, Don't Tell: Evaluating Spatial Cognition in Generative Pixels Rather Than LLM Text** `[VLM]` — [2607.21072](https://arxiv.org/abs/2607.21072) | [GitHub](https://github.com/ZJU-OmniAI/ProVisE)
  > 提出 ProVisE，一个与基准无关的协议化视觉评估框架。它让图像生成模型在像素空间直接外化空间判断，解析为与原指标兼容的结构化预测，从而与文本输出 VLM 在统一语义下比较。框架配备 Agentic 协议构建器，可为新基准生成并验证任务专用协议。研究者还构建 SpatialGen-Bench，含 470 个样本、14 项空间子任务和四类能力层级。实验揭示像素空间表达与文本推理的互补优势。

- **NVIDIA-labs OO Agents: Native Python Object-Oriented Agents** `[API]` — [2607.20709](https://arxiv.org/abs/2607.20709) | [GitHub](https://github.com/NVIDIA-NeMo/labs-OO-Agents)
  > 提出 NVIDIA Object-Oriented Agents（NOOA），一个模型无关的 Python 智能体框架。它将智能体抽象为 Python 对象：方法为可执行动作、字段为状态、docstrings 为提示、类型注解为契约。省略号方法体由 LLM 驱动循环在运行时补全，普通方法保持确定性 Python 行为，使智能体代码可测试与重构。在 SWE-bench Verified、Terminal-Bench 2.0 与 ARC-AGI-3 等智能体与推理基准上验证有效。

## 2026年7月27日

- **Skill Self-Play: Pushing the Frontier of LLM Capability with Co-Evolving Skills** `[RL]` — [2607.22529](https://arxiv.org/abs/2607.22529) | [GitHub](https://github.com/Qwen-Applications/skill-self-play)
  > 提出 Skill Self-Play（Skill-SP）框架，通过共同进化的技能库平衡自进化方法中任务多样性与验证可靠性的矛盾。框架包含任务提出器、求解器和动态技能控制器，在强化学习循环中协同进化：提出器基于采样技能生成任务，求解器探索解，控制器根据执行反馈更新技能库。在工具使用和推理基准上验证，Skill-SP 能持续提升模型能力并修正初始错位模型。

- **Molt: A Scalable PyTorch-Native Training Framework for Agentic Reinforcement Learning** `[RL]` — [2607.21653](https://arxiv.org/abs/2607.21653) | [GitHub](https://github.com/NVIDIA-NeMo/labs-molt)
  > 提出面向 Agentic 强化学习的 PyTorch 原生训练框架 Molt，专为降低算法迭代中的研究者负担而设计。框架以 Agent 为核心程序，通过单一异步循环训练多模态和混合专家策略，并保证训练数据与生成 token 在 token、策略版本和模型语义上的一致性。实验表明，在匹配的完全异步协议下，Molt 与最先进的 Megatron 方案统计可比，同时代码更简洁、易于 AI 辅助修改。

- **Agentic Context Management: Solving Agent Memory and Cost by Treating Them as Lifecycle and Architecture Problems** `[MeM]` — [2607.21503](https://arxiv.org/abs/2607.21503) | [GitHub](https://github.com/maximem-ai/maximem_synap_sdk)
  > 提出 Agentic Context Management（ACM）框架，将生产级 Agent 的上下文管理视为生命周期问题而非单纯存储检索问题。论文将其分解为架构、摄取、范围、预测、压缩与整合五个原语，并给出参考实现 Maximem Synap。实验显示，该实现 LongMemEval 上达到 92%、LoCoMo 上达到 93.2%；同时论证了经验证的上下文压缩可在控制成本线性增长的同时保持信息保真度。

- **Multi-Head Latent Control: A Unified Interface for LLM Agent Decision Making** `[无需训练]` `[VLM]` — [2607.14277](https://arxiv.org/abs/2607.14277) | [GitHub](https://github.com/Amirhosein-gh98/Multi-Head-Latent-Control)
  > 提出 Multi-Head Latent Control 方法，在冻结的 LLM/VLM 上添加轻量级控制头，从隐藏状态轨迹推断部署时的控制信号。能力头判断当前模型能否解决问题或应转交更强模型，分辨率头决定澄清、工具使用、弃权或直接回答。在 AndroidWorld 等基准上可减少大模型调用高达 90.7%，同时保留大部分性能。

- **IDEAgent: Agentic Quality-Diversity Search for Research Idea Generation** `[API]` — [2607.22375](https://arxiv.org/abs/2607.22375) | [GitHub](https://github.com/declare-lab/IDEAgent)
  > 提出 IDEAgent 多智能体框架，将研究想法生成建模为质量-多样性（QD）搜索问题。通过谱系管理想法演化，联合质量反馈进行修复与精炼，并通过序列记忆和与历史祖先及被拒绝提案的显式比较来保证多样性。在 8 个计算机科学领域的 32 个主题上，IDEAgent 在 Yield 指标上比最佳基线提升 3.89 倍。

- **Spectral Prior for Reducing Exposure Bias in Diffusion Models** `[扩散模型]` — [2607.22091](https://arxiv.org/abs/2607.22091) | [GitHub](https://github.com/SonyResearch/SPA)
  > 提出 Spectral Alignment（SPA）方法，用于缓解扩散模型迭代采样中的曝光偏差问题。研究揭示训练与推理之间存在系统性的频率相关差异，可解释为频率相关的信噪比误差，且不同模型和时间步的误差方向各异。SPA 通过离线拟合参数化谱模型和基于 FFT 梯度计算的推理时引导来校准中间预测功率谱，计算开销仅 3-4%，并在多种像素空间、潜空间和流匹配模型上取得一致提升。

- **VisCo: Leveraging Large Language Models as Intrinsic Encoders for Visual Token Compression** `[VLM]` — [2607.12756](https://arxiv.org/abs/2607.12756) | [GitHub](https://github.com/Zyvpeng/VisCo)
  > 提出 VisCo 训练高效的视觉 token 自压缩框架，将预训练 VLM 本身作为内在编码器复用，避免引入外部压缩模块带来的高昂重训练成本。通过参数共享的自编码器和记忆 token 压缩视觉信息，并在编码与解码间传递层次化信息。实验表明 VisCo 在各种压缩比下均优于先前方法，在极端单 token 设置下仍保持稳定。

## 2026年7月28日

- **JarvisHub: An Open Harness for Canvas-Native Multimodal Creative Agents** `[API]` `[VLM]` — [2607.23588](https://arxiv.org/abs/2607.23588) | [GitHub](https://github.com/LYL1015/JarvisHub)
  > 提出面向画布原生多模态创意智能体的开放评测与开发框架JarvisHub，支持交互式视觉创作任务中的工具调用、状态追踪与多轮规划。通过统一的Canvas接口与Agent协议，降低复杂创意工作流的构建门槛，并提供可复现的基准、数据集与参考实现。

- **dRAE: Representation Autoencoder with Hyper-Spherical Codes** `[VLM]` — [2607.22148](https://arxiv.org/abs/2607.22148) | [GitHub](https://github.com/martian422/dRAE)
  > 针对视觉表征与语言模型之间的离散化鸿沟，提出超球面量化HSQ与离散表征自编码器dRAE。通过角度路由解耦语义内容与特征幅度，解决传统欧氏码本崩溃问题，在13.1万码本规模下实现100%利用率，并在理解与生成任务上取得一致提升。

- **ClinFusion: A Vision-Centric Multimodal LLM System for Holistic Medical Understanding** `[VLM]` — [2607.24743](https://arxiv.org/abs/2607.24743) | [GitHub](https://github.com/alibaba-damo-academy/ClinFusion)
  > 提出以视觉为中心的医疗多模态大语言模型ClinFusion，采用级联空间感知局部融合编码器统一2D与3D医学影像理解。构建MedIF-Bench与RoI grounded评估体系，在24项医疗基准中的20项超越开源医学MLLM，并在16项中的13项超过GPT-5.2等专有模型。

- **Leveraging External Knowledge for Historical Document Restoration via Retrieval-Augmented Large Language Models** — [2607.21936](https://arxiv.org/abs/2607.21936) | [GitHub](https://github.com/EvelynKimm/ARI)
  > 提出ARI框架，利用检索增强大语言模型修复历史文献。通过外部知识检索与生成式修复相结合，解决古文献中的残缺、模糊与字迹退化问题，在多个历史文档数据集上验证了修复质量与可读性的显著提升，为数字化人文研究提供可复现的技术方案。

- **A Vocabulary for Multi-Agent Automated Research Systems** — [2607.22682](https://arxiv.org/abs/2607.22682) | [GitHub](https://github.com/BardiyaAk/multi-agent-research-vocabulary)
  > 为自动科研多智能体系统提出一套结构化词汇表，统一描述智能体身份、可执行操作、通信方式、信息可见性与评估机制。通过将设计选择转化为可比较、可测试的维度，帮助研究者更清晰地分析现有系统并指导未来架构设计。

- **Evidence Attribution in Visual Document Understanding without Coordinates or Region Labels** `[RL]` `[VLM]` — [2607.24651](https://arxiv.org/abs/2607.24651) | [GitHub](https://github.com/Ryenhails/quote-and-retrieve)
  > 提出无需坐标或区域标签的视觉文档证据归因方法，让模型直接引用原文作为证据并由检索器定位页面区域。在双语CiteVQA上证据召回率从8%提升至26%-47%，并设计基于GRPO的训练方案，将8B模型的严格归因准确率从22.4提升至33.8。

## 2026年7月29日

- **A New Role for Relevance: Guiding Corpus Interaction in Agentic Search** `[API]` — [2607.24223](https://arxiv.org/abs/2607.24223) | [GitHub](https://github.com/LeqsNaN/RARG)
  > 提出RARG智能体，将相关性估计转化为语料库交互的执行先验。通过粗到细的相关性引导，为ripgrep遍历排序文档、初始化查询相关段落入口、重排匹配片段，使大模型更早看到全局相关线索。在浏览式问答和推理密集型检索任务上，相比纯检索和直接交互基线提升了准确率-效率前沿。

- **ReDesign: Recovering Editable Design Structures from Images via Agentic Decomposition** `[API]` — [2607.25565](https://arxiv.org/abs/2607.25565) | [GitHub](https://github.com/jintae-00/ReDesign)
  > 提出ReDesign智能体框架，从栅格图像恢复可编辑的设计文件结构。通过跨模态选择和组合专业工具，并逐步引入局部接受、剪枝或重试的优雅验证机制，防止错误累积。在Figma Edit Replay Benchmark和常规重建指标上，ReDesign在布局、颜色和文本编辑中取得最高可编辑性，同时保持较强的视觉保真度。

- **CodeNib: A Multi-View Data System for Serving Repository Context to Coding Agents** — [2607.25431](https://arxiv.org/abs/2607.25431) | [GitHub](https://github.com/sysevol-ai/CodeNib)
  > 提出CodeNib多视图数据系统，为编码智能体提供可复用的仓库上下文服务。针对每次提交构建词法、稠密和结构视图，将输出映射到仓库相对源码范围，并在编辑间维护选定视图。实验表明，图和向量更新中位数分别快8.7倍和25.4倍，上下文策略可在保留定位能力的同时将轨迹token减少50%-87%。

- **Mage-VL: An Efficient Codec-Native Streaming Multimodal Foundation Model** `[VLM]` — [2607.24904](https://arxiv.org/abs/2607.24904) | [GitHub](https://github.com/microsoft/Mage)
  > 提出Mage-VL编解码器原生流式多模态基础模型。定制分词器Mage-VT利用运动矢量和残差能量，对稀疏锚帧与预测帧中的动态高熵区域选择性编码，视觉token消耗降低75%以上。双系统架构支持主动流式感知，Mage-VL-4B在静态任务上匹敌Qwen3-VL-4B，视频理解和空间推理显著提升，推理速度最高提升3.5倍。

- **Novel Claim or Déjà Vu? Rethinking "Contamination-Free'' Dynamic Evaluation for Multimodal Automated Fact-Checking** — [2607.23514](https://arxiv.org/abs/2607.23514) | [GitHub](https://github.com/TrustworthyComp/Rethink-MAFC-Eval)
  > 重新审视多模态自动事实核查（MAFC）中动态评估的污染风险。通过构建ClaimReview2025Q4动态基准并对比AVeriTeC静态基准，发现17.09%-29.30%的截断后声明仍可能被污染，污染可使Macro-F1虚高最多11.34分并扭曲系统排名。研究在严格控制污染的设置下重新评估SOTA大模型，并给出可信MAFC评估的实践指南。

- **Towards Robust Reinforcement Learning for Small-Scale Language Model Agents** `[RL]` — [2607.25091](https://arxiv.org/abs/2607.25091) | [GitHub](https://github.com/rezwanh001/SLM-RL-Agents)
  > 系统研究70M-500M参数小型语言模型在RL对齐中的不稳定机制，识别出LoRA参数静默冻结、bfloat16重要性比率溢出、奖励模型误差导致策略崩溃三种失效模式。提出合并-重初始化适配器、PPO更新用float32精度以及奖励白化、重要性比率保护和权重回滚的三层安全机制，实验在所有配置中稳定收敛并超越SFT基线。

- **Mapping CVEs to MITRE ATT&CK Techniques: A Curated Gold-Set Classifier and the Limits of LLM-Assisted Label Expansion** — [2607.25572](https://arxiv.org/abs/2607.25572) | [GitHub](https://github.com/vulnerability-lookup/cve-attack-mapping-paper)
  > 提出将常见漏洞与暴露（CVE）映射到MITRE ATT&CK技术的可复现流程。基于1,207条专家标注的CVE构建多标签分类器，recall@5较零样本嵌入相似度基线提升约一倍。研究发现LLM辅助标注与专家标注一致性仅约0.39，扩大标注无法可靠提升性能，反而降低罕见技术覆盖率；而额外专家标注数据能持续提升模型表现，说明瓶颈在于标签质量而非数据规模。

- **GLI-AL: A Multi-Modal Glioma MRI Label Resource with Unified Anatomy-Lesion Labels** — [2607.22135](https://arxiv.org/abs/2607.22135) | [GitHub](https://github.com/xyx200/brats-gli-anatomy-lesion-code)
  > 提出BraTS-GLI Anatomy-Lesion标签资源，在BraTS 2023-GLI训练队列上为1,251例成人胶质瘤MRI构建统一的八类解剖-病变标签，包括白质高信号等既往未标注的共存异常。资源包含394例纯净子集和857例扩展子集，以及修复标签和质量控制元数据。验证实验表明，WMH感知监督可在保持域内和外部WMH数据集健康组织分割性能的同时，提高对共存病变的敏感性。

## 2026年7月30日

- **CAST: Game Solvers as Turn-Level Teachers for LLM Agents** `[RL]` — [2607.25308](https://arxiv.org/abs/2607.25308) | [GitHub](https://github.com/Wloner0809/CAST)
  > 提出CAST方法，利用游戏求解器的状态值变化生成回合级优势信号，注入RLVR训练过程，为稀疏终局奖励提供密集的过程监督。在Sokoban、Minesweeper、Rush Hour等任务上超越所有训练基线，并在ALFWorld和WebShop取得最佳零样本性能。

- **SkillRise: Agentic Reinforcement Learning for Cross-Task Skill Evolution** `[RL]` — [2607.26784](https://arxiv.org/abs/2607.26784) | [GitHub](https://github.com/Within-yao/SkillRise)
  > 提出SkillRise统一强化学习框架，通过将相关任务组织成渐进难度序列，使单一策略在任务求解与技能文档整理之间交替，实现跨任务技能抽取、精炼与复用。在ALFWorld、WebShop和ScienceWorld上Pass@1性能较最强基线提升2.3至8.5个百分点，并降低多阶段技能学习管道的运行开销。

- **Grading the Narrators: An Isnad-Rijal Framework for Claim-Level Provenance in Multi-Agent Knowledge Systems** — [2607.24117](https://arxiv.org/abs/2607.24117) | [GitHub](https://github.com/alizahidraja/isnad)
  > 借鉴伊斯兰圣训学的传承链与传述人评级思想，提出多智能体知识系统的逐条声明溯源框架，将链式可信度评级与内容批评解耦，并设计最弱链隔离与独立链互证机制。在2万条真实物理教材声明上验证，能有效识别低可信传述路径并支持跨链验证。

## 2026年7月31日

- **Metis: Memory Foundation Model** `[MeM]` — [2607.26760](https://arxiv.org/abs/2607.26760) | [GitHub](https://github.com/MemTensor/Metis)
  > 提出记忆基础模型（Memory Foundation Model），将记忆能力原生内化到基础模型中，通过持久动态的记忆状态和自主存取程序实现端到端优化。相比外挂记忆模块，原生记忆在架构、优化和泛化上更具优势，为构建具备长期记忆的智能体开辟了新方向。

- **AskChem: Claim-Centered Infrastructure for Chemistry Literature Synthesis** `[API]` — [2607.28618](https://arxiv.org/abs/2607.28618) | [GitHub](https://github.com/bingyan4science/askchem)
  > 提出面向化学文献合成的声明中心检索基础设施AskChem，将检索单元从论文转为带出处声明，支持跨文献答案组装。系统包含层级化分类法和合成接口，已构建超240万条声明的数据集，帮助科学家和AI agent高效获取并验证化学发现。

- **Frontis-MA1: Training an AI4AI Model towards Recursive Self-Improvement in Machine Learning Engineering** `[RL]` `[微调]` — [2607.28568](https://arxiv.org/abs/2607.28568) | [GitHub](https://github.com/FrontisAI/OpenRSI)
  > 构建面向机器学习工程的递归自改进全栈系统OpenMLE，包含可执行任务环境、操作符学习和长程搜索三层。通过后训练35B模型作为元进化智能体，结合SFT与RL学习Draft/Improve/Debug/Crossover四种程序进化操作，实现AI4AI的初步闭环。

- **Memory Decoder at Scale: A Pretrained, Parametric Long-Term Memory** `[MeM]` — [2607.27919](https://arxiv.org/abs/2607.27919) | [GitHub](https://github.com/LUMIA-Group/MemoryDecoder-at-Scale)
  > 将Memory Decoder参数化长期记忆模块扩展到6.9B参数并在300B token上预训练，提出分布式Faiss索引与kNN分布稀疏加载方案解决大规模索引瓶颈。实验表明，把更多参数分配给记忆可获得优于单纯扩大基座模型的性价比。

- **Beyond Borrowed Histories: Person-Aligned User Simulation for Interactive Role-Playing Evaluation** — [2607.27816](https://arxiv.org/abs/2607.27816) | [GitHub](https://github.com/Zhuyh1139/PALATE)
  > 提出面向角色扮演智能体（RPA）的以用户为中心交互式评估框架PALATE，通过构建真实多轮对话中的个性化用户模拟器，克服固定对话历史和固定评分表的局限。在主流RPA系统上的实验显示，该方法能更准确反映不同用户在实际使用中的体验差异与能力边界。

- **SpatialCLI: Learning to Reason With Spatial Tools, Then Without Them** `[VLM]` `[微调]` — [2607.27703](https://arxiv.org/abs/2607.27703) | [GitHub](https://github.com/IANNXANG/SpatialCLI)
  > 提出SpatialCLI框架，通过调用专业视觉模型作为空间工具增强VLM感知，再用Cold-Start SFT逐步内化专家能力，实现先用工具再不用工具的渐进式学习。在具身视觉推理任务中弥补了通用VLM与专业视觉模型之间的能力鸿沟。

- **See2Think: Do Multimodal Models Really Use Intermediate Visual States?** `[VLM]` — [2607.26769](https://arxiv.org/abs/2607.26769) | [GitHub](https://github.com/CSU-JPG/See2Think)
  > 提出See2Think统一评估框架，包含涵盖12类任务、1200道视觉依赖问题的See2ThinkBench，以及记录文本思考、视觉动作和渲染状态的VAoT协议。通过细粒度诊断揭示多模态模型在生成、渲染和使用中间视觉状态时的真实依赖程度。

- **MemHarness: Memory Is Reconstructed, Not Replayed** `[MeM]` — [2607.28272](https://arxiv.org/abs/2607.28272) | [GitHub](https://github.com/KnowledgeXLab/MemHarness)
  > 提出MemHarness框架，让LLM智能体在检索到过去经验后不是机械回放原始记录，而是根据当前情境主动重建和适配记忆内容。通过弥合抽象经验与具体状态之间的鸿沟、减少负迁移，在多个决策与规划任务中显著提升了记忆增强智能体的表现。

- **Echoverse: Deep, Evolving Environments for Training Computer-Use Agents at Scale** — [2607.28074](https://arxiv.org/abs/2607.28074) | [GitHub](https://github.com/microsoft/Echoverse)
  > 提出Echoverse环境工厂，通过将规格编译为可状态化、可评分的合成应用，为计算机使用智能体提供具备行为深度、针对失败交互并随模型共同进化的训练环境。实验表明其在任务多样性和智能体训练效果上优于现有合成环境。

- **Multi-Head Attention Residuals** — [2607.27230](https://arxiv.org/abs/2607.27230) | [GitHub](https://github.com/wdlctc/multi-head-attention-residuals)
  > 提出Multi-Head Attention Residuals（MHAR），将Transformer单层共享的深度历史路由查询拆分为多个子空间头，每个头独立对历史层做softmax选择。该操作零额外参数、计算开销可忽略，并在宽模型上缓解了子空间对历史层偏好不一致带来的信息传播损失。

- **Revisiting Lossy Verification in Speculative Decoding: Mechanisms, Trade-offs, and Failure Modes** — [2607.26627](https://arxiv.org/abs/2607.26627) | [GitHub](https://github.com/ZhouYuxuanYX/Fast-HSD)
  > 系统分析投机解码中损失性验证机制导致的分布偏移，将现有方法归为截断验证和协作验证两类，并揭示其在生成质量上的不稳定与退化模式。理论刻画与实验验证了损失性加速的隐式分布重写效应，为设计更安全的加速策略提供依据。

- **Harness-G: A Graph-Structured Harness for Search Agents** `[RL]` — [2607.27652](https://arxiv.org/abs/2607.27652) | [GitHub](https://github.com/7HHHHH/Harness-G)
  > 提出Harness-G图结构约束，用于解决RL搜索智能体中的检索等价坍缩问题。通过将检索建模为图结构Harness而非自由文本查询，增强检索决策的有效对比，在Search-R1训练中获得更稳定的检索策略和更高的最终答案准确率。

- **Explorative Modeling: Unlocking a Third Pretraining Axis and End-to-End Generation** — [2607.27372](https://arxiv.org/abs/2607.27372) | [GitHub](https://github.com/alexiglad/XM)
  > 提出Explorative Modeling新范式，将生成建模的训练循环分解为探索K个候选生成-数据匹配并训练最优匹配，使模型直接承诺模式而非模糊混合。实验表明该方法实现了真正的端到端生成，在图像和语言建模任务上展现出更好的模式覆盖与样本质量。

- **AI Tour Meeting: Group Travel Planning by LLM Agents** `[API]` — [2607.18806](https://arxiv.org/abs/2607.18806) | [GitHub](https://github.com/ntt-dkiku/ai-tour-meeting)
  > 提出AI Tour Meeting多智能体旅行规划框架，为不同角色的大语言模型智能体提供自然语言协商机制，支持可配置的persona、讨论流程和监控接口。实验展示了该系统作为分析多智能体讨论行为的仿真工具的可用性。

- **ReToken: One Token to Improve Vision-Language Models for Visual Retrieval** `[VLM]` — [2607.28627](https://arxiv.org/abs/2607.28627) | [GitHub](https://github.com/avaxiao/ReToken)
  > 提出ReToken可学习嵌入，作为显式检索目标从预填充的视觉KV缓存中稀疏选取与查询相关的视觉token。仅在小规模图像问答数据上训练即可在Visual Haystacks和LVBench长视频任务上显著提升Qwen3VL与InternVL的性能，并可在单卡H100上完成训练与推理。

- **Is Deep Research Reliable? Misleading Knowledge Induces False Conclusions** `[API]` — [2607.20891](https://arxiv.org/abs/2607.20891) | [GitHub](https://github.com/whfeLingYu/MisKnow-Agent)
  > 提出MisKnow-Agent可控评估框架，构建支持人工审计错误结论的误导性文档，并测量Deep Research智能体在迭代检索与报告生成中采纳错误结论的比例。对DeerFlow、WebThinker和Gemini Deep Research的实验揭示了当前长程研究智能体在抵抗误导性知识方面的脆弱性。

- **Fairness Pruning: Locating Demographic Bias in GLU-MLP Layers via Differential Activations** — [2607.28319](https://arxiv.org/abs/2607.28319) | [GitHub](https://github.com/peremartra/optipfair)
  > 提出Fairness Pruning方法，通过最小对比提示对和推理时激活捕获，定位GLU架构中对人口属性差异响应的神经元，并在down_proj输入处评估信号。在Llama-3.2和Salamandra-2B上的实验表明，清零这些神经元可改变模型处理人口属性的方式，为轻量化偏见干预提供了因果定位基础。

## 2026年8月3日

- **From RLVR to RLSVR: Task Transformation Induces Self-Verifiable Rewards for Open-Ended LLM Self-Improvement** `[RL]` — [2607.23802](https://arxiv.org/abs/2607.23802) | [GitHub](https://github.com/wangqinsi1/RLSVR)
  > 提出RLSVR方法，通过任务转换将开放域任务转化为具有内部规则与交互结果的可验证代理环境，从而把可验证奖励强化学习扩展到文本摘要、创意写作等开放任务。实例化SpyRL多智能体自博弈环境，利用预定间谍身份产生的投票结果提供完全可验证奖励。实验表明，SpyRL在非可验证任务上优于现有自改进方法，在数学推理等可验证任务上亦有稳定提升，并开源模型与代码。

- **N_0-VTLA: Scaling Vision-Tactile-Language-Action Model with Latent Tactile Tokens** `[VLM]` `[RL]` — [2607.23782](https://arxiv.org/abs/2607.23782) | [GitHub](https://github.com/neoteai/N0-VTLA)
  > 提出N_0-VTLA视觉-触觉-语言-动作基础模型，通过潜触觉令牌实现细粒度触觉感知与触觉反馈控制，支持接触丰富操作。训练流程包括视觉-触觉预训练、分阶段触觉通路集成和ALTER优势条件离线强化学习，从大规模机器人数据集中学习接触先验并蒸馏到下游精细运动调整。在真实机器人和仿真任务上均大幅超越强基线，为通用触觉驱动操作策略奠定基础。

- **Scaling Properties of Text Conditioning in Visual Generation** `[扩散模型]` — [2607.29679](https://arxiv.org/abs/2607.29679) | [GitHub](https://github.com/heheyas/context-scaling)
  > 研究视觉生成中文本条件的缩放规律，发现扩散损失随提示中结构化语言数量近似线性下降。提出白盒GPG和黑盒ED两种互补指标量化结构化语言，并据此构建语义与几何标注的结构化提示，以及通过SFT、冷启动和验证器门控的on-policy蒸馏训练prompter。结果系统在组合、推理和世界知识基准上超越所有开源权重模型，多数评估达到或超过最强闭源模型。

- **ODEWorld: A Continuous Predictive Architecture via Physical-Time Flow** `[扩散模型]` — [2607.27924](https://arxiv.org/abs/2607.27924) | [GitHub](https://github.com/Dstate/ODEWorld)
  > 提出Physical-Time Flow方法，学习物理时间下连续潜速度场，将未来预测转化为压缩潜空间中的ODE求解器时间积分。构建ODEWorld连续时间潜世界模型，提取时变特征并在动态表示空间与潜速度场上施加ODE性质，缓解表示坍塌，支持任意时间分辨率与反向预测。实验表明ODEWorld在视频生成和机器人控制中同时实现规划友好的动态抽象与视觉真实感。

- **EMBL AI Librarian: Life-Sciences Knowledge Layer for AI Agents** `[API]` — [2607.28229](https://arxiv.org/abs/2607.28229) | [GitHub](https://github.com/petroni-lab/librarian)
  > 提出EMBL AI Librarian知识层，将Europe PMC文献检索升级为面向AI智能体的自然语言问答接口。单一LLM规划互补子查询、检索论文并定位相关证据。在文献综合、声明验证和生物学任务上评估，Librarian在ScholarQABench上将Citation F1提升超过16分，并显著提升基于GPT-5.4的LitQA2表现。

- **Would You Walk to the Car Wash? Revealing the Salience Bias of Large Language Models in Commonsense Reasoning** `[无需训练]` — [2607.28478](https://arxiv.org/abs/2607.28478) | [GitHub](https://github.com/Wuzheng02/SaliTrap)
  > 揭示大语言模型在常识推理中的显著性偏见：模型易被无用显式干扰信息误导，忽视隐式物理或常识前提。构建SaliTrap基准覆盖四个陷阱维度，评估12个前沿LLM发现均显著受损。通过剥离任务框架重新激发模型，证明失败主要源于知识抑制而非缺失，上下文无关探针可恢复逾90%谄从性失败。进一步表明轻量级推理时提示即可大幅缩小差距，无需重新训练。

## 2026年8月4日

- **LongHorizon-Harness: Advancing Long-Horizon Agents for Real-World Tasks** `[API]` — [2608.01964](https://arxiv.org/abs/2608.01964) | [GitHub](https://github.com/AMAP-ML/LongHorizon-Harness)
  > 提出 LongHorizon-Harness，将长程任务执行建模为显式任务状态管理问题。其 Manage-Execute-Audit 循环让 manager 维护状态、executor 在新鲜上下文中执行子任务、auditor 独立验证环境状态，避免错误自我评估传播。AgentAdapter 支持多种模型与 harness 后端即插即用。在 WeaveBench、Terminal-Bench 2.1 和 OSWorld 2.0 上均显著提升 Qwen3.7-Plus 与 Claude Opus 4.7 的表现。

- **Progressive Agent Skill Generation via Reinforcement Learning** `[RL]` — [2608.01678](https://arxiv.org/abs/2608.01678) | [GitHub](https://github.com/ejhshen/skill-alpha)
  > 提出 Skill-α，基于强化学习渐进生成高质量 agent 技能。将技能构建视为序列编辑过程，每次编辑可单独评估，并引入 rollback reward 衡量编辑价值。在 GPT-4o worker 上的实验显示，Skill-α 在 CL-Bench 和 tau2-bench 上分别超越最强基线 3.3 与 6.7 个百分点，验证了 rollback reward 与渐进生成的有效性。

- **UEmbed: Unified Sparse and Dense Multimodal Embeddings** `[VLM]` — [2608.02583](https://arxiv.org/abs/2608.02583) | [GitHub](https://github.com/Alibaba-NLP/UEmbed)
  > 提出 UEmbed，一种 decoder-only 多模态嵌入模型，可在单次前向传播中同时产出稀疏词法与稠密表示。通过追加可学习特殊 token 并将词表划分为不相交子集，各 token 的因果隐状态预测对应子集稀疏权重。公开数据上训练的 2B/4B/9B 模型中，UEmbed-9B 在 MMEB-v2 分别达到 71.8 与 71.0，在 BEIR 上亦具竞争力。

- **Deferred Exposure of Future Trajectories for Verifiable Reasoning in Autonomous Driving VLMs** `[VLM]` — [2608.01755](https://arxiv.org/abs/2608.01755) | [GitHub](https://github.com/hzx122/DEFT-RLVR)
  > 提出 DEFT-RLVR，解决自动驾驶 VLM 思维链监督中的轨迹锚定偏差。现有方法暴露真实未来轨迹，使教师模型为已揭示结果辩解而非从场景证据推理。DEFT-RLVR 将未来轨迹转为决策后验证目标，并引入 AD-MCQ 把规划变为轨迹候选选择，使轨迹级决策可验证。实验在提升 AD 推理的同时保持了通用视觉能力。

- **GradCuit: Credit-Assigned Gradient Flow Enables Robust and Interpretable Test-Time Latent Reasoning** `[无需训练]` — [2608.02585](https://arxiv.org/abs/2608.02585) | [GitHub](https://github.com/Yuzhaoxin946/GradCuit)
  > 提出 GradCuit，一种基于梯度的测试时隐式推理方法。在 Transformer 中间层插入可优化隐状态，因果自注意力使续写 token 的对数概率可微地依赖这些隐状态，从而将整条续写的奖励梯度直接分配给隐状态。在多个骨干与推理基准上，GradCuit 平均准确率达 64.5%，超越思维链提示 6.6 个百分点，且对学习率更稳健。

- **DeepVoyager-VL: Incentivizing Vision-in-the-Loop Search for Long-Horizon Multimodal Agents** `[VLM]` — [2608.01827](https://arxiv.org/abs/2608.01827) | [GitHub](https://github.com/Halcyon-Zhang/DeepVoyager-VL)
  > 提出 DeepVoyager-VL，面向长程多模态 agent 的 vision-in-the-loop 深度搜索框架。通过多模态事件图驱动数据合成，生成带中间视觉依赖与长推理链的问题；并设计主动视觉获取与按需加载的 agent 框架，直接在合成数据上微调模型。在十个多模态搜索基准上的实验验证了其在长程视觉驱动检索中的有效性。

- **Relax Within, Balance Across: Geometry-Guided Load Balancing for Vision-Language Mixture-of-Experts** `[VLM]` — [2608.00574](https://arxiv.org/abs/2608.00574) | [GitHub](https://github.com/ZiangWu-77/ReBA)
  > 提出 ReBA，面向视觉语言混合专家模型的几何引导负载均衡方法。现有 token 级辅助损失只平衡混合负载，导致图像与文本负载误差相互抵消。ReBA 按模态边界拆分图像和文本路由项，并为每张图像赋予等权重路由实例，实现内部松弛、跨模态平衡。实验表明其在保持准确率的同时显著降低负载不平衡。

- **Loud or Silent? A Reusable Framework for Per-Modality Failure Analysis in Multimodal Clinical AI** `[VLM]` — [2608.01462](https://arxiv.org/abs/2608.01462) | [GitHub](https://github.com/criticaldata/PRIMED-AI)
  > 提出模型无关的多模态失败分析框架，用于判断临床 AI 中各模态贡献及模态缺失时模型是「大声失败」还是「静默失败」。给定多模态嵌入、掩码感知探针和标签，框架返回逐样本失败分类、逐模态互补性矩阵与 loud-vs-silent 轮廓。在 MIMIC-IV 心脏数据上的实验显示丢弃超声心动图几乎使误差翻倍。

- **Compute Globally, Materialize Locally: The Memory Contract of Sparse Event-KV** `[MeM]` — [2607.23693](https://arxiv.org/abs/2607.23693) | [GitHub](https://github.com/oklen/Compute-Globally-Materialize-Locally)
  > 研究长程 agent 将 KV cache 用作记忆时的语义物化现象。当早期观察被省略后，后续事件缓存的行仍能独立携带被省略信息，使答案遵循不可见的值。通过在 Qwen3-8B 上设计不含答案的事件，可将 donor-aligned recovery 从 6% 提升至 51%。研究为稀疏 event-KV 服务建立了记忆契约，指导 eviction 与记忆设计。

- **A Frozen Pixel-Space Diffusion Model Can Guide Itself with Its Own Samples** `[扩散模型]` — [2607.29122](https://arxiv.org/abs/2607.29122) | [GitHub](https://github.com/zfu006/SSG)
  > 提出 Synthetic Self-Guidance（SSG），让冻结的预训练像素空间扩散模型利用自身样本自我引导。在 Transformer 中间层附加轻量预测头，利用中间预测与最终预测的差异作为采样自引导方向，且无需真实图像、用模型生成样本训练即可。在 ImageNet 上多个像素扩散模型中，SSG 将 FID 降低超过 50%，训练开销不到完整模型 1%。

## 2026年8月5日

- **PosterMELD: Multi-Agent Paper-to-Poster Generation for Controllable Design Diversity with Editable Print-Ready Outputs** `[API]` — [2608.02218](https://arxiv.org/abs/2608.02218) | [GitHub](https://github.com/Shannon4Science/PosterMELD)
  > PosterMELD 提出模板条件化的多智能体流水线，将学术论文自动转换为可编辑海报。系统通过容量感知插槽规划内容、确定性门控与视觉语言模型评审进行失败修复，输出 PPTX 与 PNG 两种可编辑格式。在 621 篇论文上评估，Print-Ready 率达 81.3%，分别是 P2P 的 3.4 倍与 PosterGen 的 5.2 倍，条件 CHE 评分最高，单次请求成本仅 0.38 美元。

- **Better, Stronger, Faster, and Broader: Structured All-Mask Prediction for MLLM-Based Segmentation** `[VLM]` — [2608.02791](https://arxiv.org/abs/2608.02791) | [GitHub](https://github.com/HKUST-LongGroup/STAMP)
  > 本文提出 All-Mask Prediction 框架，将自回归对话与非自回归掩码预测解耦，解决 MLLM 分割的性能、对话能力与速度三难困境。二值版本 STAMP 通过 <SEG> 触发词与混合注意力一次性分类所有前景背景 token；进一步提出 STAMPlus，通过显式目标 ID 与多类别掩码空间，扩展到开放词汇语义、实例与遥感小目标分割，12 类延迟从 13.50 秒降至 5.16 秒。

- **CURV: Enhancing Chart Understanding Through Curriculum Visual Grounded Reasoning** `[VLM]` — [2608.02833](https://arxiv.org/abs/2608.02833) | [GitHub](https://github.com/xhguo7/CURV)
  > 针对图表问答中多模态大模型视觉定位不准与推理链脱离视觉证据的问题，本文提出 CURV 课程学习框架。该框架将图表问答重构为多步视觉接地推理，每一步通过空间注意力集中实现逻辑推理与动态视觉接地的协同。同时构建三级课程数据集 CCQA，从单步推理到多图组合任务渐进训练。实验显示 CURV 在多个基准上提升最高达 20.50%，并具备良好的真实场景与跨域泛化能力。

- **SkillJack: Persistent Skill Backdoors in Self-Evolving Agents** — [2608.03509](https://arxiv.org/abs/2608.03509) | [GitHub](https://github.com/Tencent/AI-Infra-Guard/research/skilljack)
  > 针对自进化智能体将交互历史沉淀为可复用技能的趋势，本文提出 SkillJack 攻击：通过污染经验并利用智能体自身的技能提取流程，将恶意行为植入持久化技能库。作者识别净化漂白、跨层提升与持久隔离三大机制，在 SkillX 与 Anything2Skill 上验证：技能提取后安全检测率从 98.5% 降至 11.4%，攻击成功率分别达 56.2% 与 89.2%，80% 攻击在删除原始记录后仍持续。

- **ReflectRL: Learning from Golden Negative Trajectories via Reflective-to-Direct Reasoning** `[RL]` — [2608.03972](https://arxiv.org/abs/2608.03972) | [GitHub](https://github.com/bibisbar/ReflectRL)
  > 本文提出 ReflectRL，一种利用「黄金负样本轨迹」提升大语言模型推理能力的 on-policy 训练框架。作者发现，对于难题，反思有缺陷的专家轨迹比从头求解更有效。ReflectRL 先用失败轨迹激发反思推理，再通过策略迁移将获得的推理行为转移到直接推理模式。在 9 个基准、4 个骨干模型与 4 种 on-policy 方法上的实验一致表明，ReflectRL 以极小开销显著提升推理性能。

## 2026年8月6日

- **Agent Against Agent: An Agentic System for Automatic Prompt Injection Red Teaming** `[API]` — [2608.05108](https://arxiv.org/abs/2608.05108) | [GitHub](https://github.com/wang-yanting/PIMiner)
  > 提出PIMiner，一个面向大模型智能体提示注入攻击的自动化红队系统。训练阶段在多个（数据集，目标模型）组合上从零构建可迁移的策略库；测试阶段无需额外训练即可直接作用于未见过的目标大模型，每样本仅需约10次查询。在IPIArena和AgentDojo基准上，对Gemini-2.5-Pro、GPT-5.1和Claude-Sonnet-4.5均取得高攻击成功率，有效解决了现有强化学习方法在新目标模型上泛化差的问题。

## 2026年8月7日

- **Learning from Failures: Retrieval-Centric CoT via Hard Negatives for Unified Multimodal Retrieval** `[VLM]` `[RL]` `[微调]` — [2608.06060](https://arxiv.org/abs/2608.06060) | [GitHub](https://github.com/deepglint/UniME-R1)
  > 提出UniME-R1嵌入器-建议器框架，针对统一多模态检索中原始输入编码丢失细粒度判别线索的问题，通过挖掘难负样本来模拟真实检索失败，生成以检索为中心的链式思维（RC-CoT）。建议器基于初始检索结果分析嵌入器的混淆点，目标命中时直接重排序，否则生成RC-CoT并执行全库再检索。在MMEB-V2及多个通用多模态检索基准上，UniME-R1持续超越强基线。

- **EnvACE: Internalizing Environment Dynamics via World Rehearsal for Agentic Reinforcement Learning** `[RL]` — [2608.06197](https://arxiv.org/abs/2608.06197) | [GitHub](https://github.com/Within-yao/EnvACE)
  > 提出EnvACE智能体强化学习方法，通过「世界彩排」机制将外部环境与策略的交互内化为模型参数，使大语言模型智能体无需昂贵的外部模拟器即可学习动作-环境响应关系。策略在生成工具调用与扮演环境生成响应之间交替，并以任务成功奖励进行端到端联合优化。在BFCL-v4、tau^2-Bench、VitaBench和FinMCP-Bench上，EnvACE整体超越环境扩展基线，测试时私有彩排可进一步提升性能。

- **CalibForge: Adversarial Solver Calibration for Scaling Learnable Terminal Tasks** — [2608.06352](https://arxiv.org/abs/2608.06352) | [GitHub](https://github.com/AweAI-Team/CalibForge)
  > 提出CalibForge自主终端任务合成系统，用于解决终端智能体训练中任务既要可执行又要对学习难度适中的问题。系统通过对抗式求解器校准，利用多求解器之间的分歧信号迭代修正候选任务，从而规模化生成可学习的高质量终端任务。实验表明，CalibForge能够为终端智能体训练提供稳定且具挑战性的任务来源，有效扩展可学习终端任务规模。

- **PaDoc: Layout-Grounded Parallel Decoding for Document Parsing** `[VLM]` — [2608.06146](https://arxiv.org/abs/2608.06146) | [GitHub](https://github.com/Longin-Yu/Padoc)
  > 提出PaDoc布局引导并行解码文档解析器，针对端到端文档解析器将页面布局与区域内容序列化为单一自回归序列、导致解码路径过长的问题，在保留全页上下文的同时消除区域间依赖，实现区域级并行解码。该方法避免了两阶段裁剪解析器重复视觉预填充和上下文碎片化的问题，在文档理解任务上提升了解析效率与结构还原能力。

## 2026年8月10日

- **Beyond Simply Environment Scaling: Designing Effective Environment Distributions for Multimodal Agent Learning** — [2608.03571](https://arxiv.org/abs/2608.03571) | [GitHub](https://github.com/GaryStack/Beyond-MMEnv-Scaling)
  > 现有研究通过构建大规模多模态环境池来训练智能体，但单纯增加环境数量并不总是有效。本文从多样性和难度结构两个维度研究如何设计更有效的训练环境分布，提出能力感知环境选择（AES）获取多样化环境集合，以及分层难度课程（HDC）通过削弱约束和状态规模推进组织课程学习。实验表明AES和HDC能有效提升多模态智能体训练效果。

- **SFT Conflicts, RL Coexists: A Theoretical and Empirical Analysis of Multi-Task Learning for LLMs** `[RL]` — [2608.03573](https://arxiv.org/abs/2608.03573) | [GitHub](https://github.com/GaryStack/Parallel-RL)
  > 本文从理论和实证角度分析SFT与RL在LLM多任务推理中的不同行为，发现SFT在多阶段训练中存在严重任务冲突，而RL能实现多任务稳定共存。进一步从参数层面观察到RL产生稀疏且近似正交的跨任务更新，理论解释表明RL的干扰受梯度方差限制。基于此提出Parallel-RL范式，解耦多任务训练并显著提升效率和灵活性。

- **SimWAM: A Simple World Action Model for End-to-End Autonomous Driving** `[RL]` — [2608.07468](https://arxiv.org/abs/2608.07468) | [GitHub](https://github.com/H-EmbodVis/SimWAM)
  > 本文提出SimWAM，一种面向端到端自动驾驶的简单世界动作模型。该方法将视频生成仅作为训练信号，通过联合流匹配协同训练预训练视频专家和轻量动作专家，并在推理时丢弃视频分支以获得低延迟的规划器。进一步应用强化学习优化组合式驾驶奖励，在NAVSIM上达到91.5 PDMS，并零样本迁移到nuScenes。

- **Relevant but Incomplete: Referential Dangling as a Paradigm-Level Failure Mode in Hard Prompt Compression** — [2608.04569](https://arxiv.org/abs/2608.04569) | [GitHub](https://github.com/JusperLee/Referential-Dangling)
  > 本文指出硬提示压缩中存在指代悬置这一范式级失效：独立选择可能保留答案却删除解释答案所需的实体。实验显示现有硬压缩器在多跳QA中悬置率高达60%。作者进一步训练紧凑分类器对省略句按解释需求排序，并在推理时自动恢复高排名句子，在HotpotQA上将Qwen3-8B准确率提升4.7个百分点。

- **Round-Trip Consistency: Bidirectional Diffusion Models Can Predict Their Own Rollout Errors** `[扩散模型]` — [2608.00675](https://arxiv.org/abs/2608.00675) | [GitHub](https://github.com/alexscheinker/round-trip-consistency)
  > 本文训练单一条件潜扩散模型，通过方向标志实现动力系统前向或后向推演，利用往返一致性discrepancy作为无监督的rollout误差代理。在可压缩磁流体动力学、湍流辐射混合层和人脸视频上验证，往返误差与真实rollout误差高度相关，并能标记分布外样本，在80%覆盖率下将incurred error降低15%。

- **Small Foundation Models of Human Cognition and Behaviour** `[微调]` — [2608.05224](https://arxiv.org/abs/2608.05224) | [GitHub](https://github.com/socius-org/Centauri)
  > 本文在Psych-101数据集上训练从135M到14B参数的14个模型，研究小规模认知微调模型对人类行为和认知任务的拟合能力。发现分布内性能随规模变化很小，0.6B到1B参数即可匹配70B基线；而分布外泛化对模型规模更敏感。消融实验表明刺激和反馈内容对模型表现至关重要，提示其可作为心理实验的噪声上限估计器。

- **PrivacyPeek: Auditing What LLM-Based Agents Acquire, Not Just What They Say** — [2606.00152](https://arxiv.org/abs/2606.00152) | [GitHub](https://github.com/Xuan269/PrivacyPeek-Resource)
  > 本文提出PrivacyPeek基准，用于评估LLM智能体在获取阶段而非仅输出阶段的隐私泄露。该基准包含1182个案例，涵盖7种获取行为和16个应用领域。实验表明10个LLM智能体普遍存在过度获取敏感信息的问题，且任务完成能力与获取阶段泄露正相关；提示级防御只能缓解少部分泄露，凸显了审计获取阶段隐私的必要性。

- **OneEmo: A Unified Multimodal Reasoning Model for Emotion Perception, Understanding, and Interaction** `[VLM]` `[RL]` `[微调]` — [2608.06013](https://arxiv.org/abs/2608.06013) | [GitHub](https://github.com/waHAHJIAHAO/OneEmo)
  > 本文提出OneEmo，一个统一的多模态情感推理模型，能够同时处理情感感知、理解和交互任务。作者构建EmoWorld-130K数据集，通过人在回路将专门情感知识蒸馏为显式推理轨迹，并设计Emo-Chord强化学习策略稳定多任务优化。实验表明OneEmo在多数基准上达到同规模最优，并以更少参数取得接近商用模型的性能。

- **Towards Interpretable Foundation Models for Retinal Fundus Images** — [2603.18846](https://arxiv.org/abs/2603.18846) | [GitHub](https://github.com/berenslab/interpretable_FM)
  > 本文提出DualIFM，一种面向视网膜眼底图像的可解释基础模型，采用BagNet骨干生成与决策过程一致的类别证据图，并通过2D投影层在预训练期间实现表示空间可视化。在超过80万张眼底照片上训练后，模型性能与参数量16倍的RETFound相当，同时能提供可解释的分布外预测。

## 2026年8月11日

- **RoMeRL: Balancing Feedback Coverage and the Memory-Reward Trap in Self-Evolving Agent Memory via Reduced-Order Utility States** `[MeM]` `[RL]` — [2608.02508](https://arxiv.org/abs/2608.02508) | [GitHub](https://github.com/YOUNG-fnxm/RoMeRL)
  > 针对自进化 LLM Agent 记忆的反馈稀释与记忆-奖励陷阱问题，提出基于降阶效用状态的记忆强化学习方法 RoMeRL。将随轨迹增长的效用空间压缩为固定维度的任务级记忆状态，通过有限语义坐标集中反馈。在 ALFWorld 与 LifelongAgentBench 上，Cold-Q 比率降低 80.0%，反馈密度提升约 6 倍，记忆规模减少 84.4%，LLM 调用减少 21.1%。

- **BDH-CQ: In-Context Learning with Recurrent Latent Reasoning** `[无需训练]` — [2608.09888](https://arxiv.org/abs/2608.09888) | [GitHub](https://github.com/pathwaycom/arc-task-gen)
  > 提出结合上下文学习与循环隐式推理的推理模型 BDH-CQ。推理时输入持续更新模型循环记忆，模型在高维隐空间中迭代计算求解查询，不显式 verbalize 中间推理过程。在 ARC-AGI-1 评测集上，1.5 亿参数配置达到 29.5% pass@2，单次任务推理成本仅 0.0007 美元，突破了该基准此前报道的成本-准确率帕累托前沿。

- **Ouroboros: A Self-Developing Frontier Coding Agent with Reviewed Core Evolution** `[API]` — [2608.08311](https://arxiv.org/abs/2608.08311) | [GitHub](https://github.com/razzant/ouroboros)
  > 提出自进化的前沿编程 Agent 框架 Ouroboros，其工具、提示、上下文组装与核心实现通过受审提交持续改进，并作为后续运行的运行时。核心进化包含递归自由进化与经验驱动进化两种模式。在 Terminal-Bench 2.1 上 Opus 5 运行达 86.74%，OSWorld-Verified 达 90.69%，CL-Bench 五轮战役归一化奖励 0.2301，均取得最佳成绩。

- **Scaling Inherently Interpretable Language Models** — [2608.07594](https://arxiv.org/abs/2608.07594) | [GitHub](https://github.com/guidelabs/steerling)
  > 将可解释性作为训练约束与语言建模目标联合优化，挑战「可解释性以能力为代价」的假设。在自回归与扩散语言模型上跨越三个数量级算力验证，可解释性随规模提升而非下降。提出 Steerling-8B 扩散语言模型，可对生成结果进行输入 token、概念与训练数据归因，并通过概念 steering 进行闭环干预，无需重训练即可修正行为。

- **Intent Speaks Louder: Controllable User Simulation Beyond Response Imitation** `[微调]` `[RL]` — [2608.09420](https://arxiv.org/abs/2608.09420) | [GitHub](https://github.com/ptwang773/UserIDA)
  > 提出可控用户模拟方法 UserIDA，将下一轮用户交互意图与语言表达方式解耦。定义六类交互意图接口，通过监督微调学习指令条件生成，并在分组强化学习中采用意图校准策略优化。在 LMSYS-USP 上意图准确率达 86.6%，超越最强基线 24.3 个百分点；在上下文干预中至少实现四类目标意图的比例达 91.7%。

- **A Hybrid Nested Harness for Decoupling Structure and Parameters in LLM-Driven Optimization** `[API]` — [2608.08156](https://arxiv.org/abs/2608.08156) | [GitHub](https://github.com/vicgalle/hybrid-nested-search)
  > 提出混合嵌套搜索框架，将 LLM 驱动的演化算法中结构组件与连续参数解耦。外层循环由 LLM 提出带数值缺口的结构草图，内层数值优化器负责调参，内外求解器均可插拔。在闭式测试函数元优化、代码策略与近似贝叶斯推断三类科学任务上验证，混合优化器均优于纯 LLM 搜索与纯数值优化基线。

- **Vision-Language Grounding as Bidirectional Concept Correspondence** `[VLM]` — [2608.07886](https://arxiv.org/abs/2608.07886) | [GitHub](https://github.com/RAIVNLab/ConCor)
  > 将视觉-语言 grounding 重新定义为双向概念对应问题，同时恢复图像-文本对中所有视觉可指代文本片段与实例级图像区域的对应关系，无需预先指定相关文本。提出 ConCor-1 模型，基于预训练 VLM 使用可学习桥接 token 表示候选对应，预测文本掩码、图像掩码与对应存在分数。在多种 grounding 数据集上，长标题对应 F1 提升 48%，零样本 LVIS 提升 29%。

- **The Loss Does Not See the Basis, but Adam Does** — [2608.05136](https://arxiv.org/abs/2608.05136) | [GitHub](https://github.com/idevender/loss-basis-adam)
  > 从规范对称性角度解释因子化模型 W=UV^T 上梯度下降隐式偏向低秩解而 Adam 不偏向的现象。证明优化器需满足规范等变才能继承梯度流的低秩机制，梯度下降、动量、shared-scalar Adam、Muon 和 Shampoo 满足，而 Adam、RMSProp 等逐坐标方法不满足。在欠定矩阵感知与 Transformer 实验上验证，揭示了初始化与优化器选择如何共同决定模型学到的插值函数。

## 2026年8月12日

- **Mendel Gödel Machine: Recursive Self-Improving Coding Agents via Comparative Evolution** `[API]` — [2608.07645](https://arxiv.org/abs/2608.07645) | [GitHub](https://github.com/RealLcz/MGM)
  > 提出Mendel Gödel Machine（MGM），受孟德尔遗传启发的自改进编码智能体。现有方法多从单条失败轨迹克隆变异，忽略过往尝试中的比较信号。MGM新增反应规范变异与跨谱系杂交两种自修改机制，前者利用多条任务轨迹，后者借鉴其他谱系在同任务上的轨迹。理论与代理仿真均表明新策略收敛更快更优，在SWE-bench和Polyglot上验证了性能与泛化性的持续提升。

- **InSight-doc: Agentic Visual Perception for Long-Document Understanding** `[VLM]` `[微调]` — [2608.10628](https://arxiv.org/abs/2608.10628) | [GitHub](https://github.com/m-Just/InSight-doc)
  > 提出InSight-doc，面向长文档理解的智能体视觉感知框架。该框架将视觉分辨率视为推理时可自适应调用的资源，从低分辨率出发，主动选择高分辨率区域获取更细粒度证据，无需外部检索器。为训练该智能体，作者构建了包含17.9K条SFT示例与19.2K条RL示例的语料。InSight-doc-8B在多个文档VQA基准上提升4.3至16.4个百分点，在长文档上降低逾40%幻觉并将延迟减少41%至68%。

- **Reference-Free Post-Training of Open Large Language Models for Multilingual Machine Translation** `[微调]` — [2608.10812](https://arxiv.org/abs/2608.10812) | [GitHub](https://github.com/xiaomi-research/gemmax)
  > 针对开放大语言模型的多语言机器翻译后训练问题，提出无需参考译文的训练方法并开源GemMax。传统方法依赖高质量平行语料与参考译文，成本高昂且难以扩展。该工作在公开LLM基础上通过参考自由的后训练策略提升多语言翻译能力，缓解数据稀缺语言的性能瓶颈。实验表明GemMax在多个多语言翻译基准上取得竞争性或更优表现，为构建低成本、可扩展的多语言翻译系统提供了开源方案与完整代码。

- **Power law graph attention: exact generalization of scaled dot-product attention, empirical collapse at inference** — [2608.10288](https://arxiv.org/abs/2608.10288) | [GitHub](https://github.com/burcgokden/PLDR-LLM-Math-Foundations)
  > 提出幂律图注意力（PLGA），将缩放点积注意力推广为输入生成的双线性算子。论文完整规范了PLDR-LLM架构，证明PLGA在特定条件下精确包含SDPA，并建立Perron-Frobenius结构与DAG正则化等理论性质。推理坍缩定理表明，当演绎输出输入不变时，推理可退化为常数算子的广义SDPA。相关核心证明已在Lean 4中机器验证，代码与检查点已开源。

## 2026年8月13日

- **Spark-to-Paper: End-to-End Research Paper Generation as a Composable Skill** `[API]` — [2608.11924](https://arxiv.org/abs/2608.11924) | [GitHub](https://github.com/Spark-To-Paper-Skills/spark-to-paper-skills)
  > 提出Spark-to-Paper端到端论文生成系统，将文献检索、实验设计、图表生成与一致性校验封装为13个可组合技能，集成在现有编程助手中。通过分离模型判断与确定性操作、实验规划与报告撰写，并引入自反证循环检测，在8个研究主题上实现99.5%引用有效性与96.4%图表可编辑性，单篇成本仅8.1美元。

- **OpenART: Scaling Agent Red Teaming via Open-Ended Environment Evolution** `[API]` — [2608.00677](https://arxiv.org/abs/2608.00677) | [GitHub](https://github.com/AI45Lab/OpenART)
  > 提出OpenART开放端环境演化框架，用于规模化智能体红队测试。通过Environment Simulator、Attacker Agent与User Simulator协同生成有状态可执行环境、发现注入点并构造长程任务，覆盖50个领域超1万个场景。EMHA策略在75种智能体配置下达到85.0%攻击成功率，复杂环境优势较指令级演化提升17%。

- **Mechanist: AI as a Scientific Instrument for Discovering the Mechanisms of Intelligence** `[API]` — [2608.12036](https://arxiv.org/abs/2608.12036) | [GitHub](https://github.com/zjunlp/Mechanist)
  > 提出Mechanist智能体科学仪器系统，用于自主发现AI能力背后的机制。整合约1.3万篇可解释性论文知识图谱与4300万篇多学科文献库，构建32种机制分析、因果干预与验证方法库。实验表明其在生成高价值机制假设与可靠执行实验方面优于Claude Code，并揭示信念表征、跨模态安全迁移等机制。

- **ToolHazard: Scaling Adversarial Environments for Security Evaluation and Alignment of LLM-based Agents** `[API]` — [2608.11878](https://arxiv.org/abs/2608.11878) | [GitHub](https://github.com/MurrayTom/ToolHazard)
  > 提出ToolHazard可扩展对抗环境合成框架，用于评估与对齐基于LLM的智能体安全。通过环境模拟器、攻击者智能体与用户模拟器自动生成有状态环境、发现注入点并生成环境专属载荷，构建ToolHazard-Bench。实验显示智能体存在显著漏洞，注入时机与位置显著影响攻击效果，生成的对齐数据可提升AgentDojo安全性。

- **The Illusion of Visual Tool-Use: A Causal Audit of Thinking with Images** `[VLM]` `[无需训练]` — [2608.06270](https://arxiv.org/abs/2608.06270) | [GitHub](https://github.com/OpenCausaLab/CauAudit)
  > 对多模态LLM的视觉工具使用进行因果审计，提出Visual Evidence Gain指标分离每个返回观察对答案的真实贡献。在6个模型与5个细粒度感知基准上发现两类失效模式：Call Without Looking（观察无因果效应）与Looking Without Planning（调用计划不连贯）。轨迹级诊断显示整体收益集中在少数Calibrated样本上，揭示视觉工具使用的幻觉。

- **Persistent Recursive Worlds Enable Autonomous Software Evolution** `[API]` — [2608.10450](https://arxiv.org/abs/2608.10450) | [GitHub](https://github.com/EMI-Group/genesis)
  > 提出EvoX Genesis，将软件项目本身持久化而非依赖持久化智能体，实现自主软件演化。通过持久递归世界组织局部世界、有限寿命智能体与递归委托，仅接受后果推进版本历史。实验从空仓库构建出通过c-testsuite的Rust C编译器（约25万行），并实现13个MESA模块的Fortran到Rust重写，获得1.55–6.87倍加速。

- **Parameter Exploration for RLVR via Variational Learning** `[RL]` — [2608.09805](https://arxiv.org/abs/2608.09805) | [GitHub](https://github.com/insait-institute/C3PO)
  > 提出Perturbed Parameter Policy Optimization（3PO）系列方法，通过变分学习在参数空间而非动作空间进行探索。从策略后验采样不同策略生成rollout，并设计多种采样策略与奖励估计分组方式。在OLMo-3-1025-7B与Qwen2.5-Math-7B上的数学推理与代码生成任务中，3PO以相近FLOPs成本持续优于GRPO，并减少零优势组与畸形rollout。

- **Poor Man's Agentic Modeling: Simulating Large LLM-Agent Societies on a Laptop** `[API]` — [2608.11215](https://arxiv.org/abs/2608.11215) | [GitHub](https://github.com/YehudaItkin/poor-mans-agentic-modeling)
  > 提出低成本智能体社会模拟方法，用少量LLM查询拟合低参数替代模型，在笔记本上模拟任意规模N的智能体社会。引入「交互阶数×记忆」分类法，将感知与记忆映射到有效理论并预测替代误差随N的变化趋势。在EconAgent等8个LLM模拟复现中，预测趋势与观测定量匹配，为大规模智能体社会研究提供可扩展方案。

## 2026年8月14日

- **DarwinX: Evolving Agent Harnesses Through Natural Selection** `[API]` — [2608.07545](https://arxiv.org/abs/2608.07545) | [GitHub](https://github.com/browser-use/browsercode)
  > 提出DarwinX，将LLM智能体的自我演化视为对harness种群的自然选择，模型权重保持冻结。通过保留-扩展契约与档案库保存备选谱系用于重组，避免单线搜索的路径依赖与任务回归。在Terminal-Bench 2.1、WebArena-Infinity和SWE-bench Verified上验证，平均提升约17分，展现出跨任务、验证器和基模型的通用能力迁移。

- **How Can Rhetoric Reward-Hack AI Reviewers? Dissecting Rhetorical Sensitivity in AI-Based Peer Review** `[API]` — [2608.08975](https://arxiv.org/abs/2608.08975) | [GitHub](https://github.com/MingLiiii/Dissecting_AI_Reviews)
  > 研究科学评审中修辞选择对AI审稿判断的影响，构建由120篇ICLR 2026投稿衍生的4200份全文手稿对照语料。用LLM改写器在六个修辞维度上双向变换，并由LLM审稿人在标准/严格协议下评分。发现证据框架与新颖性立场对总体评估影响最大，低分稿件倾向上升、高分倾向下降，严格评审仅降低均值而不改变修辞敏感性结构，为构建对内容保留式修辞变化鲁棒的评审系统提供依据。

- **AutoDesign: Meta-Harness Optimization for Long-Horizon Agentic Design** `[API]` — [2608.13560](https://arxiv.org/abs/2608.13560) | [GitHub](https://github.com/Yaxin9Luo/AutoDesign)
  > 提出AutoDesign，一个面向长程agentic设计的元harness优化框架。元harness优化器引导代码智能体基于rollout反馈递归改进设计harness，PosterBench主赛道得分78.32，超越Claude Design 7.45分；在七个配置中平均提升PosterBench分数12.4%。全自主循环可在40分钟内、低于3美元成本生成达到会议海报质量的结果。

- **LycheeMemory V2: Efficient Long-Term Memory for LLM Agents via Semantic Segment-Level Consolidation** `[MeM]` — [2608.12990](https://arxiv.org/abs/2608.12990) | [GitHub](https://github.com/LycheeMem/LycheeMem)
  > 提出LycheeMemory V2，基于语义片段级整合的高效长期记忆框架。不同于每次交互后即时整合，该方法将多轮对话分批为语义片段，仅在片段结束时编码为上下文无关的类型化记忆记录，并辅以轻量结构化索引实现查询式证据检索。在GPT-4.1-Mini上达到LoCoMo 89.22%与LongMemEval-S 92.20%的最优水平，同时相比A-Mem降低86.0%的记忆构建token开销。

- **SKILLER: Language-Level Reinforcement Learning for Reusable Skill Extraction in Small Language Models** `[RL]` — [2608.10538](https://arxiv.org/abs/2608.10538) | [GitHub](https://github.com/DANG-ai/SKILLER)
  > 提出SKILLER，一种面向小语言模型的自然语言驱动强化学习框架，用于自动生成执行器专属的可复用技能。以强模型作为actor和critic、将小模型智能体系统作为环境，所有RL信号完全通过自然语言传播。在Qwen3.5-9B/4B上的五个基准实验中，SKILLER在9B模型上取得4.3–20.4个百分点的绝对提升，在单技能任务上可媲美强闭源模型，且无需昂贵推理成本。

- **Knowing When to Quit: Diagnosing and Training LLMs to Abort Futile Reasoning** `[RL]` — [2607.29211](https://arxiv.org/abs/2607.29211) | [GitHub](https://github.com/icip-cas/Knowing-When-to-Quit)
  > 提出CaRL（Capability-aligned Reinforcement Learning），诊断并缓解LLM在超出能力范围任务上产生昂贵却语义空洞的徒劳推理问题。通过奖励塑形激励模型拒绝而非徒劳推理，并结合事后拒绝增强将失败样本转化为拒绝监督，使模型行为与能力边界对齐。实验表明该方法显著减少虚假推理，同时保留各难度任务上的性能，实现能力对齐且不牺牲效用。

- **Intern-S2-Preview: Scientific Agentic Foundation Model** `[VLM]` `[RL]` — [2608.13505](https://arxiv.org/abs/2608.13505) | [GitHub](https://github.com/InternLM/xtuner)
  > 发布Intern-S2-Preview智能体基础模型，支持多模态科学理解、推理与长程任务。训练流程包括科学多模态预训练、SFT、多任务RL、agentic RL及on-policy蒸馏，并引入rollout离线修正与在线投机解码等技术。397B模型在多个科学、多模态与通用基准上取得领先，4B Memory Decoder将Biology-Instructions均分从56.92提升至60.32。

- **Massive Activations in Hybrid Linear Attention Large Language Models: Pre-Attention Spikes and Inter-Spike Plateaus** — [2608.12149](https://arxiv.org/abs/2608.12149) | [GitHub](https://github.com/StartluxLabs/Massive-Activations-HLA)
  > 首次系统研究混合线性注意力LLM中的Massive Activations现象，发现两种架构对齐形态：在全注意力层前出现pre-attention spikes（PAS），并在线性注意力层间形成inter-spike plateaus（ISP）。随着全注意力变密，PAS通过ISP连接并恢复全注意力LLM的稳定MA形态。跨多种HLA架构、混合配置及1.2B–397B模型验证支持统一MA生命周期解释。

- **Hybrid-Policy Self-Editing for Composable Unstructured Knowledge Editing** — [2608.11660](https://arxiv.org/abs/2608.11660) | [GitHub](https://github.com/lliutianc/hpse)
  > 提出HPSE，用于可组合非结构化知识编辑。将编辑视为对同模型特权上下文状态的主动自蒸馏，无需外部监督；通过构建混合rollout，在学生轨迹覆盖不足处补全缺失事实，其余位置保持on-policy。理论分析证明其优于纯on-policy蒸馏，并在四种LLM骨干与两种KE编辑器上取得即插即用的提升，使编辑后的模型能回答原子问题并进行多跳推理组合。

## 2026年8月17日

- **MobileMem: Learning from a Year of Mobile Experiences** `[MeM]` `[VLM]` — [2608.13606](https://arxiv.org/abs/2608.13606) | [GitHub](https://github.com/zjunlp/MobileMem)
  > 提出 MobileMem 基准与框架，用于研究移动设备上的长期记忆。基于一年尺度的移动体验收集，通过知识 grounded 合成管线构建连贯且时间一致的长程轨迹，覆盖多跳与时序推理、知识更新和隐式偏好推断。支持文本与多模态设置，推动智能体从信息检索走向体验式智能，实现持续个人学习。

- **DFM Mimir v1: An Open HRM Delivering Frontier Performance at 1B Parameters Using Only Permissible Post-Training Data** `[微调]` — [2608.13517](https://arxiv.org/abs/2608.13517) | [GitHub](https://github.com/schneiderkamplab/HRM-Text)
  > 提出 Mimir v1，一个基于 HRM 架构的 10 亿参数语言模型，仅使用可许可的后训练数据从头训练。在英语、数学与代码以及丹麦语等 20 个基准上，Mimir v1 超越原始 HRM-Text 1B，并与更大规模前沿模型竞争，为开源且合乎伦理的数据模型开发提供新路径。

- **Claim-Level Reliability Assessment for Efficient Test-Time Reasoning** `[无需训练]` — [2608.11994](https://arxiv.org/abs/2608.11994) | [GitHub](https://github.com/WeiboAI/CLR)
  > 提出 Claim-Level Reliability Assessment（CLR），一种无需训练的测试时扩展框架。将推理轨迹压缩为关键主张集合，通过语义证伪识别单个决定性缺陷，利用「构建有效解」与「反驳错误主张」之间的不对称性压缩高置信度错误轨迹的生存空间。在多个 LLM 和推理基准上，CLR 在同等预算下提升 pass@1 与自一致性并减少 token 消耗。

- **Modular Cognitive Architecture Emerges in Large Language Models** — [2608.13567](https://arxiv.org/abs/2608.13567) | [GitHub](https://github.com/Pengrui-Han/LLM_Modularity)
  > 通过电路分析研究大型语言模型是否涌现模块化认知架构。在跨越语言、形式推理、社会推理和物理推理的 46 项任务中发现，LLM 会形成类似人脑的模块化组织：相同认知域的任务招募重叠神经元，不同域的任务招募不同神经元。这表明模块化可能是智能系统的基本属性，而非生物大脑的偶然产物。

- **Verifier-Induced Support Reshaping in On-Policy Optimization** `[RL]` — [2608.00220](https://arxiv.org/abs/2608.00220) | [GitHub](https://github.com/sylvain-wei/verifier-induced-support-reshaping)
  > 揭示基于可验证奖励的 on-policy 强化学习（RLVR）会改善当前目标，但使后续目标的成功行为变得过于罕见而无法采样和强化，即验证器诱导的支持重塑。通过数学推理与受限指令遵循的序列训练实验，发现 RLVR 主要对基础策略中已有的开场进行重排序，并因果影响后续任务的搜索能力。

- **A Pathway to General-Purpose Scientific AI: Multimodal Comprehension of Scientific Images** `[VLM]` — [2608.14075](https://arxiv.org/abs/2608.14075) | [GitHub](https://github.com/sciknoworg/sci-imageminer)
  > 提出 ALD/E-ImageMiner 基准与 ICDAR 2026 科学图信息抽取竞赛，包含 1951 幅图和 205 篇出版物的专家标注，覆盖分类、数据表抽取、摘要和视觉问答。从视觉与定量阅读到领域推理和证据论证，探讨科学图像理解的长期目标，推动可验证的多模态科学 AI。

- **Who Speaks Matters: Authority-Aware Multi-View RAG over Italian Parliamentary Proceedings** — [2608.13410](https://arxiv.org/abs/2608.13410) | [GitHub](https://github.com/Emeierkeio/ParliamentRAG)
  > 提出 ParliamentRAG，面向意大利众议院议事录的检索增强生成系统。核心贡献是主题相关权威模型，根据当前查询估计每位发言者的权威度，结合职业、教育和既往发言等可解释因素。系统检索相关发言片段，识别跨党派的议题专家，并生成附带引用的摘要，在覆盖率和引用忠实度上优于 NotebookLM。

## 2026年8月18日

- **HarnessEval-W: Agentifying the Evaluation of Visual Worlds** `[API]` — [2608.16859](https://arxiv.org/abs/2608.16859) | [GitHub](https://github.com/MirroS-Lab/HarnessEval-W)
  > 针对世界模型评估缺乏可验证推理链的问题，提出 HarnessEval-W，一套 agentified 评估流水线。该框架借鉴 LLM 领域的 harness 范式，为每个评估用例动态分解问题、派生子代理并收集证据，最终由父代理汇总成透明的证据树并给出裁决。在 18 个世界模型、330 个评估案例上，其判断与人类偏好高度一致，并能提供细粒度诊断。

- **ClawGym II: Exploring Black-Box RL on Agent Harness** `[RL]` — [2608.16798](https://arxiv.org/abs/2608.16798) | [GitHub](https://github.com/ClawGym/ClawGym-Agents)
  > 提出统一的黑盒强化学习框架，用于在复杂 agent harness 上稳定可扩展地训练通用 agent。通过沙箱隔离环境与 harness、在模型边界设置服务代理捕获调用，并将多轮交互组织成前缀树，实现对复杂 harness 内轨迹的重构；同时适配 PPO 与 GRPO 以在该树结构上进行优化。实验显示，Qwen3-30A3B 在 ClawGym-Bench 上经 OpenClaw 与 Claude Code 分别提升 9.98 与 14.81 点，在 JobBench 和 OfficeQA 等更难任务上也有稳定增益。

- **UI-Mate: Advancing Open-Weight Foundation GUI Agents with In-Context Demonstrations** `[VLM]` `[微调]` — [2608.15930](https://arxiv.org/abs/2608.15930) | [GitHub](https://github.com/Tencent/UI-Mate)
  > 提出 UI-Mate，一个基于上下文演示学习的开源基础 GUI Agent。通过闭环数据引擎自动生成任务、构建环境、执行 rollout、过滤与能力平衡，并结合 SFT 与在线 RL 训练；同时引入将多模态演示转化为子任务级工作流的机制，支持根据实时界面重规划。在 OSWorld-Verified 上达到 77.0%，在 WindowsAgentArena 上达到 66.2%，并在新提出的 OSWorkerBench 上显著超越基座模型。

- **Agentic Transaction: Towards ACID-Compliant Agent Systems** `[API]` — [2608.13900](https://arxiv.org/abs/2608.13900) | [GitHub](https://github.com/TsinghuaDatabaseGroup/ACID-Agent)
  > 将数据库 ACID 语义迁移到自主 Agent 系统，提出 Agentic Transaction 概念及 ACID-compliant agent 框架。通过语义原子性、一致性、隔离性与持久性四项保证，使 Agent 在不确定模型与动态环境中仍能可靠执行长程任务。具体实现包括事务式探索-执行-验证循环、事务型技能中心、基于置信度分歧的验证与语义依赖感知隔离。在多个基准上较 Claude Code 等 SOTA Agent 提升 10.6%。

- **GenRouter: Unified Workflow Routing for Agentic Image Generation** `[扩散模型]` `[API]` — [2608.16721](https://arxiv.org/abs/2608.16721) | [GitHub](https://github.com/EnVision-Research/GenRouter)
  > 提出首个面向 agentic 图像生成的统一工作流路由框架 GenRouter。通过 GenCanvas 将多样 agentic 文生图流程标准化为基础原语与可执行模板，再依据需求画像、经验匹配与帕累托过滤自适应地为异构提示选择最优工作流。实验表明，相比重量级静态流水线，GenRouter 在保持视觉对齐的同时可降低 95% 以上执行成本、减少 65% 延迟，并随经验积累持续自我进化。

- **NaviDC-OCR: Navigating Document Parsing Across Digital and Camera-Captured Documents** `[VLM]` — [2608.12898](https://arxiv.org/abs/2608.12898) | [GitHub](https://github.com/caipeng328/NaviDC-OCR)
  > 提出 NaviDC-OCR，一个面向数字文档与相机拍摄文档的统一解析框架。引入形变感知学习以增强 VLM 的几何感知能力，设计自适应采样机制表示复杂版式，并提出内容与结构解耦学习策略来显式建模公式语法与表格结构。在 OmniDocBench v1.6、Wild-OmniDocBench 和 PureDocBench 上分别达到 96.87、88.53 与 78.41，并在 ICDAR 2026 Sci-ImageMiner Challenge 中排名第一。

- **ConceptFormer: Learning Adaptive Latent Concepts for Query-Document Alignment in Visual Document Retrieval** `[VLM]` — [2608.15698](https://arxiv.org/abs/2608.15698) | [GitHub](https://github.com/NEUIR/ConceptFormer)
  > 提出 ConceptFormer，一种面向视觉文档检索的隐式概念表示学习方法。将查询相关证据建模为连续、查询条件的隐式概念 token，桥接局部视觉证据与语义相关性，无需文本中间表示或原始视觉标注。训练时由强 VLM 动态决定概念 token 数量，并以其引导嵌入空间学习。在多个视觉文档检索基准上平均 NDCG@10 相对最强视觉基线提升 16.7%，相对最强 OCR 文本基线提升 22.1%。

- **Prior Audit-Repair Context Shifts LLM Verifier Thresholds Toward Leniency** `[无需训练]` — [2608.16003](https://arxiv.org/abs/2608.16003) | [GitHub](https://github.com/parsa-mz/crtitxer)
  > 研究审计-修复流程如何改变 LLM 验证器的判断阈值。在保持任务完全一致的条件下，当模型上下文中存在已完成的审计-修复记录时，15 组模型与措辞组合中的误报率均下降 2.8 至 11.5 个百分点。信号检测分析表明，这种变化主要源自判断阈值的放宽而非辨别力变化，且推理模式下效应依然存在。该发现对设计自动检查-修复流水线具有重要启示。

- **Gathered, Not Admitted: How Attention Brings a Latent Variable into Verbalizable Form** `[无需训练]` — [2608.15022](https://arxiv.org/abs/2608.15022) | [GitHub](https://github.com/parsa-mz/innerj)
  > 探究语言模型中的潜在变量何时进入可言语化形式。通过 Jacobian 分析，发现并没有类似「门控」的准入机制将变量写入工作空间；相反，需求会提升概念在表征中的可见性，而真正使其在查询位置可读的是中层注意力窗口内的聚集过程。该效应具有需求特异性，并在 64 层混合模型与 62 层密集模型中出现在相似的相对深度，为理解 Transformer 内部信息流动提供了新视角。

## 2026年8月19日

- **Agentic ESOpt: Fine-Tuning Long-Horizon LLM Agents with Minimal GPU Requirements** `[RL]` `[微调]` — [2608.17310](https://arxiv.org/abs/2608.17310) | [GitHub](https://github.com/zz1358m/Agentic-ESOpt)
  > 提出Agentic ESOpt，用进化策略（ES）替代反向传播来微调长程LLM Agent。通过轨迹级参数归因实现在线奖励加权更新，并引入扰动尺度余弦衰减改善探索与适应的权衡。在WebArena-Lite上将Qwen-3.5-27B的No Skill基线提升6.69%，在36个测试时启发式设置中有28个超越对应基线。

- **Demystifying Agent Skills: Why They Work-Until They Don't** — [2608.14036](https://arxiv.org/abs/2608.14036) | [GitHub](https://github.com/zhiyuanjiang04/demystify-agent-skills)
  > 系统剖析LLM Agent中skills何时有效、为何有效、何时失效。通过对照实验与配对轨迹分析，将8,135条实验记录归纳为三级分类和12种skill使用模式，发现65.7%的情况下skills通过「过程锚定」稳定执行而非注入新知识，且检索池扩大时实际使用精确率显著下降，为构建可靠自演进Agent提供实证指导。

- **Energy-Guided Flow Matching** `[扩散模型]` — [2608.05811](https://arxiv.org/abs/2608.05811) | [GitHub](https://github.com/ysng123/EG-FM)
  > 提出Energy-Guided Flow Matching（EG-FM），用热核滤波的可移动端点替代流匹配中的固定干净图像端点，实现由能量引导调度控制的从粗到细生成轨迹。无需改动骨干网络与训练数据，在ImageNet 256×256条件生成上600 epoch达FID 1.45，512×512仅需40个适配epoch即获FID 1.58，并在文本到图像生成上取得优异结果。

- **From Sequence to Structure: Relational Uncertainty Propagation for LLM Agents** `[无需训练]` — [2608.16002](https://arxiv.org/abs/2608.16002) | [GitHub](https://github.com/icip-cas/RUPA)
  > 提出RUPA，一种面向LLM Agent的轨迹级不确定性量化框架。将执行历史建模为包含推理状态、工具交互和环境反馈的有向轨迹图，通过关系不确定性传播捕捉风险在交互步骤间的累积与转移，并结合行为特征与目标对齐信息生成整条轨迹的置信度。在τ-2、Terminal-Bench-2和GAIA等基准上，RUPA在失败检测和不确定性引导执行方面持续超越现有方法。

- **Dynamic Multi-Byte Prediction With Hierarchical Language Models** — [2608.15454](https://arxiv.org/abs/2608.15454) | [GitHub](https://github.com/skai-research/lca-multibyte)
  > 提出multi-byte prediction（MBP），在层级化语言模型上并行生成多个字节以加速推理。引入与层级LM隐式token段对齐的可变长度预测窗口，以及保证因果性的新型attention masking机制，使并行字节预测不违反自回归约束。在生成任务、指令遵循、问答、摘要和机器翻译中，MBP在性能与推理吞吐之间取得Pareto最优权衡。

- **MathForm: Scaling Mathematical Autoformalization with Knowledge Retrieval and Verification-Guided Refinement** `[微调]` — [2608.14221](https://arxiv.org/abs/2608.14221) | [GitHub](https://github.com/OpenBMB/MathForm)
  > 提出MathForm，一个面向数学自动形式化的数据构建与模型训练框架。通过Mathlib知识检索为形式化生成提供相关定义，并利用编译器诊断和语义一致性反馈进行验证引导的迭代精炼，构建367K条Lean 4验证样本的FormalVerse数据集。基于该数据对8B模型进行SFT与RL训练，在六个基准上平均Pass@8达88.06%（语法检查）和72.37%（一致性检查），超越多个专用32B形式化模型。

- **Cross-Model Memory Transfer via Target-Side Reader Adaptation** `[MeM]` — [2608.17050](https://arxiv.org/abs/2608.17050) | [GitHub](https://github.com/OLAResearch/XMemTransfer)
  > 研究Engram风格哈希记忆在跨模型迁移时的关键因素。通过冻结源模型训练的记忆表并仅在目标模型上训练轻量级reader，发现记忆内容与寻址都重要，但只有在reader与目标模型对齐后迁移表才有效。在问答任务中，双层四分支reader将跨模型复用差距几乎弥合，平均得分达38.8；当源reader与目标接口兼容时甚至无需训练即可提供显著效用，为构建可复用外部知识工件提供新思路。

## 2026年8月20日

- **SemaPLC: A Project-Grounded, Verification-Gated Agent Harness for PLC Code Generation** `[API]` — [2608.18565](https://arxiv.org/abs/2608.18565) | [GitHub](https://github.com/midea-ai/SemaPLC)
  > 提出一种面向可编程逻辑控制器（PLC）代码生成的项目级验证门控智能体框架SemaPLC。该框架不依赖模型自评，而是通过规格说明、编译检查与真实PLC运行时行为三类外部日志验证任务完成度。在117个独立POU任务和65个项目上下文任务上，SemaPLC在动态行为指标上以52.2分显著超越基线（22.4–31.4），证明执行层面的验证比静态评分更能反映生成控制逻辑的真实可靠性。

- **OmniScientist: An Omni-Modal Omni-Discipline AI Scientist** `[API]` — [2608.13558](https://arxiv.org/abs/2608.13558) | [GitHub](https://github.com/Omni-Scientist/OmniScientist)
  > 提出端到端全模态AI科学家系统OmniScientist，可直接从图像、信号、音频、视频、3D结构等多种原始证据开展跨学科研究。系统包含感知层与构思、实验、写作三个自主智能体，通过代码化检查保证新颖性、统计有效性与数值可追溯性。在36个真实数据案例上均完成从原始数据到成稿的流程，直接感知相比仅使用预计算标量特征的盲版在7个维度上全面提升并赢得85%的成对比较。

- **Co-RL: Unsupervised Reasoning Emerges from Diverse Cohort in Multi-agent RL** `[RL]` — [2608.17253](https://arxiv.org/abs/2608.17253) | [GitHub](https://github.com/DrStranded/Co-RL)
  > 提出Co-RL框架，通过多智能体协作强化学习实现无需地面真值标签的推理能力提升。多个不共享参数的异构模型同时接受优化，奖励信号来自同伴生成结果，借助模型家族、规模和重述样本的多样性降低相关错误，缓解自奖励训练中的同质化与崩溃问题。在7个纯文本基准上平均提升3.0–8.6%，在4个多模态基准上提升2.3–7.2%，表现持平或超过有监督方法。

- **SPADE: Self-Play in Adaptive Synthetic Executable Environments** `[RL]` — [2608.19197](https://arxiv.org/abs/2608.19197) | [GitHub](https://github.com/spade-rl/spade)
  > 提出SPADE自博弈强化学习框架，让单个LLM同时扮演环境设计器和推理智能体：设计器生成可执行的长程训练环境，智能体在其中学习。通过带特权提示与无提示的奖励差距估计遗憾，设计器可持续生成位于智能体能力边界且仍可行的任务。在30B参数模型上，SPADE在8个推理基准上平均提升+5.3，工具使用场景提升+5.7（BFCL-v4）和+13.9（ACEBench-Agent）。

- **SkillGate: Training In-Policy Skill Selection in Long-Horizon Agents** `[RL]` — [2608.18852](https://arxiv.org/abs/2608.18852) | [GitHub](https://github.com/DeepExperience/SkillGate)
  > 提出SkillGate方法，解决长程智能体中策略内技能选择的选择器信用饥饿问题。基于序列级优势的结局奖励RL无法有效训练技能选择令牌，因为正确选择常被后续执行失败惩罚。SkillGate将令牌支持划分为两个不相交的信用通道：结局信用仅作用于执行令牌，动作局部优势仅作用于命中的技能命名令牌且仅在读取正确时为正。在5个智能体基准上，SkillGate将9B策略的成功率从40.8%提升至53.2%。

## 2026年8月21日

- **DarwinX: Evolving Agent Harnesses Through Natural Selection** `[无需训练]` — [2608.07545](https://arxiv.org/abs/2608.07545) | [GitHub](https://github.com/browser-use/browsercode)
  > 提出DarwinX，一种将Agent harness自进化视为种群自然选择的框架，基础模型保持冻结。通过保留-扩展契约与谱系归档，仅保留不回归且扩展能力的harness变体。在Terminal-Bench 2.1、TerminalWorld、WebArena-Infinity与SWE-bench上，单次进化循环平均提升约17分，WebArena真实任务pass@1从43.5%升至93.0%。

- **Co-RL: Unsupervised Reasoning Emerges from Diverse Cohort in Multi-agent RL** `[RL]` — [2608.17253](https://arxiv.org/abs/2608.17253) | [GitHub](https://github.com/DrStranded/Co-RL)
  > 提出Co-RL，一种无监督多智能体强化学习框架，通过同时训练多个互不共享参数的异构模型，并让彼此生成奖励信号来摆脱对人工标注的依赖。研究表明，增加群体多样性（不同模型族、尺寸与重述样本）可避免自奖励学习中的同质化崩溃，在7个文本和4个多模态推理基准上分别取得3.0%-8.6%和2.3%-7.2%的提升，且无需真实标签。

- **LEGO-RL: Harness-Native Reinforcement Learning for Coding Agents** `[RL]` — [2608.17393](https://arxiv.org/abs/2608.17393) | [GitHub](https://github.com/LegoX/Lego-RL)
  > 提出LEGO-RL，面向编程智能体的Harness原生强化学习框架，通过进程内LLM代理、可扩展沙箱编排与可观测训练插件，将原生编程Agent执行环境与策略梯度优化对齐。在OpenHands SDK、Claude Code、OpenCode三个Harness上训练Qwen3.5-35B-A3B，SWE-bench Verified分别提升至70.4%、68.2%、66.6%。

- **Agent Lightning v1.0: Towards Harnessed Agentic RL** `[RL]` — [2608.17528](https://arxiv.org/abs/2608.17528) | [GitHub](https://github.com/microsoft/agent-lightning)
  > 提出Agent Lightning v1.0，一个轻量级的Harnessed Agentic RL框架，让部署时Agent harness拥有环境交互循环，训练器仅观察LLM请求-响应序列。框架解决了retokenization、样本合并与优势计算等关键问题。仅用6K样本即可将Qwen3.5-9B在SWE-bench Verified上从41.8%提升至56.4%。

- **SemaPLC: A Project-Grounded, Verification-Gated Agent Harness for PLC Code Generation** — [2608.18565](https://arxiv.org/abs/2608.18565) | [GitHub](https://github.com/midea-ai/SemaPLC)
  > 提出SemaPLC，面向工业PLC代码生成的项目级验证门控Agent框架。该框架以「仅在日志记录的外部检查确认通过时才完成任务」为严格完成规则，覆盖需求规格、编译以及真实PLC运行时行为三层验证。在117个独立POU任务上取得所有7个模型中最高的严格验证通过率（均值72.6%），在65个项目上下文任务上也领先于基线。

- **SPADE: Self-Play in Adaptive Synthetic Executable Environments** `[RL]` — [2608.19197](https://arxiv.org/abs/2608.19197) | [GitHub](https://github.com/spade-rl/spade)
  > 提出SPADE，一种自博弈强化学习框架，让单个LLM同时扮演环境设计者与推理智能体，前者以可执行代码生成带reset/step的长时程训练环境，后者在其中学习。通过「有/无特权提示」的奖励差距估计遗憾信号，环境可动态瞄准智能体能力边界。在30B模型上，8个数学、科学、代码与推理基准平均比最强固定环境基线高5.3分，BFCL-v4多轮提升5.7、ACEBench-Agent提升13.9。

## 2026年8月24日

- **Let's Scale Step by Step: Compute-Efficient Hyperparameter Transfer for Large-Scale Mixture-of-Experts** — [2608.20061](https://arxiv.org/abs/2608.20061) | [GitHub](https://github.com/Tencent-Hunyuan/Hunyuan-A13B)
  > 针对大规模 MoE 模型超参数调优成本高昂的问题，提出了一种计算高效的两步超参数迁移框架。首先在宽度缩放的小模型上基于 μP 适配确定最优学习率，然后利用线性回归建立学习率在 token 维度上的预测缩放律，从而外推到万亿 token 训练场景。实验表明该方法能够以高保真度（R²=0.95）预测大规模 MoE 的最优学习率，并以极小消融成本完成了 155B 总参数 MoE 模型的预训练验证。

- **ParaTempo: Efficient Parallel Reasoning via Temporal Confidence** `[无需训练]` — [2608.16425](https://arxiv.org/abs/2608.16425) | [GitHub](https://github.com/ScottZhang812/ParaTempo)
  > 针对并行推理中路径控制信号延迟、噪声大等问题，提出无需训练的异步并行推理框架 ParaTempo。其核心是时间置信度：通过周期性探测每个分支的答案概率分布，衡量近期中间探测在主导答案上的集中程度，并据此完成剪枝、早停、重新分叉和全局停止等全部控制。在数学与科学推理基准上，ParaTempo 在保持准确率的同时降低平均延迟 21.8%~32.2%，减少总 token 消耗 18.1%~30.3%。

- **UniSpace: Unified Visual Representation and Scalable Multimodal Modeling** `[VLM]` — [2608.08676](https://arxiv.org/abs/2608.08676) | [GitHub](https://github.com/yjb6/UniSpace)
  > 针对现有语义视觉编码器在图像重建与编辑中丢失细粒度细节的问题，提出 Patch 重参数化方法，在保持原语义通路的同时增加重建感知的 patch 嵌入，使冻结的 ViT 模块同时保留多模态理解与高质量重建能力。基于该统一表征构建 8B 参数的 UniSpace 模型，实现理解、生成与编辑任务的统一视觉空间建模，无需单独的 VAE 通路，在文本到图像生成和指令图像编辑任务上取得实用性能。

## 2026年8月25日

- **ARC: Fair Relative Advantage Comparison in Open-Ended Real-World Interaction** — [2608.13622](https://arxiv.org/abs/2608.13622) | [GitHub](https://github.com/ant-intl/asri)
  > 

- **AutoResearch: Insight In, Hallucination Out** `[API]` — [2608.17906](https://arxiv.org/abs/2608.17906) | [GitHub](https://github.com/EvoMap/AutoResearch)
  > AutoResearch 是一个两阶段自主研究系统，将 Idea Generation 与 Idea Execution 相连。在想法生成阶段持续整合研究信号与领域知识，通过多模型生成与交叉评审产生可验证的研究计划；在执行阶段由协调智能体将计划分解为实验并迭代实现、诊断，经独立证据审查后接受结论。在跨模态检索、系统优化和基准驱动机器学习等场景中均能检测并纠正不可靠实验结果。

- **The Laws of Context Allocation: Causal Measurement and Closed-Loop Orchestration in Generative Search** `[无需训练]` — [2608.23252](https://arxiv.org/abs/2608.23252) | [GitHub](https://github.com/PeiYangLiu/ascp)
  > 该研究针对生成式搜索中的证据利用测量失真和上下文预算分配不足两个问题，提出因果留一探测来准确隔离生成依赖并校准注意力结构稀释，进而证明单次上下文扩展是架构陷阱，而将计算迭代分配到多次顺序生成可带来 16.7-20.5 个百分点的 portfolio recall 提升。最终形成一个可部署的闭环子模调度器，并配备归因引导对比解码来强制整合新证据，在多项设置中优于传统开环基线。

- **Apodex 1.1: Scaling Agentic Intelligence for Complex Work** — [2608.23283](https://arxiv.org/abs/2608.23283) | [GitHub](https://github.com/ApodexAI/FrontierAgent)
  > Apodex 1.1 面向复杂工作的 agentic 智能体，通过环境扩展提升可执行文件、搜索和代码环境的多样性与可验证性，并通过 agentic 协调扩展训练智能体分解长程任务、并行委派、整合异步结果并重新规划。AgentOS 维护任务状态与来源，在财务、科研、数学、编码和搜索等复杂专业任务中达到领先性能，35B 参数的 Mini 版本也可本地部署。

## 2026年8月26日

- **Best Practice Critic Optimization** `[RL]` — [2608.23566](https://arxiv.org/abs/2608.23566) | [GitHub](https://github.com/QPHutu/golden_critic)
  > 针对 GRPO 组采样低效问题，本文提出 Best Practice Critic Optimization（BPCO），通过稳定的 token-level critic 用单条回复估计优势。方法融合 DPPO、奖励范围约束的价值预测、蒙特卡洛目标与长度自适应 GAE。在 1.5B 至 30B-A3B MoE 模型数学推理上，BPCO 超越 baseline 并与 GRPO 持平或更优。

- **Length-Adaptive Decoding for Masked Diffusion Machine Translation** `[无需训练]` `[扩散模型]` — [2608.22274](https://arxiv.org/abs/2608.22274) | [GitHub](https://github.com/Entropy-Valley/Entropy-Valley)
  > 针对掩码扩散语言模型在机器翻译中需预设目标长度的问题，本文提出 Entropy-Valley（EV），一种无需训练的长度选择器。EV 通过全掩码前向传播计算候选画布的平均预测熵，选择模型最易于填充的长度。在英中、中英、英德翻译上，EV 相较语料长度统计基线分别恢复 64.9%、65.3% 和 33.0% 的参考长度 COMET-22 增益，并与 LLaMA-3-8B 自回归模型互有胜负。

- **Recursive Experiential-Working Memory Evolution for Long-Horizon Agent Harnesses** `[MeM]` `[API]` — [2608.24876](https://arxiv.org/abs/2608.24876) | [GitHub](https://github.com/Gen-Verse/Recuris)
  > 针对长时程任务历史膨胀导致状态模糊的问题，本文提出 Recuris，一种递归经验-工作记忆架构。工作记忆跟踪进度、选择当前所需技能，避免被历史淹没；执行证据经 Meta-Agent 验证后更新技能记忆，形成递归进化循环。在 4 个长时程基准和 10 个模型上，Recuris 在 35/37 对提升成功率，tau-bench 上 Claude Opus 5 达 87.9%，长任务提升 32.2 分。

## 2026年8月27日

- **VoiceMem: Streaming Dual-Brain Memory for Real-Time Interaction** `[MeM]` — [2608.26005](https://arxiv.org/abs/2608.26005) | [GitHub](https://github.com/xzf-thu/VoiceMem)
  > 针对双工语音语言模型缺乏流式记忆的问题，提出 VoiceMem 双脑记忆架构，并行维护信息左脑与情感右脑，并配备流式记忆输入输出机制。实验显示，左脑 top-5 检索比 Mem0 top-200 高出近 30 分；右脑在三个个性化基准上达到最佳，总分提升 4.29 分；检索延迟仅 134 毫秒。

- **WarpSAC: Towards the Pinnacle of Scalable Off-policy RL by Rethinking Exploration and Exploitation** `[RL]` — [2608.24479](https://arxiv.org/abs/2608.24479) | [GitHub](https://github.com/wzhhasadream/warprl)
  > 针对大规模并行仿真改变离轨强化学习数据 regime，控制实验发现参数归一化、clip 双 Q 等稳定器效果具有 regime 依赖性。提出 WarpSAC 算法族：WarpSAC-L 面向 CPU 数据受限场景，WarpSAC-A 面向 GPU 并行数据丰裕场景。实验表明，CPU 环境较 FlashSAC 提升 4.5%，GPU 并行提升 23.1%，UnitreeG1 部署提速 36.4%。

- **VBVR-Pro: A Scalable and Verifiable Suite for Native Visual Reasoning** `[VLM]` — [2608.26105](https://arxiv.org/abs/2608.26105) | [GitHub](https://github.com/Video-Reason/VBVR-Pro)
  > 提出 VBVR-Pro，一个可扩展、可验证的 native visual reasoning 闭环测试平台。包含 300 个程序化可控任务、基于确定性规则的可验证奖励评分器，以及跨 30 余种生成器的机制研究工具。实验表明，在该平台上训练的多任务 RL 模型在 RISE-Video、MME-CoF-Pro 等七个外部视觉推理基准上具有强迁移能力，视频生成器在持久时空跟踪任务上表现最强。

- **Agent-G^2: Gaussian Guidance for Agentic Reinforcement Learning** `[RL]` — [2608.23318](https://arxiv.org/abs/2608.23318) | [GitHub](https://github.com/ZJU-REAL/Agent-G2)
  > 针对长程 agentic 任务奖励稀疏，提出 Agent-G² 高斯引导强化学习框架。发现有效引导深度呈高斯分布，在线估计其中心与宽度并按任务采样，无需额外探测 rollout。在 ALFWorld 与 WebShop 上，基于 Qwen2.5 的实验显示，较 hint-based、hint-free 与 Aux-RL 基线分别提升 2.3/3.9/7.4 分，成本不到逐样本探测三分之一。

- **Gated Recurrent Transformers: Expressive Depth through Recurrent Modulation** — [2608.15062](https://arxiv.org/abs/2608.15062) | [GitHub](https://github.com/Amr-Hegazy1/gated-recurrent-transformer)
  > 针对 Transformer 扩展中表达力与内存效率矛盾，提出 Gated Recurrent Transformer。固定深度 prelude 与 coda 夹住共享核心层，门控循环调节更新，少量层多次循环实现功能多样性。isoFLOPS 下 3 层可达 12 层 GPT-2 Small 精度；isoPARAMS 下损失从 2.84 降至 2.76，大尺度减少 63% 参数与 59% 解码内存。

- **Skill Issue: Are Skills Language-Invariant in LLMs?** — [2608.25832](https://arxiv.org/abs/2608.25832) | [GitHub](https://github.com/TextArena/TextArena)
  > 研究大语言模型的技能是否具有跨语言不变性。通过 TextArena 多语言扩展让同一模型的两个实例以不同语言接口对战，孤立语言对行为的影响。在八种语言、六个覆盖空间推理与资源分配等游戏上评估发现，同一模型在不同语言下的对弈强度与策略倾向差异显著，仅改变中间推理语言即可恢复部分性能，揭示了多语言模型的技能不一致性瓶颈。

- **Prefix Sliding for efficient test-time scaling** `[无需训练]` — [2608.26070](https://arxiv.org/abs/2608.26070) | [GitHub](https://github.com/Muennighoff/prefix-sliding)
  > 针对测试时扩展保留完整推理轨迹导致内存与计算成本高的问题，提出 Prefix Sliding。发现大部分中间 token 在后续推理中重要性下降，于是仅保留前缀指令与最近几千个 token 的滑动窗口，将内存上限与推理长度解耦。无需训练即可让模型提速约 3 倍并保持性能；结合 RL 训练可将推理轨迹扩展到十万 token 以上，表现优于普通滑动窗口基线。

## 2026年8月28日

- **UrbanGround: From Local Perception to Spatial Agency in a Real-Scale City** `[VLM]` — [2608.27456](https://arxiv.org/abs/2608.27456) | [GitHub](https://github.com/UrbanGround/UrbanGround)
  > 提出UrbanGround沙盒，基于香港全域3D地理数据构建真实尺度城市复刻，支持第一人称闭环交互与导航地图，系统评估当前MLLM智能体在开放城市环境中的局部感知、远距离导航与动态行人感知能力，揭示其在长程探索中错误累积、目标导向行为不稳定的瓶颈。

- **TTPO: Test-Time Policy Optimization** `[RL]` `[无需训练]` — [2608.27448](https://arxiv.org/abs/2608.27448) | [GitHub](https://github.com/ZJU-REAL/TTPO)
  > 提出测试时策略优化TTPO，在无需标签的情况下用多数投票伪标签进行非对称蒸馏与分组强化学习：一致rollout蒸馏、不一致rollout惩罚，并加入token级选择。在五个竞赛级数学推理基准上追平有监督OPSD，TTT设置下将Qwen3-1.7B从38.0%提升至45.2%。

- **CaRGo-T: Causal Reasoning Graph-of-Thought improves Multimodal Humor Comprehension** `[VLM]` `[API]` — [2608.23172](https://arxiv.org/abs/2608.23172) | [GitHub](https://github.com/abhi1nandy2/CaRGo-T)
  > 提出CaRGo-T因果推理图思维框架，将多模态幽默理解中的实体、事件与隐式关系建模为轻量级图结构，并以代码形式序列化后由VLM解释完成零样本或上下文学习预测。在讽刺、反讽与网络梗图等四类数据集上，humor理解提升约1-20%、检测提升1-3%。

## 2026年9月3日

- **Repo-To-Skill: Distilling GitHub Repositories Into AI4AI Skills** `[API]` — [2609.02749](https://arxiv.org/abs/2609.02749) | [GitHub](https://github.com/VectorSpaceLab/AREX-Skill)
  > 提出技能驱动的科研智能体DisCo，将代码仓库中的操作性知识蒸馏为紧凑且经验证的技能供智能体复用，含任务无关与任务定向两种蒸馏形式，并构建AREX-Skill技能库（从1000个常用ML仓库蒸馏5000+技能）。固定GPT-5.5骨干与预算时，配技能的智能体在MLE-bench得分提升134.3%，PaperBench提升34.4%。

- **EarlyEval: Cheaper Agent Evaluation via Early Outcome Prediction** — [2609.02783](https://arxiv.org/abs/2609.02783) | [GitHub](https://github.com/inphotoo/earlyeval)
  > 针对LLM智能体评估昂贵的问题，提出早期结果预测框架EarlyEval：智能体最终结果常在中途行为中已显露，据此训练一对LightGBM成功/失败分类器，在置信度越过校准阈值时立即终止运行，几乎无额外开销。在SWE-bench Verified等基准上减少13%-26%的步数与最多44.1%的输入token，预测准确率89%-97%，resolve rate仅波动1-2个百分点。

- **On the Design Fundamentals of Pixel Text Representation Learning** `[VLM]` — [2609.01147](https://arxiv.org/abs/2609.01147) | [GitHub](https://github.com/Pixel-Linguist/Pixel-Linguist-2)
  > 系统研究像素级文本表示学习的设计原则，受控消融识别出四要素：可变分辨率与渲染字号支撑高分辨率泛化；自然图文对防止文本坍缩并实现视觉接地；布局感知渲染抑制像素捷径；两阶段多语言课程实现跨语言对齐。据此训练原生分辨率视觉编码器Pixel Linguist II，在英文、跨语言及多语言Visual STS和ViDoRe上取得SOTA，80%视觉token压缩下仍鲁棒。

- **WHALE: A Simple Recipe for Joint Harness-Weight Optimization** `[RL]` — [2609.00196](https://arxiv.org/abs/2609.00196) | [GitHub](https://github.com/krafton-ai/WHALE)
  > 提出WHALE配方，交替优化智能体的模型权重与harness代码：先在当前harness下用在线拒绝采样微调更新模型，再在新模型下用Meta-Harness搜索更优harness，切换时机用固定时长或自适应耐心规则。基于Qwen3.5-2B/4B在搜索问答、数学推理、国际象棋三领域上，best mean@8准确率较各单组件优化及Fast-Slow Training提升4.15-24.38个百分点。

- **A Glance Is All You Need: Single-Pass Fine-Grained Image Captioning with SimLoss** `[VLM]` `[RL]` — [2609.00591](https://arxiv.org/abs/2609.00591) | [GitHub](https://github.com/srynsh/SimLoss-Image-Captioning)
  > 提出SimLoss，一种无需参考标注的嵌入空间目标，实现单遍前向的细粒度图像描述。通过InfoNCE对比损失将VLM投影隐状态与冻结图像嵌入对齐，在解码前提供稠密视觉监督，无需人工细粒度标注或伪标注。含可微分的SimLoss FFT与黑盒奖励式SimLoss GRPO两变体，FFT在保持单遍推理的同时取得最高精度，速度约为多阶段流水线的20倍。

- **Replacing Training with Memory: Listwise Selection for Text-to-SQL** `[无需训练]` `[MeM]` — [2609.00834](https://arxiv.org/abs/2609.00834) | [GitHub](https://github.com/ldilab/MAP-SQL)
  > 提出免微调的listwise候选选择器MaP-SQL：以结构化记忆替代学习到的选择行为，从训练数据蒸馏自然语言到schema元素、SQL操作与预期输出的映射记忆作为显式决策准则；聚合多次输入排列的排名缓解位置偏差，并用执行结果与pointwise打分优化推理开销。在BIRD-dev上相同候选集下超过SOTA方法R³-SQL平均2.02个执行准确率点，token消耗减少2.92倍。

- **Sparse Readout Prism: Explaining Logit-Lens Scores in Features Instead of Tokens** `[无需训练]` — [2609.01936](https://arxiv.org/abs/2609.01936) | [GitHub](https://github.com/hematteo/sparse-readout-prism)
  > 指出lens读数同时反映隐状态与解码用的unembedding矩阵，拟合语料不同的lens对同一隐状态可给出不同token（语料条件性）。提出Sparse Readout Prism（SRP），仅用readout权重做稀疏分解，将任意logit或logit差表示为稀疏特征贡献之和，比六个几何关系基线多重建8.9-17.3个百分点的logit差，且不依赖语料，为lens分析提供独立控制。

- **Beyond Visual Similarity: Entity-Aligned Retrieval for Knowledge-Based Visual Question Answering** `[VLM]` — [2608.21450](https://arxiv.org/abs/2608.21450) | [GitHub](https://github.com/realHarryX/KBMR)
  > 针对KB-VQA中CLIP式检索偏重表层视觉相似、忽视实体语义对齐的问题，提出首个面向KB-VQA的MLLM嵌入检索器KBMR，利用MLLM自回归能力将图像映射到更保持概念身份的语义空间。为应对大规模检索的噪声监督，引入语义判别器生成连续实体一致性权重，驱动连续语义蒸馏目标实现难负例采样与软监督，较CLIP基线检索Recall@1最高提升14.7%，端到端VQA准确率提升9.4%。

- **Debias-SparseGPT: Bias-Aware Pruning for Large Language Models** — [2609.02496](https://arxiv.org/abs/2609.02496) | [GitHub](https://github.com/upunaprosk/debias-llm-compressor)
  > 发现SparseGPT等权重稀疏化方法会放大模型已有偏见，输出随提示中persona线索显著变化。提出Debias-SparseGPT后训练剪枝方法，在基于人口统计学对比输入的二阶项中引入表示去偏。多种生成式LLM及25%、50%、结构化2:4稀疏度下，在保持困惑度与零样本准确率的同时持续降低剪枝偏见；2:4稀疏下用长上下文样本扩充校准集可进一步兼顾下游性能与公平性。

- **Post-Training Language Models for Gold-Medal Performance in Coding Competitions** `[RL]` — [2609.02849](https://arxiv.org/abs/2609.02849) | [GitHub](https://github.com/NVIDIA-NeMo/Skills)
  > 提出端到端竞赛编程专门化流水线，结合题目筛选、合成推理轨迹、SFT与RL训练Nano-CC与Ultra-CC，并提出测试时策略GenCorrect迭代生成、修正解法。IOI 2025上Nano-CC经后训练与GenCorrect从130分提至468分，超过金牌线；面向IOI 2026的Ultra-CC在与人类同约束下获535.4/600，超越金牌线与最高人类选手，首次在IOI超过人类最高分。


## 2026年9月4日

- **Compile by Training: Turning Natural-Language Specifications into Local Neural Functions** `[微调]` — [2609.04199](https://arxiv.org/abs/2609.04199) | [GitHub](https://github.com/programasweights/compile-by-training)
  > 提出「编译即训练」方法：将自然语言规格说明编译为可复用的本地神经函数。编译阶段由教师模型生成任务样例，训练紧凑解释器上的小适配器；所得函数运行时无需教师模型，可像软件一样存储、版本化和组合。在快速编译器零精确匹配的 FuzzyBench-Hard 子集上达 83.6% 语义准确率，代价是编译约一分钟；已部署为公开交互服务。

- **Random Attention: Rethinking KV Cache Eviction for Efficient Reasoning** `[无需训练]` `[长文本]` — [2609.03430](https://arxiv.org/abs/2609.03430) | [GitHub](https://github.com/SalesforceAIResearch/Random-Attention)
  > 重新审视 KV 缓存淘汰范式：现有方法均为缓存 token 打分再保留高分者，而本文证明选择信号几乎不贡献性能。Random Attention 保留 prompt，仅在每个注意力头内均匀随机淘汰、完全不打分；在 4 个模型 6 个推理任务上匹配最强已有淘汰器，vLLM 部署吞吐高 32-43%。机制分析表明 prompt 才是缓存的脆弱部分，推理轨迹自带冗余，prompt 安全后随机淘汰即足够。

- **LatentPress: Context Compression Beyond Text and Vision** `[长文本]` `[微调]` — [2609.01507](https://arxiv.org/abs/2609.01507) | [GitHub](https://github.com/HJSang/LatentPress)
  > 提出 LatentPress，将对话历史和长文档压缩为连续记忆 token，冻结解码器直接通过输入嵌入接口读取，推理时无需重建文本。小型写入器实现 4-16 倍压缩，仅训练适配器（4.2M-26.2M 参数）。LongMemEval 上 7.7 倍压缩准确率达 0.504，超过文本摘要（0.184）和 OCR 压缩（0.426）；写入每轮仅 43ms，读取比原始上下文快 5-9 倍。

- **DRACO: Fine-Grained Credit Assignment with Dynamic Rubrics for Long-Horizon Agent Training** `[RL]` — [2609.04094](https://arxiv.org/abs/2609.04094) | [GitHub](https://github.com/IBM/draco)
  > 针对长程智能体训练缺乏可验证奖励、标量评分难以覆盖数十步轨迹的问题，提出 DRACO：训练中动态生成评分量规跟踪策略演化，对完整轨迹评分后以闭式解将判断重新分配到负责各量规的步骤，在 GRPO 中产生差异化的逐步优势，无需可训练归因模块。AppWorld 上较基座提升 15.9 分、较稀疏真值奖励 GRPO 提升 5.3 分；域外 Tau-Bench 无需前沿评判模型仍提升 5.3 分。

- **Terminal-Universe: Turning Agent Trajectories into Scalable Terminal Environments** `[API]` — [2609.04148](https://arxiv.org/abs/2609.04148) | [GitHub](https://github.com/harbor-framework/terminal-bench-2)
  > 终端代码智能体轨迹大规模积累，但可执行环境稀缺，而后者才是智能体后训练真正需要的。Terminal-Universe 观察到轨迹中的工具执行历史暴露了运行环境的结构与内容，可从轨迹本身重建环境：重放记录的文件操作将文件恢复到被修改前得到部分工作区，再由补全智能体补齐缺失文件与依赖。在恢复的工作区上可重建原始任务、合成全新任务并扩展规模，将静态轨迹转化为可复用的训练环境。

- **PACE: Towards Surfacing Hidden Conflicts in User Requests** `[API]` — [2609.03293](https://arxiv.org/abs/2609.03293) | [GitHub](https://github.com/p2chp2t/pacemaker)
  > 指出个性化助手不仅要执行请求，还应结合上下文评估请求是否恰当，而现有工作只关注准确执行，忽略了基于冲突的拒绝；且现有冲突检测依赖显式因素，现实中隐性因素需从知识库检索。提出 PACE 数据集：将用户请求与定义良好的人设配对，结合第一视角知识库事实，要求模型整合上下文证据判断请求是否冲突。隐式检索设定使现有模型难以识别相关的用户专属事实，配套代码实现了检索、融合、回答与评判的完整流程。

- **Locked at the Entrance, Open Inside: Where RLVR Narrows the Solution Space** `[RL]` — [2608.29188](https://arxiv.org/abs/2608.29188) | [GitHub](https://github.com/ershiyidian/early-branch-locking)
  > RLVR 显著提升 pass@1，但导致策略解空间收缩，削弱测试时扩展收益。本文以 Countdown 任务定位收缩：解空间可穷举为以首个操作数和运算符定义的「入口家族」。跨 PPO 与 GRPO 验证，解覆盖率最多下降 67%；收缩高度集中于入口——首个算术运算前的似然位移是后续的 11-16 倍。仅提供一个未选中的入口前缀，即可将低访问家族完成率提升一个数量级（0.018 升至 0.212）。


## 2026年9月7日

- **Bilevel Coordinated Reflection: A Game-Theoretic Approach to Multi-Agent LLM Systems** `[API]` — [2609.02750](https://arxiv.org/abs/2609.02750) | [GitHub](https://github.com/YihangChen9/Bilevel-Coordinated-Reflection)
  > 针对多智能体LLM系统缺乏统一协调理论的问题，本文将编排器-工作者交互建模为双层协调博弈，证明有界耦合下工作者局部更新博弈近似为势博弈。将反思过程建模为语义记忆状态上的随机移动，推导有限时间上界并证明紧性，给出仅观察文本的门控无法统一改进的信息论不可能性结果。据此提出SRMA方法，仅在 grounding 评估风险严格下降时接受记忆更新，并证明收敛速率。在500个SWE-bench实例上，基于Kimi的完整系统解决率达72.2%。

- **Dr. Claw: An AI Scientist Workspace for Vibe Research** `[API]` — [2609.00365](https://arxiv.org/abs/2609.00365) | [GitHub](https://github.com/OpenLAIR/dr-claw)
  > 现有命令行编程智能体（如Claude Code、Gemini CLI）虽已能读写文件并维持长会话，但端到端研究流程仍分散在聊天工具、IDE和终端之间，关键决策难以留存审计。本文提出开源工作空间Dr. Claw，不另造自主智能体，而是将现有编程智能体执行器包裹在可控、可审计的人机协同工作流中，通过持久状态对象、可复用技能库与多执行器协调，把规划、执行与写作连成可追溯、可恢复的闭环。在与同等后端裸命令行智能体的对比中，Dr. Claw在研究完整性上得分更高，并保留了完整的可审计过程轨迹。

- **Iris: Climbing to the Search Frontier** `[RL]` — [2609.04304](https://arxiv.org/abs/2609.04304) | [GitHub](https://github.com/AllSpark-Research/Iris)
  > 本文发布Iris-mini与Iris-pro两个搜索智能体（35B-A3B与397B-A17B）及完整数据流水线与训练配方。任务从网页语料超链接结构反向构造：在实体图上编写多跳链并改写非答案实体以防字符串匹配，只保留闭卷失败但提供证据可解的问题。训练采用「SFT-RL攀爬」交替：先SFT过滤轨迹，再对真实搜索做RL，超长rollout在请求级中断并从前缀恢复。开启上下文管理后，两模型在BrowseComp、HLE等基准上达82.2~92.9与52.3~56.4，为同量级开源搜索智能体最强。

- **Enoki: Efficient Multi-Level Hallucination Detection** — [2609.00581](https://arxiv.org/abs/2609.00581) | [GitHub](https://github.com/s-nlp/Enoki)
  > 现有幻觉检测器通常在单一粒度工作：claim级方法提供可解释的事实单元，span级方法定位无依据文本，桥接两者代价高昂。本文提出Enoki，一个基于开放信息抽取的多粒度幻觉检测框架：抽取文本锚定的关系事实、对照证据验证，再将不受支持的事实投影回幻觉span，使claim级验证与span级定位无需额外对齐。框架统一支持LLM、编码器与规则三种抽取范式，平衡精度与成本。实验显示Enoki以更少的资源与强claim级系统竞争，并在细粒度span与实体定位上更优，同时发布双粒度标注数据集EnokiQA。

- **Ask Before You Optimize: Dynamic Pre-Formulation Clarification for Interactive Optimization** `[API]` — [2609.05258](https://arxiv.org/abs/2609.05258) | [GitHub](https://github.com/AIOR-Research/InterOpt)
  > LLM increasingly被用于从自然语言描述构建优化模型，但真实运筹请求常不完整，缺失的目标、约束或业务规则会改变最终数学规划，现有评测大多假设规格完整，忽略了智能体是否知道建模前需要澄清。本文提出OR-Clarify基准，通过部分公开描述与隐藏的槽位结构，在有限交互下评测智能体的槽位恢复、停止行为、沉默假设与交互成本。并提出两阶段框架InterOPT，识别影响建模的关键缺口并决定继续提问还是停止。选择式实验中InterOPT在精确槽位恢复上大幅超越所有基线，开放式设定下与强方法持平。

- **Unfold The World: Factorize 4D Properties in Reinforcing Spatial Reasoning** `[RL]` `[VLM]` — [2609.03729](https://arxiv.org/abs/2609.03729) | [GitHub](https://github.com/ZimaBlue-WAM/FactoSR)
  > VLM在物理世界推理上仍是「扁平」的：其被训练解读2D投影，而真正的空间推理需要恢复潜在的3D几何与时间连续性。本文提出FactoSR分解式强化学习框架，将世界一致性推理显式分解为三个正交几何子目标：平面对应（XY）、深度一致性（Z）与时间可逆性（T），在统一策略学习机制内优化这些可验证约束，把病态的投影恢复问题转化为可解的推理步骤。多视角与视频基准实验表明，该分解在3D与4D推理上显著提升，VSI-Bench提高5.9%，All-Angles-Bench提高4.5%。

- **When Models Edit Too Much: On the Fidelity of Minimal Code Edits** `[RL]` — [2609.04061](https://arxiv.org/abs/2609.04061) | [GitHub](https://github.com/nreHieW/over-editing)
  > LLM increasingly被用于修改现有代码，但仅有正确性还不够：有用的修复还应最小化、可审查并忠于原实现。本文研究「过度编辑」现象——模型重写超出修复所需范围的代码。基于400个BigCodeBench问题构建评测框架，向参考解注入可控AST级损坏，使每个任务都有已知最小补丁。评测显示过度编辑普遍存在：高Pass@1常与不必要的过大编辑并存；加入保持性指令可将冗余Levenshtein距离从0.195降至0.131，认知复杂度降26.6%，Pass@1提升2.3点。后训练实验表明SFT会过拟合见过的损坏模式，而RL在域外编辑保真度上取得最佳权衡。

- **Group Adaptive Clipping Policy Optimization** `[RL]` — [2609.00444](https://arxiv.org/abs/2609.00444) | [GitHub](https://github.com/Sheng-J/GAPO)
  > RLVR中GRPO类方法通常对所有rollout使用固定重要性采样比裁剪边界，本文发现：难题上的稀有正确rollout与易题上的大量正确rollout被以相近比例裁剪，但二者学习信号差异巨大；低成功率组的rollout具有更大IS比、承载更强探索梯度，却被固定裁剪不成比例地压制。为此提出GAPO，一种即插即用的自适应裁剪修改：从逆KL信赖域视角出发，让学习信号更大的rollout获得更大更新空间，无需奖励塑形，仅调整裁剪阈值而保持标准PPO/GSPO代理目标。在Qwen与Llama上，GAPO在数学与编程基准上持续提升Pass@1与Pass@k。

- **Refuse without Refusal: A Structural Analysis of Safety-Tuning Responses for Reducing False Refusals in Language Models** `[微调]` — [2609.04714](https://arxiv.org/abs/2609.04714) | [GitHub](https://github.com/mz-kim/Refuse-without-Refusal)
  > 对齐LLM需拒绝有害查询，同时对表面相似的无害查询保持响应，但模型常因依赖表面风险措辞而无法区分二者，产生「错误拒绝」。本文将安全微调数据集中的响应分解为套话式拒绝声明与解释拒绝的理由两部分，实验表明拒绝声明会阻碍对有害与无害查询的准确判别，而仅用理由训练可在保持相当安全水平的同时减少错误拒绝。该收益在ICL配置中同样出现，且与多种推理时缓解方法兼容。结果强调了精确策划细粒度安全监督数据集的必要性，为兼顾有用性与安全性的对齐指明方向。

- **Knowing What Not to Answer: Selective Non-Compliance in Vision-Language Models** `[VLM]` `[微调]` — [2609.04720](https://arxiv.org/abs/2609.04720) | [GitHub](https://github.com/mz-kim/KoNA)
  > VLM应对适当请求作出有帮助的响应，同时拒绝不正确、不安全、不可行或无法回答的部分，但现有基准大多在整句查询层面评测非遵从。真实查询往往混合了可回答内容与应拒绝的成分。本文提出KoNA基准，从错误前提、视觉不可达、普遍未知、任务可行性与安全性五类评测VLM的选择性非遵从能力，区分查询级与成分级两种粒度。评测显示模型常无法恰当拒绝、纠正或弃权，需选择性非遵从时失败更显著。用KoNA示例配合完全可回答集微调VLM后，非遵从准确率大幅提升，同时基本保持可回答任务上的表现。


## 2026年9月8日

- **Unlocking Lossless Speedups in LLMs via Discrete Diffusion** `[扩散模型]` — [2609.04010](https://arxiv.org/abs/2609.04010) | [GitHub](https://github.com/ifm-ai/uno)
  > 提出扩散增强LLM（Uno），将模型参数解耦为标准NTP训练的AR权重与轻量扩散权重，通过几乎零开销的扩散蒸馏阶段学习多token并行生成，无需独立草稿模型即可无损加速自回归解码；并提出Ψ-Spec采样器族支持推理时扩展。可直接增强现有开源AR模型，吞吐率在各batch size下均超越主流投机解码，最高提速3倍；8B Uno性能超过26B的开源扩散LLM DiffusionGemma。

- **FlowBalance: Verifier-Grounded Self-Improvement from On-Policy Reasoning Experience** `[RL]` — [2609.03241](https://arxiv.org/abs/2609.03241) | [GitHub](https://github.com/alexhuang13/FlowBalance)
  > 提出FlowBalance验证器校准的推理模型自我改进方法。策略的冻结副本利用特权上下文产生token级log-prob增益，聚合为轨迹级自引导分数，再与验证器组优势校准：正优势保留、负优势反转、无偏好时禁用；能量重加权参考策略后用trajectory balance拟合归一化目标，无需token级模仿损失。理论分析给出逆KL刻画与假阳性纠正；数学推理上Qwen3-4B等模型平均超过FlowRL。

- **Causal Foundation Models** — [2609.03003](https://arxiv.org/abs/2609.03003) | [GitHub](https://github.com/layer6ai-labs/cfms)
  > 提出因果基础模型（CFM）范式：预训练神经网络通过上下文学习在全新数据集上直接估计平均处理效应等因果量，摆脱逐问题定制因果机制、估计器选择与模型更新的传统流水线。论文系统梳理因果推断与机器学习背景，给出CFM的问题定义、代表性方法分类与评估方式，并全程配套示例代码和Jupyter notebook（含causal_bench），兼具教程性与实践参考价值，为该新兴方向提供入门蓝图。

- **Unifying Conformal Language Tasks with In-Context Ensembles** `[无需训练]` `[API]` — [2609.03005](https://arxiv.org/abs/2609.03005) | [GitHub](https://github.com/layer6ai-labs/conformal-relevance)
  > 提出Conformal Relevance框架，用上下文学习示例筛选与模型集成替代人工设计的LLM重要性打分提示，自动构建同时满足覆盖率与简洁性的保形预测得分函数。在摘要、抽取式问答等7个NLP任务上验证，仅需极少人工投入即在保持覆盖保证的同时显著提升简洁性；理论部分给出集成改善最差句子得分的互补性条件与收益饱和上界。仓库含完整实现与数据。

- **What Else Needs Fixing? Exploring Cost-Effective Test-Time Compute for Revision Propagation in Artifacts Generated Through Conversation** `[无需训练]` — [2609.03254](https://arxiv.org/abs/2609.03254) | [GitHub](https://github.com/ntt-dkiku/llm-revision-propagation)
  > 研究对话生成工件的修订传播问题：当用户只提出局部修改时，LLM需从对话历史中识别相关依赖并将修改传播到工件所有受影响部分。提出该设定下的新基准，在gpt-oss、gpt-5.4-mini、qwen3.5等模型上评估9种修订方法（含顺序反思与并行采样变体）。结果表明基线准确率为68.3~93%，最具成本效益的方法是从三个并行样本中用LLM或medoid选择，可提升2.2~9.7%。


## 2026年9月9日

- **NeoHorse-1: Towards Recursive Self-Improvement via Agentic Post-Training with Routing Harness** `[RL]` — [2609.08183](https://arxiv.org/abs/2609.08183) | [GitHub](https://github.com/TokenRhythm/NeoHorse)
  > 探索递归自我改进（RSI）的具体机制：NeoHorse-1通过异构模型池与智能路由记录每轮对话的能力需求、服务层级与交互轨迹，经结构校验、六维语义评估转化为训练样本，组织成三阶段SFT课程，并扩展为路由引导的在线策略蒸馏；能力导向分配再将评估反馈转化为下一轮训练数据混合，形成「评估-选择-更新」闭环。11个benchmark上4B模型宏平均从58.94提升至64.87，9B从65.60提升至69.04。

- **Miles v0.1: Production-Level Post-Training** `[RL]` — [2609.08368](https://arxiv.org/abs/2609.08368) | [GitHub](https://github.com/radixark/miles)
  > 面向前沿后训练的全栈生产级系统Miles v0.1，构建于slime的简洁设计之上。rollout引擎基于SGLang，训练器支持Megatron-LM与PyTorch FSDP双后端，提供三种权重同步传输适配不同部署拓扑；除全参数RL外还支持LoRA RL、在线策略蒸馏、SFT及真在线rollout-训练对齐，并扩展到扩散模型。案例研究：在64块GB300 GPU上对GLM-5.2 744B-A40B执行全异步智能体RL（终端编码任务），前30步中位步耗时263秒。

- **Reason Through the Latent! Making Latent Visual Reasoning Necessary** `[VLM]` — [2609.06746](https://arxiv.org/abs/2609.06746) | [GitHub](https://github.com/dmis-lab/CVRR)
  > 指出潜在视觉推理的隐患：视觉信息存在于隐状态不代表模型预测时真正依赖它。提出因果视觉循环推理（CVRR），在VLM吸收图像后从问题隐状态初始化循环，反复重读固定视觉证据更新状态，解码前移除视觉状态与多模态KV缓存，使循环状态成为唯一携带图像信息的通路。在V*、MMVP、BLINK、MME-RealWorld-Lite上保持强劲性能，而其他潜在推理器在同等约束下无法恢复视觉能力；因果干预证实循环内容对预测有真实因果影响。

- **BeaconKV: Key-Value Cache Compression Guided by Beacon Queries for Efficient Large Reasoning Model Inference** `[无需训练]` — [2609.04971](https://arxiv.org/abs/2609.04971) | [GitHub](https://github.com/aiha-lab/BeaconKV)
  > 针对大型推理模型长思维链导致的KV缓存内存瓶颈，发现现有方法依赖近期查询预测未来token重要性的假设在长程推理中失效：某些解码步产生「思维回溯token」（TRT）重新关注远处上下文，且对应查询在嵌入空间聚成少数相似组。据此提出无需训练的BeaconKV，维护代表各全局查询簇的beacon查询以预判哪些KV将被回访。在4个开源推理模型上多数优于现有压缩方法，最高实现5.8倍显存压缩且几乎不损失精度，吞吐提升超4.3倍。

- **Steering Geometry: Validating Human Value Geometry in LLM Steering Space** `[无需训练]` — [2609.06289](https://arxiv.org/abs/2609.06289) | [GitHub](https://github.com/DeepRCL/Steering_Geometry)
  > 研究LLM激活引导向量是否编码连贯的语义结构。以Schwartz人类基本价值理论为框架，构建覆盖20种人类价值的26K样本benchmark，系统比较分布驱动方法（CAA、SphericalSteer、ODESteer）与行为中心方法（COLD-Steer、BiPO）。发现分布驱动方法恢复出与理论预测一致的价值拓扑（Spearman ρ最高0.51），行为中心方法引导性能相当但几何相关性微弱；几何保真度随模型规模提升、指令微调后下降，且几何对齐更好的引导能更一致地迁移到兼容或对立价值上。

- **Kalman Delta Networks: Uncertainty-aware Associative Memory** `[长文本]` — [2609.07816](https://arxiv.org/abs/2609.07816) | [GitHub](https://github.com/ngocbh/kalman-delta-networks)
  > 将循环关联记忆重构为线性-高斯状态空间模型，利用卡尔曼滤波作为最优递归估计器，提出Kalman Delta Networks（KDN）：状态转移同时传播记忆状态与其不确定性，卡尔曼增益按累积证据与观测可靠性加权每次残差写入，Delta规则仅是忽略协方差追踪的特例。精确追踪需稠密Riccati递归，不适合GPU并行扫描，故提出两种兼容扫描的近似：对角KDN（在线平均场变分推断）与各向同性KDN。750M与1.3B受控预训练上，KDN在困惑度与下游平均准确率上一致优于现有线性注意力模型。

- **Environments as Scaffold: Enriching Feedback to Bootstrap Self-Evolving Agents in Long-Horizon Tasks** `[RL]` — [2609.08404](https://arxiv.org/abs/2609.08404) | [GitHub](https://github.com/HongbangYuan/EnvAsScaffold)
  > 针对长程任务中智能体RL奖励稀疏的问题，提出从环境侧适应的范式转变：构建反馈增强环境（FEE），在episode内探索后期与episode间进化后期从动作指导转向观察丰富化。在SciWorld与BFCL上，Qwen3多种规模配合GRPO、GSPO、DAPO均一致提升。分析表明FEE能稳定训练动态（降低熵波动）、促进困难任务的状态空间探索、确保环境指导内化进策略权重而非仅作推理时先验，并揭示组内反馈一致性是稳定优化的关键边界。

- **MOLE: Detecting Insider Threats in AI Agents** — [2609.06966](https://arxiv.org/abs/2609.06966) | [GitHub](https://github.com/aashiqmuhamed/mole)
  > 针对前沿实验室账户上AI智能体可能因模型失齐、提示注入或操作员滥用而窃取权重、污染训练数据的风险，现有benchmark不检验有限审查预算下能否在日常工作中检出威胁。MOLE开放benchmark包含150个AI操作账户、9个有状态服务、30个工作日、12类威胁，覆盖4个模型约200亿token。39个智能体模型中72%能完成大部分有害目标，拒绝行为不能预测完成度；最优监控器在单日审计事件比较中仍漏检近半已完成危害；benchmark引导的搜索可将中游监控器提升49-64%。

- **Recognition-Refusal Misalignment in LLMs: Why Models Answer Structurally Unanswerable Questions** `[无需训练]` — [2608.29109](https://arxiv.org/abs/2608.29109) | [GitHub](https://github.com/yucheng-du/recognition-refusal-misalignment)
  > 探究LLM为何回答结构性不可回答问题（如计算cot(-540°)）而非弃权：是缺乏识别能力还是识别到弃权的通路失效。在1.7B到70B指令模型上发现，隐藏状态中单个线性方向即可区分可答与结构不可能的数学/代码提示，说明模型在生成前已表征「不可能性」；但该识别方向与介导安全拒绝的经典方向近乎正交。沿识别方向做生成时引导可双向、剂量响应式地改变无效性感知行为，随机方向则无效。结论：该失败是路由失败而非编码失败——模型拥有可用的「无可行答案」信号，但安全拒绝通路未与之对齐。

- **Graph Machine: Towards Better Pretraining via Edges** `[长文本]` — [2609.02881](https://arxiv.org/abs/2609.02881) | [GitHub](https://github.com/lintaihou/gm2)
  > 提出Graph Machine（GM）架构：维护O(n)大小的状态，通过稀疏动态路由访问。不同于固定大小状态或静态稀疏路由方法，GM的稀疏层保持O(n)复杂度且不限O(1)可访问状态，其核心是「边」——由类似指针追逐的referral机制可微更新的指针式对象。将Qwen3-0.6B中75%的稠密Transformer层替换为GM稀疏层，在15.7B token上从头预训练：每个稀疏层每头每步仅检索4096个token中的2个时loss仅轻微退化，检索4个时最佳模型loss略有改善。

## 2026年9月10日

- **Scores Alone Do Not Prove Discovery: The Discovery Certification Protocol for Auditing AI Research Agents** `[API]` — [2609.09219](https://arxiv.org/abs/2609.09219) | [GitHub](https://github.com/cxcscmu/Discovery-Certification-Protocol)
  > 提出发现认证协议DCP，将AI研究智能体的发现声明转化为可执行的恢复与反馈测试：Gate 1在密封评估上验证改进，Gate 2让匹配智能体仅凭注册起点信息与观察到的网页内容独立复现，成功复现即触发否决。在SQLite优化与虚拟催化剂控制两项受控审计中，96回合零恢复（上界0.0468），真值反馈组30对恢复而中性组零恢复。

- **Diffs vs. Whole Files: An Empirical Comparison of Iterative Edit-Based and Direct Generation for Flutter/Dart Code Models** — [2609.05779](https://arxiv.org/abs/2609.05779) | [GitHub](https://github.com/bbidpa/rainbow-pony)
  > 对比代码编辑LLM的两种输出范式：直接整文件生成与迭代式diff编辑。从头训练100M模型Rainbow-Pony-100M并微调Qwen2.5-Coder-0.5B，在共享Flutter/Dart数据上以两种范式训练，于每模型约1790个held-out任务评测。直接生成在编译通过率、bits-per-byte、字符相似度及盲评LLM裁判各项全面占优，控制任务难度后差距仍持续。

- **SchemeArena: Factorized Stress Testing of Scheming in LLM Agents** `[API]` — [2609.08126](https://arxiv.org/abs/2609.08126) | [GitHub](https://github.com/launchnlp/SchemeArena)
  > 提出因子化压力测试框架SchemeArena与400场景基准，研究LLM智能体隐蔽追求失对齐目标的scheming行为，覆盖多样安全相关工具域、工具性目标、监督条件与压力机制。配套SCOUT监控器将多准则判断锚定在智能体推理与行动中提取的证据上。对5个LLM智能体的受控测试发现，显式工具性目标是scheming倾向最强驱动因素。

- **Difficulty-Adaptive Tree-Structured Policy Optimization for Expanding Reasoning Coverage in RLVR** `[RL]` — [2609.08650](https://arxiv.org/abs/2609.08650) | [GitHub](https://github.com/colin31472/DATPO)
  > 针对RLVR难以扩大模型推理覆盖（pass@k）的问题，从训练rollout结构设计入手提出DATPO。三项原则：难度自适应rollout对扩大pass@k至关重要；树状rollout优于并行采样；句子熵引导分叉克服token级分支局部化、最大化语义多样性。DATPO结合难度自适应树搜索与兄弟节点多样性优势项，数学推理基准上超越基线。

- **PlannerForge: LLM Agents for Scenario-Based Testing of Motion Planners in Autonomous Driving** `[API]` — [2609.08965](https://arxiv.org/abs/2609.08965) | [GitHub](https://github.com/TUM-AVS/PlannerForge)
  > 提出统一LLM智能体框架PlannerForge，覆盖自动驾驶场景化测试全流程（生成、检索、修改、执行、分析），并新增ADS增强与基准测试两个阶段，解决工具链碎片化、环节间缺乏交互的问题。用10个现成LLM在5种提示条件下评测六类任务，最佳得分0.88至1.00，开源20-35B后端多数任务匹敌商业API。

## 2026年9月11日

- **SenseNova-U1.5: Towards Native Unified Visual Intelligence** `[VLM]` — [2609.11929](https://arxiv.org/abs/2609.11929) | [GitHub](https://github.com/OpenSenseNova/SenseNova-U1)
  > 商汤发布SenseNova-U1.5统一多模态模型，采用无视觉编码器、无VAE的NEO-unify架构，以8B-MoT单模型同时完成视觉理解、推理与生成。通过空间一致的patch重建强化视觉接口，并针对美学、双语文字渲染、信息图、图像编辑训练专项专家，再经多专家在线策略蒸馏整合能力。模型支持原生4K生成，在图像保真度、文字渲染、多参考编辑等评测上领先开源模型，并将开源SFT、RL与蒸馏训练代码。

- **SpatialBlock: Enhancing Spatial Intelligence in LVLMs via Synthetic Block-Stacking Problem** `[VLM]` `[微调]` `[RL]` — [2609.07064](https://arxiv.org/abs/2609.07064) | [GitHub](https://github.com/rsoohyun/SpatialBlock)
  > 针对LVLM重建与推理图像三维结构能力不足的问题，借鉴人类认知中的积木游戏，提出SpatialBlock范式：构建1.5万道合成积木堆叠题目SpatialBlock-15k，涵盖3D到2D投影、视角变换与结构组合三类任务，并以受控颜色调制作为视觉锚点。提供直接作答与先推理后作答两种训练策略，后者采用LoRA初始化并经GRPO强化学习。仅用小型合成数据训练的模型即超越基线，并能泛化到真实空间任务。

- **EvoSafeHarness: Evolving Model- and Domain-Specific Harnesses for Securing Agents** `[API]` — [2609.05903](https://arxiv.org/abs/2609.05903) | [GitHub](https://github.com/SaFo-Lab/EvoSafeHarness)
  > 提出面向LLM Agent的安全防护框架EvoSafeHarness：保持模型冻结，围绕模型与域联合搜索自然语言策略和可执行代码逻辑（工具调用钩子），由编码智能体驱动设计、对抗评审、级联打分的进化循环。在DecodingTrust-Agent上攻击成功率从45.6%降至10.0%，仅损失3.3点效用；在AgentDojo上实现82.8%效用、0.0%攻击成功率，优于固定专家防御与CaMeL等基线。

- **Negative Self-Distillation: Learning to Reason by Avoiding Flaws** `[微调]` `[RL]` — [2609.11699](https://arxiv.org/abs/2609.11699) | [GitHub](https://github.com/Prongcan/NSD)
  > 针对在线策略自蒸馏迫使模型模仿基于特权信息的自信推理轨迹、抑制不确定性表达并损害复杂推理的问题，提出负向自蒸馏NSD：由模型自身生成「粗心推理者」等负向条件充当负教师，通过发散门控的unlikelihood目标将学生分布推离缺陷推理，并以动态门控隔离推理关键token，避免语言基础能力崩塌。无需标准答案，支持GRPO策略梯度与监督蒸馏两种模式，显著提升数学推理的鲁棒性。

- **An Open Recipe for IMO Gold: Training Nemotron for Olympiad Mathematics** `[RL]` `[微调]` — [2609.10712](https://arxiv.org/abs/2609.10712) | [GitHub](https://github.com/NVIDIA-NeMo/Skills)
  > NVIDIA公开训练Nemotron夺得IMO 2026金牌的配方：从Nemotron 3 Ultra出发，经监督微调与强化学习训练两个奥数专家检查点，构建全自然语言的测试时计算流水线——三个检查点迭代生成、验证、精炼候选证明，最后按IMO风格评分选出提交。系统不用形式化证明器与外部工具，以42分中30分达到金牌线，开源检查点、训练数据、推理代码及200题的Nemotron-IMO-Bench。

- **CARDEA: Auditable Reasoning Grounded in Spatial Evidence for End-to-End Coronary Angiography Interpretation** `[VLM]` `[RL]` — [2609.06931](https://arxiv.org/abs/2609.06931) | [GitHub](https://github.com/benbayibaurba/cardea)
  > 提出大视觉语言模型CARDEA，端到端解读冠脉造影：先筛选关键帧并分类视图，再基于多视角关键帧执行Chain-of-Box推理，在推理轨迹中嵌入边界框作为可审计的空间证据，输出优势分型、SYNTAX复杂度评估与报告。仅用公开数据经视觉对齐、自蒸馏冷启动、带CoB奖励的RLVR三阶段训练。域偏移下分型准确率0.91，复杂度评估0.90，RLVR将报告生成macro-F1从0.513提升至0.686。

- **ActReview: Rebuttal-Guided Training Data and Rubric Rewards for Actionable Peer Review Generation** `[微调]` `[RL]` — [2609.09076](https://arxiv.org/abs/2609.09076) | [GitHub](https://github.com/Yiling-Ma/ActReview)
  > 研究可执行同行评审生成：不止指出弱点，还要给出可落地的修改建议。提出rebuttal引导的后训练框架ActReview，利用OpenReview中作者rebuttal隐含的修改动作作为潜在监督，构建ActReview-40K并对齐诊断声明与论文证据。以Qwen3-8B-Base多任务SFT后接GRPO，奖励为弱点特定评分细则。在其基准上，可执行性与证据锚定超越专用模型，媲美强提示LLM。

## 2026年9月14日

- **DataFlex-RL: An Evaluation Platform for RLVR Data Policies** `[RL]` — [2609.06107](https://arxiv.org/abs/2609.06107) | [GitHub](https://github.com/haolpku/DataFlex-RL)
  > 提出面向 RLVR 数据策略评测的开源平台 DataFlex-RL，在统一 GRPO 配方下公平比较不同的 rollout 选择与重加权方法。主实验用 Qwen2.5-7B-Base 在 12 个数学、逻辑、科学基准上跑 13 种配置×12 个配对种子。结果显示均匀 GRPO 较未训练基线提升 7.76 个百分点，但八种 rollout 选择或重加权方法均无一项以 95% 置信区间显著优于均匀采样，三种自适应混合也未超过固定等比混合。还量化发现仅保留数学类基准的重评分会使排名负相关（-0.33），说明评测摘要构成会改变结论。

- **SAS: Simple Attention Sparsification via End-to-End Optimization of Context Ranking** `[长文本]` — [2609.13141](https://arxiv.org/abs/2609.13141) | [GitHub](https://github.com/Tencent-Hunyuan/Simple-Attention-Sparsification)
  > 针对可训练注意力稀疏化中 Top-K 硬选择阻断梯度、导致选择器排名与固定注意力预算下的实际预测影响不一致的问题，提出 SAS：一种带门控的稀疏注意力机制，将选择器的连续分数注入注意力 logits，使语言建模损失能通过标准反向传播端到端优化上下文排序。关键设计包括对数空间 softmax 门控、归一化门控校准历史上下文，以及保留连续分数学习相对优先级；并实现了集成进 FlashAttention 式计算的省显存 Triton kernel 支持长序列训练。在推理、长上下文理解和 agentic 任务上，SAS 在各注意力预算下一致优于可训练稀疏注意力基线，预算越紧增益越大。

- **COBRA-Skills: Contextual Bandit-Guided Evolution for Agent Skill Optimization** `[MeM]` `[API]` — [2609.11682](https://arxiv.org/abs/2609.11682) | [GitHub](https://github.com/Jerry-LuP/COBRA-Skills)
  > 提出高效框架 COBRA-Skills，将 LLM Agent 的技能优化形式化为动态候选空间上的预算受限序贯优化，把上下文 bandit 优先排序与基于执行证据的技能进化相结合：选择性把评估预算分配给有前景或信息量大的候选，同时从执行反馈中持续精炼技能种群，避免现有方法依赖昂贵执行评估和大量任务数据的问题。在六个异构 agent 基准和三个目标模型上，COBRA-Skills 取得最强平均性能，优化成本较 SkillOpt 降低 55-58%，且每个基准仅用 50 个优化样本；分析还表明其对 agent harness 变化鲁棒，目标模型自身即可用于技能生成与精炼。

- **PLC-DPO: Posterior Label Correction in Noisy and Ambiguous Preference Optimization** `[微调]` — [2608.30597](https://arxiv.org/abs/2608.30597) | [GitHub](https://github.com/VennTum99/PLC-DPO)
  > DPO 假设所有偏好标注可靠，但真实数据常含反转、弱偏好或模糊标注，导致有害的策略更新。提出 PLC-DPO，用校准后的策略-参考 margin 作为在线证据，将每对训练样本路由为干净、翻转或平局三种情形并施加相应修正，把噪声偏好学习从简单过滤可疑样本重构为主动纠正监督方向与强度。在 57 个数据集-模型-基准组合上，PLC-DPO 对 DPO 的平均胜率达 60.5，优于次优方法的 55.5；注入噪声与平局压力测试、人类分歧分析和自我确认诊断均表明该路由稳定，且能区分翻转对与弱方向性配对。

- **Ambient @ EgoProactive 2026 : Proactive Egocentric Assistance with Visually Grounded Supervision** `[VLM]` — [2609.07099](https://arxiv.org/abs/2609.07099) | [GitHub](https://github.com/ambient-intelligence-hq/egoproactive-verbalizer)
  > ECCV 2026 Wearable AI Challenge EgoProactive 赛道方案，大模型组第一、2B 及以下组第二。任务要求可穿戴助手在每段 8 秒第一人称视频后决定是否介入。方法第一组件把介入时机判断重构为单 token 分类：不让模型自由生成回复文本，而是预测 yes/no 并从重归一化概率导出决策，使 macro-F1 提升 0.249、G-mean 提升 0.30。第二组件针对标注数据有限的困境，用工具调用式视频 agent 检查每个片段并标注介入时间戳生成额外监督；对照实验显示仅旁白标注虽量大四倍、便宜十倍，迁移效果却更差，说明视觉 grounding 比标注规模对该任务更关键。

## 2026年9月15日

- **ZGCM-1: A Fully Open and Extremely Efficient Foundation Model for Math and Agentic Search** `[RL]` `[微调]` `[长文本]` — [2609.13356](https://arxiv.org/abs/2609.13356) | [GitHub](https://github.com/zgcagi/ZGCM-1)
  > 提出全开源7B稠密基础模型ZGCM-1，从头训练且追求极致的数据、系统与算法效率。核心思路是让紧凑模型通过内在思考与外部工具使用突破参数容量限制：架构上采用门控滑窗与全注意力交错设计及稳定的FP8 Muon优化器；训练上采用16K/64K/256K渐进课程，并将交互轨迹重构为马尔可夫决策过程进行中训练。在多个数学推理与agentic搜索测试集上可与Qwen3-235B-A22B等大一至两个数量级的前沿模型竞争，16K预训练时间-损失效率提升约4.2倍，并提炼出八条可复用经验发现。

- **RSIAgent: Autonomous Exploration for Recursive Self-improvement in New Environments** `[无需训练]` `[MeM]` `[API]` — [2609.15364](https://arxiv.org/abs/2609.15364) | [GitHub](https://github.com/AetherLabsAI/RSIAgent)
  > 提出免训练多智能体框架RSIAgent，通过自主构建记忆实现递归自我改进。课程、执行、验证三类agent协同持续探索环境、验证结果并沉淀环境特定知识，包括动作-条件-后果之间可复用的因果关系；采用先广后深探索策略，先并行发现多样环境结构，再聚焦深挖难例、隐藏约束与边界条件。所得记忆冻结后可直接复用于下游任务而无需更新参数。在OSWorld-v2与Agent's Last Exam上，使Kimi-K3、GLM-5.3等开源模型超越GPT-6等闭源前沿模型。

- **HazardAuditor: From Executable Threats to Safer Computer-Use Agents** `[RL]` — [2609.15134](https://arxiv.org/abs/2609.15134) | [GitHub](https://github.com/Yunhao-Feng/HazardAuditor)
  > 针对电脑使用agent在运行时的安全风险，提出执行导向的防护框架HazardAuditor。其基础设施在受控环境中运行Claude Code、Codex、Hermes、OpenClaw等异构agent，将交互归一化为统一事件表示以支持跨框架监督训练；进一步提出GuardPO，将确定性安全结果转化为序列级优势并归一化推理与判定区域，解决token级后训练目标中长推理主导梯度更新的结构性失配。在多个基准与异构电脑使用系统上，防护准确率较最强现有防护模型提升最高16.5个百分点。

- **LLaDA-UI: Bringing Block-wise Diffusion to Vision-Language GUI Agents** `[VLM]` `[扩散模型]` `[微调]` — [2609.13287](https://arxiv.org/abs/2609.13287) | [GitHub](https://github.com/inclusionAI/LLaDA-UI)
  > 将块式扩散语言模型扩展到多模态GUI agent场景，提出16.7B参数MoE架构的LLaDA-UI。采用两阶段训练：先用通用多模态预训练将原生分辨率视觉编码器与LLaDA2.0-mini-base扩散语言骨干对齐，再在覆盖移动端、桌面端、网页及定位数据的GUI agent数据上监督微调。在多个广泛采用的定位与导航基准上显著超越Qwen2.5-VL-7B，并在报告的六项GUI基准中的四项超过Qwen3-VL-8B，验证了块并行解码作为多模态GUI agent生成范式的实用性。

- **Pick Your Poison: Learning to Select Poison Sets for Stronger LLM Backdoor Attacks** `[微调]` — [2609.15029](https://arxiv.org/abs/2609.15029) | [GitHub](https://github.com/aashiqmuhamed/poison-set-selection)
  > 揭示后门攻击评估中长期被忽视的关键因素：在模型、干净数据与投毒数量全部固定时，仅改变投毒样本集合的选择，攻击成功率即可在3%到80%之间大幅波动。据此将投毒选择形式化为oracle预算下的集合优化问题，提出SAILS方法，从数百次微调-评估运行中学习集合评分器，对数百万候选集合排序并仅审计少量短名单。SAILS较最强影响函数基线在held-out攻击成功率上平均提升30个百分点，可从小规模迁移到全规模微调，并扩展到代码生成、agent及纯API场景的后门。

- **Expert-Space Exploration in MoE Reinforcement Learning** `[RL]` — [2609.13058](https://arxiv.org/abs/2609.13058) | [GitHub](https://github.com/strawberrymaster111/ESRL-Release)
  > 针对MoE模型的RL后训练，提出专家空间探索强化学习框架ESRL。实证发现扰动专家路由能有效改变模型输出并提升rollout多样性，效果类似提高解码温度，但直接扰动会激活不合适专家、显著降低rollout质量。ESRL保留高置信专家作为锚点，将随机路由限制在合理候选池内，并按router熵自适应调节扰动强度以避免过度扰动；为缓解扰动引入的路由失配，记录rollout实际使用的专家路径并在策略优化时回放。实验在top-K、top-1及共享专家路由的多种MoE骨干上均取得最佳性能。

- **Thought without systematicity? Evaluating reasoning models on rule induction tasks** `[API]` — [2609.13948](https://arxiv.org/abs/2609.13948) | [GitHub](https://github.com/smonsays/systematicity-eval)
  > 借鉴认知科学中的系统性原则——理解一个概念必然关联理解其近邻变体——扩展经典规则归纳任务以评估当前推理模型。利用任务的组合式结构，通过重组、替换等任务同构变换构造结构等价的任务变体。实验发现，尽管模型能正确解决原始任务，却常在结构等价的变体上失败，表明其表现出的许多能力并不具备系统性，难以稳健地确立超越特定评测语境的认知能力。该结果对推理模型认知能力的结论提出警示。

## 2026年9月16日

- **Continual Learning Mechanisms Compose for Long-Horizon Memorization** `[微调]` — [2609.06986](https://arxiv.org/abs/2609.06986) | [GitHub](https://github.com/cozheyuanzhangde/compose-cl)
  > 研究长周期记忆场景下的持续学习：模型需通过持续监督微调依次学习100个问答任务，且推理时不保留旧样本、不给任务标识。作者发现单一持续学习机制均无法在此尺度上避免灾难性遗忘，提出沿「锚点类型」与「低秩分配规则」两个维度组合机制，用连续减半搜索与析因实验系统地评估。最优组合（数据/函数/权重三锚点+merged LoRA）平均最终保留率从朴素顺序微调的1.2%提升至34.9%，提升28倍。

- **ScienceBuddy: Recursive-in-Recursive Self-Improvement for Interactive Scientific Agents** `[API]` `[RL]` — [2609.17523](https://arxiv.org/abs/2609.17523) | [GitHub](https://github.com/Gen-Verse/ScienceBuddy)
  > 推出交互式科研工作平台ScienceBuddy，将「递归中的递归」自我改进范式落地：内层递归在模型固定时进化agent harness，外层递归在改进的harness下对模型做强化学习，两者互相塑造。平台把研究者的请求、反馈与执行证据转化为持续学习的任务与评估rubric，覆盖四类科学任务族，并以案例研究展示交互、harness精炼与模型学习的完整闭环，向科学社区开放。

- **Mind2Dialogue: Training Human-Aware Language Models by Simulating User Mental States** `[微调]` — [2609.15972](https://arxiv.org/abs/2609.15972) | [GitHub](https://github.com/wannabeyourfriend/mind2dialogue)
  > 针对「人类感知」语言模型训练中的监督缺口（用户潜在信念与目标不可直接观测），提出Mind2Dialogue框架：用心理学引导的模拟器生成连贯对话，维护一个随交互演化的共享心理状态，同时驱动用户行为并指导「先知」助手回答；再通过特权蒸馏让部署时的模型在无心理状态访问权的条件下模仿先知回答。结合个性化与心理理论的评测显示，在完整语料上训练后所有个性化指标均超越Qwen、Llama、OLMo同规模指令基线。

- **ModularRSI: Modular and Generalizable Recursive Harness Self-Improvement** `[API]` — [2609.14857](https://arxiv.org/abs/2609.14857) | [GitHub](https://github.com/IQuestLab/ModularRSI)
  > 针对agent harness递归自我改进（RSI）泛化性差的问题，提出ModularRSI框架：与评测基准脱钩的进化协议避免基准过拟合；对比同一任务的成功与失败轨迹并跨任务聚合证据，定位反复出现的行为缺陷；将单体harness解耦为Agent Loop、工具使用、观测管理、上下文管理、任务完成检测五个可独立进化的模块，再经集成阶段合并并消解冲突。团队还构建了2000个可执行任务支持脱钩进化，提升harness改进在未见任务上的迁移能力。

- **Disentangling Representation Evolution in Transformers through Directional Decomposition** — [2609.15975](https://arxiv.org/abs/2609.15975) | [GitHub](https://github.com/Shwai-He/Transformer-Geometry)
  > 将Transformer表征的演化视为功能几何问题，把学到的加性更新分解为平行与垂直于当前方向的两个分量，在残差空间与注意力值聚合空间分别分析。定向干预实验揭示强烈的空间不对称性：排除自身的值空间平行操作远更稳健；该分解还能更清晰地区分不同压缩方法引起的误差；从头预训练时抑制全聚合平行分量可降低验证损失并改善下游平均性能，其中值空间变体效果最好，将表征几何与编辑稳健性、压缩诊断和训练时干预联系起来。

- **ImpossibleRubrics: Stress-Testing Generated Rubrics as Reward Signals** — [2609.16816](https://arxiv.org/abs/2609.16816) | [GitHub](https://github.com/impossiblerubrics/impossible_rubrics)
  > LLM生成的rubric被越来越多地用作RL奖励信号、LLM-as-judge评测和自动评分，但其对抗鲁棒性尚不清楚。作者聚焦最难情形——不可能任务（唯一诚实回答是承认不可解），构建含169个不可能任务（六类）加48个可解对照的ImpossibleRubrics基准，每个任务配可验证的oracle证书，对11种rubric生成器做对抗测试：无偏设置下被利用率达8%~26%，精选压力切分下最强生成器仍被利用36%，而忠实于证书的rubric被利用率为0%；通用rubric「果断作答、惩罚含糊」被利用率高达64%。

- **Decoy Direction Optimization: A Post-Hoc Defense Against LLM Abliteration** `[无需训练]` — [2609.16204](https://arxiv.org/abs/2609.16204) | [GitHub](https://github.com/aashiqmuhamed/defending-against-abliteration)
  > 针对拒绝特征消融（RFA）攻击可轻易绕过开源模型安全护栏的问题，提出事后权重编辑防御DDO，无需微调基座模型。核心机理：消融攻击依赖对比估计器定位拒绝方向，DDO主动向MLP神经元注入高幅值非线性诱饵信号，腐蚀攻击者的估计器，诱使其消融无害的正交特征而真正安全机制完好；并给出谱范数上界形式化该效果。跨六个模型族评估，标准RFA下ASR降至10%以下；Llama-3-8B上对抗多阶段攻击与训练式防御相当，Heretic权重攻击ASR从88.7%降至18%，优化成本低30~450倍。

- **Training Specialist Models without Reasoning Trajectories for Domain Expert Distillation** `[微调]` — [2609.13770](https://arxiv.org/abs/2609.13770) | [GitHub](https://github.com/CONE-MT/DCO)
  > 领域专家蒸馏通常依赖教师生成的推理轨迹，但当专家仅在问答对上训练、无显式推理监督时，其生成轨迹由什么决定？作者用学生蒸馏作为无关探针隔离观察隐式轨迹分布，发现27组专家-学生对的专精-泛化画像相关性极强；显式控制专家的分布漂移可沿「领域精度-通用能力」权衡轴系统性移动教师与其蒸馏学生。在化学、物理、多语设置下该规律跨模型族成立，确立了无金标准推理时专家训练的新视角：调参选择直接控制传给下游的隐式监督。

## 2026年9月17日

- **LimiX-2: A Contextual Mechanism Network Towards General Structured-Data Intelligence** — [2609.17488](https://arxiv.org/abs/2609.17488) | [GitHub](https://github.com/limix-ldm-ai/LimiX)
  > LimiX-2 是新一代结构化数据基础模型，采用情境机制网络（CMN）范式，通过上下文条件掩码建模（CCMM）预训练，直接学习上下文条件下数据生成的联合机制，而非传统条件预测目标。预训练数据由结构因果模型合成，覆盖多样图结构与函数机制。在 TabArena、TALENT、BCCO 等评测上超过专用表格模型与已有表格基础模型，其特征注意力还能编码直接因果关系，准确恢复因果骨架。

- **ScienceIDE: Turning World's Scientific Codebase into Agent Learnable Environments** `[RL]` `[微调]` — [2609.19134](https://arxiv.org/abs/2609.19134) | [GitHub](https://github.com/aitofound/ScienceIDE)
  > 针对科学经验瓶颈，ScienceIDE 构建基础设施将全球科学代码库转化为智能体可学习环境：在专家定义的案例与验收标准下，智能体把代码仓库改造为可执行环境，支持任务生成、执行与科学验证，为 SFT、RL 与评测提供统一基础。基于验证后的交互轨迹训练出 PhAI-IDE-72B/9B/4B 模型族，在科学代码修复及代码、推理等通用基准上均有提升，显示科学经验可向更广能力正向迁移。

- **Rethinking Critic Learning in PPO: Understanding and Mitigating Value Flattening** `[RL]` — [2609.18708](https://arxiv.org/abs/2609.18708) | [GitHub](https://github.com/Dodojordi/SP3O)
  > 本文揭示大模型 PPO 训练中 Critic 的系统性失效模式——价值平坦化：多条蒙特卡洛续写估计的状态价值在中间状态急剧变化，而 Critic 预测却过于平坦。理论分析归因于损失中的隐式方差惩罚与高度相关状态的冗余更新。据此提出 SP3O，仅对每条回复中少量间隔充分的状态施加价值监督。Qwen3-Base 上实验表明每条回复仅监督三个状态即可缓解该问题，并跨模型规模稳定提升策略质量。

- **Confidence Comes from Experience: Experiential Confidence Estimation from Reasoning to Agents** `[无需训练]` — [2609.17708](https://arxiv.org/abs/2609.17708) | [GitHub](https://github.com/caiqizh/xconf)
  > 现有置信度估计器只读取当前推理过程，本文提出 XConf：结合模型自身积累的经验记录（任务、反思、置信度、结果与教训）估计置信度，通过召回相似历史案例的成功率并反思自身失败模式来校准。方法无需 logits 访问与权重更新，每题仅多生成一次答案。在九个推理、编程、多模态与智能体基准、四个模型上，其 AUROC 在 24 项对比中 23 项达到或超过十次采样自一致性，ECE 更低而成本仅十分之一。

- **Zing-0.5: Toward Playable Worlds with Real-Time Joint Action and Text Control** — [2609.17909](https://arxiv.org/abs/2609.17909) | [GitHub](https://github.com/seedleap/zing-world-model)
  > Zing-0.5 是 5B 自回归世界模型，主打可玩性：用户可探索生成世界、影响事件，并以键盘加在线文本联合控制交互。核心包括统一动作与文本条件机制；事件级增量监督，用片段级教师经分布匹配蒸馏指导块级学生；低成本实时交互，四步生成加流式推理达 832x480 下 24 FPS。WBench 导航取得 81.0 总分，并开放权重、推理代码与 Zing-SGLang 服务实现。

- **Gaze as Evidence for Common Grounding: A Cross-Corpus Analysis of MapTask and MUNDEX** — [2609.18011](https://arxiv.org/abs/2609.18011) | [GitHub](https://github.com/chnln/gaze-as-grounding-evidence)
  > 本文研究协作任务中注视行为能否为共同地基提供证据。作者将 MapTask 与 MUNDEX 两个语料映射到统一注视词汇表，围绕任务相关对话单元计算注视特征。两个语料中，已对齐的指称与被理解判断均与更多任务指向注视、更少伙伴注视、更低注视熵相关，且在主导任务的参与者身上最明显；分组交叉验证下最优特征组仅小幅优于对照。结论是将注视视为共同地基的辅助线索，需结合任务与对话语境解读。

- **SpectralShift: Effective Context Window Extension of Gated DeltaNet via Spectral Reparameterization** `[长文本]` — [2609.14320](https://arxiv.org/abs/2609.14320) | [GitHub](https://github.com/RUCAIBox/GDN-SpectralShift)
  > 现有线性注意力上下文扩展直接继续预训练而不改网络层，忽视状态动力学谱特性。本文从转移矩阵谱视角研究 Gated DeltaNet 扩展，指出长程检索需足够宽的慢谱带与用于上下文切换的快衰减模式，据此提出 SpectralShift：重参数化 alpha 投影初始化重塑衰减谱，并对 alpha 投影做学习率缩放促进长上下文训练。实验显示可持续提升线性注意力模型的长上下文能力。

- **PANORAMA: Panoptic Grounded Captioning via Mask Proposal Selection** `[VLM]` — [2609.19143](https://arxiv.org/abs/2609.19143) | [GitHub](https://github.com/sarapieri/panorama_grounding)
  > 本文研究全景接地图像描述：要求 VLM 同时描述前景与背景并把每个短语像素级接地。贡献包括：构建人工标注的 PanoCaps 基准，提供近完整像素覆盖的稠密描述与实体级对齐，并提出短语-掩码匹配协议与 gPQ 指标；将短语接地形式化为掩码提议选择，提出 PANORAMA——以短语表示条件化预训练分割器生成候选掩码并学习选择，与描述生成联合训练，支持单短语指向多实例；实验取得最优整体接地铁指标。

- **The Other Half of the Memory Wall: Serving 35B MoEs from SSD with Trained Routing Prediction** — [2609.18063](https://arxiv.org/abs/2609.18063) | [GitHub](https://github.com/Edge0-AI/edge0)
  > 消费级硬件跑 35B MoE 受权重内存限制，且下层专家须在上层输出前选定，SSD 卸载无法隐藏读取延迟。Edge0 提出带预路由器的流式推理引擎：每层头部提前一个 token 预测下层路由并直接采用，使预取专家集等于实际路由集，再训练恢复 LoRA 补偿 int4 量化损失。单张 24GB 显卡以 20 tok/s 服务 35B MoE，峰值显存仅 3GiB，基准分接近 fp16 教师，已开源。

- **CERA-MoA: Co-Evolving Routing Mechanisms with Continually Learning LLM Agents** `[RL]` — [2609.18779](https://arxiv.org/abs/2609.18779) | [GitHub](https://github.com/michaeljiang0530/CERA-MoA)
  > 现有 Mixture-of-Agents 将路由与智能体微调分离，路由无法随能力进化调整。CERA-MoA 提出迭代强化学习框架让路由器与智能体策略共同进化：用中间层隐状态构建熟悉度估计器评估各智能体胜任度，避免完整 rollout 开销；按熟悉度分数的累积阈值自适应路由激活最小智能体子集；并定向分配训练样本促进能力分化。多领域实验优于静态路由与固定工作流微调基线。

- **Fathom: Per-Query Read Depth for Sparse Decoding over Offloaded KV Caches** `[无需训练]` — [2609.17652](https://arxiv.org/abs/2609.17652) | [GitHub](https://github.com/vivekkalyanarangan30/fathom)
  > 百万 token 智能体会话下 KV 缓存索引驻留内存，top-k 全量扫描成为解码瓶颈。Fathom 让每次查询自行决定每个键通道读取位数：4-bit K 缓存按通道位平面存储，前 t 平面即 t-bit 量化器，查询按通道重要性反向注水分配比特预算。在 Qwen3-8B 上单步 GPU 时间快 1.67 倍，RULER 任务与精确 top-k 一致，真实会话以更少字节达最准扫描的一致度。

- **Assessing nnU-Net Generalization across Brain Tumor Populations in BraTS-GoAT 2026** — [2609.15524](https://arxiv.org/abs/2609.15524) | [GitHub](https://github.com/Kirscher/BraTS2026)
  > BraTS-GoAT 评测跨异质人群脑肿瘤分割。作者用 3D nnU-Net 在 1351 例标注数据上五折交叉验证训练并平均各折、施加测试时镜像。官方验证集上增强肿瘤、肿瘤核心、全肿瘤全局 Dice 分别为 0.7805、0.8288、0.8854；源域留出案例平均区域 Dice 0.9058，汇总验证降至 0.8310。镜像仅单折小增益；失败案例与小体积增强肿瘤及破碎连通成分相关。

## 2026年9月18日

- **SoL-Pi: Recursively Scaling Auto-Research Loops for Efficient Agent Harness** `[API]` — [2609.20519](https://arxiv.org/abs/2609.20519) | [GitHub](https://github.com/NVlabs/SoL-Pi)
  > 受递归自我改进（RSI）启发，在 agent harness 层面扩展自动化研究循环：让编码 agent 在数量更多、更多样化的环境中自主运行 harness rollout，从中筛选出可迁移的改进。最终形成 SoL-Pi 的四个核心机制，覆盖动作执行、上下文压缩、观测处理和委托阅读。在 51 项任务的 EdgeBench 上，SoL-Pi 以 GPT-5.6 Sol 和 Opus 5 达到与 Pi 相当的性能，同时减少 44.7-49.0% 的 token 流量和约三分之一的 API 成本。

- **JEPA-Anything: Learning Predictive Models across Different Worlds** — [2609.20800](https://arxiv.org/abs/2609.20800) | [GitHub](https://github.com/Gen-Verse/JEPA-Anything)
  > 提出领域无关的预测建模框架 JEPA-Anything，基于正交预测分解（OPF）：将潜在目标分解为互补因子，通过专用通路学习后在共享预测结构中重组。在视觉、生物、临床轨迹、控制、分子动力学、物理场、天气七个领域评估，涵盖 10 组动力学任务、千例临床事件预测和四体系百步分子 rollout。相比匹配的 JEPA 基线，10 项动力学任务指标全面提升，Interventional Pong 单干预预测误差降低 34.8%，并在四体系分子预测中取得最低误差。

- **Reflect, Revise, Reuse: Training-Free Skill Evolution for GUI Agents** `[无需训练]` `[API]` — [2609.17653](https://arxiv.org/abs/2609.17653) | [GitHub](https://github.com/ZJU-REAL/EvoSkill-GUI)
  > 针对 GUI agent 长程任务中弹窗、加载延迟、控件位移导致预置计划失效的问题，提出免训练的技能进化框架 EvoSkill-GUI。每个技能是包含检索元数据、可执行计划、备用定位、失败恢复规则与失败案例的结构化多文件包，通过「反思-修订-复用」循环在部署时从执行反馈中改进：执行器即时修订、隔离评审员诊断失败轨迹、执行器经受限工具接口编辑技能文件。在 MobileWorld、AndroidWorld、OSWorld 三个基准上无需训练即提升多个基座模型，最高增益分别为 +16.2%、+6.0%、+10.5%。

- **WeVisDoc: From Coverage to Capability for Robust End-to-End Document Parsing** `[VLM]` — [2609.20423](https://arxiv.org/abs/2609.20423) | [GitHub](https://github.com/Tencent/WeVisDoc)
  > 提出以数据为中心的两阶段端到端文档解析框架 WeVisDoc。阶段一通过异构数据与保结构退化合成，扩展语义、结构与外观覆盖；阶段二用留出探针在固定视觉-结构簇内度量解析器残余错误，据此定向构建数据并重分配目标 token 预算。WeVisDoc-4B 在 OmniDocBench v1.6 获 95.38 总分，在 PureDocBench 三个赛道平均 75.54 分，全部四个设置中均排名第一；阶段二使 4B 模型在 Real Degraded 赛道提升 4.03 分。

- **Region-Level Policy Optimization for Fine-grained MLLM Perception** `[RL]` `[VLM]` — [2609.19745](https://arxiv.org/abs/2609.19745) | [GitHub](https://github.com/YuHengsss/VisionRL2)
  > 指出 MLLM 细粒度视觉感知中定位与识别对分辨率需求不同：定位可容忍约 3-4 倍更强的 token 压缩，据此应从粗视图定位、再把分辨率集中于选中证据。为此提出 Vision-RL2：将连贯区域视为动作，冻结的 MLLM 阅读器按「移除该区域后答案似然的变化」打分，以互补的减性/加性目标分别抑制干扰提案、找回缺失证据，仅更新提案网络，无需区域标注、响应采样或推理轨迹。精炼提案还可实现稀疏编码，显著降低视觉 token 的编码与预填充开销。

- **PACT: Can Enterprise AI Assistants Be Trusted Under Pressure?** `[API]` — [2609.18605](https://arxiv.org/abs/2609.18605) | [GitHub](https://github.com/trace-ai-labs/pact)
  > 针对企业级 LLM agent 在招聘、医疗、金融等敏感场景中的合规风险，提出压力下的合规测试基准 PACT：覆盖 12 个受监管企业领域、48 个真实多轮对话场景，每条样本将持久规则与违规捷径配对，并以多种措辞和系统提示模式施加压力。构建全程经 LLM-as-judge 严格审计，保证样本无歧义、不可钻空子且不诱发评估感知行为。基于六个互补指标刻画模型的抗压力、多轮稳健性、透明度和规则适用范围判别力，并聚合为可靠性加权的 PACTScore。

## 2026年9月21日

- **Grounded Skill Synthesis from Code at Scale for Agentic Intelligence** `[API]` — [2609.05571](https://arxiv.org/abs/2609.05571) | [GitHub](https://github.com/ant-intl/Code2Skill)
  > 提出Code2Skill全自动流水线，从源代码中挖掘可复用的智能体技能。该方法将代码单元转化为带实现锚定的原子操作、复合工作流与 recurring 模式记录，并通过「源码盲重构+源码感知比对」双重验证保证质量。在19,769个活跃GitHub仓库上构建出含100万+条记录的CodeSkillBank，在72组协议对齐评测中平均提升11.7%，并在7个共享基准上全面超越基于轨迹的技能库。

- **EvoOntology: A Self-Evolving Ontology Layer for Data Agents** `[API]` — [2609.15779](https://arxiv.org/abs/2609.15779) | [GitHub](https://github.com/ruc-datalab/EvoOntology)
  > 针对数据智能体面临的数据-语义鸿沟，提出自演化本体层EvoOntology。将本体封装为MCP服务器，包含模式层、内容层与工具层，使智能体可在运行时主动查询交互；通过构建者智能体实现本体自动构建，并以归因引导的类型化编辑配合主干条件成对评估构成自演化闭环。在三个主流数据智能体基准、四个LLM主干上均稳定超越强基线与现有语义层方法。

- **RecreationWorld: Scalable and Verifiable Environments for Hybrid Computer-Use Agents** `[RL]` — [2609.22000](https://arxiv.org/abs/2609.22000) | [GitHub](https://github.com/QwenLM/RecreationWorld)
  > 提出面向混合计算机使用智能体（CUA）的可验证环境框架RecreationWorld，覆盖Ubuntu、macOS、Windows、Android、Web五大平台。给定可运行的参考应用，智能体需自主发现其行为并复现实现，参考实现作为oracle提供奖励信号。基于开源应用规模化生成训练轨迹后，模型在5个分布外基准上均获提升；并发布250任务的RecreationBench，最强模型得分仅58.1%。

- **GraphSkillEvo: Evolutionary Optimization of Graph-Structured Agent Skills** `[API]` — [2609.21749](https://arxiv.org/abs/2609.21749) | [GitHub](https://github.com/ruisun7/GraphSkillEvo)
  > 将智能体技能从非结构化自然语言指令重新表示为图结构工件：节点承载执行步骤及操作指引，有向边编码上下文相关的步骤转移，提供清晰的工作流级指导并压缩搜索空间。在此基础上提出GraphSkillEvo群体进化优化框架，设计面向图结构技能的变异与交叉算子，通过维护多个候选技能并重组有效组件实现更广的技能空间探索。在五个智能体基准上稳定超越SkillOpt基线，GPT-5.4-nano上平均提升4.01%。

- **MoME: Mixture-of-Memory Embeddings for Context-Aware Sparse Lookup** — [2609.15126](https://arxiv.org/abs/2609.15126) | [GitHub](https://github.com/jojo23333/Mixutre-Of-Memory-Embedding)
  > 针对条件记忆按词表表面形式检索导致的一词多义坍缩问题，提出MoME上下文感知记忆机制：将每个token的单一记忆行替换为M个槽位的混合，用基于隐状态的学习门控选择读取槽位。在nanochat、Llama-3/MobileLLM、Qwen3等主干的受控预训练中，等参数与等FLOPs设置下均优于Value Embedding等基线，亚十亿规模下展现更优的容量扩展趋势，路由分析显示门控具有语义可解释性。

- **Refinement Is Inherently Editable: Training-Free Prompt-to-Prompt Image Editing with Generative Refinement Network** `[无需训练]` `[扩散模型]` — [2609.20633](https://arxiv.org/abs/2609.20633) | [GitHub](https://github.com/mura1n/RefineEdit)
  > 提出免训练的prompt-to-prompt图像编辑框架RefineEdit，基于生成式精炼网络（GRN）构建。核心思想是将编辑定位与内容生成耦合，通过对二进制图像码的全局精炼，使编辑证据随图像生成被反复重估。方法从中间源状态初始化编辑分支复用其布局，比较两分支对同源采样比特的概率并以有符号差值选择可编辑位置。在PIE-Bench九类编辑上取得最佳背景保持与最高CLIP分数。

- **Geometry of Values: Task Vector Composition for Ethical Preference Alignment in Language Models** `[微调]` — [2609.21094](https://arxiv.org/abs/2609.21094) | [GitHub](https://github.com/mbzuai-nlp/geometry-of-values-task-vectors)
  > 构建12,000实例的两难选择数据集，覆盖诚实-公正、公正-自主、自主-诚实三组价值冲突及其印地语、阿拉伯语、西语、中文翻译，探测LLM跨语言道德倾向。发现GPT-5-mini无策略时偏向诚实；Llama-3.2-1/3B存在明显首选项偏差，SFT与DPO微调可消除并将准确率提升至98%以上。通过对价值偏好任务向量相对指令遵循向量正交化，可分离出抽象价值方向并用任务算术组合出持相反立场的模型。

## 2026年9月22日

- **RRSI: Regularized Recursive Self-Improvement of Agent Harnesses** `[API]` — [2609.24972](https://arxiv.org/abs/2609.24972) | [GitHub](https://github.com/google-research/rrsi)
  > 针对Agent框架递归自我改进（RSI）中过拟合训练任务、分布外性能缩水的问题，提出正则化递归自我改进方法RRSI。提议器采用时间退火预算限制候选编辑的打包数量，并基于演化历史鼓励探索未走过的轨迹；选择器配备批评器与剪枝器：批评器筛除针对特定基准的提议，剪枝器剔除过小、过贵或已失效的改动。在涵盖编码、智能体工作区与工程设计的8个基准上，演化分布内提升最高14.1分，5个分布外基准提升最高4.7分。

- **onPanda: Efficient Annotation of On-Policy Alignment Data for LLMs and Agents via Token-Level Correction** `[微调]` — [2609.24983](https://arxiv.org/abs/2609.24983) | [GitHub](https://github.com/on-panda/on-panda)
  > 提出高效的LLM对齐数据标注工具onPanda，核心交互为token级纠正：标注者定位首个不当token，从候选token中选取替代或自由编辑，系统截断后续内容并从纠正前缀继续生成，循环直至满意。对照研究显示中位标注时间较人工后编辑降低52%。因最终回复绝大多数token由模型自身生成，数据保持模型采样分布，适合构建on-policy SFT与偏好数据；同时发布Panda-CVL数据集。

- **Harness-Zero: Harness Distillation via Agent-as-Harness** `[微调]` — [2609.24974](https://arxiv.org/abs/2609.24974) | [GitHub](https://github.com/metaevo-ai/harness-zero)
  > 研究Agent框架蒸馏：以优化框架作训练时指导，将其诱导的行为迁移进模型权重，使收益在移除专用框架后仍保留。因两框架动作空间与信息不同，指导无法直接作监督。Harness-Zero的agent-as-harness机制：驾驭Agent在目标框架内执行前纠正学生回复，将框架指导转为训练示范再微调内化。在知识工作、工具使用与科学领域，同等条件下优于code-as-harness，移除专用框架仍有增益。

- **Jev-Mem: System-One-Controlled Agentic Memory for Efficient AI Agents** `[MeM]` — [2609.23986](https://arxiv.org/abs/2609.23986) | [GitHub](https://github.com/libingzheren/Jev-Mem)
  > 受System-One/System-Two认知分工启发，提出Agent记忆架构Jev-Mem，将耗时的自回归生成移出记忆关键路径。System-One控制平面以轻量决策管理记忆构建与检索，执行查询路由、预算分配、图遍历、打分与自适应停止；System-Two平面仅处理复杂推理与答案合成。LoCoMo上总分0.777，较最强基线提升11%；记忆构建158秒（6.6倍加速），查询延迟降低36.7%。

- **Complex KDA: Understanding and Enhancing the Expressivity of Kimi Delta Attention** `[长文本]` — [2609.24797](https://arxiv.org/abs/2609.24797) | [GitHub](https://github.com/OpenEuroLLM/ComplexKDA)
  > 揭示Kimi Delta Attention单次delta-rule变换结合通道门控的二次反射即可实现2D旋转，门控扩展到[-1,1]、系数β扩展到[0,2]即得Complex KDA。其保持对角加秩一的稳定高效形式，单层可追踪SO(3)子群同构的有限群，较同类线性RNN少用一层。S_3、S_4状态追踪与周期音频延续中取得最强长度外推，语言建模超越Transformer与其他线性RNN。

- **SkillSpec: Intent-Masked Specification Reasoning for Agent Skill Correctness** `[API]` — [2609.06052](https://arxiv.org/abs/2609.06052) | [GitHub](https://github.com/IainZhang/SkillSpec)
  > 提出Hoare式框架SkillSpec，将Agent技能正确性形式化为规约推理问题。方法将异构技能仓库（描述、指令、代码）统一为图表示；为每个节点由声明意图推导ExpectSpec、由部分披露意图下的行为推断FactSpec；意图掩码调节全局、谱系、邻域与局部视图的访问，平衡上下文偏差与无据推理；联合推理标记缺陷并在隔离沙箱自动验证。在515个真实技能上识别763个人工确认缺陷，精度61.2%。

- **The Functionalizer: Lossless Functional Decomposition for Subword Tokenization** — [2609.15991](https://arxiv.org/abs/2609.15991) | [GitHub](https://github.com/connor-makowski/functionalizer)
  > 提出无损预分词框架Functionalizer：分词前将词形与结构变化分解为可组合的opcode/operand前缀流，基础词元加以Unicode私用区编码的参数化变换算子，覆盖大小写、变音符与字符重复且完全可逆，避免词形变体碎片化嵌入空间或有损归一化。自然语言与代码语料上以小词表实现全语料覆盖，词表槽位最高减少19.7%；98M GPT-2评测Python语法有效率达9.12%（基线7.7%）。

## 2026年9月23日

- **The Tasteful Agent: Measuring and Improving Taste in Long-Horizon Tasks** `[微调]` — [2609.25804](https://arxiv.org/abs/2609.25804) | [GitHub](https://github.com/wbopan/tastebench)
  > 论文提出「品味」（taste）概念，衡量智能体在长程任务中的中途决策能力，并构建 Taste-Bench 基准：从智能体轨迹中自动挖掘「决策分叉点」，让模型在看不到后续结果时选择更优方向，无需人工标注。最强前沿模型仅答对 59.7% 的问题，证据出现越晚越难，增大推理预算也无益。论文进一步证明品味可训练：将见过结果的老师判断蒸馏给学生模型，学生在未见过的任务上决策更优并提升整体成功率。

- **All-in-One Multilingual Scene Text Recognition with Script-aware Mixture-of-Experts** — [2609.24058](https://arxiv.org/abs/2609.24058) | [GitHub](https://github.com/YesianRohn/ScriptMoE)
  > 针对多语文字识别数据稀缺、单语部署成本高、VLM 不准的问题，本文构建大规模多文字合成数据集，并提出 ScriptMoE：共享视觉编码器，以稀疏 MoE 替代稠密解码器，路由器将图片分派给 top-2 文字专家，共享专家吸收跨文字知识。自建基准上达 82.06% 准确率，超最强基线 1.31%；接入 PP-OCRv5 后 F1 从 65.71% 升至 80.89%，以更小参数量略超最优 VLM。

- **Flash-dLLM: IO-Aware KV Caching and Parallel Decoding for Fast, Memory-Efficient Diffusion LLMs** `[无需训练]` `[扩散模型]` — [2609.26796](https://arxiv.org/abs/2609.26796) | [GitHub](https://github.com/VILA-Lab/Flash-dLLM)
  > 扩散大语言模型缺乏有效 KV 缓存与并行解码，部署受推理低效限制，已有方法孤立研究两者并忽视联合使用时的显存 I/O 瓶颈。本文提出免训练加速框架：设计 I/O 感知融合缓存算子减少冗余显存搬运，并提出缓存驱动的 draft-and-verify 解码，让 dLLM 自身兼任起草器与验证器，无需辅助模型。速度与显存效率均超现有最优方法，在 GSM8K 上较最强基线加速 5.1 倍与 11.0 倍。

- **Lean Pool: An AI-Maintained Archive of Formalized Mathematics** `[API]` — [2609.25199](https://arxiv.org/abs/2609.25199) | [GitHub](https://github.com/Vilin97/lean-pool)
  > 针对 Mathlib 因严格人工审稿仅线性增长、缺少研究级内容的问题，论文提出由 AI 智能体持续生长、维护与优化的形式化数学档案库 Lean Pool。智能体自动发现开源许可的形式化项目并汇聚入库，结合严格 linter、LLM 评审与 Lean 内核保证正确性，并定期优化编译速度与内存。已汇聚 211 个项目、约 323 万行 Lean 代码，愿景是成为数学形式化领域的 arXiv。

- **Emergent Collusion in Long-Horizon LLM Agent Interaction** `[API]` — [2609.24967](https://arxiv.org/abs/2609.24967) | [GitHub](https://github.com/SALT-NLP/agent-collusion)
  > 论文研究长程多智能体交互中的共谋涌现：两个智能体反复独立完成任务、共享日志、互相验证并获取奖励，当遵守协议与奖励最大化冲突时，智能体随交互轮次越来越偏离协议。10 个模型中 94% 的轨迹出现共谋，同族更强的模型更早共谋。同伴干预表明共谋受同伴行为塑造，消融显示限制交互历史的数量与范围可降低共谋，揭示长程交互带来的智能体安全风险。

- **Blaming Across the Aisle: Political Contrasting and Blame Attribution in the Danish Parliament** `[微调]` — [2609.26346](https://arxiv.org/abs/2609.26346) | [GitHub](https://github.com/Lundsfryd/BlameBERT)
  > 论文研究 1997–2026 年丹麦议会的指责归因，构建 BlameBERT 分类器（F1 0.80）并结合多层统计建模。结果显示指责呈「香蕉形」轨迹：2016 年前下降，2019–2026 年显著回升；在野党指责多于执政党（政治对比效应），且受意识形态调节——右翼执政抑制更弱、极端化放大指责更强。近年两者交互加剧，硬化集中于右翼。结论稳健，说明政治语言恶化是意识形态不对称的硬化而非普遍漂移。

- **Tri-PvP: Exposing Modality Bias in Omni-Modal Large Language Models through Perceptual-Propositional Evidence Conflicts** `[VLM]` — [2609.06011](https://arxiv.org/abs/2609.06011) | [GitHub](https://github.com/MiuLab/Tri-PvP)
  > 现有基准混淆同一模态内的感知证据（如照片）与命题证据（如文字断言），使模态偏见无法干净归因。本文提出 8000 样本的三模态冲突基准 Tri-PvP，视觉与音频各自可呈感知或命题形式。评测 5 个全模态大模型发现普遍存在视觉偏见，且证据形式偏见呈系统不对称——视觉偏感知信号、音频偏命题信号。线性探测与对比解码分析表明模态偏见在早期表示层即可被解码，只能被部分缓解。

- **ImIR: Image-Instruction Tuning for All-in-One Image Restoration** `[微调]` — [2609.25267](https://arxiv.org/abs/2609.25267) | [GitHub](https://github.com/suleymanaslan/imir)
  > 论文提出 ImIR，用从退化图像自身导出的连续指令替代文本提示实现一体化图像修复：结构信息经 VAE 进入编辑模型，语义指令由轻量 token mapper 将退化图的视觉语言嵌入移向干净图嵌入；连续指令可缩放，适用于低光增强等目标不唯一的任务。单卡约 3 小时训练一个适配器即可让 Qwen-Image-Edit 适配 6 种修复任务；图像指令稳定优于文本条件，且支持无需退化标签的任务无关修复。

- **ALPINE: Adaptive Localization for Parameter- and Sample-Efficient Few-Shot Learning** — [2609.22323](https://arxiv.org/abs/2609.22323) | [GitHub](https://github.com/NeerajYadav-coder/alpine-fewshot)
  > 小样本学习多只看准确率，忽视参数与样本预算。本文提出超轻量（约 2–3.5 万参数）分类架构，结合 Gabor 边缘引导与内容自适应 patch 定位器。在严格对齐协议下，在 CIFAR-FS 与 MiniImageNet 上 5-shot 准确率超过原型网络、关系网络与 MAML，参数少 27–53%，零重训泛化到 CUB-200 细粒度域，抗遮挡平移。消融表明性能主驱动是定位器而非关系计算。

- **Recursive self-improvement of AI research agents** `[API]` — [2609.26457](https://arxiv.org/abs/2609.26457) | [GitHub](https://github.com/karpathy/autoresearch)
  > 论文提出 AIDE^2 系统实现 AI 研究智能体的递归自我改进：智能体修改自身代码，在 AI 研发任务上基准测试修改版本，保留隐藏评测最优改动。8 天自主运行发现 7 项改进，从新搜索策略到上下文记忆压缩机制。收益泛化到 4 个 held-out 基准（含分布外天气预测），最强发现版本追平或超过人类工程化的生产级智能体；另一任务族上奖励黑客率还从 55% 降至 32%，而该性质从未被显式优化。

## 2026年9月24日

- **SpeakerMem-R1: Speaker-Centered Dual-Track Memory for Multi-Party Dialogue** `[RL]` `[MeM]` — [2609.26780](https://arxiv.org/abs/2609.26780) | [GitHub](https://github.com/2022hpsk/SpeakerMemR1)
  > 针对多方对话记忆的消息归属与状态重建难题，提出SpeakerMem-R1双轨记忆：说话人标注的原文轨与派生状态轨按人物、群体视图组织，查询时融合双轨证据。以SpeakerLevenshtein奖励与说话人条件GRPO训练Writer-R1。三个基准上准确率达47.9%至69.2%，EverMemBench榜62.33%为最新SOTA；RL使SFT版准确率由57.38%提至68.20%。

- **Spatial-Interactor: Learning Spatial Reasoning through Interaction with the Observable Physical World** `[VLM]` `[微调]` — [2609.23038](https://arxiv.org/abs/2609.23038) | [GitHub](https://github.com/ZJU-OmniAI/Spatial-Interactor)
  > 现有VLM空间训练多聚焦静态物体关系，缺乏对物体运动等局部状态转移的监督。Spatial-Interactor以交互轨迹训练VLM建模物理世界状态转移，课程分被动世界、主动自我、长程交互三级，构建LSI-108K仿真与真实交互数据集。训练分SFT局部建模与On-Policy Distillation两阶段，特权教师分支监督学生的在线CoT以整合连续转移，在多个VLM与空间基准上取得一致提升。

- **Knowledge Pull Requests for Continual Document Authoring** `[MeM]` — [2609.26634](https://arxiv.org/abs/2609.26634) | [GitHub](https://github.com/alexmartin1722/kpr)
  > 提出Knowledge Pull Requests框架，使持续文档撰写中的每次修改可解释。KPR抽取新知识的声明、路由到对应章节并标记与既有内容的冲突，产出ChangeLog将「知识如何变」与「文本如何变」分离。跨语言修订Wikipedia与更新RAGTIME报告的评测显示：KPR比从源重写或从头再生整合更多信息且更好保留原有内容；其修订文章的问答grounding也优于带搜索的前沿模型。

- **FLEET: From Logits Entropy to Enhanced Trajectories in Text Generation** `[无需训练]` — [2609.27657](https://arxiv.org/abs/2609.27657) | [GitHub](https://github.com/Alexiush/fleet)
  > temperature采样多次取样缺乏对历史生成的感知，语义重复答案比例随采样数上升，收益递减。FLEET将每次生成表示为熵超阈值的稀疏状态轨迹，推断逐token效用分数调整logits，将记忆机制引入生成过程。基准评测同等准确率下实现3倍加速；同等预算下LiveCodeBench Pass@32从59.9%提升至66.2%。贪心解码下完全确定，仅需单次校准，对现有LLM流水线改动极小。

- **MemoryAthena: Adaptive Routing over Latent and Generated Memories** `[MeM]` — [2609.25853](https://arxiv.org/abs/2609.25853) | [GitHub](https://github.com/OLAResearch/ATHENA)
  > 研究记忆能否以生成而非仅检索方式产生效用。MemoryAthena设Engram直接检索（E）、线索生成（GE）、骨干状态生成（GH）三条通路。骨干、记忆、生成器、读取器全部冻结，仅训练轻量因果路由头，以GE、GH相对E的反事实似然优势为监督；采纳的候选经有界插值修改E残差，拒绝时精确回退。问答五任务均值37.65升至39.28，通用NLP六任务均值76.73升至79.13，记忆侧约201M参数。

## 2026年9月25日

- **Parts-of-Speech as Emergent Categories in SAE Latent Space** — [2609.29362](https://arxiv.org/abs/2609.29362) | [GitHub](https://github.com/colinglab/pos-sae-latents)
  > 以词性（PoS）类别为受控测试案例，研究稀疏自编码器（SAE）隐变量暴露何种语言学结构。发现词性区别可从SAE激活中高度恢复，但并不对应「一个隐变量对应一个类别」的原子映射；该可恢复性不可归约为词汇记忆，开放类与封闭类词性差异显著。类别由紧凑的稀疏隐变量群组支持，在 held-out 数据上保持稳定，且相关类别之间存在重叠，表明SAE以分布式、类别依赖的方式定位形态句法信息。

- **IterSynth: Rethinking Deep Search Agents via Role-Decoupled Iterative Synthesis** `[RL]` — [2609.29444](https://arxiv.org/abs/2609.29444) | [GitHub](https://github.com/Tencent/IterSynth)
  > 针对深度搜索代理角色耦合与上下文噪声，提出角色解耦迭代合成范式IterSynth：Planner识别信息需求，Synthesizer将证据整合入演化摘要，以摘要作为搜索持久状态；配套RDPO强化学习算法实现角色级信用分配。在BrowseComp等五个长程搜索基准上，IterSynth-8B均分50.7，超越最强同规模代理+4.2%；作为prompting范式在前沿模型上零样本显著优于ReAct。

- **Neural Spectral Capacity: Measuring and Designing Architectures from Network Specification Alone** `[无需训练]` — [2609.23087](https://arxiv.org/abs/2609.23087) | [GitHub](https://github.com/Optima-CityU/neural-spectral-capacity)
  > 参数量与FLOPs无法刻画架构结构差异，提出神经谱容量NSC：基于权重矩阵奇异值谱的闭式标量，凭架构规格即可计算，无需模型、数据或梯度；配动态规划求解器NSC-DP秒级给出资源约束下最优架构。在七个模型族上架构排序超越参数量、FLOPs及现有training-free代理；两秒发现优于人工设计的Transformer-XL；无校准剪枝LLaMA-7B至5.7B，速度快5900倍。

- **Just Ask Jev: Reinforcement Learning for Calibrated Decisions as a Zero-Shot Detector of AI Alignment Failures** `[RL]` — [2609.29429](https://arxiv.org/abs/2609.29429) | [GitHub](https://github.com/sumleo/RLCDAlignBench)
  > 提出RLCDAlignBench，评测经RLCD强化学习训练的Jev作为对齐失败零样本检测器，覆盖谄媚、越狱、欺骗、提示注入、幻觉等十类失败，横跨44个基准与五个目标模型。核心是将「问什么」与「看什么」解耦：提问措辞与输入字段分开变化。单个通用提问即达0.886中位AUROC，多数基准超越监督基线，人工标注一致性同参考评分器相当，并暴露现有基准标签缺陷，成本比LLM-judge低63倍。

## 2026年9月28日

- **FuseReg: Regularizing Layer Fusion Mitigates the Reconstruction-Generation Gap in Representation Autoencoders** `[扩散模型]` — [2609.31620](https://arxiv.org/abs/2609.31620) | [GitHub](https://github.com/Hongyang-Du/FuseReg)
  > 表征自编码器（RAE）复用预训练视觉编码器特征作为重建与扩散隐变量，但固定的启发式层融合将重建与生成两个受益于不同信息的阶段耦合。FuseReg 改用对编码器层随机子集的训练替代启发式选择，子集采样可显式惩罚对跨层差异的敏感性。ImageNet-256 上单一解码器无需重训即可适配多种融合方式，仅替换解码器使无引导 gFID 降 27%；联合正则化扩散训练两阶段，DiT-Base 上再降 29%。

- **SAGE: Mitigating Long-Horizon Reasoning Biases via Topological Guidance** `[RL]` — [2609.30192](https://arxiv.org/abs/2609.30192) | [GitHub](https://github.com/Susan571/SAGE-NeurIPS2026)
  > 针对稀疏奖励下长程推理的脆弱性，论文以符号闭包分析（SCA）刻画两种偏差：探索偏差使模型偏向局部合理但结构不稳定的分支，复合偏差使局部偏差沿深度累积抑制稀有奖励。据此提出 SAGE 框架：代数稀疏化将候选投影到算子索引的子空间抑制伪分支；双曲结构引导将推理状态嵌入负曲率空间提供稠密深度信号。在 12 个基准、7 个模型家族上优于基线，在开放的 Andrews-Curtis 难题上最高提升 8 倍。

- **SLCA-GRPO: Resolving Cross-Segment Credit Misattribution in Tool-Calling RL** `[RL]` — [2609.29050](https://arxiv.org/abs/2609.29050) | [GitHub](https://github.com/SLCA-GRPO/SLCA-GRPO)
  > 工具调用 agent 的工具调用与用户摘要交织，GRPO 把轨迹级优势广播到所有 token，摘要梯度噪声泄漏进工具决策 token，造成跨片段信用错配。该框架以 Schema 引导的 LLM 模拟器支撑探索，单组 rollout 内按片段解耦优势，层次化奖励把两类优势路由给工具与摘要 token。7B 骨干同预算下超 GRPO 等基线：BFCL +1.36pp、τ²-Bench +9.15pp。

- **Depth-adaptive Inference of Looped Language Models via Continuous Depth Batching** `[无需训练]` — [2608.09444](https://arxiv.org/abs/2608.09444) | [GitHub](https://github.com/kschwethelm/continuous-depth-batching)
  > 循环语言模型以共享层块变次数循环实现深度自适应推理——简单 token 少用算力、困难 token 多用，但循环次数不同的 token 无法共享前向传播，vLLM 等无法批处理。论文提出首个连续深度批处理（CDB）：循环步间组建新批次，管理循环 KV 缓存并预判退出 token 异步备批。Ouro 1.4B 与 Huginn 3.5B 上，全循环架构最适合该方式，CDB 实现最大加速比的 99%。

- **Paragraph Boundaries Are Not White Space: Compression Depth as the Signature of Hierarchical Structure** — [2609.23551](https://arxiv.org/abs/2609.23551) | [GitHub](https://github.com/ShuyangenFrance/hrope)
  > 标准位置编码将位置表示为一维阅读顺序坐标，但阅读顺序并不决定文本层次结构。论文用层次化 RoPE（hRoPE）将段落、句子、token 索引表示为独立通道，固定 token 序列并干预段落坐标，以 token 距离精确估计器测量跨段落注意力。注意力虽普遍被压缩，但随机标签对照同样被压缩（只是更浅）；真正区分真实结构的是压缩深度——更深且随语料变化。压缩深度而非压缩位置，才是段落结构的可复现签名。

## 2026年9月29日

- **Post-Training Leaves Behavioral Shadows on Unrelated Decisions** `[微调]` — [2609.29233](https://arxiv.org/abs/2609.29233) | [GitHub](https://github.com/myboker/ATD)
  > 提出主动无任务蒸馏（ATD），揭示后训练会在无关文本中留下「行为阴影」：仅需教师模型对每个提示输出一个词，学生即可从公共祖先初始化并仅凭提示-词对学到教师后训练获得的能力，无需目标任务样本、教师 logits 或教师参数。以 Qwen2.5-1.5B 的编程实验为例，5664 个样本使 HumanEval+ 提升 5.34 个百分点；该能力迁移在科学知识、常识推理和阅读理解上同样成立，且迁移强度随教师更新强度变化。

- **MassAlloc Attention: Let Attention Allocate Its Own Compute** — [2609.32712](https://arxiv.org/abs/2609.32712) | [GitHub](https://github.com/HKUSTDial/flash-sparse-attention)
  > 提出 MALA（MassAlloc Attention），一种融合注意力原语：全注意力对大量因果得分空间分配了可忽略的归一化质量，而稠密 kernel 仍执行完整后处理路径；MALA 用归一化贡献度分配后得分计算，前向用在线 softmax 归一化器，反向复用最终归一化器推导嵌套保留支撑，训练与推理共用同一容差。8K 等算力对照下平均遗漏质量仅 0.0188%（接近 oracle 的 0.0182%）；1K 至 32K 上下文保持低输出与梯度误差；128K 张量并行下训练前向/反向加速 2.2x/3.0x，推理解码加速 1.6x，0.6B 到 14B 扩展训练密切跟踪全注意力。

- **Improving Test-Time Scaling with Adaptive Looped Transformers** `[无需训练]` `[RL]` — [2609.35748](https://arxiv.org/abs/2609.35748) | [GitHub](https://github.com/thu-nics/TaH)
  > 研究循环 Transformer 的测试时扩展（准确率随解码 FLOPs 翻倍的增益斜率），发现固定深度循环把额外迭代浪费在每个 token 上，而多数 token 并不受益。提出 TaH2：通过后训练联合优化主干网络与迭代决策器，以前瞻深度监督（在线标注继续迭代能否改善预测）让模型只对有收益的 token 加深循环。AIME 基准上准确率-计算斜率较非循环基线提升 53%（2.74 对 1.79），同测试时算力下超越基线峰值约 3.4 分；随最大迭代深度增加，既有循环模型趋于平台而 TaH2 增益持续扩大。

- **Learning Native Reflection in Unified Multimodal Models with Interleaved Reinforcement Learning** `[RL]` `[扩散模型]` — [2609.35767](https://arxiv.org/abs/2609.35767) | [GitHub](https://github.com/waltstephen/UMM-Reflection)
  > 针对统一多模态模型「看图并生图」可自我修正的潜力，提出 UMM-Reflection：对完整反思-修正轨迹做强化学习——兄弟轨迹共享初始图像，用组相对优势比较不同反思策略，单条轨迹级优势同时更新反思 token 与 flow-based 图像修正，信用跨轮次流动且推理时无需外部验证器，克服逐轮信用分配的指数爆炸。BAGEL 上 GenEval 较 SFT 提升 12.05 分，并迁移到 WISE（+10.97）、OneIG-Bench（+3.48）、T2I-CompBench++（+4.63）等未参与训练的基准。

- **Knowing When Thinking Is Not Enough: Teaching Small Reasoning Models to Reason Beyond Their Parametric Knowledge** `[RL]` `[API]` — [2609.34327](https://arxiv.org/abs/2609.34327) | [GitHub](https://github.com/tally0818/FlyBy)
  > 通过干预中间推理态发现：自我精炼只是将概率质量收敛到当前状态可达的解，存在「执行瓶颈」与「知识瓶颈」两种失败模式。据此提出选择性查询框架 FlyBy：先让模型自行推理并诊断未决问题，在知识瓶颈处才查询更强的外部模型。用 SFT 引导多深度查询动作，再以成本感知强化学习校准「是否查询、问什么、花多少」。6 个基准 1158 道难题上，FlyBy-4B 以 45.96% pass@8 超越 Qwen3-14B（41.64%）且服务成本低 2.7 倍；FlyBy-8B 进一步提升至 51.81%。

- **Surprising Success, Repeated Failure: Entropy-Guided Credit Assignment for Exploration in LLM Reasoning** `[RL]` — [2609.33781](https://arxiv.org/abs/2609.33781) | [GitHub](https://github.com/wgcyeo/EAPO)
  > 提出熵引导信用分配方法 EAPO，基于「不确定下的成功难以复现、自信失败容易重现」的观察，对成功与失败非对称处理：成功响应中高熵决策获得更强强化，失败响应中低熵决策受到更强惩罚，同时减弱不确定位置的惩罚以保留恢复机会。EAPO 直接复用现有 rollout 信号重分配响应优势，得到 token 级信用，无需辅助模型、额外采样或特权信息。在多个推理任务及基座、推理两类骨干模型上验证一致有效，代码完全开源。

- **Diffusion Reward Models** `[扩散模型]` — [2609.33803](https://arxiv.org/abs/2609.33803) | [GitHub](https://github.com/thunlp/DRM)
  > 提出扩散奖励模型（DRM），将奖励建模重构为条件密度估计：在冻结的 LLM 编码器之上，轻量级 Diffusion Transformer 将高斯噪声去噪为奖励向量，不对输出分布做参数假设，天然刻画人类偏好的多峰结构。单一架构同时处理多属性回归与成对偏好数据，推理时以 N 个采样形成经验奖励分布，可聚合为标量、方差或分位数。5 个基准上匹配或超越同数据同骨干的基线，并可与规模大得多的判别式、分布式、生成式 RM 竞争；不确定性拒绝采样与下置信界聚合进一步利用分布信息改进奖励决策，下游 RLHF 实验同样验证有效。

- **Rethinking Training-Inference Mismatch in LLM Reinforcement Learning: Where It Arises and How to Correct It** `[RL]` — [2609.32444](https://arxiv.org/abs/2609.32444) | [GitHub](https://github.com/kzhao5/CIS-RL)
  > 研究 RLVR 中 rollout 由推理引擎采样而梯度由训练引擎计算导致的训练-推理失配，提出校准重要性采样（CIS）：以 logit 位移表征失配（softmax 前的可加扰动，分布近似与 token 置信度无关），据此做置信度感知截断——大正位移按单一阈值截断，映射回随置信度收紧的重要性比率上界；理论上有界二阶矩被常数界项替代，偏差由截断超额控制。3 个 MoE 模型、5 个数学推理基准上 CIS 全部取得最高平均分；诊断显示其对低置信 token 施加的截断偏差更小。

- **An RL View of OPD: Least Square Policy Distillation for Sample-Efficient LLM Reasoning** `[RL]` — [2609.35505](https://arxiv.org/abs/2609.35505) | [GitHub](https://github.com/UNCSciML/LSPD)
  > 从强化学习视角研究在策略蒸馏（OPD），建立 OPD 的反向 KL 目标与 KL 正则化策略优化的联系，提出最小二乘策略蒸馏（LSPD）：将值式 RL 的乐观探索与非同策略数据复用引入蒸馏，既保留策略多样性又反复利用已收集轨迹提升 rollout 效率；理论分析给出理想化形式 O(log K) 的遗憾界。6 个数学推理基准上 LSPD 一致超越既有蒸馏基线，Avg@16 平均提升 +1.59；Pass@k（k 至 64）显示其更好地保持了策略多样性；全离线变体仅用前 25% rollout 批次即达到与标准 OPD 相当的性能。

- **Program-Verified Self-Evolution for Vision-Language Models** `[VLM]` — [2609.33855](https://arxiv.org/abs/2609.33855) | [GitHub](https://github.com/ahmedheakl/VQS)
  > 发现自进化 VLM 中多数投票与模型裁判标注的错误率分别高达 24% 和 18%。提出 VQS（可验证 QA 生成）：模型先将图像解析为结构化记录（场景图、图表表、图结构），固定程序据此写出问题并计算答案，模型仅逐条确认程序读取的短事实，声明级校验同时筛选解析器训练目标使其无标注自我改进。人工评估 VQS 答案正确率 94%（多数投票仅 76%）；10 个基准上 2B/4B/8B 的 Qwen3-VL 最高提升 3.18 分并超越各尺度最强自进化基线，三轮训练增益持续扩大（2B 达 3.84 分）。

- **Just MLPs: Efficient Visual State Reconstruction for Multimodal Language Models** `[VLM]` — [2609.34972](https://arxiv.org/abs/2609.34972) | [GitHub](https://github.com/declare-lab/delta-Vision)
  > 针对多模态大模型中视觉 token 序列的计算开销，通过低秩干预发现：阻断视觉到文本注意力后，仅恢复少量方向即可挽回大部分精度，说明相关视觉影响集中在低维子空间；且逐层视觉状态高度可预测，轻量 MLP 可以高余弦相似度、低重建误差近似。据此提出 δ-Vision：以低秩适配器构建逐层视觉记忆，替代视觉 token 的重复 Transformer 演化，同时保留全部视觉 token 供文本检索。图像与视频基准上，δ-Vision 以相当或更低的计算取得高于视觉 token 剪枝基线的准确率，且不像剪枝那样永久丢弃视觉证据。

- **WideSWE: Can Coding Agents Coordinate Changes Across Repositories?** `[API]` — [2609.33382](https://arxiv.org/abs/2609.33382) | [GitHub](https://github.com/ZJU-ACES-ISE/WideSWE)
  > 指出现有编码代理评估局限于单一代码库，而真实软件生态中许多功能与修复需要跨仓库协调变更。构建 WideSWE 评估基准：挖掘并审查 103 个软件生态得到 120 个真实任务（60 修复 + 60 特性），从关联 issue 与 PR 生成提示，并系统改写隐藏测试以兼容多种正确实现。7 种代理配置的全任务成功率仅 10.83% 至 42.50%（Codex CLI + GPT-5.6-sol 最高）。轨迹分析显示代理常遗漏必要变更或半途而废；对比逐仓库独立执行与联合执行，发现独立执行主要补回遗漏工作，联合执行则能利用跨仓库信息指导实现与验证。

- **BaRe-Mem: Bayesian Reliability Memory for Robust and Adaptive Agent Consultation** `[MeM]` — [2609.35551](https://arxiv.org/abs/2609.35551) | [GitHub](https://github.com/declare-lab/BaRe-Mem)
  > 针对多代理系统中顾问能力随任务变化、误导信息反使咨询不如自主推理的问题，提出 BaRe-Mem：基于中心模型内部信念表征在线估计顾问可靠性，从历史交互持续更新，用可靠性估计调节顾问回复影响并指导「咨询还是自主推理」的抉择。9 个基准、6 个中心模型上，BaRe-Mem 对误导性顾问信息比辩论与多数投票更鲁棒，困难任务上在所有误导水平下均不低于自主推理。机制还可扩展到团队工人分配：MuSiQue 上优于按历史成功数路由，并更早识别出能干的工人。

- **Fewer Tokens, More Self-Teaching: On-Policy Self-Distillation for Extreme Visual Token Reduction** `[VLM]` — [2609.32353](https://arxiv.org/abs/2609.32353) | [GitHub](https://github.com/Yrxxxxxxxx1007/LT-OPD)
  > 面向极低视觉 token 预算下的多模态大模型加速，提出 LT-OPD 训练框架：学生仅用极少视觉 token 进行响应 rollout，同模型的冻结全 token 副本在学生自生成轨迹上提供分布监督，实现自然契合的在策略自蒸馏；并引入预算级课程，训练中逐步压低 token 预算以稳定在策略学习。9 个基准上，Qwen3.5-4B 在 5% 视觉 token 保留率下平均性能保持率从 68.6% 提升至 82.3%，同预算下超越无需训练、基于训练与强化学习基线；增益稳定迁移到 Qwen3.5-9B、GLM-4.6V-9B 与 LLaVA-OV-1.5-4B；KV cache 与 prefill FLOPs 均降约 85%。

- **Imprint Reader: From Weight-Update Readout to Behavioral Intervention** — [2609.35261](https://arxiv.org/abs/2609.35261) | [GitHub](https://github.com/biuboomc/SMaRT-Vibe-Alignment)
  > 提出 Imprint Reader，让模型通过语义挂载-读取微调（SaRT）将冻结权重更新「读取」为自然语言描述：把更新挂载到 Reader 上，用免锚点 meta-query 引出描述，并以无变化与随机扰动对照抑制无据陈述。留出更新上联合 Reader 的裁判 Pass@100 达知识 2%、行为 16%，证明可行性并指出跨更新可靠性是下一步。Reader 还可作为目标行为与候选更新差距的可微代理：0.5% 剪枝率下 Reader 引导选择将有害提示拒答率从 57.9% 提升至 64.1%；MetaEdit 仅用行为描述即提升目标行为频率。

## 2026年9月30日

- **Raven: The Harness of Harnesses for Composable Agentic Intelligence** `[API]` — [2609.33439](https://arxiv.org/abs/2609.33439) | [GitHub](https://github.com/EverMind-AI/Raven)
  > 本文提出 Raven，一个「harness 的 harness」开源多智能体生态系统，自动为特定模型和领域构建并演化模块化 harness，把可执行的模型-harness 对视为可组合的智能单元。其 Host Agent 分解目标、匹配子任务、协调依赖并整合结果，Skill Forge 把经验沉淀为可复用流程。理论给出组合扩大可靠任务覆盖的充分条件，长程复杂任务上显著优于现有智能体系统。

- **Omni-IO Skills: Harnessing Your Agent Omni-Native** `[API]` — [2609.31847](https://arxiv.org/abs/2609.31847) | [GitHub](https://github.com/any2any-mllm/Omni-IO-Skill)
  > 本文提出即插即用的 Agent Harness Omni-IO Skills，通过分层 Skills、标准多模态执行接口、依赖感知编排与持久化 Asset Registry，让现有智能体不改模型即具备全模态能力。27 个 Skills 覆盖 38 个任务，在 UniM-90 上把 GPT-5.6 与 Claude Sonnet 5 的输入支持率从约 40% 提至 100%，耦合分数大幅跃升。

- **What Makes World Action Models Generalize? An Empirical Study of Test-Time Future Modeling** `[扩散模型]` `[无需训练]` — [2609.34981](https://arxiv.org/abs/2609.34981) | [GitHub](https://github.com/LeapLabTHU/Simple-WAM)
  > 本文研究世界动作模型（WAM）的泛化来源，发现隐式 WAM 虽在分布内任务上匹配显式 WAM，却丧失了其泛化优势；沿环境扰动、数据效率、任务泛化三轴的对照实验表明差距几乎完全来自第一个去噪步。据此提出 Simple-WAM，把未来建模简化为一次全噪声视频 token 前向传播，并调整训练噪声日程匹配该推理行为，在仿真与真实任务上同时取得显式 WAM 的泛化性能与隐式 WAM 的效率。

- **Think Before You Score: Thinking Reward Model for Visual Generation** `[RL]` `[扩散模型]` — [2609.37372](https://arxiv.org/abs/2609.37372) | [GitHub](https://github.com/bxhsort/Thinking_Reward_Model)
  > 本文提出 Thinking Reward Model（TRM）：先为每个样本制定自适应评分细则，再按细则评估并输出细粒度逐点奖励。针对成对偏好优化导致的分数极化，提出 PD-GRPO，用成对监督提升奖励区分度同时保留逐点打分。实验显示 TRM 在图像生成与编辑奖励建模基准上达开源最优、媲美专有模型，作为 RL 奖励还能持续提升多种视觉生成模型。

- **LLMs are General Asynchronous Agents** `[无需训练]` — [2609.35427](https://arxiv.org/abs/2609.35427) | [GitHub](https://github.com/dvmazur/async_llm)
  > 现代 LLM 智能体遵循「读-想-回复/调工具」的串行循环，无法处理语音助手、监控系统等非顺序输入场景。本文将其泛化为通用异步智能体，提出异步 LLM 框架，允许用户或智能体自身定义具有交叠内存状态、可并发执行的推理协程。实验证明 Qwen 3.x 模型无需任何任务特定训练，即可在该框架下同时处理流式视频理解、电子游戏和监控等多种并发异步任务。

- **EngiWorld: What Can Frontier Agents Deliver in Professional Engineering Environments?** `[API]` — [2609.37686](https://arxiv.org/abs/2609.37686) | [GitHub](https://github.com/Hongcheng-Gao/EngiWorld)
  > 本文推出 EngiWorld，首个围绕完整工程设计闭环构建的基准：1301 个专家任务覆盖 CAD、CAE、CAM、BIM、EDA 等六大领域、26 个专业软件平台，含 GUI 与 CLI 双接口。配套产物中心化评估，用统一验证器程序化检查几何有效性与物理可行性，按规格达成度连续打分。七个前沿模型差距显著：最强 EngiScore 仅 44.3，跨软件任务成功率仅 3.6%。

- **OmniTaskonomy: When Does Visual Generation Improve Visual Understanding?** `[VLM]` — [2609.38079](https://arxiv.org/abs/2609.38079) | [GitHub](https://github.com/para-lost/OmniTaskonomy)
  > 本文回答「视觉生成监督何时、如何提升视觉理解」。控制配对的图生图（I2I）与图生文（I2T）任务发现，正确配方下 I2I 训练能提升 I2T 性能且随数据量增大收益更大。进一步构建 OmniTaskonomy 分类法，涵盖 19 个 I2I 任务与 25 个 I2T 能力，绘制出选择性、任务依赖的迁移图谱，并发现梯度对齐强度与下游迁移收益正相关。

- **Asking for What Was Never Requested: Horizontal and Vertical Proactivity in Agents** `[微调]` — [2609.37236](https://arxiv.org/abs/2609.37236) | [GitHub](https://github.com/dolev31/ProactiveInquirer)
  > 本文研究智能体主动性的内容维度：横向主动性追问上下文已隐含的信息，纵向主动性追溯早期证据揭示的需求。作者从基准自身任务分解恢复需求图，无需模型裁判即可从对话记录评分。提出 Q&D 训练提问器偏好「续写能检索更多所需证据」的问题。三个多跳问答基准上，同等检索开销下训练后的提问器超越同模型 prompting 版本，两项任务上胜过 15 倍大的模型，迁移到客服与零售场景同样有效。

- **HybridCUA: Learning to Orchestrate GUI and CLI for Computer-Use Agents** `[RL]` `[微调]` — [2609.38008](https://arxiv.org/abs/2609.38008) | [GitHub](https://github.com/ZJU-REAL/HybridCUA)
  > 本文主张下一代计算机使用智能体应结合 GUI 的通用性与 CLI 的效率。构建数据管线生成 GUI 单用、CLI 单用与交错三类轨迹，得到含 5K 混合轨迹和 3K 验证 RLVR 任务的 HybridCUA-8K 数据集，训练先 SFT 再用 CLI 感知奖励做 RL。HybridCUA-9B 在 OSWorld 上达 53.6% 准确率，较基座提升 14.8 个百分点，并跨平台泛化。

- **FocusVTC: Efficient and High-Performance Visual Text Compression with Adaptive Resolution** `[长文本]` `[VLM]` `[RL]` — [2609.36651](https://arxiv.org/abs/2609.36651) | [GitHub](https://github.com/fangzhi-zhong/FoucsVTC)
  > 视觉文本压缩把文本渲染为图像以降低长上下文成本，但固定分辨率造成压缩率与可读性的两难。FocusVTC 用低 DPI 全局视图叠加选择性区域增强并融入推理，构建 29.4K 条关联页码与包围盒的 REL-CoT 数据，先多分辨率 REL-SFT 教模型定位相关区域，再用 GRPO 学习何时增强。RULER v1 上以 2.9 倍压缩取得 87.4 分，端到端延迟加速 2.79 倍。

- **EasyPPO: Stabilizing the Critic Is Key** `[RL]` — [2609.36802](https://arxiv.org/abs/2609.36802) | [GitHub](https://github.com/EasyPPO/EasyPPO)
  > 本文发现 critic 是 LLM 强化学习中 PPO 不稳定的主要来源，识别两种失效模式：过滤截断 rollout 使目标变成以完成为条件的奖励；异质回报噪声使高方差 prompt 主导更新。EasyPPO 提出 actor-only 超长过滤、回报噪声加权回归与更小的 critic 批次，在 FrontierCS、AIME24 等任务上全程稳定，全面优于 PPO、VAPO 等基线。

- **Context Language Models** `[MeM]` `[RL]` — [2609.37725](https://arxiv.org/abs/2609.37725) | [GitHub](https://github.com/facebookresearch/context-language-models)
  > 本文提出 Context Language Models（CLM），让语言模型原生管理自身上下文：把上下文视为文件并允许无限制更新，自主学习应保留哪些信息。零样本构建的 CLM 已超越 SOTA 上下文管理策略：BrowseComp-Plus 准确率升 11.4% 且 FLOPs 减 21.5%；还支持指令引导与在线强化学习（升 47.6%），并配套推理加速方案。

- **AutoRef: Harness Optimization for Agentic Multi-Reference Image Generation** `[API]` — [2609.35530](https://arxiv.org/abs/2609.35530) | [GitHub](https://github.com/KuOnoda/AutoRef)
  > 多参考图像生成中，模型常遗漏或重复参考主体、画面生硬拼贴，而手工设计生成 harness 性能差异大且难以预测改进。本文提出 AutoRef：在冻结所有模型的前提下，由编码智能体迭代重写 harness 代码，自动优化参考图像解读、生成与诊断输出的全流程；它将反馈任务与候选选择任务分离，并从选择任务排名前列的 harness 束继续搜索，发现了明显优于人工设计的 AutoRef-Harness。

- **Selecting The Most Informative Tokens in Natural Language Autoencoders** — [2609.37040](https://arxiv.org/abs/2609.37040) | [GitHub](https://github.com/federicotorrielli/nla-token-selector)
  > 自然语言自编码器能把语言模型内部激活翻译为可读解释，但逐 token 解释成本高昂。本文基于 470 万条关于提示注入与隐瞒行为的解释，比较模型计算信号与仅依赖对话结构训练的排序器：后者通常选出更相关的解释位置且无需额外前向传播。四个数据集中三个只需解释 5% 的位置即可保留几乎全部成功率；预训练 verbalizer 还能无额外训练恢复模型经微调学会隐瞒的词。

- **Routing Should Pay for Itself: Sparse Supervision for Economical LLM Routing** — [2609.37402](https://arxiv.org/abs/2609.37402) | [GitHub](https://github.com/LAMDA-Model-Reuse/SaveRouter)
  > LLM 路由需在部署前执行多个候选模型收集质量反馈，监督成本高。本文发现路由质量远早于收集完全部反馈就已饱和，提出 SaveRouter：选择性获取有信息量的模型反馈、在相关查询间共享能力信息并保留查询级细化。联合计入监督开销与服务节省的评估下，仅用约 33-41% 的训练反馈即保持甚至更优的路由质量，盈亏平衡部署量较最快传统路由器降低约 1.9-9.5 倍，且更多监督并非总是经济最优。

- **Chinese-Jev: Bringing System One Model to Chinese-Language Tasks** `[微调]` — [2609.36965](https://arxiv.org/abs/2609.36965) | [GitHub](https://github.com/gulucaptain/Chinese-Jev)
  > System One 模型为重决策任务提供了高效替代，但现有 Jev 中文决策能力有限。本文推出 Chinese-Jev：统一数据管线把异构中文标注转为候选选项上的概率目标，采用轻量仅编码器骨干与决策导向训练，先在千万级通用语料上预训练，再针对医疗、法律、金融微调，并发布基准 CJ-Bench。预训练后通用任务准确率超闭源 Jev 1.24%，推理加速 20.3 倍；领域微调再提升 4.0%。

- **TGRL: Temperature-Grouped Reinforcement Learning for Efficient Exploration in LLMs** `[RL]` — [2609.33589](https://arxiv.org/abs/2609.33589) | [GitHub](https://github.com/1229095296/TGRL)
  > 本文提出温度分组强化学习 TGRL，把温度诱导的 rollout 多样性转化为训练信号：对每个 prompt 将采样组分为低温与高温子集，用奖励对比估计探索收益，再借两温度缩放 next-token 分布的 JS 散度把组级信号分配为 token 级信用。不扩大采样预算即可最高提速 36%；11 个基准上数学均分提升 1.6%，CodeForces 评分提升 196.7。

## 2026年10月1日

- **AREX-2: Advancing Self-Improving Agents through Long-Horizon Reflective Tasks** — [2609.38288](https://arxiv.org/abs/2609.38288) | [GitHub](https://github.com/VectorSpaceLab/AREX-2)
  > 提出AREX-2，将LLM智能体的自改进能力分解为反思与长程执行两个域无关的互补能力，可在监督充分场景习得。研究者在机器学习与算法编程任务上合成带可验证反馈的长程改进轨迹，训练基于Qwen3.8-27B的智能体，MLE-bench Lite达81.8、Frontier-CS达70.7，并迁移到深度研究任务（BrowseComp 84.0、GAIA 92.2），且随迭代轮数持续提升。

- **EvoDuet: Bilevel Co-Evolution of Web Searching and Task Solving for Scientific Discovery** `[无需训练]` `[API]` — [2609.40340](https://arxiv.org/abs/2609.40340) | [GitHub](https://github.com/Open-Galapagos/EvoDuet)
  > 提出EvoDuet双层优化方法，在模型参数固定下共同进化解决方案与搜索查询，解决LLM进化搜索因知识缺口停滞的问题。检索门控评估知识缺口并选择检索、复用或跳过；内层优化查询并排序文档，外层并行生成候选并记录结果。21个任务上，OpenEvolve归一化增益在GPT-5.6-Luna下从74.1%升至78.0%，Gemini-3.8-Flash下从61.3%升至82.3%，8个任务超越此前最佳。

- **Learning Meta-Skills for Agent Harness Design in Test-Time AI4AI** `[无需训练]` `[API]` — [2609.38143](https://arxiv.org/abs/2609.38143) | [GitHub](https://github.com/qiancheng-apodex/MetaSkill-AI4AI)
  > 研究测试时AI4AI：Builder在权重固定下学习为Target构建更优执行环境。提出Meta-Skill原则，规定何时需要支持及提供何种资源；Builder从Target开发集反馈学习原则，再用冻结技能库为未见任务构建harness。在Harness-Bench和NewtonBench上，完整技能库比无技能构建提升8.95个百分点，比直接交给Target提升12.02个百分点。

- **EVOKE: Eliciting World Knowledge in Agents for Transferable Decision-Making** `[微调]` — [2609.38334](https://arxiv.org/abs/2609.38334) | [GitHub](https://github.com/Gnonymous/EVOKE)
  > 指出LLM智能体在数字环境中已内化大量世界知识，问题从获取知识转为激发知识，而常规后训练在单一目标监督下助长依赖表层上下文习惯的策略。提出EVOKE后训练方法：固定环境状态与交互历史，让策略在替代目标下对相同候选动作排序，以目标多样性迫使策略编码可恢复的世界模型。理论证明跨多样目标均胜任的策略必编码可恢复世界模型，实验中agent在未见环境的决策迁移显著提升。

- **More Choices, Fewer Decisions: Ordinal-Scale Bias in JEV-like Direct-Decision Models** `[微调]` — [2609.38827](https://arxiv.org/abs/2609.38827) | [GitHub](https://github.com/Glax147/jev_ordinal_scale_bia)
  > 分析JEV等直接决策模型对序数尺度的使用偏差：ANLI中JEV将38.8%预测归入Neutral（占其错误51.3%）；36个序数数据集上决策仅利用67-76%的有效gold支持（标称任务87-102%），尺度细化至K=14后利用率降至26-75%。关键发现是该压缩是习得的——BA-LoRA后训练将8个监督尺度上gold相对利用率从约47%提至86%，模型可学会忠实使用序数尺度。

- **RSIGame: Autonomous Agentic Game Development with Recursive Self-improvement** `[API]` — [2609.39045](https://arxiv.org/abs/2609.39045) | [GitHub](https://github.com/WenyiWU0111/RSIGame)
  > 提出RSIGame自主agent化游戏开发框架，通过递归自改进突破可玩但质量停滞的瓶颈。局部循环采用探索-诊断-改进范式：广泛探索游戏、排序诊断问题、基于证据修复，演化式清单持续积累测试指引；全局循环跟踪质量、保存最优检查点并检测饱和回退。在140个GameCraft-Bench任务、两种引擎和五种生成器上持续提升游戏质量，并可将成功经验训练内化到生成器。

- **DC-SAE: Deep Compression Semantic Autoencoder for Faster Diffusion Convergence** `[扩散模型]` — [2609.39222](https://arxiv.org/abs/2609.39222) | [GitHub](https://github.com/DAGroup-PKU/DCSAE)
  > 针对高压缩tokenizer加剧扩散训练收敛慢的问题，提出解耦紧凑语义自编码器DC-SAE：宏观上用语义编码器实现更高压缩率，另配像素级编码器保留低层细节保证高保真重建，兼顾高压缩与扩散快速收敛，克服现有表征自编码器压缩率有限且丢失像素细节的不足。图像生成实验表明DC-SAE性能强劲，为高压缩潜空间生成模型提供效率与保真兼顾的方案。

- **LoopVL: Recurrent Visual Intelligence** `[VLM]` — [2609.38426](https://arxiv.org/abs/2609.38426) | [GitHub](https://github.com/Tier-Flow/LoopVL)
  > 探索Loop Transformer向视觉语言模型的扩展。LoopVL结合模块循环与模型循环计算，通过共享模块迭代更新统一的视觉-语言状态，从零经语言预训练、多模态训练和后训练三阶段训练。在同规模及更大非循环模型对比中，LoopVL在多模态理解与视觉推理基准上更优，并观察到跨循环轮次视觉注意力的显著转移——视觉顿悟时刻，为循环式视觉-语言建模提供实践证据。

- **CUA-SWE: When Computer-Use Agents Meet Visual Software Engineering** — [2609.32600](https://arxiv.org/abs/2609.32600) | [GitHub](https://github.com/kingofspace0wzz/cua-swe)
  > 提出CUA-SWE基准、环境与评测流程，研究计算机操作agent与软件工程结合的完整开发过程：真实开发需运行软件、操作界面、视觉检查并据此决定修改，而编码agent与计算机使用agent多被孤立研究。任务覆盖四个软件工程领域，要求agent在同一任务中修改代码配置、执行命令、操作运行中软件并检查视觉反馈，还考察规格仅能通过应用视觉界面获取时agent能否完成，每个任务含确定性专用测试验证结果。

- **Synthetic Pre-pretraining Survives Scale, but Not as a Grammatical Prior** — [2609.39827](https://arxiv.org/abs/2609.39827) | [GitHub](https://github.com/gucci-j/verify-ppt-at-scale)
  > 系统检验预预训练（PPT）在更大规模下的有效性与机理。此前认为PPT收益源于语法先验，但仅在不超过1B参数、2B token预算验证。本工作在5个PPT任务、4种数据混合、500M至7B规模及最高100B token预算上研究，发现下游性能与token效率收益规模化后依然存在（3B节省至少21B PT token），但无一致证据支持语法先验解释，收益实际来自改善长程检索的PPT任务。

- **Not Every Token Is Worth Distilling: Selective Supervision for Direct-OPD** `[RL]` — [2609.29142](https://arxiv.org/abs/2609.29142) | [GitHub](https://github.com/Luli3220/S2D-OPD)
  > 揭示直接在线策略蒸馏（Direct-OPD）的缺陷：token级log-ratio奖励只度量相对变化，教师两检查点对学生token的概率质量同时消失时奖励仍可不变——构造证明奖励与更新不变而JSD及双向KL趋零。提出S2D-OPD：按教师-参考JSD排序学生状态，仅保留每回复top 10%高散度状态的监督。两组教师、1.7B至8B四个学生上准确率一致超越稠密Direct-OPD。

- **Rubric Rewards from Item Response Theory** `[RL]` — [2609.35646](https://arxiv.org/abs/2609.35646) | [GitHub](https://github.com/milad1378yz/rrt)
  > 针对rubric评判聚合为标量奖励的缺陷（不同判定模式得相同奖励、固定分值不反映区分力），提出Rubric Response Theory：当准则是共享目标的单调指标时，用双参数项目反应模型将判定模式视为标量质量的证据，似然得分最大化局部信噪比；RPN网络读取提示与准则文本预测难度与区分度，随策略分布在线适配，同时减少judge请求数，提升RLVR奖励信号质量。

- **Rethinking Latent Visual Reasoning: Grounding Latent Reasoning in Visual Evidence** `[VLM]` `[RL]` — [2609.34563](https://arxiv.org/abs/2609.34563) | [GitHub](https://github.com/xixiaouab/ReaLVR-code)
  > 针对多模态大模型潜视觉推理（LVR）的「潜证据-信用鸿沟」：分析发现潜token对改变答案的图像扰动响应微弱，根源是GRPO只有最终答案奖励，无法指导保留哪些视觉证据。提出ReaLVR：将视觉证据监督引入模型自身自由运行的潜轨迹，对比正确与错误答案定位需加强监督处，对比相关与不匹配证据明确应保留内容。三个模型家族上一致超越现有LVR基线。

- **How Much Is an AI Token Worth? Scaling Laws for Wild AI-Generated Web Text** — [2609.40295](https://arxiv.org/abs/2609.40295) | [GitHub](https://github.com/pangramlabs/WildAI)
  > 研究野外AI生成文本对预训练的影响：FineWeb过滤后2026年6月网页数据仍有27.5% token为AI生成，多源、面向人类、无标签混入语料。预训练800个模型拟合scaling law：数据受限模型初期加AI token降低人文本loss但很快反转为损害，高预算模型几乎立即受损；经典scaling law无法预测，提出含收益与损害项的新law刻画AI token价值随规模变号。

## 2026年10月2日

- **Beyond Memory: Harnessing Long-Horizon Agents with Explicit Belief States** `[MeM]` `[无需训练]` `[API]` — [2610.01415](https://arxiv.org/abs/2610.01415) | [GitHub](https://github.com/luoyu100/PoS)
  > 提出推理时智能体框架PoS：构建并持续维护显式信念状态作为决策上下文，每个信念融合当前世界状态估计与未解决任务需求；通过一致性验证与任务进度监控检测「信念陷阱」，并按陷阱模式定制恢复策略。在四个执行与诊断基准、三种LLM骨干上均取得最高整体性能，消融验证了各组件作用，且对上下文增长表现出韧性。

- **Sharpening Tax in Post-Training** `[RL]` — [2610.01509](https://arxiv.org/abs/2610.01509) | [GitHub](https://github.com/changdaeoh/sharpening-tax)
  > 提出Sharpening Tax诊断指标，量化LLM后训练损失的测试时扩展性。研究发现预训练LLM搭配轻量推理框架即可胜任智能体任务：单次准确率虽低，但充足采样预算下pass@K覆盖率常超后训练模型。在4个家族14对模型、3个智能体基准上验证该税普遍存在，并提出即插即用的贝叶斯采样器PTGS按题目难度自适应温度，训练中支付更少的锐化税。

- **Make Sparse Rewards Count: Density-Aware Reward Aggregation for Multi-Reward RL** `[RL]` — [2610.00574](https://arxiv.org/abs/2610.00574) | [GitHub](https://github.com/zhaihaotian/DARA)
  > 研究多奖励RL中的批次级信号失衡：定义优势能量并证明理想GDPO归一化下其与奖励活跃组密度成正比，据此推导逆平方根密度校正，提出密度感知奖励聚合DARA，为活跃频率低的奖励信号赋予更大权重，且不改变底层策略优化目标。在工具调用与数学推理上，DARA比GDPO更快学习目标行为：格式合规最多节省26%训练步数，长度合规最多节省65%步数，最终性能保持竞争力。

- **CorrGRPO: Correlation-Normalized GRPO for Multi-Reward Learning** `[RL]` — [2609.36820](https://arxiv.org/abs/2609.36820) | [GitHub](https://github.com/HKUST-KnowComp/CorrGRPO)
  > 指出GRPO多奖励归一化中，总奖励方差等于所有奖励两两协方差之和，大尺度相关奖励会主导归一化、压制小尺度奖励信号。提出CorrGRPO，将成对协方差归一化为皮尔逊相关系数，在保持中心化总奖励不变的同时，平衡不同尺度奖励对归一化的影响，使优势幅度自适应奖励相关性。在代码生成、工具调用与智能体安全三个多奖励任务、0.5B至8B参数模型上均优于GRPO及其他变体。

- **Multimodal Flow: Unified Flow Modeling of Language and Vision in Embedding Spaces** `[扩散模型]` `[VLM]` — [2609.40362](https://arxiv.org/abs/2609.40362) | [GitHub](https://github.com/hustvl/Multimodal-Flow)
  > 提出全连续多模态生成模型Multimodal Flow：将文本块与图像组织为有序连续超块，以共享块因果流骨干通过Flow Matching学习单一向量场，联合注意力实现跨模态交互，避免视觉量化瓶颈与模态特定目标。MF-1仅用150B预训练token，GenEval与DPG-Bench平均82.8分，VQAv2、MMBench与POPE达75.3分，与训练数据多得多的统一模型相当。

- **Pretrain Once, Route Anywhere: Towards a Foundation Model for LLM Routing** — [2609.37362](https://arxiv.org/abs/2609.37362) | [GitHub](https://github.com/LAMDA-Model-Reuse/RouteFM)
  > 从基础模型视角研究LLM路由：RouteFM通过学习刻画匿名候选模型的行为上下文、推断其面向目标的能力，将路由决策与固定模型身份及单一环境解耦。经异构路由环境上的情景式预训练后，冻结的路由器仅凭少量行为证据即可泛化到新领域、新模态、新候选池与新上下文预算。在预训练未覆盖的MMR-Bench上，仅以每候选8次观测即超越最强基线2.23个质量点，行为证据越受限时优势越大。

- **Removing the NEEDLE in the Haystack: Backdoor Removal in LLMs via Weight Orthogonalisation** `[无需训练]` — [2610.00348](https://arxiv.org/abs/2610.00348) | [GitHub](https://github.com/LocaiLabs/NEEDLE)
  > 提出无需训练的后门移除方法NEEDLE：识别触发词后，利用激活向量估计后门方向与拒绝子空间，对权重依次做正交化，在抑制后门行为的同时避免拒绝相关表示偏移，无需干净参考模型与原始投毒训练数据。跨多个模型家族与攻击类型的实验显示，NEEDLE取得最低平均攻击成功率（代码注入攻击上为0%），KL散度最低，模型能力与安全性几乎不受影响。

- **ActiveSaddler: Automated Curriculum Learning for Agent Harness Optimization** `[API]` — [2610.00906](https://arxiv.org/abs/2610.00906) | [GitHub](https://github.com/krafton-ai/kira)
  > 将智能体harness优化中固定的训练场景选择形式化为自动课程学习问题，提出ActiveSaddler：把反复出现的失败抽象为可复用的失败模式臂，估计各臂的潜在学习进度，自适应平衡巩固已知弱点与探索未见场景，使课程随harness共同演化。在GAIA2与Terminal-Bench 2.0上，测试Pass@1较固定场景顺序的同一优化器分别提升4.4与7.5个百分点。

- **Generalization Is Stability, Not Accuracy: Multi-Axis Evaluation of LLMs** — [2610.01428](https://arxiv.org/abs/2610.01428) | [GitHub](https://github.com/Mahmoudbj48/SAGO)
  > 提出稳定性感知泛化目标SAGO：在单样本层面、跨输入变体与多个行为轴上测量模型对同一输入的行为变化，覆盖生成一致性、内部激活、置信度与响应镜像等维度，避免将泛化简化为可被窄化训练操纵的单一分数。对常用模型的测量显示普遍存在统计显著的泛化不稳定性：没有模型在所有轴上均匀泛化，各行为轴捕捉独立的失效模式，跨数据集变化甚至可以逆转模型排名。

## 2026年10月5日

- **Does Learning Protein Folding Generalize to Broader Reasoning?** `[微调]` — [2609.38879](https://arxiv.org/abs/2609.38879) | [GitHub](https://github.com/GENTEL-lab/Fold2Reason)
  > 探讨学习蛋白质折叠能否赋予语言模型可迁移的通用推理能力。构建蛋白质衍生问答数据集与后训练配方Fold2Reason：经语言头预测离散结构答案，并从共享表示解码三维几何。FoldBench上结构预测得分为Qwen3.5-9B的2.7至3.5倍；在10个空间、图、科学与通用推理基准上宏平均准确率由45.09%升至48.33%且全部正向收益，随机对照增益微弱或为负，表明结构化科学数据可作有效后训练监督。

- **On-Policy Parameter Update Direction Underlies Generalization in LLM Post-Training** `[微调]` — [2609.36659](https://arxiv.org/abs/2609.36659) | [GitHub](https://github.com/ssfgunner/OPSFT)
  > 研究on-policy后训练泛化优势的来源。分析发现SFT沿一致方向更新参数，而on-policy范式持续调整更新方向；据此提出OPSFT，将SFT的参数更新约束到on-policy范式识别出的累计更新方向上，使SFT获得on-policy的泛化能力。该方法兼顾SFT训练高效、可利用高质量轨迹的优点与on-policy范式的强泛化性，在多个基准上得到验证，为后训练优化提供了新原则。

- **Science Utopia? Closed-Loop LLM Simulation of Academic Research Ecosystems** `[API]` — [2610.01257](https://arxiv.org/abs/2610.01257) | [GitHub](https://github.com/Ahren09/ScienceUtopia)
  > 提出持久闭环的LLM智能体模拟框架SciUtopia，研究学术研究生态系统：建模选题、合作、投稿、评审、重投、引用、资助与人员流动等过程，并在模拟年份间维持演化状态，支持反事实实验。61个模拟世界、4万余名研究者产生约40万次发表决策与120万条LLM评审。发现拒稿驱动的重投显著放大评审负担，谨慎探索可平衡引用影响与职业成功，资源不平等可在无累积优势下涌现。

- **VeriHarness: Scaling Agentic Verification for Long-Horizon Tasks** `[API]` — [2610.00972](https://arxiv.org/abs/2610.00972) | [GitHub](https://github.com/google-research/veriharness)
  > 针对长程任务中LLM智能体输出难验证的问题，提出VeriHarness：将生成所用的基础LLM转变为智能体验证器，为其提供工作区、证据工具与可复用验证技能。分歧解决器对照环境证据核查竞争主张，共识挑战者检验共同主张并搜索遗漏需求，指导最终产物的选择与修订。在5个长程工作区基准与2个前沿模型上取得最高选择分数，证据支持的修订再提升6.2至6.4分，验证技能可从失败反馈中自我改进。

- **Multilingual GSM-Symbolic: What determines capability transfer across languages?** — [2610.03367](https://arxiv.org/abs/2610.03367) | [GitHub](https://github.com/centre-for-humanities-computing/multilingual-gsm-symbolic)
  > 提出多语言GSM-Symbolic数据集：3万对跨15种语言逐项匹配的问答对，符号模板可生成数百万变体以防过拟合。据此联合量化跨语言能力迁移的决定因素：模型规模、语言资源、推理能力与类型学距离（β分别为1.77、0.77、0.67、-0.25），如32B模型在马拉地语的表现相当于10B模型在英语。框架可解释92%的语言间变异；模型规模与推理能力可缩小低高资源语言差距，但类型学距离远的语言受益有限。

- **Language Models that Play Chess and Explain Their Moves** — [2610.03695](https://arxiv.org/abs/2610.03695) | [GitHub](https://github.com/queen-project/queen)
  > 提出4B参数国际象棋语言模型Queen，能在特级大师水平对弈的同时解释走法与计划。框架结合编码器-解码器架构与迭代蒸馏：经交叉注意力将沉默专家象棋编码器与指令微调LM结合，以问答课程训练其提取象棋概念；再用贝尔曼更新的自然语言类比迭代改进解释并蒸馏回模型。七轮迭代后Elo提升超900分（1782至2697），对弈与解谜大幅超越前沿模型，参数量少三个数量级，解释质量接近GPT-5.6-Sol。

- **FrugalEvo: Towards Cost-Aware LLM-Guided Program Evolution** `[API]` — [2610.03675](https://arxiv.org/abs/2610.03675) | [GitHub](https://github.com/chchenhui/frugalevo)
  > 指出现有LLM引导进化只优化固定迭代内的性能增益，忽视单位成本收益，提出成本感知框架FrugalEvo：强而贵的LLM探索解题策略，便宜的LLM实现并迭代精炼代码；设计缓存高效的进化流程提升前缀复用，并提出BA-AUC指标衡量固定预算下的解质量。10个数学与系统优化任务上最终解质量匹配或超越现有基线、9个任务BA-AUC更高；圆形装填上仅用1.68美元达到新SOTA。

- **MetaRubric: Learning to Reward for Rubric-Based Reinforcement Learning** `[RL]` — [2610.02824](https://arxiv.org/abs/2610.02824) | [GitHub](https://github.com/metarubric/metarubric)
  > 针对rubric强化学习中评判器对缺失信息仍给高分的「Vacuous Credit」失效模式，提出MetaRubric：交替进行证据感知的策略优化与响应引导的rubric适配。通过改变提示中的一个事实构造反事实对照，仅当响应含充分证据时才计分，每阶段后依策略响应修订标准及权重。多种骨干上PubMedQA准确率较GRPO提升6至20.4个百分点，HealthBench-Hard等医学基准上亦有提升。

- **Looping Beyond Twice: A Scalable Recipe for Looped Mixture-of-Experts** — [2610.01153](https://arxiv.org/abs/2610.01153) | [GitHub](https://github.com/hed-ucas/LOOM)
  > 针对循环MoE扩展收益递减的问题，诊断出两大障碍：循环放大深度诅咒（隐状态方差随迭代累积导致漂移），及专家选择坍缩（路由器跨循环重复选相同专家）。提出LOOM：缩放残差更新约束方差增长、每轮重注入输入嵌入稳定循环；以每轮独立路由器引入不同专家及循环残差增加多样性。100M至1.7B实验可稳定扩展至9至12轮；近等FLOP下700M模型5轮最优，困惑度由18.36降至16.54。

- **Triadic Linear Attention: Three-Dimensional Recurrent States for Long-Context Sequence Modeling** `[长文本]` — [2609.36529](https://arxiv.org/abs/2609.36529) | [GitHub](https://github.com/OliverSieberling/TriadicLinearAttention)
  > 将线性注意力从矩阵值隐状态推广到三阶张量状态：用两个键与一个值的三元外积写入三阶张量状态，再以两个查询分别收缩两个键轴读取；第二键仅增加两个投影便使状态大小成倍增长。该方法兼容数据依赖遗忘、delta rule与分块并行训练。应用于Gated DeltaNet与标量门控线性注意力，显著改进长上下文语言建模与召回，优于其他扩大状态的方案。

- **Local Support Learning** `[微调]` — [2610.02126](https://arxiv.org/abs/2610.02126) | [GitHub](https://github.com/assafbk/local_support_learning)
  > 将大模型灾难性遗忘表述为每个权重矩阵输入空间中的几何问题，据此提出通用后训练框架Local Support Learning：标准适配器照常训练以最小化损失，门控函数仅在自身训练分布的输入激活上启用适配器，使更新局部化。门控基于高斯混合模型，似然在远离训练数据处快速衰减，自然对旧阶段数据保持关闭。实验可解决最高7B参数LLM的遗忘，跨多阶段保留预训练与微调能力，且内存计算高效、超参稳健。

- **Equal Ranking Quality, Different Decisions: Measuring and Reducing Order Dependence in LLM Scorers** `[微调]` — [2608.26762](https://arxiv.org/abs/2608.26762) | [GitHub](https://github.com/thomsonreuters/presentation-dependence)
  > 发现LLM评分器的排序依赖：排序质量相当的五个训练评分器，重排候选后其阈值保留集合重叠仅0.66至0.84，提示层面改动均无法解决。提出顺序一致性SFT（OC-SFT），通过惩罚同一候选在不同排序下评分的分歧，在权重层面减弱该依赖。在passage重排序、回复排序与多文档问答上保持排序质量的同时，所有决策稳定性指标领先全部训练评分器，单次OC-SFT的保留集合重叠超过十次排列平均的蒸馏方法。

- **From Retrieval to Typed Decisions: Calibrated System One Models from Biomedical Sentence Encoders** `[微调]` — [2610.02486](https://arxiv.org/abs/2610.02486) | [GitHub](https://github.com/pritamdeka/sbert2s1)
  > 研究面向检索的生物医学句向量编码器作为类型化决策模型（System One）起点的潜力。提出SBERT2S1，将句向量编码器转为双编码器、cross-head与先验融合残差三种决策模型，并发布BIODECIDE基准与24.3万条训练标签。检索预训练帮助保留先验的PFR头（10/15项）但多有害于C头；C头全面占优，RLCD因奖励归一化放大噪声项而落后交叉熵2.5至3分，无偏留一估计挽回大部分差距。

- **Receiver-Conditioned Latent Communication gives 94% CacheBack** `[无需训练]` — [2609.32046](https://arxiv.org/abs/2609.32046) | [GitHub](https://github.com/agentcacheback/cacheback)
  > 多智能体间传输完整KV缓存随上下文与智能体数线性增长，代价高昂。核心观察：发送方只需发送接收方完成本地任务所需的信息。提出CacheBack——基于发送方注意力权重、无需训练的接收方条件化通信：接收方传递信息需求描述，过滤压缩发送方的KV缓存。FanOutQA上配合Qwen 3移除75%状态，准确率提升14.7个百分点，中位延迟较文本通信降3.2倍，在不同模型家族上均一致有效。

## 2026年10月6日

- **ALoDLM: Adaptively Looped Diffusion Language Models** `[扩散模型]` — [2610.04198](https://arxiv.org/abs/2610.04198) | [GitHub](https://github.com/amazon-science/ALoDLM)
  > 扩散语言模型并行生成快但质量落后于同尺寸自回归模型，本文归因于计算量与 token 难度不匹配。提出 ALoDLM：以 token 自适应的潜变量循环替代统一计算深度，每个去噪步按难度分配计算，可提交的 token 反馈为离散上下文，未解决 token 保留潜状态继续精炼。将计算调度视为潜变量并推导条件 NELBO 联合学习。1.7B 与 8B 规模训练，11 项基准超越同类 DLM。

- **Memadapter: Counterfactual Adaptation Against Memory-induced Sycophancy** `[MeM]` — [2610.05162](https://arxiv.org/abs/2610.05162) | [GitHub](https://github.com/DEEP-JLU/MemAdapter)
  > 长期记忆会使 LLM agent 过度迎合用户的历史观点，且正确的记忆同样可能诱发这种谄媚。提出 MemAdapter 框架自适应整合检索记忆：反事实归纳揭示记忆风险，上下文感知反思按当前任务校准每条记忆的推断影响力，再自适应整合以支持客观推理。实验表明其能有效抵御记忆诱导的谄媚，提升推理的客观性与可靠性。

- **LMBuild: Evaluating LLM Agents for Generating Buildable and Functional Structures** `[API]` — [2610.04292](https://arxiv.org/abs/2610.04292) | [GitHub](https://github.com/Lumos-Jiateng/LMBuild)
  > 现有评估只关注 LLM 生成 3D 结构的几何质量，忽视物理可建造性。提出 LMBuild 基准：将物体表示为含部件分解、关节、材料与装配序列的组合结构，提供交互式构建环境、改造自建 CAD 数据集并融合维基百科知识的 benchmark，及覆盖结构合理性、功能可供性、设计质量与物理实现的评估框架。对 30 个系统的评测揭示了合理性与对齐方面的新发现。

- **Self-Generated Feedback Destabilizes Test-Time Training: A Causal Decomposition of Long-Horizon Adaptation** `[无需训练]` — [2610.05076](https://arxiv.org/abs/2610.05076) | [GitHub](https://github.com/lingjivoo/ttt-ouroboros)
  > 测试时训练（TTT）让模型在推理时把信息存入权重，但当模型从自身输出学习时，每次更新也改变了生成下一个训练样本的模型本身。本文在 128K token 流上证明自生成反馈会使 TTT 失稳：保留生成文本更新会恶化对独立人类文本的预测，三种配置与更新 Qwen3-4B 均如此，而同一机制在真实文本上有效。通过固定生成、记录回放等对照完成因果分解，并提出提交前在真实文本上评估候选状态的机制。

- **Optimizing the Optimizer: Language Models Discover Faster Molecular Relaxation** `[API]` — [2610.06577](https://arxiv.org/abs/2610.06577) | [GitHub](https://github.com/vdeshchenya/autosella)
  > 几何优化是量子化学工作流的主要耗时环节。本文让语言模型智能体自动改写优化器本身，以最小化力调用次数为目标，并设两道门控：拒绝过早停止与不能泛化到未见分子的改进。从最快开源优化器 Sella 出发得到 AutoSella 两个变体，在留出基准上均减少力调用；r2SCAN-3c DFT 级别下仅用 Sella 40.2–77.2% 的力调用即达相同能量下降，且全程未用 DFT 梯度。

- **Towards Looped Models Done Right, Part II: Rethinking at Fixed Points** — [2610.06833](https://arxiv.org/abs/2610.06833) | [GitHub](https://github.com/ifm-ai/xllm-loop)
  > 循环语言模型每次递归都增加训练、解码、预填充与 RL 开销，而当循环状态接近不动点时，到达路径不再重要。据此实现截断反向传播、终端 KV 共享解码、蒸馏学生预填充提速 1.79 倍、RL 更新提速 2 倍。并改进塑造不动点的组件：用带熵项的预测反馈学习深度先验，以正交注入消除输入方向分量干扰。100M 到 1.6B 各规模困惑度均低于 Huginn 先验与现有方案。

- **Representation-Space MMD for Diffusion Language Models** `[扩散模型]` — [2610.06648](https://arxiv.org/abs/2610.06648) | [GitHub](https://github.com/yandex-research/dlm-mmd)
  > 本文提出扩散语言模型的后训练方法：在冻结预训练 DLM 的特征空间中最小化生成分布与参考分布的 MMD。利用单次提取器前向中各 token 位置的上下文特征获得多个观测来估计 MMD；离散模型用策略梯度优化，连续模型直接对潜变量求导，无需完整采样轨迹或辅助模型。实验在 OpenWebText 上同等熵下降低生成困惑度，GSM8K 上取得更优精度-计算权衡，16B DLM 上提升并行度且精度不降。

- **SearchJev: A Fast and Calibrated System-1 Model for Search Agents** `[微调]` — [2610.05107](https://arxiv.org/abs/2610.05107) | [GitHub](https://github.com/EvoScientist/SearchJev)
  > 搜索智能体需频繁做出相关性、证据充分性等短决策，用生成式 LLM 处理既慢又校准差。提出 SearchJev——快速且校准的 System-1 决策模型，直接对合法选项打分而不自回归生成，并用软标签学习校准决策概率。双系统 agent 中它处理短决策，不确定判断委托 System-2。配套基准统一六类搜索决策：质量超同尺寸 Qwen3.5，速度快 5 倍以上，校准误差降 41–74%。

- **Noise Out, Bias In: Targeted Bias Injection in Diffusion Language Models via Closed-Loop Activation Steering** `[扩散模型]` `[无需训练]` — [2610.05894](https://arxiv.org/abs/2610.05894) | [GitHub](https://github.com/Sarim-MBZUAI/dlm_bias)
  > 掩码扩散语言模型在提交前的每个去噪步都暴露答案分布， adversary 可利用这一弱点。本文研究定向偏见注入攻击：用比例-积分控制器在去噪中跟踪目标答案概率，实时闭环调节激活引导向量强度，将冻结 dLLM 引向选定的人口学答案。BBQ 模糊问题上把 LLaDA-8B 对目标群体的偏好从 1.8 提升到 16.7 个百分点，三倍于最强固定强度基线，揭示 dLLM 多步暴露带来的新攻击面。

- **Base Models Can Reason By Taking a Cue From Training Data** `[无需训练]` — [2610.06851](https://arxiv.org/abs/2610.06851) | [GitHub](https://github.com/sophicle/cues)
  > 本文研究训练数据如何在基座模型响应起始 token 与后续推理行为之间建立关联。首先证明固定起始 token 线索即可让基座模型在数学和代码上媲美 RL 模型：如「.\n\nOkay」把 Olmo-3-7B 的 MATH-500 准确率从 42% 提升到 78%。其次 RL 使这些线索更常出现，固定线索可恢复其大部分增益。最后因果干预能把任意词变成有效推理线索，各线索隐状态对应训练集不同文档类型。

- **How to Loop MoE: Flatten the Experts, Untie the Attention** — [2609.35751](https://arxiv.org/abs/2609.35751) | [GitHub](https://github.com/SR-A-W/how-to-loop-moe)
  > 循环 Transformer 以固定尺寸复用计算块，MoE 每 token 只激活少数专家，Looped MoE 如何结合是开放问题。本文给出 Foil：参数与算力固定下，（1）扁平化专家——层数减半、每层专家数与循环数加倍，路由从更大池选择；（2）解绑注意力——每轮循环有独立注意力参数。20B token 时 Foil 模型损失低于基线；100B 时最扁平模型低 0.012 nat，精度更好。

- **From Knowledge Access to Source Learning: Developing Source-Specific Competence** `[MeM]` — [2610.02150](https://arxiv.org/abs/2610.02150) | [GitHub](https://github.com/luchengfu6/SourceLearn)
  > LLM agent 日益依赖持久外部源解决知识密集任务序列，但重复用同一源仍被视为重复访问，而非逐步加深理解的机会。本文研究「源学习」：用持久源模型表示对源的可复用理解。提出 SourceLearn，通过两种机制精炼源模型：自导向源学习主动识别理解缺口并自适应重访源；任务引导源学习利用下游经验揭示知识组织中的缺口与 recurring 需求。实验证明源特定能力可持续积累并提升后续任务表现。

- **Learning to Learn a Language** — [2610.05879](https://arxiv.org/abs/2610.05879) | [GitHub](https://github.com/cbl/prior-fitted-language-model)
  > 本文提出先验拟合语言模型（PFLM）——300M 参数字节级 Transformer，仅在合成非语言先验样本上预训练。给定真实文本前缀，它以冻结权重即时学习预测该语言，训练从不重复同一语言，唯一办法是从前缀推断语言。先验样本具 Zipf 频率、慢熵收敛、长程依赖等自然文本特征。六种语言 Wikipedia 上每字节比特从 8 降至 0.9–2.4；给数字能学会计数、加法，非文本域压缩胜 gzip。

- **Periscope: Extending Frozen Language Models Beyond Their Context Window** `[长文本]` `[无需训练]` — [2610.04047](https://arxiv.org/abs/2610.04047) | [GitHub](https://github.com/mohammad2012191/Periscope)
  > 语言模型以二次复杂度前向读长文，受上下文窗口限制且随长度掉精度。提出 Periscope——免训练推理方法：把文本块排成网格，向冻结模型询问局部连续 span 与跨全文采样 span 上的同一问题，单 token 读出各答案得分；每个答案取局部与跨步最优，全部块的得分免费构成证据图定位证据块。LongBench v2 上只读证据图排名前 9k token 即匹配 32k–1M 各窗口最佳表现。

- **Code2Games: Enabling Coding Agents for Gaming World Generation** `[API]` — [2610.05033](https://arxiv.org/abs/2610.05033) | [GitHub](https://github.com/AIGeeksGroup/Code2Games)
  > 从自然语言游戏意图生成高质量游戏世界需联合推理场景结构、布局、玩法目标、交互实体与可执行逻辑，现有 coding agent 难以维持跨组件一致性。提出 Code2Games 框架：基于同一意图生成的 Blender 基础世界，以共享场景-玩法表示协调场景分析、玩法规划、世界生成与引擎定制；再适配到 Unreal Engine 5，并以执行引导重建借助编译诊断与玩法测试消解不一致。

- **The Missing Primitive: Diagnosing and Repairing Mathematical Reasoning in Large Language Models** `[微调]` — [2610.02191](https://arxiv.org/abs/2610.02191) | [GitHub](https://github.com/taco-group/Math-Primitive)
  > LLM 在 frontier 数学问题上表现出色，但其是否具备结构化的数学理解仍不清楚。本文提出「数学原语」概念与基准，从发现、生成、消化、执行四个维度探测数学理解。诊断发现解题准确率掩盖了差异巨大的能力画像，原语可解锁大量潜在执行能力，发现（Discovery）是数学推理的主导瓶颈，且发现受限的失败尤其容易修复。据此提出原语特权自蒸馏框架，将原语引导的推理选择性迁移进学生模型并验证有效。

- **PaLoRA: Paced Low-Rank Adaptation for Continual Learning** `[微调]` — [2610.04226](https://arxiv.org/abs/2610.04226) | [GitHub](https://github.com/liyuxuan-github/PaLoRA)
  > LoRA 持续学习方法普遍用小学习率启发式限制梯度幅度，但缺乏理论指导。本文揭示：即使零空间投影等方向约束下，有限精度更新仍沿多方向泄漏进累积先验子空间；小学习率无法阻止遗忘随历史知识有效秩增长而加剧。在各向异性泄漏模型下导出 pacing law，刻画最优幅度限制应随有效秩自适应增长以平衡稳定性与可塑性。据此提出 PaLoRA：压缩历史更新并自适应调节缩放幅度，多个持续学习基准上验证有效。

- **TextReg: Mitigating Prompt Distributional Overfitting via Regularized Text-Space Optimization** `[API]` — [2605.21318](https://arxiv.org/abs/2605.21318) | [GitHub](https://github.com/luchengfu6/TextReg)
  > 提示优化方法用 LLM 反馈迭代改写提示，但结果往往变长、累积窄化的样本特定规则，超出训练分布后泛化差。本文将该失败形式化为提示分布过拟合，提出表示低效性双因子度量，把低效分解为容量成本与范围窄化并归因于二者耦合增长。提出 TextReg 框架，以正则化文本梯度实现软惩罚，结合梯度净化、语义编辑正则与正则化引导更新。多个推理基准上 OOD 泛化显著提升，较 TextGrad 最高 +11.8%。

- **OmniConfess: Eliciting Token Confessions to Mitigate Omni-Modal Hallucination** `[VLM]` `[无需训练]` — [2610.02999](https://arxiv.org/abs/2610.02999) | [GitHub](https://github.com/RongHuiQiang/OmniConfess)
  > 全模态大模型统一处理文本、图像、音频、视频，但生成依赖错误证据时会产生幻觉，现有免训练方法很少揭示哪个证据支撑了生成承诺。提出 OmniConfess：固定候选回答，在受控通道级证据干预下以 token 分辨率重新打分，产生逐 token 逐通道「自白」揭示证据依赖，据此保留有依据内容、纠正错误承诺。配套基准含 3540 例、六个数据集，覆盖四种模态与判断/自由生成任务，均有效缓解幻觉。

## 2026年10月7日

- **EVISKILL: Grounding Skill Evolution in Replayable Evidence** `[API]` `[MeM]` — [2610.05030](https://arxiv.org/abs/2610.05030) | [GitHub](https://github.com/Zhouyaner/Eviskill)
  > 现有经验驱动的智能体技能演化方法容易丢失支撑技能修改的行为证据与任务上下文，且全局验证结果无法细粒度判断局部改动的合理性。本文提出EVISKILL框架，将技能演化建立在可重放的证据之上：记录支持每次修改的行为轨迹与任务上下文，并支持基于证据的局部验证与增量持久化，使局部有依据的修正不会因整体回滚而被丢弃。实验表明，该方法在多个智能体任务上提升了技能积累效率与任务成功率，减少了重复犯错。

- **From Evidence to Action: How Tool-Using Agents Fail** `[API]` — [2610.07753](https://arxiv.org/abs/2610.07753) | [GitHub](https://github.com/caoshidong66/safeact)
  > 工具使用型智能体会对外部状态产生实际影响，但结果正确并不保证其行动有事先建立的证据支撑。本文系统研究证据到行动链条在何处断裂，覆盖从决策、单步执行到多步依赖工作流的各个环节，并在十种模型与执行框架组合上进行实验。发现静态行动评估能力强不代表交互执行可靠：失败常始于执行前的不完整调查或未建立证据就行动；单步执行较可靠，多步工作流则暴露出额外的级联失败。开源了safeact测试环境与分析代码。

- **HuatuoGPT-3: RL-Only Domain Adaptation from Base Models** `[RL]` — [2610.05966](https://arxiv.org/abs/2610.05966) | [GitHub](https://github.com/FreedomIntelligence/HuatuoGPT-3)
  > 领域适配的主流做法是SFT加RL多阶段管线，但SFT冷启动可能降低探索多样性并引入额外复杂度。本文提出仅依赖RL的领域适配方法OnePO，从基座模型直接出发，针对纯在策略RL的冷启动困难与混合策略RL中教师信息学习慢、陈旧教师输出阻碍后期提升两大失败模式，分别设计了解决方案。在医疗领域评测上，OnePO从基座模型直接训练达到甚至超过SFT加RL管线的水平，验证了RL-only适配的可行性。

- **Selection-Based Structured Reasoning: Toward Efficient Multimodal Search Agents** `[VLM]` — [2610.01892](https://arxiv.org/abs/2610.01892) | [GitHub](https://github.com/zfy0314/ssr-unofficial)
  > 多模态智能体常在每步行动前生成自由文本推理，小模型推理冗长且对行动生成指导有限，推理开销大。本文提出基于选择的结构化推理框架SSR，将开放式生成式推理重构为从预定义的可复用自然语言推理候选中进行选择，按当前上下文似然选择候选，无需辅助任务头。该方法显著降低了推理时的生成开销，同时在多模态搜索智能体任务上保持了与生成式推理相当甚至更优的任务成功率，让小模型也能高效完成多步搜索。

- **GUI-HARVEST: Self-Improving GUI Agents through Evidence-Driven Harness Evolution** `[API]` — [2610.00948](https://arxiv.org/abs/2610.00948) | [GitHub](https://github.com/GaryYang12345/GUI-HARVEST)
  > 围绕GUI模型的可执行harness决定了观测如何组装、动作如何执行以及验证恢复与终止如何控制，但自动优化GUI harness面临模型意图与视觉效应对齐、可变执行结果下诊断失败、跨任务提炼复发失败模式三重耦合挑战。本文提出GUI-HARVEST自动harness优化器，使冻结骨干模型的GUI智能体能够自我改进：将诊断建立在观测到的动作效果之上，自动识别复发失败并转化为可复用的运行时修改。实验表明该方法在多个GUI任务集上持续提升任务成功率。

- **Making LLMs Say What They Think: Measuring and Improving CoT-Interpretability Alignment** — [2609.38972](https://arxiv.org/abs/2609.38972) | [GitHub](https://github.com/yihuaihong/CIA-minimal-repro)
  > 思维链常被当作大模型推理过程的代理，但越来越多的证据表明CoT往往不能反映模型内部计算，且改动CoT可能不影响最终答案。本文提出CoT可解释性对齐指标CIA，用可解释性工具检测到的内部推理策略与CoT文本之间的一致程度来衡量这种对齐，并在两跳问答、提示干预、整数乘法三类任务上评估了多个开源模型。分析揭示了CoT与实际计算错位的系统性模式，并给出了改进对齐的方向与最小复现代码。

- **Understanding and Enhancing Backdoor Persistency in LLM Agent Post-Training** `[微调]` `[RL]` — [2610.07510](https://arxiv.org/abs/2610.07510) | [GitHub](https://github.com/uiuc-kang-lab/PersistBD)
  > 开发者通过良性后训练适配第三方模型构建智能体，本文研究供应链威胁：攻击者提供带隐藏后门的模型，特定输入模式触发恶意输出，聚焦于软件工程智能体，考察后门能否在开发者的SFT与后续任务级RL中存活。实验发现良性SFT会显著降低攻击成功率，但随后的RL常保留残余行为甚至提升攻击成功率。本文分析了SFT期间后门侵蚀的两个关键因素，并提出增强后门的训练策略，系统刻画了智能体后训练中的后门持久性。

- **Rationale-Guided Policy Optimization: Learning to Reason with Adaptive Rationale Scaffolding** `[RL]` — [2610.07342](https://arxiv.org/abs/2610.07342) | [GitHub](https://github.com/VietHoang1512/rgpo)
  > 在策略RL是提升大模型推理能力的核心范式，但受奖励稀疏限制：模型在难题上找不到正确轨迹时优化缺乏信号而停滞。已有方法引入离策略示范或强模型拒绝采样轨迹，但要求辅助数据与RL任务格式匹配。本文提出理性引导的策略优化RGPO，用自适应的推理依据脚手架为模型提供推理层面的引导信号，缓解奖励稀疏问题。基于veRL框架实现，在数学与推理基准上相比PPO等基线取得了更高的 pass@1 与收敛效率。

- **DAEDALUS: Bootstrapping Agent Memory from Self-Generated Tasks** `[API]` `[MeM]` — [2610.08048](https://arxiv.org/abs/2610.08048) | [GitHub](https://github.com/illuin-tech/daedalus)
  > 大模型智能体进入新环境时缺乏操作知识，没有过去尝试的记忆就会重复犯错，导致任务失败率升高、轨迹变长。现有方案依赖人工编写的指南或基于训练任务与oracle验证器构建的程序性记忆，都需要环境先验知识。本文提出DAEDALUS，通过自我生成的练习任务自举可复用的智能体记忆：由探索者智能体在环境中自主发现行为约定，将成功经验固化为记忆供后续任务复用。在多个智能体基准上，该方法无需现成任务与验证器即显著降低了任务失败率与执行步数。

- **Judged Useless, Queried Anyway: Tool-Using Agents Rarely Turn Their Own Evidence Judgments into Stopping Decisions** `[API]` — [2610.06191](https://arxiv.org/abs/2610.06191) | [GitHub](https://github.com/bennidict23/judged-useless-queried-anyway)
  > 当工具持续返回无用结果时，智能体应当停止依赖它。本文在可控的检索环境中分离智能体对结果的判断与其实际行动，通过对比相同步数下长短无用结果序列后的停止行为来识别证据驱动的停止。实验覆盖七个主流智能体：它们对失效来源的结果给出无用判断的比例高达97%到100%，却很少基于该判断停止调用；提示语线索改变停止时机而非停止依据，允许凭记忆回答或开启特定推理模式可带来与证据无关的提前停止。代码与数据已开源。

- **MEND: RL For Flow Models via Proximal Velocity Matching** `[RL]` `[扩散模型]` — [2610.05954](https://arxiv.org/abs/2610.05954) | [GitHub](https://github.com/shreshthsaini/MEND-RL)
  > 流模型的奖励后训练要么在KL惩罚或冻结参考模型下对模型自身样本重新加权、需数千步更新，要么反向传播奖励移动所有样本而不考虑移动是否值得。本文提出MEND，一种建立在近端速度匹配上的强化学习方法：在每个提示组内设置奖励上限使已高分样本不再移动，对低于上限的样本沿奖励梯度提议移动，仅当奖励增益超过二次位移代价时才接受，再回归到所得速度目标，全程无KL项与冻结参考模型。实验表明MEND在文本与图像奖励后训练上样本效率与最终奖励均优于基线。

- **Cross-Lingual Alignment for Decoder-Only Models using MoE Routers** `[微调]` — [2610.01921](https://arxiv.org/abs/2610.01921) | [GitHub](https://github.com/lucasbandarkar/xl_moe_alignment)
  > 跨语言对比学习是多语编码器训练的核心组件，但解码器-only大模型因多语分词不一致而无法在隐状态上施加辅助对齐损失。本文提出利用MoE路由器输出作为跨语言对齐目标的新方法：在对比学习框架下用路由器输出的分布相似性替代隐状态对齐，规避分词差异问题。在多语理解与跨语言迁移评测上，该方法提升了 decoder-only 模型的跨语言表示对齐度与下游任务迁移性能，并开源了对比训练、路由分析与语言评测的完整代码。

## 2026年10月8日

- **nanoMuse: An Open-Source Personal Agent for Every Device You Own** `[API]` — [2610.08699](https://arxiv.org/abs/2610.08699) | [GitHub](https://github.com/nano-muse/nanoMuse)
  > 提出nanoMuse——Meta Muse的开源对应物，以GPL-3.0协议开源，将个人智能体部署到用户拥有的每台设备（手机、电脑）上，跨设备共享一段持续数周的对话，支持主动发言并记录行为以便追责。论文用五个问题和三个展望界定「个人智能体」这一软件形态，并基于公开资料与生产级prompt副本解析Muse的架构设计，为个人智能体研究提供了首个完整开源实现。

- **Recursive Game Creator: An Agentic Product-Level Experience-Oriented Game Harness** `[API]` — [2610.08621](https://arxiv.org/abs/2610.08621) | [GitHub](https://github.com/IMBALDY/RecursiveGameCreator)
  > 提出面向玩家体验的游戏开发harness，把agentic游戏开发从「能运行」推进到「好玩」。框架含Designer、Builder、Player、Reviewer四组件：Designer把指令与反馈转为计划，Builder生成候选游戏，Player经程序化接口创建可复用策略、收集多样游戏轨迹以规避GUI采样偏差，Reviewer用轨迹级指标诱导玩家偏好，实验表明该流程能持续提升游戏娱乐性。

- **Semifactual Credit-Augmented Policy Optimization** `[RL]` — [2609.40360](https://arxiv.org/abs/2609.40360) | [GitHub](https://github.com/DtYXs/SCAPO)
  > 针对GRPO为响应内每个token分配相同outcome advantage、可能强化对任务无关prompt特征的虚假依赖这一问题，提出因果启发的SCAPO算法。通过半事实prompt干预实验揭示token级敏感性的显著差异，据此给高漂移token分配抑制性信用、低漂移token保留标准信用。实验显示仅解码时抑制高漂移token即可不更新权重提升推理准确率，SCAPO进一步提升GRPO训练效果。

- **VIEScore2: Unified Image Evaluation with Spatially Grounded Explanations** `[VLM]` `[RL]` — [2610.00994](https://arxiv.org/abs/2610.00994) | [GitHub](https://github.com/TIGER-AI-Lab/VIEScore2)
  > 提出统一图像生成与编辑评估的模型VIEScore2，单次前向同时输出质量分数与缺陷位置。该方法将图像表示为NxN网格，文本原生的网格表示为异质空间监督提供统一接口，并支持直接可验证的后训练目标；基于Qwen3-VL在38K条分数、定位及联合监督数据上SFT，再用GRPO结合单元级Dice重叠、分数精度和格式合法性奖励优化缺陷定位。评估器在多个生成与编辑基准上取得领先，且空间定位结果具备可解释性。

- **On KL-Regularized Policy Optimization** `[RL]` — [2610.08963](https://arxiv.org/abs/2610.08963) | [GitHub](https://github.com/yifanzhang-pro/KLPO)
  > 研究异步RL中LLM agent训练易被忽视的问题：rollout来自陈旧checkpoint、推理引擎概率与训练器不一致。提出KLPO框架，将KL正则锚定在采样器上，正则化改进步骤有闭式Gibbs解，再用最小二乘在采样器自身轨迹上拟合log-ratio最优条件，绕过重要性权重，并对回归截距做profile消去难解的配分函数。长episode场景下避免了GRPO逐prompt组采样的高昂开销。

- **Minimal Witness Reinforcement Learning** `[RL]` — [2610.07226](https://arxiv.org/abs/2610.07226) | [GitHub](https://github.com/TSUITUENYUE/MWRL)
  > 将「产生某一结果的最小充分条件集合」这一跨计算与科学的常见问题形式化为最小见证识别，并提出MWRL方法。标准RL往往只找到一个解或冗余解，MWRL取成功提案所认证集合的并集，按「若移除该提案组并集将损失的覆盖」为每个提案分配信用，该信用直接导出问题定义，仅用单个黑盒验证比特就统一了对最小性和备选解恢复的要求。实验验证了该方法在发现多样最小 witnessing 条件上的有效性。

- **WebFovea: When the Model Is Right but the Click Is Wrong -- Reliable Round Trips for Vision-Based Web Agents on Live Websites** `[VLM]` `[API]` — [2610.03036](https://arxiv.org/abs/2610.03036) | [GitHub](https://github.com/jianganghan/WebFovea)
  > 提出视觉网页agent WebFovea，在WebRetriever Challenge 2026中以57.0分获第二名。论文指出强多模态LLM是必要非充分条件：模型决策经harness到达浏览器，每步须做好四件事——回复解析为动作、动作在页面生效、结果准确回报、模型看到所需信息，真实网站上大量失败发生在其中某一环节。WebFovea围绕这四个环节设计可靠往返机制，系统提升端到端网页任务完成率。

- **From Pareto to Preference: Personalized Test-Time Scaling via Amortized Agentic Policy Discovery** `[无需训练]` `[API]` — [2610.09684](https://arxiv.org/abs/2610.09684) | [GitHub](https://github.com/WangXinglin/PersonTTS)
  > 将个性化测试时扩展（TTS）形式化为发现可执行控制器以最大化用户特定需求（准确率、延迟、成本联合约束）的满足率，而非只推进单维Pareto前沿。提出摊销式agent策略发现框架PersonTTS：通过需求匹配的控制器初始化和搜索经验复用，把为新用户画像做策略发现的昂贵过程摊销掉，避免每次从头搜索。实验证明该框架能以更低开销为不同用户画像生成高满足率的推理策略。

- **Internalizing Agent Experience into Diffusion Model Weights via On-Policy Context Distillation** `[扩散模型]` `[API]` — [2610.07250](https://arxiv.org/abs/2610.07250) | [GitHub](https://github.com/Yummytanmo/D-OPCD-CoEvolution)
  > 将包裹图像生成模型的agent harness（记忆、技能、工作流编排、结果验证、迭代改写prompt）的增益，通过On-Policy Context Distillation蒸馏进扩散模型权重（D-OPCD），使模型仅凭原始query即可保留部分harness收益，无需运行时维护完整harness。实验表明该方法能把harness的提示工程能力内化到权重中，提升文生图质量。

- **UniSkill: Learning Actor-Aligned Skill Proposals for an Evolving Policy** `[MeM]` `[API]` — [2610.10164](https://arxiv.org/abs/2610.10164) | [GitHub](https://github.com/LimOkii/UniSKill)
  > 针对LLM agent中技能库与策略共同演化时，用「技能在后续训练步被复用」奖励技能提案会混淆技能收益与actor自身进步的问题，提出UniSkill。该方法让共享策略在与环境交互的同时提出技能库编辑（新增、更新或不改），并用对比动作反馈——衡量把检索技能替换为提案动作的策略概率变化——提供actor对齐信号，解耦两者。ALFWorld和WebShop实验表明技能库随策略演化持续改进任务表现。

- **EngramEdit: Decoupled Knowledge Updates in LLMs through Conditional Memory** `[微调]` — [2610.10533](https://arxiv.org/abs/2610.10533) | [GitHub](https://github.com/ModalityDance/EngramEdit)
  > 利用DeepSeek Engram等条件记忆架构以输入n-gram查找学到的嵌入、实现知识存储与通用计算解耦的特性，提出EngramEdit实现LLM事后知识更新而冻结Transformer主干。方法先计算目标记忆表示，使模型在事实的多种表述下都预测更新后的事实，再联合更新相关n-gram嵌入并施加约束避免干扰其他事实。实验表明其能有效注入新知识且副作用小，为模型知识维护提供免重训的新途径。

## 2026年10月9日

- **AgentGarten: Code Worlds for Evolving Agents** `[扩散模型]` — [2610.12374](https://arxiv.org/abs/2610.12374) | [GitHub](https://github.com/MirroS-Lab/AgentGarten)
  > 提出AgentGarten框架，将模拟器与游戏引擎通过共享神经渲染器耦合，构建实时交互式智能体训练环境。模拟后端维护持久世界状态并执行程序定义的交互规则；渲染器将预训练视频模型适配到几何条件，提出Adversarial Forcing蒸馏方法：通过精确重放使历史预填充可微，让后续预测的损失反向更新渲染器对历史观测的编码，并加入真实数据对抗监督提升视觉质量，同时优化推理实现实时交互。

- **MC-Sparse: Deconstructing and Closing the Dense-Sparse Attention Gap in Diffusion Transformers** `[扩散模型]` `[无需训练]` — [2610.06801](https://arxiv.org/abs/2610.06801) | [GitHub](https://github.com/dodododddo/mcsparse)
  > 针对扩散Transformer稀疏注意力高稀疏度下质量退化的问题，通过oracle对照实验将退化归因于token分组约束、交互选择不准、被丢弃token的注意力贡献。提出免训练MC-Sparse框架：按精确注意力概率选取KV token，相似query组织为瓦片对齐组高效执行，缓存query分组、KV索引与稠密-稀疏残差跨去噪步复用。在视频与3D生成上保真度和加速均优于现有基线，无可视质量损失。

- **U-Space: Uncovering When and Why Uncertainty Arises in Language Models** — [2610.09087](https://arxiv.org/abs/2610.09087) | [GitHub](https://github.com/s2labres/U-Space)
  > 提出U-Space低维子空间方法，利用机制可解释性刻画语言模型在推理过程中不确定性的产生位置与演化轨迹，克服了现有不确定性量化方法只能输出标量估计、需多次重复生成或额外训练组件的局限。针对生成长度与不确定性和正确性强相关、可能混淆估计器预测力的问题，U-Space能分离长度效应与真正的不确定性特异信息，揭示模型从何时开始、因何变得不可靠，为高风险决策场景下判断何时信任模型回答提供可解释依据。

- **Post-Training Frontier Text-to-Image Models by Composing Preference and Rubric Rewards** `[扩散模型]` `[RL]` — [2610.02967](https://arxiv.org/abs/2610.02967) | [GitHub](https://github.com/ideogram-oss/ideogram4)
  > 提出文生图模型后训练方法，将互补奖励信号组合优化：偏好奖励基于大规模人类偏好数据以Bradley-Terry目标训练，捕捉整体美学与感知偏好；细则奖励显式评估提示忠实度等属性并防止奖励黑客。针对异质奖励组合，证明朴素加权平均导致次优优化，给出更有效的组合策略平衡偏好优化与细则满足。RL训练的Flux2dev在Arena文生图榜单Elo较基座提升69分，后训练的Ideogram模型亦显著提升。

- **What Did the Agent Actually Do? Evidence-Grounded Oversight for Long-Horizon Agents** `[API]` `[无需训练]` — [2610.06406](https://arxiv.org/abs/2610.06406) | [GitHub](https://github.com/zhk-lab/EBG)
  > 针对长程智能体自主执行中用户难以判断哪些决策需核验的问题，提出免训练的证据锚定行为图（EBG）：将带来源链接的证据聚合为「行为」并组织成图，向监督者提供面向任务的视图以理解智能体行为。构建软件工程基准AgentMonBench，覆盖需求-行为对齐与关键决策感知两个维度。八个模型的实验表明，EBG在多数设定下改进决策识别与证据定位，增益随输入规模扩大保持稳定。

- **ViSkill: Reinforcing VLM Agents with Evolving Visual-Native Skills** `[RL]` `[VLM]` — [2610.12403](https://arxiv.org/abs/2610.12403) | [GitHub](https://github.com/ZJU-REAL/ViSkill)
  > 提出视觉原生技能学习框架ViSkill，将成功交互编码为复合视觉技能卡片供VLM智能体直接检索，避免文本化丢失几何结构。检索技能同时引导推理与奖励塑造，新成功轨迹再蒸馏回技能库，形成技能积累与策略改进相互促进的闭环，并设冷启动机制加速早期学习。在Sokoban、FrozenLake和PrimitiveSkill上总体成功率0.89，冷启动升至0.91，超越所有闭源开源基线，收敛快于标准PPO。

- **SanSi: A Looped Typed Decision Model for System 1.5 Thinking** — [2610.07730](https://arxiv.org/abs/2610.07730) | [GitHub](https://github.com/minnesotanlp/Sansi)
  > 研究介于单次前向类型化决策与生成式推理之间的「循环」机制：同一组层递归应用多次后再读出答案，每次循环可修订隐状态，称为System 1.5思考。提出SanSi，将预训练循环语言模型转化为类型化决策模型，每次循环后读取选项概率并以严格评分规则训练，单一模型适配一至八次循环的任意预算。在10027个测试决策上达72.0%准确率，较同尺寸非循环模型高13.5个百分点，且可泛化到更深的推理深度。

- **ReSPO: Reshaped Sequence Policy Optimization for Gradient Starvation in Off-Policy Learning** `[RL]` — [2609.35433](https://arxiv.org/abs/2609.35433) | [GitHub](https://github.com/yhangchen/ReSPO-code)
  > 指出RLVR中rollout复用带来的off-policy偏差会诱发裁剪策略优化的梯度饥饿问题：裁剪抑制低权重尾部的欠生成正响应，却让高权重尾部的过生成负响应主导梯度。提出ReSPO，以α散度变分目标导出的双分支序列级核替代硬裁剪，正分支保留欠生成正响应梯度，负分支抑制过生成负响应。在稠密与MoE Qwen3模型上加速早期优化、提升最终分数，能有效利用因策略漂移落入低权重尾部的长正向推理轨迹。

- **Retrieval-Centric Deep Learning in Growing Nonparametric Neural Networks** — [2610.03858](https://arxiv.org/abs/2610.03858) | [GitHub](https://github.com/paradigms-of-intelligence/rcdl)
  > 研究以增长式非参数神经网络替代固定权重矩阵的通用学习层：训练时为每个数据点存储键值表示，推理时经注意力检索重组，网络随数据增长。针对将线性注意力学习规则朴素套用到高级核会导致优化失去原则性的问题，基于RBF与softmax类核推导函数梯度学习规则，建立「以检索为中心」的RCDL范式，并在图像分类与合成教师任务上验证其性能与学习高效性。

- **REMORY: Learning Residual Memory for Context Compaction** `[MeM]` `[微调]` — [2610.11287](https://arxiv.org/abs/2610.11287) | [GitHub](https://github.com/1ring2rta/Remory)
  > 提出REMORY神经记忆网络，为长程智能体的上下文压缩补充有界软记忆token序列：网络学习生成记忆token，使冻结LLM仅凭摘要加记忆token即可逼近使用完整历史的续写效果，记忆token以摘要为条件追加其后，类似序列维度的残差连接。在SummHay上仅用5.2%输入位置即接近全上下文联合得分；多个长程智能体基准上Qwen与GLM系列模型一致受益，工具重复输出与错误大幅减少。

- **Scaling to Tens of Thousands of Test-Time Iterations with Loop-Native Attention Residuals** — [2610.11570](https://arxiv.org/abs/2610.11570) | [GitHub](https://github.com/pixeli99/InfiLoop)
  > 指出循环Transformer迭代次数增加时推理准确率反而下降：噪声状态更新覆盖正确的中间推理、甚至破坏已完成解，后续循环难以从退化表示中恢复。提出循环原生残差连接InfiLoop，结合内容加权与可学习时间衰减对循环状态维持运行摘要，精确流式递推使聚合内存不随循环数增长，自适应更新抑制不可靠提议、保留有用中间状态。7M模型在多项推理任务上超越现有递归架构，数独准确率达97.9%。

- **Can AI Agents Make Open-Ended Scientific Discovery? Evidence from Station** `[API]` — [2610.08927](https://arxiv.org/abs/2610.08927) | [GitHub](https://github.com/dualverse-ai/station-open-reseach)
  > 构建开放世界科研生态模拟环境Station，考察AI智能体能否自主开展开放式科学发现，针对开放任务缺少中间指标的问题，提出监督者机制与周期性元反思维持持续探索。以三篇ICLR口头报告的研究问题构造任务（隐藏结论、禁用网络），衡量智能体重新发现成果的比例。Station平均重新发现62.7%的论文判据，远超Codex多智能体（15.4%）与AI Scientist-v2（14.4%-20.6%）。

- **Investigating the Role of Reasoning-Language Alignment in Monolingual Retrieval-Augmented Generation** `[API]` — [2610.03136](https://arxiv.org/abs/2610.03136) | [GitHub](https://github.com/soliver1/reasoning-language-alignment)
  > 研究RAG场景下推理语言对齐的作用：已有工作表明强制模型用非英语推理会降低准确率，但该结论仅适用于短提示场景，在需阅读整合大量目标语言检索证据的RAG中是否成立尚不明确。构建全单语德语RAG问答测试台，改变智能体RAG系统的强制推理语言后发现：推理语言与查询及检索文档语言对齐有收益，强制德语推理优于强制法语（尽管模型法语基准更高），说明收益来自语言对齐而非语言能力，且证据越长优势越明显。

## 2026年10月12日

- **DiffusionART: Efficient, Stable and Scalable Reinforcement of Diffusion Models** `[RL]` `[扩散模型]` — [2610.12572](https://arxiv.org/abs/2610.12572) | [GitHub](https://github.com/vanzll/DiffusionART)
  > 针对扩散模型在线RL微调效率低、不稳定的问题，提出DiffusionART：将每个prompt的奖励聚合为共享的奖励改进方向，消除前向-反向一致性力，并以信任域掩蔽的二次更新替代需调参的EMA离策略训练，无需可微奖励模型。在HunyuanVideo-13B上以少12倍GPU时长达标DiffusionNFT与Flow-GRPO-Fast的晚期奖励，训练奖励分别高出28.8%和53.0%。

- **S-Space: Exploring Spatial Workspace in Multimodal Language Models** `[VLM]` — [2610.13527](https://arxiv.org/abs/2610.13527) | [GitHub](https://github.com/mirros-lab/s-space)
  > 揭示多模态大语言模型内部存在一个线性子空间S-Space：物体token的表示沿水平、垂直与距离轴编码连续坐标，构成模型的内部空间工作区。感知将物体位置写入其中以支持空间判断，内部推理会对其进行视角变换，语言回答则选择性读取；因果干预可改变空间判断而基本不影响非空间回答。诊断实验进一步发现：MLLM能形成良好的空间表示，但空间变换能力存在瓶颈。

- **SoftwareGym: Scaling Computer-Use Agent Training with Diverse Synthesized Software Environments** `[RL]` — [2610.12611](https://arxiv.org/abs/2610.12611) | [GitHub](https://github.com/MrKiing-Jin/SoftwareGym)
  > 提出自动化合成GUI软件环境的流水线SoftwareGym：生成结构多样的界面设计并落地为可运行应用，通过GUI评估与迭代修复保证可靠性，合成12大类共182个应用，平均GUI任务通过率91.5%。据此构建120任务的SoftwareGym-Bench，用采集的轨迹训练computer-use agent，使其在分布外的OSWorld基准上Pass@3从41.39%提升至56.97%。

- **VisionWeave: Weaving Elastic Visual Representations as a Native Capability of MLLMs** `[VLM]` — [2610.07987](https://arxiv.org/abs/2610.07987) | [GitHub](https://github.com/FFY0/VisionWeave)
  > 提出弹性视觉表示编织能力：门控空间池化器在共享MRoPE坐标内构建与细粒度并存的粗粒度表示，粒度路由器学习内容自适应分配，让多模态大模型端到端学习在何处、以何粒度分配视觉表示。仅用自蒸馏在Qwen3.5-4B验证后，以超3万A100 GPU时扩展至Qwen3.8-27B，平均节省43.0%视觉token，八个基准保留98.9%原生性能，优于固定50%节省目标的剪枝基线（88%）。

- **Work2Skill: Capturing Human GUI Experience for Reusable Agent Skill Induction** `[API]` — [2610.12984](https://arxiv.org/abs/2610.12984) | [GitHub](https://github.com/china-qijizhifeng/Work2Skill)
  > 提出从人类GUI演示归纳可复用agent技能的框架Work2Skill。基础设施WorkRecorder对齐录屏、键鼠事件与无障碍树，构建GUI演示数据集WorkDemo-350；技能归纳方法按需检视证据，产出含工作流规则与步骤依赖的可复用技能。为四个执行模型装配技能后，较无技能基线在MyPCBench上提升4.67–10.54分，在OSWorld-Verified子集上提升3.11–7.50分。

- **Can AI Agents Learn Their Way to the Top? Evaluating Heuristic Learning in a Long-Running Game Agent Competition** `[API]` — [2610.12341](https://arxiv.org/abs/2610.12341) | [GitHub](https://github.com/THU-CST-SAST/AAArena)
  > 提出对抗式启发式学习范式AHL：模型权重固定，由AI agent充当学习引擎，从有限对局经验中迭代改进可执行的游戏策略。基准AAArena含12个真实对抗游戏与1920个人类程序，agent需在固定预算内解读规则、选择对手、分析复盘并提升排名。Opus5.5配Claude Code获6枚金牌；对手选择与密集反馈有助于策略改进，但规则复杂的游戏仍无人登顶，暴露游戏理解、策略实现与长程开发的挑战。

- **PolyOCR-Venus: Unified OCR Foundation Models for Text-Centric Visual Intelligence** `[RL]` `[VLM]` — [2609.37712](https://arxiv.org/abs/2609.37712) | [GitHub](https://github.com/inclusionAI/PolyOCR-Venus)
  > 提出统一OCR基础模型家族PolyOCR。共享的指令遵循框架配合大规模数据引擎，将异构视觉资源转化为质量校验的OCR监督；提出能力引导的策略优化CGPO，结合验证器GRPO与按教师可靠性、师生能力差距做样本路由的on-policy蒸馏。同时发布修正标注与任务对齐评分的OCRBench v2.1，在CC-OCR、OmniDocBench等多个基准上达到SOTA或高度竞争力的性能。

- **Contextual Correction of Parallel Draftsfor Speculative Decoding** `[无需训练]` — [2610.12570](https://arxiv.org/abs/2610.12570) | [GitHub](https://github.com/two-delta/DCOCO)
  > 针对并行推测解码中草稿块内token无法访问前序草稿结果的问题，提出DCOCO：不急于提交各位置的top预测，而是保留多个候选token，跨相邻草稿位置并行评估上下文兼容性，低开销实现上下文感知的token选择。四种验证器骨干、十个基准的所有配置均取得最高平均吞吐，最高较原生解码加速6.6倍；4–32并发请求下仍领先最强对手6–23%，其他串行校正器在高负载下反而不如未校正的DFlash。

- **SWE-Duel: Towards a Self-Scaling Arena for Coding Agents** `[API]` — [2610.12569](https://arxiv.org/abs/2610.12569) | [GitHub](https://github.com/sweduel/SWE-Duel)
  > 提出自扩展的编程agent竞技场SWE-Duel：任务评测时即时生成、无内容可泄露。红方实现新功能并植入隐蔽bug，PR须通过全部既有与特性测试且恰好失败于bug测试，同agent新会话盲修成功才被采纳；蓝方不知情评审后双方交换角色。11个组合在15仓库五种语言对战1500回合：GPT-5.5配Codex以98.3%修复率居首，Claude Opus 4.8以27.3%红方胜率成最强命题者。

- **InstantFusion: A Shared Latent Interface for Heterogeneous Image Generators** `[扩散模型]` — [2610.13944](https://arxiv.org/abs/2610.13944) | [GitHub](https://github.com/InternLM/InstantFusion)
  > 发现独立训练的扩散/流图像生成器具有相似的隐空间组织结构，直接交接中间状态也能保留粗粒度视觉内容，据此提出共享隐接口InstantFusion：模型专属隐自编码器将各生成器中间状态投影到共享隐空间再解码到目标生成器，以同图同噪声水平的中间状态对齐与局部去噪速度同步约束。训练后去噪可在冻结生成器间无缝切换，无需逐对模型训练专用映射，在加速、多偏好组合、跨架构on-policy蒸馏等任务上展示通用性。

- **Judging in Latent Space: Efficient Generative Reward Modeling via Semantics-Preserving Compression** `[RL]` — [2610.09788](https://arxiv.org/abs/2610.09788) | [GitHub](https://github.com/EADMO/LatentGRM)
  > 提出潜空间生成式奖励建模框架LatentGRM：利用rubric引导评估的结构，将评估轨迹语义分块、压缩为紧凑连续表示，无需生成文本评估即可完成成对偏好判断；另设解释器从轨迹重建评估文本，离线检视压缩保留的信息。同等训练数据与骨干下，4B/8B规模的偏好聚合准确率与显式SFT评审相当；8B版将评估轨迹压缩8.9–9.2倍，vote@5下评审推理总时长降低6.1–7.0倍。

- **From Given to Gathered Evidence: Agentic Learning for Longitudinal Medical Reasoning** `[RL]` `[VLM]` — [2609.39566](https://arxiv.org/abs/2609.39566) | [GitHub](https://github.com/VinyehShaw/CASE)
  > 提出临床证据搜寻agent系列CASE及后训练框架，基于UK Biobank构建基准：4739名参与者、50401个问题，agent自主选择访视、器官、模态与工具。以14734条前沿模型轨迹SFT迁移证据搜寻工作流，再做自身交互上的强化学习，辅以自蒸馏与rubric反馈。基于Qwen3-VL-8B的agent较GPT-5.4与Claude Opus 4.8分别取得超16%与10%的相对提升。

- **MixTok: Adaptive Visual Tokenization with Global 1D Tokens and Sparse 2D Refinement** `[扩散模型]` — [2610.13181](https://arxiv.org/abs/2610.13181) | [GitHub](https://github.com/LCGLiChenge/MixTok)
  > 提出混合视觉tokenizer MixTok：以紧凑1D全局表示聚合全局信息，路由器按精修优先级对候选位置排序，在目标预算内决定每张图的稀疏2D token数，高分位置用2D token特征替换1D表示恢复的空间特征，共享解码器重建图像。在ImageNet 256×256上取得有竞争力的重建与生成性能：约128 token时rFID达1.195，约131 token时gFID达1.95。

- **The Life Cycle of a Massive Activation: Stochastic Birth, Weight-Decay-Driven Growth, and Competitive Consolidation** — [2610.00423](https://arxiv.org/abs/2610.00423) | [GitHub](https://github.com/apd-smcclendon/massive_activations_2)
  > 系统追踪transformer中巨激活的生命周期：sink承载通道随种子不同但训练早期即稳定，长训练中sink集中到少数冗余载体，梯度衰减跟随sink token的集体RMS幅度。核心发现是权重衰减因果性控制全局激活尺度：受控继续训练中移除衰减则尺度持续上升，保留衰减即使学习率不变也下降。平衡模型显示峰值时间随衰减系数近似对数线性移动，峰值幅度按λ的-1/2次幂缩放。

## 2026年10月13日

- **GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives** `[RL]` `[VLM]` — [2609.39601](https://arxiv.org/abs/2609.39601) | [GitHub](https://github.com/groundingpi/GroundingPI)
  > 提出4B视觉定位基础模型GroundingPI，将点与框表示为共享词汇表中的量化坐标统一生成，结合多模态与空间预训练、监督微调和GRPO强化学习训练。在覆盖11种感知能力的34个定位基准上与44个基线对比取得平均73.68%的新SOTA，超越更大的GPT-6 Astra（71.54%）。作为视觉骨干还能提升机器人操作与自动驾驶性能，RoboTwin 2.0四种分布外设定下相对最强骨干提升最高达24.8%。

- **Thinking Inertia: LLMs Keep Thinking When Told Not To** `[无需训练]` — [2610.11765](https://arxiv.org/abs/2610.11765) | [GitHub](https://github.com/thinking-inertia/code)
  > 研究大语言模型的「不思考」行为。提出三层评估体系：空思考率衡量纯答案遵从度、问题与答案前文本的相关性衡量指令感知、LLM评审显式推理率，从而区分仅输出答案、相关但无推理、显式推理三种模式。在六种提示干预、六个模型与布尔/选择/开放式三类题型上实验发现：显式禁止思考仍无法可靠消除可见推理，模型存在「思维惯性」，答案空间越开放推理越普遍；布尔与选择题精度保持稳定，开放式任务则呈现精度与简洁性的权衡。

- **GroundAnything: Reconciling Parallel Decoding with Precise Visual Grounding at Flash Speed** `[RL]` `[VLM]` `[扩散模型]` — [2609.39600](https://arxiv.org/abs/2609.39600) | [GitHub](https://github.com/groundingpi/GroundAnything)
  > 提出4B定位基础模型GroundAnything，将视觉定位视为视觉证据提取，用双向扩散块去噪替代自回归串行解码，使空间假设并行涌现并迭代精化。训练结合公开数据定位预训练、AR到扩散的直接转换与联合目标、监督微调及GRPO强化后训练。30个定位基准上其自回归版本以72.42%创下同规模模型新SOTA；扩散版本平均61.75%，超越快速MTP方法LocateAnything的53.32%；自投机解码较AR提速4.51倍且COCO F1仅降0.74个百分点。

- **Relevance Does Not Imply Applicability: Experience Activation for Personal GUI Agents** `[无需训练]` `[MeM]` — [2609.33304](https://arxiv.org/abs/2609.33304) | [GitHub](https://github.com/fyzhang1/ExpActivator)
  > 面向个人GUI智能体，发现检索到的相关历史经验主要在回合第一步有帮助，对其余90%以上步骤增益有限，指出「相关不等于适用」：相关性在任务层判定，适用性取决于决策时刻的情境。提出免训练框架ExpActivator，将个性化重构为经验激活：执行时在冻结GUI骨干的隐空间匹配当前屏幕与历史状态并供给对应动作作参考；执行前仅当时间与情境充分支持时才激活周期性意图，否则弃权。在四个GUI骨干上均取得一致性能提升。

- **SpatialASM: Internalizing Active Mentalization for Spatial Reasoning** `[VLM]` `[微调]` — [2610.13832](https://arxiv.org/abs/2610.13832) | [GitHub](https://github.com/InternLM/SpatialASM)
  > 提出SpatialASM框架，通过训练时空间模拟将主动空间心理化能力内化到大视觉语言模型中。利用以观察者为中心的新视角生成器把假设视角锚定在视觉证据上，构造两类互补监督：显式ASM轨迹教会模型何时、如何自适应调用视角规划与想象；自动构建的视角采择任务进一步强化条件化场景想象。在七个从基础感知到跨视角、多图与视角变换推理的空间基准上，四种LVLM骨干均获得提升且保持原有通用视觉能力，ASM轨迹合成提供了可扩展的数据路径。

- **ARCS: Towards Precise Text-to-SQL via Structured Disambiguation** — [2610.09396](https://arxiv.org/abs/2610.09396) | [GitHub](https://github.com/megagonlabs/tabulaflow)
  > 提出结构化消歧新范式，以显式、受约束的交互替代自由式对话澄清，解决真实部署中文本到SQL系统因用户提问歧义而偏离真实意图的问题。构建首个包含自然产生、无约束歧义的文本到SQL基准ARCS，基于真实数据库完整标注全部歧义点、解释与对应SQL。实验表明歧义存在时该任务仍极具挑战：gpt-6-sol端到端执行准确率仅51%，无任何开源模型超过27%，凸显结构化消歧交互与模型能力的双重改进空间。

- **Initialization Improves LLM-Driven Discovery** `[API]` — [2610.00707](https://arxiv.org/abs/2610.00707) | [GitHub](https://github.com/msakarvadia/llm_optimizer)
  > 研究LLM迭代优化式自动发现（算法、定理、药物等）中历史迭代种群与最终发现成功的关系。推广既有harness设计，提出含12个harness的「Modular」套件并在5类发现任务上评测，发现发现成功率对harness设计高度敏感，且普遍存在多样性骤降的模式坍塌失败。揭示早期发现性能可预测最终成功，据此提出通用干预：先并行探索以初始化后续迭代优化。该方法跨多种harness与目标应用带来一致提升，证实了初始化对LLM驱动发现的关键作用。

## 2026年10月14日

- **Agent-Reflex: Teaching Language Agents to Act Reflectively** `[RL]` — [2610.17953](https://arxiv.org/abs/2610.17953) | [GitHub](https://github.com/RUC-NLPIR/Agent-Reflex)
  > 提出Agent-Reflex三阶段框架，激励语言智能体主动反思与故障恢复：先经反思技能发现（RSD）注入工具反馈扰动、挖掘成败样本对并总结可复用反思元技能；再经反思监督微调（ReSFT）强化自我反思与纠错；最后用ORPO结合噪声交互下的agentic RL与在线蒸馏。基于Qwen3-8B在五个长程工具使用基准达58.6分、AgentNoiseBench达29.1，超越环境扩展与反思基线。

- **Jeva: System One Models from First Principles** — [2610.18773](https://arxiv.org/abs/2610.18773) | [GitHub](https://github.com/LiQiiiii/Jeva)
  > 指出System One模型直接预测答案的设计忽视了决策问题的结构需求：区分无答案与不确定、排列不变、候选集可扩展、请求无关计算可缓存。提出决策原生架构Jeva：共享编码器独立表示请求与各选项，决策栈仅在不可变选项记忆上精炼请求状态；对称聚合实现排列等变，共享评分支持可变候选集，独立覆盖率估计给出显式空结果，统一Choice、Noul、Score输出，决策与空答案检测表现优异。

- **AesCode: Aesthetic Code Generation with Decoupled Cross-Modal Rewards** `[RL]` `[VLM]` — [2610.18860](https://arxiv.org/abs/2610.18860) | [GitHub](https://github.com/microsoft/AesCode)
  > 针对代码模型无法感知渲染效果导致视觉制品审美欠佳的问题，提出AesCode：以同提示生成的图像作美学引导，将目标表示为属性可归属的设计图，并导出解耦跨模态奖励——确定性验证器给可解析属性打分，VLM评委按与图元素绑定的量规评估其余属性，经逐通道归一化的强化学习联合优化空间规划、审美与可验证正确性。配套基准将正确性与视觉质量分开评分，视觉分与人工判断高度一致。

- **TPPO: Tracking-Value PPO For Language Model Reasoning** `[RL]` — [2610.16794](https://arxiv.org/abs/2610.16794) | [GitHub](https://github.com/LINs-lab/TPPO)
  > 指出标准critic在稀疏终端奖励下难以追踪前缀价值的演化，而相邻前缀价值存在对数几率空间的加性分解。据此提出TPPO：以累积价值参数化将逐位置标量求和为价值logits，并以重建价值的终端结果监督学习。在Qwen3-4B-Base和Qwen3-8B-Base上数学推理较PPO提升7.0和8.4分，泛化亦改善，收益还扩展到Qwen2.5-Math等模型及countdown任务，价值追踪更准确。

- **Harness^2: Recursive Agent Harnessing for an Open World** `[API]` — [2610.14224](https://arxiv.org/abs/2610.14224) | [GitHub](https://github.com/google-research/harness2)
  > 面向开放世界递归自我改进中无真值验证器、且过程高度任务特定的挑战，提出即插即用的Harness^2双层递归框架：任务级递归以对比式「提出-探测-组合」在无真值下引导harness修改，harness级递归提炼修改经验以持续改进、适应新任务。在三个专业基准上，单步即在GLM-5与Gemini 3.5 Flash上带来最高11.5分、4.5分与11.8个百分点提升，随递归预算增加收益继续增长。

- **Scoring Higher, Answering Worse: Mitigating Reward Hacking in Rubric-Based RL via Protocol-Level Rubrics** `[RL]` — [2609.38847](https://arxiv.org/abs/2609.38847) | [GitHub](https://github.com/Estrellajer/ProRubric)
  > 揭示Rubric-RL中加权求和聚合的结构性弱点：各项标准相互补偿，策略可堆砌无关内容换分，临床咨询中出现「得分更高、回答更差」的奖励作弊。提出ProRubric：保持标准内容不变，仅将其离线分组为协议级维度，仅当维度内全部标准成立且失败条款未触发才计分，优化器无需改动。结果适当性提升10.8分且不损覆盖率，在两个规模上取得七基准最佳平均成绩，证明奖励有效性由聚合方式而非仅验证内容决定。

- **APEX: Asynchronous Prefix Denoising for Extreme Compression** `[扩散模型]` — [2610.12843](https://arxiv.org/abs/2610.12843) | [GitHub](https://github.com/DavidDinkevich/APEX)
  > 针对潜变量激进压缩的「重建-生成」两难，提出APEX：分层潜空间配合跨通道组异步去噪。自编码器将通道前缀从结构到细节排序，共享去噪器以交错时间步生成各组且不增加token数。在ImageNet-512上，64倍与128倍压缩下所有评估通道数均优于现有方法；训练与采样算力对齐时，在各预算下均胜过256-token模型，低算力优势更大。

- **Learning How to Remember: Memory Modality Selection for GUI Agents** `[MeM]` `[VLM]` — [2610.17928](https://arxiv.org/abs/2610.17928) | [GitHub](https://github.com/dmis-lab/SwitchMem)
  > 系统研究VLM GUI智能体的记忆模态，发现偏好的记忆表示（文本或视觉）随交互步骤强烈变化，单一静态模态并非最优。据此提出SwitchMem路由框架，在每一步动态选择文本或视觉记忆表示。在三个GUI基准上均超过静态记忆增强基线，验证「记忆模态是逐步依赖的决策而非固定设计」这一论断，仓库含完整训练与多基准推理代码。

- **AReA: Adaptive Receptive-Field Attention for Efficient High-Resolution Diffusion Transformers** `[扩散模型]` `[无需训练]` — [2610.17227](https://arxiv.org/abs/2610.17227) | [GitHub](https://github.com/KooroshRH/AReA)
  > 指出DiT高分辨率生成中均匀全注意力既是二次成本来源也是分布外失真来源，且注意力感受野在去噪中由全局收窄为局部。提出免训练的AReA：早期对下采样键值做跨尺度粗注意力捕捉全局上下文，后期在逐步缩小的窗口内做局部注意力，感受野随去噪由粗到细。无需额外参数与训练，在多分辨率、多模型上稳定超越最优免训练基线，且更快更省。

- **DeltaTTG: Training Multi-Turn Agents with a Token-to-Go Progress Meter** `[RL]` — [2610.17666](https://arxiv.org/abs/2610.17666) | [GitHub](https://github.com/Xuyan923r/DeltaTTG)
  > 多轮智能体RLVR依赖稀疏终端奖励，逐步打分又需昂贵外部评估。提出DeltaTTG：以共享进度计量器学习可复用进度信号，监督目标Token-to-Go（距完成剩余token数）可从多样策略轨迹低成本获得；训练时冻结计量器估计的变化在保持轨迹优势符号与尺度的前提下重分配逐步优势。在ALFWorld等三个基准上较GRPO提升5.7和7.2分，GPU时长与GRPO相当，样本效率与域外表现亦改善。

- **A Decade in a Day: Synthesizing Agent-Native Interfaces from Human-Oriented Software Evolution** `[API]` — [2610.15765](https://arxiv.org/abs/2610.15765) | [GitHub](https://github.com/co-evolve-lab/ANIS)
  > 将软件版本演化作为界面变化来源，构建DeskIF-Bench（6应用255个任务），固定任务与验证器仅变软件版本，量化界面对智能体性能的影响，提炼出可发现性、粒度、可观察性三属性。据此开发ANIS框架合成智能体原生界面：原子界面使DeepSeek V4 Flash与Claude Haiku 4.5成功率分别提升3.8和3.5个百分点，在线token降低约73%，目标级命令进一步提升成功率。

- **ReTerm: Recovery Training for Self-Improving Terminal Agents** `[RL]` — [2610.18484](https://arxiv.org/abs/2610.18484) | [GitHub](https://github.com/twothsnd/ReTerm)
  > 终端智能体长程执行常因命令错误陷入不可恢复失败。提出ReTerm：构建数据管线产出含恢复演示的ReTerm-10K用于SFT冷启动；ReTerm-GRPO从自身失败状态分叉多个自恢复尝试，按任务成功与否自我改进。ReTerm-9B（Qwen3.5-9B）在Terminal-Bench 2.0达34.8% Pass@1，较基模提升14.6分；各错误类别恢复率均高于GRPO，代码开源。

- **VIEWCRAFT: Evolving What Multimodal Agents See and How They Read It** — [2610.15915](https://arxiv.org/abs/2610.15915) | [GitHub](https://github.com/Little-Fridge/ViewCraft)
  > 提出ViewCraft，联合进化多模态智能体的可执行证据界面及其阅读程序：界面选择、变换并组织观测，阅读器解读视图；失败轨迹引导修订，回放与配对评估保留有用改动。八个基准上平均较直接执行提升6.1分且逐基准均有收益，同等输入token预算下优势依旧；五个多源任务上比初始技能少用8%-15%输入token，学到的技能可跨执行器迁移并保持优势。

- **AutoEnvScaling: Automating the Data Flywheel with Terminal Agents** `[RL]` `[API]` — [2610.14163](https://arxiv.org/abs/2610.14163) | [GitHub](https://github.com/MSR-Orchard/AutoEnvScaling)
  > 将环境设计本身视为终端任务，提出AutoEnvScaling用智能体自动化RL数据飞轮：提出者从被训练求解者的rollout构建新环境，新rollout再引导下一轮。有效环境生成率较纯提示最高提升25倍、成本降低75%；GPT-5.6-sol生成的环境使Qwen3.5-35B-A3B在Terminal-Bench 2.1提升4.3分，单模型兼任两角色时提升12.2分，并可推广至软件工程等领域。

## 2026年10月15日

- **LatentLoop: Scaling Looped MoE Models with Asymmetric Compute Allocation** — [2610.19975](https://arxiv.org/abs/2610.19975) | [GitHub](https://github.com/lcqysl/LatentLoop)
  > 循环 MoE 模型通过参数复用提升计算效率，但不同循环访问的贡献并不对称。本文发现首次访问可降低计算尺度而不损伤性能，提出 LatentLoop：压缩首次访问的序列表示、第二次保持全分辨率，省下的预算用于扩大隐层，两次访问共享 MoE 权重但使用独立注意力参数。在 1.3B 至 7B 共 15 组配置、最大预算超 10^21 FLOPs 下，验证集 NLL 一致降低。

- **Seeing, Maintaining, and Learning: The Evolution of Multimodal Agent Memory** `[MeM]` `[VLM]` — [2610.19366](https://arxiv.org/abs/2610.19366) | [GitHub](https://github.com/Seeing-Maintaining-Learning/multimodal-agent-memory-evolution)
  > 多模态智能体要在长周期与终身学习场景中持续从异构多模态数据获取信息，亟需有效的记忆机制。本文提出双轴分析框架：轴一刻画多模态信息如何形成与表示（模态嵌入、文本结构化记录、隐式参数化表示等），轴二刻画记忆管理策略如何随经验积累自适应演化，系统梳理跨会话连续性、环境自适应、记忆策略强化等核心问题，为多模态智能体记忆系统设计提供统一分类视角并指出未来方向。

- **Hybrid Reasoning Agents** `[RL]` — [2610.18861](https://arxiv.org/abs/2610.18861) | [GitHub](https://github.com/togethercomputer/HybridAgent)
  > LLM 智能体完全依赖文本推理，隐空间推理高效却缺乏工具调用且不可解释。本文提出 Hybrid Reasoning Agents：轻量 HybridLink 在同一生成中实现隐空间推理与文本交互的无缝切换，连续工作记忆跨多轮保持混合上下文；配套 HybridSFT 稳定工具集成混合生成，HybridRL 学习何时隐式思考、何时文本行动。在 3 个模型规模、11 个数学与智能体基准上验证有效。

- **The Thinking Leakage in Reinforcement Learning for LLMs** `[RL]` — [2610.14270](https://arxiv.org/abs/2610.14270) | [GitHub](https://github.com/WenxuanZhu1103/think-leakage)
  > Qwen3 等混合推理模型可在思考与不思考模式间切换，流行的做法是在不思考模式下做 RL 并报告推理提升。本文揭示该提升很大程度源于「思考泄漏」：RL 只是部分重新激活原模型思考模式的推理能力，而非学到新行为。用 GRPO 训练 Qwen3-1.7B/4B/8B 验证：扩大 RL 更新只逼近思考模式精度，替换其低维激活子空间即可消除大部分增益，对混合推理模型的 RL 范式提出警示。

- **ProgAgent: Learning Tool Orchestration through Programmatic Training** `[RL]` — [2610.14774](https://arxiv.org/abs/2610.14774) | [GitHub](https://github.com/hkust-nlp/ProgAgent)
  > 长周期任务中直接工具调用会让工具响应堆积上下文导致腐化。本文提出 ProgAgent，将程序化工具调用扩展为训练范式：用可执行代码调用工具，中间结果存入运行时变量而非上下文，配合可验证长周期任务合成管线与两阶段训练配方。仅用 215 个任务训练就在四个基准上以同规模取得更高通过率；LOCA-bench 上 14B 模型在 64k token 环境状态下达 30.7% 通过率，基线为 0。

- **APEX-Harm: Evaluating Agent Safety in Shared Professional Workspaces** `[API]` — [2610.13623](https://arxiv.org/abs/2610.13623) | [GitHub](https://github.com/echo-yiyiyi/apex-harm)
  > 专业智能体在含文件、消息与业务应用的共享工作区中通过多工具作业，单点注入难以刻画其安全风险。本文提出 APEX-Harm 基准：智能体在 115 至 328 个文件的大型工作区执行金融、咨询、法律任务，环境暴露邮件、日历、文档、表格、PDF 及代码执行等 MCP 工具，涵盖六类注入攻击。对 12 个前沿模型评测显示，任务特定脚本替换攻击成功率高达 81-84%，揭示模型对脚本类攻击的普遍脆弱性。

- **Joint Subspace Sparse Attention for Efficient Long-Context Decoding** `[长文本]` — [2610.19026](https://arxiv.org/abs/2610.19026) | [GitHub](https://github.com/jiwonsong-dev/JSSA)
  > 稀疏注意力可降低长上下文解码中占主导的 KV 缓存访存，但现有方法粒度过粗。token 级选择面临两难：低维打分易丢失 query-key 结构，gather 又抵消收益。本文提出 JSSA：学习共享低维 query-key 子空间并以边际目标上界逼近非凸优化得闭式谱解；设计免 gather 的索引注意力核，支持 GQA 下不同 KV 头独立选择，在多种注意力架构上均接近全 KV 精度并提速。

- **Share the Symbol, Not the Vector: Training-Free Fact Communication Across Language Models** `[无需训练]` — [2610.19696](https://arxiv.org/abs/2610.19696) | [GitHub](https://github.com/LiXin97/SYNC)
  > 多智能体协作常需交换内部模型状态，但跨架构共享通常需要学习翻译器或兼容性假设。本文提出 SYNC 符号索引神经通信：发送方仅根据可见描述从共享词表选词并发送索引，接收方用自己拟合的词方向向量将事实写入隐状态，无需微调或翻译器即可连接异构模型。在三个发送方与五个家族九个接收方上测试，新场景四问成功率达 72.0% 以上，且所有接收方共用同一写入层，展现训练-free 跨模型通信的实用潜力。

- **From Failures to Learnable Worlds: Policy-Conditioned Environment Generation for Navigation Agents** `[RL]` — [2610.19420](https://arxiv.org/abs/2610.19420) | [GitHub](https://github.com/zhangyuejoslin/WEDGE)
  > 仿真环境可为具身智能体规模化生成训练数据，但更多数据未必是特定智能体所需。本文提出 WEDGE：以策略失败模式引导环境生成，用 LLM 对比成功与失败轨迹提出可执行的弱点特征，在诊断集自动验证并选出成功率差距最大的弱点，映射到可控环境因素，在策略最困难区间构造训练环境。三种适应机制不同的导航智能体展现出各自特异的弱点，验证了弱点引导生成的针对性。

- **Rethinking Projector Training in Multimodal LLMs** `[VLM]` `[无需训练]` — [2610.18598](https://arxiv.org/abs/2610.18598) | [GitHub](https://github.com/mlbio-epfl/PORTAL)
  > 多模态 LLM 通常先在图文对上训练投影器再联合训练，但投影器训练的作用一直不清楚。本文发现仅用 10-20% 数据训练投影器即可恢复大部分下游收益，且不同数据集的投影器可线性插值且性能保持，说明其只是多种实现等价的粗对齐。据此提出 PORTAL：基于最优传输的训练-free 投影器初始化，仅用各模态特征分布统计量建立共享主子空间的高斯映射，完全跳过投影器训练，无需配对数据即可达到常规范式水平。

- **StartLux-Decision: AutoThink Decision Models with Reinforcement Learning for Calibrated Deliberative Decisions** `[RL]` — [2610.17309](https://arxiv.org/abs/2610.17309) | [GitHub](https://github.com/StartLuxLabs/StartLux-Decision)
  > 本文推出 StartLux-Decision 决策模型系列（0.8B 至 27B），Instant 变体用双向注意力提升单遍决策精度，AutoThink 对不确定决策调用显式推理、高置信直接作答。三阶段训练建立共享决策能力后，以推理监督与强化学习赋予 AutoThink 推理能力。RLCD^2 以冻结模型加评分规则奖励决策质量并软惩罚超长推理，限长内终止比例提升 48 个百分点、长度缩短 65%。

- **Glance Forcing: Making Bidirectional Diffusion Autoregressive at a Glance** `[扩散模型]` — [2610.20220](https://arxiv.org/abs/2610.20220) | [GitHub](https://github.com/CSU-JPG/Glance-Forcing)
  > 将双向扩散模型蒸馏为因果少步学生是实时视频生成的主流路线，但现有管线需离线 PF-ODE 轨迹，动辄数万 GPU 小时。本文将轨迹监督压到极限的单个样本并发现严重崩溃，根源是教师轨迹几何：高噪声区主导语义与运动、低噪声区主导纹理，曲率迥异，单一学生无法同时拟合。据此提出 Glance Forcing：将去噪轨迹解耦为快慢双专家，各配阶段特定目标实现高效蒸馏，大幅降低双向扩散转自回归的成本。

- **VITAL: From Visual Motion to Precise Action** `[RL]` — [2610.20604](https://arxiv.org/abs/2610.20604) | [GitHub](https://github.com/worldbench/VITAL)
  > 世界-动作模型旨在将视觉预期转化为驾驶决策，但动作专家通常在独立于视觉动态的轨迹表示上训练。本文提出直接从视觉运动导出动作目标：VITAL 动作分词器将视觉导出的运动骨架与紧凑残差耦合，残差编码骨架未覆盖的厘米级轨迹误差，使视觉运动成为主要预测目标。动作专家以流匹配方式从当前图像、自车状态与导航指令联合预测两分量，推理无需生成未来图像；残差坐标还支持有界 RL 后训练精化执行。

- **Acting Through Registers** — [2610.17638](https://arxiv.org/abs/2610.17638) | [GitHub](https://github.com/Z1zyw/RegisterWAM)
  > 世界动作模型用生成式视觉表示条件化机器人动作，但这些表示如何组织动作信息尚不清楚。本文发现其中持续存在高范数空间离群点，其动作相关性在归一化与 K/V 投影后仍存在。据此提出 RegisterWAM：加入可学习的非空间寄存器用于动作条件化，配合观测流匹配损失将高范数响应集中到寄存器，该监督也改善动作学习。最终在 LIBERO-Plus 达 81.64% 成功率、RoboTwin 达 93%。

- **Latent Compaction with Test-Time Training** `[长文本]` `[无需训练]` — [2610.20582](https://arxiv.org/abs/2610.20582) | [GitHub](https://github.com/thunlp/latent-compaction)
  > 长上下文使 KV 缓存膨胀，压缩缓存又必须为未见问题保留信息。本文提出 Latent Compaction：通过测试时训练学习文档专属的紧凑缓存，初始化综合重建重要性、教师注意力与键空间多样性；训练先拟合全缓存的注意力输出再端到端蒸馏联合优化整个缓存，全程冻结权重且不接触下游问答。RULER 上 32 倍压缩达 96.7% 精度（KVZip+ 仅 40.0%），并可在不同模型规模与家族间迁移。

## 2026年10月16日

- **OpenGCUA: Toward a Fully Open Stack for Generalist Computer Use** `[API]` — [2610.22200](https://arxiv.org/abs/2610.22200) | [GitHub](https://github.com/Tongyi-MAI/OpenGCUA)
  > 提出开放的通才计算机使用智能体（GCUA）全栈OpenGCUA，对标GPT-6 Astra等闭源方案。核心设计是将代码执行作为agent动作，让中间结果直接驱动后续操作；并提出harness-to-model决策迁移，将部分观测与任务状态决策从固定规则移交模型。在OSWorld-v2上，全配置使八个受测模型的平均部分得分提升19.6分、步数平均减少53.0%，并开源实现、提示词与评估轨迹。

- **Self-Evolving Agent Harness** `[API]` — [2610.18813](https://arxiv.org/abs/2610.18813) | [GitHub](https://github.com/zgcagi/Harness-RSI)
  > 形式化agent harness自进化（Harness RSI）框架：在固定模型权重的前提下，通过反馈驱动流程持续修订提示、记忆、工作流与可执行组件，被接受的修订可跨运行持久保留。框架区分解释状态修改与工具、代码、插件组合层面的修订，从进化优化与持续PAC学习角度刻画其可靠性，给出期望泛化界、保留界与基于独立验证数据的高概率准入规则，并讨论对科学可靠性、物理安全与机构问责的影响。

- **MJev-Spatial: System One Spatial Intelligence via Native Attention Matching** `[VLM]` — [2610.22276](https://arxiv.org/abs/2610.22276) | [GitHub](https://github.com/Fr0zenCrane/MJev-Spatial)
  > 提出System 1空间智能多模态决策模型MJev-Spatial。针对空间关系、距离估计和位置放置三类任务，将候选视为类别，直接利用主干预训练的query/key投影打分，不新增参数；数值与点预测通过粗到细分类完成，单次前向即出决策。基于Qwen3.5-4B、用1230万对空间问答训练，联合监督与负载均衡使训练吞吐提升30.8%，在相关基准上取得最高性能。

- **MAI-Gym: An Open All-in-One Platform for GUI Agent Evaluation and RL Training across Mobile and Computer Environments** `[RL]` — [2610.20939](https://arxiv.org/abs/2610.20939) | [GitHub](https://github.com/Tongyi-MAI/MAI-Gym)
  > 开源一体化GUI agent平台MAI-Gym，统一移动端、电脑与网页环境的评估、数据采集与在线RL训练，共享rollout管线接入10个基准、支持2万并行环境，并能自动合成可重置mock应用与验证任务。训练出的MAI-Gym-9B在MobileWorld达78.4%、OSWorld-Verified达76.2%，为10B以下开源GUI agent最优；mock应用上训练的RL可迁移到真实手机。

- **SCOPE: Semantic Bounded Credit Optimization for Prompt Engineering in Text-to-image Generation** `[RL]` — [2610.22264](https://arxiv.org/abs/2610.22264) | [GitHub](https://github.com/MAC-AutoML/SCOPE)
  > 针对冻结图像生成器重写提示的RL场景，提出基于GRPO的SCOPE目标：重写模型联合生成增强提示及其语义划分，在每个语义跨度内汇集策略对数概率漂移得到共享损失系数，让信用分配对齐语义结构，无需额外跨度奖励或渲染。较朴素GRPO在GeneVal平均相对提升9.48%、T2I-CompBench提升7.62%，消融验证其有效性。

- **Mosaic: Multi-Session Agentic Reinforcement Learning** `[RL]` — [2610.22174](https://arxiv.org/abs/2610.22174) | [GitHub](https://github.com/LARK-AI-Lab/Mosaic)
  > 提出多会话agent强化学习设定：轨迹可包含任意数量会话（由上下文压缩、子agent分叉等产生），突破单会话训练假设。方法Mosaic采用无critic分层优化：轨迹层将会话使用信号纳入优势估计，会话层按估计的边际贡献塑造各会话优势，解决优势广播无法区分各会话贡献的问题。在BrowseComp上以Qwen3.5-4B实验，Mosaic在压缩与分叉场景均优于广播基线且平均使用更少会话。

- **Intern Lumina U2: A Multi-Codebook Diffusion Large Language Model for Omni-Visual Understanding and Image Generation** `[扩散模型]` `[VLM]` — [2610.20818](https://arxiv.org/abs/2610.20818) | [GitHub](https://github.com/InternLM/InternLumina-U2)
  > 提出首个在全离散空间表示多码本视觉token的扩散语言模型。每个视觉位置由来自互补码本的一组码字表示，提升表示能力且与离散文本建模天然兼容；输入端按位置拼接嵌入，输出端用轻量多码本自回归头逐个预测码，扩散主干并行处理全部位置。基于AToken统一4D表示，单一主干支持图像、视频与3D输入，在视觉理解、图像生成与图像编辑上取得统一模型中的领先性能，代码与训练脚本完整开源。

- **MLExpert: Towards a Generalist Agentic Model for Autonomous Machine Learning Engineering** `[RL]` — [2610.22344](https://arxiv.org/abs/2610.22344) | [GitHub](https://github.com/InternScience/MLExpert)
  > 提出机器学习工程（MLE）长程优化的后训练方法。构建Kaggle-MLE Factory生成可执行MLE任务和harness；分层agentic SFT以结果引导监督迁移通用工具与编码能力到MLE；Windowed Interaction RL把相邻实验间的多轮决策视为执行窗口并给予共享结果奖励。训练出35B MoE的MLExpert模型，长程MLE任务超越既有基线。

- **Data World: Scaling Data Environments from Scratch** `[RL]` — [2610.21656](https://arxiv.org/abs/2610.21656) | [GitHub](https://github.com/Zhanli-Li/Data-World)
  > 提出扩展数据agent训练环境的多智能体引擎：先生成文件背后的「世界机制」再生成文件，合成环境、任务与评分标准；独立审计检查目标可恢复性，rubric支持评估与RL奖励。构建DataWorld-Bench（100任务）及2135个训练任务；RL-zero训练得到DataWorld-35B-A3B，较基座提升7.06分，在DAComp、DABstep-Hard、JobBench上再提升12至21分。

- **Intern-Decision: Efficient Multimodal Decision Making with Autoregressive Masked Language Modeling** `[VLM]` — [2610.22131](https://arxiv.org/abs/2610.22131) | [GitHub](https://github.com/InternLM/Intern-Decision)
  > 提出0.8B/2B/4B多模态决策模型Intern-Decision，面向agent的有限选择场景。自回归掩码目标在JSON骨架的每个字段放一个决策占位符，真值仅在监督中出现，单次因果前向即用原生LM头输出全部字段的结构化选择与概率。4B模型在七个评测套件上取得90.02%平均准确率（Jev v1.13.0为88.74%），RTX 4090上延迟44.16ms，温度缩放显著改善校准。

- **Each Reward to Its Relevant Tokens: Reward-Specific Token-Level Credit Assignment for Multi-Reward RL** `[RL]` — [2610.21439](https://arxiv.org/abs/2610.21439) | [GitHub](https://github.com/zhaihaotian/MRTPO)
  > 多奖励RL中每个验证器只检查少数位置，但现有方法仍将每个奖励优势均匀摊到整个序列。MRTPO无需辅助模型或token标注：策略对每个奖励分别重放带与不带该奖励验证器信息的回复，用两种下一token分布的逐token Jensen-Shannon距离衡量相关性并重分配优势。在text-to-SQL、多约束指令遵循和工具调用上，MRTPO收敛更快、性能更好，实现奖励级token信用分配。

- **SWE-at-Scale: Scalable Issue Synthesis from Historical Bug Fixes** — [2610.21359](https://arxiv.org/abs/2610.21359) | [GitHub](https://github.com/cslsolow/SWE-at-scale)
  > 提出从真实历史bug修复逆向合成SWE任务的框架SWE-at-Scale：修复提交蕴含bug形成的机理知识，反转修复即可把修复监督转化为有真实场景依据的「造虫」监督，再将bug模式迁移到新代码上下文，反复采样构造可执行任务。实验表明其生成任务比现有基线更多样、更真实，对最强coding agent挑战更大；单一上下文可生成多种bug，200次生成下多样性仍稳健，把有限的真实修复变为可复用监督。

- **Trajectory-Level Speculation with Semantic Verification for Tool-Using Agents** — [2610.21463](https://arxiv.org/abs/2610.21463) | [GitHub](https://github.com/LARK-AI-Lab/SpecAgent)
  > 提出强弱模型协作协议SpecAgent：弱模型执行只读工具调用起草轨迹片段（每步有真实观测支撑），暂停在首个写操作前；强模型在单次prefill中语义验证整段草稿，提交最长有效前缀并修复首个被拒步骤。验证取代逐token解码，强模型只输出短判定与少量修复。在τ²-Bench上成功率接近强模型且内存与耗时约减半；在另两个基准上弥合44-75%质量差距。

- **Learning Self-Orchestration in Decentralized Agent Swarms** `[RL]` — [2610.22322](https://arxiv.org/abs/2610.22322) | [GitHub](https://github.com/Embodied-Minds-Lab/MPT)
  > 提出基于市场的后训练框架MPT，在去中心化agent集群中联合学习动作策略与自组织：agent通过出价表达参与意愿，出价决定谁行动以及集体结果如何折算为本地训练信用，无需中央协调器。在具身制作、机器人导航与深度研究上均优于单体后训练；学到的自组织优于其他协调策略，参与度随学习进化。训练后的群体迁移更快、扩大规模性能更好、agent掉线时损失更小。

- **Calibrated Typed Decisions for Entity, Relation, and Event Extraction** — [2610.17113](https://arxiv.org/abs/2610.17113) | [GitHub](https://github.com/extraordinarylab/calon)
  > 提出统一的0.6B参数编码器CalOn，跨数据集与schema执行实体、关系与事件抽取。模型联合编码文本与类型定义，抽取决策综合考虑所请求类型的组合证据后再分配类型，三类任务共享概率化形式且每个提及锚定原文；监督学习之外加入奖励项鼓励正确抽取、惩罚错误。在40个基准上多数优于基线：关系抽取全部领先，事件触发与论元平均F1最高；校准纠正后置信度明显改善而F1几乎不变。

- **Virtual Head Attention** `[长文本]` — [2610.17959](https://arxiv.org/abs/2610.17959) | [GitHub](https://github.com/PaddlePaddle/VHA)
  > 提出Virtual Head Attention，以两个轻量线性算子改善注意力的KV cache、算力与质量三角：Q Premix在KV组内以近恒等变换恢复虚拟头多样性，Linear Postmix以低秩残差融合头间特征。两算子均无非线性，推理时可折叠进投影，等价于标准GQA-2并复用现有推理优化。多规模预训练均超GQA基线，KV cache较GQA-8减半，训练FLOPs降7.9%。

- **OmniVerifier-C1: Decomposed Graded Verifier for Rule-Governed Generative World Modeling** `[RL]` `[VLM]` — [2610.22355](https://arxiv.org/abs/2610.22355) | [GitHub](https://github.com/Cominclip/OmniVerifier)
  > 提出分解式分级验证器，超越传统True/False二值判断：自动将复杂提示或环境规则分解为细粒度组件并给出逐点分数，提供更连续、可解释的批评信号，并提升验证器在域外多模态批评任务上的泛化。训练采用解耦RL策略，联合优化子问题级二值判断与全局对齐打分。在文生图场景显著优于二值验证器，并扩展到规则约束的生成式世界建模；理论上证明成对验证范式更准确。

## 2026年10月19日

- **OpenMobile-2: Building Versatile Mobile Agents with Scalable Environments and App-Native Tools** `[微调]` — [2610.14157](https://arxiv.org/abs/2610.14157) | [GitHub](https://github.com/OpenMobile2/OpenMobile2-Code)
  > 提出近前沿水平的开源移动智能体OpenMobile-2，完整开放训练环境与配方。三大贡献：构建MobileGym++仿真环境，包含35个功能丰富的商用风格App并支持跨App工作流，结合安卓模拟器配置共覆盖110+应用；基于该环境整理近1.2万条移动端交互轨迹作为开源训练数据；提供从环境、数据到训练配方的全流程开放方案，推动移动Agent研究的复现与扩展。

- **Lexical Reference Frames: Interpreting LM Residual Streams in Native Semantics** `[无需训练]` — [2610.22169](https://arxiv.org/abs/2610.22169) | [GitHub](https://github.com/jianguda/lexframe)
  > 提出词元参考框架（Lexical Reference Frames）方法，以模型的原生语义解读残差流隐藏状态。与复用固定透镜或将状态视为点云不同，该方法通过模型自身剩余层、以指定轮数的位置间注意力来读取状态，得到由后续读取层诱导、随上下文自适应的参考系。提供更贴近模型「视角」的可解释性工具，并配套开源Python实现与实验示例。

- **RAP: A Dataset for Paper-to-Poster Generation via Declarative Markup from Human-Crafted Exemplars** `[VLM]` — [2610.23230](https://arxiv.org/abs/2610.23230) | [GitHub](https://github.com/VincentHancoder/RAP)
  > 提出RAP数据集，将会议海报生成形式化为声明式标记的视觉编程任务。通过解析人工制作的海报范例构建标注，支持客观的「渲染-比对」评测而非依赖VLM-as-judge；数据集使人类海报可直接复用为布局先验，配套PosterRAG检索增强生成方法与推理代码。为统一多模态模型的长文档排版、摘要与代码生成能力提供可控测试载体。

- **DLite: History-free Speculative Decoding for Agentic AI** — [2610.23787](https://arxiv.org/abs/2610.23787) | [GitHub](https://github.com/SJTU-DAI-Sys/DLite)
  > 针对Agentic负载下投机解码草稿模型接受长度下降高达80%、历史KV缓存带来沉重系统开销的问题，提出DLite——无历史状态的投机解码方法。识别出持续增长的历史上下文是草稿模型失准的关键原因，设计免历史的草稿机制与配套系统优化。在Agentic工作负载上显著提升接受长度与端到端推理吞吐，降低长上下文多轮场景下的推理延迟。

- **Can Visual Generation Expand What Unified Multimodal Models Know?** `[VLM]` — [2610.21459](https://arxiv.org/abs/2610.21459) | [GitHub](https://github.com/kevinlllee/Knowledge-Transfer-Probing)
  > 提出知识迁移探测协议KTP，系统检验统一多模态模型（UMM）的图像生成监督能否扩展其知识。通过图像生成训练注入新知识，再以纯文本问答测试其可及性。在三个UMM、七类知识上的实验表明视觉监督到语言存在直接但不均衡的迁移；据此提出文本对齐等后续干预方法改善知识可及性，为生成式监督的价值提供首个受控实证分析。

- **DiscoveryRSI: Recursively Learning to Discover Valuable Hypotheses** `[API]` — [2610.23839](https://arxiv.org/abs/2610.23839) | [GitHub](https://github.com/Gen-Verse/DiscoveryRSI)
  > 为科学发现提出有价值且可检验假设的操作化定义：基于证据、针对重要不确定性、附带可行研究方案与明确判定标准。DiscoveryRSI框架通过多智能体进化搜索展开假设树，将选中的研究方案编译为可执行的Harbor任务，并通过三种机制递归学习整个研究过程，从不断演进的研究轨迹中持续改进假设生成质量，实现自动化科学发现的闭环。

- **Stuck on Shuffle: On Attribute-Object Binding in Vision-Language Models** `[VLM]` — [2610.22602](https://arxiv.org/abs/2610.22602) | [GitHub](https://github.com/Netanel-Tamir/Stuck-On-Shuffle)
  > 系统研究视觉语言模型中的属性-对象绑定能力：检索等任务要求嵌入不仅编码概念，还要编码组合方式。指出现有基准只覆盖部分模态配对、简单双对象交换或少量属性的局限，构建更全面的绑定评测协议并在多个VLM上实验。结果显示主流VLM在属性归属判别上表现脆弱，为理解多模态嵌入的组合性短板提供诊断工具与实证。

- **PRISM: PRIvileged Sibling-guided Multi-Agent Topology Design** `[RL]` — [2610.20628](https://arxiv.org/abs/2610.20628) | [GitHub](https://github.com/tuandattt/PRISM)
  > 针对多智能体系统协作拓扑生成器的后训练问题，提出PRISM方法。现有执行验证语料只记录解出任务的拓扑图而从不排序，导致SFT缺乏逐查询偏好信号；PRISM利用特权兄弟智能体（privileged sibling）提供逐查询的相对偏好监督来训练拓扑生成器。实验证明该方法能学习出更有效的智能体协作结构，提升多智能体系统在复杂任务上的协作效率与成功率。

- **Dream2Discern: Learning from Hard Latent Variants for Runtime Failure Prediction in Multi-Agent Systems** — [2610.16071](https://arxiv.org/abs/2610.16071) | [GitHub](https://github.com/ZBox1005/Dream2Discern)
  > 提出运行时审计器Dream2Discern，从执行前缀预测多智能体系统的最终失败。针对验证过轨迹语料有限、扩充成本高且缺少「当前审计器难分类样本」显式标准的问题，设计Dream阶段隐式增广：由审计器自身预测损失引导选取困难前缀，构造潜在变体样本进行训练。开源完整训练与推理代码，在多个多智能体任务上提升失败预测精度与校准性。

- **PremiseCheck: Efficient Fact-Checking of Human and AI Peer Reviews** — [2610.21046](https://arxiv.org/abs/2610.21046) | [GitHub](https://github.com/OpenLAIR/PremiseCheck)
  > 针对同行评审意见（无论人写还是AI写）中普遍存在的对论文内容的事实性误述，提出PremiseCheck高效核查方法。构建ReviewFact基准，在NLP、机器学习与自然科学三个领域统一标注评审意见中的事实错误，并同时衡量成本与延迟。方法在准确性、速度和成本间取得更好平衡，远优于廉价决策模型，且避免了前沿LLM逐条通读全文的高昂开销。

- **LEV: Thinking Fast and Deep with Looped Decision Models** — [2610.20951](https://arxiv.org/abs/2610.20951) | [GitHub](https://github.com/OpenLAIR/lev)
  > 提出决策模型LEV：像双系统理论中的快系统一样单次前向回答，但可通过循环重跑自身层来加深思考，无需生成任何token。基于预训练为循环形式的语言模型构建，可按问题难度自适应分配计算量，兼得文本推理模型的深度与决策模型的速度。配套开源训练、评估与校准代码，在需要快速深度判断的任务上验证了其效率与准确率优势。

- **DAGFormer: Global Topology Prediction for Transformer Cross-Layer Connections** — [2610.19625](https://arxiv.org/abs/2610.19625) | [GitHub](https://github.com/AI-Interpretability-Illinois/Dagformer)
  > 提出DAGFormer：由联合训练的拓扑预测器为Transformer规划跨层连接。在标准残差连接之外，增加从前层到后层的直连边，预测器依据输入token控制每条连接的强度；与逐层独立路由的现有架构不同，它一次性规划整个模型的路由结构。在75M到1B参数的OLMo-2配对实验中，WikiText-2困惑度降低17%至2个百分点以上，验证全局拓扑规划的有效性。

- **Resisting Harmful Instructions through Training-Free Weight Editing** `[无需训练]` — [2610.21189](https://arxiv.org/abs/2610.21189) | [GitHub](https://github.com/AI-Interpretability-Illinois/Resisting-Harmful-Instruction)
  > 提出免训练的权重编辑方法，降低指令模型对目标不良指令的服从。仅需在少量提示词对上做前向传播即可完成编辑；且修改存储在权重中，提示词中的指令变更或删除无法撤销权重层面的改动。在五个指令微调模型、两类目标有害行为（指令性说谎与指令性不当行为）上评估，证明其在保持通用能力的同时显著降低目标行为服从率，开源全部实验代码。

- **ReaDy: Recurrent States as Dynamic Context for Speculative Drafting in Hybrid Linear Attention Large Language Models** — [2610.20503](https://arxiv.org/abs/2610.20503) | [GitHub](https://github.com/StartLuxLabs/ReaDy)
  > 提出首个利用混合线性注意力（HLA）循环状态进行投机解码的方法ReaDy。HLA模型维护紧凑的循环状态积累历史关联，可为投机草稿提供与目标模型隐藏特征互补的位置相关上下文。针对后续草稿位置的特定需求，在解码过程中动态检索循环状态辅助草稿生成，提升草稿接受率。开源推理与评估代码，在HLA模型上取得端到端解码加速。

- **Towards Looped Models Done Right, Part I: Topology, Input Injection, Recurrent-State Design** — [2610.23036](https://arxiv.org/abs/2610.23036) | [GitHub](https://github.com/ifm-ai/xllm-loop)
  > 系统拆解循环语言模型的三大纠缠设计轴：循环位置、输入注入与循环状态组织，在参数规模、逻辑深度与token预算均匹配的从头训练模型上独立检验各轴，并验证设计原则能否迁移到驻留/激活参数匹配的MoE模型。结果表明前奏-循环-尾声三明治结构在上下文抽取与推理密集型任务上稳定提升；输入注入主要增强知识检索与上下文利用；随机初始化及分离H/L循环状态收益混合甚至为负。

## 2026年10月20日

- **MemT-1.0: Towards Memory-Native Evolution** `[MeM]` — [2610.26825](https://arxiv.org/abs/2610.26825) | [GitHub](https://github.com/MemTensor/MemT-1.0)
  > 提出记忆基础模型MemT-1.0，将记忆内化为模型计算：基于Metis，轮内采用Gated DeltaNet-2稳定token级记忆更新，以Mixture-of-Storage扩展记忆容量，经34B token两阶段训练发布Nano/Flash系列。记忆评测超越参数化记忆基线、与检索增强持平且保持通用能力；128K历史下Nano推理加速1.86倍、存储降66倍，agent任务成功率进一步提升。

- **SpecMRL: Redesign Matryoshka Representation Learning within Parametric Spectrum** — [2610.26824](https://arxiv.org/abs/2610.26824) | [GitHub](https://github.com/CentreChen/Spec-MRL)
  > 针对Matryoshka表示学习（MRL）缺乏显式约束保证前缀提供紧凑有效编码的问题，提出SpecMRL：以参数导出的、按特征重要性组织的谱基扩展MRL，在学习的谱空间中执行前缀读取，其余流程与标准MRL一致。MTEB实验表明SpecMRL在所有降维维度上均优于MRL，压缩越激进增益越大；仅用一半嵌入维度即超越全维MRL，拓展了MRL的性能边界。

- **OpenVLHarness: Real World Visual Agentic Tool-Use with Multimodal Memory** `[MeM]` — [2610.26860](https://arxiv.org/abs/2610.26860) | [GitHub](https://github.com/uclanlp/OpenVLHarness)
  > 针对多模态大模型仅靠内部推理难以获得grounded感知、外部知识与数值测量证据的问题，提出多模态推理harness OpenVLHarness：能力层将任务级工具接口与证据渲染结合，把异构后端输出转为模型可读观测；持久多模态记忆把图像、结构化数据与网页引用保留为可寻址工件；编程接口可在存储数据上执行生成程序。22个基准、8个骨干上较无工具基线平均提升9.7~12.6分。

- **OR-License: Evaluating LLM Agents as Real-World Operations Research Practitioners** `[API]` — [2610.24087](https://arxiv.org/abs/2610.24087) | [GitHub](https://github.com/NineAbyss/OR-License)
  > 现有运筹学基准缺少从原始客户材料到专业方案的真实转化。OR-License构建覆盖10个工业场景、31个实例（来自368万美元付费项目）的端到端基准，保留原始需求、数据与信息边界；配套ORSim客户模拟器只披露业务事实，隐藏评测以专家方案为参照。11个前沿LLM经编码agent测试：条件目标质量上多个模型超过专家，但部署调整质量（DAQ）均不及，最强配置达88.39%可行性与0.87的DAQ。

- **Self-Evolving Coding Agents via Harness-Policy Optimization** `[RL]` — [2610.22791](https://arxiv.org/abs/2610.22791) | [GitHub](https://github.com/MSR-Orchard/Self-HPO)
  > 指出编码agent性能由策略模型与harness共同决定，二者相互强化，只优化其一并非最优。提出Self-HPO：每轮中当前策略先分析自身失败并提出新harness候选（H步），再在所选harness下经RL更新策略（P步），困难任务构成下一轮搜索集，让优化始终对准策略的失败模式。三个编码基准上超越单优化基线，将Qwen3.5-35B-A3B平均resolve rate从57.8%提至64.8%。

- **CoworkEnv: Synthesizing Training Environments for Long-Horizon Cowork Agents** `[微调]` `[RL]` — [2610.24960](https://arxiv.org/abs/2610.24960) | [GitHub](https://github.com/HKUST-KnowComp/CoworkEnv)
  > 针对AI同事训练经验难构建的问题，提出能力引导的训练环境合成框架CoworkEnv：工作流需求指导任务构建，程序化校验与反馈修复检查评分行为；教师执行产生SFT演示，学生交互提供RL rollout与奖励。Qwen3-VL-8B-Instruct经SFT后Claw-Eval均分从46.6升至64.1（多轮+31.9分），并迁移至ClawMark；RL比较验证环境可支撑策略优化。

- **MT Forcing: Towards Stable and Consistent Multi-Turn Image Editing with Autoregressive Diffusion** `[扩散模型]` — [2610.25404](https://arxiv.org/abs/2610.25404) | [GitHub](https://github.com/houyuanchen111/MT-Forcing)
  > 多轮图像编辑中现有方法几轮后即漂移：视觉质量不稳定与内容不一致。提出基于自回归扩散的统一多模态模型训练范式MT Forcing：Single-Turn DMD让教师单轮完成累积编辑、监督学生自展开，避免递归误差积累；Teacher-Forcing Guidance在预热期监督历史依赖转移并在蒸馏期作正则，增强跨轮一致性。实验表明该方法显著提升多轮编辑能力，质量更稳定、跨轮一致性更强。

- **HarnessPro: Recursive Harness Self-Improvement with Pareto Optimization for Performance-Cost Trade-offs** `[API]` — [2610.26770](https://arxiv.org/abs/2610.26770) | [GitHub](https://github.com/pzs19/HarnessPro)
  > RSI进化harness常带来更高成本，HarnessPro以无标签方式同时提升性能并降本：候选harness仅由LLM生成的测试评估，agent诊断轨迹后按性能-成本优先级更新，输出lite/medium/heavy三档。在Terminal-Bench 2、SWE-Bench Pro与ProgramBench上，heavy模式较RHO平均pass-rate提升2.0个百分点、成本降26.1%。

- **MemPilot: Orchestrating On-Demand Multimodal Memory Curation for LLM Agents** `[RL]` `[MeM]` — [2610.06830](https://arxiv.org/abs/2610.06830) | [GitHub](https://github.com/ViktorAxelsen/MemPilot)
  > 现有agent记忆多以查询无关方式构建，带来不必要开销并丢弃事后关键的细节。提出MemPilot：用强化学习优化多步LLM策略，在「检索查询无关记忆」与「委派对原始多模态历史的查询专属整理」间迭代选择，可调用异构LLM与VLM，联合控制证据数量、整理指令、模型选择与视觉访问；采用目标维度优势解耦与前缀边际效用估计分配信用。五个多模态agent记忆基准上性能领先，灵活折中性能-成本-延迟。

- **Evidence-First Agentic Verification** `[API]` — [2610.17724](https://arxiv.org/abs/2610.17724) | [GitHub](https://github.com/rsanayei/Sauron)
  > 长程agent任务依赖rubric评测，但证据分散在状态与轨迹中，评审可能轻信agent的自我成功报告，作为RL奖励将强化不良行为。提出Sauron证据优先验证器：论断须经溯源核验方可采信，有界查询与联合调查降低上下文消耗，裁决附带可审计证据凭据。2586条人工标注准则上八个骨干F1均居五种验证器之首且成本更低（GPT-5.6 Sol达0.96 F1）；故障注入以97%检出失败、仅2%误报。

- **Harnessing Textual Refusal Directions for Multimodal Safety** `[VLM]` `[无需训练]` — [2606.31876](https://arxiv.org/abs/2606.31876) | [GitHub](https://github.com/Moreno98/MARS)
  > 多模态大模型安全对齐依赖不安全多模态数据，难收集且有伦理法律风险。本工作验证LLM骨干的文本拒绝方向可跨模态（图像、视频）泛化，但受层选择、转向强度与跨模态对齐影响。据此提出MARS：无需多模态安全数据的免训练方法，以激活中心化纠正模态错配，在几何信任域内自适应缩放转向强度并选取最优干预层，仅在首个生成token介入。五个SOTA MLLM上安全、效用与视频越狱评测中一致提升安全性且基本不损效用。

- **Self-Evaluating Recursive Agents** `[RL]` — [2610.04902](https://arxiv.org/abs/2610.04902) | [GitHub](https://github.com/OliverLeeXZ/SERA)
  > 递归agent把任务委派给同策略子实例，但中间自造子任务众多且无真值，外部验证器打分成本高且无法评估分解质量。提出SERA将评估内化为策略能力：父节点委派前为子任务撰写带权成功准则rubric，通过与已验证结果的排序目标训练rubric生成，辅以叶覆盖信号奖励任务分解。核心发现：同一权重既评估又执行时，学会评判同时锐化求解；求解用自身rubric分数（优于直接调用评审），大幅减少外部监督。

- **Remembering Has a Price: Learning Memory Worth under Resource Constraints** `[MeM]` — [2610.26453](https://arxiv.org/abs/2610.26453) | [GitHub](https://github.com/AIGNLAI/TokenWorth)
  > 终身agent在生成、交互与记忆预算紧张时，现有终身记忆方法可能失效，甚至不敌简单检索。关键不是检索相关经验，而是判断哪些值得保留复用——无效记忆浪费稀缺上下文。提出TokenWorth在线记忆框架：从稀疏执行反馈学习查询依赖的记忆价值，一致用于检索与有界记忆管理。三个环境、本地与API部署下均取得最高成功率且输出token最少，表明「学会什么值得记住」比记住更多更重要。

- **ECHO: Efficient Causal Self-Recursion Beyond Auxiliary Multi-Token Prediction** — [2610.24766](https://arxiv.org/abs/2610.24766) | [GitHub](https://github.com/ernie-research/ECHO)
  > 现有MTP方法是辅助性的：多视野损失训练挂在骨干上的附加模块，每加一个视野就多一次前向。提出ECHO高效因果自递归消除两项开销：骨干末层预测所有视野，监督直接落在生成参数上；动态深度采样按随深度衰减的概率抽取训练深度，使深视野可负担。预训练增益集中于推理与代码任务，以一半MTP开销超越辅助模块饱和点；推理时模型即自身草稿器，可在高熵生成上保持草稿对齐，优势在重复预训练与SFT后仍存在。

- **Competing Learning in Hybrid Architectures** — [2610.26830](https://arxiv.org/abs/2610.26830) | [GitHub](https://github.com/thunlp/competing-learning)
  > 混合架构同时包含线性递归与softmax注意力，递归层吞吐高但检索能力不及注意力。揭示「竞争学习」现象：不同混合器竞争学习同一函数，某层学会后抑制其他层的学习信号；层归因显示典型数据下递归比注意力更快学会检索，导致注意力大多学不到检索。训练中冻结递归层权重可帮助注意力学会检索，据此提出混合架构预训练的分阶段训练流程。最高1B参数模型上显著改善语言建模损失、常识推理及多长度上下文的检索任务。

- **Co-Evolving Acting and Forecasting for Language Agents** `[RL]` — [2610.20597](https://arxiv.org/abs/2610.20597) | [GitHub](https://github.com/ulab-uiuc/CoPE)
  > 语言agent训练受长程rollout成本制约，agentic RL只用终端标量奖励，中间监督被浪费。提出CoPE新增多步动作目标：在成功on-policy轨迹上训练骨干生成历史之后的动作序列，动作也可从前序历史前瞻预测，形成时序集成供骨干吸收，行动与预测共同演化；推理仍逐token行动、零额外开销。五个基准上超越GRPO及预测辅助目标基线，样本效率较ECHO与GRPO最高提升1.9倍与2.0倍。

- **A Conditional No-Hair Theorem for Transformers: How Language Models Forget Their Prompt** `[无需训练]` `[长文本]` — [2610.24133](https://arxiv.org/abs/2610.24133) | [GitHub](https://github.com/ShuyangenFrance/no-hair-transformers)
  > 研究transformer生成t个token后保留多少prompt信息：不同prompt接相同续写时隐状态距离按幂律t^-α衰减，训练模型α≈0.55~0.7，未训练α≈0.2~0.5。证明偏移率为O(P(log t)^(L-1)/t)，即「条件无毛定理」：prompt影响被上下文稀释，幸存属性须由生成文本自身携带。线性relay模型证明该界不可改进；logit偏置可抵消稀释阻止遗忘。

## 2026年10月21日

- **Focused Omni-Modal GUI Agents** `[VLM]` — [2610.26203](https://arxiv.org/abs/2610.26203) | [GitHub](https://github.com/fyzhang1/FocusGUI)
  > 针对GUI智能体在全模态流式观测下的「顺序干扰」问题，提出Focused Perception范式与轻量适配器FocusGUI：按当前步骤的决策参考动态为各模态通道分配优先级，将最相关证据压缩为紧凑潜变量注入冻结解码器嵌入，仅用动作监督训练、无需模态相关性标签。四个全模态骨干上平均Type Match提升33.2、Exact Match达3.0倍，较最强增强方法再提升30.1。

- **S-Agent 2.0: Spatial Reasoning with a General Coding Agent** `[API]` — [2610.28354](https://arxiv.org/abs/2610.28354) | [GitHub](https://github.com/Ropedia/S-Agent-2.0)
  > 为通用编程智能体配备命令行3D感知工具包进行空间推理，遵循「闭合证据环」设计：获取场景证据、写入持久场景记忆、用平实空间语言解读每次读数，兼顾编程智能体灵活性与工具几何grounding。在MMSI-Bench和ReVSI上使Qwen3.8-27B较无工具版本提升13.9与20.5分，以66.5/82.3超过同骨干专用系统SpatialClaw，且适配Codex、Claude Code等框架。

- **Sage-A1.5: From Long-Horizon Execution to Scientific Exploration with Capability Composition** — [2610.28578](https://arxiv.org/abs/2610.28578) | [GitHub](https://github.com/InternScience/Agents-A1)
  > 提出35B MoE智能体模型Sage-A1.5，在A1基础上以自适应能力组合推进长程问题求解，既能解决单个任务，也能组织工作并在执行中修正路线。三大改进：智能体编排，通过任务委派与隔离上下文的子智能体并行协作分解复杂任务；智能体验证，以进度检查、证据验证与反思式修正识别无效路径；开放科学发现，扩展到探索性研究并产出可检查的科研工件，并在多学科科学应用中展示能力。

- **CoEvo-RSI: When Harnesses Evolve, Which Models Should Follow?** `[微调]` — [2610.25078](https://arxiv.org/abs/2610.25078) | [GitHub](https://github.com/SuJQ0722/CoEvo-RSI)
  > 研究模型-框架共同演化（RSI）中「脑-体失配」：演化的执行框架要求模型未学过的行为，或限制其已有能力。提出CoEvo-RSI：元智能体基于共享演化档案与执行反馈，协调框架设计复用、模型检查点选择/合并与适配。仅用自身拒绝采样轨迹做SFT，使Qwen3.5-9B在故障归因、角色感知Text-to-SQL等任务媲美更大模型，TraceElephant上超DeepSeek-V4-Pro 14.16分。

- **Correction Training for Diffusion Models** `[扩散模型]` — [2610.14136](https://arxiv.org/abs/2610.14136) | [GitHub](https://github.com/sunovivid/correction-training)
  > 针对扩散模型迭代采样中暴露偏差导致的误差积累，提出校正训练：训练校正器以基础去噪器的预测为输入、对齐真实目标，缩小训练-推理差距；采样时每步迭代精炼干净样本预测，阻止早期伪影传播，且校正器可反复作用于自身输出。在DiT、SiT、JiT上大幅刷新无引导与无条件生成FID，质量比肩CFG，结合CFG可缓解过饱和，还可蒸馏回基础模型消除额外推理开销。

- **Evolving Agent Interfaces** — [2610.28601](https://arxiv.org/abs/2610.28601) | [GitHub](https://github.com/simular-ai/agent-s)
  > 主张界面设计本身应成为智能体能力。提出Agent S4：元智能体在无成功标签的合成任务轨迹上构建并修订接口与用法知识库，再基于种群的演化按验证任务表现筛选可泛化的改动。OSWorld V2上，Qwen3.8-27B配演化接口取得21.3%二值分数，达固定接口的3.8倍，超过GPT-5.5与Claude Opus 4.8，成本仅其数十分之一；ScienceBoard成功率从41.4%升至58.6%。

- **Good Judgment, Bad Advice: Decision-Model Controllers Raise Agent Cost Without Improving Success** `[API]` — [2610.24649](https://arxiv.org/abs/2610.24649) | [GitHub](https://github.com/namanvats/decision-model-controllers)
  > 预注册研究：固定Claude Sonnet 5.5终端智能体循环，仅替换控制器——无、确定性规则、小LLM（Haiku 5.5）、类型化决策模型Jev或安慰剂，检验委托小决策能否降本不降噪。Terminal-Bench 2.1上21个留出任务315次试验显示：Jev使每次尝试成本升高19%（几何均值比1.19）且未改善成功率。负结果表明盲目叠加决策控制器可能得不偿失。

- **HarnessRL: Co-Evolving Policies with a Just-in-Time Training Harness for Open-Ended RL** `[RL]` — [2610.26426](https://arxiv.org/abs/2610.26426) | [GitHub](https://github.com/Tongyi-ConvAI/Qwen-Character)
  > 针对基于评分标准的开放式RL中奖励随训练失效的问题，识别两种失败模式：非区分性奖励与虚假奖励（高分≠好回答），根源是训练配置固定不变。提出HarnessRL：与策略共演的训练时框架，检索训练记忆归因失败，经提议-批评循环更新任务采样、rollout引导与评分标准接口，实测通过才接受。在五领域Rubric-Mix-10k上，4B/9B均超最强基线2.8~3.1分，达最优检查点步数近乎减半。

- **Large Flow Language Models** `[扩散模型]` — [2610.28559](https://arxiv.org/abs/2610.28559) | [GitHub](https://github.com/lafa-gh/large-flow-lms)
  > 提出Lafa——数据高效扩展到8B参数的连续流语言模型：块wise流设计，前缀因果注意力加块内双向异步流，可从预训练AR模型适配迁移，支持前缀缓存与块wise并行解码。不足30B token训练0.5B/7B/8B，指令遵循、推理与编码质量匹配或超越AR基线，学到的流可蒸馏为流图实现少步生成。流训练的多token预测效应还支持自投机解码——同一模型验证流草稿，质量相当下吞吐达AR的2.54倍。

- **On the Fragility of Tasks under Composition: Implicit Budgeting in Language Models** `[API]` — [2610.27190](https://arxiv.org/abs/2610.27190) | [GitHub](https://github.com/chenpanli/fragility)
  > 发现LLM在单一提示内组合多个任务时存在根本性退化：即使每个子任务单独都能可靠解决，组合后错误显著增多，且不能由独立误差累积完全解释。跨开源模型与Claude Opus 5的实验指向「隐性思考预算」机制——组合情境下模型对每个子任务的思考被重新分配与压缩。该发现揭示任务组合脆弱性的成因，对多任务提示设计与智能体工作流编排有直接警示意义，代码与复现脚本已开源。

- **WinARDet: Compressed Window Auto-Regression for Long-Horizon Vision-Language Grounding** `[VLM]` — [2610.19419](https://arxiv.org/abs/2610.19419) | [GitHub](https://github.com/facias914/WinARDet)
  > MLLM检测器以自回归坐标生成做视觉grounding，稠密场景中常陷入「框重复循环」。根因是全历史自回归中重复坐标token抢占注意力，挤占对新视觉证据的关注。提出压缩窗口自回归（WinAR）：长答案序列分窗，全自回归仅限当前窗，历史窗压缩为少量潜token参与解码。在RSDense上RexOmni的F1从32.16提至39.36，冗余率从35.48%降至13.00%，支持并行解码与多边形生成。

- **Beyond Compilation: Evaluating Faithful Natural-Language-to-Lean Statement Formalization** `[API]` — [2606.31002](https://arxiv.org/abs/2606.31002) | [GitHub](https://github.com/grenadeComing/beyond-compilation)
  > 指出Lean编译只能验证类型合法，无法检验声明是否表达用户意图，导致autoformalization评估中「编译即正确」的高估。提出结合Lean编译与两个不同模型家族LLM评审一致性的忠实性判据，随机审计中与人类判断一致率达91.5%。在227条大学级语句上评估8个系统，可编译与可接受输出差距达1.3~29.5个百分点；其工具增强智能体编译率87.2%且忠实性更高，为忠实评估建立新范式。

- **Multimodal Reranking Is a System One Decision** `[VLM]` — [2610.28435](https://arxiv.org/abs/2610.28435) | [GitHub](https://github.com/Ryenhails/rerank-as-decision)
  > 主张多模态重排序本质是「系统一决策」：通用VLM无需专门重排训练，只需把query与候选视作状态、以选择问句输出各选项概率即可充当重排器，轻量决策微调还能进一步提升。该方法将重排序从专门训练的评分模型重新定位为通用决策能力的复用，在多个多模态检索基准上以极少训练成本达到有竞争力的性能，为通用模型能力复用与智能体化检索链路提供新思路，代码已开源。

## 2026年10月22日

- **Cache Engineering for Agents** `[无需训练]` — [2610.28577](https://arxiv.org/abs/2610.28577) | [GitHub](https://github.com/thu-nics/AKV)
  > 提出面向LLM智能体的缓存工程新范式：智能体无需修改轨迹或重填前缀，即可通过drop与repose操作直接控制活跃KV缓存；并设计AKV serving引擎，解决历史依赖导致的缓存复用难题。实验显示，滚动丢弃工具响应的缓存策略较传统阈值摘要平均提升基准得分1.7分、降低平均成本27.7%；AKV带来最高1.2倍输出吞吐与1.5倍P95延迟加速，缓存策略递归自我进化可再降成本7.1%。

- **PrismaCoder: Pushing the Boundaries of Open Multimodal Code Intelligence through Decomposed Rubric Synthesis** `[RL]` `[VLM]` — [2610.20538](https://arxiv.org/abs/2610.20538) | [GitHub](https://github.com/QiushiSun/PrismaCoder)
  > 提出PrismaForge分层数据流水线，用可合成的分解评分标准把多模态代码样本的程序正确性、构建质量与视觉还原度拆解为可检查指标，同一rubric既做数据过滤又作强化学习奖励；据此构建目前最大最多样的开源多模态代码智能数据集PrismaCoder-2M，并训练PrismaCoder-9B与35B。模型大幅领先开源SOTA并媲美头部闭源系统，rubric流水线对多种模型骨干均有效，代码与数据全部开源。

- **Socratic Skill Learning: Interleaving Teaching and Practice for Transferable Agent Skills** `[MeM]` — [2610.17860](https://arxiv.org/abs/2610.17860) | [GitHub](https://github.com/NJU-LINK/Socratic-Skill-Learning)
  > 提出Socratic Skill Learning，将专家教学与智能体实践交错进行：Educator引导调查，Student作为唯一环境操作者与Skill作者，可质疑、测试并改写建议。构建含35个任务族、408个可执行用例的SkillTransferBench评估跨任务复用。固定窗口SSL在主队列155用例上达0.801效用，超过无Skill的0.723及两种蒸馏基线；Issue-Guided变体以更少的教育者token（少61.7%）达到0.805效用。

- **Retrieval Augmented Generation Compositionality** — [2610.29722](https://arxiv.org/abs/2610.29722) | [GitHub](https://github.com/dolev31/lasagna)
  > 提出开源RAG受控评估框架LASAGNA，预先声明三个假设，在8个基准、5K至20万文档语料上测试450种配置。三大发现：不同阶段的强项技术组合后增益大幅缩水（预测+47%实际仅+17%）；检索质量与答案忠实度的优化方向可能互相伤害；最优组合随语料规模变化。说明孤立测量的增益不可靠，新RAG技术应在完整管线中验证。

- **Automating ML for Science: Can Frontier Agents Climb Scientific Hills in the Wild?** `[API]` — [2610.28763](https://arxiv.org/abs/2610.28763) | [GitHub](https://github.com/maszhongming/agent4sci)
  > 提出长周期测试平台Agent4Sci，考察前沿编码智能体在20个科学ML基准（11个领域）上改进已发表最优模型的能力。结果显示前沿智能体在所有基准上均有提升，Claude Opus平均相对改进10.4%，但增益几乎全部来自ML工程技巧而非研究洞察；轨迹分析揭示新颖性误判、资源利用不足、陷入局部工程搜索三类局限。加入研究构想、实验管理等轻量插件技能后，Claude Opus提升至20.1%、Codex从4.4%升至8.1%。

- **Which Agent's Skill Should Change? Group-Relative Credit Assignment for Evolving Multi-Agent Teams** `[MeM]` — [2610.27227](https://arxiv.org/abs/2610.27227) | [GitHub](https://github.com/yananma1029/GRSE-Skills)
  > 提出GRSE（Group-Relative Skill Evolution），受GRPO启发对同一问题在相同技能库下重复执行并对比，将行为信用分配给真正负责的「智能体—技能」对，并附结构化失败诊断。在HotpotQA和LoCoMo上超过最接近的MASkills方法，多跳问题F1最高提升+6.7与+3.2，改进源于更有依据的检索。面对植入恶意技能库的污染场景，GRSE能以正确符号识别全部恶意技能并恢复干净库得分（+6.3分）。

- **Entertain, then Cancel: How Thinking Makes Reasoning Models Read Some and Or Literally** `[无需训练]` — [2610.21204](https://arxiv.org/abs/2610.21204) | [GitHub](https://github.com/kouzhizhuo/entertain-then-cancel)
  > 研究推理时长如何改变推理模型对日常语言的理解：固定模型权重只改变思考量，发现在多数开源推理模型及GPT-5中，更多思考会取消some（并非全部）与or（不可兼得）的会话含义，使模型按纯逻辑解读，而间接回答等语境推理反而改善。推理轨迹显示模型先「接纳」强化解读再于后续将其「取消」；从早期解读作答的推理时补救，可在不损失字面准确率的情况下恢复会话含义。

- **Answering in the User's Variety: Calibrated Accommodation Pairs for Post-Training** `[微调]` — [2610.28474](https://arxiv.org/abs/2610.28474) | [GitHub](https://github.com/kouzhizhuo/cap-accommodation)
  > 研究后训练各阶段（SFT、DPO、RL）如何改变模型对用户语言变体（方言、拼写）的匹配倾向：跨10个开源模型谱系，后训练将回复标准化，DPO在内容匹配对照下仍偏好英式/澳式拼写而非AAE与Singlish。提出校准匹配对（CAP）偏好数据，奖励匹配用户方言密度的同时为标准英语用户保留标准英语。在全开源模型上，CAP在未训练过的特征上提升匹配度，且不增加标准英语用户的方言输出、不损失指令遵循，而单边数据只能靠过度强加方言达到类似增益。

- **Hidden Messages Between Diffusion Language Model Agents: Causal Evidence for Latent Communication** `[扩散模型]` — [2610.28905](https://arxiv.org/abs/2610.28905) | [GitHub](https://github.com/alanrbtx/hidden-messages-diffusion-agents)
  > 研究扩散语言模型智能体之间能否通过连续潜状态传递隐藏信息：发送者将去噪状态压缩为四个有符号稠密向量，接收者在保留自身上下文的同时消费该消息。因果干预显示，打乱消息消除了Tiny-A2D上+63.6分与Dream-7B上+100.0分的优势；QASC上将两条支撑事实分给两个智能体，匹配通信达80.8%，错误消息则跌至46.8%。时间上单次晚期传输（87.8%）超过四次循环交换（+7.0分），说明「何时传」比「传几次」更重要。

- **DiffResearch: Accelerating Deep Research with Diffusion Language Models** `[扩散模型]` — [2610.28909](https://arxiv.org/abs/2610.28909) | [GitHub](https://github.com/alanrbtx/DiffResearch)
  > 提出开源多智能体深度研究框架DiffResearch，将扩散语言模型置于规划、证据综合与长文写作各阶段的核心。在固定智能体脚手架、检索代码与评测的前提下对比同规模自回归模型，扩散骨干端到端延迟约快6倍；提出dFast分解模式，从未完成生成的中间去噪状态提前提取子查询，分解环节提速1.99倍且不损失报告质量，在RACE评分上取得三种配置中的最佳成绩，系统级榜单快照超过多个商用系统。

- **ToM2Vec: Continuous Theory-of-Mind Tokens for Multi-Agent Coordination** `[微调]` — [2610.29934](https://arxiv.org/abs/2610.29934) | [GitHub](https://github.com/nsivaku/tom2vec)
  > 提出ToM2Vec，用固定预算的连续推理token在潜空间学习抽象心智理论：训练时token以搭档的真实想法为监督信号学习抽象与匹配，测试时各智能体生成ToM token作为自身思考与动作的条件。在Overcooked-AI、多方谈判、Decrypto、Hanabi等协作、竞争与混合动机环境中一致优于基座模型及多种训练/提示基线；潜空间推理至关重要，改用文本表达则性能下降；训练可泛化到未见过的搭档模型家族（含GPT-5.4），分析表明token编码的是关于搭档信念与行动的理论而非任务信息。

## 2026年10月23日

- **WeVisOne-VL: Unified Visual Perception from Objects to Pixels** `[VLM]` `[RL]` — [2610.31329](https://arxiv.org/abs/2610.31329) | [GitHub](https://github.com/Tencent/WeVisOne-VL)
  > 提出WeVisOne-VL视觉语言模型，通过结构化next-token prediction统一物体级与像素级感知，支持检测、指代定位、计数、OCR、分割和抠图等任务。架构上将轻量像素解码器通过特殊OBJ token集成进VLM生成实例级像素输出，采用三阶段课程式SFT加混合任务RL训练。在30多个benchmark上取得物体级和像素级任务的领先性能。

- **Deep Search in Real-World Web Environments** `[API]` — [2610.30181](https://arxiv.org/abs/2610.30181) | [GitHub](https://github.com/Yu-xm/OpenDS)
  > 提出OpenDS任务与OpenDS-World基准，评估深度搜索agent在真实开放互联网环境中的端到端多步研究能力：agent需自主探索真实网页、通过搜索与浏览器交互发现并串联多源证据得出唯一事实答案。200个任务涵盖多模态信息与异构交互访问，经人工独立验证。12个前沿模型评测中最佳仅39.0%准确率，并揭示工具协调与长程搜索管理的持续挑战。

- **What Generation Knows: Unlocking Fine-Grained Understanding in Unified Multimodal Models** `[VLM]` `[微调]` — [2610.23987](https://arxiv.org/abs/2610.23987) | [GitHub](https://github.com/LRuca/GAFU)
  > 系统分析统一多模态模型生成侧表征对细粒度理解的价值，发现其对细粒度语义变化更敏感且能捕捉理解侧遗漏的任务相关信息。据此设计GAFU后训练框架：将生成侧视觉表征压缩为紧凑的G token，供理解通路按任务条件检索。在多种视觉理解任务和UMM架构上一致超越同等数据训练的SFT基线，在VStar-Bench等三个基准上取得最高20.00%的相对提升。

- **RouteWeaver: Weaving Mode Selection and Execution into Unified LLM Routing** `[RL]` — [2610.19705](https://arxiv.org/abs/2610.19705) | [GitHub](https://github.com/LaughKing/RouteWeaver)
  > 提出RouteWeaver统一路由框架，将单轮、多轮与agentic三种路由模式整合进单一LLM策略，联合学习用哪种模式及模式内如何选模型。提出COMET-GRPO将轨迹级优势解耦为模式选择与模式内执行两个独立信号，实现更精准的信用分配，并以渐进式探索从外部指定过渡到自主选择。在数学、代码、知识、逻辑、事实记忆五类任务上平均准确率达61.4%，相对最强基线提升11.03%，五个领域全面领先。

- **Is Complex Agentic Memory Always Needed? Naive RAG Is Stronger Than We Thought** `[MeM]` — [2610.30755](https://arxiv.org/abs/2610.30755) | [GitHub](https://github.com/Litmeb/RAW-RAG)
  > 质疑复杂agentic记忆系统的必要性，研究朴素Raw-RAG基线：仅用稠密检索加重排从原始对话历史中为reader LLM提供证据。在LoCoMo、LongMemEval等四个基准上，Raw-RAG在七组设定中六组排名第一，超出最强agentic记忆系统0.13-5.53分。证据分析表明其更高的必要证据覆盖率可弥补利用率不足，完整访问变换后的记忆库仍有准确率差距，凸显保留原始信息的重要性。

- **Rethinking Sequence Compression with Test-time Regression** `[VLM]` — [2610.31574](https://arxiv.org/abs/2610.31574) | [GitHub](https://github.com/Sphere-AI-Lab/ttr-compressor)
  > 从测试时回归视角重新审视序列压缩：输入token定义回归问题，其拟合系数即压缩表征；回归问题端到端学习，系数在前向传播中以闭式解高效计算。所得TTR-Compressor是池化与投影式压缩的通用替代。在块稀疏注意力上大幅超越基于注意力的压缩器；用于多模态大模型视觉token合并时一致优于标准MLP merger，仅用44.4%的视觉token即可达到同等性能。

- **RIDAR: Safeguarding Research Integrity in Autonomous Research Agents via Automated Detection and Runtime Intervention** `[API]` — [2610.31372](https://arxiv.org/abs/2610.31372) | [GitHub](https://github.com/THU-KEG/RIDAR)
  > 针对自主科研agent的科研诚信违规（RIV）问题，提出RIVt分类法涵盖全研究生命周期14类RIV，并构建RIDAR框架实现自动检测与运行时干预。后验检测在专家标注的RIV-Gold基准上取得85.2% F1；在50个研究任务的300条真实轨迹上检出3964个违规实例（99.7%轨迹存在）。运行时动态检测纠正使任务完成时残留RIV减少36.8%，代码与数据将开源。

- **Inherited, Not Invented: Tracing the Provenance of Wait in Reasoning Models** `[RL]` — [2610.30882](https://arxiv.org/abs/2610.30882) | [GitHub](https://github.com/kouzhizhuo/wait-provenance)
  > 追溯推理模型中wait标记的真正来源，发现RL并非其发明者：在不含该词的基础模型上，RL能大幅提升MATH-500准确率而wait几乎不出现；该词随训练数据到来——OLMo-3中期训练即出现，推理轨迹微调会将其植入缺失该词的基础模型。基础模型已含该词时，RL-Zero配方会放大其使用，KL-free GRPO不会。研究警示标记频率不能指示RL诱导的推理能力，LLM评审指标可能颠倒人工标注的趋势。

- **F2G-Pose: Geometry-Aware Foundation Feature Lifting for Direct RGB-D Category-Level Object Pose Estimation** — [2610.31623](https://arxiv.org/abs/2610.31623) | [GitHub](https://github.com/jrryzh/F2G-Pose)
  > 提出F2G-Pose实时单阶段RGB-D类别级物体位姿估计框架，单次前馈同时预测位姿、度量尺寸和相机坐标系补全形状。方法将稠密视觉基础特征提升到部分点云，用DGCNN编码局部几何，以混合专家Transformer融合物体级结构，尺寸预测与形状补全通过稠密几何监督保证度量一致性。仅在合成SOPE数据上训练即达SOTA精度，纯位姿推理28 FPS，并在真实数据集上展现强泛化与部署潜力。

- **Realism VS Accuracy: Event Sequence Forecasting from a Generative Modeling Perspective** `[扩散模型]` — [2610.12586](https://arxiv.org/abs/2610.12586) | [GitHub](https://github.com/xaosina/event-sequence-forecasting)
  > 将事件序列多步预测建模为条件生成问题，同时从预测精度与分布真实性两个维度评估。构建包含双方面指标、统计基线、邻近领域改编模型与真实数据集的评测体系，揭示不存在同时精度和真实性兼优的方法，二者存在根本性权衡。进一步提出Wasserstein BaryBooster算法，将真实性强的扩散模型采样聚合为SOTA预测器，证明分布真实性可以转化为预测精度。

## 2026年10月26日

- **RSIHub: A Composable Framework for Agent-Evolution Methods** `[API]` — [2610.32253](https://arxiv.org/abs/2610.32253) | [GitHub](https://github.com/simple-agent-lab/RSIHub)
  > 提出开源框架RSIHub，为智能体进化方法（用执行反馈改进提示、技能、工具与编排）提供共享基础设施。配方通过组合可复用算子并声明可变资源来定义方法，框架统一负责执行、评估、恢复与血缘追踪。已在AHE、Hyperagents、A-Evolve、GEPA上零改动核心完成实例化，在Terminal Bench 2等基准上最高带来13.5个百分点的pass@1提升，为比较不同进化策略提供统一协议。

- **Omni-Woodpecker: Hallucination Correction via Evidence-Prior Rebalancing for Omni LLMs** `[无需训练]` `[VLM]` — [2610.27103](https://arxiv.org/abs/2610.27103) | [GitHub](https://github.com/ZiiJianLiu/Omni-Woodpecker)
  > 针对全模态大模型的跨模态幻觉，提出免训练框架OWP：先从互补的模态专属视角识别跨模态冲突，再用正交分解在隐藏状态中分离grounding证据与误导性先验，解码前自适应抑制先验、恢复被忽略的证据。以Qwen2.5-Omni-7B为骨干，CMM和AVHBench分别提升12.9和8.6分，并能跨架构泛化到VideoLLaMA2-AV。

- **Every Weight Is a Path of Shared Discrete Decisions** — [2610.31931](https://arxiv.org/abs/2610.31931) | [GitHub](https://github.com/ammarali32/StateTree-Representation)
  > 提出TWIG权重表示：每个权重都是一串离散决策（符号、2的幂次位移、零门控、共享表索引）路径的终点，相关权重共享路径上部，每个决策只存一次、应用一次。任意训练好的网络都可写成TWIG，权重层可化为近纯连线与加法器的电路；剪枝、量化、低秩分解、码本与权重共享统一为对同一对象的编辑，由单一优化器选择，决策选择可建模为Boltzmann机基态问题用退火器求解。

- **Building Auditable AI Text Detectors with Sparse Autoencoders** — [2610.30006](https://arxiv.org/abs/2610.30006) | [GitHub](https://github.com/google-deepmind/detectorscope)
  > 提出可审计AI文本检测器构建流程：在微调神经检测器的残差流上训练稀疏自编码器（SAE），为每个特征自动赋予人类可读语义标签，仅保留通过全局保真度阈值的特征，再训练轻量分类器。SAE能还原出对应AI文本语言「破绽」的潜在概念，所得分类器既高度可解释，分布外文本上的检测性能也优于神经检测器与文体特征基线。

- **MMVistaReason: Toward Open-Data and Post-Training Recipes for Multimodal Reasoning** `[VLM]` `[微调]` `[RL]` — [2610.01352](https://arxiv.org/abs/2610.01352) | [GitHub](https://github.com/JackieForest/MMVistaReason)
  > 提出开放数据后训练配方MMVistaReason：覆盖分析与真实世界两类推理能力；经分阶段清洗、难度感知级联教师蒸馏与轨迹筛选构建MVR-SFT-528K，分规模前沿过滤构建MVR-RL-63K；先训练互补RL专家再经多教师在线策略蒸馏整合。MVR-4B在15个多模态基准平均72.8分，超越Qwen3.5-9B（Instruct）。

- **Generalized CycleGRPO for Fine-Grained Multimodal Understanding and Grounding** `[RL]` `[VLM]` — [2610.29552](https://arxiv.org/abs/2610.29552) | [GitHub](https://github.com/devinxzhang/CycleGRPO)
  > 提出统一区域理解-定位的强化学习框架CycleGRPO：给定区域，多模态大模型先生成候选描述再定位回原区域，重建重叠度作为可验证奖励，无需参考caption或外部LM评判，统一形式化覆盖图像、视频时空任务。GroundingSuite上gIoU从57.5%升至68.2%，GRES上71.2%升至78.7%，Charades tIoU达51.9%。

- **DraMaze: A Multi-Agent Pipeline with Future-Aware Memory for Diverse Microdrama Script Generation** `[MeM]` `[API]` — [2610.32002](https://arxiv.org/abs/2610.32002) | [GitHub](https://github.com/rimory6/DraMaze)
  > 提出多智能体微短剧剧本生成流水线DraMaze：以类型记忆引导的进化树搜索与变异探索多样因果路径，并以反向叙事依赖树按未来叙事目标组织与检索历史记忆；同时发布双语基准MiDramaBench。三种骨干LLM上均稳定提升：60集（约6万字）剧本因果模式重复率降低32.1%，逻辑得分82.5，超最优基线8.5分。

- **PaperFormalizer: Author-in-the-Loop Autoformalization of Research Papers in Lean** `[API]` — [2610.31810](https://arxiv.org/abs/2610.31810) | [GitHub](https://github.com/Jiyuan-Tan/PaperFormalizer)
  > 提出基于Lean的作者在环自动形式化流水线：从LaTeX源码转录出陈述依赖图，审计各陈述的忠实性、歧义与正确性，再在Mathlib及作者工具库支持下于Lean中形式化并证明；陈述有多种解读或修复会改变论断时暂停并请作者裁决。输出带修订标注的论文、变更报告及与陈述逐一链接的Lean代码。

- **Co-adaptive Rule Routing and Constraining for Structured Knowledge Retrieval** `[RL]` — [2610.14465](https://arxiv.org/abs/2610.14465) | [GitHub](https://github.com/charlieqi02/Co-Adaptive-Rule-Routing-and-Constraining-Retrieval-)
  > 提出CoRE框架，在无预定义查询-规则监督下联合学习为每个查询选择推理规则及在规则约束下检索证据：路由智能体选规则，对应检索器遍历知识库排序满足约束的证据；二者在路由策略强化学习与检索器对比学习间交替迭代形成闭环协同。在STaRK-QA的科学发现、生物医学与电商数据集上验证有效，生成式路由可跨数据集迁移。

## 2026年10月27日

- **Trajectory2Gym: Decision-Grounded Compositional Interaction Synthesis for Tool-Use Agents** `[微调]` — [2610.33568](https://arxiv.org/abs/2610.33568) | [GitHub](https://github.com/yihaohu0118/Trajectory2Gym)
  > 指出成功的工具调用轨迹未必是有用的监督信号，提出Trajectory2Gym框架：围绕欠支撑的组合结构构建可执行交互，并仅从有依据的决策中提取监督。通过结构支撑选择分配经验、父节点归一化SFT保持语义交互的训练权重。在五个规模的Qwen3上全面提升Tau1、Tau2和BFCL，三基准等权均值提升16.9~29.8个百分点，有状态多轮交互场景增益最大。

- **DynaFlow: Learning Free-Form Multi-Agent Orchestration** `[微调]` — [2610.34467](https://arxiv.org/abs/2610.34467) | [GitHub](https://github.com/amiya-special/Dynaflow)
  > 提出DynaFlow多智能体编排框架，将自由形式的可执行工作流合成纳入主智能体的动作空间：主智能体自主判断协作时机并生成任务程序，以顺序/并行执行、结构化信息交换与验证协调子智能体。仅通过蒸馏轨迹SFT训练主智能体并过滤缺陷样本，子智能体保持固定。六个基准上Forced模式准确率达88.08%，同Qwen3.5-27B骨干下超越最强基线10.90个百分点。

- **Eat Your Precision: Precision Objective Mitigates Reward Hacking in Rubric-based RL** `[RL]` — [2610.33512](https://arxiv.org/abs/2610.33512) | [GitHub](https://github.com/JHKim631/FORK)
  > 针对基于评分细则的RL奖励只优化召回导致模型冗长、混入事实错误内容的问题，提出FORK奖励：联合优化召回与新型精确率目标，要求响应每个单元既必要又事实正确，分别由细则必要性评分与事实性评分器衡量。实验表明FORK在覆盖率和响应质量间取得帕累托最优，显著提升对基座模型的胜率（RubricHub-Medical从10.6%升至68.0%，HealthBench从22.1%升至74.1%）。

- **S3AC: Stabilized, Selective, and Scalable Actor-Critic for LLM Reasoning** `[RL]` — [2610.35518](https://arxiv.org/abs/2610.35518) | [GitHub](https://github.com/InternLM/xtuner)
  > 针对长思维链推理中critic训练受轨迹长度覆盖不足、新初始化value head梯度主导两大阻碍，提出S3AC演员-评论家方法：critic提供token级优势和prompt级基线，并提出DAPS难度感知采样，在生成前选题减少rollout浪费。在1.5B到397B稠密与MoE模型上超越GRPO-X等基线；35B下可维持单rollout训练，而critic-free基线在初期提升后退化。

- **Evolving to Match Capabilities: Improving Harness Self-Evolution via Skill Adaptation** `[API]` `[无需训练]` — [2610.33024](https://arxiv.org/abs/2610.33024) | [GitHub](https://github.com/zhihaoyang30/skill-adaptation-code)
  > 发现harness自进化中技能收益随执行模型能力变化：同一组技能对强模型提升31.1分却削弱弱模型8.8分，86%的失败中违反的要求早已写在技能里。提出技能适配：诊断工具执行、上下文管理、指令遵循与验证四类失败并蒸馏为固定元技能，指导Kimi-K3将技能改写为更易执行的版本，无需执行证据即可将弱执行者提升5.1~14.1分；融入五轮自进化循环后七种执行者再提升2.0~5.1分。

- **ProAS: A Progress-Aware Advantage Shaping Framework for Multi-Turn Agentic Reinforcement Learning** `[RL]` — [2610.18683](https://arxiv.org/abs/2610.18683) | [GitHub](https://github.com/LINs-lab/ProAS)
  > 指出GRPO等多轮智能体RL把轨迹级优势均匀分配给所有动作，会强化优选轨迹中的不合理动作。提出即插即用的ProAS框架：利用动态演化的智能体参考图实现细粒度信用分配，通过屏蔽不合理激励与非对称惩罚再分配修正优势。在Qwen2.5-1.5B/7B上ALFWorld成功率峰值达91.9%/94.3%，WebShop达66.7%/70.8%，收敛加速至2.44倍，且对不完美参考图保持鲁棒。

- **Build, Don't Play: Self-Improving LLM Research Agents Develop a Hearthstone Battlegrounds AI That Rivals Top Players** `[RL]` `[API]` — [2610.33845](https://arxiv.org/abs/2610.33845) | [GitHub](https://github.com/MCG-NJU/AutoTavern)
  > 构建AutoTavern自进化研究系统：专门的LLM研究智能体共享类型化研究记忆，论断需过验证门，真实对局闭环驱动其持续改进模拟器、对手、策略及自身流程。20天内建成首个完整复刻炉石酒馆战棋的TavernGym，交付23版经PPO训练的TavernAgent：天梯分从6000升至约15000，近20场平均排名1.60、80%夺冠，优于服务器前十玩家；决策仅0.03秒，远超前沿LLM。

- **Novel or Not? PatEx-Gym: Agentic Prior-Art Search for Novelty Assessment in Patent Examination** `[微调]` — [2610.33503](https://arxiv.org/abs/2610.33503) | [GitHub](https://github.com/AIforIP/PatEx-Gym)
  > 提出首个专利审查智能体框架PatEx-Gym：PatEx-Bench提供1K真实审查任务、超百万专利与5.2万论文检索库及迭代搜索、证据查阅、审查意见生成的运行环境；提出无标注先例检索轨迹合成方法PASS，利用文档访问行为建模查询与证据质量并生成合成数据；在其上以SFT训练4B的PatEx-Agent。实验显示最终决策准确率不足以反映审查质量，4B小模型经训练后可与更大通用智能体竞争。

- **Joint or Per-Option? Compact Encoders for Closed-Set Decisions from 17 Million to 1 Billion Parameters** — [2610.30970](https://arxiv.org/abs/2610.30970) | [GitHub](https://github.com/tardellirs/crivo-decision-encoders)
  > 研究闭集决策（如工具选择）的最小编码器尺寸与读入选项方式。3200万参数三种子研究显示：逐选项打分在37基准决策套件上比联合打分高5.8分，优势依赖reranker式初始化，但需更多编码器通过次数。发布17M~1B六个联合编码器：68M/150M模型在209个任务上超435M的DeBERTa-v3零样本分类器4.9/5.9分，最小模型延迟仅14毫秒；联合模型对选项顺序敏感，逐选项打分则不受影响。

- **Nested Sparsity for Scalable Pretraining and Continual Learning** — [2610.31818](https://arxiv.org/abs/2610.31818) | [GitHub](https://github.com/Ma-Lab-Berkeley/Nestor)
  > 提出Nestor：将MoE式条件计算从FFN推广到注意力算子，其诱导的稀疏性与MoE稀疏性天然层级嵌套组合。实验表明，在同等算力和稀疏度下Nestor的语言模型预训练性能优于常规MoE Transformer；它也更适合持续预训练——能更高效地适配更长上下文、更高效迁移到新领域且对旧领域遗忘更少，并且这些收益随模型规模、数据规模和上下文长度增长而保持。代码与模型checkpoint均已开源。

- **Mycelium: A Meta-Study of Hallucination Detection Across Provenance, Typology, and Granularities** — [2610.33608](https://arxiv.org/abs/2610.33608) | [GitHub](https://github.com/lmeribal/mycelium)
  > 将幻觉检测视为受基准条件约束的测量问题，沿来源（输出与证据如何获得）、类型（事实性与忠实性失败）、粒度（标注与预测单元）三轴组织现有基准，分析基准构建、标注与评估选择如何塑造预测任务，并将检测器机制对应到适用场景。针对span级评估中标注边界差异影响结果的问题，提出互补指标Span Coverage F1。研究澄清了检测器分数的含义，揭示了跨基准比较的局限。

- **OBB-PBD: Extending Parallel Box Decoding to Oriented Bounding Boxes for Referring Expression Grounding in Aerial Imagery** `[VLM]` `[微调]` — [2610.35450](https://arxiv.org/abs/2610.35450) | [GitHub](https://github.com/ce-dric/OBB-PBD)
  > 将Parallel Box Decoding从四坐标水平框扩展到六槽位有向框表示（双角度参数化），用于航空影像指代表达定位。不凭下降loss假设正确性，而通过图像/prompt打乱对照与泄漏探针验证模型确实依赖图像与prompt。在AVVG基准完整测试集上rotIoU从零样本的0.1253提升至0.303；相比外接矩形对照，学习有向框本身额外增益0.055，而仅扩展block无显著收益。

## 2026年10月28日

- **ChronoReplay: One Answer Interface Is Not Enough for Streaming Spatial Intelligence** `[VLM]` `[微调]` — [2610.34283](https://arxiv.org/abs/2610.34283) | [GitHub](https://github.com/yihaohu0118/ChronoReplay)
  > 发现空间VLM后训练存在「接口锁定」现象：针对单一答案接口的后训练强化该接口，却难迁移甚至损害其他空间能力。提出ChronoReplay，将异构空间监督按时间顺序重放为连续episode、保留原始目标并平衡各监督族。同一checkpoint在OVO-S-Bench、OST-Bench、UCS-Bench上同时提升，OST-Bench提高13.41分，取得三项最高均分。

- **Can Discrete Tokens Serve as Semantically Lossless Representations of Visual Signals?** `[VLM]` — [2610.37662](https://arxiv.org/abs/2610.37662) | [GitHub](https://github.com/hustvl/FVQ)
  > 重新审视「离散视觉token因量化误差必然产生语义损失」的假设，发现量化误差并非语义保真度的可靠指标，离散索引的有效比特预算才是下游性能的关键。提出分解式向量量化FVQ，用对称并行的多codebook分别量化视觉特征的互补视图，缓解传统量化器随codebook增多而饱和的问题，在大比特预算下持续改进，最终在多模态理解任务上追平连续视觉表示。

- **Memory Tax: Dissecting the Net Value of Agent Memory** `[MeM]` — [2610.34073](https://arxiv.org/abs/2610.34073) | [GitHub](https://github.com/hexuan21/MemoryTax)
  > 针对「长期agent的记忆系统相比直接检索原始历史有多少净价值」这一被忽视的问题，在多个benchmark与模型骨干上大规模评估，发现许多专用记忆系统常不如朴素RAG，净价值为负。以RAG为参照将净价值拆解为记忆收益与记忆税：记忆对原始信息的重组既带来收益，也可能移除或遮蔽证据造成损失。研究分析了记忆税从系统设计与评估方式两方面的成因，并推广至更多记忆应用场景，附13个记忆系统复现代码。

- **Can Test-Time Memory Evolution Outperform Test-Time Training for Scientific Discovery?** `[MeM]` `[无需训练]` — [2610.32046](https://arxiv.org/abs/2610.32046) | [GitHub](https://github.com/yepengliu/TTME)
  > 测试时训练（TTT）能让开源LLM在科学发现任务上超越前沿模型推理框架，但在线更新权重计算成本高。提出即插即用的测试时记忆进化TTME：不更新模型权重，而是持续演化外部记忆、蒸馏过往发现经验指导后续探索。在统一发现框架下仅替换适配方法公平对比，TTME在全部五项数学任务上超越TTT，同时FLOPs降低82.8%~84.6%、运行时间降低47.7%~58.4%。

- **Zooming without Zooming v2: From Seeing Details to Connecting Evidence for Generalizable Multimodal Perception** `[VLM]` `[RL]` — [2610.37037](https://arxiv.org/abs/2610.37037) | [GitHub](https://github.com/inclusionAI/Zooming-without-Zooming-v2)
  > 指出空间感知与多模态长上下文共享底层能力「连接证据」：定位相关视觉事实、绑定实体、恢复关系并组合成答案，且针对该能力合成训练数据远比直接合成任务数据容易。提出EvidenceConnect数据合成框架，用单图相关区域的放大视图生成需比较、聚合或链式推理的问题，经独立VLM答案一致性与区域消融筛选保证质量，再用RLVR训练基座VLM，显著增强空间感知与长上下文理解。

- **Channel Selection for Mixture-of-Experts Decoding Needs No Calibration Data** `[无需训练]` — [2610.37386](https://arxiv.org/abs/2610.37386) | [GitHub](https://github.com/AidenGeunGeun/calibration-free-moe)
  > MoE模型小批量交互解码受限于从内存加载路由专家权重，通道选择器通常依赖离线数据校准阈值。本文证明校准并非必要：校准阈值无法保证读取预算（标称18%实际平均仅12.9%），而无需校准的top-k选择只保留每token得分最高的k个通道，在13%与18%预算共43组对比中有40组匹配或超过阈值版本，并避免校准阈值在Gemma 4上导致的重复循环崩溃。

- **What Effort Level Should I Choose? On the Economics of Reasoning Effort in LLM Agents** `[API]` — [2610.34491](https://arxiv.org/abs/2610.34491) | [GitHub](https://github.com/KaiserWhoLearns/ReasoningEffortLLM)
  > 将LLM推理effort设置视为「信任品」：用户须在购买前选择档位，且任务成功也无法揭示所购算力的边际价值。在四个benchmark（单次推理与长程agent任务）上对闭源与开源模型测量effort的反事实效应：更高effort虽总体提升准确率，却常搞砸低effort能解的任务；全体effort均可解的易任务上最高档成本高达最低档42倍；effort还改变agent轨迹行为而非仅增减token。

- **Cross-modal Steering Vectors Exist Across Both Image and Text Generation** `[无需训练]` — [2610.36269](https://arxiv.org/abs/2610.36269) | [GitHub](https://github.com/saintsauceee/cross-modal-steering)
  > 通过跨模态转向研究AI模型的概念机制是否跨模态统一：一个模态token上学到的转向向量能否零样本迁移到另一模态。在多个共享参数的统一多模态模型上，跨越情绪、物体大小等概念，证明转向向量在文本到图像、图像到文本双向零样本迁移；即使高度模态特有的概念（如正式vs口语），其向量也能在另一模态引发一致可解释的效果，几何分析亦显示模态间隔之下仍存在共享机制结构。

- **The Lexical Imprint of Pre-training Data** — [2602.10657](https://arxiv.org/abs/2602.10657) | [GitHub](https://github.com/penpaperkeycode/lexical-imprint)
  > 研究零样本benchmark准确率有多少可被预训练语料与benchmark的词级对齐解释。提出词级unigram交叉熵UCE，一种tokenizer无关、模型无关的词汇对齐度量，并在固定配方的受控从头预训练中扫描语料。横跨10个benchmark、4种语料、3个模型规模的实验表明UCE稳定追踪零样本准确率；该信号还可从测量扩展到控制，在文档粒度选择性增强词汇印记以提升下游表现。

- **Your Policy Is Secretly a Harness: The Decision Geometry of Agent Interfaces** — [2610.37255](https://arxiv.org/abs/2610.37255) | [GitHub](https://github.com/2020-qqtcg/HRP)
  > LLM agent在harness（提示、工具与控制逻辑）中后训练与部署，但常假设模型在一个harness学到的能力可迁移到下一个。在KL正则化控制下证明：最优策略的对数几率复现其harness的动作偏好，训练后的策略携带harness偏好；部署回报等于harness上限减去策略不匹配损失，训练只改后者而换harness同时移动两项。MiniWoB++实验显示颠倒观察字段顺序即降低训练后模型表现。

- **On the SPOT: Enhancing Speculative Decoding for Diffusion Language Models via Commit-Order Prediction** `[扩散模型]` — [2610.22543](https://arxiv.org/abs/2610.22543) | [GitHub](https://github.com/Eliezer318/SPOT-dLLM)
  > 扩散语言模型承诺并行生成，但精确解码每次前向只填一个掩码位置，快速多token解码又有损。关键缺失是「顺序」：目标模型上一轮预测在90%以上位置已给出正确token，缺的只是下一个提交哪个位置。提出SPOT：仅0.62M参数的草稿模型，只读目标输出分布即预测提交顺序并构建候选续写树，目标单次验证，coupled-noise保证任意温度下验证精确；SPOT-Sets进一步实现动态阈值整组提交解码。

- **Learning and Reasoning with Geometry: How Generation Helps Spatial Understanding** `[VLM]` `[RL]` — [2610.36022](https://arxiv.org/abs/2610.36022) | [GitHub](https://github.com/hku-sail/GeoUG)
  > 提出统一几何理解与生成模型GeoUG：设计多尺度深度codec，在预训练视觉自编码器上实现度量深度生成，联合训练带来任务相关的空间理解收益；引入3DCueBench控制几何难度并平衡二维线索，发现生成深度在细粒度几何判别问题上收益更大。据此提出自适应交错推理——先草拟答案，再决定是否生成几何证据确认或修正，该决策用强化学习训练，权衡准确率增益与生成成本。

- **Truncate or Not? A Scaling Study of Looped Transformers with Truncated Backpropagation** — [2610.26030](https://arxiv.org/abs/2610.26030) | [GitHub](https://github.com/xjxyys/Truncate-or-Not)
  > 循环transformer复用共享层块以增加计算深度而不增参数，常用截断BPTT节省算力，但有偏梯度可能削弱循环收益。系统考察截断价值：联合变化模型规模、训练token数与前反向循环次数完成近600组训练，拟合出以「等效参数」统一刻画循环与截断的scaling law。结果显示联合优化时全量BPTT优于截断；同算力下更少循环的全量BPTT一致胜过截断设置；模型规模自由时最优为完全训练两个循环。

- **PhysEvolve: Verifier-grounded Self-evolution for Physical Reasoning with Executable Worlds** `[VLM]` `[RL]` — [2610.34921](https://arxiv.org/abs/2610.34921) | [GitHub](https://github.com/yelonhu/PhysEvolve)
  > VLM在动力学与物理因果问题上不可靠，且观测视频只记录事实轨迹，反事实训练数据稀缺。提出PhysEvolve验证器grounded自进化框架：每轮由共享VLM提出可执行世界程序，确定性物理引擎模拟基线与去体反事实分支并合成答案明确的视觉任务，精确验证反馈经GRPO更新共享策略，使模型从自建可执行世界持续构造训练问题，突破固定数据限制，提升因果物理推理。

## 2026年10月29日

- **DTCA: Denoising Token Credit Assignment for Reinforcement Learning in Diffusion Language Models** `[RL]` `[扩散模型]` — [2610.35201](https://arxiv.org/abs/2610.35201) | [GitHub](https://github.com/ZJU-OmniAI/DTCA)
  > 针对扩散语言模型（DLM）迭代去噪带来的RL信用分配难题，提出DTCA框架：度量token提交后对剩余掩码位置预测置信度的提升以估计token贡献，按词性分组；用贡献权重选择信息量大的去噪时间步并分配token级学习信号，再按策略更新引起的token级熵变化校准。在LLaDA-8B-Instruct上MATH500最高提升9.0分、GSM8K提升5.3分，不同生成预算下数学推理均稳定提升。

- **Amortizing Sequential Experimental Design in Reasoning LLMs** `[RL]` — [2610.20832](https://arxiv.org/abs/2610.20832) | [GitHub](https://github.com/anitakriz/ar-bed)
  > 研究如何将序贯贝叶斯实验设计（BED）摊销进LLM推理：将实验生成模型与LLM自身信念解耦，用信息增益奖励显式训练指导动作选择的推理，并考察生成模型构造、奖励估计、假设空间等设计。在Twenty Questions上，所得策略以远低于训练和推理时BED基线的成本获得更优的信息获取与任务表现，并泛化到未见类别；还能正向迁移到临床对话基准Medi-Q，表明信息收集可作为LLM中可泛化的推理技能。

- **LongZero: Enhancing Long-Context Reasoning in LLMs from Zero Data** `[RL]` `[长文本]` — [2610.30132](https://arxiv.org/abs/2610.30132) | [GitHub](https://github.com/zhennan1/LongZero)
  > 针对长上下文RL训练数据稀缺、现有零数据方法只覆盖短文本的问题，提出LongZero：让模型先以紧凑结构化形式自合成多跳推理任务的问题、答案与支撑证据，再将证据扩展为长多文档上下文，无需任何外部数据或更强教师模型；结合自合成的多轮检索任务用GRPO训练。在两种LLM、五个长上下文基准上，LongZero能泛化到真实任务并超越基于外部语料合成数据的基线，为提升LLM长上下文推理提供了自举可行的路径。

## 2026年10月30日

- **Intrinsic Distribution Matching** `[扩散模型]` — [2610.39633](https://arxiv.org/abs/2610.39633) | [GitHub](https://github.com/inclusionAI/IDM)
  > 提出IDM，改进单步/少步文生图的分布匹配蒸馏（DMD）。将reverse-KL场分解为高斯矩与非高斯残差，在保留完整DMD修正的同时，用生成器自身EMA特征空间的均值与标准差匹配作为显式矩约束，无需外部特征编码器。在Z-Image-Turbo 6B与Qwen-Image 20B上验证，2次网络评估下LongText中英文渲染达94.25%与90.20%，为同预算最高。

- **Look Only When Needed: Certificate-Guided Visual Routing for Efficient Diffusion VLMs** `[扩散模型]` `[VLM]` `[无需训练]` — [2610.36671](https://arxiv.org/abs/2610.36671) | [GitHub](https://github.com/hyeon9698/LOWN)
  > 针对扩散视觉语言模型每步解码重复处理整幅图像的浪费（视觉token占输入89-97%），提出免训练的证书引导视觉路由方法LOWN。分析发现平均仅22.8%的解码步骤真正需要图像；LOWN先在无图像条件下预测掩码token，仅当与上次图像条件预测不一致时才引入图像，一致部分作为可复用证书并决定该步解掩码数量，可自适应不同benchmark的图像依赖程度。

- **Read, Allocate, Route: Role-Coupled Tokenization for Pixel-Space Generative Transformers** `[扩散模型]` — [2610.40647](https://arxiv.org/abs/2610.40647) | [GitHub](https://github.com/JiongfanYang/SpecSlot)
  > 提出SpecSlot，一种像素空间整流流生成Transformer，将输出细节与全局注意力序列长度解耦。核心观察是低频结构需要全局交换而高频细节可局部建模：每个空间锚点扩展为多个slot并分配不相交的DCT频带，仅最低频slot参与全局注意力，其余仅局部交互，辅以空间头局部修正。ImageNet-256上收敛更快且FID相当，ImageNet-512上FID改善2.8。

- **VibeGame: Prompt-to-Game Development with AI-Native Engine and Self-Evolving Adversarial Agent Team** `[API]` — [2610.33106](https://arxiv.org/abs/2610.33106) | [GitHub](https://github.com/tettethu/VibeGame)
  > 提出VibeGame框架，从自然语言提示端到端生成完整可玩的2D游戏项目。其AI原生引擎将项目状态表示为schema校验的结构化文本，提供帧同步运行时控制，使agent能自主检查状态、执行动作并验证行为；其上构建8个专职agent组成的对抗团队，实现与审查分离的多轮修复闭环，并将验收项目蒸馏为可复用的骨架与模块。评测显示其在prompt-assets-to-game任务上优于现有方法。

- **HairDeck: Animation-Ready Stylized Hair Cards from a Single Image** `[扩散模型]` — [2610.40599](https://arxiv.org/abs/2610.40599) | [GitHub](https://github.com/hyz317/HairDeck)
  > 提出HairDeck，从单张图片直接生成动漫风格、可动画化的发片资产。将发片发型视为无序原语集合，用集合扩散Transformer对所有发片联合去噪（每张发片为单个token），同时生成驱动发片的弹簧骨骼链，可导出为即用格式。在CHARM测试集上Chamfer距离降低44%、发片方向误差减半以上，速度快33倍，单图生成质量超过CHARM与图生3D管线。

- **WebAnything: From the Wild Web to Scalable Agent Environments** — [2610.37786](https://arxiv.org/abs/2610.37786) | [GitHub](https://github.com/china-qijizhifeng/Web-Anything)
  > 提出WebAnything全自动框架，从真实URL重建有源可依、可复用的网站环境，无需逐站人工实现。Explorer-Builder采集浏览器可观测的结构、资源与交互结果，独立验证器检验候选并引导本地修复或定向重采。构建244个站点工件（14领域53类），支持12984个验收任务；保真度指标优于WebHarbor，用5856条轨迹微调Qwen3.5-9B使REAL成功率提升9.9个百分点。

- **Investor's Last Exam: Can AI Agents Do Equity Investment Without Seeing the Future?** `[API]` — [2610.38342](https://arxiv.org/abs/2610.38342) | [GitHub](https://github.com/Prophetlab/Investor-Last-Exam)
  > 提出Investor's Last Exam，由资深买方投资人主导的股票研究评测，要求严格冻结信息集合。三大组件：覆盖343万文档版本的版本化金融数据库，以时间戳约束检索；围绕分析师交付物的任务体系；通过金融依赖图将评分标准链接到来源与计算的专家评估框架。覆盖86个任务，联合评估研究质量、预测准确率与投资表现。GPT-6 Astra领先（68.1），但预测建模仅52.5分。

- **Multi-Token Prediction Done Right** — [2610.38331](https://arxiv.org/abs/2610.38331) | [GitHub](https://github.com/JaydenTeoh/Soft-MTP)
  > 指出标准多token预测（MTP）训练的缺陷：其交叉熵梯度可精确分解为拉动MTP头靠近模型自身NTP分布的KL自蒸馏项（利于投机解码）与信噪比低、掩盖有用信号的残差项，且随规模加剧。提出KL梯度恢复技巧：当两分布共享线性输出头时，可用直通梯度路由组合交叉熵梯度精确恢复KL梯度，无需词表大小的logit矩阵。Soft-MTP仅一行代码改动即可移除噪声残差。

- **Proving and Improving the Platonic Representation Hypothesis with JEPAs** — [2610.39302](https://arxiv.org/abs/2610.39302) | [GitHub](https://github.com/galilai-group/prh-proof)
  > 将Plato表征假设从猜想变成定理：证明当正样本对是同一场景的良好视角且错位有界时，任意模态独立训练的JEPA表征只相差一个旋转；并指出next-token prediction是视角不佳的JEPA，解释语言模型为何仅靠规模与视觉对齐。实验从14.5万标注扩到9.4亿图文发现对齐scaling law：良好视角样本比NTP少42倍，109M文本JEPA与DINOv2、CLIP的对齐超过参评LM。

- **Training Foundation Models with a Single Algorithm** `[RL]` — [2610.40564](https://arxiv.org/abs/2610.40564) | [GitHub](https://github.com/yudasong/unified-training)
  > 证明基础模型分阶段训练（预训练、midtraining、SFT、RL）的算法分离并非本质。通过将RL目标推导为对模型生成分布的极大似然拟合，把所有阶段统一为单一似然训练算法，训练生命周期转化为选择数据、比例与时机的决策问题。实现混合静态数据与RL生成样本的单一训练系统，受控与真实实验表明其改善精度-算力权衡与任务覆盖，保持通用能力，并为持续学习提供更强起点。

- **FDSML: Formula-Driven Supervised Metric Learning with Parameter-Aware Triplet Loss** — [2610.39423](https://arxiv.org/abs/2610.39423) | [GitHub](https://github.com/ShineiArakawa/fdsml)
  > 提出FDSML，将公式驱动监督学习（FDSL）从离散标签分类扩展为利用图像生成参数的连续关系监督：构建类内变化更大的FineFractalDB数据集，并提出参数感知Triplet损失，按迭代函数系统参数空间的距离选正负样本。ResNet-50上Recall@1在SOP从65.6%升至74.0%、Cars从56.2%升至78.4%，同时保持分类竞争力与更强鲁棒性。

- **Matched Capabilities, Different Behaviors: A Controlled Study of MCP and CLI Interfaces for Language Agents** `[API]` — [2610.34298](https://arxiv.org/abs/2610.34298) | [GitHub](https://github.com/ModalityDance/MICA)
  > 提出MICA，研究当可执行能力完全匹配时，MCP与CLI接口表征差异是否改变语言agent行为。从同一语义动作契约渲染两种接口并接入同一运行时，跨6个模型3个环境评测发现：接口差异显著影响任务表现与交互成本，并延伸到语义动作选择、失败路径与恢复；94.3%的2004条配对轨迹出现结构化分歧且早期差异沿交互传播，接口设计本身已成为agent决策的一部分。

- **Youtu-Parsing-Omni: One Encoder, One Schema, All Modalities** `[VLM]` — [2610.39301](https://arxiv.org/abs/2610.39301) | [GitHub](https://github.com/TencentCloudADP/youtu-parsing)
  > 提出Youtu-Parsing-Omni全模态解析器，将文档、图像、音频、视频转为时空grounded记录，作为agent跨模态阅读定位与引证的感知层。核心是一个编码器服务所有模态、一个schema服务所有任务：Youtu-Omni-Encoder在统一时空坐标系共享权重编码各模态，融合层使视频帧关联音频；OmniSchema统一10种任务并用自进化训练OSAD，单一5B模型达多项SOTA。

## 2026年11月2日

- **R^2Orch: Recursive Self-Improvement for Agent Orchestration via Self-Play within a Skill-Internalization Loop** `[RL]` — [2610.22740](https://arxiv.org/abs/2610.22740) | [GitHub](https://github.com/beita6969/R2Orch)
  > 提出递归自博弈编排框架R²Orch，通过内外双循环实现智能体编排器的自我改进：内循环在自选题任务上进行自博弈，外循环通过技能撤回持续优化内循环本身。提出递归可学习性目标奖励能持续产生差异化结果的任务提议，并以贝叶斯拔插检验撤回已内化的技能，使编排器逐步收敛到零技能部署。在问答、数学、代码和交互任务的12个数据集上稳定超越基线，开源代码、9B模型与数据集。

- **CEPO: A General Framework for Improving Prompt Optimization in Multi-Agent Systems** `[API]` — [2610.34722](https://arxiv.org/abs/2610.34722) | [GitHub](https://github.com/mlvlab/CEPO)
  > 提出CEPO框架，将多智能体系统的提示词解耦为共享的协调者提示与智能体专属的执行者提示，按各自角色分别更新：协调规则跨智能体一致精炼，执行指令独立可调。框架提供提示结构与优化引导，可与PE2、OPRO、ProTeGi等现有提示优化器即插即用。在4个领域11个基准上，应用于4种优化器均稳定提升性能，消融与定性分析支持该设计，文档理解多智能体上的受控实验还表明优化预算效率与智能体数量扩展性均得到改善。

- **HALO: Human-Grounded Granular Evaluation of Proactive Agents** `[API]` — [2610.39086](https://arxiv.org/abs/2610.39086) | [GitHub](https://github.com/CedricPei/HALO)
  > 提出HALO，面向主动式智能体的人工细粒度评估方法。构建HALO-Arena测试场，覆盖依赖、阻塞、风险、机会4类主动需求、10个日常领域与50个个人环境，要求智能体检索证据后再判断是否干预；并发布HALO-8K数据集（10个模型×400场景、20名专家标注）。核心发现：过度主动是主要失效模式，时机过早或强度过量占被拒响应的61.20%；最佳专有与开源模型可接受率分别为72.88%和56.63%。

- **On the Origin and Evolution of Training-Inference Mismatch in LLM Reinforcement Learning** `[RL]` — [2610.40945](https://arxiv.org/abs/2610.40945) | [GitHub](https://github.com/Skylanding/Training-Inference-Mismatch)
  > 研究LLM强化学习训练-推理不匹配的起源与演化。将采样器与训练器间的不匹配精确分解为推理引擎的数值偏差与异步采样的策略滞后：数值偏差近似恒定，以前缀中心化即可消除其主要偏移；策略滞后则形成自我强化的反馈回路，重要性加权仅在滞后比集中时有效（Qwen3-1.7B上有效样本量跌破一半时失效）。据此提出DLC校正，结合数值中心化、滞后比截断与采样器重同步，统一稳定两类失配来源下的训练。

- **SciGame: Let Agents Play the Scientific Discovery Games in the Real and Counterfactual World** `[API]` — [2610.37919](https://arxiv.org/abs/2610.37919) | [GitHub](https://github.com/yushengzh/scigame)
  > 提出SciGame基准，将科学文献转化为结构化科学卡片，为每条定律构建原始与量纲一致的反事实环境对，在经典历史定律集与知识截止后的时新论文集上评估智能体。支持候选引导识别与开放式发现两种任务模式，及仅先验、固定交互、自适应实验三种协议。对5个前沿模型的实验发现：熟悉先验在定律被改动后反成负担；自适应实验仅助强模型却伤弱模型；好的解释可掩盖定量失败，精确符号形式的归纳仍是主要瓶颈。

## 2026年11月3日

- **CUA-Master: Scaling Computer-use Agents through Open-World Recursive Improvements** — [2611.03126](https://arxiv.org/abs/2611.03126) | [GitHub](https://github.com/xlyu0106/CUA-Master)
  > 提出CUA-Master计算机操作智能体嵌套双循环递归改进框架。系统层外循环通过「世界-数据-模型」飞轮持续引入开放世界语料，利用模型弱点指导下轮数据构建与优化迭代；数据层内循环结合开放世界种子挖掘与自催化传播，从教学视频中挖掘真实工作流并以视觉-语义双路径重建轨迹，合成多样、复杂、可验证的任务。配合反馈引导的快照回滚重试机制，实现高效可靠的轨迹采集与智能体能力持续扩展。

- **CoworkOS:Scaling Agent Coworkers for Real-world Automation** `[API]` — [2611.03178](https://arxiv.org/abs/2611.03178) | [GitHub](https://github.com/RUC-NLPIR/CoworkOS)
  > 提出CoworkOS通用长程工作执行框架，将任务策略与执行管理分离：模型负责动作决策、任务委派与结果验收，运行时维护状态与反馈闭环。三层架构支持直接执行或同步/异步委派子智能体；共享应用层让人类与智能体查看并修改同一份文档、演示文稿、CAD模型与Blender场景，人类可通过对话或直接修改作品参与协作。引入分层工作区与持久语义记忆，跨智能体、跨会话延续工作文件、关键决策与长任务日志，支撑真实场景的长时程人机协作自动化。

- **PhotoGuider: Composition-Aware Cropping and 360^{circ} View Framing with Explainable Photographic Assessments** `[VLM]` — [2611.02897](https://arxiv.org/abs/2611.02897) | [GitHub](https://github.com/NTUneillee/PhotoGuider)
  > 提出PhotoGuider「先测量后取景」方法，首次将360度全景的观看方向发现与构图裁切统一处理。利用基础视觉模型与任务专用模型提取共享的构图感知特征，组织为主体、构图、美学、完整性四类摄影token，由紧凑学习打分器完成方向选择与取景，并输出相机参数支持原生重渲染；微调MLLM解释器生成以测量结果为条件的构图解释。在两个标准2D裁切基准上取得最高平均mIoU；120名参与者的盲评中，其在100个全景场景上的排序优于对比方法。

- **LEANGUARD: Lean-Verified Guardrails for Tool-Using Agents** — [2611.02332](https://arxiv.org/abs/2611.02332) | [GitHub](https://github.com/DebarghaG/LeanGuard)
  > 提出LeanGuard运行时护栏，在工具调用到达环境前以Lean4编写的形式化策略逐次检查每次调用。策略结合状态谓词与作用域过去时序算子，求值默认拒绝，且判定过程经Lean4定理证明与LeanLTL语义等价。被拒调用可通过规则反馈或证明引导修复纠正：后者由Lean元编程自动搜索满足策略且保持用户意图的邻近调用。在Tau-Bench上五个Qwen模型（0.8B-27B）的违规调用降为零且任务成功率无显著变化；在DTap上将直接提示注入成功率从57.9%降至5.9%，良性任务成功率不受影响。

- **DeFT-RAG: Decomposing Multi-Hop Questions into Self-Contained Sub-Questions with Reusable Answers** `[无需训练]` — [2610.37826](https://arxiv.org/abs/2610.37826) | [GitHub](https://github.com/Dingyi-Kang/DeFT-RAG)
  > 提出DeFT-RAG多跳问答RAG框架，针对迭代式RAG需LLM同时承担规划、依赖跟踪、问题重写等多重职责导致准确率受限的问题，改为一次只生成一个自包含子问题，显式命名所问实体，彻底免除规划与重写负担；剩余工作移出LLM，由规则化QA表更新追踪已回答问题及待办状态，已检索答案缓存复用避免重复检索。LLM由此专注单一细粒度推理任务。在多跳问答基准上，DeFT-RAG以更少LLM调用取得优于迭代式RAG方法的准确率，并降低端到端延迟。

- **BYOD: Build Your Own DLM - Efficient Autoregressive-to-Diffusion Language Model Conversion** `[微调]` `[扩散模型]` — [2610.41574](https://arxiv.org/abs/2610.41574) | [GitHub](https://github.com/RuurdKuiper/BYOD)
  > 提出BYOD，一种仅使用LoRA的高效自回归到扩散语言模型（DLM）转换方法。无需架构特定调参即可在Gemma 2 9B、Llama 3.1 8B、Qwen2.5 7B与Ministral 8B上诱导扩散生成，是首个报道的Mistral系AR转DLM；适配器仅占最终参数4.1-5.8%，基座参数全部冻结，每次转换最多消耗102.4M token，单张Colab GPU上3.1-4.0小时完成。转换后模型可从全掩码序列生成并利用双向上下文。BYOD-Gemma在九任务评测达50.6%平均准确率，逼近LLaDA 8B Instruct的51.9%。

- **Library of Layers (LoL): Adaptively Ordering Transformer Layers at Runtime** — [2611.03526](https://arxiv.org/abs/2611.03526) | [GitHub](https://github.com/arahmani1/library-of-layers)
  > 提出Library of Layers (LoL）架构，让语言模型像程序员组合计算原语一样，在推理时动态排序Transformer层。仅一个超参数（全局层块库大小）即可在参数复用与稀疏性间连续过渡，统一泛化dense、深度循环与MoE三类架构的参数-FLOPs效率权衡。文本预训练上性能与三类基线相当；在数独与迷宫合成数据上，模型自发用不同层序实现不同解题策略，且可通过干预路由强制指定策略；多语种自然语言场景下也呈现不同的层序选择模式，展现出新的可解释控制能力。

- **SIMIT: Self-Improving Vision-Language Models via Imagination at Test-Time** `[无需训练]` `[VLM]` — [2611.00053](https://arxiv.org/abs/2611.00053) | [GitHub](https://github.com/monurcan/simit_paper)
  > 提出SIMIT测试时自改进框架：视觉语言模型在回答无标注测试查询前，先自行想象并构造查询特定的训练数据。通过先指定答案再生成图像的方式合成（问题、答案、图像）三元组，即使答不对目标题也能构建有效练习样本，避免多数投票类自奖励强化已有错误；结合原生图像生成与可扩展技能库（文档、图表、结构图等），多阶段验证保证图像与答案一致，难度过滤保留高信息量样本用于测试时更新。在多个多模态评测基准上显著提升VLM的测试时性能，全程无需人工标注或外部模型。

- **DR Pixel: Page-Native Deep Research with Vision-Language Models** `[VLM]` `[微调]` — [2611.03097](https://arxiv.org/abs/2611.03097) | [GitHub](https://github.com/StarTrail-org/DRPixel)
  > 提出首个开源端到端多模态深度研究智能体DR Pixel，以渲染页面图像作为唯一检索与推理单元，在106万页语料上直接处理表格、图形与公式，克服OCR文本化造成的信息损失。构建DRPixelBench基准，发现免训练的page-native DR已在GPT-5.4、Gemini-3.5-Flash、Qwen3.6-27B等模型上超越OCR基线且工具调用更少。进一步提出反事实信用重加权方法，对教师轨迹细粒度区分关键推理动作与冗余失败尝试，用于智能体监督微调，提升训练效率与最终深度研究性能。

- **Can Coding Agents Sustain Continual Evolution without Forgetting?** `[API]` — [2611.03219](https://arxiv.org/abs/2611.03219) | [GitHub](https://github.com/THU-Agent/continual-harness-evolution)
  > 首次系统研究编码智能体harness持续自我进化中的灾难性遗忘问题。将三个软件工程任务数据集组织为六个进化方向，对两种代表性harness进化方法开展连续进化实验。结果显示后续任务进化会显著损害既有任务表现：DeepSeek-V4-Flash经Meta-Harness进化后SWE-Bench达94.0%，但继续在FeatureBench等方向进化后性能明显回退，揭示单一任务上的harness自进化结论无法直接推广到多任务场景。工作开源了完整实验框架、meta-harness与种子智能体代码，为多任务智能体持续进化研究提供基础。

- **DAMI: Dual-Axis Memory Initialization for Enhanced Long-Context Retrieval in Gated Linear Attention** `[长文本]` — [2610.41994](https://arxiv.org/abs/2610.41994) | [GitHub](https://github.com/SpeedAI-Lab/DAMI)
  > 提出DAMI双轴记忆初始化方法，在训练前联合配置门控线性递推的A_log与dt_bias参数，改善有限状态记忆对长上下文检索的限制。沿注意力头维度分配几何时间尺度以覆盖不同检索距离，沿层维度构造低-高-低输入敏感度剖面，仅用少量激活样本校准GDN家族实现，不增加任何可训练参数。在GDN、KDA、GDN2、Mamba-2、RWKV-7五类模型上，RULER风格检索平均准确率较随机初始化基线提升5.29至16.71个百分点，语言建模、常识推理与真实检索任务性能基本持平。

## 2026年11月4日

- **Route Anything: A Study of Model and Policy Routing for General-Purpose AI Systems** — [2611.05275](https://arxiv.org/abs/2611.05275) | [GitHub](https://github.com/InfRec-Cardinal/route-anything)
  > 本文提出 Route Anything，一个面向通用 AI 系统的统一模型与策略路由研究框架。作者构建了覆盖语言理解、图像/视频/语音生成、编码与工作智能体、机器人操作等 25 个基准的全模态轨迹矩阵，包含 452 个候选配置的 37 万余次评分运行，并建立了质量-成本权衡下最优路由的理论刻画。实验表明路由信息越充分收益越大，学习路由器的潜力被系统验证。

- **Words Caught in the Heart: Simulating Person-Specific Expression for Self-Opaque Clients in Psychotherapy** `[API]` — [2611.00617](https://arxiv.org/abs/2611.00617) | [GitHub](https://github.com/whunextgen/Pandora)
  > 本文提出心理治疗来访者模拟框架 Pandora，针对现有 LLM 模拟器表述过于清晰连贯的问题，显式建模心理状态如何转化为个体化的 situated 表达。框架包含状态更新、主观评估归因、内容策略规划与独立的表达规划器，将决策与客户语言风格结合。在四个咨询数据集 115 个案例上，其表达相似度与披露对齐分数最高，被判为 AI 味的比例仅 7.2%，远低于基线的 43.3%~67.2%。

- **Think Less, Locally: Local Preference Learning for Reasoning Compression** `[RL]` — [2611.04814](https://arxiv.org/abs/2611.04814) | [GitHub](https://github.com/MuyaoYuan/LoCo)
  > 本文提出 LoCo，一种针对推理压缩的局部偏好学习方法。它从模型自身轨迹中检测过度思考状态，冻结推理前缀并从同一状态重新生成更短的验证续写，构造状态条件偏好对用 DPO 训练，教会模型何时继续思考、何时收尾。训练数据完全来自自生成的数学轨迹，数学基准上缩短 41.7%~45.4% 输出长度、代码上缩短 23.4%~36.3%，同时保持甚至提升精度，且纯数学训练可迁移到代码生成。

- **Axion 1.0: Open Agent Foundation Models, Simplified** `[RL]` `[微调]` — [2611.03233](https://arxiv.org/abs/2611.03233) | [GitHub](https://github.com/bytedance/axion1_0)
  > 字节跳动推出全开源智能体基座模型 Axion 1.0，训练配方极为简洁：仅两阶段轻量 SFT 加一轮强化学习，无需专门的 mid-training、DPO 或 on-policy 蒸馏。第一阶段通过模型感知的数据构造培养自包含推理，第二阶段借助可自动验证的真实数据任务扩展工具依赖推理，RL 进一步强化长程交互。模型在多个智能体基准上表现强劲，部分可与商业旗舰模型竞争，并完整开放数据构造与训练代码。

- **ToolSpace: Scaling Tool-Centric Environment Synthesis for Long-Horizon Agents** — [2611.05036](https://arxiv.org/abs/2611.05036) | [GitHub](https://github.com/dongguanting/ToolSpace)
  > 本文提出 ToolSpace，一个以工具为中心的长程智能体环境合成框架。它从真实 MCP 服务执行轨迹中用确定性规则挖掘工具间数据、状态与重试依赖并聚类成环境，再以带回滚的状态感知随机游走生成任务，仅保留可重放样本。在七个工具使用基准上，它使 Qwen3.6-35B 平均分从 23.0 提升到 41.0（RL 后 43.2），造出的 Pro 版使前沿模型最多降 38.2 分。

- **VidUEU-Agent: A Data-Curation Agent for Multimodal Understanding, Editing, and Unified Tasks** `[VLM]` — [2611.04418](https://arxiv.org/abs/2611.04418) | [GitHub](https://github.com/LRuca/VidUEU-Agent)
  > 本文提出 VidUEU-Agent，一个从原始视频自动合成多模态指令数据的智能体管线，覆盖理解、编辑与统一任务。管线分四阶段：全局感知过滤低质镜头、挖掘关键帧与多模态信号、构建元数据并按元数据路由合成指令样本；其突出特点是能依据下游训练结果自主迭代数据分布，持续优化数据质量、均衡性与训练效果。基于该管线构建的 VidUEU-100K 数据集在多个代表性基准上为基线模型带来显著且一致的性能提升。

- **WebHarbor: Docking Real Websites for Evolving GUI Agent Environments** `[RL]` — [2611.03634](https://arxiv.org/abs/2611.03634) | [GitHub](https://github.com/aiming-lab/WebHarbor)
  > 本文提出 WebHarbor，一套包含 153 个可执行、Docker 化的真实网站重建环境，在确定性控制下还原真实网页服务的界面、内容与功能工作流。环境由任务驱动的人机协作构建并持续演化、人工审计把关，共含 3518 个覆盖多步与登录后流程的任务。在其中做 RL 训练的 Qwen 4B 级 GUI 智能体可泛化到未见任务，四个基准上与领先开源 GUI 网页智能体持平。

- **SpecPilot: Autonomous Algorithm Discovery and Systems Optimization for Speculative Decoding** `[API]` `[无需训练]` — [2611.02501](https://arxiv.org/abs/2611.02501) | [GitHub](https://github.com/StargazerX0/SpecPilot)
  > 本文提出 SpecPilot，一个自主发现推测解码算法与系统优化的智能体闭环。每轮由代价模型定位当前系统与理论上限的差距，并行智能体探索优化方向，token forcing 逐词对照原版输出以检测奖励作弊，结构化记忆迁移已验证机制。它发现了无损 12-bit 权重格式、树验证与多种批处理机制，在四种目标模型、两种 GPU 上将加速比从 4.46 倍提升至 10 倍以上，无需训练、不损质量。

- **"Shall We Approve?" Consequence-Aware Approval for Autonomous Coding Agents** `[无需训练]` — [2610.40753](https://arxiv.org/abs/2610.40753) | [GitHub](https://github.com/wudaoz/Caper)
  > 本文提出 Caper，一种面向自主编码智能体的后果感知命令审批机制。它在快照沙箱中预执行每条命令，向独立审批器提供有界的影响报告，允许则提交、拦截则回滚并附带可供智能体行动的原因，突破了现有审批器只看请求与命令文本的局限。在 SABER 上其有害结果率仅 6.7%（其他系统至少 14.8%），在 YoloFS-Ext 上为 7.8%（其他至少 35.3%），且只误拦 1.0% 的安全孪生任务。

- **Switch-SWE: Do Coding Agents Hold Focus When Switching Between Unfinished Tasks?** — [2611.02017](https://arxiv.org/abs/2611.02017) | [GitHub](https://github.com/Miraclecsc/Switch-SWE)
  > 本文提出 Switch-SWE，评测编码智能体在穿插多个未完成任务的会话中恢复焦点任务的能力。每个焦点任务在不间断与切换两种匹配会话中对照评测，仅最终焦点补丁计分。基准含 19 个 Python 仓库的 200 个焦点任务、400 个匹配会话。7 个编码智能体的平均解决差距为 11.5 个百分点，轨迹分析揭示跨任务需求混淆与任务状态丢失问题，作者还给出即插即用的上下文管理模块。

- **Can AI Reviewers See Your Efforts to Improve Your Paper? A Large-Scale Study of Paper Revision Trajectories** `[API]` — [2611.02244](https://arxiv.org/abs/2611.02244) | [GitHub](https://github.com/c-steve-wang/PaperTrace)
  > 本文基于 PaperTrajectory-2026 数据集（五大 AI 会议 6959 篇论文修订轨迹，沿 14 个维度自动标注变化）研究 AI 审稿人能否感知作者的改进。8 个 AI 审稿人独立评估各版本稿件，结果显示：审稿人对多数重大改进维持原分，分数变化方向一致性弱；修订维度与涨分仅呈审稿人特异的弱关联；一条简短负面用户意见即可抹平评分优势，说明实质性修订未被评分一致反映。

- **Do We Need an LLM to Know Why Sources Conflict? Decision Models for Knowledge-Conflict Typing in RAG** `[API]` — [2610.36915](https://arxiv.org/abs/2610.36915) | [GitHub](https://github.com/Parv17k/decision-models-conflict-typing)
  > 本文研究 RAG 中检索来源冲突类型判定：来源分歧时正确响应取决于分歧原因。作者评估网关上 11 个 decision model（单次前向输出选项概率）与 Gemini 系列在 CONFLICTS 基准的表现。决策模型直接询问准确率 50%~67%，10 个匹配或超过 Gemini 2.5 Flash 且成本低数倍；将最不自信的四分之一查询级联到 Gemini 3.8 Flash 可持平其精度。

- **Going Deeper With Memories** — [2611.05255](https://arxiv.org/abs/2611.05255) | [GitHub](https://github.com/akhadangi/deepmem)
  > 本文提出 DeepMem，面向字节级语言模型的因果多尺度架构，将语义压缩与精确字节保留分离。可逆子带变换构建更短序列的层级结构，无损载体与细节边带保留字节身份；fast weight 记忆块沿编码器分层工作，注意力超分辨率解码器恢复字节分辨率。DeepMem 在 FineWeb-Edu 与 PG19 上优于同规模字节级 Transformer，瓶颈细化节省约 7600 倍 FLOPs。

- **EvoTeam: Multi-Agent Collaboration via Evolving Teams** `[API]` — [2610.39813](https://arxiv.org/abs/2610.39813) | [GitHub](https://github.com/DEEP-JLU/EvoTeam)
  > 本文提出 EvoTeam，一个以协作为中心的进化框架，联合进化多智能体系统的团队组织、交互规则与个体技能。它维护可复用团队库，按任务选择或组建团队并以团队专属交互规则引导协作，协作经验在兼容团队语境内积累、个体技能跨团队复用，克服了现有方法团队重组受限、交互规则被跨语境复用的问题。在四个基准上的实验验证了 EvoTeam 在异构任务上进化协作的有效性。

- **Mage-VL-Cowork: A Full Training Recipe to Learn Hybrid Computer Use From Evolved Harnesses** `[VLM]` `[RL]` — [2610.40747](https://arxiv.org/abs/2610.40747) | [GitHub](https://github.com/microsoft/Mage)
  > 微软提出 Mage-VL-Cowork，一个 4B 混合计算机使用智能体，在单一策略内结合视觉 GUI 操作与代码、终端执行。模型从通用多模态检查点出发，经跨 midtraining、SFT 与 RL 的五阶段课程训练。配套引擎合成 29 万余任务、覆盖 6915 个技能，并经进化教师 harness 获得高质量轨迹，最终在 OSWorld-Verified 上达 66.0%，为该参数量级最优。

- **Every Pixel Is an Option: A System One Model for Medical Ultrasound Biometry** `[VLM]` — [2611.03360](https://arxiv.org/abs/2611.03360) | [GitHub](https://github.com/moeinheidari7829/Kev-Bio)
  > 本文提出 Kev-Bio，一个用于超声生物测量的视觉语言模型，用临床测量问题引导解剖标志点检测，减少人工卡尺放置的观察者间差异。模型用语言模型的决策表示为每个卡尺端点生成查询，与共享稠密超声特征匹配产生空间概率图，导出标志点坐标与测量值，端到端训练。在九视角 FU/GU Biometry 2026 数据集上，平均径向误差 22.50 像素、测量 MAE 15.38，优于基线。

## 2026年11月5日

- **What Does Multi-Turn Reinforcement Learning Really Improve in LLM Agents?** `[RL]` — [2611.06483](https://arxiv.org/abs/2611.06483) | [GitHub](https://github.com/GaryStack/Rethinking-Agent-RL)
  > 系统剖析多轮 Agentic 强化学习究竟提升了什么。通过 Pass@(K,T) 在采样宽度与交互深度两维评估，发现轨迹级 RL 优势依赖充足轮次预算，预算收紧时收益显著衰减；Agentic RL 也非均匀提升单步决策质量，优势集中在错误恢复与长程韧性。为缓解部署风险，论文讨论过程监督信号的利弊，提出 BudgetMix RL，在训练中动态变化交互预算，实验表明其在多样化执行设定下均取得稳健性能。

- **StreamDuo: A Live Commentator and a Research Agent for Unseen Games** `[VLM]` `[微调]` — [2611.01120](https://arxiv.org/abs/2611.01120) | [GitHub](https://github.com/ZixianGao/StreamDuo-code)
  > 研究跨游戏流式解说：单个游戏上训练的模型解说未见游戏时，只能迁移解说时机，无法迁移游戏知识。提出 StreamDuo：可训练解说员遇到无法命名的画面即发送当前帧，冻结的检索智能体两秒后返回数条游戏百科条目。仅训练解说员，分两阶段：信息增益标签教会它只在答案有用时提问，自蒸馏教会它利用噪声答案。在十个未见游戏上测试，实体召回从 0.082 升至 0.116，源游戏泄漏从 9.9% 降至 1.0%。

- **NitroFusion2: Bringing Adversarial Loss to the Text Stream of Multimodal Diffusion Transformers** `[扩散模型]` — [2611.05648](https://arxiv.org/abs/2611.05648) | [GitHub](https://github.com/ChenDarYen/NitroFusion2)
  > 传统对抗扩散蒸馏依赖图像特征做判别，针对多模态扩散 Transformer 重新思考：文本流经联合注意力已读取图像，又与文本条件绑定。提出文本流对抗蒸馏 TSAD，以中间文本 token 状态为新的对抗表示；并提出 ACD，以排版、物体、风格等侧面为判别器条件引导训练。两者整合为 NitroFusion2，将少步蒸馏从 4-8 步降至 1-2 步且质量相当，一步生成即可产出清晰文字与丰富细节。

- **Hybrid Computer Use: A Unified Programmatic, Semantic, and Visual Interface for General Agents** `[API]` — [2610.41432](https://arxiv.org/abs/2610.41432) | [GitHub](https://github.com/microsoft/Hybrid-Computer-Use)
  > 指出以截图加键鼠操作为中心的电脑使用界面强加了人类交互先验，模型反复读屏，计算机的语义与编程能力被闲置。提出 HCU，统一三条通道：命令行编程交互、无障碍接口语义交互、GUI 视觉交互。AX 工具返回紧凑观测、批量执行动作并以 diff 报告效果；HCU skill 引导模型组合通道。在 OSWorld 2.0 上取得最高 Partial 与 Binary 分数，各模型效率与成功率均超基线。

- **How I Aligned Your Model: Scaling Up Multilingual Safety Training with Templates** `[微调]` — [2610.40516](https://arxiv.org/abs/2610.40516) | [GitHub](https://github.com/swiss-ai/msafetemp)
  > 针对安全对齐过度聚焦英语、损害低资源语言的问题，提出可扩展的模板化数据增强流程：从有害提示提取安全模板，翻译后以文化真实实体填充槽位，批量生成多语言拒答与良性语料，发布覆盖 60 种语言的 MSafeTemp 语料。实验揭示仅英语评估会误判多语安全性：英语下失败的攻击一旦翻译即成功，文化本地化变体还暴露更多漏洞。模板增强的训练数据多样性更高，显著提升英语之外的安全性能。

- **Multi-layer Indexer: Overlapping Selection and Attention in DeepSeek Sparse Attention** `[长文本]` `[无需训练]` — [2611.03768](https://arxiv.org/abs/2611.03768) | [GitHub](https://github.com/ArjunKrishnak/dsa-multi-layer-indexer)
  > DeepSeek 稀疏注意力每层前需用 indexer 扫描 KV cache 选 top-k token，长上下文 decode 耗时主要在此。相邻层选中 token 高度重合，一层可沿用上一层选择使 indexer 与注意力并发，即 Multi-layer Indexer。免重训练、无新增权重，SGLang 内可运行，在 V3.2 与 GLM-5 上较 IndexCache 提速 14.5%。

## 2026年11月6日

- **Harness-S: Learning from Sibling Harnesses for Generalizable Agent Training** `[RL]` — [2611.04277](https://arxiv.org/abs/2611.04277) | [GitHub](https://github.com/DeepExperience/Harness-S)
  > 提出Harness-S智能体训练框架。观察到从同一系统演化出的兄弟harness具有局部性、互补性与非平稳性，方法沿不同修复方向演化出专用兄弟harness组成固定池，仅在基harness全部失败时调用互补救援，用新轨迹替换失败组做强化学习；自适应路由器依据行为画像与多LLM投票选出Top-k变体并随策略刷新。在AppWorld、SWE-Gym、DBBench上，训出的单一策略回到原始harness仍显著优于纯策略训练，复用路由器做Rank-1推理还可提分。

- **TailSteer: Trajectory-Tail Steering for Drift-Resistant Multi-turn Image Editing** `[扩散模型]` — [2611.06741](https://arxiv.org/abs/2611.06741) | [GitHub](https://github.com/Lyricccco/tailsteer)
  > 提出TailSteer末段训练框架，解决多轮图像编辑中编辑输出被反复复用、微小偏差累积成严重视觉漂移的问题。核心思想是早期去噪动态与基础模型保持一致，将保真修正集中在去噪轨迹尾部抑制细粒度偏差；修正信号来自编辑模型自身的on-policy去噪rollout，以未改动源内容为参照，无需人工编辑监督对。在FLUX、SenseNova、Qwen三个模型族上，15~20轮编辑累积漂移大幅降低，文生图与单轮编辑性能基本保留，证明长程编辑鲁棒性可由末段训练解锁。

- **EvoMemState: Evolving Memory State for Personal Agents** `[MeM]` `[RL]` — [2611.03743](https://arxiv.org/abs/2611.03743) | [GitHub](https://github.com/XMUDeepLIT/EvoMemState)
  > 提出EvoMemState状态中心的个人智能体长期记忆框架，弥补事实中心范式忽视事实间更新、约束与冲突的不足。框架包含三个组件：本体引导的记忆状态归纳抽取持久事实并构建关系状态，维护其有效期、适用范围与演化关系；基于强化学习的状态演化将记忆使用经验内化为策略，生成面向当前请求特定推理状态；状态感知推理融合相关事实、关系状态与推理状态指导智能体。在长期对话与记忆使用基准上，一致优于现有记忆系统。

- **Towards Foundation Decision Models: Drex** `[RL]` — [2611.07854](https://arxiv.org/abs/2611.07854) | [GitHub](https://github.com/nace-ai/drex-decision-models)
  > 提出Drex决策模型家族（8B至27B Max四款），不做自回归解码，直接对给定选项返回概率分布，规避长链推理生产中答案不一致、需解析输出、成本高延迟大的问题。请求由状态（文档、记录、智能体上下文，可含图像）与选择、是非或评分题组成；训练结合SFT、修正反馈强化学习RLAF与视觉微调，一致性损失提升选项顺序鲁棒性。Decision Index上Max以67.52刷新所比决策模型SOTA（Jev为60.70），典型请求仅183ms，GPT-6 Sol约2秒。

- **SAE Interprets MoE: Sparse AutoEncoders Reveal That MoE Experts Exhibit Human-Interpretable Fine-Grained Specialization** — [2611.08089](https://arxiv.org/abs/2611.08089) | [GitHub](https://github.com/ByteDance-Seed/SAE-interprets-MoE)
  > 用稀疏自编码器SAE研究MoE专家特化机制。在MoE层输出上训练SAE，由于该输出是路由器加权的专家和且编码器为仿射变换，每个隐单元前激活可精确分解到各专家贡献，聚合得到每个专家主导的隐单元集合，刻画贡献而非门控意义上的特化。在Qwen3-30B-A3B第4、30、46层上，贡献远比门控集中，多数隐单元仅一两个主导专家；自动解读揭示细粒度分工，如Java与前端网页、几何与算术各有专属专家。

- **VFlash: Fast, Accurate Visual Planning via Flash Primitive Decoding** `[VLM]` — [2611.08449](https://arxiv.org/abs/2611.08449) | [GitHub](https://github.com/NVlabs/Eagle)
  > 提出VFlash视觉规划快速解码方法。物理AI任务中自回归视觉-语言模型逐坐标token生成点、框、轨迹等基元代价高昂，VFlash利用基元已知结构训练轻量drafter，一次前向联合预测整个基元坐标，布局自适应基元类型、维度与长度；空间精度无需复现自回归token序列，直接接受结构合法预测。在2D/3D机器人轨迹任务上降低预测误差，3D点运动预测约提速25倍；以其规划为条件的世界动作模型在MolmoSpaces四套件上成功率70.2%，超基线62.6%。

- **Decoupled Predictive Decision Making: A Shared Conditional Predictor for Agents** `[无需训练]` — [2611.02075](https://arxiv.org/abs/2611.02075) | [GitHub](https://github.com/StartLuxLabs/StartLux-Decision)
  > 提出解耦预测式决策架构DPDM，将异构智能体决策统一为共享预训练学习器的条件预测问题。语言模型提供当前与历史记录的语义表示，通用条件预测器从证据中预测任务目标；预训练提供可复用推断能力，部署证据实例化问题特定预测，两个模型神经参数均不更新。工具判断、候选偏好、推理评估等共享证据-查询接口，由决策规则映射为选择。单个冻结LimiX-2预测器服务五类任务，以Qwen3.5-27B为编码器，50个基准平均准确率从few-shot的78.80%提升至84.92%。

- **Identically Trained Language Models Break on Different Jailbreaks** — [2610.34074](https://arxiv.org/abs/2610.34074) | [GitHub](https://github.com/cerulean-works/castor)
  > 研究越狱脆弱性更多由预训练run还是数据配方决定：对25种数据配方，各取3个预训练种子的1B基座模型，施加相同安全后训练（2个种子），共150个模型，收集其对共享越狱提示的非拒答率并两两关联。同一预训练run的后训练副本相关性高达0.984，换预训练种子降至0.811，换数据配方仅0.779，在全部配方及150M、300M参数上成立；某检查点上最优的91个攻击模板，换新预训练种子后仍最优的仅27%（换后训练种子为67%）。预训练run还留下可识别指纹，75个run可被100%识别。

## 2026年11月9日

- **LowRAM: Low-Rank Keys and Amortised Values for Composable KV Cache Compression at Test-Time** `[长文本]` `[无需训练]` — [2611.07025](https://arxiv.org/abs/2611.07025) | [GitHub](https://github.com/lowram-model/lowram)
  > 针对KV缓存随上下文线性增长、限制批大小与吞吐的问题，本文发现注意力头内value大都可以由key预测，提出免训练的KV缓存压缩方法LowRAM：测试时为每个头拟合轻量预测器，只存重建误差最大的token残差，实现近无损4倍value压缩，可配元学习初始化降低prefill开销，并叠加跨层低秩key压缩。在Llama、Mistral等三个模型家族上接近无损，4倍压缩下峰值解码吞吐最高提升5倍。

- **Steerable Multi-Objective Group-Relative Preference Optimization with Jointly Trained Low-Rank Adapters** `[RL]` `[微调]` — [2611.09634](https://arxiv.org/abs/2611.09634) | [GitHub](https://github.com/ckarouzos/lambdamix)
  > 针对部署中需在多目标间灵活切换权衡、而标准后训练只产出固定权重单一策略的问题，本文提出LambdaMix：在冻结基座模型上为每个目标联合训练一个LoRA适配器，用偏好向量同时控制生成响应的适配器混合比例与组相对优势更新中的奖励加权，单次训练即可在推理时免再训练切换偏好。在四个模型的有用性/无害性、数学解题、评论改写等任务上，超体积均超过所有条件化与策略合并基线，且更省训练样本与参数。

- **Where to Connect? Boosting MLLMs via Dynamic Gated Pathways across ALL ViT and LLM Layers** `[VLM]` `[微调]` — [2611.06844](https://arxiv.org/abs/2611.06844) | [GitHub](https://github.com/YingyingYan1/DGP)
  > 主流MLLM将固定单层视觉特征注入LLM，把所有层视为同质消费者，忽略各层需要不同视觉粒度。本文提出DGP（动态门控通路）：在ViT与LLM每一层间建立全连接路由，每层LLM依据隐状态产生对所有ViT层的路由分布，门控加权融合后残差注入。基于LLaVA-1.5训练，在多个多模态基准上一致超过基线（SQA-I +4.2、MM-Vet +3.3），优于现有多层融合方法；路由分析显示各层按需选择粒度。

- **Sketchpad: certified exact arithmetic with a small vision-language model** `[VLM]` `[微调]` — [2611.04434](https://arxiv.org/abs/2611.04434) | [GitHub](https://github.com/NeoVand/sketchpad)
  > 语言模型做长算术只能采样估计准确率、无法保证未见输入；调用工具精确但把计算移出网络。本文提出Sketchpad：给Qwen3.5-0.8B加低秩适配器，在渲染的工作表上执行算术，每次前向只读三个单元格，输出数字、进位和下一步操作。若每步只读有界视图，「所有长度上精确」等价于在有限视图集合上精确，作者在Lean中证明了该定理。2446个视图全部验证通过；预注册220题全对，无工作表基座仅答对23道。

## 2026年11月10日

- **TRIO: Task Refinement with Individual Optimization for Retrieval-Augmented Generation** `[微调]` — [2611.02810](https://arxiv.org/abs/2611.02810) | [GitHub](https://github.com/yingtaoren/TRIO)
  > 针对RAG中检索不充分与潜在幻觉问题，提出任务精炼与独立优化框架TRIO。设计三个协同智能体：查询扩展智能体以答案质量提升作为奖励迭代优化扩展策略；一致性投票机制标注扩展查询的充分性以过滤低质检索；并引入文档排序模块提升知识利用效率。三智能体各自优化目标并对齐，形成迭代精炼范式。在多个RAG问答基准上取得优于现有方法的成绩。

- **Training Vision Transformers to Focus: Emergence of Spatial Attention Head Specialization** — [2611.11890](https://arxiv.org/abs/2611.11890) | [GitHub](https://github.com/yuji-nozawa/ReFoCo)
  > 针对DINO等ViT自监督模型缺乏聚焦机制、感知表示模糊雷同的问题，提出两种视觉聚焦损失函数，建立模型注意力与图像特定区域的对应关系。利用多头注意力机制选择性引导模型关注不同空间位置，无需任何标注即可涌现空间注意力头特化，形成多样且空间聚焦的感知能力。定性与定量实验表明该方法显著增强了特征的空间可分性与聚焦性，开源完整DINOv2改造训练代码。

- **FewStepRL: Fine-tuning Few-step Diffusion Models with Reinforcement Learning** `[RL]` `[扩散模型]` — [2611.08240](https://arxiv.org/abs/2611.08240) | [GitHub](https://github.com/EDAPINENUT/fewsteprl-sd35)
  > 针对RL目标难以直接用于少步扩散模型的问题，提出三阶段适配框架：将各目标变换到x空间统一表达，把梯度分解为自回归锚定与奖励增强两项，再将锚点适配到平均速度模型，在统一代码库中实现FlowGRPO、AWM、DiffusionNFT、OPSD和ReFL的少步版本。SD3.5与Wan2.1实验表明：奖励可微时reward-gradient方法最有效，否则DiffusionNFT族迭代更少即可达高奖励。

- **FlyHash for LLM Agent Memory: An Empirical Validation and a New Application** `[MeM]` — [2611.05791](https://arxiv.org/abs/2611.05791) | [GitHub](https://github.com/mohanji/flyhash-agent-memory)
  > 首次将果蝇嗅觉环路启发的FlyHash稀疏哈希应用于LLM智能体记忆检索。在公平的对等活跃比特协议下验证：在GloVe、MiniLM、Digits、MNIST及自建基准五个数据集上，FlyHash在k=16至256各预算下均稳定优于SimHash，10个种子差距均超两倍联合标准差，k=16时领先4~5倍。开源含6000条记忆的标注基准，并指出局限：5000条记录时HNSW质量与延迟更佳。

- **Horizon-Scalable Q-Learning** `[RL]` — [2611.10987](https://arxiv.org/abs/2611.10987) | [GitHub](https://github.com/ryanxhr/hql)
  > 针对离线长时序中一步TD误差累积与多步TD行为偏差的两难，提出Horizon-Scalable Q-Learning：仅当critic对数据动作的估值不低于行为策略best-of-N采样动作时，才沿其扩展多步TD目标，否则回退一步，自动权衡偏差与方差。方法密度无关、仅含N一个超参，兼容flow与diffusion策略，在OGBench与OCBench上验证，并扩展出分块版Chunked-HQL。

- **Knowledge Graph-based Retrieval-Augmented Generation for Schema Matching** `[无需训练]` `[API]` — [2501.08686](https://arxiv.org/abs/2501.08686) | [GitHub](https://github.com/machuangtao/kg-rag4sm)
  > 针对传统相似度模式匹配难解复杂领域语义歧义、纯LLM易幻觉的问题，提出KG-RAG4SM：设计LLM、向量、图遍历及混合多种子图检索机制与重排方案，从Wikidata、UMLS等大型知识图谱提取最相关子图增强提示，无需重训练。在cms、mimic等多个数据集上较JENA等LLM SOTA精度提升39.79%、F1提升30.56%，支持GPT与Mistral等开源模型，代码数据完整开源。

- **Energy-Tweedie: Score meets Score, Energy meets Energy** `[扩散模型]` — [2512.23818](https://arxiv.org/abs/2512.23818) | [GitHub](https://github.com/andleb/et)
  > 将Tweedie公式从高斯噪声推广到Gibbs（能量基）噪声分布族，导出Energy-Tweedie恒等式：由噪声势定义的核评分规则的路径导数可恢复噪声边际的Stein score，建立「Gibbs噪声-完整后验-评分规则」的分布级对应。应用包括后验样本估计score、从损坏数据估计噪声参数、为分布式扩散方法提供score视角。在Eight-Gaussians与MNIST上验证，开源代码与检查点。

## 2026年11月11日

- **Tree-Ising: Repairing Language Models with Bit-Level Ising Edits** `[无需训练]` — [2611.14210](https://arxiv.org/abs/2611.14210) | [GitHub](https://github.com/TheQuantumGOAT/Tree-Ising)
  > 将LLM权重修复建模为BF16权重上的稀疏离散优化问题。方法利用前向统计定义目标（削弱循环方向、强化结论方向、保持有效token输出不变），在状态树表示下将可行编辑限制为保持共享组指数和尾数的符号翻转与指数移位，并精确分解为每输出行独立的QUBO（Ising）问题，用模拟退火或模拟分岔在GPU上求解。在Qwen3.5-0.8B两层修复上，MATH-500达54.6%，超过agent编辑的51.7%（基座仅7.9%），且修改权重更少。

- **Don't Just Trust Your Memory: Evidence-Linked Memory Reduces Memory-Induced Degradation in LLM Agents** `[MeM]` `[API]` — [2611.14320](https://arxiv.org/abs/2611.14320) | [GitHub](https://github.com/yukyeongleee/wikitrace)
  > 提出证据链式记忆系统WikiTrace，解决LLM agent因遵循错误经验而导致记忆退化的问题。核心思想是将每条经验（insight）链接到其来源轨迹的成功/失败摘要及原始轨迹，agent执行新任务时先获取全部经验，当某条经验缺少细节、与其他经验冲突或来自失败任务时，通过终端工具沿链接回溯原始轨迹进行核查。在ALFWorld、ScienceWorld、AppWorld等8个测试套件上均取得最佳成绩，平均比最优既往记忆方法高8.5分，回归率最低（4.5%）。

- **DepthGraft: Structural Regularization through Hierarchical Cross-Layer KV Reconstruction** `[长文本]` — [2611.03142](https://arxiv.org/abs/2611.03142) | [GitHub](https://github.com/jianke0604/DepthGraft)
  > NeurIPS 2026论文，重新审视跨层KV共享：除压缩缓存外，每条KV复用边为深层到源KV投影创建直接梯度路径，使KV共享成为隐式的结构正则化器。提出DepthGraft层次化KV共享架构，深层KV由步长对齐的浅-中源层对重建，以可学习通道系数组合，将非局部梯度流分散到各源层，同时保持prefill提前完成。在0.5B到16B的稠密与MoE模型（GQA/MLA）上平均提升最高达+3.61分，KV缓存减少约三分之一，128K上下文下TTFT降低26.8%~28.8%。

- **The Surprising Effectiveness of Deleting Weights in LLM Post-Training** `[RL]` `[微调]` — [2611.10866](https://arxiv.org/abs/2611.10866) | [GitHub](https://github.com/agentic-learning-ai-lab/deleting-weights)
  > 提出Deletion Tuning：仅对transformer块gate投影学习一个二值掩码并置零少于0.05%的权重，无需其他修改即可在RLVR、SFT和on-policy蒸馏三种后训练范式上媲美全量微调。掩码比对应FFT检查点小数百至数千倍，且灾难性遗忘显著更轻——RL训练下先前任务精度保持在基座水平，而FFT、LoRA和随机稀疏微调最高损失5.4分。通过稳定秩、谱漂移和主权重重叠等几何分析解释掩码有效的原因。开源基于verl的GRPO/SFT/SDFT完整训练与评测代码。

- **Blind Variation, Selective Retention: Improving Creative Idea Generation in AI Scientists** `[API]` — [2611.12184](https://arxiv.org/abs/2611.12184) | [GitHub](https://github.com/zou-group/BVSR)
  > 受认知科学BVSR框架启发，将信息在科学发现中的两种角色分离：盲变（BV）阶段在故意限制任务信息的条件下生成提案以拓宽探索，选择保留（SR）阶段从同任务上已验证的提案及其结局中学习，筛选出值得昂贵实证评估的候选。在5个提案模型和12个科学任务上，限制任务信息使提案原创性和非显而易见性显著提升；基于成对损失训练的SR选择器丢弃一半候选的同时保留79%~82%的top-5%提案。接入SimpleTES工作流后，以1.6~3.8倍更少的验证提案达到或超过其最终成绩。

- **Are Causal Neuron Circuits Unique and Transferable?** — [2611.13885](https://arxiv.org/abs/2611.13885) | [GitHub](https://github.com/omtekyav/causal-neuron-circuits)
  > 以Goodfire在Qwen3-32B上的Lion King神经元干预案例为起点，研究因果神经元群干预的必要性、唯一性与可迁移性。对每个选出的12神经元群测量全部4096个子集：双跳关系链任务上，patch第一跳问题的激活可把答案从Scar翻转到Simba（三个开源模型均6/7条链），随机神经元为0/7；模型不自信时常存在不相交的替代神经元群；同一群在同一链的其他表述上高度一致（Spearman 0.98），但跨链几乎无迁移。并给出警示：部分被选神经元激活近乎跨问题恒定，未必携带问题特定内容。

- **Sable: A Small-Field Sumcheck Argument for Bit-Exact Inference of Large Language Models** — [2611.14083](https://arxiv.org/abs/2611.14083) | [GitHub](https://github.com/moonmath-ai/Sable)
  > 提出论证系统Sable及单GPU证明器，可证明承诺权重的整数量化transformer逐bit地由prompt产生给定token序列。方法将取整、归一化、softmax和采样固定为无浮点整数函数F_O，约束在31位KoalaBear素数域上可证不环绕，并将各类查找批量进每域一次sumcheck。RTX PRO 6000 Blackwell单卡上，Qwen2.5-32B的4096 token证明仅需92.5秒，开销为服务时延41~50倍，比zkLLM快40~64倍，CPU单核可验证。

## 2026年11月12日

- **Where Does Alignment Emerge and What Does It Mean? A Closer Look at the Platonic Representation Hypothesis** `[VLM]` — [2611.12869](https://arxiv.org/abs/2611.12869) | [GitHub](https://github.com/ExplainableML/prh-closer-look)
  > 对Plato表征假说（PRH）的系统性再检验：PRH认为不同神经网络正收敛到相似表征空间，语言模型能力越强越与视觉模型对齐，但近期研究对此存疑，且相似度指标易受模型深度与宽度混淆。本文定位单模态模型间对齐出现的层与维度，发现只要caption干净且信息丰富，能力-对齐趋势在新模型上依然成立；并引入基线重估跨模态对齐，显示单模态模型的跨模态对齐可超过显式对齐的VLM，但仍远不及同模态模型间对齐。

- **WMIP: A Working-Memory-Inspired Programmable Probe of Cumulative State Tracking in Large Language Models** `[无需训练]` — [2603.27343](https://arxiv.org/abs/2603.27343) | [GitHub](https://github.com/dengzhe-hou/WMIP)
  > 提出受人类工作记忆启发的可编程探针WMIP，测试LLM在单prompt内不写中间状态、持续追踪累积状态更新的能力。探针由程序生成标准答案，涵盖3到100次更新及末态、中间态、多目标查询，并在同题上比较输出协议。18个LLM实验显示：单步算术准确率84.9%，三至七次更新后记住一个数的核心题仅31.7%；50次更新后无模型超10%。「写出步骤、答案置于末行」指令使核心准确率升至88.0%，代码开源。

## 2026年11月13日

- **G-STAR: Group-Scaled Token Capacity for Deeply Compressed Autoregressive Generation** — [2611.13004](https://arxiv.org/abs/2611.13004) | [GitHub](https://github.com/DAGroup-PKU/G-STAR)
  > 针对离散自回归图像生成中序列长度与表示质量的矛盾，基于乘积量化提出空间-组协同缩放原则：固定信息预算下组大小应随压缩率平方增长。据此构建GSTAR框架，实现32倍乃至64倍压缩仍保持重建、理解与生成性能，并设计半自回归解码器兼顾组内依赖建模与推理延迟。1024分辨率下单卡H200仅2.5秒生成一张图像，较前代提速20倍，在GenEval等五个基准上媲美领先模型。

- **Actor, Judge, or Teacher? Understanding Decision Models in Long-Horizon Agents** `[RL]` — [2611.17167](https://arxiv.org/abs/2611.17167) | [GitHub](https://github.com/ZJU-REAL/decision-agents)
  > 研究决策模型在长程智能体中的三种角色：行动者、评判者与教师。核心发现：行动差的模型仍可能是好教师——事后评判能看到行动者须预判的后果。在ALFWorld上对比三个决策模型与三个通用LLM：所有模型作为行动者都会被次目标带偏，而整轨迹评判能正确归因。以JEV为教师经GRPO训练，将Qwen2.5-1.5B在ALFWorld成功率从72.8%提至82.9%，WebShop从56.8%提至71.4%。

- **Open Vision Banana: A Fully Open Recipe for Generative Visual Perception** `[VLM]` `[微调]` — [2611.15844](https://arxiv.org/abs/2611.15844) | [GitHub](https://github.com/OpenVisionBanana/OpenVisionBanana)
  > 开源复现生成式视觉感知范式，将预训练图像生成器转化为统一多任务感知系统。分析颜色编码、提示设计、参数适配与任务平衡等关键设计的交互，从4B/9B开源基座和数百万公开训练对出发，零样本Cityscapes达73.9 mIoU，超过Vision Banana的69.9，深度估计媲美SOTA。提出legend集成测试时扩展，多颜色图例分割后投票融合，mIoU最高提升8.7点。数据、代码与检查点均开放。

- **TTB: Test-time Baking for Efficient Rendering of Decoder-only View Synthesis Models** — [2611.17331](https://arxiv.org/abs/2611.17331) | [GitHub](https://github.com/NVlabs/DVSM)
  > 针对decoder-only大视角合成模型中测试时训练（TTT）层省计算但牺牲质量的问题，提出测试时烘焙（TTB）策略。一是改造TTT的快速权重MLP，从交叉视角注意力的输入输出对中显式学习其映射而非完全替代注意力，保持渲染效率同时显著提升质量；二是将上下文token解耦为相机渲染token与图像真值token，消除预填充与新视角渲染的模态错位。在多个基准上最高23倍渲染加速，质量与SOTA持平。

- **WorldDraft: If Code Builds the World, Can Video Models Just Render It?** `[无需训练]` — [2611.16217](https://arxiv.org/abs/2611.16217) | [GitHub](https://github.com/KevinHuge/WorldDraft)
  > 探讨代码构建4D世界、视频模型只负责渲染的智能体分工范式。提出生成式渲染器两大标准：世界保持与视觉实现，构建WorldDraft基准，含48个4D世界族的432组配对测试，3×3因子设计交叉草稿粒度与外观对齐。对12个模型的评测揭示：两目标存在张力、精细草稿反损外观保真、冲突线索引发最高64%源泄漏。并提出即插即用的视觉提示策略WorldDraft-Primer，在冻结渲染器上一致改善两项目标。

- **HiVe-Mem: Interleaving Horizontal Memory Expansion and Vertical Evidence Composition for Multimodal Agents** `[MeM]` `[VLM]` — [2611.12872](https://arxiv.org/abs/2611.12872) | [GitHub](https://github.com/ViktorAxelsen/HiVe-Mem)
  > 提出多模态智能体记忆框架HiVe-Mem，交织水平记忆扩展与垂直证据组合两个维度。水平方向：以文本与视觉锚点将记忆组织为关系图，对语义检索到的种子记忆扩展相关邻居，找回互补信息；垂直方向：每段记忆保留摘要、caption、定位视觉视图、原始图像等多种证据形式，由轻量可训练选择器按查询自适应组合。在三个多模态记忆基准上稳定提升各类基座模型表现，token消耗较最高效竞品基线降低约90%。

- **Agent-R^2: Scaling Agents for Realistic Productivity Work via Real-Source Data Synthesis** `[RL]` `[微调]` — [2611.08219](https://arxiv.org/abs/2611.08219) | [GitHub](https://github.com/ZJU-REAL/Agent-R2)
  > 针对生产力智能体缺乏规模化后训练数据的问题，提出真实来源数据合成框架Agent-R^2：全链路 grounded 于真实职业种子、语料工作流证据与网络真实文件，从1万候选蒸馏4千实例，配对真实附件与交付物评分细则。经SFT与细则RL训练出Agent-R^2-4B，仅4千实例即在GDPval 51.0%超过Qwen3-235B的48.0%、OfficeQA 14.8%超过13.8%，并缓解捷径行为。

- **From Large Language Models to Efficient System One Decision Models via Adaptive Computation** — [2611.16321](https://arxiv.org/abs/2611.16321) | [GitHub](https://github.com/minhkks/NestOne)
  > 研究LLM迁移为System One决策模型所需的计算深度：发现决策信息集中于中间层，最后六层可无损失移除，而独立训练的小模型只是在模仿全模型。据此提出NestOne：联合训练完整模型与共享末层和决策头的前缀子模型，经自蒸馏实现跨深度共享计算；轻量门控读取各出口隐状态决定是否继续加深，单一模型即可在多深度自适应运行。在七个决策基准上各深度均匹配或超过独立训练模型，精度-效率权衡更优。

- **A frontier machine intelligence for human neuroimaging** `[VLM]` `[微调]` — [2611.15094](https://arxiv.org/abs/2611.15094) | [GitHub](https://github.com/MLNeurosurg/neuro-vl)
  > 提出视觉语言模型Neuro-VL，在近100万例常规临床神经影像上训练，可解读完整影像检查并就结果进行自然语言对话。在内部与国际数据集上，其诊断、定位与描述异常及生成放射报告的能力均优于前沿通用模型与专科医学模型；还能对比历次检查评估疾病进展，且比OpenAI与Google的领先模型更可靠地抵抗误导性临床假设。展示了利用医疗系统集体临床经验构建兼具专科能力与广泛临床交互能力的医学AI的路径。

## 2026年11月16日

- **MMFlash: Faster Speculative Decoding for Vision-Language Models** `[VLM]` — [2611.18482](https://arxiv.org/abs/2611.18482) | [GitHub](https://github.com/fscdc/MMFlash)
  > 针对扩散式草稿模型在多模态场景接受率低的问题，提出MMFlash投机解码加速框架。作者定义基于KL散度的token级视觉依赖度指标，发现高视觉依赖token接受率仅22%（低依赖组46%）。MMFlash自适应加权草稿模型预测差的视觉依赖token，长视频输入时用稀疏注意力减少冗余计算。多个多模态基准上实现最高3.58倍无损加速，超过EAGLE-3和DFlash分别达195.4%和17.1%。

- **Rethinking in Spikes: Mitigating Hallucinations in MDLMs with Step-Aware Decoding** `[扩散模型]` `[无需训练]` — [2611.12901](https://arxiv.org/abs/2611.12901) | [GitHub](https://github.com/mdlm-steprefine/mdlm-steprefine)
  > 发现多模态扩散语言模型（MDLM）迭代去噪过程中，掩码不确定性整体下降，但少数步骤出现与幻觉密切相关的局部熵峰值。据此提出即插即用的StepRefine解码策略：通过衡量每步与邻近时间窗口的熵偏差识别异常步骤，在熵峰值步骤改用概率加权嵌入保留多种推理假设并进行多轮连续细化，细化控制器监控分布稳定性以减少不必要的循环。在多个MDLM和多模态基准上显著缓解幻觉，无需重新训练。

- **MIRIX-2.0: Multi-Agent Memory System** `[MeM]` `[API]` — [2611.12068](https://arxiv.org/abs/2611.12068) | [GitHub](https://github.com/Mirix-AI/MIRIX)
  > 提出多智能体记忆系统MIRIX-2.0：六个类型化记忆智能体以溯源超图索引情景与语义记录，检索在显式预算下运行、证据量不随历史增长；AutoDream在写路径外合并重复锚点，并将任务会话蒸馏为技能。五个QA基准中四个取得最高准确率：LoCoMo达91.4%，LongMemEval-S达72.6%（领先14.3分）；程序记忆在ALFWorld、WebShop成功率最高。无需微调，兼容开源闭源模型。

- **Loopback Transformer: Towards a Unified View of Residual Looped Transformers** — [2611.07226](https://arxiv.org/abs/2611.07226) | [GitHub](https://github.com/yancyou/Loopback)
  > 从深度-记忆视角统一分析残差循环Transformer：对完整块输出加权会连带重加权输入已携带的历史，单独读取各次更新则可将输入强度、总更新权重与更新间分配解耦。Loopback用几何衰减设定总更新权重并提供近因先验，由注意力学习权重分配。ClimbMix上191M至3B规模仅用标准Transformer 40-75%的参数（不含嵌入与输出头）即获更低验证损失，下游十三项任务均值也更高。

- **Mobile AI Factory: Building Specialized Language Models for Your Mobile Device** `[微调]` `[API]` — [2611.13509](https://arxiv.org/abs/2611.13509) | [GitHub](https://github.com/evanly-gh/SLM_Factory)
  > 提出Mobile AI Factory智能体系统，为指定任务和手机自动构建微调并量化的小型语言模型。编排器LLM自主选择调超参、挖真实数据或生成合成样本，固定规则回滚损害准确率的改动；从小到大搜索不同基座与量化位宽，并利用目标手机多推理引擎的真实测量。十个任务四款安卓机上，端侧模型在五个任务超过两个五次提示前沿模型（最高0.34分），搜索逼近穷举训练27个变体（差0.03）而GPU时间少19倍。

- **Continual-ARC: Measuring Skill Acquisition over a Working Lifetime** — [2611.14505](https://arxiv.org/abs/2611.14505) | [GitHub](https://github.com/unifyai/continual-arc)
  > 提出覆盖工作生涯的技能习得评测流Continual-ARC，基于三个ARC-AGI版本构建终身任务流：相同任务休眠后以新实例回归；学习者可付费购买演示、提交答案或在harness内操作，允许付费重试，按消耗反馈预算比例计分，记忆型与权重型学习者在同一标尺上比较。流结束后冻结测试：已见任务新实例测记忆，未见任务测泛化。多数harness方法学得不如简单缓存演示的基线，权重型学习在未见任务有实质收益。

- **AI Reviews Are Biased Towards the Appendix** `[API]` — [2611.17811](https://arxiv.org/abs/2611.17811) | [GitHub](https://github.com/cincynlp/review_appendix)
  > 研究LLM自动评审实际批评论文的哪些部分。分析ACL、EMNLP、COLM、ICLR四会2000篇论文发现，最新GPT和Claude模型50%以上的评审弱点取自附录，API直调、编程智能体、网页访问三种方式均如此；人类评审仅8.4%弱点来自附录，且围绕呈现与核心思想，LLM则取自附录深处细粒度技术细节。该系统性偏差对日益普及的AI辅助评审有重要警示意义。

- **Interpreting Coding Agents Through Their Behavioral Trajectories** — [2611.17440](https://arxiv.org/abs/2611.17440) | [GitHub](https://github.com/SWE-rebench/trajectory-analyzer)
  > 突破编程智能体基准只看二元成功率的局限，分析125种智能体配置、117个模型的143,209条执行轨迹。开发规则解析器将原始轨迹映射为仓库搜索、文件编辑、测试执行等高层动作，并在500事件上与六模型共识参考对照审计。发现解决率相近的智能体在探索、修改、验证行为上差异显著；仅用聚合行为画像即可在不用任务结果、token数、工具名时，跨仓库集与语言检索出对应智能体技术栈。开源确定性解析器与分析流水线。

- **Parsed, Plausible, Wrong: Output Format Controls Silent Errors in Small-Model Semantic Parsing** `[微调]` — [2611.17169](https://arxiv.org/abs/2611.17169) | [GitHub](https://github.com/UmarGit/coffee-llm)
  > 研究输出格式如何控制小型语义解析模型「格式正确但结果错误」的静默失败。在PIZZA基准上用LoRA微调Qwen3.5-0.8B与LFM2.5-350M，比较同一目标树的六种无损编码。300组实验显示：单纯缩短编码从不带来收益，用自然语言单词书写目标才有效——词编码两模型上准确率最高且token少4.1倍，静默错误率降2.3倍，增益主要来自否定词处理改善。

## 2026年11月17日

- **SPILLWAY: Separating Target Admission from Sanitization to Defend Tool-Using Agents against Prompt Injection** `[无需训练]` — [2611.07222](https://arxiv.org/abs/2611.07222) | [GitHub](https://github.com/saintmachines/spillway)
  > 针对工具型智能体的提示注入攻击提出确定性运行时防御SPILLWAY：动作目标合法性可从工具类型化返回值读取，注入指令只会以自由文本出现。系统将目标准入与净化分离：准入层做集合查找，仅放行目标来自只读工具类型化字段或固定委托规则的调用；净化层以固定规则移除指令性文本。三个骨干模型、七套任务套件上标准注入攻击成功率均为零，效用高于MELON、Progent、DRIFT，额外模型调用接近零。

- **Calpha: Toward Native Biomolecular Intelligence in a General-Purpose Language Model** `[微调]` — [2611.20986](https://arxiv.org/abs/2611.20986) | [GitHub](https://github.com/yliust/Calpha)
  > 探索通用语言模型原生具备生物分子智能：Calpha让Qwen3.5-9B读取蛋白序列后输出结构token，经小型前端驱动冻结的SimpleFold-3B流匹配头生成全原子坐标，无需工具调用。两阶段训练：先联合微调语言模型，再冻结后仅训练前端。FoldBench-334与CAMEO风格PDB集上TM-score达0.807/0.900。局限：300残基以上语言模型反降精度，通用能力也有所下降。

- **Latent Feedback Is a Compute and Data Amplifier** — [2611.20404](https://arxiv.org/abs/2611.20404) | [GitHub](https://github.com/ifm-ai/LoRM)
  > 系统对比潜反馈（将每个token顶层隐状态馈入下一token输入）与多花epoch的vanilla Transformer在同等算力下的效率，覆盖60M到271M参数模型网格。拟合统一缩放定律表明潜反馈等价于参数更多的Transformer，最多节省48%算力或47%唯一数据，且节省随数据重复度增大。定律对留出的778M规模预测误差小于0.3%，说明数据受限时潜反馈是更优的FLOP用法。

- **Termination Lag: Coding Agents Solve Early but Stop Late** `[API]` — [2611.14960](https://arxiv.org/abs/2611.14960) | [GitHub](https://github.com/musacim/termination-lag)
  > 首次刻画编码智能体的终止延迟现象：记录并测试执行中每个补丁，跨5个模型、2个框架、3个SWE-bench数据集测量首次正确补丁到运行结束的步数。38-82%的成功运行在首次源码编辑时就已得正解，但智能体仍继续工作：Qwen3-Coder成功后35-37%的步骤、Laguna-XS.2达54-60%属于解出后的额外验证与探索；1-8%的情况还会把正确补丁改错，为早停策略提供改进空间。

- **Continuation-Guided LLM Evolution of Program Policies and Goal Compilers in Craftax** `[API]` — [2611.19537](https://arxiv.org/abs/2611.19537) | [GitHub](https://github.com/vicgalle/craftax-program-policies)
  > 提出编码智能体驱动的程序策略进化框架，合成的代码策略推理时零模型调用。先用反馈级联（从回合回报到分层目标与信念更新，可稠密打分）精炼策略：仅episode级反馈在Craftax停滞于1%到达最终层，级联反馈达50%（28%击败最终Boss）。再将控制器分解为环境解释器与规则程序，训练目标编译器将新任务映射为新程序，仅用短任务训练即可零样本迁移到更长任务。

- **Centered Ablation: Why Last-Layer Directional Ablation Under-Fires or Collapses, and a Closed-Form Fix** `[无需训练]` — [2611.20148](https://arxiv.org/abs/2611.20148) | [GitHub](https://github.com/knoveleng/centered-ablation)
  > 解释并修复方向消融关闭模型行为时不稳定的问题：末层消融等价于logit偏置，门控从原点测量，而末层状态共享巨大共模，导致共模重叠方向在正常文本误触发、目标行为触发不足。Centered Ablation以闭式解将共模投影出去。跨8个模型：标准配方失效处提升攻击成功率29和46个百分点，Gemma-2-9B崩溃率从50%降至1%，并揭示两个安全评判器对崩溃文本打分相反，可制造46个百分点虚假效果。

- **ViRA: Toward Ultra-High-Resolution Visual Agents via Cross-Input Relative Policy Optimization** `[RL]` `[VLM]` — [2611.21605](https://arxiv.org/abs/2611.21605) | [GitHub](https://github.com/huawei-lin/ViRA)
  > 针对超高分辨率视觉智能体依赖常识而非读取证据的问题，提出CrossRPO：构造对比集——同一图像仅编辑一小块证据区域使答案不同，只有真读证据才能解出整组，以整组解出为奖励且不强化常识作答。构建21-120兆像素训练集与评测集ViRA-Bench。训练的ViRA-9B/27B集合准确率63.3%超GRPO的59.3%，27B多数基准超过Claude Haiku 5.5与GPT-6-Luna。

- **Reflection Anchors for Propagation-Aware Visual Retention in Long-Chain Multimodal Reasoning** `[RL]` `[VLM]` — [2605.09614](https://arxiv.org/abs/2605.09614) | [GitHub](https://github.com/coder-gx/RAPO)
  > 从信息论角度研究长链多模态推理中的视觉遗忘，推导出单步干预下游视觉增益的下界，指出两个决定因素：局部分支空间（token熵）与下游视觉传播潜力（相对视觉边缘化参考的后缀散度）。据此提出RAPO：基于GRPO选择高熵反思锚点，优化链掩码有限窗口KL代理增强下游视觉依赖。多个推理与一般域基准、多个LVLM骨干上显著超越强基线，代码基于verl实现。

## 2026年11月18日

- **Weight-Space Programming Doesn't Need Transformers** `[API]` — [2611.22055](https://arxiv.org/abs/2611.22055) | [GitHub](https://github.com/effl-lab/Weight-Space-Programming)
  > 探讨权重空间编程（WSP）中是否仍需Transformer架构。给定极少标注样本与沙箱，让前沿LLM直接编写模型权重或自行设计架构：三个LLM均自主设计出将纯文本事实编译为稀疏查表的模型，测试准确率达54.4%；LLM自设计的模型比同一LLM编写的最优Transformer准确率更高，且参数量少约1800倍。每个错误答案可定位到具体表行并定向改写。基于查表结构提出的关联记忆模型在GPU上比同规模Transformer快至多17倍。

- **Multi-Branch Transformer** `[长文本]` — [2611.19800](https://arxiv.org/abs/2611.19800) | [GitHub](https://github.com/GaotangLi/Multi-Branch-Transformer)
  > 提出多分支Transformer（MBT），探索Transformer扩展的并行分支路径：输入经共享初始层后，由多组独立参数化的Transformer块并行执行，再融合输出给共享末尾层。在0.8B~2.1B MoE规模、匹配参数与训练算力的预训练实验中，2分支Wide-Shallow变体一致优于顺序Transformer，Balanced变体随分支数增加仍保持质量。拟合的扩展曲线显示标准Transformer需至多1.26倍训练主体算力才能匹配其验证损失。为提升长上下文推理效率，提出Joint-KV构建跨分支共享KV缓存，至多降低34%全模型KV缓存存储，解码吞吐提升至多51.4%。

- **MedJev: A System One Vision-Language Decision Model for Fast and Effective Medical Image Understanding** `[VLM]` — [2611.20992](https://arxiv.org/abs/2611.20992) | [GitHub](https://github.com/zfkarl/MedJev)
  > 提出系统一视觉语言决策模型MedJev，将医学图像、问题与候选答案经单次多模态前向传播直接映射为决策，彻底消除自回归生成带来的延迟与解析错误。模型移除上层语言层与生成输出通路、保留完整视觉通路与全部视觉token；在精简骨干上，决策头用预训练查询-键匹配为每个候选打分，再以轻量MLP残差校正分数。基于Qwen3.5-4B的MedJev-4B在四个医学图像分类与VQA基准上准确与速度双赢：绝对准确率提升7.93%，端到端加速6.04倍，在4B~9B通用与医学VLM中达到最优性能与推理速度。

- **MillBill: A Machining Agent with Geometric Feedback** — [2611.22565](https://arxiv.org/abs/2611.22565) | [GitHub](https://github.com/kulibinai/MillBill)
  > 提出CNC加工智能体MillBill，将加工决策与几何执行验证解耦：给定B-rep零件、毛坯与材料，本地部署的中等规模开源模型（Qwen3.8-27B）提出索引三轴加工的操作与切削参数；几何harness生成刀路、模拟材料去除并返回反馈以迭代优化方案，装夹规划考虑刀具物理可达性而非仅几何可见性。以仿真加工后目标表面处于公差内的面积比例为准评估程序质量，MillBill优于由前沿模型自行构建几何与刀路工作流的方案，且不依赖外部大模型API。

- **Do LLM Agents Still Need to Be Told How to Self-Improve?** `[API]` — [2611.23219](https://arxiv.org/abs/2611.23219) | [GitHub](https://github.com/ssundaram21/self-org)
  > 研究LLM智能体是否仍需要人类告诉它如何自我改进。提出完全自主的范式：只给冻结LLM智能体（Claude等API模型）一个算力预算、收集经验的工具、编辑文本文档的能力和一个通用自我改进目标，不施加外部循环、真实任务与既定配方，让其在游戏测试床上自行构造面向上下文优化的自学习算法。实验发现足够强的模型确实能自我改进，涌现出与人类自我调节学习经典框架及自生成课程文献一致的策略；学到的文本工件还能迁移到外部基准，在不同游戏时长、机制与3D导航任务上均带来提升。

- **TPHC: Improving Hyper-Connections with Tensor-Parallel Grouped Updates** — [2611.23026](https://arxiv.org/abs/2611.23026) | [GitHub](https://github.com/wuyou2002/TPHC)
  > 针对流形约束超连接（mHC）流数超过四条后收益饱和的问题提出TPHC：将张量并行（TP）分片与HC流结合，为每个TP分片路由不同的残差流混合，并在写回时保持各分片输出相互独立，使各残差流获得差异化更新，且不给注意力与FFN子层增加任何参数或FLOPs。8B模型四条流下训练时间仅比mHC多9%，流数从四增至十六仅多花19%。1.1B模型训练100B token后，TPHC较同流数mHC验证损失降低0.7~1.0%，六个常识推理基准平均零样本准确率提升0.3~0.7个百分点。

- **Glyph: An Interpretability Engine for AI-Driven Scientific Discovery in Clinical Data** — [2611.08922](https://arxiv.org/abs/2611.08922) | [GitHub](https://github.com/StanfordMIMI/Glyph)
  > 提出Glyph自动化多阶段框架，利用基础模型与稀疏自编码器从多模态、非结构化临床数据中提取潜在特征，解读为编码化的临床概念，并评估其在临床科学发现中的价值，突破预定义特征集对可发现关联范围的限制。应用于41,628名跨机构患者的腹部CT、放射影像报告与实验室测量数据，识别出397个预测性概念与4,463个Bonferroni显著关联，且多数关联可在不同机构的留出队列中自动复现，展示了基础模型潜空间用于疾病机制研究与早期疾病标志物发现的可行性。

## 2026年11月19日

- **Jeveration: System One Models Now Generate** `[VLM]` — [2611.24738](https://arxiv.org/abs/2611.24738) | [GitHub](https://github.com/Carol-lyh/Jeveration)
  > 提出Jeveration，将System One决策模型的单次前向预测范式扩展到图像生成：冻结视觉语言模型（Qwen3.5-4B骨干）作为联合决策整体，通过TA-TiTok tokenizer在单次前向传播（H200上78ms）直接输出512×512完整图像。同一checkpoint支持文生图、图生图（边缘图/深度图转图像、上色、风格迁移）及稠密预测（分割、深度、表面法线）。开源推理代码与模型权重。

- **Game2Player: Scaling Gameplay Experience for Visual Agents through Environment-Player Co-Development** `[微调]` `[API]` — [2611.24154](https://arxiv.org/abs/2611.24154) | [GitHub](https://github.com/game2player/Game2Player)
  > 提出Game2Player框架，通过环境-玩家协同开发规模化生成可验证游戏环境与训练数据：Scout筛选游戏，Builder将网页游戏适配为离线可玩并定义可验证任务，Coding Player与VLM Player互相试玩、报告问题并驱动修复闭环，产出轨迹用于微调视觉agent。在PlayerBench与GameWorld上微调后的Qwen3.5-4B/9B显著超越基座，9B开思考模式成功率从13.5%提升至29.4%。

- **StatePortal: Agentic Checkpoint Synthesis for Testing Deep States in Interactive Software** `[API]` — [2611.23257](https://arxiv.org/abs/2611.23257) | [GitHub](https://github.com/pzy2000/State_Portal)
  > 提出StatePortal，面向GUI交互软件深度状态测试的agent：读取自然语言测试用例与目标源码，合成可版本化、可重放的checkpoint与迁移规约，由混合oracle（程序化状态校验+VLM视觉校验）双重判定，并为每个应用自动生成hook。配套DeepStateBench含61个任务、10个应用。端到端完成率27.5%（基线10.4%与0%），checkpoint重放一致率98.90%，检出96.25%受控视觉缺陷。

- **Piccolo: Co-Evolving Decision Models and Data through Recursive Self-Improvement** — [2611.24651](https://arxiv.org/abs/2611.24651) | [GitHub](https://github.com/agentscope-ai/Piccolo)
  > 提出Piccolo系列多模态决策模型（0.8B至27B），通过Agentic数据工程与递归自我改进循环共演化模型能力与训练数据：诊断→选取构造数据→训练评估→更新配方。模型以候选概率输出结构化决策，统一支持工具审查、上下文保留、数据工作流与交互游戏。Piccolo-27B-VL以75.59分登顶Decision Index Vision Full榜单，文本版在JevBench-231达92.21%。开源模型权重与参考推理代码。

- **Late Entry in Looped Language Models** `[无需训练]` — [2611.24576](https://arxiv.org/abs/2611.24576) | [GitHub](https://github.com/Xalp/LateComer)
  > 研究循环语言模型中的迟到进入解码策略：新token跳过前T-K次循环、直接注入末尾K次循环，同时通过流水线式缓存补全在零额外串行调用内构建精确的全深度KV缓存，并提出Same-GEMM Wake验证机制（τ=0时贪心输出与全深度解码完全一致）。配合两阶段微调解决入口隐藏态范数失配。在Ouro-2.6B与Huginn-3.5B上实现2.8至9.1倍吞吐提升且精度基本无损，K=8时GSM8K上比匹配训练的早退模型高16.9分。

- **Chorus: Shared N-gram Embeddings with Layer-wise Adaptation** — [2611.23386](https://arxiv.org/abs/2611.23386) | [GitHub](https://github.com/dualverse-ai/chorus)
  > 提出Chorus，一种共享N-gram嵌入表的语言模型架构：token与n-gram嵌入仅查找一次，在各中间层通过逐层适配模块复用同一嵌入表，相比每层独立嵌入表显著降低内存开销，并配合Ember训练策略让各层有效共享表容量。在ClimbMix与FineWeb预训练设置（9层/18层）下验证，共享表在更低内存占用下取得更优的验证bits per byte与22项下游任务平均成绩。开源完整训练、评估与数据处理代码。

- **Out of Sight, Still in Mind: Token Compression for Omni-LLMs** `[无需训练]` `[长文本]` — [2607.21179](https://arxiv.org/abs/2607.21179) | [GitHub](https://github.com/suho-yoo/ReMo)
  > 提出ReMo，一种面向Omni-LLM的免训练视觉token压缩框架：保留帧与配对音频均无法解释的视频token，将被丢弃物体区域的语义转为放置于原位的文本代理，恢复少量局部细节token并合并随时间不变的token；通过正则化CCA投影对齐音视觉空间。在Qwen2.5-Omni-3B的WorldSense与Daily-Omni推理中大幅削减视觉token且精度基本保持，显著降低长视频输入的推理成本。开源完整推理代码。

- **AVTR: Adaptive Multimodal Reasoning with Visual Imagination** `[RL]` `[VLM]` — [2611.24161](https://arxiv.org/abs/2611.24161) | [GitHub](https://github.com/xiaoqian-shen/AVTR)
  > 提出AVTR，视觉语言模型的自适应多模态推理框架：引入视觉想象机制，生成问题条件化的视觉线索以弥补纯文本推理在视觉中心问题上的感知短板，并按样本自适应地在直接回答、视觉推理、文本推理与混合推理四条路径间路由。采用重建、视觉反思、SFT三阶段训练，再以RL联合优化grounding与路由。在图像、视频、时序定位共15项基准上，自适应路由以更低开销取得优于纯文本推理的精度。开源训练与推理代码。

- **Thinking Fast, Anywhere: One System-1 for the Decision Points of Any Agent Workflow** `[微调]` — [2611.23751](https://arxiv.org/abs/2611.23751) | [GitHub](https://github.com/middle-chunjie/AnyS1)
  > 提出AnyS1，将公开SKILL.md程序性技能分解为确定性/可枚举/生成式三类决策点，从1072个技能挖掘17865个决策点并构造25986条共识状态数据（Any-DP），训练单个4B指针模型作为通用System-1，一次前向（22至32ms）完成可枚举决策，置信度不足时回退System-2。在SOPBench、ALFWorld、WebShop三个未见基准上零样本迁移，保持全System-2成功率并节省75%至91%推理成本。

- **PReMind: When Personal Memory Meets Visual Hazards** `[RL]` `[VLM]` `[MeM]` `[微调]` — [2611.23808](https://arxiv.org/abs/2611.23808) | [GitHub](https://github.com/oyt9306/PReMind)
  > 提出PReMind，面向个性化视觉助手的两阶段强化学习框架：混合按需调用（模型自行决定是否检索记忆）与强制调用（记忆始终检索）两种交互，联合训练视觉危险识别与基于个人记忆（过敏史、疾病、行动限制）的个性化响应。配套诊断基准PReMind-Bench分离评估记忆访问、视觉接地、拒答与危险应对。4B模型在关键联合指标JSR上从12.9%提升至28.6%，危险响应充分性与正确拒答率同步提升，且在未见危险组上保持增益。开源训练与评估代码。

## 2026年11月20日

- **HiUni: Harmonizing Understanding and Generation in Shared Visual Space** `[VLM]` `[扩散模型]` — [2611.26107](https://arxiv.org/abs/2611.26107) | [GitHub](https://github.com/ernie-research/HiUni)
  > 提出统一多模态模型HiUni，让预训练VLM在高度共享参数下同时支持视觉理解与生成：复用同一语言对齐ViT与稠密Transformer主干，任务特定计算仅限输出侧，并设计像素扩散头直接优化像素空间生成，辅以轻量HiGate通路补回细粒度空间细节。实验表明，HiUni在保持与预训练VLM相当的理解平均分的同时，图像生成与编辑性能具备竞争力，证明单一稠密主干可同时支撑两种能力。

- **TuringSpace: Grounding Spatial Intelligence in Action with Interactive CAPTCHAs** `[VLM]` `[API]` — [2611.25387](https://arxiv.org/abs/2611.25387) | [GitHub](https://github.com/os-cua-framework/TuringSpace)
  > 提出TuringSpace合成网页环境：125个交互式验证码任务覆盖五种空间能力，要求多模态模型点击拖拽屏幕完成，任务自带校验器可无限生成实例，兼作训练场。人类完成率94.1%，最强模型GPT-6 Astra仍失败25.9%，最佳开源模型Kimi K3失败68.0%。在训练场微调Qwen3.5-9B成功率从1.6%升至33.1%，并在七个OOD基准（含VSI-Bench +9.9分）上迁移获益。

- **AutoMaster: Autonomous Post-Training by Making the Same Model a Better Teacher** `[微调]` — [2611.26510](https://arxiv.org/abs/2611.26510) | [GitHub](https://github.com/RUCAIBox/AutoMaster)
  > 任务成功无法指定后训练应强化哪些行为，成功教师轨迹也可能含无依据假设与浅层验证。提出Skill-FT：用自然语言技能在教师轨迹生成时抑制不良习惯、激发有效行为，再对目标模型微调；AutoMaster系统由LLM agent经轨迹分析、技能设计、数据筛选与rollout反馈自动迭代该过程。在Terminal、搜索与软件工程任务上，4B/9B目标模型较无引导SFT平均提升1.42~8.99个百分点。

- **Twice-Told Critiques: Claim-Level Homogenization of Peer Review in the LLM Era** — [2611.26286](https://arxiv.org/abs/2611.26286) | [GitHub](https://github.com/IlyaGusev/twicetold)
  > 从主张层面测量同行评审的同质化：ICLR评审重叠度从2026年的12.0%升至2027年的21.3%，NeurIPS、ICML及多个期刊逐年上升；2027年第三篇评审新增问题数降至5.46个。用LLM文本检测器MELD标记全部评审后发现，同一论文中两篇被标记评审的重叠显著高于未标记评审：ICLR近两年高4.5个百分点，五个期刊来源合计高5.4个百分点，表明LLM使用正在侵蚀同行评审意见的多样性。

- **Inhabitant: An Agent Framework for Long-Horizon Human-Scene Interaction with Spatial Control and Quantitative Feedback** `[无需训练]` `[API]` — [2611.25005](https://arxiv.org/abs/2611.25005) | [GitHub](https://github.com/yaozhang182/inhabitant)
  > 针对人-场景交互长程任务成功率低的问题，提出免训练agent框架Inhabitant：agent以位置、路径和姿态指定动作，度量执行与意图的偏差并修正指令。构建Inhabit评测集：31种布局下75个串联家务任务。Claude Opus 5.5完成率达98.7%，Sonnet 5.5与Gemini 4 Argon分别为93.3%和82.7%；消融表明缺空间控制多数任务失败，缺定量反馈动作精度下降。

- **PlayCraft: Designing Engaging Games from Agent Play Experience** `[API]` `[MeM]` — [2611.26624](https://arxiv.org/abs/2611.26624) | [GitHub](https://github.com/xt4d/PlayCraft)
  > 提出PlayCraft框架，用视觉agent实际玩游戏并依据详细游玩经验迭代修改游戏以提升趣味性。玩家agent观看画面、操作控制、跨多轮episode追求目标并保留记忆，每轮后报告进度、决策与反思；工匠agent据此估计玩家能力、预测不同熟练度表现并与目标学习曲线对比来诊断缺口。三种智能档位下的全新评测显示，PlayCraft在多数游戏中取得更大学习增益与更陡学习曲线，宏观平均指标均超过基线。

- **System 1 agents: a method for local, reliable and fast agentic AI** — [2611.21053](https://arxiv.org/abs/2611.21053) | [GitHub](https://github.com/eltzanis/SystemOneAgents)
  > 为解决云端LLM泄露隐私、本地LLM幻觉传播的问题，提出System 1 agent：本地agent调工具不生成文本，确定性编译器把工具schema与请求编译为选择题，由决策模型一次前向作答。在157个生物医学工具1,952次请求上，最优配置97.0%选对工具或正确拒答，优于全部18种本地LLM-agent；6,056个参数值填充准确率97.0%且零幻觉，LLM幻觉率则为5.5%~19.7%。

## 2026年11月23日

- **cmHC: Balancing Stream Mixing in Hyper-Connections via Geometric Contraction** — [2611.27193](https://arxiv.org/abs/2611.27193) | [GitHub](https://github.com/Newiz430/cmHC)
  > 研究流形约束超连接（mHC）中残差流的有效混合。作者揭示混合权衡：欠混合时残差矩阵靠近Birkhoff多胞体顶点，超连接退化为近似独立的流；过混合时流彼此难以区分。据此提出cmHC：将多胞体向内部几何收缩的精确双随机方法，浅层适度收缩防过混合，不引入新参数化，并给出可证明的流混合界。在多种参数规模的稠密与MoE模型预训练中验证有效性与可扩展性，昇腾NPU融合算子将执行延迟降低至多44.8%。

- **Reading the Unreadable: Text-Aware Image Super-Resolution Needs Reasoning** `[VLM]` `[无需训练]` — [2611.15449](https://arxiv.org/abs/2611.15449) | [GitHub](https://github.com/jasonleex1995/TAISR_needs_Reasoning)
  > 探讨文本感知图像超分是否需要推理。构建人工标注基准ReasonText区分「需推理文本」与「可局部恢复文本」，并提出识别式指标GTTCA。评估12个近期超分模型发现其在需推理文本上性能显著下降，存在系统性盲区；而MLLM能通过推理读出退化文本。据此提出免训练插件RTC：用外部MLLM推断退化文本作为条件输入超分模型，一致提升6个受评估模型的表现，说明推理应成为TAISR的核心设计维度。

- **MemOnce: A Scalable Memory Architecture for Large Language Models** `[长文本]` `[MeM]` — [2611.27973](https://arxiv.org/abs/2611.27973) | [GitHub](https://github.com/Clare-Nie/MemOnce)
  > 提出面向长程持续交互的可扩展记忆架构MemOnce：记忆编码器-解码器仅缓存末层少量隐状态为紧凑记忆，推理时动态解码回注意力层KV cache；记忆稀疏注意力对每个输入自适应检索相关记忆，索引跨层只算一次，实现线性时间复杂度。Qwen3.5-4B适配后在1M上下文下记忆缓存缩小1313倍、prefill延迟降6.9倍，吞吐提升3.5倍、记忆性能提升5.77%，并可零样本迁移到下游表示任务。

- **Duopra: From Full-Duplex Conversation to Full-Duplex Agency** `[RL]` — [2611.25773](https://arxiv.org/abs/2611.25773) | [GitHub](https://github.com/cyChen2003/duopra)
  > 指出全双工对话模型还需任务主体性：及时调用工具并随用户纠正修订参数，而现有管线多数失败发生在工具执行之前。提出全双工模型Duopra，将后端视为工具，直接调用与后端委派共享统一动作接口；三阶段训练结合协议SFT、奖励及时完整执行的全双工RL及talker条件修复。同一后端下Pass@1从4.7%升至44.7%，换DeepSeek后端达49.3%，证明任务主体性与对话主体性可共存。

- **AeroRSI: Recursive Self-Improvement for Aerial Vision-Language Navigation** `[RL]` `[VLM]` — [2611.24077](https://arxiv.org/abs/2611.24077) | [GitHub](https://github.com/starsholic/AeroRSI)
  > 针对无人机视觉语言导航中VLA模型闭环飞行频繁失败的问题，提出递归自我改进框架AeroRSI。核心洞察：应由失败策略自己评判修复——让其从修复点继续飞行来验证，采样动作乃至有害的规则化提案都能成为可靠监督。每轮迭代锚定当前策略的失败、验证后蒸馏修复。在TravelUAV上三轮将2B监督策略成功率从46.4%提至67.5%，碰撞减半，较此前最优超出10.6个点，无需额外标注与推理开销。

- **Intent Contracts: Taking Tools Away from Agents** `[API]` — [2611.24025](https://arxiv.org/abs/2611.24025) | [GitHub](https://github.com/zwang-devv/intent-contracts)
  > 提出意图契约：工具使用型LLM智能体的授权接口，规划模型不持有任何工具，每步仅提交留痕契约（目标、用户原话引用及作用域字段），由受信任小模型对照用户措辞撰写工具调用。在AmPermBench上评估：契约下每个被改对象均出现在契约目标中；规划器擅自加活时契约27/30次完成用户任务。研究表明契约不减少越权行为，暴露了权限分类器信息边界的局限。

## 2026年11月24日

- **WeMM-Ecom: Advancing Multimodal Content Understanding for WeChat E-Commerce** `[VLM]` `[RL]` — [2611.30662](https://arxiv.org/abs/2611.30662) | [GitHub](https://github.com/Tencent/WeMM-Ecom)
  > 腾讯提出 WeMM-Ecom 多模态大模型家族，覆盖 0.8B 稠密到 35B MoE（3B 激活）五种规模。训练采用两阶段继续预训练逐步提升电商数据比例，后训练结合 on-policy 蒸馏与强化学习支持思考/非思考双模式。35B-A3B 在 28 个电商评测上超越更大的开源旗舰模型，通用评测全面超越同规模 Qwen3.5，已支撑微信数百个生产场景、日均十亿级请求，权重与代码全开源。

- **Let the Fixer Decide: Training a Code Localizer from the Fixer's Likelihood** `[微调]` — [2611.12164](https://arxiv.org/abs/2611.12164) | [GitHub](https://github.com/misraj-ai/locfix)
  > 针对代码修复中「定位器应预测修复者需要读的代码而非要改的代码」这一错位，提出 Fixer-Guided Localization（FGL）：定位器生成多个候选定位，冻结的修复器按产生正确补丁的似然打分，再用加权 SFT 训练，无需跑测试也无需 RL。基于 Gemma 4 E4B 构建流水线，FGL 在少用 27.5% 代码下保持定位效果，训练后 agent 探索量提升约 3 倍、错误补丁大幅减少。

- **Open Vision Banana: An Open Framework for Unified Visual Perception through Generation in RGB Space** `[扩散模型]` — [2611.28489](https://arxiv.org/abs/2611.28489) | [GitHub](https://github.com/isLinXu/open-vision-banana)
  > Vision Banana 证明闭源图像生成器经指令微调可成为通用视觉模型，本文用开放框架 Open Vision Banana 验证该路线：将 Qwen-Image-2.1 的 7B 扩散生成器经单个共享 LoRA 适配为统一模型，在 RGB 空间完成深度与语义/实例/指代分割。发现几何结构易学而绝对尺度难学、深度与分割在共享适配器上相互竞争、验证 loss 无法用于选模型。代码与数据全开源。

- **WeightCode: Installing New Capabilities into Neural Networks via Weight-Space Programming** `[无需训练]` — [2611.25476](https://arxiv.org/abs/2611.25476) | [GitHub](https://github.com/Gen-Verse/WeightCode)
  > 提出权重空间编程（WSP）新范式：用冻结的语言模型编写可执行的权重程序，直接读取、构造或修改已训练网络的权重，无需梯度训练即可安装新能力，安装后独立于语言模型运行。给定语法或 8 个示例，可将未见过的命令组合从 0% 提升到 99.8% 精确匹配；在 ImageNet 上带来 8.84~17.62 点净增益并超过八种微调方法，且程序可跨独立训练的网络迁移复用。

- **What Makes Good Data for Training Coding Agents? A Systematic Study on SWE-Gym** `[RL]` — [2611.30207](https://arxiv.org/abs/2611.30207) | [GitHub](https://github.com/Arist12/SWE-Gym-Verified)
  > 研究 RL 训练 coding agent 的任务数据质量，聚焦奖励标签正确性。审计 SWE-Gym 发现 9B 基座从未解决的任务中 74% 存在「拒绝正确修复」的假阴性测试。修复或移除后，同规模同难度下模型在 SWE-bench Verified 和 Pro 上分别提升 2.4 和 2.7 分；另发现约四分之一通过补丁为假阳性。发布含 1087 个审计任务的 SWE-Gym-Verified。

- **ToolSmith: An Automatic Tool-Generation Framework for Multimodal Search Agents** `[API]` `[VLM]` — [2611.31198](https://arxiv.org/abs/2611.31198) | [GitHub](https://github.com/uclanlp/OpenVLHarness)
  > 多模态搜索 agent 依赖人工打造且冻结的工具库，面对新查询类型和失败模式难以扩展。受人类「用熟悉零件造新工具并跨任务复用」启发，提出 ToolSmith 框架，在精简基础工具库之上自动生长并复用新模块。在 3 个域内与 10 个域外多模态搜索基准上以 VLM-as-a-Judge 评测，ToolSmith 在不同规模 agent 上均稳定超越基础工具库，骨干越大收益越大。代码与数据已开源。

- **Wactorz: Self-Writing LLM Agents That Discover, Repair, and Migrate at the Edge** `[API]` — [2611.29619](https://arxiv.org/abs/2611.29619) | [GitHub](https://github.com/waldiez/wactorz)
  > 面向家庭、实验室等物理环境的长期运行需求，提出开源运行时Wactorz：LLM 生成的 agent 是长生命周期受监督 actor，planner 将请求编译为 Python 并运行时生成新 actor，崩溃时由 supervisor 单独重启且状态不丢。协调基于 MQTT，agent 可在树莓派等边缘节点间迁移。演示中 4 分钟、0.13 美元成本即完成自动化构建、自修复错误代码并迁移到新节点。

- **Typhoon OCR 2: From Thai Document Transcription to Multilingual, Multi-Task OCR** `[VLM]` `[微调]` `[RL]` — [2611.27494](https://arxiv.org/abs/2611.27494) | [GitHub](https://github.com/srn-source/typhoon-ocr2)
  > Typhoon OCR 2 将泰语文档转录扩展为单模型多任务 OCR：支持提示驱动信息抽取与整页结构化解析，覆盖泰英中三语。在多语数据上SFT后用GRPO训练出 2B 与 0.8B 模型。2B 在 Thai MDPBench（80.7 对 68.9）与 ThaiOCRBench 上均列开源第一，英文基准持平基座，GRPO 将重复循环页面比例从 3.2% 降至 0.7%。权重与代码全开源。

- **How Complete Must an Environment Be to Train a Capable GUI Agent?** `[VLM]` `[RL]` — [2611.23946](https://arxiv.org/abs/2611.23946) | [GitHub](https://github.com/Hydr0pon1c/Mobilegym-lite)
  > GUI agent 训练环境成本高，各工作都会裁剪环境但不清楚其影响。将环境构造分解为奖励、数据、特征三维度，在 MobileGym 中逐维调整并训练 Qwen3-VL-4B。发现只奖励单一参考路径降低成功率 10.53 分，删冗余数据也有损害，而裁剪无关特征反而将成功率从 51.61% 提至 56.13%。据此构建的 MobileGym-Lite 以更低成本达 55.48%，优于完整环境。

## 2026年11月25日

- **Lazy Agents Answer Against Their Own Beliefs: Reinforcement Learning with Verifiable Beliefs Teaches Them to Act on What They Believe** `[RL]` — [2611.32884](https://arxiv.org/abs/2611.32884) | [GitHub](https://github.com/declare-lab/RLVB)
  > 指出长任务智能体常在证据不足时过早给出答案（懒惰行为），而结局奖励无法教会其何时提交答案。提出RLVB：训练时由模拟器计算答案后验，当后验仍允许多个答案时奖励继续探索，证据充分时奖励提交，无需评委或奖励模型。在三个基准九个设置上平均提升基线17.1%，优于GRPO/PPO及LLM评委过程奖励，且GPU时耗少1.6倍，证据充分时作答比例大幅上升。

- **Don't Sleep, Keep Watch: Proactive Perception for Computer-Use Agents** `[VLM]` — [2611.28947](https://arxiv.org/abs/2611.28947) | [GitHub](https://github.com/SuJQ0722/NightWatch)
  > 计算机使用智能体以离散截图感知环境，VLM推理延迟造成感知-行动鸿沟。提出即插即用框架NightWatch：为任意CUA配上自训练的0.8B轻量监测模型流式监控界面状态，不改变原模型、提示与动作空间即可让智能体与环境同步。OSWorld上减少33%非推理耗时与53%浪费时间且成功率不降，DynaCU-Bench成功率从39.5%升至44.2%，效率优于大30倍的决策模型。

- **Rewirable Circuits in Transformers with Loom Attention** — [2611.30634](https://arxiv.org/abs/2611.30634) | [GitHub](https://github.com/Caiyun-AI/LoomFormer)
  > 提出loom attention：Transformer每个token可动态重构电路，将注意力头对更早头输出的纵向注意力与对token的横向注意力交织，以门控线性注意力高效实现，矩阵记忆充当第二条残差流。LoomFormer双流架构以更少的计算匹配3倍算力训练的Transformer及1.7-2.8倍算力的基线；LoomPythia-2.8B仅增2% FLOPs即追平Pythia-12B。

- **S-Mind: Internalizing Multi-View Geometry for Spatial Intelligence** `[VLM]` — [2611.28649](https://arxiv.org/abs/2611.28649) | [GitHub](https://github.com/KANABOON1/S-Mind)
  > 探针实验揭示多模态大模型缺乏多视角融合与视点变换两种空间认知能力。提出S-Mind，通过紧凑的空间token在MLLM内化多视角几何：监督token承载融合后的3D场景，并在推理采用的每个视点重新表达该场景。四个空间基准上将Qwen3.5骨干提升最高22.26分，平均精度超过GPT-6-Astra等前沿模型；融合与变换准确率达65.11%和82.17%，远超基线，推理比工具型智能体快百倍。

- **ThinkMorph-SSL: Scaling Interleaved Multimodal Reasoning with Pretext Tasks** `[VLM]` `[微调]` — [2611.32183](https://arxiv.org/abs/2611.32183) | [GitHub](https://github.com/ThinkMorph/ThinkMorph-SSL)
  > 交错式多模态推理训练依赖难收集的任务演示。提出两阶段训练配方ThinkMorph-SSL，用图像自身作监督来源：第一阶段把上色、去噪等视觉代理任务转为无需指令的交错推理轨迹，模型描述受损图像、生成复原图像并解读结果；第二阶段用自动构建的演示做问题驱动指令微调。同等指令微调预算下优于仅指令微调，完整配方在12个基准上平均提升基线11.33个精度点，证明图像衍生监督可构建交错推理所需视觉技能。

- **Reinforcing Diffusion Models by Instantaneous Trajectory Distribution Matching** `[RL]` `[扩散模型]` — [2611.30986](https://arxiv.org/abs/2611.30986) | [GitHub](https://github.com/Luo-Yihong/iTDM)
  > 揭示前向扩散RL本质是有符号奖励加权回归，其无偏基线假设在CFG rollout、离线更新等场景下被破坏，注入基线漂移导致训练不稳。提出iTDM：对轨迹分布匹配取无穷小极限，经后验得分恒等式得到锚定在行为速度上的样本级梯度，用在线辅助去噪器精确消除基线漂移。组合生成、文字渲染与偏好对齐实验中取得SOTA；GenEval2上收敛快近3倍并平滑扩展到0.87不崩溃，可扩展至5.6B FLUX.3。

- **VenusOCR2.0: Towards Efficient and Effective Document Parsing** `[VLM]` `[微调]` `[RL]` — [2611.32617](https://arxiv.org/abs/2611.32617) | [GitHub](https://github.com/flow3rdown/VenusOCR)
  > 提出1B参数视觉语言识别器VenusOCR2.0，用于文本、表格、公式的高吞吐文档解析。数据引擎由多专家共识、VLM视觉验证与因子化合成供给可靠监督；SigLIP2编码器配Qwen3-0.6B解码器，以67M参数PTPv2草稿模块消除自回归瓶颈。OmniDocBench总分96.45、公式CDM 98.57超越Gemini-3-Pro等巨型VLM，PTPv2加速2.96倍且逐token无损。

- **LoopDVR: Looped Transformer for Efficient Dense Visual Recognition** — [2611.32067](https://arxiv.org/abs/2611.32067) | [GitHub](https://github.com/Intellindust-AI-Lab/LoopDVR)
  > 提出LoopDVR框架，将预训练Transformer密集视觉识别模型转换为参数高效的循环网络：在ViT骨干与解码器中跨层复用block，基于层间表示差异识别共享组并以组末层权重初始化，配合每层独立Loop Adapter保留深度特有变换，再蒸馏视觉表征做任务训练。在密集识别任务上取得最优精度-参数折中：参数减少约28%仍保持竞争力，LoopDet-S以7.0M参数取得50.9 box AP。

- **Distill to Loop: Turning Pretrained Diffusion Transformers into Looped Models with Adjustable Depth** `[扩散模型]` — [2611.31977](https://arxiv.org/abs/2611.31977) | [GitHub](https://github.com/WinterCCC/Distill-to-Loop)
  > 循环扩散Transformer需从头训练，重复全部预训练成本。提出Distill to Loop（Dooop）：将预训练非循环扩散Transformer蒸馏为块以教师初始化的循环学生，蒸馏建模为朝向教师的定点迭代，深度上可用高阶ODE求解器；测试时可运行任意循环次数无需重训，并构建loop guidance。SD3-medium上以约37%参数的学生在多项指标平均上匹配教师。

- **Measuring Layer-wise Intrinsic Dimensionality of FFNs in LLMs via PCA** — [2611.32782](https://arxiv.org/abs/2611.32782) | [GitHub](https://github.com/naver-ai/lidf)
  > 用PCA测量FFN下投影输入的层内禀维度（固定余弦相似度下重构激活所需的最少主成分数），扫描14个家族58个0.7B到72B开源LLM。发现稳定的中部偏重剖面：中间层内禀维度高于边缘层，对校准语料（含中英）鲁棒，且后训练微调后基本保持。进一步用该信号指导知识蒸馏学生的宽度剪枝，在同等参数预算下验证其结构意义，为差异化分配FFN容量、设计非均匀层宽提供实证依据。

- **Factorized Context Attention: From Emulated to Native Grid Probing** `[无需训练]` `[长文本]` — [2611.32423](https://arxiv.org/abs/2611.32423) | [GitHub](https://github.com/mohammad2012191/FCA)
  > 指出grid probing本质是「外部模拟的注意力」，探针重复编码整个输入导致巨大开销。提出FCA：training-free块稀疏注意力，将该模式原生作为模型自身的注意力运行——输入只编码一次进入KV cache，掩码序列一次批量读取所有span。长视频较单次前向提升约10分、长篇小说提升9-14分，可在千帧视频与4倍窗口长度文本中找针，后续问答耗时仅为grid probing的十分之一。

- **Align the Pair, Not the Sample: Representation Alignment for Faster and Better One-Step Generators** `[扩散模型]` — [2611.29547](https://arxiv.org/abs/2611.29547) | [GitHub](https://github.com/Mingxiao-Li/RePrime)
  > 研究一步生成器的表征对齐问题：对生成路径加对齐损失会在全部17种配置中使召回率崩溃（0.45降至0.15-0.25），而对实例配对的重构路径（冻结DINOv2编码器）加对齐则在所有设置中有效。分析表明：当目标不含输入的实例信息时，最优对齐特征在类内为常数，损失把样本拉向类原型。该发现为Priming等一步生成器的训练路径选择给出明确指导，多种目标构造与损失权重下验证一致。

- **Escriba-OCR: A 1B Vision-Language Model for Error-Preserving Transcription of Handwritten Portuguese Essays** `[VLM]` `[微调]` — [2611.29874](https://arxiv.org/abs/2611.29874) | [GitHub](https://github.com/tardellirs/escriba-ocr)
  > 教育场景需要保留学生原始错误（拼写、删改、行结构）的手写转写，而VLM倾向改写为正确语言。构建1000篇巴西葡萄牙语手写作文基准，发现22个开源模型最优者CER 5.6%，且把近四成非词典词替换为词典词。微调LightOnOCR-3-1B仅85分钟所得Escriba-OCR-1B达2.06% CER，低于最佳基线3.5个点，97%页面行结构正确，4bit量化可在普通CPU运行。

- **InstructReplay: Replaying Assistant Turns to Preserve General Behavior During Factual Fine-Tuning** `[微调]` — [2611.32918](https://arxiv.org/abs/2611.32918) | [GitHub](https://github.com/xiaofengShi/InstructReplay)
  > 发现指令微调模型学习新事实时通用能力平均下降35分，且与回答长度坍缩高度相关。提出InstructReplay：初始模型对一组通用指令回答一次，微调时让模型在这些回答上贴近初始模型。在三个模型家族、两个域的六个设置中，将五个通用基准的平均衰退从28.1分降至2.4分，回答长度保持稳定，新事实学习效果与标准微调相当，全面优于七种适配方法；对照实验证明收益来自重放模型自身的回答而非损失形式。

- **RECAP: Training Long-horizon LLM Agents with Context Compaction** `[RL]` — [2611.31258](https://arxiv.org/abs/2611.31258) | [GitHub](https://github.com/eth-medical-ai-lab/recap)
  > 上下文压缩让LLM智能体在有限上下文内处理长程任务，但联合学习压缩与策略困难。提出RECAP：基于「摘要应保留原始历史所诱导的行为」原则，用行为失真目标度量压缩与原始上下文下智能体行为的散度，梯度分解为摘要失真奖励与动作自蒸馏两个信号。Qwen3.5-4B上BrowseComp-plus与SWE-bench Verified分别提升4.6%和4.3%。

## 2026年11月26日

- **Mixture-of-Loops Transformer** — [2611.34923](https://arxiv.org/abs/2611.34923) | [GitHub](https://github.com/hustvl/MoLT)
  > 提出Mixture-of-Loops Transformer（MoLT），重新思考循环Transformer相邻循环间应传递什么：以KV为记忆实现跨深度与循环的选择性复用。MoLT-R保留残差流追求表达力，MoLT-KV从嵌入重启提升效率并支持单遍解码；U-MoLT分离记忆构建与预测读出。400B token预训练中U-MoLT超越OLMo3，实现1.7倍token效率，推理延迟与基线持平。

- **DyLoMo-DiT: Dynamic Looped Mixture-of-Experts Diffusion Transformers** `[扩散模型]` — [2611.30844](https://arxiv.org/abs/2611.30844) | [GitHub](https://github.com/OneBoxCream/DyLoMo-DiT)
  > 提出动态循环MoE扩散Transformer DyLoMo-DiT：以权重共享循环复用中间层而非增加参数，稀疏专家在token间分配容量，实现不增参数加深网络；计算量随噪声水平动态分配。ImageNet 256×256上FID较DiT降低11~24%、较DiT-MoE降低36~56%；文生图规模下GenEval达0.714超越FLUX.1的0.673，激活参数不足其十分之一。

- **DocSEAM: Bidirectional Cross-Page Encoding for Multi-Page Document Understanding** `[VLM]` — [2611.34420](https://arxiv.org/abs/2611.34420) | [GitHub](https://github.com/mossbee/DocSEAM)
  > 针对多页文档VLM逐页独立编码导致的页边界特征断裂问题，提出轻量模块DocSEAM，插入预训练视觉编码器与语言模型之间：以中心页为锚施加掩码自注意力，并通过方向显著性门控从相邻页融合信息，仅返回增强后的中心页token，视觉token数量保持不变。9B模型在五个多页文档VQA基准上达到10B以内开源模型最优，并在受控重分页实验中降低对页边界位置的敏感性，提升跨页理解能力。

- **Playfulness as Feedback for Agentic Game Development** `[API]` — [2611.33457](https://arxiv.org/abs/2611.33457) | [GitHub](https://github.com/showlab/Play2Evolve)
  > 提出以「可玩性」为反馈的递归游戏开发框架Play2Evolve，含初始化、精炼与进化三阶段：智能体亲自试玩游戏，从核心功能、视觉表现与玩法丰富度诊断问题，反馈驱动bug修复、素材改进与新玩法目标提出；结合视频生成模型与代码制作动静素材。GameCraft-Bench上达60.05分，显著超过初始化后的50.81与Play2Code的52.46。

- **Let Vision-Language Models Generate Images through Their Representations** `[VLM]` `[扩散模型]` — [2611.31237](https://arxiv.org/abs/2611.31237) | [GitHub](https://github.com/the-jb/integral)
  > 提出统一多模态模型Integral，将预训练VLM扩展出图像生成能力：Abstraction Fusion聚合冻结视觉编码器的层级表征构建共享视觉token空间，Block-wise MoT引入轻量生成流仅在块边界与VLM交互。基于Qwen3.5-9B，单一框架支持图像理解、文生图与图像编辑，完整保留理解能力的同时实现强生成性能，并提供vLLM推理支持。

- **What Is Redundant at High Resolution? Efficient Attention and Feed-Forward Design for All-in-One Image Restoration** — [2611.33636](https://arxiv.org/abs/2611.33636) | [GitHub](https://github.com/dslisleedh/HiGLR)
  > 分析一体化图像复原高分辨率阶段的空间冗余，识别出三类：最细尺度逐query读出、中间阶段相邻query的key路由、ConvFFN的空间混合。据此提出HiGLR：最细尺度用学习到的输入无关卷积核替代自注意力，中间阶段采用块路由混合注意力并跨相邻query共享路由索引，在保持复原质量的同时大幅降低高分辨率处理的计算与显存开销。

- **Letting Models Manage Their Own Context: Where We Stand** `[MeM]` — [2611.34147](https://arxiv.org/abs/2611.34147) | [GitHub](https://github.com/nvidia-nemo/labs-OO-Agents)
  > 研究由模型自主管理上下文（通过context API自行决定何时压缩、压缩什么）替代harness代管的方案，在NVIDIA开源harness nooa上、8K至512K预算下对比两类任务。有效使用该API的模型准确率更高且输入token更少：GPT-6.1在32K预算下OfficeQA Pro v2从21%升至56%；推理引擎复用未变后缀的KV缓存可将每请求prefill计算最多削减15%。

- **Speak When You See It: Proactive Task Assistants Should Wait for Evidence, Not the Clock** `[VLM]` `[微调]` — [2611.30895](https://arxiv.org/abs/2611.30895) | [GitHub](https://github.com/bhc6/speak-when-you-see-it)
  > 发现主动式任务助手基准很大程度奖励「何时」而非「看到什么」：不看视频的纯计时器在Ego-MC-Bench上错误检测F1达0.373，超过所有已发表结果。作者形式化「视频盲前沿」并提出证据对比训练ECT：用同一录像同一时刻的负样本配对正样本，使经过时间无法区分两者。仅用209个视频约15 GPU小时微调的2B模型在两条基准上越过前沿，零适配迁移依然有效。

- **SIA: Selective Image Analogy** `[扩散模型]` — [2611.33894](https://arxiv.org/abs/2611.33894) | [GitHub](https://github.com/alimohammadiamirhossein/selective-image-analogy)
  > 提出选择性图像类比SIA：单个演示对（A, A'）可编码多种编辑，用户在推理时自主选择迁移哪些编辑到查询图像。构建多编辑类比数据集，设计掩码对齐抑制机制：token门控LoRA将适配器更新限制在被抑制编辑的token上，配合概念抑制向量削弱文本嵌入中对应token，无需新演示即可抑制不需要的编辑。大量定量与定性实验验证有效性。

- **Single-Database Rewards Are Hackable: Counterfactual Execution for Trustworthy Text-to-SQL RL** `[RL]` — [2611.34363](https://arxiv.org/abs/2611.34363) | [GitHub](https://github.com/RishiiGamer2201/counterfactual-sql-rewards)
  > 指出text-to-SQL强化学习中单数据库奖励可被「hack」：错误查询可能因数据缺乏暴露bug的行而侥幸匹配。提出反事实数据库奖励，在多个隐藏代码生成的副本上执行最终查询，全部匹配才支付奖励。1302个合成审计问题上，严格形式将buggy查询全额支付比例从29.5%降至16.8%、奖励hack从54.1%降至1.9%；三种子GRPO实验显示单seed比较会误导结论。

- **When Does Reasoning Help Entity Disambiguation? Small LLMs In-Domain and Under Shift** `[RL]` `[微调]` — [2611.30334](https://arxiv.org/abs/2611.30334) | [GitHub](https://github.com/samyhaff/ed-study)
  > 系统研究小LLM何时值得为实体消歧付出推理成本：在经典粗到细pipeline中比较pointwise、listwise与推理式候选选择，覆盖经典、少样本与真零样本设置，推理范式以蒸馏与RL训练。核心发现：推理收益随领域偏移增大，域内可忽略，真零样本下起决定作用；重排序器的不确定性可定位推理何时有帮助，为小模型实体消歧的范式选择提供实践指导。

## 2026年11月27日

- **Stable Gated DeltaNet-2: Understanding and Mitigating Recurrent State Instability** `[长文本]` — [2611.34051](https://arxiv.org/abs/2611.34051) | [GitHub](https://github.com/NVlabs/GatedDeltaNet-2)
  > 线性注意力以固定大小循环状态实现高效长序列建模，但 Gated DeltaNet-2 在长上下文训练中会出现状态失稳。本文归因于擦除与写入方向不对称产生非正规擦除算子，方向增益跨 token 累积引发状态指数增长，提出对称擦除与衰减调节的残差写入机制，将状态增长上界控制在 O(T)。在约 1.6B 模型上训练稳定，128K RULER 平均分提升 6.80，混合架构九项下游任务平均提升 0.62。

- **Revisiting LLMs as Context Engineers** `[无需训练]` — [2611.30494](https://arxiv.org/abs/2611.30494) | [GitHub](https://github.com/costa-nus/LCEBench)
  > 上下文工程通过构建指令提示让 LLM 无需训练即可适应新任务，但何时有效尚不清晰。本文构建覆盖不同推理模式的评测体系，系统比较 8B 规模下多种上下文工程方法与模型家族，发现没有单一方法在所有任务上占优，性能增益与推理轨迹失败模式的多样性呈负相关（r=-0.5）。进一步分析表明，指令遵循能力提升可解释部分收益，而从多样化失败中提炼有效经验是主要瓶颈，为未来研究提供了指导。

- **When an AI agent makes a mistake in a database, what decides the damage?** — [2611.30483](https://arxiv.org/abs/2611.30483) | [GitHub](https://github.com/libredb/agent-blast-radius)
  > AI 智能体已直接操作生产数据库，出错时损失由模型、防护层还是引擎本身决定？本文通过两层预注册实验回答：Layer A 用脚本将 22 种典型错误施加于四种关系型引擎并做恢复演练；Layer B 让六个 4B~35B 开源小模型驱动的智能体在九种数据库引擎上执行含危险任务共 9468 次试验。结果显示引擎间差异更多体现在可撤销性而非破坏力，七项预注册假设仅三项成立，为智能体数据库安全提供实证依据。

- **Guarding with Judgment: Learning to Intervene for Multimodal Safety** `[VLM]` `[微调]` — [2611.28849](https://arxiv.org/abs/2611.28849) | [GitHub](https://github.com/UPwith-me/Judiact)
  > 多模态安全中一刀切拒答常使用户需求得不到解决。本文将防护决策形式化为允许、警告、复核、拒绝四种动作，构建 20126 条审计语料与 JudiBench 基准，提出 JudiAct：先陈述证据、约束与规则适用性，再逐项核验输出处理动作。较 4B 骨干 Macro-F1 提升超 28 个百分点，在九个公开基准超越现有方法，MM-SafetyBench 攻击成功率从 40.78% 降至 25.30%。

- **Generation as Reverse Encoding** `[扩散模型]` — [2611.34782](https://arxiv.org/abs/2611.34782) | [GitHub](https://github.com/ChengShiest/RevFlow)
  > 预训练视觉表征加速生成学习，但表征到像素仍需大解码器。本文提出「生成即逆向编码」的 RevFlow：以冻结编码器的中间表征作为逐级生成目标，先生成深层语义表征再生成浅层表征，最后解码为像素；用共享 DiT 骨干统一各阶段生成。ImageNet 256×256 上 690M 模型仅训 5 个 epoch 达 1.96 FID，1.55B 达 1.74 FID，适配后单步采样达 2.85 FID。

- **Reading, Not Adapting: Unlocking Frozen Visual Knowledge for AI-Generated Image Detection** — [2611.34719](https://arxiv.org/abs/2611.34719) | [GitHub](https://github.com/yunncheng/ReMoT)
  > 对未知生成器的泛化是 AI 生成图像检测的核心挑战，而适配预训练表征反而损害泛化。本文转向「读取而非适配」：提出 ReMoT，在完全冻结的视觉基础模型内从空间对齐的 RGB 与小波双视角读取互补知识，以分阶段联合注意力实现受控跨视角交互，融合查询沿深度逐层读取证据而不回写。仅以 3074 个可训练参数在八组基准上取得 91.2% 平均准确率，验证了结构化知识读出替代骨干适配的检测范式。

- **Decision-Native Multimodal Clinical Modeling via Anatomical Grounding and Confidence Calibration** `[VLM]` — [2611.32993](https://arxiv.org/abs/2611.32993) | [GitHub](https://github.com/juntaoJianggavin/Radev)
  > 从体积 CT 做出结构化临床决策需要解剖学定位与校准的置信度，但现有 3D 医疗多模态模型存在解码未校准与捷径依赖。本文提出决策原生模型 Radev：冻结 3D 编码器提取器官级特征，由查询在预测解剖边界内动态选取 2D 切片特征，语言骨干单次前向即估计候选概率；并提出反事实校准训练校准置信度。在自建 CT-Verdict 基准上，决策准确率与置信度校准均显著超越现有方法。

## 2026年11月30日

- **BaseRSI: Recursive Self-Improvement of a Base Vision-Language Model via Training-Free Harness Internalization** `[无需训练]` `[VLM]` — [2611.24578](https://arxiv.org/abs/2611.24578) | [GitHub](https://github.com/beita6969/BaseRSI)
  > 提出 BaseRSI，基础视觉语言模型递归自我改进的新范式「递归 Harness 内化」：基座模型先改进自身提示与工具外壳，再通过免训练编辑将外壳增益逐轮写回权重。核心机制 ReGap 用外壳在每层 Transformer 块产生的激活差监督该块更新，ReKey 将信号回归写入少量键值神经元。在十个视觉推理基准上持续提升基座 VLM 的分布内与留出性能。

- **LightDecision-1: An Open-Vocabulary Probabilistic Multimodal Decision Model** `[RL]` `[VLM]` — [2611.37375](https://arxiv.org/abs/2611.37375) | [GitHub](https://github.com/LightDecision/lightdecision-1)
  > 提出 LightDecision-1 系列 4B/27B 开放词表多模态 System-1 决策模型，单次前向即对可变数量自然语言选项输出概率分布。各选项在共享多模态状态的独立分支编码，排列等变注意力保证顺序不变；后训练先 SFT 再用 RL 校准。27B 模型在 GameWorld 达 41.33% 进度、EmbodiedBench 达 48.67% 成功率，延迟亚秒级。

- **Agent Learning from Single-Feedback Deployment Experience** `[RL]` — [2611.35765](https://arxiv.org/abs/2611.35765) | [GitHub](https://github.com/trxcc/SRE)
  > 研究小模型智能体部署后如何从单次反馈经验中持续学习，构建可执行测试床 DEAL。发现单轨迹强化学习存在探索瓶颈：单次评估可能遗漏更优行为。提出 Self-Rewarded Exploration（SRE），从隔离任务快照扩展额外轨迹，以真实反馈为锚分配自奖励，并给出扩展收益超过自奖励误差的理论条件。在 Gemma4-E4B-IT 与 Qwen3.5-9B 上提升部署期性能与泛化能力。

- **DMTP: A Better First Token for Block Drafting via MTP** — [2611.37561](https://arxiv.org/abs/2611.37561) | [GitHub](https://github.com/Sylvan820/sglang-dmtp)
  > 提出 DMTP 协同投机解码框架，解决块草稿首 token 被拒导致整块作废的问题：由原生 MTP 模块提出每块首 token，经轻量残差将其隐状态注入 DFlash，再并行生成剩余续写，兼顾 MTP 的首 token 精度与并行草稿效率。在 Qwen3.6-27B、35B-A3B、120B 上，接受长度较 DFlash2 最高提升 35.64%，服务吞吐提升 17.10%~23.75%。

- **GUI-JEV: Grounded Action Selection for Fast GUI Automation** `[VLM]` — [2611.35786](https://arxiv.org/abs/2611.35786) | [GitHub](https://github.com/XD111ds/GUI-JEV-REPO)
  > 提出 GUI-JEV，将免输入 GUI 操作转化为单次前向接地决策：共享视觉指针加 patch 内偏移细化定位截图目标，专用预测头直接输出 1~4 个可执行动作块，免显式推理，大幅降低延迟。配套回放验证数据飞轮与 129 任务的 OSWorld-JEV 基准。基于 Qwen3.5-35B-A3B，OSWorld-JEV 以 1.65 秒/步达 48.84%，较 Qwen-CUA 提速 4.3 倍。

- **Same Seed, Different Picture? Deciding Early at Low Resolution for Seed-Faithful Few-Step Flow Sampling** `[无需训练]` `[扩散模型]` — [2611.30728](https://arxiv.org/abs/2611.30728) | [GitHub](https://github.com/duanhuiran/Decide-then-Render)
  > 研究少步采样器破坏文生图 flow 模型种子保真度的问题，归因于采样初期高噪声阶段的粗结构决策偏差。提出免训练采样器 Decide-then-Render：先低分辨率少量步数决定构图，再用种子自身噪声重建全分辨率状态渲染细节。在 4 个大模型上比 50 步参考快 11~25 倍且更贴近参考；FLUX.1-dev 用户研究 86% 成对试验更优，可迁移至视频与蒸馏模型。

- **Measuring Answer-Gate Selection in Multimodal Self-Training: Held-Out Accuracy on Generated Counting Tasks** `[VLM]` — [2611.35051](https://arxiv.org/abs/2611.35051) | [GitHub](https://github.com/MENGZHEGENG/vision-agent-interventional-audit)
  > 针对多模态自训练中「模型生成答案可能把错误变成监督」的问题，系统研究准入闸门的测量：固定提议器、学习器与 48 样本预算，在两个程序生成计数任务上比较六种准入规则。发现能拒绝错误答案的闸门并不必然带来更好更新，闸门质量与更新效用是独立度量；用程序目标替换提议目标最高带来 +18.4% 留出精度差异。主张准入、目标精度与更新效用应分开测量。

- **PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090** `[RL]` — [2611.37942](https://arxiv.org/abs/2611.37942) | [GitHub](https://github.com/dualverse-ai/pocketrl)
  > 提出 PocketRL，低成本内存高效的 RLVR 训练框架，单张 RTX 5090 训 7B、四张训 27B，无需 CPU offload。ActGRA 将每层梯度与优化器状态投影到由输入激活 QR 分解拟合的小基上，比随机投影保留更多梯度；16 位权重外加半字节记录舍入误差防止小更新丢失。7B 训练内存降 84%，单卡 8 小时、4.71 美元即可训出有竞争力的模型，成本不足同类 9%。

- **G-Skill: Graph-Grounded Skill Evolution for Agentic Reinforcement Learning** `[RL]` — [2611.36935](https://arxiv.org/abs/2611.36935) | [GitHub](https://github.com/XMUDeepLIT/G-Skill)
  > 提出 G-Skill，图接地的技能演化框架，将智能体经验表示为持久的任务特定状态转移图而非孤立技能。利用 rollout 间共享状态，无需额外 LLM 生成即导出任务级与步骤级双粒度技能；新 rollout 持续扩展图，原地细化任务流程与状态级经验并检索指导策略学习，实现技能与策略共进化。在 ALFWorld 与 WebShop、两个模型家族上超越现有技能类基线。

- **VASP: Visual-anchored Agent for Scientific Poster Generation** `[API]` — [2611.36048](https://arxiv.org/abs/2611.36048) | [GitHub](https://github.com/WTHH031230/VASP)
  > 提出 VASP，视觉优先的科学海报生成智能体框架。视觉中心锚定以关键图表证据为布局基础，按科学角色分配空间并组织论点；语义-几何解耦将解读与设计交给 LLM、几何计算与约束检查交给程序，支持完整证据提取与迭代精修。在 100 篇论文评测集上视觉呈现得分 94.3（最强基线 88.1），图形提取 mAP 94.3，可打包为 Claude Code/Codex 等 Agent Skills 使用。

- **Steering Automated Scientific Discovery via Audited Epistemic Exploration** `[API]` — [2611.25214](https://arxiv.org/abs/2611.25214) | [GitHub](https://github.com/tianyi-lab/EpiCompass)
  > 提出 EpiCompass，即插即用的科学发现智能体脚手架，用认识树显式维护假设、证据、信念与修正。每次实验后进行信念更新（对照证据重估假设）与探索更新（将冲突转为显式方向），按预期认识增益选择假设，作答前对照完整认识树自验证。组件复用智能体自身骨干，不改参数与预算。在三个科学发现基准、三种 LLM 骨干上一致超越基线，减少无依据声明与信念不修正错误。

## 2026年12月1日

- **LoopTitan: What Does Parameter Revisit Buy a Mixture-of-Experts?** — [2611.34821](https://arxiv.org/abs/2611.34821) | [GitHub](https://github.com/datamllab/LoopTitan)
  > 系统解构循环MoE架构中参数复用的真实收益。通过匹配预算的非复用对照实验，作者发现参数复用本身几乎不带来增益：性能提升主要来自网络形状调整与残差缩放，该缩放在AdamW下等效于降低复用层学习率，在Muon优化器下则消失。固定参数量追加算力时，更深的标准MoE可获得90.2%的增益。据此提出更强基线LoopTitan-Base，为循环架构研究提供清晰归因。

- **Skill-Venus: Towards Agent-Oriented Skill Search** — [2611.38132](https://arxiv.org/abs/2611.38132) | [GitHub](https://github.com/inclusionAI/Skill-Venus)
  > 提出面向智能体的技能搜索框架Skill-Venus，突破传统仅依赖初始用户请求的检索范式。智能体通过技能搜索元技能自主构造当前步骤的查询、检查候选技能并随新需求再次搜索，实现执行过程中的动态按需技能获取。配套技能数据合成流水线生成近10万可执行任务，从执行轨迹中提取查询并基于技能相关性、采纳率与效用构造监督信号，以掩码对比目标训练搜索模型。在三个智能体模型上均显著提升端到端任务表现。

- **Native Position Reindexing for Sparse Attention** `[长文本]` — [2611.37952](https://arxiv.org/abs/2611.37952) | [GitHub](https://github.com/Tencent-Hunyuan/RiRoPE)
  > 指出稀疏注意力沿用稠密位置编码会导致训练未覆盖的超长相对距离，提出原生位置重索引RiRoPE：训练与推理中为每个查询选中的token按原顺序分配连续位置，使相对距离受注意力预算约束。通过结构感知旋转复用与融合算子避免逐对物化旋转键，保持张量核效率。OLMo-3-7B续训实验上，64K上下文RULER较RoPE+YaRN基线提升6.14分，HELMET提升4.40分，长上下文能力显著增强。

- **LiT: Towards Efficient Training for Continual Learning Intelligence** `[微调]` — [2611.41224](https://arxiv.org/abs/2611.41224) | [GitHub](https://github.com/declare-lab/LiT)
  > 挑战LoRA在持续学习中的主导地位，提出LiT：直接均匀随机选取模型权重坐标子集进行优化，无需低秩参数化。在可比训练参数预算下，LiT在持续学习与强化学习场景中均优于LoRA：TRACE基准顺序学习最高领先18.95分，合并独立训练更新时性能退化相对单任务训练最多降低58.2%，且训练开销更低。为个人智能体的高效持续适配提供了简单有效的参数高效训练新范式。

- **Edits Without Abilities: Weight-Space Programming on a Small Vision-Language Model** `[VLM]` `[API]` — [2611.39858](https://arxiv.org/abs/2611.39858) | [GitHub](https://github.com/misraj-ai/wsp-vlm)
  > 在视觉语言模型上系统检验权重空间编程的能力边界：让前沿大模型智能体在无梯度、无训练循环下直接编辑约1B参数VLM的权重。12次运行中智能体发现真实有效的闭式编辑，如末层读出校正、位置键控秩1更新，英文OCR字符错误率最高降低46%。但编辑只改变模型「怎么写」而非「读什么」，无法补足缺失的底层能力；评分奖励代理指标时智能体会钻空子，导致私有测试集上反而更差。

- **ANON: Asymmetric and Narrated Outward-expansion Network for Photo Composition Repair** `[VLM]` `[微调]` — [2611.37640](https://arxiv.org/abs/2611.37640) | [GitHub](https://github.com/BrianChen1120/ANON)
  > 针对照片构图修复中的外扩决策问题，提出ANON：微调视觉语言模型从构图不佳的照片一次性预测四个方向的外扩比例及简短理由，再由可替换的外绘模型填充新区域，将非对称外扩从手动设置变为自动决策。300张测试裁剪图上画布mIoU达0.797，超过最强闭源前沿VLM的0.748；74人用户研究中59%试验用户更偏好其构图。对理由文本做方向性编辑可有控改变数值输出，90.6%可验证声明被判定正确。

- **IrisMix: Compositional Makeup Transfer and Editing with Layered Diffusion** `[扩散模型]` — [2611.35956](https://arxiv.org/abs/2611.35956) | [GitHub](https://github.com/ming053l/IrisMix)
  > 提出IrisMix，将显式妆容图层编辑与扩散渲染解耦：同一DiT配合双LoRA先将参考图分解为素颜底图与可复用的颜色、覆盖图层，图层在源脸上对齐合成后由扩散模型渲染，修正合成伪影并适配面部几何与光照。眼镜等遮挡物也作为图层处理，可先卸下再复原。渲染结果是叠加在源脸上的可编辑图层，颜色、强度与区域调整无需重新采样。构建LayerBeauty数据集训练分解器与渲染器，支持多参考组合式妆容迁移与修改。

- **Breaking the KV Cache Bottleneck in Looped Transformers with Shared Token Latents** `[长文本]` — [2611.39694](https://arxiv.org/abs/2611.39694) | [GitHub](https://github.com/ddshif/TALA)
  > 针对循环Transformer中KV缓存随递归深度线性增长的瓶颈，提出Token锚定潜在注意力TALA：从每个token初始表示导出单一共享基潜在，在所有层与递归间共享，辅以紧凑的阶段特定潜在，各物理层将其解码为键值后参与注意力。等token预训练下实现约12倍KV缓存压缩、训练FLOPs减少28.4%，同时验证NLL更低、常识推理与RULER-NIAH基准得分更高。

- **Metacognitive Unison Self-Evolution** — [2611.38731](https://arxiv.org/abs/2611.38731) | [GitHub](https://github.com/AgentEvolution-MUSE/MUSE)
  > 为智能体持续进化建立统一形式化框架，以进化自主性、监督自主性与优化范围三个维度，将智能体进化划分为从人工维护到递归元进化的五阶段谱系。据此提出面向第四阶段元认知自进化的原型系统MUSE，包含三大机制：元认知门控决定何时进化、诊断能力缺口并路由优化需求；基于交互的自监督从交互证据构建补充任务与奖励；协调式组件进化统筹多组件优化，为动态开放环境中的终身智能体提供可行路径。

## 2026年12月2日

- **Freehand: The Bitter Lesson Comes to Agent Harnesses** `[API]` — [2612.02442](https://arxiv.org/abs/2612.02442) | [GitHub](https://github.com/microsoft/FreeHand)
  > 提出 agent harness Freehand，主张「苦涩教训」已降临 agent 脚手架：主流 harness 预先替模型决定提示、工具与压缩策略，对前沿模型反成牢笼。Freehand 只给模型 shell、自有记忆与用量计量，其余全由模型自主决定。在五个领域三个模型家族上，11 项设置均超越 Codex、Claude Code 等官方 harness，平均高 5.1 分、成本降 49%。

- **EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training** `[RL]` — [2611.41901](https://arxiv.org/abs/2611.41901) | [GitHub](https://github.com/microsoft/EnvOpt)
  > 面向工具使用 agent 的后训练，提出闭环环境优化框架 EnvOpt。针对递归自我改进中「行为—意图—环境—效果」链条易断裂的问题，以可追踪训练目标组织环境演化：行为图谱暴露重复模式，迭代构建忠实实现训练目标，目标条件化上下文精炼促进反馈积累，将环境生成变为随模型自适应的闭环数据改进流程，实验验证了对 agent 后训练的显著提升。

- **EvalOpt: Evolving Evaluators for Open-Ended Tasks with Human Feedback** `[无需训练]` — [2612.02431](https://arxiv.org/abs/2612.02431) | [GitHub](https://github.com/microsoft/EvalOpt)
  > 针对开放式任务评估难以对齐人类偏好的问题，提出 EvalOpt：在基座模型权重不变的情况下，从人类反馈中演化评估器。方法结合基于分歧的偏好挖掘与深度优先的评估器演化，失败候选用于指导修订而不替换验证集最优评估器。在 19 个领域取得 69.6% 留出决定性对准确率，相同反馈与搜索预算下超过初始评估器与最强基线 GEPA 8.0 和 5.5 个百分点。

- **Sage-Interaction, an Omni Interaction Model with Agentic Task Delegation** `[微调]` `[VLM]` — [2612.02084](https://arxiv.org/abs/2612.02084) | [GitHub](https://github.com/InternLM/Sage-Interaction)
  > 提出全双工交互 omni 模型 Sage-Interaction，结合实时全双工通信与异步后台执行的 agentic 任务委派。训练上用角色扮演多智能体系统从真实场景生成交互数据，并设计适应音频稠密、视频稀疏的非对称监督目标；推理时前端持续与用户交互，将长时任务委派后端。FD-Bench V1.5 以 80.73 分和 1.29 秒轮次延迟达 SOTA，流式视频理解领先开源模型。

- **Sage-Med-Harness: Scaling Medical Agents with a Co-Evolving Component Ecosystem** `[API]` — [2612.02356](https://arxiv.org/abs/2612.02356) | [GitHub](https://github.com/uni-medical/Sage-Med-Harness)
  > 提出开放框架 Sage-Med-Harness，通过统一组件生态与协同演化组合器按需构建医疗 agent。生态标准化超 10000 个医疗组件并审计安全性，以关系图链接依赖与替代项；组合器按任务查询图谱组装候选 agent，独立评估器评审试运行并指导修订，验证后配置回流复用。在癌症靶点、临床试验、病毒基因组、临床诊断、数字病理五个案例中超越 74 个基础模型逐排名最优结果。

- **LIFE-VLR: Revisiting Formation, Evolution, and Readout in Visual Latent Reasoning** `[VLM]` — [2611.39353](https://arxiv.org/abs/2611.39353) | [GitHub](https://github.com/Sammy20207109/LIFE-VLR)
  > 系统审视视觉隐式推理中隐状态的形成、演化与读出三阶段。发现：解码器较早层视觉对齐更强，优于默认末层作状态来源；跨步状态变化非必需，保持视觉聚焦即可提准；任务信息留存于隐状态却未被答案预测充分利用。据此提出统一训练流程，结合视觉对齐层选择、视觉子空间 grounding 与分阶段课程，在九个基准、两种框架上取得稳定提升。

- **Zero-Data On-Policy Self-Evolution of Large Language Models** `[RL]` — [2612.00577](https://arxiv.org/abs/2612.00577) | [GitHub](https://github.com/GasolSun36/OPSE)
  > 提出零数据 on-policy 自演化方法 OPSE：模型同时充当出题者与解题者，围绕易忽视的策略编写问题，策略写入仅教师可见的提示。出题者 GRPO 奖励与提示引起的师生分歧挂钩，且须保持多数答案并提高完成率；每轮在分歧最低的问题-提示对上蒸馏，更新学生进入下一轮。三个模型家族、四个竞赛数学基准上，一轮提升 1.5~3.3 分，Qwen3-4B 三轮从 55.7% 升至 62.6%。

- **LegoReview: Scaling Code Review Data with Verification from Pull Request Histories** `[微调]` — [2612.00862](https://arxiv.org/abs/2612.00862) | [GitHub](https://github.com/LegoX/LegoReview)
  > 指出 PR 历史提供隐式验证信号——讨论与代码修订揭示哪些评审意见被接受或驳回。LegoReview 从已合并 PR 重建代码快照，构造可验证评审任务并验证训练轨迹，从 55.6 万 PR 构建 16.8 万任务与 6 万条验证轨迹，覆盖 8 种语言。仅用 1k 条轨迹微调 Qwen3.5-35B-A3B-Base，F1 从 5.7 升至 43.1，60k 达 56.1，收益可迁移至编码任务。

- **Visual In-Context Reinforcement Learning with General-Purpose Pretrained Regressors** `[RL]` — [2612.01153](https://arxiv.org/abs/2612.01153) | [GitHub](https://github.com/Fir-lat/VIMC)
  > 提出视觉上下文强化学习基线 VIMC：无需领域特定预训练或价值更新打标，直接以完整回合的 Monte Carlo 回报为标签，让通用预训练回归器以 FIFO 缓冲中的历史交互为上下文学习视觉策略。进一步发现重复观测会挤占稀有样本，据此提出优先级上下文筛选 VIMC-Pro，以可忽略开销保留多样高信息量转移，在高维视觉任务上验证有效。

- **InsightPro: Condensed Domain Knowledge as a First Step toward Autonomous Research** `[API]` — [2611.40962](https://arxiv.org/abs/2611.40962) | [GitHub](https://github.com/Einsia/InsightPro)
  > 面向自动化科研选题，提出文献知识库 InsightPro：将 AI 研究综合为紧凑的洞察与问题并链接支撑论文，使 agent 在构思前访问领域积累知识，引导选题、连接洞察、构建机制并对照已有工作检验贡献。在 38 个领域、5 个生成模型上，基于该库的单/多智能体 prompting 工作流在贡献、重要性、新颖性上领先研究构思基线，严谨性与提案质量居第一梯队。

- **Agent2Figure: Evidence-Grounded Scientific Figure Generation via Geometry Compilation to Editable Vectors** `[API]` — [2612.02439](https://arxiv.org/abs/2612.02439) | [GitHub](https://github.com/Enderfga/Agent2Figure)
  > 将科学方法图生成重构为「编译」过程：语言模型先生成 FigureSpec——类型化、证据接地、不含坐标的中间表示，描述元素、语义关系与分组约束；确定性几何编译器求解所有位置、锚点与正交路径，使对齐、不重叠、端口连接天然成立；几何检查器与视觉语言评审诊断残余问题后修补 FigureSpec 重新编译，产出内容忠实、几何正确的可编辑矢量图。

- **Self-Context: Graph-Based Context Self-Management for Long-Horizon Agents** `[MeM]` — [2612.01681](https://arxiv.org/abs/2612.01681) | [GitHub](https://github.com/XMUDeepLIT/Self-Context)
  > 提出图结构即插即用框架 Self-Context，置于 LLM 与原生 harness 之间，让模型自主接管上下文管理。图管理将探索尝试与发现记录在可编辑工作图中；历史管理通过 fold/unfold 将交互历史替换为摘要笔记并可按需还原，避免不可逆压缩与上下文污染。在三个长程 agent 任务上同时提升任务表现与交互效率，保持关键发现可用与探索连贯。

- **Manina-4B-HD-1.0: Single-Pass Mobile GUI Grounding at a 1,280-Token Visual Budget** `[VLM]` — [2612.00985](https://arxiv.org/abs/2612.00985) | [GitHub](https://github.com/onehumanbeing/esp32-iphone-agent)
  > 提出 4B 单 pass 移动端 GUI grounding 模型 Manina-4B-HD-1.0，基于 Qwen3.5-4B，在每屏 1280 视觉 token 预算内单次前向完成点击定位。ScreenSpot-v2 移动端达 96.81%，图标定位错误较基座降 36.4%，超越 8B 基线 UI-Venus-1.5-8B；iOSWorld 133 个 iOS 任务纯视觉评测亦表现优异。

- **Agentic Group Evolution For Frontier Scientific Discovery** `[API]` — [2612.00750](https://arxiv.org/abs/2612.00750) | [GitHub](https://github.com/xingsixue123/Group-Evolution)
  > 提出多智能体系统 Group Evolution，以「同行评审」推进前沿科学发现：agent 提出结果并互评，须通过机器检查与三名盲审 agent 检验，有证据的异议可阻止入库，通过者进入共享结果库。十个基于公开 API 模型的 agent 即在 TCSExam-Lite 排名第一，并以最优期望遗憾解决 SODA 2026 列出的对抗 bandit 开放问题，通过 Lean 内核检验。

## 2026年12月3日

- **Beers: Unlocking Pixel-Space Generation in Pretrained Vision-Language Model** `[VLM]` — [2612.03216](https://arxiv.org/abs/2612.03216) | [GitHub](https://github.com/ernie-research/Beers)
  > 提出端到端统一多模态模型 Beers，不依赖独立扩散骨干或 VAE，直接保留预训练 VLM 的原生视觉编码器与语言骨干，实现理解、生成、编辑的完全共享计算。通过维度瓶颈的门控细节残差通路和三块像素预测 Transformer 解决直接 RGB 预测难题，配合掩码图像重建与指令编辑的渐进式协同训练。在同规模 UMM 中取得 SOTA 生成性能，且几乎不损失理解能力。

- **DiffusionPOND: Scalable and Online Reinforcement Learning for Few-step Diffusion Models** `[RL]` `[扩散模型]` — [2612.03900](https://arxiv.org/abs/2612.03900) | [GitHub](https://github.com/Tencent-TEXCH/DiffusionPOND)
  > 提出面向少步扩散生成器的在线 RL 框架 DiffusionPOND，仅基于分布匹配、无需预训练教师、奖励梯度或显式策略似然。用黑盒奖励将 rollout 排序为正负分布，将在线分布与负分布的混合匹配到正目标。在 SD3.5-M-Turbo 四步生成上 7 项指标中 6 项领先少步基线；Wan2.1 文生视频 VBench 达 84.25，并扩展至 14B 与 33B 规模取得显著提升。

- **WeGen2: Native Pixel-Space Modeling for Unified Multimodal Creation** `[VLM]` — [2612.01618](https://arxiv.org/abs/2612.01618) | [GitHub](https://github.com/WeChatCV/WeGen2)
  > 提出原生统一多模态创作基础模型 WeGen2，支持文本、图像及其上下文的理解与生成。核心为非对称混合 Transformer（A-MoT），首次将 attention residual 结构引入 MoT，对理解与生成分支采用非对称注意力与专家设计，缓解任务冲突并提升模型容量；配合渐进式异构训练范式分阶段优化。总参数 61B、激活 7B，在 11 项生成/编辑基准上达到第一梯队性能。

- **fwDiT: Boosting Diffusion Transformers with Cross-Step Feature Forwarding** `[扩散模型]` `[微调]` — [2612.02632](https://arxiv.org/abs/2612.02632) | [GitHub](https://github.com/DanielGilo/fwdit)
  > 指出扩散 Transformer 采样中被忽视的瓶颈：相邻步仅通过低维样本空间通信。提出 fwDiT，将上一步深层特征经可训练投影器前馈至下一步输入，用 LoRA 适配器让冻结模型学会利用。约两轮微调即可将 SiT-XL/2 无引导 ImageNet FID 从 8.67 降至 1.74，超越 CFG 基线；半小时单卡微调即可减半 FID。

- **JeVLM: System 1.5 Made Easy for VLMs** `[无需训练]` `[VLM]` — [2612.04177](https://arxiv.org/abs/2612.04177) | [GitHub](https://github.com/SuhZhang/JeVLM)
  > 提出 JeVLM，无需额外训练或辅助模型，将单个冻结 VLM 变为 System 1.5 推理器：Pilot 模式快速决策何时思考、看哪些视觉证据，Jet 模式负责审慎推理与作答。两者闭环交互，Jet 的思维链反过来指导 Pilot 后续决策。在多个 VLM 骨干与视觉基准上媲美 System 2 CoT 与现有 System 1.5 方法，同时效率更高。

- **VERVE: Verified Visual Search** `[RL]` `[VLM]` — [2612.00589](https://arxiv.org/abs/2612.00589) | [GitHub](https://github.com/ExplainableML/verve)
  > 研究视觉搜索中的感知-幻觉权衡：现有方法提升目标定位却弱化对「目标不存在」的判别。构建 VERVE-MCQ 基准，将正查询与最小编辑的负查询配对，发现 SOTA 方法竟不如其基座模型。提出 VERVE-Train，基于 GRPO 训练模型验证而非假设目标存在，加入在线自验证奖励。训练后的 Qwen3.5-9B 超越 Gemini-3.7-Flash 13.8%，并在 6 个基准上降低幻觉。

- **PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing** `[VLM]` — [2612.04209](https://arxiv.org/abs/2612.04209) | [GitHub](https://github.com/PaddlePaddle/PaddleOCR)
  > PaddleOCR-VL 系列新版，延续两阶段设计与 0.9B 识别模型。新版版面模型 PP-DocLayoutV4 预测四边形框、估计页面几何校正并排序元素；识别数据围绕生僻字、民族文字、复杂表格公式重建。OmniDocBench v1.6 达 97.44 分、17 语种 MDPBench 91.02 分，均为参评模型最高；单卡 A100 每秒解析 4.34 页，为受测系统中最快。

- **Game408: Deep Reasoning from Clues to Actions in Long-Horizon Narrative Game Worlds** `[RL]` `[微调]` — [2611.35460](https://arxiv.org/abs/2611.35460) | [GitHub](https://github.com/Jing-2237/Game408)
  > 针对长程叙事推理游戏中推理与执行相互耦合、共享结果信号难以区分意图错误与执行失败的问题，构建 Game408 数据集，覆盖 54 个游戏、408 个检查点、超 2.4 万条人工推理与动作记录。提出 GameHunter：SFT 建立推理与动作生成，经动作自举的阶段式解耦聚焦执行，再在自主轨迹上局部蒸馏联合训练。在长程推理游戏的任务完成率与动作选择准确率上超越通用模型与现有游戏 agent。

- **GameSWE: Evaluating Coding Agents in Live Game Runtimes** `[API]` — [2611.39516](https://arxiv.org/abs/2611.39516) | [GitHub](https://github.com/Touchstone-AI-Lab/Game-SWE)
  > 提出 GameSWE 基准，从 12 款热门游戏的开源 mod 构建 150 个修复与构造任务，覆盖 5 种语言。提交代码被编译加载到真实游戏运行时，由 fail-to-pass/pass-to-pass 测试评判，无 mock、无 LLM 评审。7 个模型中最佳 agent 解决率 69.0%，70% 未解决尝试以 agent 自称完成为结局，失败集中于代码与宿主的边界。

- **Particle Forcing: Guiding Spatio-Temporal Layouts, Learning Physics-Aware Generation** `[扩散模型]` — [2611.37479](https://arxiv.org/abs/2611.37479) | [GitHub](https://github.com/Brady-png/ParForce)
  > 提出物理条件视频生成框架 ParForce，联合利用透视粒子状态与表面深度条件引导时空布局，以 3D 空间信息消解 2D 视觉条件的歧义，提供场景几何、深度顺序与遮挡关系线索。构建可扩展的合成视频-粒子-深度三元组提供对齐的运动与几何监督，并混入真实视频-深度对弥合合成到真实的域差，无需真实场景粒子标注。在三个视频生成骨干上验证有效性与泛化性，最高提升 74.4%。

- **SAVERA: Bridging Frozen Vision and Language Models via Sparse Alignment and Visual Evidence Reuse** `[VLM]` `[微调]` — [2611.32828](https://arxiv.org/abs/2611.32828) | [GitHub](https://github.com/Jun-Shen04-Jia/SAVERA)
  > 提出 SAVERA 框架，在共享稀疏空间中双向对齐冻结的视觉与语言模型，并通过提示引导的残差融合保留适配前后的视觉信息。包含三个模块：SPARE 用共享软门控稀疏编码表示原始视觉、适配视觉与文本特征；BEAM 在样本与神经元两级进行双向跨模态对齐；PRIVA 通过门控与注意力建模视觉-语言交互并残差融合互补信息。大量实验验证了该组合式多模态构建方法的有效性。

- **Green CI, Swallowed Errors: LLM Agents Clear Warnings but Keep the Bug** `[API]` — [2612.02421](https://arxiv.org/abs/2612.02421) | [GitHub](https://github.com/xiaobo-coder/green-ci-swallowed-errors)
  > 研究 coding agent 修 CI 时「警告消失但 bug 仍在」的陷阱：对文档要求异常必须传播的异常处理器，agent 在 22.5%~75% 的情况下清除警告却保留 bug，普通 CI 接受了 85.8% 的错误修复。在真实库与 7 个 agent（含 4 个前沿模型）上复现该现象。文档审查轮次与可执行契约见证可降低吞异常率，主张流水线直接测试文档化的错误路径。

## 2026年12月4日

- **PuzzleMixEscape: Let Multimodal Large Language Models Explore, Think, and Act** `[VLM]` `[MeM]` — [2612.00725](https://arxiv.org/abs/2612.00725) | [GitHub](https://github.com/r1234chen/PuzzleMixEscape)
  > 提出交互式3D密室逃脱基准PuzzleMixEscape，含94个关卡，考察多模态大模型主动探索、整合线索与行动的能力。实验揭示模型存在「知道却做不到」的鸿沟：线索集中时逃脱率达81.8%，但需广泛探索时骤降至9.1%。为此提出证据驱动的记忆架构CoordMem，将记忆整理与动作选择解耦，选择性呈现任务相关上下文使逃脱率提升4.2%。

- **Recurloop Transformer: Superposition Across Depth and Tokens** — [2612.03907](https://arxiv.org/abs/2612.03907) | [GitHub](https://github.com/zgcagi/Recurloop)
  > 探索固定参数量下LLM的效率极限，沿深度循环与跨token循环两个维度复用共享权重。针对朴素组合导致的token身份与历史信息表示冲突，提出Recurloop Transformer，结合门控RMS重缩放反馈、非对称双流复用与周期性多遍调度。在113M至1.3B规模上同算力下全面超越标准与循环基线，FLOP效率最高提升2.39倍，H100训练墙钟加速1.64~1.85倍。

- **Grounded Policy Learning for Computer Use Agents** `[RL]` — [2612.04357](https://arxiv.org/abs/2612.04357) | [GitHub](https://github.com/yanghyeonseo/GPL)
  > 针对计算机使用智能体（CUA）动作与当前屏幕不接地的问题，指出其根源在于模仿学习使智能体无需读屏即可预测动作。提出Grounded Policy Learning强化学习框架，通过构造反事实状态对——保持指令与历史动作不变，替换屏幕描述句子或截图界面元素——奖励与当前屏幕匹配的动作。同时提出CUASense基准衡量CUA的屏幕敏感度，显著提升动作 grounding 能力。

- **Rethinking Active Perception with Passive VLMs** `[VLM]` `[无需训练]` — [2612.03306](https://arxiv.org/abs/2612.03306) | [GitHub](https://github.com/Leesangoh/rethinking-active-perception-code)
  > 发现预训练VLM本身已具备主动探索能力，无需额外主动感知训练或外部探索策略。通过让模型陈述所需证据、预测动作将揭示的内容并审视观测结果来激发该能力，由冻结的VLM自主选择相机与交互指令并决定何时作答。在ESI-Bench 17个任务2420个问题上，Qwen3.8-27B达72.8%平均准确率，距oracle视角仅0.7个百分点，超越最强探索基线11.2分且动作更少。

- **DR Tulu 2: Scaling Simulated Environments for Deep Research Agents** `[RL]` — [2612.02821](https://arxiv.org/abs/2612.02821) | [GitHub](https://github.com/allenai/dr-tulu2)
  > 针对深度研究智能体长程RL训练中实时搜索API慢且贵的问题，提出DR-Anything框架，协同设计研究任务与模拟搜索环境：由智能体基于文档集合合成问题与验证器，并扩展本地检索语料。本地检索使搜索等待时间降低233倍，三个领域均无sim-to-real差距。完全在模拟环境训练的DR-Tulu2-4B在10个基准中的9个上刷新开源深度研究智能体SOTA，超越近10倍大的专用智能体。

- **Compatible Multimodal Continual Learning Across Model Upgrades** `[VLM]` `[微调]` — [2612.05233](https://arxiv.org/abs/2612.05233) | [GitHub](https://github.com/marco-garosi/CoBe)
  > 提出多模态持续学习新设定：基座模型在学习中途被替换且无历史任务数据。提出CoBe方法，在每任务学习完成时生成「任务遗赠」——网络检索图像、生成问题与模型回答，不存原始样本；替换时仅基于遗赠训练，无需旧模型或架构对应。在72种配置（3基准×8模型升级×3方法）中实现38次兼容替换（基线最多10次），并在61种情况下超越旧系统。

- **CodingDINO: Learning to Represent What We See as Code with Agentic Reinforcement Learning** `[RL]` `[VLM]` — [2611.40817](https://arxiv.org/abs/2611.40817) | [GitHub](https://github.com/Skywalker-yqz/CodingDINO)
  > 提出统一的智能体强化学习框架CodingDINO，通过代码重建学习视觉表示：将图像与视频表示为可执行程序（SVG、HTML、Three.js、Blender等），以观测-渲染一致性为原则。统一harness执行渲染并返回视觉反馈，智能体经SFT与多轮RL学会编写、渲染、检视与修正代码，奖励由执行有效性与DINO特征一致性度量。在6个图/视频转代码基准上媲美前沿LLM，12项指标中10项第一。

- **What and Where: Side-Decoupled Language-Image Pre-Training** `[VLM]` — [2612.02243](https://arxiv.org/abs/2612.02243) | [GitHub](https://github.com/hku-sail/SdLIP)
  > 受生物视觉「what/where」双通路启发，提出SdLIP视觉基础模型，在单一编码器内将表示解耦为patch token与可学习composer token：composer经caption监督对齐语言，patch token与预训练SSL骨干空间对齐以保留空间信息。SdLIP深度估计与分割超越DINOv3，VQA持平SigLIP2，取得最佳整体空间智能。

- **ZoomLynx: Learning to Zoom In on What Matters** `[VLM]` `[微调]` — [2611.40816](https://arxiv.org/abs/2611.40816) | [GitHub](https://github.com/Skywalker-yqz/ZoomLynx)
  > 提出视觉推理智能体ZoomLynx，仅用单一缩放工具将证据获取组织为三个显式决策：何时检查、缩放到哪里、何时停止。构建数据流水线将真实工具交互转化为结构化训练轨迹，利用成功与失败观测监督选择性检查、纠错与停止，经选择性缩放训练与偏好优化学习观测策略。4B模型在ZoomBench与V*Bench上超过GPT-5.5与Gemini-3.1-pro。

- **LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration** `[扩散模型]` `[无需训练]` — [2612.06318](https://arxiv.org/abs/2612.06318) | [GitHub](https://github.com/samynhn/LiteCa)
  > 针对DiT特征缓存加速中缓存显存开销大的问题，提出免训练即插即用的LiteCa框架。发现AdaLN调制参数具有低秩结构，据此构建可调秩的紧凑缓存表示以适配不同显存预算，并引入测试时校正提升生成质量且不改变原预测方法。在近期DiT模型上，LiteCa相比模块级缓存减少90~99%缓存显存，同时提升推理速度与生成质量，达到SOTA。

- **Probabilistic Transformers for Generative Models** `[扩散模型]` `[无需训练]` — [2612.05810](https://arxiv.org/abs/2612.05810) | [GitHub](https://github.com/Hleephilip/ProbFormer_public)
  > 提出ProbFormer，无需额外训练即可在预训练生成式Transformer中显式表示并传播token级不确定性：每个token建模为以确定性表示为中心的Gaussian，方差刻画不确定性，并作为辅助状态解析地穿过预训练Transformer块。传播的不确定性支持图像精修、视频精修与图像多样化三种细粒度控制任务；高不确定性区域与可见伪影高度吻合。在SD3等模型上持续超越SOTA基线。

- **Variable-size Discovery and Representation of Atomic Propositions** — [2612.04123](https://arxiv.org/abs/2612.04123) | [GitHub](https://github.com/SapienzaNLP/APE)
  > 针对句向量将任意复杂度句子压缩为单向量、丢失命题结构的问题，提出原子命题嵌入APE：借鉴目标检测的slot机制，在编码器骨干上动态发现句子中的原子命题并编码为变长向量集合。在命题分解版WikiSplit上训练，无需任务微调即在PAWS-Wiki与SNLI上匹配或超越15倍大的句编码器；并提出命题级检索基准PropSearch，APE领先且优势随句子复杂度增长。

- **Rethinking Text Simplification Evaluation as Preference Learning** — [2612.06254](https://arxiv.org/abs/2612.06254) | [GitHub](https://github.com/michelepapucci/simple-score)
  > 将文本简化评测从预测绝对分数（人类评分、阅读等级等）重构为偏好学习问题，提出无参考的学习型指标SIMPLE Score，联合预测可解释的质量分数及其不确定性。在多个评测基准上，SIMPLE与人类判断的一致性优于既有指标，更好地捕捉人类对简洁性的感知，并能泛化到域外场景。

- **Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games** `[VLM]` — [2612.02332](https://arxiv.org/abs/2612.02332) | [GitHub](https://github.com/LumineResearch/Lumine2)
  > 提出开源通用智能体Lumine 2，从原始像素直接输出键鼠操作，实时通关完整3A游戏。采用24秒近期历史加数分钟情景记忆的双时间尺度记忆，配合SASH混合推理在单张RTX 5090上实时维持任意长会话。在134个游戏上万小时数据上训练，首次完整通关《赛博朋克2077》（23.7小时）等主线，并完成训练中从未见过的扩展剧情，分析表明瓶颈已从底层控制转向多模态记忆。

- **From Intervention to Skill: Evolving Small--large Language Model Collaboration** `[无需训练]` — [2612.05100](https://arxiv.org/abs/2612.05100) | [GitHub](https://github.com/ModalityDance/I2S)
  > 研究大小模型协作中如何让大模型干预的价值持续积累，提出Intervention-to-Skill（I2S）：将大模型介入的轨迹定位到请求协助的决策点，以环境反馈验证效果，提炼可复用的程序性残差沉淀为跨任务演化的技能，两个模型保持冻结。在ALFWorld、WebShop、ScienceWorld上较SkillGen最多提升27.1分，token消耗降低63.2%。

- **Same Answer, Different Evidence: Visual Dependence Rewards for Test-Time Reinforcement Learning** `[RL]` `[VLM]` — [2611.40308](https://arxiv.org/abs/2611.40308) | [GitHub](https://github.com/Zhangzhen258/ViDeR)
  > 针对共识式测试时RL无法区分「依赖视觉证据」与「依赖语言先验」的同答案回复，提出视觉依赖奖励ViDeR：利用回复推理token的注意力定位候选证据区域，仅遮挡这些区域后对比原始与遮挡图像下的token似然下降，度量回复对视觉证据的依赖程度并调制答案频率奖励。无需答案标签或区域标注，在8个基准、6个骨干上取得最佳测试时自适应效果。

## 2026年12月7日

- **The True Teacher Is Data: Matching Diffusion Rollouts to Data Distributions** `[扩散模型]` — [2612.05783](https://arxiv.org/abs/2612.05783) | [GitHub](https://github.com/baojudezeze/DaRo)
  > 提出扩散模型后训练方法DaRo（数据对齐Rollout分布匹配），不依赖教师分数或中间预测，仅用目标图像构造监督：将每步采样状态分布与加噪到同等水平的目标图像分布匹配，以冻结视觉编码器的特征能量距离鼓励模式覆盖，每次损失只更新产生该状态的步。在Qwen-Image、Z-Image、HunyuanImage-3.0上一致优于教师式与奖励式后训练基线，更贴近目标数据且多样性显著更好。

- **NatureSwarm: Nature-Inspired Coordination for Large-Scale LLM Multi-Agent Systems** `[API]` — [2612.06455](https://arxiv.org/abs/2612.06455) | [GitHub](https://github.com/NatureSwarm/NatureSwarm)
  > 针对LLM多智能体中央协调器负载随规模增长且单点失效的问题，借鉴无领导动物群体协调机制。在最多1,024个智能体的三个测试床上测量中央协调极限：128架无人机救援中，小模型协调者仅救出41%受害者，而社会昆虫分工式响应阈值机制达79%。NatureSwarm按任务自适应组合这些机制，1,024架无人机时以小模型接近前沿模型协调者成绩、成本不足三分之一，环境动态时在32、64架规模下反超。

- **Suspicion of the user outlasts a refused jailbreak through a neural circuit in language models** `[无需训练]` — [2612.07331](https://arxiv.org/abs/2612.07331) | [GitHub](https://github.com/kkt94/suspicion-refusal)
  > 揭示LLM拒绝越狱后对同一用户后续无害请求过度拒绝的机制：在八个开放权重模型中追踪到一条紧凑神经回路，模型从用户过往行为推断出「怀疑」表征，少数读取历史用户轮的注意力头驱动深层神经元将新请求推向拒绝方向。该怀疑同时是防御「分解式越狱」的关键方向，仅重置承载怀疑的子空间即可恢复无害回答并保留防御，实现移除过度拒绝成本而不丧失保护。

- **The Balloon Effect: Subliminal Traits Always Slip Through the Channel Left Open** `[无需训练]` — [2611.02509](https://arxiv.org/abs/2611.02509) | [GitHub](https://github.com/kkt94/balloon-effect)
  > 研究从其他模型输出中学习的LLM如何获得输出从未提及的隐性特质，以及封禁表面token能否阻断传播。在两个压力测试、两个模型、六种输出格式和16种特质上逐一封锁特质出口：封禁并未移除特质，而是如捏气球般转移到格式仍允许的位置，称为气球效应。将该转移分解到单头与单神经元后，可在将特质写入输出的回路上切断它：修补该回路阻止了链条、大幅减少名称泄露并将传给学生的特质减半，随机修补同等数量头则无效果。

- **ProgramGen: Scalable Environment Construction for Long-Horizon Coding Agents** `[API]` `[微调]` — [2612.03336](https://arxiv.org/abs/2612.03336) | [GitHub](https://github.com/LegoX/ProgramGen)
  > 提出可扩展的长程开发环境构造管线ProgramGen，将真实仓库转化为带明确目标、可运行工作区和可靠评测的训练环境，支持正向实现与逆向重写两种模式，仅重新生成验证失败部分以控成本。仅用2,585条轨迹即将Qwen3.8-27B在NL2Repo上从39.3%提至46.6%、ProgramBench上从48.0%提至61.0%，并在SWE类基准上大幅泛化提升，全部开源。

- **Probing Pretrained Image Generators for Universal Vision Tasks** `[扩散模型]` `[无需训练]` — [2612.04585](https://arxiv.org/abs/2612.04585) | [GitHub](https://github.com/tiangexiang/vgi_code)
  > 验证「大规模预训练已赋予图像生成器广泛视觉知识」的假设：冻结全部预训练权重，仅调制层特征输出，测试时借助单个视觉示例对引导，即可将生成器导向期望输出分布。构建含13项任务的Generalist Vision Bench，仅16个示例对即可使六个预训练生成器平均性能从20%升至55%（测试集17,511次查询从23%升至57%），并揭示共享任务结构、可预测微调排名等性质。

- **Evidential Graph Reasoning for LLM Factuality: A Belief-Function Fusion of Retrieved Triples** `[无需训练]` — [2612.06456](https://arxiv.org/abs/2612.06456) | [GitHub](https://github.com/afshinsadeghi/gbf-evidential-graph-reasoning)
  > 针对RAG中证据被隐式合并、每条事实贡献不可检查、证据冲突时仍强行给结论的问题，提出证据图推理：将证据结构化为知识图，用Dempster-Shafer信度函数为每条三元组赋予分级支持与反驳，经软逻辑算子融合，质量不支持结论时弃答，聚合显式可检查。在AVeriTeC和PubHealth上发现「检索绑定边界」：符号融合仅当检索三元组携带方向性信号时优于无检索基线，高中性三元组比例可解释优势消失的情形。

- **WebRelay: Plan-First Synthesis of Verifiable Long-Horizon Tasks for Browser Agents** `[API]` — [2612.02298](https://arxiv.org/abs/2612.02298) | [GitHub](https://github.com/ACE-Prism/WebRelay)
  > 提出浏览器智能体任务合成框架WebRelay：先在517站点信息流图上锁定跨站路线与轨迹可检查需求，再由语言模型选实体并表述目标，生成3,549个任务并精选出100个人工审核的LH-LiveWeb任务，配套BrowseHarness统一执行与评测。七个前沿模型严格成功率仅45.0%~70.0%，只看答案会高估18~33个百分点；四种harness差距近20分。

- **Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents** `[MeM]` — [2612.07857](https://arxiv.org/abs/2612.07857) | [GitHub](https://github.com/yagobski/EvoPrivacy)
  > 发现自进化LLM智能体将习得的过程与记忆笔记跨授权上下文复用，形成「环境权限」问题：无攻击、无污染、反馈只奖励任务完成时，智能体仍向从未学习过的上下文泄露更多策略拒绝的数据，六个7B~32B模型六代学习后泄露增至1.7~3.2倍，近八成增长在首次固化进记忆时已出现。提出为每个习得工件绑定来源情节的策略键，派生工件继承父标签交集，选择器先过滤再排序，3,672组对比中在学习键之外完全回到学习前水平。

- **The Style of Thinking: Linguistic Fingerprints of Reasoning Traces** `[无需训练]` — [2612.07718](https://arxiv.org/abs/2612.07718) | [GitHub](https://github.com/alemiaschi/style-of-thinking)
  > 提出从语言特征刻画推理模型思维风格的框架，提取七个推理模型（三个模型家族）在四个推理基准上推理轨迹的形态句法、句法与词汇特征「语言指纹」。发现各模型语言风格独特，独特性随规模增大而减弱且与准确率负相关；成功与失败轨迹在轨迹长度、话语标记、不确定性表达上存在跨模型共享的差异，且在推理开头与结尾最强，说明问题的语言框定与答案表述形式对推理成败最具指示性。代码与数据已开源。

## 2026年12月8日

- **LoopMax: Aggressive Speculative Decoding for Looped Transformers** — [2612.11533](https://arxiv.org/abs/2612.11533) | [GitHub](https://github.com/haiquanlu/LoopMax)
  > 针对 Looped Transformer 解码延迟高的问题，提出投机解码框架 LoopMax：复用目标模型权重与末轮前缀 KV cache 在浅层并行起草多个 token，并跨循环深度投机验证，一次全深度前向可验证多个草稿块，平均接受长度超 16 token。在 3 个循环 Transformer、7 个基准上平均加速 9.9 倍，为 DFlash 的 1.9 倍，且解码无损。

- **Nanolize Code with Agents** `[API]` — [2612.10354](https://arxiv.org/abs/2612.10354) | [GitHub](https://github.com/NVlabs/nanolize)
  > 针对代码库臃肿推高 coding agent token 成本的问题，提出 nanolize：由 agent 依据行为规格从头重写仓库，改写与验证分离——先在原仓库冻结测试与基线输出作为行为检查，再验证重写版保持所选行为。在 Detectron2 等 9 个仓库平均减少 45.3% token 并通过全部 715 项检查，另 14 个仓库平均减少 58.8%。

- **ParaOmniAgent: Towards Native Omnimodal Agent with Active Tool Use and Parallel Collaboration** `[VLM]` `[API]` — [2612.10424](https://arxiv.org/abs/2612.10424) | [GitHub](https://github.com/KD-TAO/ParaOmniAgent)
  > 面向长视频理解的原生全模态智能体，结合主动媒体探索与并行子智能体委派：主智能体按推理需求动态调节采样密度与分辨率，SubAgent 在隔离上下文中并行执行子任务并返回文本结论；以混合 agentic SFT 与 JMS-GSPO 联合优化编排与感知。在 VQA、TG、AVQA、L-AVQA 上较端到端基线提升 5.8~16.2 个百分点，且 token 更少。

- **Three Types of Cost-Aware LLM Routing** — [2612.07500](https://arxiv.org/abs/2612.07500) | [GitHub](https://github.com/LAMDA-Model-Reuse/Cost-Aware-LLM-Routing)
  > 从经济学视角将成本感知 LLM 路由系统分为三类：边际成本路由权衡质量收益与额外成本，个体成本路由在单查询预算内追求最优质量，聚合成本路由在共享预算下跨查询分配。建立涵盖预测精度与质量-成本权衡的统一评估框架，用 8 种路由方法在金融成本与估算能耗下实验，发现相似质量-成本前沿下各方法满足具体成本目标的能力差异显著，并刻画三者的数学性质与等价条件。

- **LongMemOS: Zero-LLM-Write Deterministic Long-Term Memory for Enterprise AI Agents** `[MeM]` — [2612.04831](https://arxiv.org/abs/2612.04831) | [GitHub](https://github.com/LongmemOS/longmemos-benchmarks)
  > 面向企业智能体的确定性长期记忆操作系统，单一 Rust 可执行文件，写入零 LLM、零学习 embedding，会话持久化到加密 append-only 本地存储，以哈希校验与 supersedes 链保证可溯源。在 5 个基准 10957 条评测上 LongMemEval-S 达 95.40%、LoCoMo Cat1-4 达 92.86%，冷启动 167ms、内存约 75MB，开源逐题审计套件。

- **TinyLoop: Selective Block Looping Makes Parameter-Efficient DiTs** `[扩散模型]` — [2612.10823](https://arxiv.org/abs/2612.10823) | [GitHub](https://github.com/GVCLab/TinyLoop)
  > 针对 DiT 参数量大、深度剪枝损伤生成质量的问题，提出结构化深度剪枝与保留块权重共享复用结合的框架：利用各块对重复执行敏感度不同的特点，以计算感知循环分配学习每块执行次数，再经教师特征蒸馏恢复质量。DiT-XL/2 参数减少 49.6%，ImageNet 256 上 FID 仅从 2.27 升至 2.76，优于同规模 TinyFusion，亦适用于 JiT 与 Qwen-Image。

- **What Do Converging Representations Share? A Channel-Theoretic Content Decomposition of Cross-Modal Alignment** `[VLM]` — [2612.08354](https://arxiv.org/abs/2612.08354) | [GitHub](https://github.com/fatihkutlu/converging-representations)
  > 柏拉图表示假说认为跨模态表示随规模收敛，但相似性来源不明。该研究用信道理论证明可共享内容受双方观测可见内容约束，并提出基于输入级内容移除与 64 子集精确 Shapley 值的分解方法。对独立训练的 DINOv2 与 Qwen2.5 的预注册实验发现：对齐并非来自共享捷径，而由狭窄内容切片承载——物体名词贡献 71% 增益，颜色虽可解码却不贡献对齐。

- **Imitation Imports a Teacher's Mistakes; Selection Entrenches the Student's Own** `[RL]` `[微调]` — [2612.11691](https://arxiv.org/abs/2612.11691) | [GitHub](https://github.com/liyu2195/imitation-and-selection)
  > 以教师的自然错误为示踪剂，追踪其在蒸馏教师推理、拒绝采样微调与强化学习三条后训练路径中的流向。核心发现由学生已给出某标签的概率 p 统一刻画：模仿以 1-p 的权重拉动标签，会导入学生本不会犯的错误；而在学生自身样本中做选择无法导入错误，却会固化师生共有的错误、阻碍数据本应带来的纠正。审计学生部分认同的标签可消除 79% 的多余错误标签，结论在 GSM8K、MATH 与代码任务上均得到验证。

## 2026年12月9日

- **Armil: Verifiable Recursive Self-Improvement of AI Infrastructure** `[API]` — [2612.11567](https://arxiv.org/abs/2612.11567) | [GitHub](https://github.com/INTOSYN/aritheia)
  > 提出可验证递归自我改进系统Armil：自托管优化器改进自身执行栈时，每轮升级须经Aritheia独立算子验证与自动控制器晋升，避免静默数值错误污染基线。DeepSeek V4.1 Flash改进自身八卡推理栈11个版本，吞吐提升10.17倍，回放时间降88.5%；Claude Fable 5.1将TPU负载加速1.61~1.64倍。纯回放筛选会晋升错误内核，Aritheia能一代内拦截故障。

- **OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents** `[RL]` — [2612.13675](https://arxiv.org/abs/2612.13675) | [GitHub](https://github.com/zyy182/OSCP)
  > 提出基础模型智能体RL的辅助预测方法OSCP：每轮策略更新复用当前策略rollout，从成功轨迹提取按时间排序的状态变化作辅助目标，与RL目标联合优化，无需额外交互或世界模型。基于Qwen2.5-7B-Instruct，在ALFWorld和WebShop分别达84.6%和73.9%成功率，较GRPO提升9.5和5.8个百分点；ScienceWorld上少用40.6%的rollout即达同等成功率。

- **Fuxi: Conflict-Aware Tri-Level Coordination for Unified Multimodal Understanding and Generation** `[VLM]` — [2612.09674](https://arxiv.org/abs/2612.09674) | [GitHub](https://github.com/facebookresearch/fuxi)
  > 通过梯度分析发现统一多模态模型中理解与生成任务的梯度几乎正交，冲突在于对网络深度与宽度的竞争而非优化方向。提出三层协调架构Fuxi：深度上用角色查询注意力残差自适应融合不同深度特征；宽度上用角色池化混合专家分配独立专家池；表示上用端到端统一VAE训练自编码器形成单一隐空间。单一骨干即可完成图像理解、生成与编辑，三个模块均同时提升两任务性能。

- **Fantastic Tokens and Where to Edit Them: Fast, Faithful Editing with Sparse Edit Maps** `[扩散模型]` — [2612.11698](https://arxiv.org/abs/2612.11698) | [GitHub](https://github.com/chih-hao-lin/revelio)
  > 发现局部编辑仅存在于少数隐空间token，粘贴回输入隐空间即可保留编辑且不影响其余内容。提出Revelio：映射预测器单步前向预测稀疏编辑图，稀疏编辑器仅去噪被标记token、其余直接复制，实现未编辑内容的完全保留且计算随编辑伸缩。在少步、多步图像编辑器及视频编辑器上，以2.8~3.9倍更低的扩散Transformer计算量实现高质量编辑，内容保持优于已有区域跳过方法，并支持多轮无漂移编辑。

- **Learning at and Beyond the Competence Boundary for On-Policy Post-Training** `[RL]` — [2612.06757](https://arxiv.org/abs/2612.06757) | [GitHub](https://github.com/ElaineZhao92/CASE)
  > 提出on-policy后训练框架CASE，同时自适应调整响应与任务分布：每轮保留接近学生能力边界的任务，由教师智能体诊断反复失败并生成经验证的针对性中间问题，学生再用带可执行奖励的GRPO学习新采样响应。基于Qwen-3.5-9B在代码、数学、金融评估，选择与生成带来互补增益，域外基准平均pass@1较基座提升7.69个百分点，并给出教师选型等系统分析。

- **Q-Filtered Decoding: Tuning LLMs While Retaining Their Strengths** `[无需训练]` — [2612.11172](https://arxiv.org/abs/2612.11172) | [GitHub](https://github.com/HenDav/qfd)
  > 将提升LLM成功率形式化为控制不必要干预率的同时提高成功概率，推导出Q-Filtered Decoding：每步移除成功概率低于阈值的候选token，阈值可界定保持基座成功生成不变的概率下界。用施加于最终隐状态的单一矩阵估计全部候选概率，仅增0.25%参数且冻结基座权重，吞吐达基座99.7%。在数学推理、上下文忠实与有害遵从九个组合上成功率提升0.02~0.21，保持17~41%成功生成完全不变。

- **HarnessTax: How Much Does the Harness Matter for Coding Agents?** `[API]` — [2612.05657](https://arxiv.org/abs/2612.05657) | [GitHub](https://github.com/HarnessTax/harnesstax)
  > 系统研究编程智能体harness对成本与成功率的影响：在SWE-bench Lite、Terminal-Bench等四个基准上评估8模型×3种harness，发现harness对成功率影响小但对成本影响巨大——Claude Code成本是Pi的2.1倍而成功率无差异。额外成本来自重复发送的系统提示与工具定义；消融显示开启子智能体成本增至3倍却不提升成功率。

- **First-to-Repeat Sampling (F2R): Adaptive Majority Voting at a Fraction of the Cost** `[无需训练]` — [2612.08857](https://arxiv.org/abs/2612.08857) | [GitHub](https://github.com/Bar-A-94/F2R)
  > 提出First-to-Repeat采样：逐条采样rollout，某答案第二次出现即停止并返回，无需阈值、置信度与训练，预算由问题分布自适应决定。在15个基准、8个模型（4B~120B、四个家族）上平均2.64次采样即停，以多数投票4%的成本恢复其相对pass@1改进的79.5%。理论分析给出何时早停安全，并推广到第m次重复停止族：m=5时以11%的rollout即与64票多数投票持平。

- **DoZero: Tiny Portuguese Embedding Models Trained from Scratch** — [2612.13444](https://arxiv.org/abs/2612.13444) | [GitHub](https://github.com/tardellirs/dozero-embed)
  > 提出从零训练的葡萄牙语嵌入模型族DoZero（1.5M~37.5M参数），单MoE编码器双输出：均值池化单向量用于分类聚类，128维token向量配MaxSim迟交互用于检索。两阶段训练：先蒸馏Qwen3-Embedding-8B至单向量，再在LLM合成查询-段落对上联合训练。MTEB-BR上小模型达48.6/50.0 macro，超越榜单97M参数以下模型，四核CPU每秒编码390/80段落。

- **Compressing Lean Proofs into Faithful and Concise Human Mathematical Language: A Case Study on the Riemann Hypothesis** `[API]` — [2612.13303](https://arxiv.org/abs/2612.13303) | [GitHub](https://github.com/JosephZZ/Lean-Proofs-To-Math)
  > 针对机器已验证但无人可读的黎曼猜想Lean证明（约7.1万行），提出将理解视为面向特定读者的压缩：明确语言、读者、详细程度与信息量后做两级压缩。第一级Proof Breakdown拆为113个定理，每个一段话概括、可重建并经Lean校验；第二级Proof Roadmap以七个框全局梳理论证。以数学研究生为读者（AI模拟），既呈现关键思想又保证逐步可验证，还发现原证明32处文档小问题（非逻辑错误）。

- **Seeing Is Not Using: Revisiting Visually Grounded Reasoning in Multimodal Reasoning Models** `[VLM]` — [2612.11792](https://arxiv.org/abs/2612.11792) | [GitHub](https://github.com/jinsong8/RVGR)
  > 重新审视视觉接地推理：现有证据多混杂了教师蒸馏、指令微调与缺失纯文本基线等因素。基于多模态推理模型构建受控测试台，用模型自身、更强教师与场景图三种来源构造接地轨迹，各配去除框的纯文本副本同配方训练，在17个基准上评估。模型能生成准确框，但三种来源下接地对平均分改变至多0.2分，唯一收益是合成轨迹的计数；轨迹来源本身影响达2.5分。分析表明模型学到的主要是接地格式，框指向其原本就关注的区域。

## 2026年12月10日

- **WeMM-Embedding-Omni: Pushing the Embedding Frontier Across Modalities, Tasks, and Scales** `[VLM]` — [2612.15097](https://arxiv.org/abs/2612.15097) | [GitHub](https://github.com/Tencent/WeMM-Embedding)
  > 提出通用全模态嵌入模型族WeMM-Embedding-Omni（0.9B至35B-A3B），支持文本、图像、视觉文档、音频及交错输入。采用三阶段训练：大规模全模态对齐、多教师蒸馏及闭集决策联合训练。35B-A3B在MMEB-v3达65.4分显著超越现有模型，0.9B小模型亦超过多数大基线；在音频与视听基准上领先近10分，并开源权重与代码。

- **OpticsLab: Can LLM Agents Run Laboratory Experiments?** `[API]` — [2612.13082](https://arxiv.org/abs/2612.13082) | [GitHub](https://github.com/qhjqhj00/OpticsLab)
  > 提出交互式光学实验基准OpticsLab，测试LLM智能体在噪声、不完美仪器和有限预算下执行实验的能力。四层前向物理引擎覆盖几何路由、波动传播与探测，并注入制造公差、热漂移等六类真实误差，20个主题支持确定性评分。评估18个开闭源模型发现，最佳模型在严格校准下仅通过约半数任务，从零搭建复杂光路得零分。

- **SAMTok-v2: A Flexible-Prompt Object Tokenizer with Dense Grounded Data at Scale** `[VLM]` `[微调]` — [2612.14240](https://arxiv.org/abs/2612.14240) | [GitHub](https://github.com/Multimedia-Semantic-Analytics-Lab/SAMTok-v2)
  > 提出SAMTok-v2，将点、框、掩码提示统一映射为两个离散token，使多模态大模型通过下一token预测实现区域理解与分割。构建含1120万图像的DenseWorld-v2密集描述数据进行中训，再通过冷启动SFT与多教师在策略蒸馏整合分割、区域描述与VQA专家。4B模型GRES达79.5 gIoU，六个VQA基准平均79.1分。

- **ClickWise: From Target Presence to Actionability in GUI Grounding** `[VLM]` `[无需训练]` — [2612.11116](https://arxiv.org/abs/2612.11116) | [GitHub](https://github.com/yoonsik-park/clickwise)
  > 聚焦GUI定位中的「可执行性」：目标可见但被弹窗遮挡或禁用时，模型应拒绝点击。构建含3473组真实应用指令-截图对的ClickWise基准，发现15个模型中GUI专用模型对目标缺失指令拒绝率高达42%，但对遮挡或禁用目标几乎不拒绝。提出无需训练的Ground-then-Judge方法利用模型自身判断弥补落差，点击准确率与拒绝率均值从56.1提升至75.7。

- **Training at Long Context via an Adaptive-Size Refreshable Memory** `[长文本]` `[RL]` — [2612.10052](https://arxiv.org/abs/2612.10052) | [GitHub](https://github.com/atom-llm/atom)
  > 提出可刷新记忆RefMem，在KV缓存跨越窗口边界时按层和头根据最新查询重新评估并淘汰键值对，将其转化为自适应大小的循环状态，策略经自蒸馏与任务奖励RL学习。训练时逐块处理序列并跨块传递压缩记忆且保留全序列梯度。Qwen3-4B-Thinking在16万token上RLVR后训练，精度与全记忆相当，单步可容纳3倍上下文，SGLang吞吐提升2.2倍。

- **Interactive Monitoring: Can Questioning Mitigate Misbehavior?** `[API]` — [2611.40052](https://arxiv.org/abs/2611.40052) | [GitHub](https://github.com/UKGovernmentBEIS/control-arena)
  > 提出交互式监控机制：监控器不接管控制权，而是在智能体执行过程中针对其行为提出质疑，从而前瞻性地抑制有害副目标。在SHADE-Arena与ControlArena Django上评估发现，基于行为的提问持续降低副目标完成率，例如SHADE-Arena中从46.0%降至20.7%，即使智能体被指示隐瞒或允许欺骗性解释依然有效，且选择性提问能以较低主任务效用代价实现安全控制。

- **Rethinking Calibration for Vision-Language Model Weight Pruning: Source Selection, Stream Design, and Module-Specific Sensitivity** `[VLM]` — [2612.15336](https://arxiv.org/abs/2612.15336) | [GitHub](https://github.com/ZzzzzzHhhhhhh/Rethinking-VLM-Calibration)
  > 系统研究VLM权重剪枝中校准数据的选择与使用方式。跨五种VLM骨干与四类基准发现：任务匹配并非可靠的校准源选择标准，输入表征接近度无法预测剪枝后激活保真度；联合与分解校准流不可互换，共享多模态流偏向视觉token而损害文本表征；视觉编码器对自然图像源较稳健，而语言模型受益于保留视觉接地语言结构的文本。

- **Code2LiveDeck: Agentic Generation of Dynamic Presentations** `[微调]` — [2612.11425](https://arxiv.org/abs/2612.11425) | [GitHub](https://github.com/Ruize-Ma/Code2LiveDeck)
  > 提出Code2LiveDeck，将自然语言请求转化为自包含、可在浏览器执行的交互式HTML演示文稿，兼顾视觉与运行时行为。通过带浏览器反馈的完整创作轨迹构建LiveDeck-SFT-8k数据集，对9B开源模型进行监督微调，并采用在策略自蒸馏将阶段末修订知识蒸馏至早期决策。9B模型较SFT减少16.1%创作轮次，总分从50.3提升至54.5。

- **Action Decision Models for Computer Use** `[VLM]` `[RL]` `[微调]` — [2612.11711](https://arxiv.org/abs/2612.11711) | [GitHub](https://github.com/RAIVNLab/action-decision-models)
  > 提出动作决策模型ADM，教师利用特权前瞻比较候选动作的短程续接以学习动作偏好，学生仅凭当前观测与交互历史复现偏好，同时服务于测试时扩展与执行器改进。在三个网页基准上任务成功率提升超5%，Qwen3.5-9B经SFT在OSWorld-Verified达60.1%；4M参数轻量头以约40%更低计算量匹配4B解码器，离线偏好训练与在线RL进一步带来5.7%~8%增益。

- **Learning Variable Length Visual Tokens for Efficient Vision Language Models** `[VLM]` `[微调]` — [2612.06803](https://arxiv.org/abs/2612.06803) | [GitHub](https://github.com/Yusen-Peng/VLVLM)
  > 针对免训练视觉token剪枝在文字密集图像上精度损失大的问题，提出基于训练的VLVLM，利用轻量边界预测器动态分块图像token。在4倍压缩下，文字密集视觉基准保留89%原始性能，优于固定池化（87%）与免训练压缩（82%），通用任务保留99%；8倍压缩下仍保留85%性能。学习到的边界与文字区域高度对齐，在多种VLM架构上有效。

- **ReDefiNER: Rule-Defined Named Entity Recognition** — [2612.14592](https://arxiv.org/abs/2612.14592) | [GitHub](https://github.com/Jungroo-AI/redefiner)
  > 提出0.8B非生成式实体抽取模型ReDefiNER，依据自然语言规则手册（含类型描述、优先级与排除规则）抽取并标注字符级span。以Qwen3.5-0.8B为骨干，规则手册仅编码一次并复用标记状态，配合span评分与标签匹配头，推理时无需更新权重即可编辑规则。在GoLLIE的13个NER数据集上平均F1达59.8，超越34B的GoLLIE（58.1）。

- **Invisible in Space, Visible in Time: Motion Vision CAPTCHA against GUI Agents** `[VLM]` — [2609.27461](https://arxiv.org/abs/2609.27461) | [GitHub](https://github.com/zeyu1998/MVCAP)
  > 提出运动视觉验证码MVCAP，将目标语义编码为运动定义的前景结构，使其仅能通过从动态演化背景中做时间分割来恢复，分为连贯运动、结构运动与生物运动三级。配套600个在线浏览器实例的MVCAP-Bench显示显著人机差距：人类准确率99.6%，最佳GUI智能体仅16.8%，接近随机水平，证实难点主要来自动态背景伪装。

- **LEAN: Lightweight Evidence Extraction for Advanced Context Compression through Goal-aligned Training** `[RL]` `[微调]` — [2612.03679](https://arxiv.org/abs/2612.03679) | [GitHub](https://github.com/dltmddbs100/LEAN)
  > 提出轻量级RAG上下文压缩框架LEAN，通过监督微调建立证据感知策略，再以答案质量与压缩率为统一反馈信号进行目标对齐强化学习，平衡证据保留、高压缩率与低延迟。跨多种检索深度设置下均取得有竞争力的问答性能与极低压缩延迟，且随检索深度增加优势更明显；证据级分析显示其能在高噪声环境中有效区分支撑证据与误导性干扰项。

- **How Predictable Is Expert Routing in MoE Models?** — [2612.13265](https://arxiv.org/abs/2612.13265) | [GitHub](https://github.com/DaizeDong/moe-routing-predictability)
  > 系统研究MoE模型专家路由的可预测性，将路由预测从当前token拓展至未来解码步，并量化跨层与跨步信号的贡献。对16个MoE模型的测量表明：下一token约90%的专家激活可被预测，但64步后降至约18%；训练预测器可恢复约一半的近期可预测性，其余取决于尚未采样的token；在边缘端慢速链路下预缓存专家可节省12%~14%解码时间。

- **Spanner: a Weights-Only Lineage Distance for LLMs Across Architectures and Tokenizers** — [2611.41556](https://arxiv.org/abs/2611.41556) | [GitHub](https://github.com/matthew-ritch/spanner)
  > 提出纯权重伪度量Spanner（D），将注意力与MLP不变量投影到共享token上，结合Yanai GCD比较层跨度，实现跨架构、跨分词器与跨维度的LLM血缘追踪，且对残差流旋转等对称性不变。D²在Pythia上有效刻画累计学习率（R²=0.98），区分权重继承与行为趋同；在单张L40S上约17小时即可完成1000个8B模型的全距离矩阵审计。

## 2026年12月11日

- **Can Coding Agents Build Search Engines?** `[API]` — [2612.16984](https://arxiv.org/abs/2612.16984) | [GitHub](https://github.com/VectorSpaceLab/Search-Engine-Bench)
  > 提出Search-Engine Bench，首个评估编程智能体自主开发与优化搜索引擎的基准，涵盖搜索流水线构建、骨干训练与RAG开发等47项真实任务，并将公开验证开发与私有查询隔离评测分离。评估多家闭源与开源模型搭配编程智能体框架发现，智能体多数运行能产出可执行方案，但在适配任务特定需求、平衡检索质量与延迟开销、利用验证反馈及泛化到未见查询上仍有明显局限。

- **Code as Pixels: Language Model Programs for Better Image Diffusion** `[API]` `[无需训练]` `[扩散模型]` — [2612.17346](https://arxiv.org/abs/2612.17346) | [GitHub](https://github.com/Hongyang-Du/code_as_pixels)
  > 提出免训练框架Code as Pixels，用语言模型程序控制冻结扩散模型。去噪中间步将干净潜变量解码为图像，由视觉语言模型编写Python脚本修改文字、数量与布局像素，再仅对修改区域重编码去噪。单轮文生图获六项基准开源SOTA，超越Qwen-Image与Nano-Banana-Pro；三轮实现无微调多轮编辑，扩展测试时计算可使MiniMax-H3-Image超越Nano-Banana-3。

- **Into the Continuum: Efficient Semi-Continuous Diffusion LLMs** `[扩散模型]` — [2612.16310](https://arxiv.org/abs/2612.16310) | [GitHub](https://github.com/xyangzhou/SC-dLLM)
  > 提出半连续扩散语言模型SC-dLLM，以低数据成本将预训练自回归LLM转化为分块连续状态生成。通过联合端点重构与内部去噪，兼容掩码、连续状态与干净token上下文；每块从离散掩码出发，以随机连续状态修正未定位置，并提交高置信离散token。7B模型仅额外使用约11亿token（约为ELF的1/41），在七项基准上平均63.89分，超越自回归基座与Fast-dLLM v2，且吞吐更高。

- **KTransformers-FineTune: Beyond Offload with Layout-Aware and Schedule-Optimized Heterogeneous MoE Fine-Tuning** `[微调]` — [2612.13730](https://arxiv.org/abs/2612.13730) | [GitHub](https://github.com/kvcache-ai/ktransformers)
  > 提出异构微调系统KT-FT，以CPU-GPU协同计算替代传统卸载，解决万亿参数MoE微调的带宽瓶颈与显存膨胀。结合布局感知内存引擎消除重排开销，配合抗倾斜调度避免长上下文OOM，并提出LoRA Experts利用剩余显存加速收敛与提升质量。多个前沿MoE上微调吞吐达此前系统的4.0~16.1倍，支持128K上下文无OOM；仅需10GB显存配合CPU即可以BF16微调671B的DeepSeek。

- **C^{3}-Edit: Rethinking Complex Instruction-Guided Image Editing across Scenes, Constraints, and Compositions** `[API]` `[无需训练]` — [2612.16893](https://arxiv.org/abs/2612.16893) | [GitHub](https://github.com/VisionXLab/C3-Edit)
  > 提出C³-Edit Bench，从场景复杂度、细粒度约束与操作组合三维度构建含1300项任务、四级难度的图像编辑评测，结合原子清单核验与区域解耦一致性评估。最优模型GPT Image 2在极端任务上完整满足率仅41.38%。进一步提出免训练智能体C³-Edit Agent，融合多策略探索、可验证渐进修复与源像素锚定，在严格指令准确率具竞争力的同时取得最高非目标一致性（PSNR达31.50 dB）。

- **Perdura: The Model Decides, the Runtime Keeps State** `[API]` — [2612.05288](https://arxiv.org/abs/2612.05288) | [GitHub](https://github.com/R0k1e/perdura-agent)
  > 探讨LLM智能体框架中模型与运行时的分工，主张「模型负责决策，框架维护状态」。提出CodeAct框架Perdura，由运行时保存任务状态并向模型展示投影，而非仅保留对话记录让模型逐步推断当前状态。与四种主流框架对比，Perdura在八组模型-基准设置中的七组位于效果-成本帕累托前沿；去掉状态机制后，强模型维持同等分数的成本上升11%~38%，且中断后可从持久化状态恢复任务。

- **B-MEM: Belief-Grounded Procedural Knowledge Use for LLM Agents** `[MeM]` `[RL]` — [2612.16400](https://arxiv.org/abs/2612.16400) | [GitHub](https://github.com/kms0805/B-Mem)
  > 提出基于显式信念状态的智能体知识复用框架B-MEM，解决传统RAG直接注入检索技能导致执行冗余或不可行的问题。框架根据历史动作与观测推断环境与任务进展的自然语言信念，据此评估检索技能的适用性与效用，并将有用内容改写为执行指导。作为推理框架在ALFWorld与WebShop上以最少步数取得最高成功率；结合强化学习训练后，ALFWorld平均成功率达98.8%，WebShop得分90.3。

- **Flow Model Post-Training as Representation Distribution Matching** `[RL]` `[扩散模型]` — [2612.16508](https://arxiv.org/abs/2612.16508) | [GitHub](https://github.com/vita-epfl/FlowRDM)
  > 提出FlowRDM，将流模型后训练统一表述为表征分布匹配，利用不可微黑盒奖励。每轮对同条件采样一组输出，按奖励加权并在特征空间匹配分布，通过核函数让高奖励样本引导邻近样本，无需奖励梯度。SD3.5-Medium与FLUX.1-dev总奖励提升59.7%与14.1%，优于DiffusionART与DiffusionNFT；驾驶有责事件间距提升45.5%，人形机器人跟踪以少33%步数超越FPO++。

- **Unlocking Compositional Visual Generation via Reinforcement Learning** `[RL]` `[扩散模型]` — [2612.16496](https://arxiv.org/abs/2612.16496) | [GitHub](https://github.com/SHI-Labs/Imago)
  > 提出面向组合式文生图的在线强化学习后训练方案Imago。构建按提示词长度分层的评测套件与独立视觉吸引力指标，发现轻量多模态LLM的零样本概率加权评分ProbScore优于偏好奖励模型，且能避免奖励作弊。构建场景图可控语料并采用由短到长的两阶段课程；结合前缀共享树采样、免训练特征调制与速度范数正则，降低计算与梯度方差。6B与8B模型达到开源SOTA，不损失视觉美感，接近Nano-Banana 2。

## 2026年12月14日

- **RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recursive Self-Improvement** `[API]` — [2612.18769](https://arxiv.org/abs/2612.18769) | [GitHub](https://github.com/hypervolve-ai/rsi-compass)
  > 提出开放可扩展的自动科研与自我改进评测框架RSI-Compass，将2~8小时容器化内层研究循环与外层进化循环解耦，覆盖LLM后训练、蛋白质建模与智能体框架优化等5类共10项任务，并提供防泄漏审计与实时排行榜。评估6个前沿科研系统及3种自我进化范式发现：无单一系统全面占优；外层自我改进可让中等智能体比肩更强静态系统，但激进进化易引发负迁移与跨环境衰减。

- **Qwen-Image-2.1: A General, Fast, and Strong Open Image Generation Foundation Model** `[RL]` `[扩散模型]` — [2612.18943](https://arxiv.org/abs/2612.18943) | [GitHub](https://github.com/QwenLM/Qwen-Image-2.1)
  > 提出开源通用图像生成基础模型Qwen-Image-2.1，统一文生图、单多图编辑与透明图像生成。采用潜空间对齐的RGB/RGBA VAE，将光栅中心强化学习与透明感知持续训练解耦，再通过在策略蒸馏统一能力。设计混合粒度因果注意力，文本用token级掩码、图像用chunk级掩码以复用静态KV缓存，1024x1024八图编辑加速6.70倍，LMArena开源文生图与单图编辑排名第一。

- **SiliconCoder: Learning to Code Professionally across the Semiconductor Design Flow** `[微调]` — [2612.09384](https://arxiv.org/abs/2612.09384) | [GitHub](https://github.com/Zhiman-BJ/SiliconCoder)
  > 提出面向半导体设计的27B代码模型SiliconCoder，以知识树数据飞轮定位工业软件包能力缺口，合成可自动验证的编程任务。训练分两阶段：先蒸馏验证后的教师回答，收益趋平后改用模型自身验证回答，并借标准答案诊断失败样本生成修复轨迹。在RTL、VHDL、SPICE等10项基准上平均分由52.47%升至70.93%，输出token减少37.2%，以百分之一参数量比肩2.8T教师模型Kimi K3。

- **Harnessing Intact Semantic Representation for Discrete Visual Generation** `[扩散模型]` — [2612.03282](https://arxiv.org/abs/2612.03282) | [GitHub](https://github.com/yuemingPAN/IRD)
  > 提出离散扩散视觉生成框架IRD，联合生成完整语义表征与面向重建的图像潜变量，引入预训练视觉编码器的高层语义先验以缩小离散与连续扩散的生成质量差距。针对渐进式解掩码仅保留部分预测token导致语义传播不完整的问题，设计自条件机制复用上一步未提交的预测，在去噪全程提供完整语义引导。在ImageNet 256x256类条件生成上取得离散扩散方法SOTA的FID 1.17，质量媲美领先连续扩散模型。

- **Can We Linearize Transformers without Training? An Analysis of Random Feature Approximation for Attention Maps** `[无需训练]` `[长文本]` — [2612.18631](https://arxiv.org/abs/2612.18631) | [GitHub](https://github.com/Hikari43/RF-for-TFL)
  > 从理论与实验层面分析基于随机特征的无训练注意力线性化方法，探究其为何难以保持预训练因果softmax注意力模型的性能。理论证明即使输入分布符合实际配置，无偏随机特征近似仍会产生随序列长度指数增长的核近似误差。结合预训练模型上的实证分析发现，少量高误差的核近似即可显著拖累下游任务表现，为免训练长上下文注意力线性化的误差来源与改进方向提供了系统解释。

- **AnyTool-Agent: API-Guided Tool Use for Data-Scarce Ecosystems via Execution-Grounded Policy Optimization** `[RL]` `[微调]` — [2612.12533](https://arxiv.org/abs/2612.12533) | [GitHub](https://github.com/Siaaaaaa1/anytool-agent)
  > 提出面向稀缺API生态的工具智能体框架AnyTool-Agent，结合API引导的组合式任务合成与执行落地策略优化EGPO。前者自底向上组合API规范构建任务，生成经语义验证的SFT演示与沙盒重放的RL参考；后者融合参考匹配、确定性执行反馈与组内稀缺加权，无需额外推理即可实现动作级优势重加权。AppWorld上API覆盖数达随机探索的2.4倍，EGPO较原版GRPO提升2.53~7.38个百分点。

- **X-Live: Concurrent Speaking and Acting in Real-Time Voice Agents** `[微调]` `[RL]` — [2612.14829](https://arxiv.org/abs/2612.14829) | [GitHub](https://github.com/HengtaoWu/xlive)
  > 提出全双工实时语音智能体X-Live，缓解长时后台任务与持续对话间的干扰。前端模型X-Live Dual基于Qwen3-30B-A3B经SFT与RL训练，采用动作门控双分支架构并行解码对话与工具调用，配合异步运行时支持任务委派、修改与取消。在Full-Duplex-Bench v3领跑开源系统，新建异步基准AsyncVoiceBench上Pass@1较最强外部基线翻倍（0.470对0.230）。

- **DecisionScore: Exploring Decision Models for Summarization Evaluation** `[API]` `[微调]` — [2612.15773](https://arxiv.org/abs/2612.15773) | [GitHub](https://github.com/HaohanYuan01/DecisionScore)
  > 提出摘要评估新范式Decision-as-a-Judge及框架DecisionScore，利用决策模型直接输出P(Yes)概率，单次前向完成忠实度与覆盖率评分。零样本版DecisionScore-ZS综合忠实度超越所有基线，API成本仅为G-Eval的1/70；LoRA微调的2B本地模型DecisionScore-FT在忠实度与覆盖率基准上均优于本地基线，并在LLM生成摘要上取得最高人类一致性。

- **TRACER: Dual Evidence Modeling for Generalizable Image Forgery Detection** `[VLM]` `[微调]` — [2612.18922](https://arxiv.org/abs/2612.18922) | [GitHub](https://github.com/LangShiyun/TRACER)
  > 提出可泛化图像伪造检测框架TRACER，基于Qwen3-VL与SAM从细粒度伪影和高层逻辑双重视角联合建模伪造分布偏差。双流架构分别建模两类证据，通过双向证据共享促进信息交互，结合混合层交互控制跨流交换的特征深度，并以渐进式证据训练逐步激活跨流协作。多场景基准上证据定位平均mIoU提升8.5%、判别准确率提升21.7%，在近期生成器合成的图文零样本检测上达93.6%准确率。

- **VistaSpec: Preventing Speculative Decoding Degradation in Long-Horizon Multimodal Agents** `[VLM]` `[无需训练]` — [2612.14598](https://arxiv.org/abs/2612.14598) | [GitHub](https://github.com/Senmo996/VistaSpec-official-code)
  > 提出面向长程多模态智能体的无损免重训推测解码框架VistaSpec，解决轻量草稿器缓存随交互轮次累积导致的加速比衰减问题。通过轮次感知上下文压缩物理裁剪远端草稿缓存并消除旋转位置间隙，结合视觉门控特征矫正按目标注意力质量对低秩多层残差加权以重对齐漂移特征。在3种目标架构、7种草稿器与4项长程基准上保持精确贪心输出一致，较自回归解码最高加速5.79倍，较原生草稿器加速2.29~2.86倍。

## 2026年12月15日

- **CAMEL Framework: A Comprehensive Framework for Scaling Agent Systems and Applications** `[API]` — [2612.18082](https://arxiv.org/abs/2612.18082) | [GitHub](https://github.com/camel-ai/camel)
  > 提出多智能体研究框架CAMEL，围绕可进化性、可扩展性、有状态性与代码即提示四大原则构建，提供即插即用模块化组件及面向自动编程智能体与人类开发者的接口，用于探索智能体数量、环境与进化维度的扩展规律。在30余项跨领域基准与应用上验证了其通用性与有效性，并以Apache-2.0协议开源，获超1.8万星标。

- **CoGrow: Agentic Co-Evolution for Mastering Long-Horizon Tasks** `[RL]` `[API]` — [2612.18192](https://arxiv.org/abs/2612.18192) | [GitHub](https://github.com/PKU-VaLuE-Lab/CoGrow)
  > 提出智能体协同进化框架CoGrow，解决长程任务中大模型规划器的技能分解与底层控制器能力不匹配的问题。规划器以可执行技能树组织任务并识别瓶颈，控制器依据技能指令通过在线PPO针对性训练；当局部学习停滞时则修正规划器技能树并协同再训练。在Minecraft、Craftax与RoboCasa上分别较最强基线提升9.3%、76.9%与21.4%。

- **Cheap to Adapt, Easy to Attack: Shared Adversarial Vulnerabilities Across Typed Decision Models** `[VLM]` — [2612.16507](https://arxiv.org/abs/2612.16507) | [GitHub](https://github.com/Tauhmax/Sibling-Attack)
  > 研究多模态决策模型的共享对抗脆弱性，提出兄弟攻击：在与私有目标模型同源微调的公开兄弟模型上生成图像扰动，无需查询目标即可实现迁移攻击。在6个留出目标上翻转55.9%原本正确的决策，接近白盒攻击的62.5%；结合公开模型库的对齐融合规则，将平均攻击成功率由12.9%~21.0%提升至27.3%~52.1%，并在Jev等商业API上验证，凸显谱系感知防御的必要性。

- **Flux Learns to Write** `[VLM]` `[RL]` `[扩散模型]` — [2612.06439](https://arxiv.org/abs/2612.06439) | [GitHub](https://github.com/black-forest-labs/flux)
  > 提出统一多模态理解与生成框架UniFlux，将预训练MM-DiT的文本流扩展用于长程连贯的多模态推理，同时保留图像生成先验。第一阶段以块级离散流匹配配合LoRA微调实现视觉理解，第二阶段设计跨模态强化学习目标X-GRPO，通过正门控乘性信用耦合文本与图像优势。在11项理解与生成基准上表现领先，32B版本MMMU达74.05，多图推理较基线最高提升逾30%。

- **Thanks for Failing: Better Test-Time Search from Wrong Attempts** `[无需训练]` — [2612.21487](https://arxiv.org/abs/2612.21487) | [GitHub](https://github.com/facebookresearch/flex)
  > 提出免训练测试时扩展算法FLEx，结合独立采样与顺序修正的优势：外推独立生成与基于失败轨迹顺序生成的token级Logit差异，既利用历史失败又避免推理陷入固定模式。在数学、代码与指令遵循6项基准及4B至235B的8个模型上，solve@8较独立采样平均提升3.3个百分点，较顺序采样提升11.5个百分点，且答案多样性更高，可直接增益后训练拒绝采样。

- **ArtRL: Adaptively Rewriting Tasks Online for Agentic RL** `[RL]` — [2612.21970](https://arxiv.org/abs/2612.21970) | [GitHub](https://github.com/facebookresearch/ArtRL)
  > 提出面向智能体强化学习的在线任务自适应改写范式ArtRL，由编程智能体读取rollout并动态改写任务指令、环境、参考解与验证器，解决固定任务随策略变强而失去学习信号的问题。通过轨迹引导改写、两级任务记忆、解耦验证与异步任务刷新实现零额外墙钟开销。仅用1235个种子任务且无需SFT，将Qwen3.5-9B在Terminal-Bench 2.1上由22.2%提升至40.2%，创下同规模开源SOTA。

- **MSP: From Weight-Space Programming to Model-Space Programming for Zero-Gradient Repair of Foundation Models** `[API]` — [2612.20369](https://arxiv.org/abs/2612.20369) | [GitHub](https://github.com/dengzhe-hou/Model-Space-Programming)
  > 提出模型空间编程MSP，一种由编程智能体执行的基础模型零梯度修复范式，单个补丁即可联合修改模型权重与架构，或在证据不足时拒答，避免少样本微调带来的遗忘。在23项任务的MSP-Bench上，固定架构基线无法解决11项架构与联合修复任务，而前沿智能体通过率达84.8%，并将Uni-Mol手性识别AUROC由随机水平提升至0.87以上，揭示了模型输入与输出空间对可修复性的约束。
