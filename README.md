# 狸注音下載與模型資產

[狸注音](https://funkeyyou.github.io/LiliBopomofo-models/) 的正式安裝檔、裝置端選字模型與 macOS 使用的簽章 manifest。

## Windows x64 0.4.1

[下載安裝程式（113.8 MB）](https://github.com/funkeyyou/LiliBopomofo-models/releases/download/windows-v0.4.1/LiliBopomofo-0.4.1-Windows-x64-Setup.exe) · [ZIP（72.3 MB）](https://github.com/funkeyyou/LiliBopomofo-models/releases/download/windows-v0.4.1/LiliBopomofo-0.4.1-Windows-x64.zip) ·
[安裝與啟用](https://funkeyyou.github.io/LiliBopomofo-models/windows.html) · [GitHub Release](https://github.com/funkeyyou/LiliBopomofo-models/releases/tag/windows-v0.4.1)

Windows 安裝程式未簽章，請先比對 [SHA-256](https://github.com/funkeyyou/LiliBopomofo-models/releases/download/windows-v0.4.1/SHA256SUMS.txt)。兩種格式都已內建 V3＋Lili-Base，
不必另裝模型。右鍵開啟「AI 智慧選字」，自訂 GGUF 路徑留白，即可在本機比較最多 16 個整句候選。
[跨平台模型包](https://github.com/funkeyyou/LiliBopomofo-models/releases/download/windows-v0.4.1/LiliBopomofo-V3-Base-0.4.0-models.zip) 沿用 0.4.0 的模型檔，供開發整合使用，不是 macOS 安裝檔，不能直接替換 GGUF。

## macOS 模型檔案

| 檔案 | 用途 |
|---|---|
| `manifest.json` | app 讀的清單：模型網址、sha256、RAM 門檻、重排參數 |
| `manifest.json.sig` | 上面那個檔的 Ed25519 簽章（64 bytes，raw） |
| Releases 的 `.gguf` | 模型本體 |

## 為什麼要簽章

manifest **同時攜帶模型網址與 α/β 重排權重**，所以它是一個「能靜默改變輸入法行為」
的攻擊面。app 內 pin 住公鑰，只接受對應私鑰簽出來的 manifest；驗的是
`manifest.json` 的**原始位元組**，不是重新序列化後的 JSON。

也就是說：**`manifest.json` 一旦被任何工具重新格式化（縮排、排序、換行），簽章就失效**。
要改內容請重新簽，不要手動編輯後直接推。

模型下載完之後還會再驗一次 sha256，**驗過才搬進載入路徑**——
順序是刻意的，反過來會讓壞檔短暫出現在會被載入的位置。

## 授權

舊版 GGUF 模型由 [Qwen/Qwen3.5-0.8B-Base](https://huggingface.co/Qwen)（Apache-2.0）
量化並剪裁詞彙表而來，授權不變（見 `NOTICE`）。

Windows 版 V3 與 Lili-Base 是另外訓練的模型，並非該 GGUF 的量化版本。各平台的授權與第三方聲明隨安裝器提供。

## 下載狸注音

https://funkeyyou.github.io/LiliBopomofo-models/
