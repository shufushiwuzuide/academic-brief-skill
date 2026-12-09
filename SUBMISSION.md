# 按听众与时长组织学术汇报的 Skill · 提交说明

## 好任务

学术汇报不是把论文压缩一遍。同一份研究，组会要讲清方法与进度，答辩要讲清创新点与边界，
评审要讲清结论与证据强度；听众、时长、页数、模板、图表和问答压力共同约束着「哪些内容上页、
按什么顺序讲、每页留一句什么话」。现有 Agent 的典型失败是：把摘要和 Results 逐段搬成页面，
页数与讲述时长脱节，图表与页内结论不对应，公式和引用编号错位，讲解备注缺失或与页面重复，
被追问时没有任何准备。

本题判「做对与否」只看三件事：页面上的每个论断能否在源材料找到对应位置、叙事顺序是否服务于
指定听众与时长、以及从源材料到成稿的取舍能否被他人复核。本作品把「报告目标 → 听众定位 →
叙事顺序 → 页级重点 → 问答准备」做成一条可复跑、可独立验证的流水线。

## 好作品

本作品是 Skill `academic-brief`：在「证据绑定」流水线之上，增加**听众与时长约束**和**问答准备**，
让内容组织服务于指定目标而非论文目录。

**关键流程（脚本均可独立运行、失败即非零退出）：**

1. `init_result.py` 尽早落盘保底 `result.json`（镜像 case 原始 `output_contract`）。
2. `parse_paper.py` 把论文解析成带定位的逐字数字串事实库（绝不取整）。
3. `make_brief.py` 从 `case.json`/`task.md` 提取听众类型、时长、页数约束，生成目标/听众简报骨架；
   Agent 再填 `goal.statement`（可检查目标）、`audience.concerns`、`likely_questions`。
4. 按 `assets/deck_model.schema.json` 写页面模型：`goal`、`audience`、`narrative_arc`、
   `duration_minutes`、`qa_appendix`，每页含唯一主张、**证据强度**（strong/moderate/weak）、
   证据指针、定量主张逐字 `display`+`unit`、原生表格、图表资产、逐页 `qa[]`、散文式讲稿。
5. `check_deck.py` 生成前校验：目标/听众齐备、每页主张+证据强度、问答有引用来源、notes 不复述页面。
6. `extract_asset.py` 从 PDF 真实页面渲染裁剪图表（记录页号、裁剪框、源/产物哈希）。
7. `build_deck.py` 只填模板占位符生成可编辑 PPTX；把证据强度、来源块、**预判问答**写入讲稿备注；
   缺 python-pptx 时退回纯标准库最小可用 PPTX 并记录限制。
8. `verify_deck.py` 独立回读真实 PPTX：native 包、页数、每页标题+主张、备注含 quote/source/locator、
   非复述散文、问答已写入。
9. `render_check.py` 导出 PDF + 逐页 PNG，报告页数/字体/溢出。
10. `write_result.py` 组装 `result.json`：`case_id`、回填全部 `output_contract` 字段、`status`、
    `sources`、`uncertainty`、`change_records`、含 `goal/audience/narrative_arc/qa_appendix` 的
    页级映射与交付物路径。
11. `edit_deck.py` 对已有 deck 做外科式编辑并记录 `{before, after, reason}`。

**三条硬规则**：① 数字/图注逐字取自来源，找不到就写「not found」，绝不补造；② 结论强度必须与
证据匹配，弱证据不写成强结论；③ 每个预判问答答案都引用来源并指向可引用页，不超出源材料口径。

**输入**：`/input/case.json`、`/input/task.md`、论文 PDF、可编辑 `.pptx` 模板/起始 deck、图/表资产。
**输出**：`/app/output/` 下可编辑 deck、渲染 PDF、逐页 PNG、`slide_manifest.json`、
`verification.json`、`render_report.json`、`result.json`。

**适用条件与边界**：适用于「把论文/研究报告按目标、听众、时长组织成可讲、可核对、可应问的演示稿，
或编辑已有 deck 并保留证据映射与版本记录」。不做文献综述、不做科研绘图素材生产、不做论文润色、
不开发 PPT 软件。

**异常处理**：缺图/位图无法取数、模板槽位不足、字体缺失、页数超限、导出失败、超时均被识别并如实
记录到 `status`/`uncertainty`/`change_records`，返回 `partial` 而非伪造成功。

**最小调用示例**：`assets/deck_model.example.json` 是显式合成接口 fixture（明确标注非真实论文、非
正式案例，含 goal/audience/qa/证据强度），配合 `SKILL.md` 末尾三条命令即可复现 check→build→verify。

## 好效果

相对「基础 Agent 直接写 PPT」，本 Skill 把最易出错、最难复核的环节变成确定性、可复跑步骤：

- **目标与听众闭环**：`make_brief.py` + 模型中的 `goal`/`audience` 迫使先定「这次汇报要达成什么、
  对谁讲」，再决定背景比例、术语范围、证据深度与结论强度，而不是照论文目录搬运。
- **页级重点与证据强度**：每页唯一主张 + `evidence_strength` 标注 + 逐字数字/图注，
  `verify_deck.py` 回读实际 PPTX 核对，弱证据不被包装成强结论。
- **问答准备**：逐页 `qa[]` 与 `qa_appendix[]` 预判机制/数据/对照/局限追问，答案引用来源并指向
  可引用页，写入备注随 deck 交付，避免「被追问时没准备」。
- **模板与导出安全**：只填占位符、不改母版；`render_check.py` 出真实 PDF/PNG，页数/字体自动检查；
  `edit_deck.py` 逐条记录 `{before, after, reason}` 支持 diff 与回退。

以上每环都留有可独立复核产物（源文件、简报、页面模型、逐页金标准、导出件、逐页 diff、运行状态），
满足「他人独立复跑并复核」；增益来自实际运行产物而非文字自述。
