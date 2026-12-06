# E 批量 2：小学三年级英语下册自学练习册（全卷）

项目名：**心意课桌**（小红书账号名、公开邮箱前缀同名；公开邮箱暂定 xinyi-kezuo@muse.ai，未印在 PDF 内）

## 包含内容

| 文件 | 说明 |
|---|---|
| `三年级英语下册自学练习册.md` | Markdown 源码（成稿，由 assemble.py 生成） |
| `三年级英语下册自学练习册.pdf` | 可打印 PDF，A4、黑白、52 页 |
| `assemble.py` | 组装脚本（应用人工修正 + dots 核对修正，含题数与答案行校验；**修正的源头，改讲解只改这里再重新生成**） |
| `build_pdf.py` | PDF 生成脚本（fpdf2 + Noto Serif CJK SC；复选框固定宽小格 + 文字同行；正文左对齐） |
| `verify.py` | dots 交叉核对驱动（按每批 3 题切分、调用 dots、记 `runs/dots_usage.csv`） |
| `retry_verify.py` | 补核脚本（重核修正题、拆分截断批） |
| `prompts/` | 发给 Xing 的原始提示词（`xing_b2_*.md`）、dots 核对提示词（`dots_verify_*.txt`） |
| `runs/` | Xing 初稿、dots 核对 JSON、人工修正记录 `fixes.md`、dots 用量 `dots_usage.csv` |

## 8 个单元，共 160 题

| 单元 | 题数 | 单词 | 句型要点 |
|---|---|---|---|
| 第 1 单元 Welcome back to school!（欢迎回到学校！） | 20 | UK、Canada、USA、China、she、student、pupil、he、teacher、boy、girl、new、friend、today、and | Welcome! / Welcome back!；Where are you from? — I'm from the UK / USA / China / Canada.；This is Amy. She's a student.；This is Mr Jones. He's a teacher.；We have two new friends today.；Nice to see you again. |
| 第 2 单元 My family（我的家庭） | 20 | man、woman、father、dad、mother、mum、grandfather、grandpa、grandmother、grandma、sister、brother、family | Who's that man / woman / boy / girl? — He's / She's my father / mother / brother / sister.；Is she your mother? — Yes, she is. / No, she isn't.；This is my family.；Nice to meet you. — Nice to meet you, too. |
| 第 3 单元 At the zoo（在动物园） | 20 | thin、fat、tall、short、giraffe、so、children、tail、long、big、small（另复习动物 monkey、elephant、panda、cat、dog、tiger、rabbit、bird、bear、pig、duck） | Look at that giraffe! / Look at this monkey!；It's so tall! / It's fat! / It's short and fat!；Be tall! / Be short! / Be fat! / Be thin! |
| 第 4 单元 Where is my car?（我的小汽车在哪儿？） | 20 | in、on、under、desk、chair、cap、ball、car、boat、map | Where is my car? — It's in / on / under the desk.；Is it in / on / under...? — Yes, it is. / No, it isn't.；Bounce a ball. / Drive a car. / Put on a cap. / Read a map. / Row a boat. |
| 第 5 单元 Do you like pears?（你喜欢梨吗？） | 20 | pear、peach、orange、watermelon、grape、strawberry、apple、banana | Do you like pears? — Yes, I do. / No, I don't.；I like... / I don't like...；Me too. / Me, neither.；Can I have some...? — Sure. Here you are.；They taste really good. |
| 第 6 单元 How many?（多少个？） | 20 | eleven、twelve、thirteen、fourteen、fifteen、sixteen、seventeen、eighteen、nineteen、twenty | How many... do you see? — I see...；How many... do you have? — I have... / We have...；Let's count. |
| Recycle 1（复习第 1-3 单元） | 20 | 第 1-3 单元单词混合 | Where are you from? / Who's that...? / Is she your...? / Look at that... It's so... 混合复习 |
| Recycle 2（复习第 4-6 单元） | 20 | 第 4-6 单元单词混合 | Where is...? / Is it...? / Do you like...? / How many... do you see / have? 混合复习 |

每单元结构：知识点小结（单词表、句型表、要记住的 3 点）→ 20 道题（每题答案 + 大白话中文讲解）→ 5 项自查清单。题型：中英互译、单项选择、填空、连线、情景对话、阅读小短文。只出可打印的笔试题，不出听力题。

单元内容先用 browser.search 核对过人教版 PEP 三年级下册真实目录和单词/句型，不是凭印象编的（U1 国家词与 Where are you from? / I'm from the UK...、U2 家庭成员词与 Who's that...? / Is she your...?、U3 形容词 thin/fat/tall/short 与 Look at that... It's so tall!、U4 介词 in/on/under 与 Where is my car?、U5 水果词与 Do you like...? / Me, neither.、U6 数字 11-20 与 How many... do you see / have? 均与教材一致；Recycle 1 复 U1–U3、Recycle 2 复 U4–U6，与教材编排一致）。注意：计划文件 PRODUCTION_PLAN.md 里的三下单元顺序是错的（把 U3 写成 How many?、U5 写成 Where is my ruler? 等），本批单元名与顺序以两个独立来源核对后的结果为准，未用计划文件。

## 核对结果

### 人工初读（dots 核对之前）

Xing 初稿人工通读后发现 66 处问题，先修再核对（见 `runs/fixes.md`）：

- **歧义题（两个选项都对）12 处**：U1-17（Welcome back 也能说）、U2-07（Yes/No 都对，改后仍无语境，dots 又指出，见下）、U4 选择-1（B 也通，讲解自认）、U4 选择-2（Yes/No 都对）、U4 填空-1（in/on 都对）、U4 填空-2（in/under 都对）、U2-15（连线 man 无处可连）、R1-06（Yes/No 都对）、R2-05（It is 与 It's 都对）、U6-17（B/C 都对）、U3-05（It's fat! 也成立）、U3-08（It's so tall! 也成立）。以上均已补语境或改选项消除歧义。
- **下划线格数与缺字母数不符 8 处**：U1-11（fr__nd 填 i 得 frind）、U1-12（fr__m）、U1-14（Cana__a 共 7 位）、U2-11（fam______y）、R1-11（d______）、R1-13（s______）、R1-14（t______）、U6-11（thir___een 共 10 位）、U6-14（fif___en 共 8 位）。均已按缺字母数改下划线。
- **讲解表述错 / 事实错 19 处**：U2-12（bro + ther 拆分错，同批量 1 U6-02 教训）、U4 互译-4（mop 未学）、R1-05（“be from 后面要加 the”错误概括）、R1-01/03、R2-01/04（误导联想）、R2-10（“do 是‘做’”误导）、R2-12（straw = 草错）、U5-01/05/07/10/18、U6-06（B/C 选项一字不差）、U6-10（forty 未学）、R1-04、R2-11（“弹球”与课文“拍球”不一致）、R2-15（音标 /æ/）、R2-16（题干缺主语）。均已改。
- **超纲 8 处**：U5-13（tastes 第三人称单数；且课文原句是 They taste really good，整题改）、U6-20（does 第三人称单数，整题重写）、U2-19（are there 未学，改中文提问）、U2-20（T/F 改对/错）、U3-19/20（判断答案统一为对/错）、R1-07（选项 in/on 是第 4 单元介词）、R2-19（连线 left 超纲词）、U4 互译-3（讲解提 cart 超纲词）。均已改。
- **短文逻辑 / 答案不唯一 3 处**：U5-20（Me too 不能回答问句，且“谁喜欢苹果”答案不唯一，整题改）、R2-20（末尾 Me too! 逻辑不通，删掉）、U2-02（讲解场景别扭）。
- **重复题 2 处**：U3-15/16 与第 6/7 题重复考 fat/thin，改考 big/small。
- **题干表述问题 4 处**：U3-14（“又胖又瘦”自相矛盾）、U3-03/04/06/07/13/14/15/16（“看图读一读”无图可看，删掉）、U2-13（题干括号直接给答案）、U6-11/14（题干与答案格式不匹配）。
- **U4 结构事故**：初稿按题型分组、每组从 1 重新编号，另有“阅读短文一/二”未编号。组装时按顺序重排为 1-20 号（assemble.py 处理）。
- **R1-20**：短文末尾独白突然出现 Nice to meet you!，且啰嗦。短文改写。

### dots 交叉核对（逐题核答案 + 逐字核讲解）

吸取试点与批量 1 教训：核对提示词明确要求逐字核讲解（包括讲解里每一个中文翻译、每一个英文单词、每一个语法说法），不只核答案。调用方式：请求体顶层 `enable_thinking=false`（`dots.py --thinking false`），`max_tokens 3000`，`temperature 0.0`。每批 3 题，共 56 批。

- **覆盖**：160 题全部核对到位（56 批首轮 + 修正重核 13 批 + 拆分补核 6 批；`runs/dots_verify_*.json`）。每道题最终都有“全部正确”结论（见 `runs/dots_usage.csv` 覆盖核对：8 个单元各 20 题无缺失）。
- **首轮结论**：43 批“全部正确”，12 批“有问题”，1 批截断，`finish_reason` 除截断批外均为 stop。
- **dots 发现的真错 13 处，均已修并重核通过**：
  1. U1-04：讲解把 today 拆成 to + day，误导。已改“t-o-d-a-y，五个字母连着写，是一个整体单词”。
  2. U1-11：人工修正后讲解“不要写成 e”与缺的字母正是 e 自相矛盾。已改“i 在前、e 在后……不要把 i 和 e 写反”。
  3. U2-07：人工改后仍无语境，A/B 都对，讲解“这里后面是 she is”是错的。已补“（她确实是你妈妈。）”，讲解重写。
  4. U2-11：讲解“中间缺的是 il y”漏空格，拼写不准确。已改“ily（i、l、y 三个字母）”。
  5. U2-20：人工改后讲解残留“所以选 F”（判断题不是选择题）。已改“所以判断是错的”。
  6. U4-07：人工初读漏检：题干无语境时 in / on / under 都对，讲解谎称“题目说‘书下面’”。题干补“（它在你的书下面。）”。
  7. U4-16：讲解“in 是‘里面’、on 是‘上头’”说法不准。已改“在……里 / 在……上”。
  8. U5-02：讲解“结尾的双写 r 和 y”错（strawberry 结尾是双写 r、单写 y）。已改“结尾是 r-r-y，只有一个 y”。
  9. U5-05：讲解“B 选项 Yes, I am 是上册问 How are you? 时的回答”错（How are you? 回答是 I'm fine，Yes, I am 是回答 Are you...? 的）。已改。
  10. U6-04：讲解“eight 变 eigh 再加 teen”按 dots 改法：“由 eight 加 teen 构成，但拼写是 eighteen，不是 eightteen”。
  11. U6-14：讲解“five 变 fif 再加 teen”按 dots 改法：“拼写是 f-i-f-t-e-e-n，不是 fiveteen”。U6-02 讲解与 U6 小结第 2 点同款说法一并改掉。
  12. R1-12：讲解“见到你（我）也很高兴”中文错乱。已改“回答是‘我也很高兴见到你’”。
  13. R2-13：重核时 dots 又指出讲解后半句残留“它意思是‘我也不是’”（第一轮只改了前半句）。已改“它意思是‘我也不喜欢’”。
- **截断 3 批（无结论，已拆小重核通过）**：dots_verify_r2_5（R2 13,14,15，首轮 length）、dots_verify_u4_3（U4 7,8,9，重核时 length）、dots_verify_r2_5b（R2 14,15，拆分后仍 length）。前两批各拆成 1+2 两小批重核（retry_verify.py，dots_verify_r2_5a / r2_5b、dots_verify_u4_3a / u4_3b）；r2_5b 再拆成单题重核（dots_verify_r2_5b_q14 / q15），全部通过。
- **dots 误报 0 处**：除上述 13 处真错外，dots 没有指出其他问题；其余“全部正确”批的结论予以采信。

### 独立审计后修复（待主代理派独立子代理）

本批生产核对已完成，审计→修复→复审链路待走：①审计（只审不修，写 AUDIT_REPORT.md）；②修复（只修审计项，改源头重组装）；③复审（只复核不修，写 REVIEW_REPORT.md）。三步走完且复审通过才可存放进 `~/workspace/rural-help/release/E-英语自学练习册-下册/`。

调用规范（本批沉淀，后续沿用）：dots 请求体顶层 `enable_thinking=false`，单次拆短、每批 2-3 题、`max_tokens 2000-3000`；Xing `effort none`、单次 max-output 不超过 30000；能 0 token 改的（本地文本修正、重组装）不要调模型。

### PDF 检查

A4 黑白 52 页，pdftotext 提取 0 个替换符、0 个 NUL；MD 里 `答案：`160 行、`讲解：`160 行。渲染目视检查：第 2 页（U1 小结）、第 52 页（末页 R2 阅读题 + 自查清单）均正常，复选框与文字同行、末页内容充实。（注：pypdf 对本字体提取会带入空字符 `\x00`，属提取工具 / 字体子集化 ToUnicode 映射问题，打印与渲染图上显示正确，复制 / 搜索不可靠；与批量 1 相同。）

## Token 用量

| 调用 | 模型 | input | output | total |
|---|---|---|---|---|
| 起草 U1 | Xing4.1-Preview（effort none） | 828 | 2040 | 2868 |
| 起草 U2 | Xing4.1-Preview（effort none） | 867 | 2480 | 3347 |
| 起草 U3 | Xing4.1-Preview（effort none） | 897 | 2249 | 3146 |
| 起草 U4 | Xing4.1-Preview（effort none） | 858 | 1801 | 2659 |
| 起草 U5 | Xing4.1-Preview（effort none） | 894 | 1894 | 2788 |
| 起草 U6 | Xing4.1-Preview（effort none） | 855 | 1608 | 2463 |
| 起草 Recycle 1 | Xing4.1-Preview（effort none） | 956 | 2329 | 3285 |
| 起草 Recycle 2 | Xing4.1-Preview（effort none） | 884 | 2262 | 3146 |
| **Xing 小计** | | **7039** | **16663** | **23702** |
| dots 核对 56 批首轮 | dots3-note-prev（thinking 关，temperature 0.0） | — | — | 123262 |
| dots 修正重核 13 批 | dots3-note-prev（thinking 关，temperature 0.0） | — | — | 26844 |
| dots 拆分补核 6 批 | dots3-note-prev（thinking 关，temperature 0.0） | — | — | 12086 |
| **dots 小计** | | | | **162192** |
| **合计** | | | | **185894** |

浪费：

- **dots 截断 3 批共 10407 token**：dots_verify_r2_5 首轮（3526）、dots_verify_u4_3 重核（3466）、dots_verify_r2_5b 拆分后（3415），因 reasoning 过长、max_tokens 3000 内写不完结论，正文为空、无结论；相关题目已拆小重核通过。
- 其余调用全部完成，无其他截断、无作废；Xing 8 单全部一次完成，无浪费。

## 已知局限

- 只含三年级下册第 1-6 单元与两个复习单元；与批量 1（上册剩余单元）及试点（上册第 1-2 单元）合起来才是三年级英语全册。
- 只出笔试题，不含听力题；字母书写与语音（26 个字母）未单独成题，只在句型里顺带。
- 阅读短文只用已学单词句型，句子偏短；第三人称单数（has / likes / She'd / does）按试点口径视为超纲，短文与题干里一律回避（U3 的 It has...、U5 的 It tastes...、U6-20 的 does 均已改写）。
- 音标只在个别讲解里提读音，未系统标注；字体缺 U+02D0，凡用音标均不用缺字形符号。
- dots 核对即使关 thinking 仍会输出很长 reasoning，常吃满 max_tokens；3 题一批仍有截断风险（本批 3 批截断），拆到 1-2 题一批才稳定。
- 本批已做独立审计（`AUDIT_REPORT.md`，2026-12-06）：Blocker 6 条 + Major 8 条 + Minor 12 条，全部按报告修完（0 token），复审通过、可存放（`REVIEW_REPORT.md`，2026-12-06，26/26 全改到位）。
- 复审非阻塞观察（不返工、直接存放，待后续打磨时顺带处理）：N1——B1 讲解残留 `fam + ily` 拆分表述，与“缺 il”并列略显别扭（各自算术都对，不影响做题）；m4 前提不符——审计称 U4-05 是全册唯一四选项题有误，实际全册四选项单选题共 8 道（U4-06/07/08/09/10/17/18/19），体例不统一是全册既有现状；M8 新题与 U6-10 的 have/see 关系属合理复现（R2-18 问 have、U6-10 问 see，考的是 U6 小结要求分清的两个句型）。
