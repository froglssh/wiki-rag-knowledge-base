# Wiki-RAG 雙軌知識庫

先把資料編譯成可查核的 Wiki，再用混合檢索補上原文證據，最後把好答案存回 Wiki：知識每被使用一次，就增值一次。

這套工作流程融合了「LLM 持續維護的 Markdown Wiki」與「混合檢索 RAG」兩種做法：Wiki 負責脈絡與綜合，原文切塊負責精確證據，兩者以 chunk_id 雙向連結，任何結論都能回溯到原始出處。

## 內容

| 路徑 | 說明 |
| --- | --- |
| [`docs/workflow.md`](docs/workflow.md) | 完整工作流程：設計原則、架構圖、匯入／查詢／維護四階段、排錯 SOP、規模分級、應用範例、導入路線圖 |
| [`wiki-rag-knowledge-base/SKILL.md`](wiki-rag-knowledge-base/SKILL.md) | Claude Skill 本體，讓 AI 依此流程建立與維護知識庫 |
| [`templates/CLAUDE.md`](templates/CLAUDE.md) | 規範檔範本，放在知識庫根目錄（Codex 改名為 `AGENTS.md`） |
| [`dist/wiki-rag-knowledge-base.zip`](dist/wiki-rag-knowledge-base.zip) | 打包好的 Skill，可直接上傳 |

## 安裝 Skill

- **Claude.ai**：設定 → 技能 → 上傳 `dist/wiki-rag-knowledge-base.zip`。
- **Claude Code**：把 `wiki-rag-knowledge-base/` 資料夾複製到 `~/.claude/skills/`（個人）或專案的 `.claude/skills/`。

安裝後，提到「建立知識庫」「匯入」「健檢」或指出答案錯誤時，就會自動帶出對應流程。

## 流程速覽

1. **階段 0　建立骨架**：git 資料夾＋`raw/`、`clean/`、`chunks/`、`wiki/`、`eval/`。
2. **階段 1　匯入**：去重 → 物理清洗 → 語意清洗 → 結構切塊 → 情境句與 metadata → 雙索引 → 編譯 Wiki → 品質閘門。
3. **階段 2　查詢**：路由 → 查詢改寫 → Wiki 導航 → 混合檢索 → 重排與門檻 → 組小抄 → 生成與引用驗證 → 回存。
4. **階段 3　維護**：每週健檢＋黃金問題集四項指標。
5. **排錯**：Wiki → 資料 → 檢索 → 重排 → 生成，修第一個出錯的環節。

## 授權

MIT License
