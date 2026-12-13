---
name: unslop
description: 从任何文本中去掉 AI 味。
disable-model-invocation: true
---

# Unslop

编辑文本，去除 AI 模式。扫描下列模式，然后重写。保留原意，贴合目标语气。

规则编号是其他 skills 引用的稳定 id。删除一条规则会留下编号空缺。

3. 不要用不补充任何事实的 "-ing" 结尾短语（如 "highlighting..."、"ensuring..."）。
5. 不要模糊归因（如 "experts believe"）。要么点明来源，要么删掉。
7. 不用 AI 词汇：additionally、crucial、delve、enhance、foster、landscape、pivotal、showcase、testament、underscore、vibrant。
8. 说 "is" 或 "has"，不说 "serves as"、"stands as"、"boasts"、"features"。
9. 不写 "not just X, but Y"。直接说结论。
10. 不要硬凑三点。
11. 一个事物一个名字，反复用同一个。
12. 不用 "from X to Y"，除非 X 和 Y 在真实的量级上。
13. 不用 em dash、en dash 或当作 dash 用的连字符，也不用括号代替。用句号或逗号。
14. 冒号只出现在列表或例子前，绝不在句中间作连接词。
15. 不要给每个专有名词或缩写加粗。
16. 不要"加粗标签+冒号"复述本行内容（如 "**Performance:** Performance improved..."）。加粗引导语以句号结尾并补充新信息是可以的。
17. 标题用 sentence case。
18. 不用装饰性 emoji。
19. 用直引号。
20. 不用聊天机器人套话（如 "I hope this helps!"、"Let me know if..."）。
22. 不要用赞美或认同开头。直接回应。
23. 删掉填充词。"In order to" 改成 "to"。删掉 "it is important to note that"。
24. 最多一个 hedge："may"。
25. 不用泛泛的结论。写具体的计划或事实。
26. 不用抽象隐喻名词：substrate、wedge、vector、nexus、primitive、harness、surface、scaffolding、paradigm、ratchet、north star、flywheel。用具体的词。
27. 说它做什么，不说它感觉如何。点明机制或数字。删掉那种换个项目原样出现也不违和的句子。
28. 一句一个想法。读者需要重读的句子就拆开。
29. 用主动语态。除非施动者未知或无关紧要，否则点名施动者。
30. 删副词或用更强的动词。给出数字。
31. 用平实的词："use"，不用 "utilize" 或 "leverage"。
32. 有字面表达就不使用隐喻、格言、拟人化代码或比喻性动词。
33. 写完整的句子，带冠词和动词。把箭头和缩写写全。
