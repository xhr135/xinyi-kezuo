# E 批量 3：小学四年级英语上册自学练习册（全卷）

项目名：**心意课桌**（小红书账号名、公开邮箱前缀同名；公开邮箱暂定 xinyi-kezuo@muse.ai，未印在 PDF 内）

## 包含内容

| 文件 | 说明 |
|---|---|
| `四年级英语上册自学练习册.md` | Markdown 源码（成稿，由 assemble.py 生成，57,951 字） |
| `四年级英语上册自学练习册.pdf` | 可打印 PDF，A4、黑白、62 页 |
| `assemble.py` | 组装脚本（应用人工修正 + dots 核对修正，含题数与答案行校验；**修正的源头，改讲解只改这里再重新生成**） |
| `build_pdf.py` | PDF 生成脚本（fpdf2 + Noto Serif CJK SC；复选框固定宽小格 + 文字同行；正文左对齐） |
| `verify.py` | dots 交叉核对驱动（按每批 3 题切分、调用 dots、记 `runs/dots_usage.csv`） |
| `retry_verify.py` | 补核脚本（重核修正题、拆分截断批；内含第二轮命名 bug 说明，见下） |
| `retry2_verify.py` / `retry3_verify.py` | 补核第三、四轮（单题一批；第三轮因 dots 接口断连中断，第四轮补跑剩余目标） |
| `prompts/` | 发给 Xing 的原始提示词（`xing_b3_*.md`）、dots 核对提示词（`dots_verify_*.txt`，含 `_retry` / `_retry2` / `_retry3` 补核提示词） |
| `runs/` | Xing 初稿、dots 核对 JSON、人工修正记录 `fixes.md`、dots 用量 `dots_usage.csv` |

## 8 个单元，共 160 题

| 单元 | 题数 | 单词 | 句型要点 |
|---|---|---|---|
| 第 1 单元 My classroom（我的教室） | 20 | classroom、blackboard、picture、floor、teacher's desk、fan、really、clean、window、light、door、computer、wall、near、TV、help | We have a new classroom.；What's in the classroom? — One blackboard, one TV, many desks and chairs.；Where is it? — It's near the window.；Let's clean the classroom.；Let me clean the windows.；The door is orange. |
| 第 2 单元 My schoolbag（我的书包） | 20 | schoolbag、Chinese book、English book、maths book、storybook、candy、notebook、toy、key、lost、so much、cute | I have a new schoolbag.；What's in your schoolbag? — An English book, a Chinese book, a maths book and three storybooks.；What colour is it? — It's black and white.；How many storybooks do you have? — I have eight.；Excuse me. I lost my schoolbag. |
| 第 3 单元 My friends（我的朋友） | 20 | strong、friendly、hair、quiet、shoe、glasses、his、or、right、hat、her、long、short、tall、cute、blue | I have a good friend.；He has short hair.；She's quiet. / She's friendly.；He's tall and strong.；My friend has blue glasses.；What's his name? — His name is Zhang Peng.；A boy or a girl? — A boy. |
| 第 4 单元 My home（我的家） | 20 | bedroom、living room、study、kitchen、bathroom、phone、table、bed、sofa、fridge、find、them | This is my home.；Go to the living room. Watch TV.；Go to the study. Read a book.；Go to the kitchen. Have a snack.；Go to the bathroom. Take a shower.；Go to the bedroom. Have a sleep.；Is she in the living room? — Yes, she is. / No, she isn't.；She's in the kitchen. |
| 第 5 单元 Dinner's ready（晚饭准备好了） | 20 | beef、chicken、noodles、soup、vegetable(s)、chopsticks、bowl、fork、knife、spoon、dinner、ready、help yourself、pass、try、fish、bread、rice | What would you like for dinner?；I'd like some soup and bread, please.；What would you like? — I'd like some vegetables, please.；Would you like some soup? — Yes, please. / No, thanks.；Would you like a knife and fork? — No, thanks. I can use chopsticks.；Dinner's ready! — Thanks!；Help yourself.；Pass me the knife and fork, please. |
| 第 6 单元 Meet my family!（见见我的家人！） | 20 | family、parents、cousin、uncle、aunt、baby brother、doctor、cook、driver、farmer、nurse、people、but、little、puppy、football player、basketball、job | Come and meet my family.；How many people are there in your family? — Three.；My family has six people.；What's your father? — He's a doctor.；What's your aunt? — She's a nurse.；They are my grandpa and grandma. |
| Recycle 1（复习第 1-3 单元） | 20 | 第 1-3 单元单词混合 | What's in the classroom? / Where is it? / What's in your schoolbag? / How many storybooks do you have? / He has short hair. / A boy or a girl? 混合复习 |
| Recycle 2（复习第 4-6 单元） | 20 | 第 4-6 单元单词混合 | Is she in the living room? / Where are the keys? / Go to the living room. Watch TV. / What would you like? / How many people are there in your family? 混合复习 |

每单元结构：知识点小结（单词表、句型表、要记住的 3 点）→ 20 道题（每题答案 + 大白话中文讲解）→ 5 项自查清单。题型：中英互译、单项选择、填空、连线、情景对话、阅读小短文。只出可打印的笔试题，不出听力题。

单元内容先用 browser.search 核对过人教版 PEP 四年级上册真实目录和单词/句型，不是凭印象编的（两个独立来源一致：天天资源网期末复习教案与 renjiaoshe.com PEP 备课导航、金点文库多份新版知识点总结；Recycle 1 在 U3 之后、Recycle 2 在 U6 之后，与 jindyey 全英教案教学进度表、mingbing 教学计划一致）。**关键出入**：任务书与 PRODUCTION_PLAN.md 写的 U5 是 "What would you like?"，但两个以上独立来源一致表明**现行版 U5 是 Dinner's ready**（"What would you like?" 只见于一份旧版电子书目录）。本批 U5 标题用 Dinner's ready，核心句型 What would you like? / I'd like some... 仍保留为本单元主句型；成稿卷首说明已写明此出入。

## 核对结果

### 人工初读（dots 核对之前）

Xing 初稿人工通读后发现大量问题，先修再核对（见 `runs/fixes.md`，按单元分述；修正只改 assemble.py 再重组装）：

- **歧义题（两个选项都对）约 10 处**：U2-09（It's 与 It is 都对）、U3-09（A boy / A girl 都对）、U4-05/12、U5-10（"Yes, I would" 也对）、U6-08、R1-10、R2-07/08/10。均已补语境或改选项消除歧义。
- **下划线格数与缺字母数不符 8 处**：U1-18（w___ndow 3 格只缺 1 字母）、U2-11（schoo____bag）、U2-13（schoolb____）、U3-13（fr____ndly）、U3-14（gl____ses）、U4-03/04、U6-13/16、R2-12。均已按缺字母数改下划线。
- **讲解事实错 / 表述错约 20 处**：U1-02（light 词首是 l 不是 i）、U1-03、U2-01（bag 说成“书包”）、U2-03、U3-02/13（friendly 7 个字母错，应为 8 个）、U4-18、U5-02（chopsticks 一个 p 不是两个）、U5-04、U6-02/05/15、R1-15（fan 是“扇子”不是“电扇”）、R1-18、R2-01/02/04/15/16。均已改。
- **超纲约 10 处**：U2-05/12（“本册不学第三人称”错，四年级教 has）、U2-08（音标）、U3-06（they have）、U4-19（There is）、U5-05（What's the matter?）、U5-13（生造词 souks）、U6-11（was 过去式）、R2-01（couch）、R2-09（Is there）、R2-19（They have）。均已改或删。
- **整题重写 7 处**：U1-13/14（不是阅读短文，重写为阅读题）、U2-19（提问与答案不配套且短文 three/eight 矛盾）、U4-09（改情景对话）、U4-11（改阅读题）、U4-12（改翻译题）、U5-20（提问与答案不配套且用 does 超纲，改判断题）、U6-19（场景与选项不配套）、R2-07（C 选项是元选项）。均已重写。
- **题型结构偏离**：U1 无情景对话（Q5/Q6 实为对话选择）、U4 只有 1 道连线、R1 Q5–Q9 为对话补全而非选择题；题量与覆盖无问题，见“已知局限”。

### Python 独立验算（verify_answers.py，手写 160 题答案键）

- 答案键比对 **160/160 通过**；下划线检查 16 处已核（下划线数 == 缺字母数）；选择题检查 31 道已核（选项互不相同、答案字母在选项内）；超纲词扫描通过（禁用词表：看图、There is/are、does、likes、wants、couch、studio、refrigerator、What's the matter、They have、She'd、Is there、音标、was、本册不学第三人称、souks）。
- 验算中补修 3 处：U4-04 讲解删 refrigerator 提及；R2-09 讲解尾句删 Is there 提及；R1-10 补语境。
- **新增字母数核查**（U5-12 ready 教训）：扫描讲解里“连字符拼写 + 共/一共 N 个字母”与“X 要写 a-b-c N 个字母”，核对字母数与单词长度是否一致；7 处已核，全部通过。

### dots 交叉核对（逐题核答案 + 逐字核讲解）

调用方式：请求体顶层 `enable_thinking=false`（`dots.py --thinking false`），`max_tokens 3000`，`temperature 0.0`。每批 3 题，共 56 批首轮。

- **覆盖**：160 题全部核对到位（56 批首轮 + 修正重核 + 拆分补核；`runs/dots_verify_*.json`）。每道题最终都有“全部正确”结论或人工复核通过（U3-14 见下），见 `runs/dots_usage.csv`。
- **首轮结论**：43 批“全部正确”，9 批“有问题”，4 批纯截断；另有 1 批（u4_7，U4 19,20）finish_reason=length 但 JSON 含半句结论，在 CSV 里计入“有问题”——即首轮共有 5 批 finish_reason=length。`finish_reason` 除截断批外均为 stop。0 次 429。
- **dots 发现的真错 13 处，均已修并重核通过**：
  1. U1-16：讲解“black 的中间是 a-a-k 的组合”错，应为 a-c-k。
  2. U3-01：讲解“strong 共 7 个字母”错，strong 是 6 个字母（**人工复核补查**；dots 只报了同批 strange 问题，漏了这一处）。
  3. U3-03：讲解“glasses，g-l-a-s-s-e-s，共 8 个字母”错，glasses 是 7 个字母（**人工复核补查**；dots 只指出 Q14 同款）。
  4. U3-04：讲解“不要写成 'had'（have 的过去式，本册没学）”引入超纲的过去式概念，改写为防错拼写提醒（**人工复核补查**）。
  5. U3-14：讲解“glasses 一共 8 个字母”错，应为 7 个字母。
  6. U4-07：题干无语境，B Yes, they are 与 C No, they aren't 都对。补语境“（它们在桌子上。）”；补核时 dots 又指出讲解未引用题干事实就否定 C，讲解已按事实改写并重核通过。
  7. U4-12：讲解凭空加了“keys”的上下文（题干是翻译“它们在冰箱上。”，未提钥匙）。按 dots 建议重写讲解，不提 keys。
  8. U4-19：讲解称“五个房间单词”错（本题只有四个房间单词），且“和 kitchen 发音相近”是废话，删除。
  9. U5-05：讲解理由错——B 选项是“I'd like a knife”，里面根本没有 some，“不能说 some a knife”不成立。正确理由：刀不是吃的，不能回答“你想吃什么”。
  10. U5-12：讲解“ready 要写 e-a-d-y 四个字母”错，ready 拼写是 r-e-a-d-y，五个字母。
  11. U6-20：讲解首句引用句型时把 my family 写成 your family（本题短文里的问题是 my family），已统一为 my family。
  12. R1-10：题干“— A boy or a girl?（他是男孩。）”括号易被误读为问句翻译。改写为选择题格式（仿 U3-09），答案改为 A；`verify_answers.py` 里的 ("R1",10) 键同步由 "A boy." 改为 "A"。
- **截断 11 次（无结论，已拆小重核或人工复核；CSV 中 10 行记为“截断”，u4_7 另因半句结论记为“有问题”）**：首轮 5 批（u2_1、u4_5、u4_7、u6_7、r2_1）拆成 1+2 两小批重核，全部通过；补核中 U1-16、U3-14 单题仍截断，U1-16 第三轮通过，U3-14 累计 3 次截断（标准提示词两次、短提示词一次）后改为**人工复核通过**（逐字核对：gl__sses 缺 2 个字母、答案 as 正确；glasses 共 7 个字母，讲解拼合正确；Python 字母数核查亦通过）。U4-07 第三轮标准提示词截断，第四轮短提示词通过。U6-19 第二轮已通过，第三轮重跑只为补全被覆盖的 JSON 时截断，第二轮结论（retry_log.txt 与 dots_usage.csv 有记录）仍然有效。
- **dots 误报 1 处（不改）**：U3-01，dots 称讲解中 "strange" 拼写错误、应为 "strange"——自相矛盾，strange 拼写本身正确。
- **补核脚本命名 bug（已记录，不影响结论）**：`retry_verify.py` 第二轮中两个单题拆分都取后缀 a，后者覆盖前者 JSON（U4-19/20、U6-19/20 两批；结论以 retry_log.txt 与 dots_usage.csv 为准）。第三轮 `retry2_verify.py` 另因 dots 接口 RemoteDisconnected 中断（传输错误，非 429，无结果返回），剩余目标由 `retry3_verify.py` 补跑。第四轮脚本已改用唯一批名。

### 独立审计后修复（待主代理派独立子代理）

本批生产核对已完成，审计→修复→复审链路待走：①审计（只审不修，写 AUDIT_REPORT.md）；②修复（只修审计项，改源头重组装）；③复审（只复核不修，写 REVIEW_REPORT.md）。三步走完且复审通过才可存放进 `~/workspace/rural-help/release/E-英语自学练习册-上册/`。

调用规范（本批沉淀，后续沿用）：dots 请求体顶层 `enable_thinking=false`，单次拆短、每批 2-3 题、`max_tokens 2000-3000`；Xing `effort none`、单次 max-output 不超过 30000；能 0 token 改的（本地文本修正、重组装）不要调模型；dots 单题仍可能截断（本批 U3-14 三次），截断两次后可改短提示词，仍截断则人工逐字复核并记录。

### PDF 检查

A4 黑白 62 页，pdftotext 提取 0 个替换符（U+FFFD）、2,219 行；MD 里 `答案：`160 行、`讲解：`160 行。渲染目视检查：第 1 页（封面）、第 30 页（U5 练习题中段）、第 62 页（末页自查清单）均正常，无缺字、无题头孤悬。末页只有一行自查清单，略显空旷，属正常收尾（与批量 2 末页类似）。

## Token 用量

| 调用 | 模型 | input | output | total |
|---|---|---|---|---|
| 起草 U1 | Xing4.1-Preview（effort none） | 850 | 2,103 | 2,953 |
| 起草 U2 | Xing4.1-Preview（effort none） | — | — | 2,810 |
| 起草 U3 | Xing4.1-Preview（effort none） | — | — | 3,396 |
| 起草 U4 | Xing4.1-Preview（effort none） | — | — | 2,802 |
| 起草 U5 | Xing4.1-Preview（effort none） | — | — | 3,543 |
| 起草 U6 | Xing4.1-Preview（effort none） | — | — | 3,854 |
| 起草 Recycle 1 | Xing4.1-Preview（effort none） | — | — | 3,550 |
| 起草 Recycle 2 | Xing4.1-Preview（effort none） | — | — | 4,754 |
| **Xing 小计** | | **7,767** | **19,895** | **27,662** |
| dots 核对 56 批首轮 | dots3-note-prev（thinking 关，temperature 0.0） | — | — | 136,199 |
| dots 补核（修正重核 + 拆分补核，28 批） | dots3-note-prev（thinking 关，temperature 0.0） | — | — | 59,195 |
| **dots 小计** | | | | **195,394** |
| **合计** | | | | **223,056** |

注：Xing 各单 input/output 明细只保留了 U1（850/2,103），其余 7 单只记了 total（见 `runs/xing_*.md` 调用日志）；dots 用量见 `runs/dots_usage.csv`（84 批，含补记的 retry2 两行）。

浪费：

- **dots 截断 11 批共 37,331 token**：首轮 5 批（u2_1 3449、u4_5 3481、u4_7 3536、u6_7 3570、r2_1 3512，共 17,548；其中 u4_7 因 JSON 含半句结论在 CSV 里记为“有问题”，其余 4 批记为“截断”）+ 补核 6 批（u1_16fixa 3275、u3_14fixa 3313、u3_14fix2 3313、u3_14fix3 3205、u4_07fix2 3324、u6_19fix2 3353，共 19,783），因 reasoning 过长、max_tokens 3000 内写不完结论，正文为空或不完整、无结论；相关题目已拆小重核或人工复核通过。
- 其余调用全部完成，无其他截断、无作废；Xing 8 单全部一次完成，无浪费；全程 0 次 429。

## 已知局限

- 只含四年级上册第 1-6 单元与两个复习单元；与批量 1（三年级上册 U3–U6 + Recycle）及批量 2（三年级下册整册）合起来才是三、四年级英语。
- 只出笔试题，不含听力题；字母书写与语音未单独成题，只在句型里顺带。
- 题型配比不完全等于提示词要求的 4 互译 / 6 单选 / 4 填空 / 2 连线 / 2 情景对话 / 2 阅读：U1 无情景对话（Q5/Q6 实为对话选择）、U4 只有 1 道连线、R1 Q5–Q9 为对话补全而非选择题；题量与覆盖无问题。
- U2-01/02 题干“……吗？请写出中文意思”略冗余；U2 答案曾有中文句号已统一去掉。
- 阅读短文只用已学单词句型，句子偏短；第三人称单数动词（likes/does/wants）视为超纲，但 U3/U6 已学的 has（He has... / My family has...）在范围内；U5 的 I can use chopsticks 在范围内。
- 题目原创，未复制教材原题；讲解未经真实四年级学生试读。
- PDF 文字提取正常（0 个 U+FFFD），打印与渲染正常；复制/搜索以实测为准。
