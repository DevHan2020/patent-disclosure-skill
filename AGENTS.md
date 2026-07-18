# AGENTS.md

本仓库是一个 **AgentSkills 技能包**（非传统应用）：根目录即技能，`SKILL.md` 为入口，`prompts/` 为分步指令，`tools/` 为可选脚本。Agent 运行时按步骤 `Read` 对应 `prompts/*.md` 执行。**此文件面向对本仓库做开发/维护的 Agent**，而非运行技能本身的 Agent。

## 仓库性质（先读这段再动手）

- **不是应用代码库，是 skill 包**。没有 build/lint/typecheck/CI。唯一可执行的验证是 `tests/` 下三个手写脚本（见下）。
- 当 Agent 被要求"跑流程/生成交底书/专利挖掘"时，它读的是 `SKILL.md` + `prompts/`，**不是** `AGENTS.md`。本文件不重复 `SKILL.md` 已说明的流程细节。
- `examples/example_batch_job_scheduler/knowledge/` 是唯一的可提交示例原材料；所有流程产物落 `outputs/`（整目录 `.gitignore`）。

## 依赖与命令

### Python（分两份 requirements，勿混）
```bash
# 基础：Office 转换、交底书 Word、公式渲染（matplotlib）
pip install -r requirements.txt

# 可选：国知局查新（epub.cnipa.gov.cn），与上面独立
pip install -r tools/requirements-cnipa.txt
python -m playwright install chromium

# mermaid→PNG 须 Node.js；在 tools/ 下
cd tools && npm install
# 若 mmdc 报找不到 Chrome：
npx puppeteer browsers install chrome-headless-shell
```

### 关键工具命令（路径前缀按运行时 `${CLAUDE_SKILL_DIR}` 替换）
```bash
# mermaid + LaTeX → PNG，再默认生成同名 .docx（交底书定稿一步命令）
python3 tools/mermaid_render.py -i draft.md -o "{发明名称}_20260408143025.md"
# 仅 Markdown
python3 tools/mermaid_render.py -i draft.md -o out.md --no-docx

# 单独 Markdown → Word（mermaid 未预渲染的围栏会进 Word 成代码块）
python3 tools/md_to_docx.py --input a.md --output a.docx

# Word → Markdown（Step 2 扫描前，对每个 .docx 都要先转）
python3 tools/docx_to_md.py --input spec.docx --output knowledge/spec.md
# PPT → Markdown
python3 tools/pptx_to_md.py --input deck.pptx --output knowledge/deck.md

# 国知局查新：每个检索单位单独一次 Bash，自行按 pub_number 合并 EPUB_HITS_JSON
python3 tools/cnipa_epub_search.py 知识库
python3 tools/cnipa_epub_search.py 检索增强
```

## 测试（仓库唯一的验证手段）

不是 pytest，无配置文件，直接当脚本跑：
```bash
python tests/test_md_to_docx_table.py        # md_to_docx 表格行解析（无外部依赖；可用 pytest 收集）
python tests/test_math_render.py             # math_render 联调，需 matplotlib
python tests/test_cnipa_epub_chain.py        # cnipa_epub_search 联调，需 Playwright + chromium
python tests/test_cnipa_epub_chain.py 批处理  # 可带关键词参数
```
- `test_md_to_docx_table.py` 形如 pytest 函数（`test_*` + 断言），可用 `pytest tests/` 收集；`math_render` / `cnipa` 两个仅"跑通不崩"，不做断言。
- 改 `tools/md_to_docx.py` 的表格行解析后，**务必跑** `test_md_to_docx_table.py`——它验证单元格内 LaTeX `\|` 不被拆列。改 `cnipa_epub_search.py` 输出/解析后跑 `test_cnipa_epub_chain.py`；改 `math_render.py` 公式渲染后跑 `test_math_render.py`。

## 架构要点（不在文件名里的）

- **流程编排与写法分离**：`SKILL.md` 只管步骤顺序与触发条件，具体写法/体例在 `prompts/*.md`。改流程改 `SKILL.md`；改某一章写法改对应 `prompts/` 文件（交底书章节细则在 `prompts/template_reference.md`）。
- **`CLAUDE_SKILL_DIR`**：运行时平台会把它指向仓库根（含 `SKILL.md` 的目录）；命令里 `${CLAUDE_SKILL_DIR}/tools/...` 与本地 `./tools/...` 等价。
- **mermaid_render.py 默认会先跑 `math_render` 再跑 mermaid**（`--no-math` 可跳），失败块保留围栏不中断，Word 仍照常尝试。所以改 `math_render.py` 会影响所有定稿。
- **迭代门禁由 `merger.md`、`correction_handler.md` 文首的「执行门禁」小节 + 前置必读的 `iteration_context.md` 共同构成**，优先于其它。修改这些文件会直接改变 Agent 的迭代判定。
- **文件名时间戳规则 `§7.3 第 4 点`**（`disclosure_builder.md`）贯穿首次定稿与迭代：凡落盘交付均须 `{发明名称}_{YYYYMMDDHHmmss}.md/.docx`，不覆盖旧稿。改动这条规则会影响 `iteration_dialog_log.py` 与多处 prompt 的引用。

## 修改时的约定与雷区

- **交付文件名**：不要用无后缀固定名（如 `disclosure_draft.md`），**必须**含 `_{YYYYMMDDHHmmss}`；`examples/` 内教学例外可保留固定名。
- **正文禁止**：交底书正文不得含"自检清单"章节（自检走 `disclosure_self_check.md` 内部执行）；正文末尾不得出现指向本技能/示例仓库的脚注或免责声明；正文止于第十一章。
- **国知局检索词**：`prior_art_search.md` 明确要求每轮 Bash 仅传一个词块、2~8 个单位分 2~8 次调用并按 `pub_number` 合并。改动 `cnipa_epub_search.py` 的多词进程内合并行为时，不要让单次多 argv 成为 Agent 的推荐用法。
- **stdout/stderr 编码约定**（`cnipa_epub_search.py`）：stdout 仅一行 `EPUB_HITS_JSON:` + UTF-8 JSON；`EPUB_*` 提示在 stderr 且为 ASCII，避免 PowerShell 把中文 stderr 当错误流。改动输出格式会破坏 Agent 的解析与降级判断。
- **新增脚本**：依赖写进 `requirements.txt`（Office 类）或 `tools/requirements-cnipa.txt`（查新类），并在 `SKILL.md`「工具与数据来源」表与 `tools/README.md` 补一行；勿把密钥写入仓库。
- **模板章节锚点**：交底书模板采用 11 章结构（零~十一），章节号锚点（5.4.1/5.5/第三章 3.2/第六章/第七章/第九至十一章 等）跨多处 prompt 引用。修改 `template_reference.md` 的章节编号时须同步刷新 `disclosure_builder.md`、`disclosure_self_check.md`、`merger.md`、`correction_handler.md`、`iteration_context.md`、`prior_art_search.md`、`SKILL.md`。
- **检索报告章节锚点**：检索报告模板采用 5 节结构（一~五，见 `template_reference.md` 附录），章节号锚点在 `template_reference.md` 附录与 `search_report_builder.md` 间引用。修改 `template_reference.md` 检索报告附录章节编号时须同步刷新 `search_report_builder.md`。
- **正文脱敏**：正文涉及业务/行业/分类/数值时须脱敏（规则见 `disclosure_builder.md` §7.5），**不出现任何具体企业名称**。
- **检索报告文件名**：检索报告落盘命名须为 `{发明名称}-检索报告_{YYYYMMDDHHmmss}.docx`（区别于交底书的 `{发明名称}_{YYYYMMDDHHmmss}`，保留模板"-检索报告"语义）；检索报告走 `md_to_docx.py`，不走 `mermaid_render.py`；临时 .md 不落盘。
- **专利检索笔记**：案件目录下固定名 `专利检索笔记.md`，为非交付中间件，随 `outputs/` gitignore；迭代时覆盖**完整重写**含本轮全部表达式；不得写进交底书正文；**完全取代旧「查新笔记」概念**（脚本名/降级等内部元信息留 Agent 推理不落盘）。
- **著录项脱敏边界**：检索报告中他人专利著录项（申请人/申请日/申请号/公开日）为公开著录信息，照实填写不脱敏；仅本发明技术方案概括沿用 §7.5；缺失字段标[暂未获取]。
- **改 cnipa_epub_parse.py**：新增/修改著录项解析后，**务必跑** `tests/test_cnipa_epub_chain.py` 验证检索链路不崩；列表页 `div.item` 内 `div.info` 子区域含申请公布日/申请号/申请日/申请人等 `<dt>/<dd>` 著录项（已验证），缺失字段由 Agent 补全。
- 在本仓库中用除必要专业名词外的简体中文撰写面向用户的文档与 prompt。

## 关键文件速查

### prompts/ 分步写法（按流程阶段）
| 查什么 | 看哪里 |
|--------|--------|
| 需求采集/扫描 | `prompts/intake.md`, `prompts/project_scan.md` |
| 专利点提炼/预览 | `prompts/patent_points_analyzer.md`, `prompts/disclosure_preview.md` |
| 交底书章节写法/mermaid 体例 | `prompts/template_reference.md`, `prompts/disclosure_builder.md` |
| 查新优先级/降级 | `prompts/prior_art_search.md` |
| 专利检索报告生成 | `prompts/search_report_builder.md` |
| 迭代门禁/落盘命名 | `prompts/iteration_context.md`, `prompts/merger.md`, `prompts/correction_handler.md` |

### tools/ 脚本
| 查什么 | 看哪里 |
|--------|--------|
| 工具脚本用法 | `tools/README.md` |

### 仓库级参考
| 查什么 | 看哪里 |
|--------|--------|
| 流程步骤/触发条件 | `SKILL.md` |
| 安装路径（Claude Code/Cursor） | `INSTALL.md` |
| 仓库结构总览 | `docs/skill-structure.md` |
