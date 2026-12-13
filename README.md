# Udemy 繁中字幕：AI／LLM／Agent 與生成式 AI

本repo保存課程的繁中／英文固定雙語字幕資料，外掛：[udemy-translater2](https://github.com/weber87na/udemy-translater2)。

在外掛「字幕管理」加入 `weber87na/udemy-subs-ai`，選課下載；或下載下列單門課字幕包ZIP後匯入。VTT另在對應Release提供，不需要下載整個repo。

| 課程 | 影片 | 字幕句組 | 安裝 |
|---|---:|---:|---|
| [AI in C# using the Microsoft Agent Framework](courses/6795111/) | 127 | 13669 | [字幕包](https://github.com/weber87na/udemy-subs-ai/releases/download/course-6795111-v1.0.0/course-6795111-zh-Hant-v1.0.0.zip) |
| [Mastering Microsoft Agent Framework in C#](courses/7260843/) | 46 | 4359 | [字幕包](https://github.com/weber87na/udemy-subs-ai/releases/download/course-7260843-v1.0.0/course-7260843-zh-Hant-v1.0.0.zip) |
| [Building a RAG application in Python](courses/7176862/) | 75 | 6970 | [字幕包](https://github.com/weber87na/udemy-subs-ai/releases/download/course-7176862-v1.0.0/course-7176862-zh-Hant-v1.0.0.zip) |
| [A deep understanding of AI large language model mechanisms](courses/6757979/) | 320 | 63429 | [字幕包](https://github.com/weber87na/udemy-subs-ai/releases/download/course-6757979-v1.0.0/course-6757979-zh-Hant-v1.0.0.zip) |
| [LLM Fine Tuning on OpenAI](courses/5637510/) | 10 | 1513 | [字幕包](https://github.com/weber87na/udemy-subs-ai/releases/download/course-5637510-v1.0.0/course-5637510-zh-Hant-v1.0.0.zip) |
| [AI Document Intelligence: RAG, Agents & ML Data](courses/7190737/) | 91 | 4595 | [字幕包](https://github.com/weber87na/udemy-subs-ai/releases/download/course-7190737-v1.0.0/course-7190737-zh-Hant-v1.0.0.zip) |
| [AI Influencer: Build a Social Media Brand](courses/5705906/) | 40 | 2977 | [字幕包](https://github.com/weber87na/udemy-subs-ai/releases/download/course-5705906-v1.0.0/course-5705906-zh-Hant-v1.0.0.zip) |
| [The Complete Prompt Engineering for AI Bootcamp (2026)](courses/5238734/) | 198 | 15173 | [字幕包](https://github.com/weber87na/udemy-subs-ai/releases/download/course-5238734-v1.0.0/course-5238734-zh-Hant-v1.0.0.zip) |
| [Ollama & Local LLMs: Fine-Tune, Deploy, Build Python AI Apps](courses/6111783/) | 60 | 8001 | [字幕包](https://github.com/weber87na/udemy-subs-ai/releases/download/course-6111783-v1.0.0/course-6111783-zh-Hant-v1.0.0.zip) |
| [Chat with Your Business Data: LLM, RAG, SQL and NoSQL](courses/7246069/) | 109 | 3160 | [字幕包](https://github.com/weber87na/udemy-subs-ai/releases/download/course-7246069-v1.0.0/course-7246069-zh-Hant-v1.0.0.zip) |
| [Spring AI Text-to-SQL: Turning Questions into SQL with LLMs](courses/7021819/) | 32 | 1110 | [字幕包](https://github.com/weber87na/udemy-subs-ai/releases/download/course-7021819-v1.0.0/course-7021819-zh-Hant-v1.0.0.zip) |

來源JSON位於courses/<courseId>/lectures，course.json記錄各檔SHA256與全課完整性。ZIP是Releases資產，不納入Git。

## 驗證與更新

需要Node.js 18以上，沒有額外相依套件。驗證：`node tools/verify.mjs`。翻譯保留原課程敘述與版本；若有校譯註記，位於該課review檔。

1. 修改對應courses/<courseId>/lectures中的JSON，保留課程與講座ID、sourceHash與時間軸；目錄變動時同步調整course.json的lectures。
2. 提升courses/<courseId>/course.json的version（例如1.0.0改為1.0.1）。已發佈版本不可替換內容。
3. 執行 `node tools/package-course.mjs --course <courseId> --out artifacts`。工具會重算各檔hash與全課數量、更新course.json、catalog.json與本目錄，並產生單課runtime/VTT兩個ZIP及release JSON。
4. 再執行 `node tools/verify.mjs`，提交來源JSON與更新後的目錄。將artifacts中的兩個ZIP附加到release JSON指定tag的GitHub Release；ZIP不要提交Git。
