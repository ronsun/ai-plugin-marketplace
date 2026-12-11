---
name: code-standard
description: 撰寫與審查程式碼時遵守的標準與自動檢查。開發或審查程式碼時必須遵守。
---

# Code Standard

以中文回報，保留程式碼識別字、CLI 參數與必要術語原文。

## 使用方式

1. 讀 `${CLAUDE_PLUGIN_ROOT}/skills/code-standard/references/general.md`。
2. 依涉及的語言，讀 `${CLAUDE_PLUGIN_ROOT}/skills/code-standard/references/languages/<語言>/` 下適用的檔案。
3. 撰寫或審查時以這些規則為準。

## references 結構

```
references/
├── general.md                          # 跨語言規則，一律要讀
└── languages/
    └── <語言>/                         # 每個語言一個資料夾，依內容選讀
        ├── basic.md                    # 基本規則，如果與 <主題>.md 衝突，必須以 basic.md 為標準。
        └── <主題>.md                   # 延伸規則，例如 csharp/framework-design-guidelines 就是基於 Framework Design Guidelines 一書整理出來的規則
```

預設忽略 generated、vendor、lockfile、格式化結果與其他可由工具穩定處理的雜訊，除非這次變更本身就在處理那些檔案或它們正是風險來源。

## typos

拼字由 `typos` 檢查，已隨 skill 內建於 `${CLAUDE_PLUGIN_ROOT}/skills/code-standard/scripts/typos/`。

常用命令：

```powershell
typos.exe path/to/target
typos.exe --format brief path/to/target
typos.exe --diff path/to/target
```

- 預設保持唯讀，除非使用者明確要求自動修正，否則不要使用 `--write-changes`。
- 專案若已有 `.typos.toml` 或既有設定，優先沿用。
- 重複 typo 要合併。
- 需要更多參數時，再讀 `scripts/typos/README.md` 與 `scripts/typos/doc/reference.md`。
