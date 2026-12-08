# Batch 20-E：人教版 PEP 英语六年级下册自学练习册

- 成品：`六年级英语下册自学练习册.md`（80,290 字节）+ `六年级英语下册自学练习册.pdf`（49 页，A4）
- 工作目录：`~/workspace/rural-help/E-english-workbook/batch7-u1-u4/`
- 模板与脚本参照 Batch 17（六上）`~/workspace/rural-help/E-english-workbook/batch6-u1-u6/`（assemble.py、build_pdf.py、run_dots.py、verify_answers.py、提示词结构）

## 单元与题量

| 单元 | 标题 | 题量 |
|---|---|---|
| U1 | How tall are you?（你多高？） | 20 |
| U2 | Last weekend（上个周末） | 20 |
| U3 | Where did you go?（你去哪儿了？） | 20 |
| U4 | Then and now（那时和现在） | 20 |
| Recycle 1 | 复习第 1–2 单元 | 20 |
| Recycle 2 | 复习第 3–4 单元 | 20 |
| **合计** | | **120** |

只出笔试题（不含听力）。每单元含单词表、句型表、20 题、5 项自查；另有封面与页脚版权行（心意课桌 · 免费开源 · CC BY · 无需注册）。

单元名已核对：2026-12-08 用 2 个独立来源核对（qxys.org.cn 人教 PEP 六年级下册教学计划 PDF、jindyey.com 六下新版课文 + 单词表），计划原名全部正确，无纠正：U1 How tall are you?、U2 Last weekend、U3 Where did you go?、U4 Then and now，Recycle 1（复习第 1–2 单元）、Recycle 2（复习第 3–4 单元）。

注意：六下只有 4 个单元 + 2 个 Recycle = 6 节，总题量 6 × 20 = **120 题**，不是 160 题（160 是六上的 8 节）。

## 题型分布（共 120 题）

| 题型 | 数量 |
|---|---|
| 翻译（中英互译） | 24 |
| 选择题（含对话形式） | 48 |
| 填空题（含字母补全 14 道） | 24 |
| 连线题（每道 4 对） | 12 |
| 阅读理解（短文判断/选择，每单元 2 道） | 12 |
| **合计** | **120** |

各单元结构一致：翻译 4、选择 8、填空 4、连线 2、阅读 2。每题都有“答案：”和“讲解：”。

## 范围控制（六下已学）

只用截至本单元的新版 PEP 已学词汇与语法：U1 比较级（taller、shorter、younger、older、longer、bigger、smaller、heavier、stronger、How tall are you?、taller than）；U2 过去时（washed、slept、watched、cleaned、played、stayed、Last weekend、What did you do?）；U3 过去时出行（went、rode、saw、ate、took、Where did you go?、How did you go?、by train/plane）；U4 过去与现在对比（was/were、could/couldn't、There was/were、Then and now、could you...?、didn't like... before）。回避：看图题、音标、听力题；判断题答案写“对/错”，不写 True/False；填空题下划线条数等于所缺字母数，答案只填缺失字母（不是整个单词）；U1 禁用一切过去时，U2 禁用 U3–U4 词汇，U4 禁用六上职业/爱好词。

## 组装时已修正的问题（源头在 assemble.py，不只改成品）

- U1 草稿 Q1/Q7/Q12 重写；Q13–Q16 改为字母补全（younger、longer、taller、bigger）；Q17 答案错（longer—更短的、smaller—更大的）已改对。
- U2 草稿 Q15 现在时提问重写为字母补全 slept；Q13 改为字母补全 washed。
- U3 草稿 Q11 与 Q6 重复，重写；Q13 答案 o→ode（r___+o=ro 拼不出 rode）；Q20 “去三亚坐飞船”不合常理，重写为 Zip to the moon。
- U4 草稿 Q14 “I ______ like winter before” + couldn't 语义不通，重写为 “I ______ go cycling in winter before”。
- R1 草稿 Q4 用 whose（超纲），重写为 “He is taller than me”。
- R2 草稿 Q1 题干含英文答案，重写；Q5 两个选项都对（rode a horse 与 saw lots of grapes 都在吐鲁番做过），C 改为 went swimming；Q6 对话不通，重写为 moon/by spaceship；Q8 推理太弱，重写；Q16 答案 y-e-a-r-s 应为 years；Q19 三亚 + 吐鲁番歧义，已修；Q18 “食堂”→“饭厅”（与 U4 一致）。
- 选项洗牌：Xing 答案 overwhelmingly 是 A，逐单元重排选项顺序，答案字母与讲解里的字母引用同步改。终稿单字母答案分布：U1 A2/B4/C3，U2 A3/B4/C2，U3 A3/B4/C2，U4 A3/B3/C3，R1 A3/B4/C2，R2 A4/B2/C3。

## 核对结果

### Python 脚本核对（`verify_answers.py`，全部通过）

- 答案键比对：120/120 通过（人工逐题读题干手写答案键）
- 补全重建校验：14 道字母补全题逐一重建题干 + 答案核对目标词，全部通过（younger、longer、taller、bigger、washed、slept、rode、went、library、stars、heavier、cleaned、rode、ate）
- 选择题检查：54 道已核（选项不重复、答案字母有效）
- 讲解结论句检查：30 处已核（讲解里“选 X”与答案字母一致）
- 超纲词扫描：通过（禁词表：看图、音标、True、False、whose、going to、hobby/hobbies、pen pal、postman、businessman、scientist、factory、university、science museum、post office、bookstore、cinema、hospital、be going to）
- 答案/讲解行各 120 处；字母数检查 12 处已核；U+FFFD 检查 0 处

### dots 交叉核对（`run_dots.py` / `run_dots_fix.py`，模型 dots3-note-prev，temperature 0.3，thinking 关）

- 首轮：42 批（每批 2–3 题），34 批全部正确，6 批指出问题（6 处真实错误），2 批截断（finish_reason=length，需单题重核）。无 HTTP 429。
- 修正轮第 1 次：12 次单题调用（6 道修正题 + 2 个截断批拆成的 6 道单题），10 次全部正确，2 次指出问题：R2-07 讲解新问题（真实，已再修）、U4-13（误报，见下）。
- 修正轮第 2 次：2 次单题调用，R2-07 全部正确；U4-13 再次被 flag（误报确认，见下）。
- dots 共 56 次调用，prompt 29,819 / completion 96,363 / total 126,182。

### dots 抓出的真实错误（7 处，均在 assemble.py 源头修正并重核通过）

1. U1-01：讲解“中文说‘更年轻的’是 younger”表述别扭 → “‘更年轻的’用英文说是 younger”。
2. U4-06：整题重写。草稿 “Could you see stars at night? — Yes, I like the stars.” 不能直接回答 Could you...? 问句（课本对话原文如此，但作为考题会教错回答模式）；改为 “— Could you see stars at night? — ______ / A. Yes, I could. / B. Yes, I like the stars. / C. No, I couldn't ride my bike well. / 答案：A”，讲解讲清 Could you...? 用 could/couldn't 回答。
3. U4-17：讲解“grass 和 hill 都是 g 开头”错（hill 是 h 开头）→ “容易错的是把 grass 和 hill 搞混”。
4. U4-20：讲解加了短文没有的信息“因为冬天太冷” → 删去。
5. R1-08：讲解“Did you...? 是‘Did 你……？’”是错误的中式直译 → “你……了吗？”。
6. R2-07：题干用学校旧事接 “How about now?”，与冬天爱好答案主题不匹配 → 题干改为 “— I didn't like winter before. — How about now?”。
7. R2-07（修正轮新发现）：讲解“选项 A 和 C 说的都是过去学校的样子”不精确——选项 C “There was only one small building on a hill” 说的是山上的建筑，不是学校 → 改为分述 A（以前学校没有图书馆）、C（山上以前只有一座小楼），“都是过去的事，was 是过去时，回答不了 now”。

### dots 误报（1 处，未改动，证据在案）

- U4-13（字母补全 library）：dots 两次称讲解“答案是 ibrary”拼写错误，但给出的“正确应为”与原文是同一个词。字节级核实：答案行与讲解里的 “ibrary” 均为 0x69 0x62 0x72 0x61 0x72 0x79，恰好等于 library 去掉首字母 l（verify_answers.py 补全重建校验亦已通过，6 条下划线 = 6 个缺失字母）。属模型对非常见字母串的误判，未改动。

## 独立审计后修正（2026-12-08，审计 NOT PASS：0 blocker / 3 major / 5 minor，8 项全修）

全部在 `assemble.py` 源头修正后重组装、重建 PDF，未改其他内容（见下 diff 核对）。无新增 dots/Xing 调用，新增 token 0。

### Major（3 项）

- **M1 R2-09**：讲解“did 已经表示过去了，后面的动词要回到原形，所以答案用 went fishing”自相矛盾（went 是过去式不是原形）。改为“问句里 did 后面跟的是动词原形 do，回答说的是上个月做的事，要用过去式，所以答案用 went fishing，选 C。”（`R2_FIXES`，只换前半句，后半句留给洗牌步骤处理；答案 C 不变。）
- **M2 R2-19**：讲解“选项 B 的 Turpan 是艾米在另一篇课文里骑马的地方”两处都错（骑马的是 John，不是 Amy；Turpan 看见葡萄、吃羊肉串）。改为“选项 B 的 Turpan 是课文里 John 去过的地方（在那里看见了许多葡萄、吃了羊肉串），这篇短文里没出现”。答案 A（Sanya）不变。
- **M3 R2-05**：讲解“课文里 Amy 在天山骑了马”张冠李戴（课文 U3 Part A：John 去天山骑马，Amy 去三亚）。改为“课文里 John 在天山骑了马”。答案 A 不变。

### Minor（5 项）

- **m1 U1-19**：对/错题讲解称“容易错的是选 B”，本题无 A/B 选项。改为“容易错的是选'错'”。（只改 Q19 句，1.55 米；Q20 有 A. 对 / B. 错选项，其“选 B”不动。）
- **m2 U1-03**：讲解“因为鞋是两双要用复数”错（一双鞋不是两双）。改为“因为鞋是成双的，要用复数 shoes”。
- **m3 U2-01**：讲解称“How was your weekend? 后面回答时也会说 last weekend”错（标准回答是 It was good）。改为举例“What did you do last weekend? 里就有 last weekend”。
- **m4 R2-11**：讲解称 so“前后两句是一回事”。改为“so 是'所以'，前一句是原因（个子矮），后一句是结果（骑不好车）”。
- **m5 R2 Q7–Q12**：对话破折号粘住选项 A（“—A.”，5 处）。答句破折号独立成行（“— ______”），选项 A 另起一行，与 U1–U4 格式一致；PDF 中渲染为“— ______ A. …”，破折号与 A 已分开，与 U4-06 等对话题一致（本 PDF 按宽度重排题干行，U1–U4 对话题亦同）。

### 脚本加强（审计附注）

- `verify_answers.py` 新增 3c 检查“容易错选 X 选项存在性”：含“容易错”的句子里“选 X”的字母必须真实存在于本题选项中（对/错题无字母选项，任何字母引用都报错）。先在修前成稿上验证：19 处已核，仅 U1-19 一处报错，确认能抓到 m1 类错误；修后 18 处已核，全部通过。未弱化任何已有检查。

### 修正后复核

- `verify_answers.py` 全部通过：答案键 120/120、补全重建 14 道、选择题 54 道、讲解结论句 30 处、“容易错选 X”18 处、超纲词通过、答案/讲解行各 120、字母数 12 处、U+FFFD 0。
- PDF 重建：49 页；`pdftotext` 核对：U+FFFD 0、答案 120、讲解 120、6 节标题 + 6 自查清单齐全、“—A.”类粘连 0 处。
- md diff（修前 vs 修后）：仅 12 处改动，全部对应上述 8 项（m5 每处 1 行变 2 行，文件 1036→1041 行），无其他内容变化。

## Token 用量

详见 `TOKEN_USAGE.md`。Xing 起草 6 单：input 8,212 / output 15,129 / total 23,341；dots 核对 56 次调用：total 126,182；合计 149,523。Xing tokens 2027-01-04 11:05 到期，未开 pay-as-you-go。

## 已知局限（不影响使用）

- 只出笔试题，不含听力；无插图题（按六下新版 PEP 范围与本系列体例）。
- U4-06 的 Could you...? 问句在课本对话原文中确实用 “Yes, I like the stars.” 回答；本题为避免教错回答模式而改写，讲解中未注明原文差异（教师使用时可自行说明）。
- dots 对 U4-13 的两次误报已记录在案，未改动原文；独立审计时可直接复核该题字节。
- PDF 49 页（预期约 50–60 页，因下册题量 120 题、少于上册 160 题）。
