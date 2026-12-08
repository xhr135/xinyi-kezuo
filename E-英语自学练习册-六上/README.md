# Batch 17-E：人教版 PEP 英语六年级上册自学练习册

- 成品：`六年级英语上册自学练习册.md`（106,719 字节）+ `六年级英语上册自学练习册.pdf`（63 页，A4）
- 工作目录：`~/workspace/rural-help/E-english-workbook/batch6-u1-u6/`
- 模板与脚本参照 Batch 14（五下）`~/workspace/rural-help/E-english-workbook/batch5-u1-u6/`（assemble.py、build_pdf.py、run_dots.py、verify_answers.py、提示词结构）

## 单元与题量

| 单元 | 标题 | 题量 |
|---|---|---|
| U1 | How can I get there?（我怎么到那儿？） | 20 |
| U2 | Ways to go to school（上学的方式） | 20 |
| U3 | My weekend plan（我的周末计划） | 20 |
| U4 | I have a pen pal（我有一个笔友） | 20 |
| U5 | What does he do?（他是做什么工作的？） | 20 |
| U6 | How do you feel?（你感觉怎么样？） | 20 |
| Recycle 1 | 复习第 1–3 单元 | 20 |
| Recycle 2 | 复习第 4–6 单元 | 20 |
| **合计** | | **160** |

只出笔试题（不含听力）。每单元含单词表、句型表、20 题、5 项自查；另有封面与版权页。

单元名已核对：2026-12-08 用多个独立来源核对（金点文库六上教学计划、21世纪教育网/有题库知识点汇总、学习迷常用表达、RSU 论文库 PEP Grade 6 Book 1、佛山南海实验小学单元分析、捷思课堂/城市学校网），计划原名全部正确，无纠正：U1 How can I get there?、U2 Ways to go to school、U3 My weekend plan、U4 I have a pen pal、U5 What does he do?、U6 How do you feel?，Recycle 1（复习第 1–3 单元）、Recycle 2（复习第 4–6 单元）。

## 题型分布（共 160 题）

| 题型 | 数量 |
|---|---|
| 翻译（中英互译） | 32 |
| 选择题（含对话形式） | 64 |
| 填空题（含字母补全 20 道） | 32 |
| 连线题（每道 4 对） | 16 |
| 阅读理解（短文判断/选择，每单元 2 道） | 16 |
| **合计** | **160** |

各单元结构一致：翻译 4、选择 8、填空 4、连线 2、阅读 2。每题都有"答案："和"讲解："。

## 范围控制（六上已学）

只用截至本单元的新版 PEP 已学词汇与语法：U1 方位与指路（next to、behind、in front of、turn left/right、go straight、How can I get to...?）；U2 交通方式（by bus/bike/car、on foot、slow down and stop、must/should）与红绿灯规则；U3 周末计划（be going to、have an art lesson、see a film、take a trip、buy a dictionary、visit my grandparents）与时间词（tomorrow、next week）；U4 笔友与爱好（pen pal、hobby、like + -ing、Does he...?、国家与城市）；U5 职业（postman、businessman、police officer、head teacher、fisherman、factory worker、What does he do?、Where does he work?、How does he go to work?）；U6 感受与建议（happy、sad、angry、afraid、worried、sick、should、see a doctor、take a deep breath、wear more clothes）。回避：看图题、音标、听力题；判断题答案写"对/错"，不写 True/False；填空题下划线条数等于所缺字母数，答案只填缺失字母（不是整个单词）。

## 组装时已修正的问题（源头在 assemble.py，不只改成品）

- R2 起草不完整（Xing 撞上 10000 max-output，只出 17 题，Q17 讲解陷入"请重新连"重复循环，Q18–Q20 缺失）：Q17 连线重写，补 1 道连线 + 2 道阅读。
- U3 草稿 Q5–Q12 是整段粘贴的句型表、无选项：8 道选择全部新写；Q17 右边缺"做作业"（左边 do homework 无匹配）→ 右边改为"做作业"。
- U1 草稿 Q13–Q16 四道字母补全全错（n_____+e=ne、r_____+i=ri、s_____+t=st、o_____+v=ov，拼不出目标词）：重写为 n___/ear、r____/ight、s_______/traight、o___/ver；Q9 题干只说"公园在电影院前面"却答 next to（无依据）→ 整题重写为 behind；Q17 右边"在科学博物馆的右边"无中生有 → "在右边"。
- U2 草稿 Q13/Q14 是句子翻译、占了填空位：重写为填空（bus / should）；Q15 f______+foot=ffoot、Q16 b______+bike=bbike → f___/oot、b___/ike。
- U4 草稿 Q13–Q16 下划线条数全错：改为 s___/ing、l____/ikes、l___/ive、c_________/ollecting（9 线）。
- U5 草稿 Q13 b________+boat=bboat、Q14 w________+worker=wworker → b___/oat、w_____/orker；Q19 短文"He goes to work by boat"与课本对话矛盾（He works on a boat. He goes to work by bike.）→ 改为 by bike。
- U6 草稿 Q5 模型自认题目不唯一、把废弃草稿与自言自语留在题块里：整题重写；Q13 题干"I want to eat something"指向 hungry、答案却是 sad：整题重写为 hungry；Q14–Q16 下划线错：t___/ake、w____/rong、b_/e。
- R1 草稿 Q7 是填空形式、占了选择位：改为选择题；Q8 左右都可能、讲解自认"没有别的信息说往哪边转"：加语境"电影院在左边"使 Turn left 唯一；Q20 笔误"Chen Jif"→"Chen Jie"。
- U2-9 洗牌写错答案字母：草稿选项 A. red / B. yellow / C. green、答案 B（yellow），洗牌条目把新答案写成 C（应为 A，yellow 洗到 A），讲解"填 yellow，选 C"自相矛盾——dots 首轮抓出，已改答案为 A、讲解为"填 yellow，选 A"。verify 手写答案键同步改 C→A。
- 选项洗牌：Xing 答案 overwhelmingly 是 A，逐单元重排选项顺序，答案字母与讲解里的字母引用同步改；洗牌漏换讲解结论句 8 处（U1-10、U5-05、U5-09、U5-10、U5-19、U6-09、R2-07、R2-12）与易错引用多处（U1-06、U1-12、U2-11、U2-19、R1-06、R1-10、R2-09、R2-11），verify 脚本抓出后全部在源头改回。终稿单字母答案分布：U1 A5/B4，U2 A5/B4，U3 B4/C5，U4 A2/B4/C3，U5 A4/B3/C2，U6 A2/B4/C3，R1 A3/B3/C3，R2 A2/B6/C2。

## 核对结果

### Python 脚本核对（`verify_answers.py`，全部通过）

- 答案键比对：160/160 通过（人工逐题读题干手写答案键）
- 补全重建校验：20 道字母补全题逐一重建题干+答案核对目标词，全部通过（near、right、straight、over、foot、bike、dictionary、bookstore、tomorrow、next、sing、likes、live、collecting、boat、worker、hungry、take、wrong、be）
- 选择题检查：73 道已核（选项互不相同、答案字母在选项内；含阅读题内的小选择题，故多于上表选择题 64 道）
- 讲解结论句检查：36 处已核（"所以选 X""只能选 X""直接对应选 X"等结论句与答案字母一致；"容易错的是选 X""一是选 X"等错项引用按句排除，不误报）
- 超纲词扫描：通过（见上节回避清单）
- 答案/讲解行各 160 处；字母数检查 5 处已核；U+FFFD 检查：0 处
- 另有 `assemble.py` 自带校验：8 个单元各 20 题，每题都有答案和讲解

### dots 独立复核（题目、答案、讲解全部内容，不只核答案）

调用器 `~/workspace/custom-connectors/custom.dots/bin/dots.py`，模型 dots3-note-prev，temperature 0.3，请求体顶层 `enable_thinking=false`（`--thinking false`），max-tokens 3000，每批 2–3 题。提示词与结果 JSON 存 `prompts/dots_verify_*.txt`、`runs/dots_verify_*.json`，用量见 `runs/dots_usage.csv` / `runs/dots_usage_fix.csv`。

- 首轮：56 批，160 题全覆盖。47 批全部正确，7 批有问题，2 批截断（`finish_reason=length`，无结论）。
- 修正轮：7 道修正题单题重核 + 2 个截断批拆成 6 道单题重核，共 13 个目标、15 次调用（含 2 次重跑：U4-04 首查截断、R2-12 首查有问题）；13 个目标全部正确通过。
  - 修正轮第 1 次跑：U4-04 截断（finish_reason=length），R2-12 指出新问题（讲解"to 常用于 be afraid of 后面"错误）。
  - R2-12 修正后与 U4-04 一并重核，2 次调用全部正确。

最终：**160 题全部经 dots 复核通过**（含修正后重核）。

### dots 发现的真错（共 8 处，已在 `assemble.py` 修正后重新组装，绝非只改成品）

| 题号 | 问题 | 修正 |
|---|---|---|
| U1-18 | 讲解把 next to 拆字直译："next 是'旁边'，to 是'到'"，to 在此不是"到" | 改为"next to 是固定短语，意思是'挨着；紧邻'，不用一个个字拆开翻" |
| U2-09 | 答案 C 错：yellow 洗到 A，答案应为 A；讲解"填 yellow，选 C"自相矛盾 | 答案改为 A，讲解改为"填 yellow，选 A"；verify 答案键同步改 C→A |
| U4-02 | 题干只让写"读故事"这个短语，答案 reading stories 错；讲解无端引入 like/-ing | 答案改为 read stories，讲解整段重写（read + stories，去掉 like/-ing 推理） |
| U4-04 | 题干只让写"去远足"这个短语，答案 going hiking 错；讲解称"两个动词都要变 -ing"错 | 答案改为 go hiking，讲解重写（固定短语 go hiking，go 用原形） |
| U4-16 | 讲解"考 like 后面跟 -ing 的用法"，题干是 My hobby is...，无 like | 改为"考 hobby 后面跟 -ing 的用法" |
| U5-06 | 讲解把 What does he do? 译成"她是做什么工作的？"（题干已改为"他"） | 改为"他是做什么工作的？" |
| R1-10 | 讲解"觉得 see 是'看'就选 B"，洗牌后 see 是 A | 改为"就选 A" |
| R2-12 | 讲解"to 常用于 be afraid of 后面"错误：be afraid of 后面跟的是 of，不是 to | 改为"to 不能跟在 angry 后面，be afraid of 后面跟的是 of，不是 to" |

注：U4-02 与 U4-04 的"去 -ing"只针对裸短语翻译题；U4 连线题与单词表里的爱好短语仍用课本形式 reading stories / going hiking（like 后面跟 -ing），两者不矛盾。

### dots 误报（0 处）

首轮与修正轮指出的 8 处问题经逐字复核全部成立，无误报。

## Token 用量

详见 `TOKEN_USAGE.md`。汇总：Xing 起草 8 单 38,234 token（input 9,731 / output 28,503），另有废弃首版 U1 草稿 3,683 token；dots 核对 71 批 153,594 token（prompt 38,211 / completion 115,383）；合计 195,511 token。

## PDF 说明

- `build_pdf.py`（fpdf2 + Noto Serif CJK SC），A4，63 页，黑白、低墨、大字。
- 检查：`pdftotext` 全文抽查 0 个 U+FFFD 缺字；答案/讲解各 160 处；8 个单元标题、"练习题"×8、"自查清单"×8 全部在位；英文抽查提取正常（如封面 "How can I get there?"）。
- PDF 构建环境：`/tmp/pdf-venv/bin/python`（fpdf2 2.9.0）；`/tmp` 会被清理，若 venv 丢失需重建（`python3 -m venv /tmp/pdf-venv && /tmp/pdf-venv/bin/pip install fpdf2`）。

## 遗留问题

- 无未解决的题目错误：160 题全部通过 Python 核对与 dots 复核（含修正后重核）。
- 首轮运行中途被系统重启中断（约 27 分钟处，已跑 38/56 批），非 429；重跑后断点续跑完成，未影响结果与用量记录。整个生产过程未遇到 429。
- `verify_answers.py` 的讲解结论句扫描：分号前后常是同一句"容易错"列举，扫描按句号切句、不按分号切；"容易错"句内只认"所以选/只能选/直接对应选"引导的结论。
- `verify_answers.py` 的字母数检查正则会把 "J-a-n-u-a-r-y，一共 7 个字母" 从小写 a 起匹配而误报（Batch 14 教训），本批未用这种写法。
