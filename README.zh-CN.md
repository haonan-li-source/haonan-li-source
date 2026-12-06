[English](README.md) | [简体中文](README.zh-CN.md)

# 李昊男

亚利桑那大学数据科学专业、首都经济贸易大学统计学专业本科生。我运用统计建模、机器学习与可复现工程方法，将复杂数据转化为可评估、可解释并能实际使用的决策依据。

- **亚利桑那大学：**数据科学理学学士，GPA **4.00/4.00**，**专业排名第一**
- **首都经济贸易大学：**统计学理学学士，GPA **4.27/5.00**，**专业排名第二**

[个人作品集](https://haonan-li-source.github.io/lihaonan.github.io/) · 邮箱：<span>haonanli27</span><span>@163.com</span>

**作品集概览：**10 项代表项目 · 4 段实习 · 1 篇已发表论文 · 1 项已公开专利申请

**荣誉与资质：**本科期间累计获得60余项荣誉与资质，包括11项国家级或国际级、6项省市级以及40余项校院级荣誉，涵盖学术竞赛、科研创新、领导力、志愿服务与体育。

## 代表性研究与项目

### 统计推断、实验与研究设计

围绕结构、依赖关系、不确定性、研究设计与实验有效性，构建可检验、可辩护的分析方案。

#### [DNA 甲基化贝叶斯结构学习](https://github.com/haonan-li-source/dna-methylation-bayesian-structure-learning)

检验 CpG 窗口每移动一个位点时局部依赖结构是否仍然稳定。基于 121 个 ENCODE 数据集，我对全部 25 种三节点 DAG 进行评分，并比较 461,271 对相邻窗口；BDeu 在两种统计口径下均得到最高一致率，按窗口对数量加权后为 89.35%。作为独立的理论分析，我将甲基化类别生灭模型扩展为八个有序状态，并在位置可交换假设下推导其平稳联合分布。该推导说明，仅凭类别转移动力学无法识别唯一的稀疏结构或因果方向。

#### [小样本 A/B 测试系统](https://github.com/haonan-li-source/small-sample-ab-testing-system)

面向小样本和冷启动实验，设计“自适应主分流 + 独立随机验证”的双流框架；以置信度收缩稳定稀疏估计，并通过历史先验迁移支持新实验，同时避免历史数据取代当期证据。我担任项目负责人和第一发明人，该发明专利申请已公开。

### 机器学习与预测分析

面向医疗与金融决策，完成机器学习模型的构建、验证、校准、比较与结果解释。

#### [慢病诊疗路径与急性事件风险建模](https://github.com/haonan-li-source/chronic-care-pathway-risk-modeling)

将 768 万条纵向就诊记录重构为 65,705 条疾病诊疗路径，并建立经过时间验证的急性事件风险模型。最终 LightGBM 的 PR-AUC 为 0.187，约为阳性率基线的 3.1 倍；风险最高的 10% 人群覆盖 33.7% 的急性事件。我在团队中担任项目负责人和首席数据分析师；项目获得 2026 ASA DataFest Best Insight Award 和全国大学生统计建模大赛北京赛区二等奖。

#### [个人信用违约风险建模](https://github.com/haonan-li-source/personal-credit-default-risk-modeling)

在约 15 万条借款人记录上，通过防止数据泄漏的预处理和统一独立测试集比较五类分类模型。随机森林取得最高 ROC-AUC（0.8391），LightGBM 的 F1 较逻辑回归提升 54%，并揭示识别违约者与误判低风险借款人之间的业务取舍。我作为独立研究者和唯一作者完成论文，成果发表于 *ITM Web of Conferences*。

### 决策分析与数据系统

将分析逻辑转化为面向真实使用场景的可复核数据系统与引导式工作流程。

#### [乡产 AI 操盘手](https://github.com/haonan-li-source/xiangchan-ai-operations-platform)

使用 Node.js 与 JavaScript 构建面向乡村经营者的网页运营平台，让一个人就能沿引导流程完成产品录入、渠道规划、内容生成、风险复核和成果导出。系统保留来源记录、字段置信度和人工确认，外部服务不可用时可切换到本地规则。我在五人团队中担任项目负责人和全栈开发者。项目获得“青创北京”2026 年“挑战杯”首都大学生创业计划竞赛“青智未来”专项赛一等奖。

[打开在线演示](https://fengsheng.onrender.com/)

#### [SafeTrace 资产安全平台](https://github.com/haonan-li-source/safetrace-asset-security-platform)

面向电动车、行李和高价值资产三类模拟安全场景的交互式决策原型，涵盖路线回放、电子围栏、事件日志、分级风险解释和响应建议。我在五人团队中负责技术方向，并参与产品规划、场景设计、规则逻辑、验证及最终材料。SafeTrace 作为北京市级大学生创新创业训练计划项目完成，获评优秀结项，并获得人民币 15,000 元校级创业项目资助。[体验模拟原型](https://haonan-li-source.github.io/lihaonan.github.io/demos/safetrace/)

## 精选课程项目

- **[金融新闻情绪与标普 500](https://github.com/haonan-li-source/sp500-news-sentiment)** — 团队毕业设计，我主要负责阈值、市场阶段和稳健性分析。次日涨跌预测的最佳平衡准确率为 51.4%，接近随机基准。[打开交互看板](https://haonan-li-source.github.io/lihaonan.github.io/demos/sp500-sentiment/)
- **[美国通胀与宏观因素分析](https://github.com/haonan-li-source/us-inflation-fred-analysis)** — 在可复现的 FRED 时间序列分析中发现，美国通胀具有持续性，WTI 油价增速在计入其他因素后仍与 CPI 通胀呈正相关。
- **[睡眠与生活方式的非参数分析](https://github.com/haonan-li-source/nonparametric-sleep-health)** — 两人合作项目。在 374 条记录中，睡眠时长和压力呈较强的负相关（Spearman ρ = −0.811）。
- **[图森 Yelp 评论情绪分析](https://github.com/haonan-li-source/tucson-yelp-sentiment-analysis)** — 两人合作课程项目，分析了 2,000 条评论，并从多次评论的用户中识别出四类匿名画像。

## 精选实习经历

- **[科研实习｜北京脑科学与类脑研究所](https://haonan-li-source.github.io/lihaonan.github.io/projects/internships/cibr/)** — 连接功能成像、三维显微图像与 EASI-FISH 测量，完成人工复核和 ROI–基因分析；修正后的点位识别与目视确认荧光信号约有 90%–95% 一致。
- **[投资研究与数据分析实习｜华能投资管理有限公司](https://haonan-li-source.github.io/lihaonan.github.io/projects/internships/huaneng/)** — 建立能源行业研究框架与覆盖 13 个地区的光伏供需面板，参与可追溯检索原型，并构建覆盖四个板块、31 个行业的 472 个 A 股 IPO 数据集。
- **[数据分析实习｜拓尔思信息技术有限公司](https://haonan-li-source.github.io/lihaonan.github.io/projects/internships/trs/)** — 使用 SQL 整合销售数据，独立搭建并核对 FineBI 仪表盘，覆盖约 137,900 件销量和 1,801 万元销售额。
- **[统计分析实习｜沈阳市大东区统计局](https://haonan-li-source.github.io/lihaonan.github.io/projects/internships/dadong/)** — 校验企业经营与固定资产投资记录，计算增长和贡献指标，并支持月度、季度预测及重点项目监测。

## 领导力与体育

**首都经济贸易大学统计与数据科学学院学生会执行主席（2024–2026）。** 统筹学生会团队与学术、文化、迎新活动，组织芳榳论坛等项目，累计覆盖近 1,000 名学生；协调学院参加“一二九”合唱比赛并获优胜奖；在乔治梅森大学、阿尔伯塔大学等高校来访时作为学生代表参与交流，分享学习与校园体验。

**体育经历。** 担任男子篮球队队长，带队获院系杯季军、创造队史最佳成绩，并入选校级全明星阵容；以 56 秒获 2024 年校运会男子 400 米亚军，成绩达到国家三级运动员标准；另获 2023 年新生运动会男子 400 米季军、2024 年校运会男子 1500 米第四名。

**主要方法：**贝叶斯网络、聚类、不平衡分类、概率校准、非参数推断、时间序列分析、实验设计、Bootstrap、SHAP。

**主要工具：**Python、R、SQL、JavaScript、C++、Linux、Docker、Node.js、NumPy、pandas、scikit-learn、LightGBM、SQLite、Haystack、Napari、Fiji、SPSS、FineBI、Excel。

**代表性资质：**初级数据分析师证书、全国市场调查与分析专业技能证书。
