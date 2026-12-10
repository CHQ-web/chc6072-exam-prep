# 第 8 讲　软件测试自动化与 JUnit 4.x

原始课件为 `chc6072-lecture8_4 (1).pptx`，共 19 张幻灯片。

| 幻灯片 | 英文术语 | 中文检索词 | 课件要点 |
| --- | --- | --- | --- |
| 3–7 | Software test automation | 软件测试自动化 | 用工具与测试制品自动化测试活动，以改善成本、速度、重复性和质量。常见目标有用例生成、oracle 检查、支架和脚本生成、覆盖度量及报告。 |
| 8–10 | xUnit / fixture / test suite / test runner | xUnit／测试夹具／套件／运行器 | 测试方法用断言给出期望结果，相关方法组成测试套件，由运行器执行和汇报。Fixture 是测试需要建立和清理的对象或环境。 |
| 11–12 | JUnit 4.x / @Test | JUnit 4.x／测试方法 | 本讲以 JUnit 4.x 注解为准。可用 `import org.junit.Test`，测试方法用 `@Test public void`。`expected` 和 `timeout` 是课件列出的可选属性。 |
| 13–15 | @Before / @After / @Ignore | 每次测试前准备／每次测试后清理／跳过测试 | `@Before` 在每个测试前运行，`@After` 在每个测试后运行。第 14 张有 `ArithmeticsTest` 结构截图，包括 `sumOfArray` 测试方法骨架。`@Ignore` 标出不运行的测试。 |
| 16 | Assertion / assertEquals / assertSame | 断言／数值相等／引用同一对象 | 整数值断言用 `assertEquals(expected, actual)`，可静态导入 `org.junit.Assert.assertEquals`。`assertSame` 检查引用身份。浮点重载的最后一项是允许误差 delta。 |
| 17–19 | GUI-based regression testing / record and replay | 基于图形界面的回归测试／录制与回放 | 通过记录并回放测试脚本验证系统，课件以 Selenium 等为例。xUnit 主要以代码表达单元级测试，断言和覆盖度量承担不同职责。 |
