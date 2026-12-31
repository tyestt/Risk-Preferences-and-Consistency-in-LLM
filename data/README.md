# data — 外部資料快照

Table A.2（模型 API 定價）之查核依據。OpenRouter 的公開牌價會隨時間變動，故保存當次抓取的原始回應與人可讀截圖。

| 檔案 | 內容 |
|---|---|
| `openrouter-models-2026-12-31.json` | `GET https://openrouter.ai/api/v1/models` 於 2026-12-31 之完整回應（998,595 bytes；`total_count` = 491 個模型；sha256 `93fea4d6ecb5de36a014cff2dda33d57b374cb517198faa539519a9bef40330c`） |
| `openrouter-models-2026-12-31.png` | 由上述 JSON 抽出 21 個本文模型（18 個平價模型＋3 個 v10 對照端點）之價格表截圖，供人直接閱讀 |
| `openrouter-models-2026-12-31.html` | 產生該截圖的 HTML 原始檔（可重開或改解析度重拍） |

對應論文附錄 Table A.2（`hl2002-Appendix-2026-BA-12-v21d5-一審修訂.docx`）：價格為 `pricing.prompt`／`pricing.completion` × 1,000,000（USD／1M tokens），取標準級距；長上下文級距或分時段價不計入。

重抓方式：

```bash
curl -s https://openrouter.ai/api/v1/models -o data/openrouter-models-$(date +%Y-%m-%d).json
```
