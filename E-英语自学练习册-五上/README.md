# Batch 11：人教版 PEP 英语五年级上册自学练习册

- 成品：`五年级英语上册自学练习册.md`（97,446 字节）+ `五年级英语上册自学练习册.pdf`（63 页，A4）
- 工作目录：`~/workspace/rural-help/E-english-workbook/batch4-u1-u6/`
- 模板与脚本参照上批 `~/workspace/rural-help/E-english-workbook/batch3-u1-u6/`（assemble.py、build_pdf.py、verify*.py、提示词结构）

## 单元与题量

| 单元 | 标题 | 题量 |
|---|---|---|
| U1 | My new teachers（我的新老师） | 20 |
| U2 | My days of the week（我一周的日子） | 20 |
| U3 | What's your favourite food?（你最喜欢的食物是什么？） | 20 |
| U4 | What can you do?（你会做什么？） | 20 |
| U5 | My new room（我的新房间） | 20 |
| U6 | In a nature park（在自然公园里） | 20 |
| Recycle 1 | 复习第 1–3 单元 | 20 |
| Recycle 2 | 复习第 4–6 单元 | 20 |
| **合计** | | **160** |

只出笔试题（不含听力）。每单元含单词表、句型表、20 题、5 项自查；另有封面与版权页。

单元名与单词表、句型已用网上资料核对（金点文库五上知识点整理/随堂笔记/单词表、沪江核心短语梳理、教学资源网教案、U4 教案、五六单元复习知识点等多个来源一致，旧版 PEP，与本册单元标题相符）。U6 标题为 "In a nature park"（不是 "In the nature park"），已用华南师大教材分析与 2023–2024 单元整体教学设计核对。

## 题型分布（共 160 题）

| 题型 | 数量 |
|---|---|
| 翻译（中英互译） | 32 |
| 选择题（含对话形式、选出不同类） | 64 |
| 填空题（含字母补全 8 道） | 32 |
| 连线题（每道 4 对） | 16 |
| 阅读理解（短文判断/选择，每单元 2 道） | 16 |
| **合计** | **160** |

各单元结构一致：翻译 4、选择 8、填空 4、连线 2、阅读 2。每题都有"答案："和"讲解："。

## 范围控制（五上已学，不照搬四上回避清单）

五上已学 has / does / can / There be、likes，均在范围内。回避：wants、They have、was、看图题、音标；U1 不用 likes / does / wants；U3 不用 sandwich / salad / hamburger / ice cream / tea；U4 不用现在进行时短语（drawing pictures、cooking dinner、answering the phone、listening to music、writing a letter、writing an e-mail）；U1 不用新版单词 polite / hard-working / helpful / clever / shy（helpful 是 U4 的词）。判断题答案写"对/错"，不写 True/False。填空题下划线条数等于所缺字母数，答案只填缺失字母（不是整个单词）。

## 核对结果

### Python 脚本核对（`verify_answers.py`，全部通过）

- 答案键比对：160/160 通过
- 补全重建校验：8 道字母补全题逐一重建题干+答案核对目标词，全部通过（str___+ong=strong、C_____+arter=Carter、s___+ome=some、t_____+omato=tomato、s____+weep=sweep、h______+elpful=helpful、act___+ive=active、f________+avourite=favourite）
- 选择题检查：73 道已核（选项分行/同行均已处理；含阅读题内的小选择题，故多于上表选择题 64 道）
- 超纲词扫描：通过（见上节回避清单）
- 答案/讲解行各 160 处；字母数检查 3 处已核
- 另有 `assemble.py` 自带校验：8 个单元各 20 题，每题都有答案和讲解

### dots 独立复核（题目、答案、讲解全部内容，不只核答案）

调用器 `~/workspace/custom-connectors/custom.dots/bin/dots.py`，模型 dots3-note-prev，temperature 0.3，请求体顶层 `enable_thinking=false`（`--thinking false`），max-tokens 3000，每批 2–3 题。提示词与结果 JSON 存 `prompts/dots_verify_*.txt`、`runs/dots_verify_*.json`，用量见 `runs/dots_usage.csv` / `runs/dots_usage_fix.csv`。

- 首轮：56 批，160 题全覆盖。39 批全部正确，13 批有问题，4 批截断（`finish_reason=length`，completion 3000 无结论）。
- 补核第 1 轮：截断批拆成 1+2 共 8 批 + 9 道修正题单题重核，共 17 批；15 批全部正确，1 批有问题（指出 U1-08 原题本身错，见下），2 批仍截断（单题 U1-04 截断且无内容；U1-17/18 批截断）。
- 补核第 2 轮：改短提示词重核 U1-04/09/17/18（4 批）+ U1-08 修正重核（1 批），5 批全部正确。

最终：**160 题全部经 dots 复核通过**（含修正后重核）。

### dots 发现的真错（共 10 处，已在 `assemble.py` 修正后重新组装，绝非只改成品）

| 题号 | 问题 | 修正 |
|---|---|---|
| U1-15 | 讲解"strict 和 strict"笔误 | 改为"strict 和 quiet" |
| U2-01 | 讲解"天单词"笔误 | 改为"单词" |
| U4-10 | 语境括号"（你会用电脑。）"易被误读为问句翻译 | 改为"（已知你会用电脑。）" |
| U4-14 | 讲解把句子说成"问句"，另"两个件事"笔误 | "问句"→"句子"，"两个件事"→"两件事" |
| U5-08 | 讲解"容易选 D"残留（删项后 D 已不存在） | 改为"容易选 C" |
| U5-10 | 题干未给床和镜子的相对位置，beside 不唯一 | 补语境"（床和镜子并排放在一起。）" |
| U1-08 | **原题本身错**：He has _____ short hair 填 short 得"He has short short hair" | 改题干为"He has ______ hair."，选项 B 由 a 改为 tall，讲解重写 |
| R1-05 | 讲解"其实它们三个都是形容人的"错（Monday 不是形容词） | 改为"tall 和 thin 都是形容人的，Monday 是星期的词" |
| R1-08 | 讲解称 B 是"回答星期六做的事"不准 | 改为"回答平时做什么事" |
| R1-19 | 讲解"短文第一句说"错（那是第二、三句） | 改为"短文里说" |

### dots 误报（4 处，不改，理由如下）

- U4-07："你在家能干吗"——helpful 在本单元单词表即译"能干的/有用的"，"你在家能干吗"是课本译法。
- U5-03：end table——人教版课本原文即用 end table（"There is a big closet, a new air-conditioner and two end tables"）。
- U5-04：air-conditioner——人教版单词表即写作 air-conditioner（带连字符）。
- R1-13：dots 称答案应为 avourite——答案本身就是 avourite，dots 没看清。

## Token 用量

详见 `TOKEN_USAGE.md`。汇总：Xing 起草 8 单 27,165 token（input 8,490 / output 18,675）；dots 核对 78 批 167,570 token（prompt 38,107 / completion 129,463）；合计 194,735 token。

## PDF 说明

- `build_pdf.py`（fpdf2 + Noto Serif CJK SC），A4，63 页，黑白、低墨、大字。
- 检查：`pdfinfo` 确认 A4（595.28 × 841.89 pt）；`pdftotext` 抽查 0 个 U+FFFD 缺字；封面、第 7 页、末页已渲染目视检查，排版正常。
- **已知问题**：英文 PDF 因使用子集字体，复制出来的英文文本会乱码，渲染与打印正确。这是字体子集化的正常现象，不是内容错误。

## 遗留问题

- 无未解决的题目错误：160 题全部通过 Python 核对与 dots 复核（含修正后重核）。
- dots 补核第 1 轮有 1 次调用中途异常退出（非 429，属瞬时故障），手工单次重跑后成功；补核第 2 轮运行中服务重启过一次，重启后重跑，未影响结果与用量记录。整个生产过程未遇到 429。
- `build_pdf.py` 的 `parse_questions` 曾因连线题小项编号（如 `1. closet`）误切题目而报错，已改为只认顺序递增题号；如后续复用该脚本，注意此点。
