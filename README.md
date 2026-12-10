# jr-skills · 金融投资 Skill 库

> 把知名投资书籍与分析资料，蒸馏成 AI 可按需加载的结构化投资框架。

这个仓库存放的是**投资思想的可执行知识库**，不是书摘合集。每个 skill 都是一套完整的决策框架：核心心智模型 + 12 个主题章节 + 术语表 + 技法库 + 决策速查表。AI 在对话中按需读取对应章节回答，不把整本书塞进上下文，也不凭印象编造原话。

---

## 为什么要做成 skill

读书有三个天然损耗：**读完就忘、原文散落、网上语录张冠李戴**。这个库用统一的蒸馏流程解决这三点：

- **可检索**：按主题或章节号加载，问"杀逻辑"就读杀逻辑那一章，不翻全书
- **可执行**：每章带 Worked Example（实战推演）和决策勾选题，框架能直接落到具体标的
- **可溯源**：每个框架标注原话出处与年份；语料库全部带来源链接，引用可回查原文
- **可复现**：蒸馏流程固定（见文末方法论），新书按同样流程入库，格式一致

---

## 三个 Skill 总览

| Skill | 思想来源 | 赚什么钱 | 核心框架 | 什么时候用 |
|---|---|---|---|---|
| [`fengliu-investment`](./fengliu-investment/) | 冯柳（茅台03 / 高毅资产）访谈、内训、早期帖文 34 篇 | 逆向与赔率：价格回归 + 变化 | 弱者体系、下跌三分法、三状态×四类型买入矩阵、只做选择不做研究 | 判断个股该不该买/卖、抄底时站在最强空方逻辑验证、核实冯柳原话出处 |
| [`growth-investment`](./growth-investment/) | 费雪 / 戴维斯 / 林奇 / 中金 / 证监会投教 + 10 年 A 股实践，25 篇资料 | 戴维斯双击：业绩增长 + 估值扩张 | 渗透率 S 曲线、五维景气打分卡、财务验证五指标、PEG、卖出三档六信号 | 分析科技成长股、判断行业景气阶段、找龙头、成长股估值与退出 |
| [`hougaard-loser-wins`](./hougaard-loser-wins/) | 汤姆·霍加德《最懂输的人才能成为赢家》(Best Loser Wins) | 交易纪律：控制亏损、让利润奔跑 | 62% 胜率悖论、三大指令、翻转开关四规则、1% 止损、ATR 加仓、五步心理训练 | 诊断死扛/追涨/过早止盈、设计止损加仓规则、赔率测算、交易心理复盘 |

---

## 三个 Skill 怎么配合（重要）

它们不是三本可以互相替代的书，而是**三个不同的问题**：

```
拿到一只票
    │
    ├─ ① 该不该买、是不是好机会？   → fengliu-investment（价值判断/逆向）
    │                              → growth-investment（景气阶段/估值空间）
    │
    └─ ② 我打算怎么操作，行为对不对？ → hougaard-loser-wins（纪律/赔率/止损）
```

**边界警告**：霍加德那套讲的是**交易（零和博弈）**，价格止损、不止盈、快速反转；冯柳和景气成长讲的是**投资（长期正和）**，靠基本面证伪退出。两者混用是灾难——典型表现是"趋势进场被套后改口说自己是价值投资"，或者用价格止损砍掉一个逻辑完好的成长仓。

各 skill 内部已写明交叉引用和禁用边界，读取时会看到提示。

---

## 目录结构

```
jr-skills/
├── README.md                    ← 本文件
├── fengliu-investment/
│   ├── SKILL.md                 ← 入口：核心框架 + 章节索引
│   ├── chapters/                ← 12 个主题章节
│   ├── glossary.md              ← 术语表（带出处）
│   ├── patterns.md              ← 技法库（何时用/怎么做/代价）
│   └── cheatsheet.md            ← 决策速查 + 原话锚点
├── growth-investment/
│   └── （同上结构）
└── hougaard-loser-wins/
    └── （同上结构）
```

每个 skill 的 `SKILL.md` 是唯一入口，先看它再按需下钻章节。

---

## 安装

### 通用（Claude Code / Codex / Copilot CLI 等）

```bash
# 克隆到临时目录，再把三个 skill 放进标准 skills 目录
git clone https://github.com/zhing99-hash/jr-skills.git /tmp/jr-skills
cp -r /tmp/jr-skills/fengliu-investment ~/.agents/skills/
cp -r /tmp/jr-skills/hougaard-loser-wins ~/.agents/skills/
cp -r /tmp/jr-skills/growth-investment  ~/.agents/skills/
```

只要其中一个 skill，就只复制对应目录。

### WorkBuddy（Windows）

上述目录建好后，在 PowerShell 中做一次联动，让 WorkBuddy 也能发现：

```powershell
New-Item -ItemType Junction `
  -Path "$env:USERPROFILE\.workbuddy\skills\fengliu-investment" `
  -Target "$env:USERPROFILE\.agents\skills\fengliu-investment"
# 其余两个同理
```

---

## 怎么用

安装后重启会话，直接问：

| 问法 | 加载内容 |
|---|---|
| "冯柳怎么看杀逻辑" | `fengliu-investment` 下跌三分法章节 |
| " Feng柳 三状态四类型是什么" | 买入矩阵章节 |
| "渗透率到 30% 该不该走" | `growth-investment` S 曲线 + 卖出纪律 |
| "江丰电子为什么卖飞" | 估值锚 + 景气拐点退出 |
| "我这只票死扛了 30%，怎么办" | `hougaard-loser-wins` 三大指令 + 拥抱失败 |
| "10 万账户怎么设 1% 止损" | 风险不对称 + ATR 仓位测算 |

也可以直接指定章节号，例如 `growth-investment ch11`。

---

## 蒸馏方法论

这些 skill 由 [book-to-skill](https://github.com/virgiliojr94/book-to-skill) 辅助生成，流程固定：

1. **收集**：多轮检索公开资料（目录、访谈、书评、解读、监管投教），只收公开内容
2. **落盘**：语料按主题归档、逐篇带来源 URL 与抓取时间，不碰盗版全文
3. **抽取**：CLI 生成合并语料与结构检测（`BOOK_SKILL_WORKDIR` 指定工作目录）
4. **锚点验证**：grep 关键框架词，确认原文覆盖，避免凭空生成
5. **主题重组**：按问题而非原书章节重组为 12 章，每章含核心框架 + 原话锚点 + Worked Example
6. **支撑文件**：术语表、技法库、决策速查表
7. **安全扫描**：`scan_generated_skill.py` 通过后安装

原始数据保留在本地资料库（不在本仓库内，体积大且含网页存档）：冯柳 `F:\workbuddy\jr_book\`、霍加德 `F:\workbuddy\tom_hougaard\`、景气成长 `F:\workbuddy\growth-investing\`。

---

## 来源与免责声明

**一手来源优先级**：高毅官网 / 上市媒体专访 / 原书及正式出版物 > 聪明投资者等整理媒体 > 雪球等社区转述。

- 冯柳本人**没有出过专著**，思想分散在访谈与帖文中；网上流传的"冯柳语录"存在伪托和年份错乱，本库以三个可信来源交叉核对为准
- 霍加德书中的战绩数字（3 万→130 万美元、39 日无亏损等）为**出版方口径**，未独立核实；情绪量化阈值等来自二手书评阐述，已在章节中标注
- 景气成长资料中，中金五维打分卡、渗透率五阶段部分来自搜索结果整理的公开研报摘要，非原文全文
- 受版权限制，本仓库**只含蒸馏后的框架与知识结构**，不含任何书籍全文或受版权保护的原文段落
- 本仓库内容仅用于投资研究与个人学习，**不构成任何投资建议**。市场有风险，决策与后果由使用者自行承担

---

## 维护

内容更新后同步本仓库：三个 skill 目录可直接覆盖，README 随新增 skill 更新总览表。新增 skill 请沿用相同结构（SKILL.md + chapters/ + glossary/patterns/cheatsheet）与蒸馏流程。
