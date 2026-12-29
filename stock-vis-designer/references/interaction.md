# 交互（R25–R29）

> 作业知识模块：交互 ｜ 课程：第七章 交互（Yi 等七类交互意图、概览→过滤→细节、刷选联动、执行/评估鸿沟）
> 本文件含 R25、R26、R27、R28、R29（共 5 条）

### R25｜先概览 → 再过滤 → 后细节
条件：设计任何多视图页面的信息进入顺序
做法：首屏给整体概览（全市场/全行业），提供过滤或缩放入口，细节按需展开（点击下钻、tooltip）
理由：Shneiderman 信息寻优箴言——先看全貌、再缩小筛选、最后看个体，符合人从粗到细的认知顺序
出处：Shneiderman 1996, IEEE Software 13(2):20–21；Keim 2002, Information Visualization 1(1):19–31
自查：overviewFirst (model)

### R26｜至少一组刷选/时间轴联动
条件：页面上有 ≥2 个共享同一时间或维度的视图
做法：用 ECharts `connect` + dataZoom / brush 实现"一图刷选时间区间，其余图同步高亮"；本作业 4 个页面统一加入 connectGroupId='brushGroup'
理由：联动让跨视图比较成为"一次操作"而非反复肉眼对照，直接服务比较与相关任务
出处：Yi et al. 2007, INFOVIS 2007:113–120（交互分类）；Bostock & Heer 2009, INFOVIS 2009（ brushing 联动）
自查：brushing (model)

### R27｜覆盖 ≥3 类交互意图
条件：为一个角色页面设计交互清单
做法：从 Yi 七类意图（选择/探索/重新配置/编码/抽象/过滤/关联）中至少覆盖 3 类，例如 tooltip(选择)+缩放刷选(探索)+点击下钻(关联)
理由：只给一类交互的页面只能回答一种问题；多类意图覆盖才能支撑角色决策
出处：Yi, Kang, Stasko & Jacko 2007, "Toward a Deeper Understanding of Interaction in Information Visualization", INFOVIS 2007:113–120
自查：threeIntents (model)

### R28｜缩小执行鸿沟（给示例、可点）
条件：用户想做一个操作但不知道怎么表达/点哪里
做法：输入框给可点示例（如"这周哪个板块异动？"）、按钮语义清晰、首屏默认视图可点击下钻；不要只给空白输入框
理由：执行鸿沟=用户意图→系统可识别动作之间的差距；示例与可见可点元素把意图变成一次点击
出处：Hutchins, Hollan & Norman 1986（执行/评估鸿沟）；Yi et al. 2007, INFOVIS 2007
自查：execGap (model)

### R29｜缩小评估鸿沟（理由卡+精确值+来源）
条件：系统已出图，用户要判断"这张图对不对、能不能信"
做法：每张图下方给设计理由卡、tooltip 给精确数值、页脚给数据来源（真实出处）与来源明细、逐块获取时间见 data.json 的 sources；缺数据明确标注
理由：评估鸿沟=系统输出→用户能否正确理解之间的差距；精确值+理由+来源让用户能核验，而不是只能"感觉"
出处：Hutchins, Hollan & Norman 1986；本作业 SKILL.md 第九节（设计理由卡格式）
自查：evalGap (model)
