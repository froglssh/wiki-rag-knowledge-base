# Wiki-RAG 知識庫系統（多 Agent 版）

先把資料編譯成可查核的 Wiki，再用混合檢索補上原文證據，最後把好答案存回 Wiki：知識每被使用一次，就增值一次。

人只挑資料、提問與審核；分析檔案、建立索引資料庫、編譯 Wiki、回答、健檢與調參，全部交給 **Codex、Antigravity、OpenCode、Hermes、Claude Code** 等 AI agent，依同一份 `AGENTS.md` 與同一組 `kb` 指令執行。知識庫是一個 git 資料夾，任何 agent 都能接手。

## 五種 Agent 角色

| 角色 | 做什麼 | 觸發 |
| --- | --- | --- |
| Builder | 盤點檔案、建資料夾與設定、開發 `kb` 指令、建索引資料庫 | 第一次建置、升級規模 |
| Ingestor | 清洗、切塊、建索引、編譯 Wiki | `inbox/` 有新檔 |
| Librarian | 依題型檢索、回答附出處、驗證引用、回存 | 使用者提問 |
| Maintainer | 健檢、修失效引用與矛盾、高風險送審 | 每週、大量匯入後 |
| Optimizer | 跑黃金問題集、一次調一個參數、驗證改善 | 指標低於及格線 |

## 內容

| 路徑 | 說明 |
| --- | --- |
| [`docs/workflow.md`](docs/workflow.md) | 完整工作流程：設計原則、Agent 協作模型、架構圖、五個階段、工具層、排錯、規模與安全、導入路線圖 |
| [`templates/AGENTS.md`](templates/AGENTS.md) | 規範正本，放在知識庫根目錄，所有 agent 共用 |
| [`templates/POINTER.md`](templates/POINTER.md) | 一行轉接檔，給讀其他檔名的工具（改名為 `CLAUDE.md`、`GEMINI.md` 等） |
| [`templates/kb.config.yaml`](templates/kb.config.yaml) | 參數設定檔，Optimizer 只改這裡 |
| [`templates/golden.jsonl`](templates/golden.jsonl) | 黃金問題集格式範例 |
| [`templates/task-card.md`](templates/task-card.md) | 任務卡片格式，agent 之間靠它交接 |
| [`wiki-rag-knowledge-base/SKILL.md`](wiki-rag-knowledge-base/SKILL.md) | Claude Skill 本體 |
| [`dist/wiki-rag-knowledge-base.zip`](dist/wiki-rag-knowledge-base.zip) | 打包好的 Skill |

## 快速開始

1. 建一個空資料夾，把 `templates/AGENTS.md` 複製進去；需要的話把 `POINTER.md` 改名成你的工具讀取的檔名。
2. 把 10 份原始資料丟進 `inbox/`。
3. 對你的 agent 說：「讀 AGENTS.md，擔任 Builder，盤點 inbox 後提出規模與技術棧建議，確認後建立知識庫，跑 kb doctor。」
4. 建置完成後：「擔任 Ingestor，處理 inbox 中所有新檔案。」
5. 之後直接提問；每週說一次「擔任 Maintainer，跑健檢」。

## 安裝 Skill（Claude）

- **Claude.ai**：設定 → 技能 → 上傳 `dist/wiki-rag-knowledge-base.zip`。
- **Claude Code**：把 `wiki-rag-knowledge-base/` 複製到 `~/.claude/skills/` 或專案的 `.claude/skills/`。

其他 agent 不需要安裝 skill，只要讀知識庫根目錄的 `AGENTS.md` 即可。

## 授權

MIT License
