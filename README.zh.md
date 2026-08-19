<h1 align="center">TDD</h1>

<p align="center">
  <a href="README.md">English</a> |
  <a href="README.zh.md"><b>繁體中文</b></a>
</p>

<p align="center">
  <a href="https://github.com/joneshong-skills/tdd/blob/main/LICENSE"><img src="https://img.shields.io/github/license/joneshong-skills/tdd?style=flat-square" alt="License"></a>
  <a href="https://github.com/joneshong-skills/tdd/stargazers"><img src="https://img.shields.io/github/stars/joneshong-skills/tdd?style=flat-square" alt="Stars"></a>
  <img src="https://img.shields.io/badge/version-1.1.0-blue?style=flat-square" alt="Version">
</p>

<p align="center">測試驅動開發守則 -- 先寫測試、看它失敗、寫最少程式碼讓它通過、再整理。</p>

---

## 功能特色

- **紅-綠-重構狀態機** -- 強制執行經典 TDD 循環，各階段之間設有明確的關卡檢查
- **鐵律執行** -- 沒有失敗測試就不能寫產品程式碼；違規時立即觸發回退
- **嚴格模式** -- 可選 `--strict` 旗標啟動違規掃描、孤立實作偵測與強制回退協議
- **Bug 修復模式** -- 結構化工作流，先以失敗測試重現 Bug 再進行修復
- **代理委派階段** -- worker 代理處理 RED/GREEN/REFACTOR，reviewer 驗證測試，explorer 掃描違規
- **驗證清單** -- 內建檢查清單確保先寫測試、正確的失敗原因、最少程式碼與無回歸

## 使用方式

**觸發短語**: 「TDD」、「測試驅動」、「先寫測試」、「TDD 開發」、「強制 TDD」、「守紀律」

```bash
# 標準 TDD 循環
tdd "使用者註冊驗證 email 格式"

# 嚴格執行模式
tdd "付款處理退款邏輯" --strict

# 以 TDD 修復 Bug
tdd "fix: email 含大寫時登入失敗"
```

## 工作流程

1. **RED（紅燈）** -- 為一個行為寫一個最小測試；執行並確認它因功能缺失而失敗（非語法/匯入錯誤）
2. **GREEN（綠燈）** -- 寫最少的程式碼讓新測試通過；確認所有既有測試仍然通過；移除任何刪掉也不會影響測試的程式碼
3. **REFACTOR（重構）** -- 整理程式碼（消除重複、重新命名、提取輔助函數）但不新增行為；每次變更後所有測試必須維持綠燈
4. **REPEAT（重複）** -- 帶著下一個行為回到 RED；若在沒有失敗測試的情況下寫了實作程式碼，則回退（REVERT）並從 RED 重新開始

## 整合

| 技能 | 關係 |
|------|------|
| **systematic-debugging / four-step-debug** | 當測試揭示非預期的失敗時使用 |
| **verification-before-completion** | 清單全數通過後 TDD 循環才算完成 |
| **code-review-interceptor** | GREEN 之後觸發品質檢查點，再進入 REFACTOR |
| **skill-tester** | T4 執行期檢查 |

## 安裝

1. 將技能目錄複製或 clone 至 `~/.claude/skills/tdd/`
2. Claude Code 會透過 `SKILL.md` 自動探索此技能
3. 可選：閱讀 `references/rationalizations.md` 了解常見的 TDD 藉口與反駁

## 授權

[MIT](LICENSE)
