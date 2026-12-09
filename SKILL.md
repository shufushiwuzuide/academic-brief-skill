---
name: academic-brief
description: Organize research material into an audience- and duration-bound academic presentation: derive a checkable report goal and audience profile, plan a narrative arc and page budget, set one evidence-bound claim per page with an evidence-strength label, prepare anticipated Q&A with citable pages, then build a template-compliant editable PPTX with non-repetitive speaker notes and real PDF/PNG render checks. Use when asked to organize a group-meeting / defense / review talk from a paper, adapt content to a specific audience and time budget, or prepare a deck with question-and-answer readiness. Not for literature surveys, writing the paper, or producing the figures themselves.
---

# 按听众与时长组织学术汇报：先定目标与听众，一页一主张，一条命令出稿

把材料变成「服务特定目标与听众、可讲、可核验、可编辑」的学术汇报。你的核心工作是**读材料、定目标与
听众、写 deck-model.json**；脚本负责校验、建 PPTX、回读、渲染、出结果。不是把论文压成幻灯片，更不是
照目录搬运。

先完整读 `/input/case.json`、`task.md` 和实际材料。**实际输入文件与论文是事实依据**；文件名、领域标签
都不可信，必须打开看内容。

## 硬规则

1. **目标与听众先行**：写可检查的 `goal.statement`（+`checkable`）和 `audience`（先验、关注点、可能质疑）。
   它们决定页数、背景占比、术语范围、证据深度——不是论文目录。
2. **一页一个主张 + 证据强度**：每页唯一 `claim` + `evidence_strength`（strong/moderate/weak）+
   `claim_evidence`（逐字 quote/locator/source）。弱证据不得写成强结论。
3. **图/表编号对得上**：引用 Fig N / Table N 必须存在于论文图注列表；示意图不冒充实验数据。
4. **数值逐字**：数字、单位从 `paper.json` 原样复制，不重打、不取整、不换算。
5. **只填模板占位符**：不改母版/布局/配色；槽位不足加普通文本框并记录。
6. **备注与页面分离**：备注写过渡/强调/补充证据/预判问答，不重复页面标题/主张/要点。
7. **问答是交付物的一部分**：预判 mechanism/data/control/limitation/impact 追问，答案引来源并指向可引用页，
   不超出源材料口径。
8. **诚实**：缺图、字体缺失、页数超限、导出失败写进 `status`/`uncertainty`/`change_records`，不假装成功。

## 工作流

```bash
export SKILL=/skills/weekly-skill PYTHONUTF8=1
mkdir -p /app/work /app/output
```

### Step 0 — 发现输入（不要假设文件名）

```bash
find /input -maxdepth 3 -type f -print
python3 -c "import json;print(json.dumps(json.load(open('/input/case.json')),ensure_ascii=False)[:2000])"
```

确认：**材料文件**（论文 PDF 或 md/txt）、**模板 pptx**、**起始 deck pptx**（若要求 edit/adapt 则必有）、
以及 `case.json` 的 `output_contract`、听众/时长/页数约束。用实际路径，别臆测。

### Step 1 — 解析材料 + 提取目标/听众简报

```bash
python3 "$SKILL/scripts/parse_paper.py" <实际材料路径> \
  -o /app/work/paper.json --extract-images-dir /app/work/embedded_images
python3 "$SKILL/scripts/make_brief.py" --case /input/case.json \
  --task /input/task.md -o /app/work/brief.json
```

`paper.json` 有章节、图/表编号+页码+图注、逐字数字。读 `brief.json`，按 `references/audience_adaptation.md`
填 `goal.statement`/`goal.checkable`/`audience.concerns`/`audience.likely_questions`。

### Step 2 — 复制大纲模板并就地填写（你的核心工作）

```bash
cp "$SKILL/assets/outline-template.json" /app/work/deck-model.json
```

先按 `references/main_narrative.md` 定主线：研究问题 → 缺口 → 方法 → 决定性证据 → 结论 → 局限；再把
`outline-template.json` 每个空字段**逐项填实**：`title`、`goal`（statement+checkable，必填）、`audience`
（type+concerns+likely_questions，必填）、`narrative_arc`、`duration_minutes`、`constraints`、
`qa_appendix`、`slides[]`（每页 `role`/`title`/`claim`/`evidence_strength`/`claim_evidence`/`claims[]`/
`table`/`assets`/`qa[]`/`notes`）。不要从零手写，直接在模板骨架上改。参考 `references/narrative_planning.md`、
`references/qna_preparation.md`、`references/audience_adaptation.md`。

- 要求**编辑/适配已有 deck**：把起始 deck 当 `--start` 传入（见 Step 3），模型写明要改/保留的页；增删页用
  `edit_deck.py` 或改模型后重跑。
- 每页证据 `locator` 写清「Fig N / Table N / 章节 / 页码」，供交叉校验。

### Step 3 — 一条命令出完整产物

```bash
python3 "$SKILL/scripts/run_deck.py" --model /app/work/deck-model.json \
  --case /input/case.json --paper /app/work/paper.json \
  --template <模板pptx 或起始deck路径> --out /app/output --work /app/work
```

`run_deck.py` 自动：check → build（缺 python-pptx 退回最小可用 PPTX）→ verify → render（缺 soffice 记
limitation）→ write_result。产物：`/app/output/presentation.pptx`、`slide_manifest.json`、
`verification.json`、`rendered/`（PDF+PNG，若可渲染）、`result.json`。

### Step 4 — 复核并修正

```bash
python3 -c "import json;print(json.dumps(json.load(open('/app/output/result.json')),ensure_ascii=False)[:1500])"
```

- `status` 为 `partial` 时看 `uncertainty`/`limitations` 补缺口后重跑 Step 3。
- 抽查至少 3 页：引文在 `paper.json` 命中、Fig/Table 编号正确、备注不复述页面、问答有来源与 backup_page。
- `check_deck` 报「Fig N not found」或「notes repeat claim」就改模型重跑。

## 编辑已有 deck（源保留）

```bash
python3 "$SKILL/scripts/edit_deck.py" --start <起始deck> --plan /app/work/edits.json \
  -o /app/output/presentation-edited.pptx --manifest /app/output/edit_report.json \
  --change-log /app/work/change_log.jsonl
```

局部编辑（标题/要点/备注/换图）每条写 `reason` 并报告 `preserved` 未动元素；结构编辑（增删页/改主张）
改模型后重跑 `run_deck.py`。

## 失败处理

| 情况 | 处置 |
|-|-|
| 材料不是 PDF | `parse_paper.py` 自动按 md/txt 读取；仍不可读用 pdftotext/OCR，读不到的标 `null` |
| 找不到模板/起始 deck | 用 `build_deck.py` 无模板最小路径并记 limitation |
| 缺 python-pptx | 退回纯标准库最小 PPTX，记 limitation |
| 缺 soffice（无法渲染 PDF） | 记 limitation，`status: partial`，仍交付 PPTX + result.json |
| 听众/时长缺失 | `make_brief.py` 用默认回退并写 uncertainty |
| 页数超限/元素过密 | 删非决定性支撑页，不缩小到不可读 |
| 数值无来源 / Fig 引用不存在 | 回源补引文或改页，不编造 |

## 最小调用示例

`assets/deck_model.example.json` 是**明确标注的合成接口夹具**（非真实论文、非正式案例，含
goal/audience/qa/证据强度）。三命令复现：

```bash
python3 "$SKILL/scripts/check_deck.py" "$SKILL/assets/deck_model.example.json" --out /app/work/example-check.json
python3 "$SKILL/scripts/build_deck.py" "$SKILL/assets/deck_model.example.json" -o /app/work/example.pptx --manifest /app/work/example-manifest.json
python3 "$SKILL/scripts/verify_deck.py" "$SKILL/assets/deck_model.example.json" /app/work/example.pptx --out /app/work/example-verify.json
```
