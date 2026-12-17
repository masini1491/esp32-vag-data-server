# TASKS

本檔案是本 repository 唯一的 Hot/current executable-work / critical-path coordination surface；只保留目前 Hot／critical-path 的 TODO、Blocked 與 Pending-validation 工作。Cold／future-trigger durable memory 改由 `BACKLOG.md` 的 Cold Registry 承擔，不具 execution authority。

執行任何 Task / Stage 前，先讀最新 `AGENTS.md`，依其 routing 使用 declared `masini1491/ai-development-playbook` baseline 的最低必要章節；Git safety、permission gates、progressive reading、failure taxonomy、model / Context / Agent discipline、validation ladder、evidence reuse 與 Completion Evidence Guard 不在本檔重複維護。

`TASKS.md` 本身不授權 Codex 自動執行其他 Stage。完成工作以 Git history 與符合 scope 的 validation evidence 為準；成功驗證且完成 canonical reconciliation 後移除對應 unfinished item，不建立 Completed 區塊。

---

## VAG-DOC-001 — 唯讀政策、進度與驗證文件同步

**Sole Hot / ADMITTED for coordination; Codex launch NOT AUTHORIZED / NOT RUN.** 使用者於 2026-12-17 核准本條目入列，後續由專案聊天室依 current governance 選擇 Codex Prompt／啟動路徑。規劃基準：`a0c1882178586dd9c9269c55e96e61e0c36919b8`。ChatGPT 負責協調與驗收，Codex 於明確啟動授權後交付文件候選。

目標：對齊已存在的唯讀能力、roadmap 與驗證文件；不新增功能、工程判定、執行權限或第二份驗證帳本。候選只准修改以下六檔：

1. `docs/READ_ONLY_POLICY.md`：補 Phase 3C 專用 stored-DTC read 邊界；Phase 3B 的 DTC 排除仍限 Phase 3B。保留清碼、其他未採納 DTC mode、arbitrary raw TX 與實車操作限制。
2. `docs/DEVELOPMENT.md`：Phase 7／8 各留一筆，移除過時進度；尚未在 `VALIDATION.md` 的原始測試命令可原樣移入並保持原始證據身分。本檔只留 roadmap、能力範圍與指標。
3. `CODEX_PROGRESS.md`：把 Phase 2A-only CI 改為有界歷史敘述，補 VAG-CI-001、VAG-CORR-001、VAG-UTF8-001 摘要；Phase 7／8 驗證指向 `VALIDATION.md`，不建立平行帳本。
4. `README.md`：對齊已完成軟體／Host 模組與標題，移除重複 commit 清單，導向 `VALIDATION.md` 與 Actions；保留 Host、ESP32 compile、TWAI／Bench／Hardware／Vehicle 分層與車型 Pending。
5. `CHANGELOG.md`：在 Unreleased 按功能群整理 Phase 2A 之後至 Logger/export、Host CI 擴充及兩項 correctness 修復；不新增發布版本或實車支援宣稱。
6. `VALIDATION.md`：Phase 3C 並列 implementation `759e2ae`／Host tested `05111da`；保留 Phase 7／8 原命令、SHA 與驗證範圍。VAG-CORR-001、VAG-UTF8-001 的本機證據不得改列為當時 CI；較後的 Host CI 只依實際 tested SHA 記錄。

驗證／交付：對照現行 guard、`VALIDATION.md`、既有 `Host Tests` workflow；跑 `git diff --check` 並核對變更範圍與新增相對連結。開獨立 Draft PR，核對既有 C++ Host／Node Web fixture CI；回報候選 head、實際 tested SHA、run/job IDs、六檔與未驗證範圍，交 ChatGPT 獨立驗收。Node fixture 不等於瀏覽器驗收；Host 不等於 ESP32／TWAI／實車證據。

停止條件：治理／目標分支／基準不符、需第七檔、必要 CI 未過時停下回報；不允許自行擴張。候選不改 `TASKS.md`、`BACKLOG.md`、`AGENTS.md`、程式、測試、workflow 或權限；不執行 ESP32／實車／硬體、不部署、不發布、不合併、不清理分支。
