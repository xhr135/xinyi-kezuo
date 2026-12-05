# E 试点：小学三年级英语上册自学练习册

项目名：**心意课桌**（小红书账号名、公开邮箱前缀同名；公开邮箱暂定 xinyi-kezuo@muse.ai，未印在 PDF 内）

## 包含内容

| 文件 | 说明 |
|---|---|
| `三年级英语上册自学练习册_试点.md` | Markdown 源码（成稿，由 assemble.py 生成） |
| `三年级英语上册自学练习册_试点.pdf` | 可打印 PDF，A4、黑白、13 页 |
| `assemble.py` | 组装脚本（应用人工修正 + 审计修正 + 拼接小结/自查清单，含题数与答案行校验；**修正的源头，改讲解只改这里再重新生成**） |
| `build_pdf.py` | PDF 生成脚本（fpdf2 + Noto Serif CJK SC；复选框固定宽小格 + 文字同行） |
| `prompts/` | 发给 Xing 的原始提示词、dots 核对提示词 |
| `runs/` | Xing 初稿、dots 核对 JSON、人工修正记录 `fixes.md` |

## 2 个单元

- **第 1 单元 Hello!（你好！）**：20 题。单词 pen、pencil、pencil box、ruler、eraser、crayon、book、bag、no、your；句型 Hello! / Hi!、I'm...、What's your name? / My name is...、Goodbye! / Bye!、I have a/an... / Me, too.、Show me / Open / Close your...、Carry your bag.
- **第 2 单元 Colours（颜色）**：20 题。单词 red、yellow、green、blue、purple、white、black、orange、pink、brown、ok、mum、flower；句型 Good morning! / Good afternoon!、This is...、Nice to meet you. / ...too.、Colour it...、I see...、Show me...。

每单元结构：知识点小结（单词表、句型表、要记住的 3 点）→ 20 道题（每题答案 + 大白话中文讲解）→ 5 项自查清单。题型：中英互译、单项选择、填空、连线、情景对话、阅读小短文。只出可打印的笔试题，不出听力题。

单元内容先用 browser.search 核对过人教版 PEP 三年级上册真实目录和单词/句型，不是凭印象编的（U1 文具词与 I have a/an、U2 颜色词与 I see / Colour it / This is 均与教材一致；pink 出现在本单元颜色歌里）。

## 核对结果

- **人工初读**：发现 Xing 初稿 7 处问题，先修再核对（见 `runs/fixes.md`）：U1-03 缺答案行、U1-07 三选项全对、U1-19 短文超纲、U2-06 选项歧义、U2-09 两选项都能接、U2-19 选项超纲、U2-20 短文超纲句。
- **dots 交叉核对**（4 批，每批 10 题，顶层 enable_thinking=false，temperature 0.0）：结论均为“全部正确”，finish_reason 均为 stop。`runs/dots_verify_u1_1.json`、`runs/dots_verify_u1_2.json`、`runs/dots_verify_u2_1.json`、`runs/dots_verify_u2_2.json`。
- **独立审计（2026-12-05，见 `AUDIT_REPORT.md`）**：结论不通过，0 blocker、1 major（E-M1：U2-6 讲解把 Good night 错写成“你好”）、5 minor（E-m1 red/read 读音未注明时态、E-m2 U1-11 漏字母 l、E-m3 U1-4 am 表述混乱、E-m4 U1-20 未写说话人、E-m5 PDF 第 14 页空白与复选框分行）。40 道题答案 40/40 全对，问题全在讲解文字——制作方 dots 核对只核了答案、没逐字核讲解。
- **审计修复后复核**：1 major + 5 minor 全改（见 `runs/fixes.md` 下半部分），改动写进 assemble.py 源头并重新生成，diff 确认与改稿一致；40 条讲解逐字重读无其他错误；dots 单点重核 6 处改动（`runs/dots_verify_fix.json`，顶层 enable_thinking=false，temperature 0.0）6/6 对，finish_reason stop；PDF 重新生成 13 页，pypdf 提取 0 替换符，第 7、13 页渲染目视检查，复选框与文字同行、末页内容充实。
- **PDF 检查**：A4 黑白 13 页，pypdf 提取 0 个替换符；答案出现 40 次、讲解出现 40 次；第 1、2 页渲染目视检查，封面、单词表、句型表、页脚均正常。（注：pypdf 对本字体提取会带入空字符 `\x00`，属提取工具问题，渲染图上显示正确。）

## Token 用量

| 调用 | 模型 | input | output | total |
|---|---|---|---|---|
| 起草 U1 | Xing4.1-Preview（effort none） | 660 | 2268 | 2928 |
| 起草 U2 | Xing4.1-Preview（effort none） | 696 | 2000 | 2696 |
| 核对 U1 前 10 题 | dots3-note-prev（thinking 关） | 430 | 1284 | 1714 |
| 核对 U1 后 10 题 | dots3-note-prev（thinking 关） | 590 | 2002 | 2592 |
| 核对 U2 前 10 题 | dots3-note-prev（thinking 关） | 352 | 911 | 1263 |
| 核对 U2 后 10 题 | dots3-note-prev（thinking 关） | 539 | 1147 | 1686 |
| 审计修复重核 6 处改动 | dots3-note-prev（thinking 关，temperature 0.0） | 233 | 334 | 567 |
| **合计** | | | | **13446** |

Xing 用量已记入 `~/workspace/teleai-yaodu/runs/usage.csv`（xing.py 自动记账）。零浪费：6 次调用全部完成，无截断、无作废。

## 已知局限

- 只含前 2 个单元，未覆盖 U3 Look at me、U4 We love animals 及后续单元。
- 只出笔试题，不含听力题；字母书写与语音（26 个字母）未单独成题，只在句型里顺带。
- 阅读短文只用已学单词句型，句子偏短；音标只在 red/read 一处用 /red/、/ri:d/ 标注（用 `:` 代替 `ː`，因字体缺该字形）。
