# Batch 14-E：人教版 PEP 英语五年级下册自学练习册

- 成品：`五年级英语下册自学练习册.md`（101,626 字节）+ `五年级英语下册自学练习册.pdf`（62 页，A4）
- 工作目录：`~/workspace/rural-help/E-english-workbook/batch5-u1-u6/`
- 模板与脚本参照 Batch 11（五上）`~/workspace/rural-help/E-english-workbook/batch4-u1-u6/`（assemble.py、build_pdf.py、verify*.py、提示词结构）

## 单元与题量

| 单元 | 标题 | 题量 |
|---|---|---|
| U1 | My day（我的一天） | 20 |
| U2 | My favourite season（我最喜欢的季节） | 20 |
| U3 | My school calendar（我的学校日历） | 20 |
| U4 | When is the art show?（画展什么时候办？） | 20 |
| U5 | Whose dog is it?（这是谁的狗？） | 20 |
| U6 | Work quietly!（保持安静！） | 20 |
| Recycle 1 | 复习第 1–3 单元 | 20 |
| Recycle 2 | 复习第 4–6 单元 | 20 |
| **合计** | | **160** |

只出笔试题（不含听力）。每单元含单词表、句型表、20 题、5 项自查；另有封面与版权页。

单元名与单词表、句型已核对：协调员 2026-12-08 用 4 个独立来源核对（21cnjy、hztjbk 2024–2025、夜雨聆风 2026-10-26、mdblog 2026-07-30），本批另用网上资料复核词表与句型（金点文库、21世纪教育网、人教社教案、内蒙古智慧教育平台、夜雨聆风、5432教案网）。新版 PEP 标题：U1 是 "My day"（不是旧版 "This is my day"）；U4 是 "When is the art show?"（不是 "When is Easter?"），覆盖四月特殊日子与五月学校活动（画展 May 1st、读书节 May 5th）；U5 是 "Whose dog is it?"（不是旧版 "Look at the monkeys"）；U6 是 "Work quietly!"（不是旧版 "A field trip"）。

## 题型分布（共 160 题）

| 题型 | 数量 |
|---|---|
| 翻译（中英互译） | 32 |
| 选择题（含对话形式） | 64 |
| 填空题（含字母补全 14 道） | 32 |
| 连线题（每道 4 对） | 16 |
| 阅读理解（短文判断/选择，每单元 2 道） | 16 |
| **合计** | **160** |

各单元结构一致：翻译 4、选择 8、填空 4、连线 2、阅读 2。每题都有"答案："和"讲解："。

## 范围控制（五下已学）

只用截至本单元的新版 PEP 已学词汇与语法：U1 四词短语（do morning exercises、eat breakfast/lunch/dinner、have English class、play sports、clean my room、go for a walk、go shopping、take a dancing class）与频率副词（always/usually/often/sometimes）；U2 四季与活动词、which/best、Because…；U3 月份、学校活动（sports meet、Easter party、school trip、singing contest）、will；U4 序数词（first–thirty-first）与 When is…? / It's on…；U5 名词性物主代词（mine/yours/his/hers/ours/theirs）与 Whose…?；U6 现在进行时与公共场所规则（Talk quietly、Keep your desk clean、keep to the right、take turns）。回避：看图题、音标、听力题；判断题答案写"对/错"，不写 True/False；填空题下划线条数等于所缺字母数，答案只填缺失字母（不是整个单词）。

## 组装时已修正的问题（源头在 assemble.py，不只改成品）

- U5 起草不完整（Xing 撞上 10000 max-output，只出 19 题，Q19 讲解陷入重复循环，Q20 缺失）：Q19 连线重写，补 1 道连线 + 2 道阅读。
- U3 草稿 Q5–Q18 是 7 对重复判断题，无选择/填空/阅读：只保留翻译 Q1–Q4 与连线 Q19–Q20，选择 8、填空 4、阅读 2 全部新写。
- U2 草稿无阅读题：补写 2 道；U4 草稿 3 道阅读，删 Q19，补 1 道选择（母亲节在五月第二个星期天）；R1 草稿 3 道阅读，删 Q19，补 1 道选择。
- U1-13 "b________"+reakfast 拼不出 breakfast（b+rea）→ 答案改为 reakfast；U1-12 "e________"（8 线）与 evening（7 字母）不符 → "eve____"+ning；U2-15 草稿答案 nowma 是错的（s+nowma= snowma，拼不出 snowman）→ 答案改为 nowman，题干 6 条线；U4-14 讲解称"four—fifth"错 → fourth；U5-04 答案"hers；hers"重复（题干只有一个空）→ hers。
- U4 洗牌串题：Q6 与 Q11 选项行相同，洗牌对错配到对方身上（Q6 只换了选项和答案、讲解未换；Q11 只换了讲解），verify 脚本抓出后改回：Q6 讲解也换字母，Q11 讲解恢复原样。
- U3-13/14 讲解"J-a-n-u-a-r-y，一共 7 个字母"被字母数检查误判（正则从小写 a 起匹配），改为不带连字符的拼写。
- 选项洗牌：Xing 答案 overwhelmingly 是 A，逐单元重排选项顺序，答案字母与讲解里的字母引用同步改；终稿单字母答案分布：U1 A3/B3/C3，U2 A3/B3/C3，U3 A3/B4/C2，U4 A6/B2/C2，U5 A3/B3/C3，U6 A3/B3/C2，R1 A4/B4，R2 A3/B4/C1/D1。

## 核对结果

### Python 脚本核对（`verify_answers.py`，全部通过）

- 答案键比对：160/160 通过（人工逐题读题干手写答案键）
- 补全重建校验：14 道字母补全题逐一重建题干+答案核对目标词，全部通过（breakfast、evening、dinner、snowman、best、golden、because、January、December、first、second、swimming、having、fourth）
- 选择题检查：71 道已核（选项互不相同、答案字母在选项内；含阅读题内的小选择题，故多于上表选择题 64 道）
- 超纲词扫描：通过（见上节回避清单）
- 答案/讲解行各 160 处；字母数检查 7 处已核
- 另补扫：全部讲解里的"选 X"结论句与答案字母逐一比对，0 处不符（见下节 U3 洗牌漏换教训）
- 另有 `assemble.py` 自带校验：8 个单元各 20 题，每题都有答案和讲解

### dots 独立复核（题目、答案、讲解全部内容，不只核答案）

调用器 `~/workspace/custom-connectors/custom.dots/bin/dots.py`，模型 dots3-note-prev，temperature 0.3，请求体顶层 `enable_thinking=false`（`--thinking false`），max-tokens 3000，每批 2–3 题。提示词与结果 JSON 存 `prompts/dots_verify_*.txt`、`runs/dots_verify_*.json`，用量见 `runs/dots_usage.csv` / `runs/dots_usage_fix.csv`。

- 首轮：56 批，160 题全覆盖。40 批全部正确，13 批有问题，3 批截断（`finish_reason=length`，无结论）。
- 补核第 1 轮：截断批拆成 1+2 共 6 批 + 15 道修正题单题重核，共 21 批；15 批全部正确，2 批仍截断（U5-07、U3-06），2 批有新问题（U1-04、U3-02 的修正措辞本身不准），2 批是 dots 误报（见下）。
- 补核第 2 轮：改短提示词重核 U5-07、U3-06（2 批）+ U1-04、U3-02 修正重核（2 批），4 批全部正确。

最终：**160 题全部经 dots 复核通过**（含修正后重核）。

### dots 发现的真错（共 17 处，已在 `assemble.py` 修正后重新组装，绝非只改成品）

| 题号 | 问题 | 修正 |
|---|---|---|
| U2-08 | 讲解称"问句里没有 season 这个词"，但题干 "______ is your favourite season?" 里有 season | 改为"这里问的是'什么'" |
| U2-12 | 讲解称"看到回答里有 because 就选 because"，但选项里没有 because | 改为"就想用 because 来问" |
| U2-14 | 讲解称 best"三个字母""三个音节"，实际四个字母、一个音节 | 改为"四个字母 b-e-s-t，一个音节" |
| U2-19 | 答案"对"错：短文只说 Mike 喜欢春天、能在春天种树，未说种树是喜欢的原因 | 答案改为"错"，讲解重写 |
| U3-02 | 讲解"October 和 October 的发音里都有 'oc'"重复笔误 | 先改为"October 的发音里有 'oc'"，补核指出"发音里有 oc"仍不准，再改为"October 的拼写中有 'oc'" |
| U3-06 | 讲解结论"所以选 A"与洗牌后答案 B 不符 | 改为"所以选 B" |
| U3-07 | 讲解结论"所以选 A"与洗牌后答案 C 不符 | 改为"所以选 C" |
| U3-09 | 讲解结论"所以选 A"与洗牌后答案 B 不符 | 改为"所以选 B" |
| U3-11 | 讲解结论"选 A"与洗牌后答案 C 不符 | 改为"选 C" |
| U3-12 | 讲解结论"选 A"与洗牌后答案 B 不符 | 改为"选 B" |
| U3-17 | 讲解称 sports meet 里 meet 是"聚会" | 改为"meet 在这里是'运动会、比赛'的意思" |
| U3-20 | 讲解称"A 的 April 是聚会在的月份""C 的 May 是另一个旅行的月份"，短文未提 April 或 May | 改为"A 的 April 和 C 的 May 在短文里都没有出现" |
| U4-17 | 讲解称 twelfth 是"十二" | 改为"第十二" |
| U4-19 | 讲解称"短文第一句说 My birthday is on April 4th"，实际是第二句（第一句是 Hello! I am Mike.） | 改为"短文第二句说" |
| R1-13 | 题干是陈述句，讲解称"说明是问什么时候起床的频率" | 改为"这是一个陈述句，不是问句" |
| U1-04 | 讲解称 for 是"为了；去"，"去"不属于 for（"去"来自 go） | 改为"for 在这里表示目的" |
| U3-02（再修） | 见上表 U3-02 行 | "发音里有 'oc'"→"拼写中有 'oc'" |

教训：U3 的 5 处讲解字母错是洗牌漏换——洗牌只换了选项顺序、选项字母分析与答案字母，漏换讲解结论句。已补扫全部讲解"选 X"与答案一致（0 处不符）；今后洗牌须把结论句一并换掉，或洗牌后跑一次讲解字母一致性扫描。

### dots 误报（1 处，不改，理由如下）

- U1-06：dots 称讲解中"hives"拼写错误——全文没有"hives"一词，讲解讨论的是"haves"（has 不能写成 haves，因为 has 已经加了 -s），dots 看错词。

### 生产期误判纠正（审计发现，存放版更正）

- U5-04：生产期曾把 dots 的"our"异议记为误报。独立审计裁定该异议实质成立（M4）："我们的"无后接名词时 ours 与 our 两可，题干必须消歧。已在审计修复轮改到位：题干改为"我们的（后面不加名词）"，单词表 ours/our 分别注明"（后面不加名词）/（后面加名词）"。生产期上表"误报 2 处"应为 1 处，U5-04 不计入。

## Token 用量

详见 `TOKEN_USAGE.md`。汇总：Xing 起草 8 单 36,525 token（input 9,407 / output 27,118）；dots 核对 81 批 176,624 token（prompt 39,899 / completion 136,725）；生产合计 213,149 token。审计修复轮 dots 25,683 token（12 批 24,792 + S1 补充单题 891；Xing 0；审计与复审均为 0 token）。**全批合计 238,832 token**（Xing 36,525 + dots 202,307）。

## PDF 说明

- `build_pdf.py`（fpdf2 + Noto Serif CJK SC），A4，62 页，黑白、低墨、大字。
- 检查：`pdftotext` 抽查 0 个 U+FFFD 缺字；英文抽查（如第 31 页）提取正常；逐页尾检查，无孤儿标题（"练习题""自查清单""句型表"等标题不再单独留在页尾——`build_pdf.py` 已加换页保护）。
- PDF 构建环境：`/tmp/pdf-venv/bin/python`（fpdf2 2.9.0）；`/tmp` 会被清理，若 venv 丢失需重建（`python3 -m venv /tmp/pdf-venv && /tmp/pdf-venv/bin/pip install fpdf2`）。

## 遗留问题

- 审计与复审已完成，可存放：独立审计 NOT PASS（3 blocker + 5 major + 6 minor，见 AUDIT_REPORT.md），修复轮 14 项全部在源头修到位并经 dots 重核通过；首次复审 NOT PASS（唯一性复扫漏网新增 major S1：U5-02 their/theirs 两可），补充修复后 dots 单题重核通过；补充复审 PASS，可存放。审计修复轮 dots 25,683 token（Xing 0）。
- 复审非阻塞观察（不返工、直接存放）：R2 连线题仍把 theirs 注释为单字"他们的"，与 U5 单词表的三字注释"他们的；她们的；它们的"不一致，属既有体例不一致，答案本身无错，待后续打磨时统一。
- 无未解决的题目错误：160 题全部通过 Python 核对与 dots 复核（含修正后重核）。
- 补核第 1 轮首次运行中途被系统 SIGTERM 终止（约 16.5 分钟处，已跑 16/21 批），非 429；重跑后断点续跑完成，未影响结果与用量记录。整个生产过程未遇到 429。
- `verify_answers.py` 的字母数检查正则会把 "J-a-n-u-a-r-y，一共 7 个字母" 从小写 a 起匹配而误报，组装时已避开这种写法；如后续复用该脚本，注意大写首字母的连字符拼写别直接跟"一共 N 个字母"。
