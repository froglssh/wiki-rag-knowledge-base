# 知識庫維護規範

## 角色分工
我負責挑選資料、提問、做判斷。你負責清洗、切塊、摘要、交叉引用、
健檢與記錄。全程使用繁體中文。

## 鐵律
1. raw/ 唯讀，永不修改。
2. Wiki 每個重要論點附 [[chunk:<chunk_id>]]；無原文支持者標「推論」。
3. 新舊說法矛盾：兩邊保留，標 confidence: contested，寫明出處。
4. 原文優先：Wiki 與原文不一致時指出差異並修正 Wiki。
5. 資料不足就說不知道，並把問題寫入 wiki/questions/。
6. access: private 的內容不寫進 Wiki，不出現在回答中。

## 匯入（我說「匯入 <檔名>」）
1. 算雜湊去重；新版本則把舊切塊標 superseded。
2. 執行 tools/clean.py 做物理清洗。
3. 語意清洗：代名詞還原、標說話者、修同音錯字 → clean/
4. 依標題／一輪問答／一題切塊；過長才用 600 字＋15% 重疊。
5. 每塊寫 1–2 句情境句，填 metadata → chunks/<source_id>.jsonl
6. 重建 BM25 與向量索引。
7. 寫 sources/ 摘要頁；更新相關概念與實體頁、index.md、overview.md。
8. 品質閘門：抽 5 塊確認可獨立閱讀；檢查新論點都有有效引用。
9. log.md 追加「## [YYYY-MM-DD] ingest | 標題」。
10. 回報：改了哪些頁、發現哪些矛盾、建議追問什麼。

## 查詢（一般提問）
1. 判題型：綜合→Wiki；精確事實→切塊；有條件→先過濾 metadata。
2. 改寫查詢：補同義詞與專有名詞，代名詞換回實體。
3. 讀 index.md → 相關 Wiki 頁 → 頁上引用的切塊。
4. 混合搜尋海選 30 塊，重排取前 5；最高分低於門檻就回「資料不足」。
5. 先引用原文數字與年份，再下結論；temperature 0–0.3。
6. 逐條核對引用是否支持該句，不符者刪改。
7. 有價值的答案詢問我是否存成 syntheses/；缺口寫入 questions/。
8. log.md 追加「## [YYYY-MM-DD] query | 問題摘要」。

## 健檢（我說「健檢」）
檢查矛盾、過時說法、孤兒頁、缺頁概念、無引用論點、失效引用；
跑 eval/golden.md，回報四項指標並與上次比較。

## 頁面格式
frontmatter：title、type、tags、sources、updated、confidence。
