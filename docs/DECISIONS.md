# 決策記錄

## 上游審視 baseline 初始化（2026-09-30）

- 對象：`hamanpaul/paulsha-conventions`（`main`）。
- `tools/upstream_baseline.json` 於 2026-09-30 初始化，三個水位都設在當日的上游現況：
  commit `7539d52`、PR `#89`、issue `#87`。
- 初始化時**沒有**逐項審視水位之前的 commit、PR 與 issue；它們不是「已審視後決定不採用」，而是
  「未審視」。日後要回頭評估某一項，從上游直接查，不要當作已有結論。
- 之後每週的上游檢查（`.github/workflows/upstream-check.yml`）只列出水位之後的新項目。處理完一批，
  在本檔記錄採用或略過的理由，再調高 baseline 的水位。

## 2026-10-01：同步上游 v1.0.18

- 採用上游 `v1.0.17..65d9e43`（8 個 commit、16 個檔案）：R-12 分支契約支援明確 opt-in 的修復分支
  （PR #88，issue #87）、1.0.18 發版（#89）與 release ledger 補登（#90）。
- 本 fork 壓縮過歷史，與上游沒有共同祖先，所以把這段差異當補丁套用（`git apply --3way`）；只有
  `RELEASES.md` 需要手動解（加上 1.0.18 那一列）。fork 自己的 `agent_files` 設定保留。
- 驗證：pytest 的失敗集合前後相同（64 個，皆為 Windows 環境既有失敗），上游新增的 197 個測試通過；
  CI 的 `self-test` 在把上游 tag `v1.0.18` 推到本 fork 後轉綠（ledger 測試會解析該 tag）。
- 水位：commit `65d9e43`、PR `#90`、issue `#87`。

## 2026-10-24：同步上游 v1.0.19
- 採用上游 `65d9e43..572cd48`（8 個 commit、20 個檔案）：新增 opt-in 規則 R-27（診斷碼文件說明覆蓋，PR #91）、
  1.0.19 發版（#93）與 release ledger 補登（#94）。fork 沒有啟用 `diagnostic_codes`，行為不變。
- 做法同上次：歷史無共同祖先，把差異當補丁套用（`git apply --3way`）。上游改的 `CLAUDE.md` 在本 fork
  已由 `AGENTS.md` 取代（canonical），所以那份只手動更新版本字樣。
- 水位：commit `572cd48`、PR `#94`、issue `#92`。上游仍開著的 issue（#83、#84、#85、#92）與本 fork 的
  行為無關或尚未有解法，沒有採用。
- 本次同步沒有碰上游的 CodeQL 告警檔（`policy_check/runtime_bundle/*`、`doc_drift/symbols.py`）；
  上游 v1.0.19 也沒有修，處理另記。

## 2026-10-24：CodeQL 4 個 high 的處理
- `py/tarslip`（`runtime_bundle/builder.py`、`runtime_bundle/integrity.py`、`doc_drift/symbols.py`）：這三處都是
  「Python 3.11.4 以上用 `filter="data"`，更舊的版本退回未過濾的 `extractall`」。上游 v1.0.19 沒有修，fork 端
  直接改：新增 `policy_check/_safe_tar.py`，統一一律套用 `data` 過濾；3.11.4 以前不再退回未過濾解壓，而是
  拒絕解壓（fail closed）；doc-drift 的 symbol 分析在這些版本上會直接拋錯而不是悄悄無過濾解壓。`requires-python` 仍是 `>=3.11`，要不要提高由維護者決定。原本的成員路徑預檢（絕對路徑、`..`、重複成員、非一般檔案類型）完全保留，
  新增 `tests/test_safe_tar.py` 覆蓋路徑跳脫、符號連結跳脫、無過濾器時拒絕。
- 這三個檔案原本與上游逐位元組相同；fork 與上游自此在這三處分歧，下次同步上游時這三處需要手動合併
  （保留 `extract_all_data_filtered` 呼叫）。上游尚未修，要不要回報由維護者決定。
- `py/clear-text-storage-sensitive-data`（`runtime_bundle/manager.py`）：CodeQL 的 `trusted` 名稱 heuristic
  沒有辨識到具體憑證，但 v1 journal 的確會保存 state／launcher 的任意 raw bytes，不能只靠 false positive
  dismiss 結案。改為 schema v2：journal 只保存 canonical state metadata，以及每個 managed launcher／skill link
  個別的已驗證 release version 或缺失狀態；recovery 先驗證所有引用 release，再精準重建或移除 state、launcher、current
  與 skill link，保留合法 repair 的不同世代與缺失狀態。
  首次安裝遇到既有 managed 路徑在 journal 前 fail-closed。v1 raw-snapshot journal 一律 fail-closed，須先用建立它的
  已驗證 runtime manager recovery。這是保密邊界修正，不是重新命名或排除掃描。

## 2026-11-02：上游 issue #95（commit 無新增、PR 無新增）
- 範圍：commit 水位維持 `572cd48`（上游 tip 即此，behind 0）；PR 無新項目（水位 `#94`）；issue 新增 `#95`。
- `#95` feat(preflight-ci) 外部指定 conventions 版本、GitHub／GitLab（`arc-conventions`）多來源自動選擇、未導入 repo 也能執行：**不採用**。
  證據：2026-11-02 `gh api .../issues/95` 狀態 OPEN、0 則留言、無標籤；`gh pr list --search 95` 無對應 PR，上游尚無實作可移植。
  本 fork 的 preflight 在 `policy_check/preflight.py`，來源固定為 GitHub 上的 paulsha-conventions；GitLab 來源與跨組織 registry 是上游組織的需求（判準七：主詞是上游使用者），不是本 fork 的缺陷。
  觸發條件：上游出現關聯 #95 的 PR，或該 issue 轉成實作計畫——屆時用 PR 目前的 head 重看並檢查隱藏內容（判準八），只移植「版本優先順序與離線不假稱成功」的設計，不移植 GitLab 來源。
- 水位：commit `572cd48`、PR `#94`、issue `#95`。

## 2026-11-05：依賴新鮮度裁決

- pytest：保留 `>=9.1.1` 相容下限，以宣告行 `freshness-hold` 記錄常態政策；新版仍可安裝，不把新鮮度誤當最低需求。已審閱 [9.2.0 release notes](https://docs.pytest.org/en/stable/changelog.html#pytest-9-2-0-2026-10-27)，本機使用 9.2.0 執行驗證；沒有新增 API 需求，不提高下限。
- github/codeql-action 4.39.1→4.39.3 已升級（codeql.yml 改釘 SHA）


## 2026-11-08：決定 Python 最低版本與早期版本支援範圍

維護者已授權代為決定 ROADMAP 近期列「決定 Python 最低版本與早期版本支援範圍」。

### 決策
維持 `pyproject.toml` 的 `requires-python = ">=3.11"` 相容宣告，並正式界定早期 Python 版本的支援邊界與功能分級：
1. **靜態文本與語法檢查規則（推斷支援 Python >= 3.11.0）**：
   經逐條審閱與依賴分析，R-01 至 R-21 與 R-23 至 R-27 之常規檢查規則僅依賴標準庫（ast、re、pathlib、subprocess 等）及 PyYAML，未呼叫 Python 3.11.4+ 專用 API，推斷可在 Python 3.11.0+ 正常運行。注意：本機僅具備 Python 3.14 與 CPython 3.11.15 環境，未在 3.11.0 實機實測，本項結論為基於代碼依據之靜態推斷，非實測驗證。
2. **Doc-Drift 符號提取與 Runtime Bundle 解壓功能（包含 R-22，嚴格需要 Python >= 3.11.4）**：
   嚴格限制需要 Python >= 3.11.4（即標準庫具備 `tarfile.data_filter` 安全機制之環境）。
   - `policy_check/rules/r22_doc_reference.py:66` 於 PR 檢查比對 base 時呼叫 `symbols_at`，內部透過 `policy_check._safe_tar.extract_all_data_filtered` 安全解壓 `git archive` 封包；在 Python 3.11.0–3.11.3 執行時一律 fail-closed 拋出 `UnsafeTarSupportError`。
   - `policy_check.runtime_bundle`（`builder.py:236` 與 `integrity.py:103`）之打包快照解壓與安裝校驗同理透過 `extract_all_data_filtered` 執行，在缺少 `data_filter` 時一律 fail-closed 拒絕執行，嚴禁退回無過濾之不安全解壓。

### 依據與證據
1. **安全性優先且已具備完整測試覆蓋**：本 fork 於 2026-10-24 針對 CodeQL tarslip 警示導入 `policy_check/_safe_tar.py`，徹底封鎖無過濾解壓；`tests/test_safe_tar.py::test_fails_closed_without_data_filter` 驗證在缺少 `data_filter` 時正確拋出 `UnsafeTarSupportError` 且寫入 0 位元組（fail-closed）。
2. **規則依賴逐條查證**：全 repo 中僅 `policy_check/doc_drift/symbols.py:72`（由 R-22 呼叫）、`policy_check/runtime_bundle/builder.py:236` 與 `policy_check/runtime_bundle/integrity.py:103` 引用 `_safe_tar`。其餘規則（R-01 至 R-21、R-23 至 R-27）均不涉及 tar 封裝與解壓。
3. **安全警示查證無漏洞**：2026-11-08 實查 `gh api repos/SanHsien/paulsha-conventions/dependabot/alerts?state=open` 與 `gh api repos/SanHsien/paulsha-conventions/code-scanning/alerts?state=open`，開放告警皆為 0 筆（`[]`）。

### 重訪條件
當上游將 `requires-python` 調高至 `>=3.11.4` 或更高等級，或核心規則不再支援 Python 3.11.0–3.11.3 時，同步推進 `pyproject.toml` 宣告。

## 2026-12-25：同步上游 v1.0.20（`572cd48..3975cf9`，23 筆；PR #97、#99、#100，issue #96、#98）

**決定**：全部採用。`reviewed_through` 推進到 `3975cf946f3a866f78ba9b035ad8e6fe54f77e44`。

- 主要內容：缺資訊時不再回報通過（#84）、R-19 辨識帶路徑的測試指令（#83）、R-21 掃描 PR 每個 commit 與作者身分（#96）、
  轉公開前的唯讀稽核工具、preflight 可外部指定引擎版本（#95）。
- 衝突三處：`CLAUDE.md` 本 fork 已併入 `AGENTS.md`，改動套到 `AGENTS.md`；R-13、R-14 保留 `agent_files.canonical`／`required` 設定，
  並接上游的「尚未導入 conventions 就標未評估」判斷。
- `tests/test_git_reads.py` 在 Windows 連收集都會失敗（NTFS 沒有非 UTF-8 檔名），改成該平台只測合法檔名。
- issue #98（既有邊界問題的後續）在上游仍開著，等它修。

**驗證**：完整測試以 Linux CI 為準。Windows 上舊版本來就有 81 項因缺 ctags、不能建符號連結、需要 POSIX shell 而失敗；
新版多出的失敗都在這幾類。
- `policy_check/runtime_bundle/manager.py` 的 block scalar 標頭正則被 CodeQL 判為 `py/redos`，改成 `_block_scalar_indent()` 逐 token 判斷；40 萬筆隨機輸入與原正則比對，只有開頭是單獨冒號的無效 YAML 結果不同。

## 2026-12-26：CI 只在 Windows 跑

維護者只使用 Windows（2026-12-22 決定不維護 macOS 與 Linux）。本 repo 例外，`self-test.yml` 留在 Linux：policy 檢查與 doc-drift action 是由其他 repo 的 Linux runner 執行，換到 Windows 反而測不到實際執行環境。

**重審條件**：要在 Linux 或 macOS 上實際使用時。

## 2026-12-26：發版台帳測試只核對還存在的 tag

依維護者「只留最新 release 與 tag」的原則，舊 tag 已從本 fork 刪除，`test_releases_ledger.py` 因此解析不到舊列而紅燈。現在只核對還存在的 tag，並要求最新版的 tag 必須存在、指向台帳寫的提交、`VERSION` 一致。`RELEASES.md` 的舊列照上游保留，當作紀錄。
