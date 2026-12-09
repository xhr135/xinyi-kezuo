# Batch 21a — B 教师备课包 · 数学六年级下册 U1–U2（第 1–7 课）

心意课桌 B 教师备课包，六年级数学下册第一、二单元。课名与课号按 `~/workspace/rural-help/B-teacher-pack/batch21-lesson-plan.md` §2 一字不改；范围规则按 plan §4（不得早于）执行，综合实践“生活和百分数”不计入、不编入课号。

## 课表

| 课 | 单元 | 课名 | 例题与页码 |
|---|---|---|---|
| 1 | U1 负数 | 负数的认识 | 例1、例2 P2–3 |
| 2 | U1 负数 | 在直线上表示正、负数 | 例3 P5 |
| 3 | U2 百分数（二） | 折扣 | 例1 P8 |
| 4 | U2 百分数（二） | 成数 | 例2 P9 |
| 5 | U2 百分数（二） | 税率 | 例3 P10 |
| 6 | U2 百分数（二） | 利率 | 例4 P11 |
| 7 | U2 百分数（二） | 解决问题（购物方案选择） | 例5 P12；整理和复习 P13 并入本课（U2 只有 5 课时，整理和复习无独立课） |

每课十节：目标、重难点、逐分钟 0–39 分钟、板书、课堂练习 10 题、小测验 5 题、常见错误 5 个、课前准备、分层作业、给家长的话；另附每课一张独立可打印作业单（基础 5 + 提高 3 + 挑战 2，学生版 + 答案版）。题目全部原创（不抄课本原题），图形只用文字描述，无图片。

## 交付物

- `B_六年级数学下册备课包_六下U1-U2.md` / `.pdf`（主包，153 页）
- `作业单_第N课_<课名>.md`（7 份）+ 每课学生版 PDF（2 页）与答案版 PDF（2–3 页）：学生作业单共 14 页，答案作业单共 17 页
- `README.md`（本文件）、`TOKEN_USAGE.md`（用量明细）、`FIX_LOG.md`（全部生产修复）
- 生产脚本：`lesson_data.py`、`gen_prompts.py`、`run_xing_all.sh`、`check_xing.py`、`gen_dots.py`、`run_dots.py`、`gen_dots_pool.py`、`run_dots_pool.py`、`run_dots_fix21a.py`、`verify_answers.py`、`verify_assembled.py`、`verify_homework_assembled.py`、`assemble.py`、`build_pdf.py`、`build_homework_pdf.py`；日志与响应在 `runs/`，提示词在 `prompts/`，作废的 Xing 输出在 `runs/discarded/`。

## 验证结果（2026-12-08）

- **Python 独立重算**（`verify_answers.py`，不依赖模型输出）：**7148 项全部通过，0 失败**。覆盖全部练习/测验/分层/作业单/数字池答案、讲解算式、范围规则（plan §4）、题干去重与数字池复用规则。日志 `runs/verify_log.txt`。
- **Xing 扩写检查**（`check_xing.py`）：7 课均为 40/40 分钟，0 问题。
- **组装验证**（`verify_assembled.py`）：0 问题；**作业单空格核对**（`verify_homework_assembled.py`）：84 个已填空格，0 不符。
- **PDF 缺字检查**：全部 15 个 PDF 的 U+FFFD 缺字替换符数量均为 0。
- **dots 交叉核对**（dots3-note-prev，`--max-tokens 2500 --temperature 0.0 --thinking false`，批间 20 秒，全程无 HTTP 429）：
  - 主跑 84 批 / 245 项：发现 2 个真错（已在源数据修正并复核通过，见 FIX_LOG §2、§3），2 批截断（已重跑通过），其余 16 批“全部正确”均为启发式误报（推理已逐条读过）。
  - 数字池补核 19 批 / 56 项：0 真错，0 截断（5 批“全部正确”误报已逐条读过）。
  - 修正项复核 19 批 / 37 项：0 真错，0 截断（9 批“全部正确”误报已逐条读过）。
  - 审计后修复复核 1 批 / 2 项：全部正确，0 真错（见 runs/dots_fix_log.txt；另有 1 次误传提示词路径作废，total 132，计入 TOKEN_USAGE 浪费）。
  - dots 合计 123 批 / 340 次核对（301 项唯一），prompt 82731 / completion 113069 / total 195800。
- **Xing 重跑**：4 次（L3–L6，因 Fix #2 改动提示词）。Xing 合计 11 次调用，input 37837 / output 88076 / total 125913。
- **总用量**：Xing + dots 合计 total **321713**。用量明细与浪费见 `TOKEN_USAGE.md`。
- **审计后修复复核**（2026-12-08，AUDIT.md NOT PASS：3 Major + 5 Minor，见 FIX_LOG §10）：全部 8 项已在源头修复并重新验证通过——`verify_answers.py` 7148 项全部通过、0 失败；`check_xing.py` 7 课均为 40/40 分钟、0 问题；`verify_assembled.py` 0 问题；作业单空格核对 84 个、0 不符；主包 153 页、学生作业单 14 页、答案作业单 17 页，全部 15 个 PDF 的 U+FFFD 缺字替换符数量均为 0；组装后全文复查：“N-0=N”距离推导、“8867”、“挣的钱”、“。。”、“0+0=0”在主包与 7 份作业单中均为 0 处。

## 已知非阻塞局限

1. 课本页码中标 推断/† 的页在课文里未作事实陈述；范围字符串只引用例题与已确认页码，练习一/练习二只写题号不写页码。
2. L6 的 Xing 输出用的是首版（重跑版结构退化被弃用，见 FIX_LOG §6）；首版已按 Fix #2 格式修正 7 处，与现行数据一致，`check_xing` 与 `verify_assembled` 均通过。
3. L1 四分钟的 快生加餐/慢生扶一把 与 L3/L4 的 7 处算式是生产阶段在 Xing 输出里的直接修正（见 FIX_LOG §5、§7），未再重跑 Xing；修正内容不含新数字，均已通过 `check_xing` 与 `verify_assembled`。
4. 独立审计已完成（AUDIT.md，2026-12-08，NOT PASS：3 Major + 5 Minor），8 项已全部在源头修复并重新验证通过（见 FIX_LOG §10）；未入 release/、未推送。
