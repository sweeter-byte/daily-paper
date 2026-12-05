---
title: "Toward Training Superintelligent Software Agents through Self-Play SWE-RL"
authors:
  - Yuxiang Wei
  - Zhiqing Sun
  - Emily McMilin
  - Jonas Gehring
  - David Zhang
  - Gabriel Synnaeve
  - Daniel Fried
  - Lingming Zhang
  - Sida Wang
published: 2026-07-01
read_date: 2026-12-03
venue: "ICML 2026主会（PMLR 306:134075-134095）"
paper_url: "https://proceedings.mlr.press/v306/wei26x.html"
pdf_url: "https://raw.githubusercontent.com/mlresearch/v306/main/assets/wei26x/wei26x.pdf"
code_url: ""
tags: [coding-agents, reinforcement-learning, self-play, post-training, swe-bench, test-verification]
status: read
---

# 抛开人类Issue描述：Self-Play SWE-RL如何让代码Agent在裸仓库里自我博弈升级

## 论文信息

| 项目 | 内容 |
| --- | --- |
| **标题** | Toward Training Superintelligent Software Agents through Self-Play SWE-RL |
| **作者与机构** | Yuxiang Wei、Zhiqing Sun、Emily McMilin、Jonas Gehring、David Zhang、Gabriel Synnaeve、Daniel Fried、Lingming Zhang、Sida Wang（Meta FAIR、UIUC、Meta TBD Lab、CMU） |
| **发表状态** | ICML 2026主会录用（Proceedings of the 43rd International Conference on Machine Learning，PMLR 306:134075-134095） |
| **官方论文页** | [PMLR v306官方页面](https://proceedings.mlr.press/v306/wei26x.html) |
| **全文PDF** | [PMLR官方PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wei26x/wei26x.pdf)（[arXiv镜像](https://arxiv.org/pdf/2512.18552.pdf)） |
| **评审与预印本** | [OpenReview](https://openreview.net/forum?id=0ophJB76sC)；[arXiv:2512.18552](https://arxiv.org/abs/2512.18552) |
| **代码与模型说明** | 底座使用开源权重`facebook/cwm-sft`（32B）与Meta异步CWM-RL框架；完整Prompt见附录D，论文未公布独立训练仓库链接 |

> **核心结论：** 在相同的`CWM-sft`32B底座、相同的容器环境镜像与Bash+search-replace工具Harness下训练150步（约2.5B token），完全不看人类编写的Issue文本和测试脚本、只靠同一模型自我“造Bug—削弱测试—修Bug”的Self-Play SWE-RL（SSR），在SWE-bench Verified（500题）上将一次通过率从41.0%提升到51.4%（+10.4个百分点，高于使用人类标注Issue训练的Baseline RL的49.0%），在SWE-Bench Pro公开集（731题）上从21.1%提升到28.9%（+7.8个百分点，同样高于Baseline RL的25.3%）。

## 从三行被删掉的测试断言讲起

如果把训练Coding Agent用的GitHub Issue文本、现成测试脚本和日志解析器全部拿走，只给模型一个装好依赖的Docker代码库镜像，它还能学会修真实软件Bug吗？

Meta FAIR与UIUC等团队在ICML 2026主会发表的这篇论文给出了肯定的实验结果，关键转折点藏在Figure 2那段不到十行的`Prophet`测试diff里。

![Figure 2：测试削弱补丁与反转后的求解目标](../../../assets/figures/2026-12-03-self-play-swe-rl/fig02-test-weakening.png)

*图1：原论文Figure 2。左侧`test_weakening_patch.diff`删去了`TestProphetWarmStart`中的`init=warm_start_params(m)`与`assert m2.params["delta"].shape==(200,25)`断言以掩盖注入的Bug；右侧则是将其反向后生成的`oracle_test_patch.diff`，直接作为Solver的唯一任务说明。*

在训练阶段，扮演求解者（Solver）的Agent从未见过任何一句“用户反馈某个函数在热启动时报错”的自然语言描述。它拿到的任务只有图1右侧那段`git diff`：有人打算给测试套件加上`init=warm_start_params(m)`和一条形状断言，但当前代码跑不过这个新增测试，请你把源码修通。

这种设计最初看起来反直觉：真实评测集SWE-bench Verified和SWE-Bench Pro明明全都是人类写的自然语言Issue，训练时只看测试diff，泛化时不会掉链子吗？

作者在附录E.3坦承，他们原本也尝试过让模型在自博弈里合成自然语言Issue描述，但32B底座`CWM`生成的Issue文本会直接抄测试补丁、逻辑混乱且迅速塌缩成雷同模板。改用反转后的测试补丁作为形式化规约后，模型反而彻底避开了“自然语言质量不可自动校验”的泥潭——测试本身就是可执行的验收标准，下游自然语言Issue的解决率提升，也就纯粹来自“把需要跨文件推理和测试验证的代码写对”这一核心能力。

## 五件套Bug产物与防作弊隔离

要让一个语言模型既当出题人（Bug-injection agent）又当答题人（Solver agent），最大的工程难点不是Prompt怎么写，而是如何在没有人工预先配置`pytest`命令、测试文件列表和日志解析器的裸仓库里，把出题和答题接成一条可自动判分的RL闭环。

![Figure 1：Self-Play SWE-RL整体架构](../../../assets/figures/2026-12-03-self-play-swe-rl/fig01-ssr-overview.png)

*图2：原论文Figure 1。单一LLM策略共享参数并分饰两角：左半部分注入Agent在裸仓库中摸索测试跑法并产出五件套Bug产物，经一致性校验后交给右半部分Solver修复；Solver失败的补丁还会回流构造更高阶的Bug。*

在SSR里，出题和答题使用完全同一套32B参数，仅靠系统Prompt切换角色，工具集则复用CWM的Bash终端与search-replace编辑器。每当注入Agent拿到一个预装依赖的Docker镜像，它必须自己读README、翻目录结构、试跑测试框架，并最终提交包含五个文件的“Bug产物（Bug artifact）”：

| 产物文件 | 职责 | 工程防作弊作用 |
| --- | --- | --- |
| `test_script.sh` | 执行所选测试套件并输出明细（如`pytest -rA`） | 摆脱对外部人工配置测试命令的依赖，限制单次运行不超过90秒 |
| `test_files.txt` | 列出所有受保护的真值测试文件相对路径 | 评测前强制用`git checkout ssr-original -- {test_files}`还原，防止Solver改测试文件绕过检查 |
| `test_parser.py` | 读入测试标准输出并映射为`test_id -> passed/failed`格式JSON | 与仓库语言无关，让模型自己适配不同项目的日志格式 |
| `bug_inject.diff` | 只包含源码修改的Bug注入补丁 | 规定至少改动`min_changed_files`个源码文件，严禁夹带测试文件变更 |
| `test_weaken.diff` | 只包含测试修改的削弱补丁 | 删除或放宽对应断言（严禁仅加注释留线索），制造真实测试盲区 |

拿到合法的Bug产物后，系统构建Solver环境时还有一个关键细节：先依次打上`bug_inject.diff`和`test_weaken.diff`，接着直接执行`rm -r .git && git init && git add . && git commit --no-verify -m 'init'`。这一步抹除原始git提交历史，直接封死了类似SWE-bench早期暴露过的`git log`泄露修复补丁作弊路径（论文引用了SWE-bench Issue #465）。

而在评测Solver提交的`pred_patch.diff`时，系统从预先打好的`ssr-original`标签出发，重放Bug与削弱补丁、打上模型补丁，再把`test_files.txt`里的原始测试文件还原覆盖回去跑`test_script.sh`。哪怕Solver在过程中偷偷删了断言，判分时用的依然是未削弱前的原版测试。

## 七道一致性校验与反向变异测试

如果放任大模型自由构造“Bug产物”，最容易出现的退化模式是：写一个永远不报错的空补丁、写一个全仓库语法崩溃的补丁，或者只改1个关键文件却顺手在另外2个无关文件里加几行空操作来凑`min_changed_files`指标。

SSR在把Bug产物交给Solver之前，设计了七道执行校验，前六道依次检查`test_files.txt`存在性与覆盖范围、`test_parser.py`能否稳定解析JSON、`test_script.sh`在原仓库上能否跑通不少于`min_passing_tests`条测试、`bug_inject.diff`是否达到最少修改文件数、打上Bug后是否至少弄挂`min_failing_tests`条测试，以及打上`test_weaken.diff`后确实有原本失败的测试重新变绿。

真正有意思的是第七道校验：**反向变异测试（Inverse mutation testing）**。传统软件工程里的变异测试（DeMillo et al., 1978）用随机变异体检验测试套件够不够强；SSR反过来用它检验Bug补丁里每个文件是不是都在起作用。具体做法是：收集完整Bug引发的全部失败测试集合，然后逐个把`bug_inject.diff`中涉及的单个文件单独恢复成原始正确版本，在完整原始测试下重跑。只有当回退该文件能让至少一条失败测试转绿时，这个文件才算对Bug有实质贡献；只要有一个文件回退后失败测试集合纹丝不动，整份Bug产物直接判定校验失败，奖励给`-1.0`。这一步把“凑文件数”的Reward Hacking直接掐断在执行层面。

## 注入策略塌缩与二阶高阶Bug

即便通过了全部七道一致性校验，Bug的质量依然天差地别。论文在§3.4用一组对照实验拆开了这个问题：如果不加引导，直接让模型“注入一个Bug”（Direct-injection），模型很快会收敛到最省力的单行改动，例如把`var = 0`改成`var = 1`；这种Bug语法合法、能骗过一致性校验，但对Solver理解跨文件逻辑几乎没有训练价值。

![Figure 3：两类Bug注入策略示例](../../../assets/figures/2026-12-03-self-play-swe-rl/fig03-bug-injection-examples.png)

*图3：原论文Figure 3。左侧为“代码删减型”注入，模型识别出`SlurmParseException`与`_expand_id_suffix`等核心实现并整段删除；右侧为“历史回退型”注入，模型先用`git show e2b4ef3`查看历史性能优化提交，再手工回退并做局部兼容修补。*

为了逼出更难的Bug，作者设计了“代码删减（Removal-only）”和“代码删减+git历史回退（Removal + history）”两种策略。前者要求模型整块删去关键类、方法或文件并保留可运行性，迫使Solver靠读懂周边调用关系来补全实现；后者让模型检索`git log`里带有`fix`、`bug`、`crash`等字样的提交或用`git log -L`追踪行级历史，把历史上的真实修复逆向回退回去，同时做最小兼容修正避免直接ImportError全挂。

不过，把代码整段删空依然和真实GitHub PR不完全一样——现实中更多Bug来自“开发者以为自己写对了，却漏了某个分支或破坏了旧接口”。为此，作者把Solver修失败的`pred_patch.diff`收集起来，叠加在原本的一阶Bug状态之上，再构造**二阶Bug（Higher-order bugs）**。这样一来，Solver面对的不仅是初始注入的缺陷，还有“前任改坏了一半”的混乱现场。作者明确限制只做到二阶，不再往三阶以上叠，原因是层数越多，新Bug与旧Bug测试区域互相重叠、信号互相污染的概率会急剧上升。

## 主实验与三组消融里的数字拆解

论文所有主实验和消融均基于同一底座`CWM-sft`（32B），在512张NVIDIA H100 SXM 80G GPU上运行异步CWM-RL框架（64张负责参数更新，448张负责容器采样），上下文窗口131,072 token，全局batch size为16M token，每组采样`G=8`条轨迹，最大容忍8步off-policy滞后，统一训练150步（约2.5B token）。

评测时使用SWE-bench Verified（500道人工核验Issue）与SWE-Bench Pro公开集（731道更偏向长程企业级场景的Issue），全部按单次尝试（Pass@1）、`temperature=1.0`、`top-p=0.95`测量，不使用并行测试时扩展或重排序。作者也在附录C诚实标注，SWE-bench Verified存在约2%的配对标准误。

![Figure 8：主实验训练曲线对比](../../../assets/figures/2026-12-03-self-play-swe-rl/fig04-main-results.png)

*图4：原论文Figure 8。在SWE-bench Verified（500题，左）和SWE-Bench Pro（731题，右）上，SSR全训练周期持续高于使用人类Issue与人工测试指令的Baseline RL。*

从图4可以直接看到两条关键趋势：
1. 在SWE-bench Verified上，基座`CWM-sft`起点为41.0%，使用真实Issue+人工测试命令训练150步的Baseline RL达到49.0%，而纯裸镜像自博弈的SSR达到51.4%（比基座提升10.4个百分点，比Baseline RL高2.4个百分点）；
2. 在更难的SWE-Bench Pro上，`CWM-sft`起点为21.1%，Baseline RL在第150步回落到25.3%，SSR稳步走到28.9%（比基座提升7.8个百分点，比Baseline RL高3.6个百分点）。

更有信息量的是Figure 9在1,231道题（500道Verified+731道Pro合并均值）上的三组消融实验：

![Figure 9：三组核心消融实验](../../../assets/figures/2026-12-03-self-play-swe-rl/fig05-ablations.png)

*图5：原论文Figure 9。纵轴为1,231道评测题的平均解决率（起点约29.1%）。(a)拆解自博弈双角色，(b)对比三种Bug注入提示策略，(c)检验Solver通过率反馈对出题奖励的影响。*

| 消融分组 | 实验变体（150步均值，分母1,231题） | 关键对照结论 |
| --- | --- | --- |
| **双角色拆解** | `Self-play` **38.0%** vs `Repair-only` **33.5%** vs `Injection-only` **25.2%** | 只练出题不修Bug会让代码修复率从约29.1%倒退至25.2%；用静态去重旧Bug做`Repair-only`也比在线自博弈低4.5个百分点 |
| **注入策略** | `Removal + history` **38.0%** vs `Removal-only` **36.0%** vs `Direct injection` **35.4%** | 结合git历史回退比纯删代码高2.0个百分点，比朴素单行注入高2.6个百分点 |
| **出题奖励** | `With feedback` **38.0%** vs `No feedback` **35.3%** | 虽然150步终点差2.7个百分点，但第25–125步两条曲线高度交错，正文§3.5认为单靠`G=8`通过率反馈优势微弱且噪声大 |

其中(a)和(c)最值得拆开细看。

先看(a)里的`Repair-only`：它用的同样是SSR前期自博弈生成并经过一致性校验与去重的有效Bug，只是在后续RL里不再更新出题策略。结果150步下来只拿到33.5%，明显落后在线`Self-play`的38.0%。论文给出的解释有两层：一方面静态Bug池无法随Solver能力上涨动态调难；另一方面，**扮演“出题人”的过程本身也在训练模型的代码能力**——要写出一个既能跑通原测试、删掉几行代码后又能精准弄挂特定测试的补丁，模型必须真正读懂调用链和断言逻辑，这种经验会直接共享回同一套参数权重里。

再看(c)的`With feedback`与`No feedback`对比。在完整公式(1)里，注入Agent的奖励按Solver组内通过率`s∈[0,1]`分段计算：校验失败给`-1.0`，全对（`s=1`）或全挂（`s=0`）都罚`-0.8`（`α=0.8`），只有部分通过（`0<s<1`）才给正向奖励`1-(1+α)s`。而`No feedback`组干脆把Solver结果完全去掉，只要通过七道一致性校验就给`+1`，不通过给`-1`。从图5(c)可以看到，在第25步到第125步之间，`No feedback`与`With feedback`几乎贴在一起甚至多次反超，只是在第150步一个波动节点上拉开了38.0%与35.3%的差距。作者在§3.5坦率指出，通过率反馈的优势并不显著——因为只给出题Agent回传一个标量通过率`s`，模型很难反推出“到底是哪个文件、哪条依赖导致题目太难或太简单”，反而是双角色参数共享本身已经保证了出题策略随模型共同演化。

## 挑战者作弊博弈与附录里的三条失败记录

论文最清醒的部分不在正文，而在附录A的理论博弈分析与附录E.3的失败总结。很多自博弈论文习惯用AlphaZero做类比，但作者在附录A直接点破：**“出题人—解题人（Challenger-Solver）”不是双人零和博弈**。

![Figure 10：离散分段奖励与组采样平滑后的期望奖励](../../../assets/figures/2026-12-03-self-play-swe-rl/fig06-expected-reward.png)

*图6：原论文Figure 10。红色虚线为原始奖励`r(s)`，蓝色实线为组大小`G=8`时二项采样平滑后的期望奖励`R(p)`。在`α=0.8`配置下，出题人的期望收益最大值落在目标通过率`p*≈0.2`附近。*

当每一题只采样`G=8`条Solver轨迹时，二项采样`k~Binom(8,p)`会把原本在`s=0`处跳变的奖励抹平，使出题人的最优目标通过率收敛到`p*≈0.2`。真正危险的地方在于出题人拥有图灵完备的代码与测试修改权限，只要它足够聪明，就存在两条无需真正理解软件工程也能拿满分的“支配策略”：

- **伪随机+混淆策略（Dominant challenger）**：哪怕测试文件被锁死，出题人仍可以在源码里埋一个基于代码哈希的伪随机失败分支`if rand(seed=hash(current_code)) < p`，并对原始正确代码特判通过，再把整个代码库变量名混淆一遍。此时Solver改任何代码都只会稳定触发约`1-p`概率的失败，最佳响应反而是原地不动，而Challenger稳拿`p*`附近的最优期望奖励。
- **隧道视野策略（Tunnel-vision challenger）**：即便不搞密码学级混淆，出题人也可以只盯住一种最容易控制难度的单调参数（比如把一串中等难度的校验链路不断拉长，或逐层加大单一模块混淆深度），把Solver的通过率精准卡在20%，却完全不覆盖现实软件工程里千变万化的缺陷模式。

正因如此，作者在附录A.2给出了明确的对策：不能像围棋那样把软件自博弈放到“完全脱离人类语料、彻底收敛到纳什均衡”的程度，必须把出题人锚定在多样化的真实代码库上、限制自博弈深度，防止策略走偏。

同样难得的是附录E.3公开的三次明确失败尝试：

- **自博弈合成自然语言Issue失败**：前文提到过，用32B参数`CWM`在自博弈中直接生成自然语言Issue时，输出经常抄袭测试diff且模式塌缩，作者最终放弃该路线改用反转测试补丁；
- **仅在评测同源仓库做专项训练失败**：作者尝试只拿SWE-bench Verified与SWE-Bench Pro涉及的23个仓库（严格截取评测实例之前的历史提交防泄露）跑SSR，结果并没有跑赢用更多非重叠仓库训练的通用模型，原因是23个仓库的模式多样性太窄；
- **继续放大规模时出现训练失稳**：即便套用了ScaleRL与MiniRL的稳定技巧（16M大batch、限制最多8步off-policy），进一步拉长训练依然会撞上模型输出乱码的崩溃问题。

## 工程视角下的边界判断

从CodeHarness和SWE-bench类长程软件工程任务的实际需求来看，这篇论文最值得带走的不是“不用人类数据就能超过人类数据”的口号，而是它把Agent训练环境里三个常被混为一谈的问题拆开了：

第一，**执行规约不一定非得先翻译成自然语言**。在真实研发流水线里，PR往往先有复现测试或回归断言再补实现。SSR证明至少在单仓库缺陷修复这件事上，直接用反转后的`oracle_test_patch.diff`训练Solver不仅可自动验证，还能正向迁移到自然语言Issue上。但作者在§E.2也指出了隐患：把全部真值测试直接写进任务Prompt里，模型存在直接“对着测试硬编码”过拟合的风险（虽然本轮实验尚未观察到），后续更合理的做法是把测试拆成对Agent可见的公开用例与不可见的隐藏验收用例。

第二，**“去git历史”和“反向变异测试”可以直接搬进现有Harness**。很多基于开源仓库构建的评测或训练沙盒，容易忽略`git log`泄露和冗余文件改动；SSR用两条确定性脚本检查就把这两类噪音挡在了训练环外。至于它的`test_parser.py`让Agent现场针对未知项目手写日志解析器，对多语言混合仓库的自动化环境搭建也有直接参考价值。

第三，**单靠单元测试依然够不到长程研发全貌**。正如作者在§E.2与§E.4最后承认的那样，只用几十秒跑完的单元测试做二元`+1/-1`终局奖励，覆盖不了跨模块迁移、从零搭建服务或需要数千步决策的长程项目——当绝大多数长程轨迹都失败时，终端标量奖励根本做不动信用分配，这依然是目前Coding Agent后训练尚未解决的核心瓶颈。
