# TagLedger

[English](../../README.md) · [简体中文](../../README.zh-CN.md) · [參與貢獻](../../CONTRIBUTING.md)

TagLedger 把 Git 儲存庫當下的標籤和物件 ID 存成 JSON。隔一段時間再比對，便能找出新增、刪除、移動或重建過的標籤。`verify` 只讀取標籤並產生比對結果，基準檔由你決定何時更新。

## 安裝

需要 Python 3.11 以上與 Git 2.30 以上。從 TagLedger 原始碼目錄執行：

```console
python -m pip install .
tagledger --version
```

## 記錄與比對

把下面網址換成你已核對的來源。也可以指定本機 Git 儲存庫的路徑。

```console
tagledger snapshot https://github.com/OWNER/REPOSITORY.git --output .tagledger/repository.json --mutable stable
tagledger verify .tagledger/repository.json
```

`stable` 在這個例子中是允許移動的標籤。請依上游實際的標籤規則調整 `--mutable`。要保留 HTML 或 SARIF 報告，可在 `verify` 加上 `--html 路徑` 或 `--sarif 路徑`。預設會拒絕覆寫現有檔案。

- `0`：沒有錯誤或警告，仍可能列出新增標籤。
- `1`：固定版本的標籤發生變動，或有其他警告需要檢查。
- `2`：輸入、Git 或報告寫入出錯。

首次記錄前，先從可信來源確認版本。物件 ID 可以辨識 Git 物件，但無法證明發行版本的真實性。基準和報告可能記下來源網址、標籤和本機路徑。分享前請檢查這些資料，網址切勿帶入憑證。

授權採用 [MIT](../../LICENSE)。
