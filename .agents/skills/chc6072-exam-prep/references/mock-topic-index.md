# CHC6072 模拟卷考点索引

题号来自 `2026mocktest.docx`。课件编号从每份 PPTX 的第一张起数。原始文件名见 [课程索引](course-index.md)。

| 题号 | 考点 | 课件定位与作答提示 |
| --- | --- | --- |
| 1 | 测试充分性准则（`test adequacy criterion`） | [第 2 讲第 12–13 张](lectures/lecture-02.md)。写出充分性的判断用途。题目问作用时，可列停止规则、设计规则和度量。 |
| 1 | 充分性准则的蕴含（`subsumption relationship`） | [第 3 讲第 25、34 张](lectures/lecture-03.md)。先写出「任意软件、任何满足 A 的测试都满足 B」，再举 branch coverage 蕴含 statement coverage。 |
| 1 | 软件过程模型（`software process model`） | [第 1 讲第 20–28 张](lectures/lecture-01.md)。用抽象和简化来定义，按题意给出两个模型。 |
| 1 | 结构测试（`structural testing`） | [第 3 讲第 5–7 张](lectures/lecture-03.md)。说明内部结构怎样指导用例和数据设计，以及如何用覆盖衡量充分性。 |
| 1 | 数据变异（`Data Mutation Testing`） | [第 7 讲第 6–15 张](lectures/lecture-07.md)。第 7 张图的八个编号框及反馈回路适用于完整流程题。 |
| 2 | 圈复杂度、Java 流图、分支覆盖（`cyclomatic complexity`, `flow graph`, `branch coverage`） | [第 3 讲第 14–18、23–24、29–32 张](lectures/lecture-03.md)。画入口、出口、计算节点和条件分支，列出 `e` 与 `n` 再代公式。用路径与边的对应表验证覆盖。 |
| 2 | 瀑布模型优缺点（`waterfall model`） | [第 1 讲第 22–23 张](lectures/lecture-01.md)。写组织和管理上的优点，以及回退成本与前期需求难以穷尽的问题。 |
| 3 | 软件测量（`measurement`） | [第 1 讲第 11、36–37 张](lectures/lecture-01.md) 提到度量与测量，[第 6 讲第 14–15 张](lectures/lecture-06.md) 有覆盖率量化例子。所给课件里未找到独立定义。通用答法可表述为根据明确规则给实体的属性赋值，再举一个软件属性的例子。若补充了测量讲义，以讲义表述为准。 |
| 3 | 简单路径、初等路径、循环（`simple path`, `elementary path`, `loop body`） | [第 3 讲第 20、26–28 张](lectures/lecture-03.md)。第 27 张是题中四幅图。试卷文字把出口统称为 `f`，各小图实际出口分别为 `e`、`d`、`e`、`f`。用实际图标签及有向边判断，并指出题文差异。 |
| 3 | 程序变异算子、等价变异体、变异分数（`mutation operator`, `equivalent mutant`, `mutation score`） | [第 5 讲第 8–11、14 张](lectures/lecture-05.md)。按每个输入逐列比较程序及变异体输出，判定杀死、存活、等价，再代入 `D / (M − E)`。 |
| 3 | `SumOfArray` 的 JUnit 测试 | [第 8 讲第 11–16 张](lectures/lecture-08.md)。第 14 张有同名测试骨架。用 JUnit 4.x，构造题目指定的数组，按题干方法名调用并断言预期值。 |
| 4 | 调用图（`call graph`） | [第 3 讲第 8 张](lectures/lecture-03.md)。节点表示方法，箭头由调用者指向被调用者。按题意仅纳入给出类内定义的方法。 |
| 4 | 测试用例及测试数据（`test case`, `test data`） | [第 2 讲第 6–8 张](lectures/lecture-02.md)。用例是抽象情境，数据把它具体化并给出预期输出或行为。用同一场景写成一对例子。 |
| 4 | 关系型软件质量模型（`relational model of software quality`） | [第 1 讲第 15–16 张](lectures/lecture-01.md)。写 positive、negative、neutral 三种关系以及各自的含义。 |
| 4 | 功能测试的目的（`functional testing`） | [第 2 讲第 15 张](lectures/lecture-02.md)。核实或确认系统或组件的功能正确性，说明相应的功能需求或功能规格依据。 |
