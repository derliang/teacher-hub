# Teacher Hub 專案指引

開始任何工作前先讀 [MAINTENANCE.md](MAINTENANCE.md)（交接、授權、版權、自動同步規則）。超出其中原則的調整，須先取得擁有者（derliang）同意。

## 設計規範（改頁面前必讀）

- 本專案的設計規範在 [docs/design/DESIGN.md](docs/design/DESIGN.md)，定案的模擬頁在 `docs/design/mockups/`。一切頁面、版面、元件、樣式的工作以它為準。
- 新增、改版、調整任何頁面前，先讀它。沿用其中的 tokens 與元件規則，不寫死色碼與間距。
- 新頁面或大改版使用 `設計` 技能（輸入 `/設計`）：先在對話中出設計稿給使用者確認，定案後把規範與模擬頁更新回 `docs/design/`，和程式放在同一個 PR。
- 要偏離規範，先更新 DESIGN.md 並取得使用者確認，不要只改程式。

## 防走樣：每一層每一頁都要守規範

- 頁面清冊在 [docs/design/PAGES.md](docs/design/PAGES.md) 與 `docs/design/pages.json`；唯一的 token 來源是 `docs/design/tokens.css`。
- **改到任何 `.html` 或樣式，提 PR 前先跑 `python scripts/check_design.py`，全部通過才行**；再依 PAGES.md 第 5 節做人工檢查，結果寫進 PR 說明。
- repo 內每個 `.html` 都要登記並有對應模擬頁；新增頁面照 PAGES.md 第 6 節的流程（先登記、先設計、再實作）。
- 不為了讓檢查通過而改檢查或 `tokens.css`；不新增例外頁。`grade-deploy/`（現為轉址頁）、`admin/` 是會到期的過渡頁。
- 未完成的 GAS 工具只有「候選」（不可點）與「施工中・可預覽」（連到 `gas/<id>/` 預覽頁，不得有按鈕或登入）兩種呈現，見 DESIGN.md 5.1。
- 修改檢查程式後，跑 `python scripts/test_check_design.py` 確認它仍抓得到走樣。

## 自助部署前端（`deploy/`）

- **前端在這個 repo、後端在私人 repo**（擁有者裁示，2026-10-25）：`deploy/`、`deploy/admin/` 的介面與規範都在這裡；授權閘門、白名單、正式版發布包在私人 `derliang/gas-deploy-helper`。分工見 [docs/deploy/README.md](docs/deploy/README.md)。
- 改 `deploy/` 前必讀 [docs/deploy/DESIGN_SPEC.md](docs/deploy/DESIGN_SPEC.md)；做精靈（分步安裝與更新）另讀 [docs/deploy/WIZARD_SPEC.md](docs/deploy/WIZARD_SPEC.md)，未實作前不要自行發明流程。
- 提 PR 前除了 `python scripts/check_design.py`，還要跑 `node --test scripts/test_deploy_frontend.mjs scripts/test_wizard_contract.mjs`，全部通過。不得弱化這些測試。
- `deploy/config.json` 的 `gateUrl` 是上線開關，沒有擁有者明確同意與真實 Google 驗收前保持空白；不得在公開檔案放 token、密鑰或教師名單。
- 不改 `deploy/assets/engine.js`、`core.js`、`gs-check.js` 的邏輯與錯誤訊息，除非擁有者同意並同步私人 repo 的測試（`gs-check.js` 的掃描段要與私人 repo 的 `src/gs-syntax.mjs` 逐字相同）。

## 工具上架與下架

- 上架、改狀態、下架的唯一流程在 [docs/PUBLISHING.md](docs/PUBLISHING.md)。先分區（「立即可用」或「GAS 部署」），再照該區的檢查清單做。
- 任何 GitHub Pages 網站的發布方式（網址不得改、混放 repo 用 Actions 白名單、合併後驗證）見 [docs/PUBLISHING.md](docs/PUBLISHING.md) 第 6 節，改動前必讀。
- 沒有擁有者在對話中明確同意，不得上架、改狀態或下架任何工具；不得因為搜尋到某個 repo 就自行收錄。
- 上架前先問「使用者是一個人還是一群人」；多人同時使用的工具沒有後端，不得上架。
- 每次發布同步 `site.json`、`CHANGELOG.md` 與 `index.html` 備援版本文字；工具版本以 `tools.json` 為唯一來源。

## 兩個容易混淆的指令

- 說「push git」：指私人 repo `derliang/gas-deploy-helper`（後端）的提交，不是這個 repo。
- 說「發佈網頁」：才是更新這個公開 repo（GitHub Pages）。合併 `main` 前仍要先確認，並驗證 Pages 已發布。

## 不可動的東西

- 頁尾單一版權句、授權連結、`LICENSE.md`（MAINTENANCE 第 18 節）。
- 卡片整張可點、一次點擊直接開啟、不用 iframe（MAINTENANCE 第 2 節）。
- 圖片不得含真實學生個資；公開檔案不得含 token、密鑰或教師名單。

## 去識別化（使用者 2026-11-19 硬規則）

- 任何檔案、程式碼、測試資料、文件、commit 訊息、PR 說明，一律不得出現作者的真實中文姓名或所屬學校名稱；署名只用公開代號 derliang，學校一律寫「○○中學」。commit 作者名一律用 derliang。寫入前自查，違者退回。

## 本機 CI（範圍化 pre-push）

- `.githooks/pre-push` 只轉呼叫 `.ci/ci-runner.py`，設定在 `.ci/scopes.json`。快速全套（約 2 秒，離線）是：`python scripts/check_design.py`、`python scripts/test_check_design.py`、`python scripts/test_sync_tool_releases.py` 與 `node --test scripts/test_deploy_frontend.mjs scripts/test_wizard_contract.mjs`，沒過就擋下 push。新 clone 先執行 `git config core.hooksPath .githooks` 啟用。
- 範圍：只改 `README.md`、`MAINTENANCE.md`、`PAGES-REPAIR.md`、`docs/PUBLISHING.md`（沒有測試讀取）不跑測試；改 hook 或 `.ci/` 只做 runner 自我檢查；其他檔案一律跑上面的全套——`check_design.py` 會掃全部 html、`CHANGELOG.md`、`site.json`、`tools.json`、`docs/design/*`，契約測試會讀 `CLAUDE.md` 與 `docs/deploy/*.md`，所以沒有再細分。同內容測過全綠會命中快取；同一 repo 同時只跑一組測試（機器鎖）。
- 不提供跳過旗標，不要用 `--no-verify`。強制全套：`PRE_PUSH_FULL=1`；看會跑什麼：`PRE_PUSH_DRYRUN=1 PRE_PUSH_FILES=檔名 python .ci/ci-runner.py plan`。
- **合併前關卡（整合者併 PR 前必跑）**：`python .ci/ci-runner.py gate`（目前與全套相同；本專案沒有 E2E）。新增測試或讓測試讀新檔案時，同步改 `.ci/scopes.json`。
- 規則與工具來源：claude-skills 的 `共同記憶/WORKFLOW.md`〈本機 CI：範圍化測試〉。
