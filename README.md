# Sculta 為什麼省 token

互動說明頁：[中文](https://jason9075.github.io/sculta-explained/?lang=zh)｜[English](https://jason9075.github.io/sculta-explained/?lang=en)

An interactive page, in Chinese and English, on why the Sculta 3D modeling engine uses fewer LLM tokens than Blender scripts.

說明 [Sculta](https://github.com/wrong-nebula/sculta) 這個 3D 建模引擎，為什麼比 Blender 腳本更省 LLM token。

- 依零件和模型比較 token 用量
- 四個 MCP 工具的用法與實際回覆
- 時序圖：LLM 怎麼學會呼叫，做錯又怎麼修
- 85 個函式的圖鑑，可搜尋

## 本機預覽

純靜態網頁，不需要建置：

```bash
python3 -m http.server 8000
```

## 修改文字

中文寫在 `index.html`，英文寫在 `en.js`，以中文原文為鍵。改了中文，`en.js` 對應的鍵也要一起改。

## 資料來源

token 與時間由 Sculta repo 的 `bench/results/matrix_trials.jsonl` 重新加總，沒有重跑模型。零件圖與引擎回覆由 Sculta 0.5.1 實際產生。

這是非官方的說明頁，與 Sculta 專案無隸屬關係。

## 授權

本頁以 [MIT](LICENSE) 授權。頁面引用的 Sculta 語法說明與測試資料來自 Sculta 專案（GPL-3.0-or-later）。
