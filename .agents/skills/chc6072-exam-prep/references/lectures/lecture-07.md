# 第 7 讲　数据中心软件测试

原始课件为 `chc6072-lecture7_4 (2).pptx`，共 35 张幻灯片。

| 幻灯片 | 英文术语 | 中文检索词 | 课件要点 |
| --- | --- | --- | --- |
| 3–5 | Random testing / representative sampling / partition testing | 随机测试／代表性抽样／分区测试 | 代表性随机测试按使用中的输入分布抽样，可据此估计失效率。单次失效概率为 θ 时，n 次的期望失效次数为 nθ，可用 f/n 估计。在各子域抽 nᵢ 次时，合计期望为 Σ nᵢθᵢ。 |
| 6–7, 9–15 | Data mutation testing / process of data mutation testing | 数据变异测试／完整流程 | 变异种子测试的输入数据，并在同一被测软件上执行种子和变异用例。第 7 张流程图给出八个编号框及回路，见本讲流程详解。 |
| 9–11 | Seed test case / data mutation operator | 种子用例／数据变异算子 | 从已有用例出发，在适用位置应用算子。三角形例子中 IVP 和 DVP 将一个参数加一或减一，另有置零、换位及轮换。种子 (5,5,5) 的首参数加一得到 (6,5,5)。 |
| 12–13 | Dead or alive mutant test case | 数据变异用例的 killed/alive 判定 | 比较同一软件对种子用例和变异用例的观测。观测到差异则标 dead，否则标 alive。存活可能来自等价输入、观测不足或软件未正确分辨应产生差异的输入。 |
| 14–16 | Equivalent mutant score / EMS | 等价变异体比例 | EMS = EM / TM，其中 EM 是等价变异体数，TM 是全部变异体数。比例高代表算子可能生成过多等价结果，应检查和调整算子。这个量用于评价数据变异的有效性。 |
| 17–23 | Metamorphic testing / metamorphic relation / MR | 蜕变测试／蜕变关系 | 利用多次输入输出之间应成立的关系，生成后续输入并充当测试 oracle。违背有效关系可揭示错误，某组执行满足关系只说明该次检查通过。 |
| 26–29 | Mutational metamorphic testing | 变异蜕变测试 | 用数据变异算子从一个或多个种子生成追加输入，在同一程序上执行这些输入，然后检查得到的输出之间是否满足预定关系。 |
| 30–35 | Combinatorial testing / pairwise / k-way coverage | 组合测试／成对组合／k 路组合 | Pairwise 要求每对变量的每对可取值至少在一个用例中同时出现。k-way 将覆盖要求扩展到 k 个变量的取值组合。 |

## 数据变异完整流程

第 7 张的八个编号框适用于「describe the whole process」这类题。第 9–15 张的分节标题把执行与分类合为一节，并把分析与检查分段介绍。答题可按流程图写为下列步骤。

1. **Prepare seed test cases**。准备种子用例与可用的预期结果。
2. **Develop data mutation operators**。根据输入结构设计算子及其适用条件。
3. **Generate mutant test cases**。把算子应用到种子用例适用的位置，生成变异用例。
4. **Execute software on seeds and mutants**。在同一被测软件上运行两类用例并记录输出和可观察行为。
5. **Classify mutant test cases**。观测与相应种子不同则标 dead，相同则标 alive。
6. **Analyse test effectiveness**。分析存活原因和 EMS。等价比例高时修订算子，返回生成步骤。
7. **Analyse software correctness**。借助预期输出或预期的种子—变异关系检查正确性。确认错误后修订软件，再执行。
8. **Analyse test adequacy**。种子不足就补种子，变异用例不足就修订算子，两种情况都返回生成步骤。

分类后可以分别评价有效性、正确性和充分性。第 14 张的 `EMS = EM / TM` 与第 5 讲第 10 张的程序变异分数 `D / (M − E)` 对应不同问题。
