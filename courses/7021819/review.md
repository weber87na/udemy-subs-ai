# 字幕校譯紀錄

課程：Spring AI Text-to-SQL: Turning Questions into SQL with LLMs（7021819，text-to-sql-spring-ai）。版本 1.0.0。

- 依登入帳號可存取的完整課程目錄，32 支影片、1,110 句英文字幕全部由 Codex 直接翻成台灣繁中；另 5 篇文章僅保留目錄資訊。沒有使用 Google、iAI 或其他翻譯 API。
- 保留來源英文、時間軸、逐句順序及 sourceHash；程式識別字、API、SQL 語法維持原拼字。schema 統一為結構描述，table／column／row 為資料表／欄位／資料列。
- 逐堂閱讀上下文，主代理另外抽查所有章節；第 1 章也由另一位 Codex 代理獨立抽查。零個未處理品質旗標。
- 清楚可辨的自動字幕錯字已按上下文校譯：Nexo Corp → NexaCorp、Test-to-SQL → Text-to-SQL、joint query → 聯結查詢、business roles → 商務規則、arm the system → 危害系統；英文原文仍保留。
- 來源對聊天設定類別使用 ChatClientConfiguration 與 ChatClientConfig 兩種名稱，譯文分別保留。LIMIT 邊界原話「不大於」與「低於」也按來源保留，未自行推定程式實作。
- 課程中有關 AST、唯讀 SQL 與正式環境安全性的敘述是講師的主張。這項工作未執行課程 SQL、應用程式或驗證其實際安全性。
- 此課與先前因無字幕略過的 Text-to-SQL Spring AI Implementation with RAG（6353203）是不同課程。

字幕包以外掛正式匯入器、來源 hash、逐句文字與 VTT 時間軸 round-trip 驗證；runtime ZIP 供字幕外掛匯入，VTT ZIP 供一般播放器使用。

來源字幕限制：54441711 第 20 句提到 low 門檻，但前文沒有完整交代相應問題。譯文保留該段可用字幕，未補造缺少的示例。
