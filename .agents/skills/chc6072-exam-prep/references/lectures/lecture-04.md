# 第 4 讲　结构测试与数据流覆盖

原始课件为 `chc6072-lecture4_4 (4).pptx`，共 29 张幻灯片。

| 幻灯片 | 英文术语 | 中文检索词 | 课件要点 |
| --- | --- | --- | --- |
| 4–6 | Data flow testing / definition occurrence / use occurrence | 数据流测试／定义出现／使用出现 | 数据流测试检查程序如何处理数据。定义出现把值绑定给变量，use 读取变量已有的值。p-use 将值用于决定控制转移条件，c-use 将值用于计算或输出。 |
| 7–10 | Definition-clear path / reaching definition | 定义清晰路径／可达定义 | 从定义点到使用点的中间节点没有重新定义同一个变量，定义就可沿该路径到达使用。课件把 c-use 定位在节点，把 p-use 定位在相应的谓词转移边。另检查路径是否可行。 |
| 11–12 | Definition coverage / all-defs | 定义覆盖 | 对每个变量的每个定义，至少执行一条从该定义可行到达一次使用的子路径。使用可以是 p-use 或 c-use。 |
| 13–14 | Use coverage / all-uses | 使用覆盖 | 对每个定义及该定义能可行到达的每个使用，至少执行一条连接它们的定义清晰子路径。 |
| 15–16 | Definition-use path coverage / all-DU-paths | 定义—使用路径覆盖 | 对每个定义到其使用的可行定义清晰路径，若它无环或只含简单环，测试集中至少有一条完整路径包含该子路径。 |
| 18, 25–29 | Data flow subsumption | 数据流覆盖准则蕴含关系 | All DU paths 蕴含 all uses，all uses 蕴含 all definitions。讨论故障检测能力时保留课件给出的测试场景及其假设，不把蕴含当成无条件的效果保证。 |
| 19–23 | k-DU interaction chain / ordered context | k 阶定义使用交互链／有序上下文 | 交互链把变量定义沿其对后续定义的计算用途连接起来，覆盖准则要求覆盖指定长度以内的可行链。有序上下文追踪在指定使用点之前依次到达的多个变量定义。 |
