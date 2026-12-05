# E 英语组第三批：小学三年级英语上册自学练习册（剩余单元）

项目名：**心意课桌**（小红书账号名、公开邮箱前缀同名；公开邮箱暂定 xinyi-kezuo@muse.ai，未印在 PDF 内）

## 包含内容

| 文件 | 说明 |
|---|---|
| `三年级英语上册自学练习册_剩余单元.md` | Markdown 源码（成稿，由 assemble.py 生成） |
| `三年级英语上册自学练习册_剩余单元.pdf` | 可打印 PDF，A4、黑白、43 页 |
| `README.md` | 本文件 |

> 本存放包内仅含以上 3 个文件。组装与核对的过程文件（`assemble.py`、`build_pdf.py`、`verify.py`、`retry_verify.py`、`prompts/`、`runs/`、审计报告 `AUDIT_REPORT.md`、复审报告 `REVIEW_REPORT.md`）留在原目录 `~/workspace/rural-help/E-english-workbook/batch1-u3-u6/` 备查，未复制进包。

## 6 个单元，共 120 题

| 单元 | 题数 | 单词 | 句型要点 |
|---|---|---|---|
| 第 3 单元 Look at me!（看我！） | 20 | face、ear、eye、nose、mouth、head、body、leg、arm、hand、foot、finger、school | This is my + 身体部位；How are you? — I'm fine, thank you. / Very well, thanks.；Touch your... / Clap your hands. / Stamp your foot. |
| 第 4 单元 We love animals（我们爱动物） | 20 | cat、dog、monkey、panda、duck、rabbit、pig、bird、bear、elephant、tiger、squirrel、mouse、zoo、funny | Look! I have a...!；What's this? / What's that? — It's a/an...；I like it.；Act like a... |
| 第 5 单元 Let's eat!（我们吃吧！） | 20 | cake、bread、chicken、hamburger、French fries、hot dog、water、milk、juice、Coke、coffee、tea、egg、fish、rice | I like...；Have some...；Can I have some...，please? — Here you are.；Thank you. — You're welcome. |
| 第 6 单元 Happy birthday!（生日快乐！） | 20 | one、two、three、four、five、six、seven、eight、nine、ten、brother、plate、balloon、kite、plane、car、boat、doll、ball | Happy birthday!；How old are you? — I'm 9. / I'm six years old.；How many...?；This is for you. |
| Recycle 1（复习第 1-3 单元） | 20 | 第 1-3 单元单词混合 | a/an、Good morning / afternoon、This is... / I see... / Touch your... 混合复习 |
| Recycle 2（复习第 4-6 单元） | 20 | 第 4-6 单元单词混合 | What's this? / It's a/an...、I like... / Have some...、How old / How many 混合复习 |

每单元结构：知识点小结（单词表、句型表、要记住的 3 点）→ 20 道题（每题答案 + 大白话中文讲解）→ 5 项自查清单。题型：中英互译、单项选择、填空、连线、情景对话、阅读小短文。只出可打印的笔试题，不出听力题。

单元内容先用 browser.search 核对过人教版 PEP 三年级上册真实目录和单词/句型，不是凭印象编的（U3 身体部位词与 This is my / How are you?、U4 动物词与 What's this? / It's a-an、U5 食物词与 I like / Have some / Can I have some、U6 数字与 How old / How many 均与教材一致；egg / fish / rice 出自 U5 Let's do，tiger / zoo / funny 出自 U4 Let's do 与故事；Recycle 1 复 U1–U3、Recycle 2 复 U4–U6，与教材编排一致）。

## 核对结果

### 人工初读（dots 核对之前）

Xing 初稿人工通读后发现 37 处问题，先修再核对（见原目录 `runs/fixes.md`）：

- **歧义题（两个选项都对）6 处**：U3-07（Touch / Open your mouth）、U4-05（a bear 与 a cat 都对）、U4-13（this / that 都能填）、R1-06（Touch my nose 也通）、R1-08（I see red 也对）、R2-07（I'd like cake 也通）。以上均已改选项或题干消除歧义。
- **缺答案行 9 处**：R2-06/07/08/09/10/11/12/16（答案以讲解“选 X”为准补上）、R2-23（不在选用范围内，无需修）。
- **讲解表述错 / 事实错 8 处**：U5-11 hamburger“共 7 个字母”（实为 9 个，拼写漏末尾 r）、U5-05“like 就用原形 likes 不用加 s”、R1-07 把 Look at me 译成“看我的身体”、R1-10 / R1-13 / R1-15 / R1-20 讲解表述错乱、U5-18 题干场景错乱（请喝咖啡该说 Thank you，不是 You're welcome）。
- **超纲 10 处**：U5-19 / U5-20、U6-20、R2-24 / R2-25 短文用 has / likes / She'd 第三人称单数；U6-19 用 They have；R1-02 讲解提 has；R1-04 选项 evening 未学；R2-11 / R2-18 用 are there，未学。均已改写为只用已学句型。
- **音标符号 2 处**：R1-05 / R1-12 讲解用 /e/、/æ/，改为“第一个音是元音”，避免字体缺字。
- **重复题 1 处**：U3-11 与 U3-05 重复考 How are you? 回答，换成 Stamp your foot。
- **题干表述混乱 1 处**：U3-13“e-e（两只眼睛）”，换成 I have two e______。
- **U3-19**：短文“This is my eye”单数别扭、问题用英文提问太难，改写为 4 个部位、中文提问。
- **R2 结构事故**：初稿共 100 题，第 31-100 题是同一道 Me too 选择题的重复（循环退化）。只选用第 1-12、15-20 题，另取改写后的第 24、25 题作阅读题，共 20 题；其余全部丢弃。

### dots 交叉核对（逐题核答案 + 逐字核讲解）

吸取试点教训：核对提示词明确要求逐字核讲解（包括讲解里每一个中文翻译、每一个英文单词、每一个语法说法），不只核答案。调用方式：请求体顶层 `enable_thinking=false`（`dots.py --thinking false`），`max_tokens 3000`，`temperature 0.0`。初版每批 5 题，共 24 批；截断批拆小重核。

- **覆盖**：120 题全部核对到位（24 批 + 拆分补核 8 批 + 单题补核 4 批；原目录 `runs/dots_verify_*.json`）。
- **结论**：30 批“全部正确”，`finish_reason` 均为 stop。
- **dots 发现的真错 2 处，均已修并重核通过**：
  1. U5-11：人工修正时漏改讲解第一句“一共 7 个字母”（只改了后两处）。已补修为“一共 9 个字母”，重核 `dots_verify_u5_3` 全部正确。
  2. U6-02：讲解“bro（兄弟）+ ther”拆分错误，brother 不是 bro + ther 构成的。改为拼写提示 b-r-o-t-h-e-r（注意中间是 oth，别写成 broder），重核 `dots_verify_u6_q2_fix` 全部正确；U6-15 同款拆分一并改掉，重核 `dots_verify_u6_q15_fix` 全部正确。
- **截断 5 批（无结论，已拆小重核通过）**：dots 的 reasoning 很长，5 题一批在 max_tokens 3000 内写不完结论（`finish_reason=length`，正文为空）：U4-4、U5-1、U5-4、U6-1、U6-1a（2 题一批仍截断，又拆成单题）。拆小后全部重核通过。另有 1 次 U4-2 首轮截断（max_tokens 2500）因脚本当时崩溃未记入 `dots_usage.csv`。
- **dots 误报 0 处**：除上述 2 处真错外，dots 没有指出其他问题；其余“全部正确”批的结论予以采信。

### 独立审计后修复（2026-12-05，0 token）

独立审计（原目录 `AUDIT_REPORT.md`）结论不通过：Blocker 1 条 + Major 6 条 + Minor 12 条。全部按报告修法在 `assemble.py` 的修正源头改（新增修正条目 / 改替换文本），重跑 `assemble.py` 组装、重生成 PDF，未调用 dots / Xing，0 token。

- **B1**：U5-20(1) A、B 两个选项都对。B 改 `milk and bread`，A 成唯一真选项；讲解删掉“问题(1)问的是 Sarah 一开始说的喜欢的东西”事后发明的限定，改为说明 B、C 短文里都没提到，并说明 Me too! 是 Sarah 说的。
- **M1**：U4 句型表 this→a / that→an 错误配对。合并为 `What's this? / What's that?` + `It's a/an + 动物。`，加注“a 配辅音开头，an 配元音开头”。
- **M2**：U5-19/20 题干里的第三人称 likes 超纲。判断句与选择题题干一律改中文提问（与 U3-19、U4-19、R1-19/20、R2-19/20 的中文提问体例统一）；短文对话标注说话人（`Mike: Me too!` / `Sarah: Me too!`）。
- **M3**：R2-02 hamburger 拆成 ham（火腿）+ burger 词源错。改按音节记 ham-bur-ger，并说明“汉堡包里是牛肉饼，不是火腿”。
- **M4**：U4-07 选项 the 无语境下语法成立。C 改 `/`（空着不填），即 It's elephant 缺冠词，明确错。
- **M5**：U6-07 题干 gifts 未学、One cake 可当一件礼物。题干改 `How many cakes?`，A 改 `Happy birthday!`。
- **M6**：U6-14 讲解把错句 `How many balloon?` 当例示句。改 `How many balloons?`。
- **Minor 12 条**：U3 小结补“复数但 This is my 后只跟单数”；U6-03 删 plate/平板绕口句；U3-10 加“两条腿”提示；U6-10 A 改 `How old are you?`；补全单词题下划线格数统一 = 单词字母数（U3-13/16、U4-11/12/13、U5-11/12、R1-14、R2-15/16，整词填空的下划线只是留空、不代表字母数）；判断题答案全册统一为对/错；R1-19 删独白里的 `Nice to meet you!`，R1-20 补 `— How are you?`；R2-10 删“四个字”；U5-05 删“永远”；R2-08 与 U5 小结加“在本册里”限定；R2-18（成稿 R2-16）删 How much 对比句；R1-08 C three 改 a book——附带说明：只改 C 会让 `I see a book` 同样成立，故题干补最小语境“（我看到一朵花。）”使答案唯一。

教训：dots 30 批“全部正确”漏检了 B1、M1、M2 三处（均在“逐字核讲解”的声称覆盖之内），交叉核对不能代替独立审计。

### 针对性复审（2026-12-05，0 token，通过，可存放）

针对性复审（原目录 `REVIEW_REPORT.md`）：19 条全部核实改到位（Blocker 1/1、Major 6/6、Minor 12/12），MD 与 PDF 一致，可以存放开源。复核方式：MD 全文 891 行逐题通读；复制全目录到 /tmp 重跑 `assemble.py`，重生成的 MD 与成稿逐字节一致（修复确实做在修正源头）；PDF 43 页 A4，`pdftotext` 提取 0 个 U+FFFD、0 个 NUL，`答案` 124 次、`讲解` 121 次（120 题 + 小结/说明行提及）；渲染抽查 5 页均正常，无缺字、无乱码。复审未调用模型，0 token。

调用规范（本批沉淀，后续沿用）：dots 请求体顶层 `enable_thinking=false`，单次拆短、每批 2-3 题、`max_tokens 2000-3000`；Xing `effort none`、单次 max-output 不超过 30000；能 0 token 改的（本地文本修正、重组装）不要调模型。

### PDF 检查

A4 黑白 43 页，pypdf 提取 0 个替换符；MD 里 `答案：`120 行、`讲解：`120 行。渲染目视检查：第 2 页（U3 小结）、第 10 页（U4 题目）、第 43 页（末页 R2 阅读题 + 自查清单）均正常，复选框与文字同行、末页内容充实。（注：pypdf 对本字体提取会带入空字符 `\x00` 且部分拉丁字母映射错乱，属提取工具 / 字体子集化 ToUnicode 映射问题，打印与渲染图上显示正确，复制 / 搜索不可靠；与试点相同。）审计修复后重生成，仍为 A4 黑白 43 页；pdftotext 提取 0 个 U+FFFD、0 个 NUL，`答案：`120、`讲解：`120；渲染抽查第 20 页（U5-19/20）、第 24 页（U6-07）、第 43 页（末页）均正常，复选框与文字同行。

与试点相比的版式改动：`build_pdf.py` 正文改左对齐（fpdf2 默认两端对齐会把“要记住的 3 点”里中英混排的长串中文撑出大空隙，第 2 页第 1 条已验证修复）。

## Token 用量

Xing 用量以本任务各次调用的实际输出为准（`~/workspace/teleai-yaodu/runs/usage.csv` 里 `xing_unit3` 等标签与其他并行批次重名，不能只按标签认领）。

| 调用 | 模型 | input | output | total |
|---|---|---|---|---|
| 起草 U3 | Xing4.1-Preview（effort none） | 785 | 1586 | 2371 |
| 起草 U4 | Xing4.1-Preview（effort none） | 761 | 2414 | 3175 |
| 起草 U5 | Xing4.1-Preview（effort none） | 811 | 2173 | 2984 |
| 起草 U6 | Xing4.1-Preview（effort none） | 883 | 2480 | 3363 |
| 起草 Recycle 1 | Xing4.1-Preview（effort none） | 771 | 2491 | 3262 |
| 起草 Recycle 2 | Xing4.1-Preview（effort none） | 822 | 11057 | 11879 |
| **Xing 小计** | | **4833** | **22201** | **27034** |
| dots 核对 37 次（含补核） | dots3-note-prev（thinking 关，temperature 0.0） | 25569 | 66105 | 91674 |
| 审计修复（2026-12-05） | —（assemble.py 本地修改 + 重组装 + 重生成 PDF，未调用模型） | 0 | 0 | 0 |
| 针对性复审（2026-12-05） | —（未调用模型） | 0 | 0 | 0 |
| **合计** | | | | **118708** |

浪费：

- **Xing Recycle 2 约 8,792 output token**：该单总 output 11,057 token（26,200 字符），选用部分（第 1-20 题 + 改写后的第 24、25 题）仅 5,366 字符（20.5%），其余第 21-23、26-30 题与第 31-100 题重复题全部丢弃。
- **dots 截断 5 批共 18,826 token**：U4-4、U5-1、U5-4、U6-1、U6-1a 的 5 次调用因 reasoning 过长、max_tokens 3000 内写不完结论，正文为空、无结论；相关题目已拆小重核通过。另有 1 次 U4-2 首轮截断（max_tokens 2500）未记入 CSV。
- 其余调用全部完成，无其他截断、无作废。

## 已知局限

- 只含第 3-6 单元与两个复习单元；与试点（第 1-2 单元）合起来才是三年级英语上册全册。
- 只出笔试题，不含听力题；字母书写与语音（26 个字母）未单独成题，只在句型里顺带。
- 阅读短文只用已学单词句型，句子偏短；第三人称单数（has / likes / She'd）按试点口径视为超纲，短文与题干里一律回避（U5-19/20 题干已改中文提问）。
- 音标只在个别讲解里提读音，未系统标注；字体缺 U+02D0，凡用音标均用 /ri:d/ 式写法，不用缺字形符号。
- Recycle 2 初稿循环退化丢弃 70 多题后，题型分布与原定略有出入：单项选择 8 道、连线 2 道、阅读 2 道，无独立情景对话题（对话类融入单项选择，如 Q12 Thank you — You're welcome）。
- dots 核对即使关 thinking 仍会输出很长 reasoning，常吃满 max_tokens；5 题一批有截断风险，拆到 2-3 题一批才稳定。
- 本批已做独立审计（原目录 `AUDIT_REPORT.md`，2026-12-05）与针对性复审（原目录 `REVIEW_REPORT.md`，2026-12-05）：Blocker 1 + Major 6 + Minor 12 全部改到位，复审通过、可存放。

## 已知局限 / 待后续打磨（复审非阻塞观察，不返工）

针对性复审新发现 3 条非阻塞观察（见原目录 `REVIEW_REPORT.md`“新发现问题”一节），无新的事实错误、无新的答案不唯一、无 PDF 缺字，本次不返工、直接存放，留待后续批次顺带处理：

- **N1（同类措辞残留，与 m11 同类）**：个别分题讲解仍用无限定绝对化表述——U5-03“milk……它是不可数食物，所以后面不能加 s”、U5-04“juice……它是不可数食物，后面不能加 s”、U5-07“milk 不可数，不能说 a milk”、U5-13/U5-14“bread/chicken 是不可数食物，后面不能加 s”、R2-15“milk 不能加 s，不能加 a”。审计 m11 只要求改 R2-08 与 U5 小结两处，两处已加“在本册里”限定；上述分题讲解是同一简化规则的重复表述，作为三年级简化教学本身没错，且小结处已有“在本册里”的总限定可作兜底，不构成事实错误。后续批次统一加限定，或保持现状（小结限定已覆盖）。
- **N2（边界情况，与 M4 同一严格逻辑）**：R1-05 选项 C the——“This is ______ eraser.” A. a　B. an　C. the，答案 B。按 M4 的严格标准，“This is the eraser.” 在特指语境下语法上也可成立，但本题是标准的 a/an 二选一练习，题干无特指语境，课堂惯例下答案明确为 B；全册仅此一处以 the 作选项。后续批次可顺手把 C 改为 `/`（与 U4-06/07 体例统一），也可维持现状。本次不计为问题。
- **N3（纯文字小瑕疵 2 处）**：R2-18 讲解“brother 是兄弟，别和 brother 拼错”句式同义反复（应为“别把 brother 拼错”）；U3-03 讲解“中间的 y像鼻子”——y 与“像”之间漏空格（排版小瑕疵）。均不影响答案与讲解正确性。
