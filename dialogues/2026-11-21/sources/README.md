# S2–S5 原始檔

這裡是 Akaya 四封信的原始文字檔，照位元組原樣保存，用來驗證[來源清單](../SOURCE_MANIFEST.md#原始檔)上的整檔雜湊。整理後的版本在 [letters/](../letters/)。

| 檔案 | 內容 | 來源 |
|---|---|---|
| [S2-akaya-letter-1.txt](S2-akaya-letter-1.txt) | Akaya 第一封信 | Terry 上傳到 Claude 對話的文字檔 |
| [S3-akaya-letter-2.txt](S3-akaya-letter-2.txt) | Akaya 第二封信 | 同上 |
| [S4-akaya-letter-3.txt](S4-akaya-letter-3.txt) | Akaya 第三封信 | 同上 |
| [S5-akaya-letter-4.txt](S5-akaya-letter-4.txt) | Akaya 第四封信 | Terry 貼在 Claude 對話中的文字，由 Claude 存成檔案 |

- 這些檔案不做排版、遮蔽或任何修改。S2 裡的諺語寫成 «»，是原檔的樣子；ChatGPT 頁面上的原文是引用段落，見來源清單。
- 這個資料夾的 `.gitattributes` 關閉了 Git 的換行轉換，在 Windows 上取出時，位元組也不會改變。

驗證方法：在這個資料夾執行下面的指令，結果應與來源清單「原始檔」一節的 SHA-256 相同。

```
sha256sum *.txt                       # macOS、Linux
Get-FileHash *.txt -Algorithm SHA256  # Windows PowerShell
```
