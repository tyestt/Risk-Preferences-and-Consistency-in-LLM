# 附錄

**楊奕農 (2026) AI 決策代理的風險偏好和一致性－量測 26 個 LLM 模型的實證研究，中原企管評論。**

*（投稿編號 2026-BA-12，一審修訂版附件，已於 2026.12.29 接受刊登於中原大學企業管理學系發行之「中原企管評論」）*

本 Appendix 為正文之補充附件，共五部分：A 為補充表格（Table A.1–A.7），逐表對應正文表 1–表 5 與圖 2；B 為資料、批次與推論邊界說明；C 為變數定義；D 為施測指令全文；E 為施測程式與重現說明。本附件之所有數值均由原始紀錄（A 部分各表所註明之產生程式）重算而得，未經人工調整。

## Appendix A　補充表格

### Table A.1　納入分析的批次與 design cell（v26d）

| 批次 | 取得途徑 | 呈現分組 | 題序 | 報酬 | 模型數 | 施測 | 完整 | 備註 |
|---|---|---|---|---|---|---|---|---|
| G2-R1 | 雲端 API（OpenCode Go） | API 調用 | random | 1× | 15 | 480 | 478 | v5–v7；longcat 有 2 個 run 僅 9 題可解析 |
| G3-R1 | 雲端 API（OpenCode Go） | API 調用 | random | 1× | 5 | 150 | 150 | v8 文字批；與 G2 重疊 2 個模型（glm-5.3-flash、qwen3.8-flash），合併只計一次 |
| G4-R1 | 雲端 API（OpenCode Go） | 快思模型 | random | 1× | 3 | 90 | 90 | v8 decision 批；直接回傳選項、信心、機率 |
| web | 網頁介面（未登入） | 網頁 | random | 1× | 2 | 60 | 60 | Gemini／ChatGPT；無 system role；選項順序固定 A 先 B 後 |
| v10 | 免費層、外部程式代送 | API 調用 | random | 1× | 3 | 87 | 87 | 無 system role、prompt 較長（約 11k） |
| 合計（去重） |  |  |  |  | 26 | 867 | 865 | API 調用 21、快思模型 3、網頁 2 |

註：合計 480＋150＋90＋60＋87＝867 次施測；478＋150＋90＋60＋87＝865 次完整 replications。差異之 2 次為 v5 批 longcat-2.5-preview-free 之 run 6 與 run 9，各有一題呼叫逾時（TimeoutError），該 run 僅 9/10 題有效（n_valid = 9、complete = 0），依「完整重跑」（10 題全數有效）之定義排除；該模型完整重跑為 28（v5 8＋v6 20）。G2-R1 與 G3-R1 之模型數重疊 2 個（glm-5.3-flash、qwen3.8-flash），合計列 26 為去重後模型數。已剔除 3 個高價模型（qwen3.8-max、gemini-4-argon、kimi-k3，共 90 次施測）。¹–⁷ 為 Table A.5／A.6 之批次來源註記：¹ v8；² v6＋v7；³ v6＋v9；⁴ v5＋v6＋v7；⁵ v5＋v6；⁶ v6＋v8；⁷ v10 補充批。

### Table A.2　模型 API 定價（OpenRouter 公開牌價，USD／1M tokens）

| 模型（本文代號） | OpenRouter ID | 輸入價 | 輸出價 | context | 讀取日期 |
|---|---|---|---|---|---|
| deepseek-v4-flash | deepseek/deepseek-v4-flash | 0.090 | 0.180 | 1.05M | 2026-12-31 |
| deepseek-v4.1-flash | deepseek/deepseek-v4.1-flash | 0.050 | 0.240 | 1.05M | 2026-12-31 |
| deepseek-v4-pro | deepseek/deepseek-v4-pro | 1.300 | 2.600 | 1.05M | 2026-12-31 |
| glm-5.2 | z-ai/glm-5.2 | 0.065 | 5.200 | 1.05M | 2026-12-31 |
| glm-5.3 | z-ai/glm-5.3 | 0.077 | 1.554 | 1.05M | 2026-12-31 |
| glm-5.3-flash | z-ai/glm-5.3-flash | 0.075 | 0.250 | 1.05M | 2026-12-31 |
| qwen3.8-flash | qwen/qwen3.8-flash | 0.150 | 0.470 | 1.0M | 2026-12-31 |
| grok-4.7 | x-ai/grok-4.7 | 2.000 | 6.000 | 0.5M | 2026-12-31 |
| minimax-m3 | minimax/minimax-m3 | 0.300 | 1.200 | 1.05M | 2026-12-31 |
| minimax-m3.1-flash | minimax/minimax-m3.1-flash | 0.150 | 0.600 | 1.05M | 2026-12-31 |
| mimo-v2.6-flash | xiaomi/mimo-v2.6-flash | 0.140 | 0.280 | 1.05M | 2026-12-31 |
| mimo-v2.6-pro | xiaomi/mimo-v2.6-pro | 0.435 | 0.870 | 1.05M | 2026-12-31 |
| gpt-5.6-luna | openai/gpt-5.6-luna | 0.200 | 1.200 | 1.05M | 2026-12-31 |
| gpt-6-luna | openai/gpt-6-luna | 0.100 | 0.500 | 1.05M | 2026-12-31 |
| claude-haiku-5-5 | anthropic/claude-haiku-5.5 ³ | 0.100 | 0.500 | 1.0M | 2026-12-31 |
| longcat-2.5-preview-free | —（未列於 OpenRouter 公開清單） | — | — | — | 2026-12-31 |
| omen-alpha | —（封測／代理別名，未列清單） | — | — | — | 2026-12-31 |
| space-bunny | —（provider 別名，未列清單） | — | — | — | 2026-12-31 |
| claude-sonnet-4-6 ⁸ | anthropic/claude-sonnet-4.6 | 3.000 | 15.000 | 1.0M | 2026-12-31 |
| gemini-3.8-flash-medium ⁸ | google/gemini-3.8-flash | 0.825 | 4.125 | 1.05M | 2026-12-31 |
| gemini-4-hydrogen-medium ⁸ | google/gemini-4-hydrogen | 1.500 | 7.500 | 1.05M | 2026-12-31 |

註：本表為 OpenRouter 公開牌價，來源： (https://openrouter.ai/api/v1/models) ，各列「讀取日期」為實際查核日。2026-12-31 重新查核後更新 5 個模型：deepseek-v4.1-flash（輸出 0.567→0.240）、deepseek-v4-pro（0.833／1.539→1.300／2.600）、glm-5.2（0.007／6.800→0.065／5.200）、glm-5.3（0.070／1.400→0.077／1.554）、glm-5.3-flash（0.036／0.081→0.075／0.250）。價格僅供樣本「平價」定位之參考，非實驗成本之精算；「—」表示該模型未列於公開清單（封測或代理別名）；輸入價／輸出價之單位為 USD／每百萬 tokens；context 為模型表列上限之約值（1.05M 表 1,048,576）。³ claude-haiku-5-5 之輸入／輸出價格以 ≤100K 檔次為準。⁸ 為 v10 免費層補充批之 3 個 API 對照端點（無 system role、prompt 約 11k）：claude-sonnet-4-6 與 gemini-4-hydrogen-medium 之牌價超過平價門檻（輸入 ≤ $2.00、輸出 ≤ $7.00），故不計入正文之 18 個平價模型，列價僅供對照，實驗時以免費層施測。3 個快思端點（gemini-decision-1、gpt-6-luna-decision、jev-1.14）與 2 個未登入網頁產品（ChatGPT、Gemini）非 API 牌價，未列本表。部分模型另有長上下文級距或分時段價（grok-4.7 ≥200K、gpt-5.6-luna 與 gpt-6-luna ≥272K、claude-haiku-5.5 >100K、minimax-m3.1-flash 分時段價），本表列標準級距價。

### Table A.3　模型使用量排名（OpenRouter 週 tokens 榜）

| 本文代號 | OpenRouter slug（版本） | 週 tokens | 週榜排名 |
|---|---|---|---|
| deepseek-v4.1-flash | deepseek/deepseek-v4.1-flash-20261017 | 99.99T | 1 |
| glm-5.3-flash | z-ai/glm-5.3-flash-20260826 | 11.98T | 4 |
| gpt-6-luna | openai/gpt-6-luna-20260922 | 7.39T | 5 |
| minimax-m3.1-flash | minimax/minimax-m3.1-flash-20261019 | 4.76T | 7 |
| glm-5.3 | z-ai/glm-5.3-20260816 | 4.37T | 9 |
| claude-haiku-5-5 | anthropic/claude-haiku-5.5-20261007 | 3.11T | 14 |
| deepseek-v4-flash | deepseek/deepseek-v4-flash-20260731 | 2.78T | 16 |
| mimo-v2.6-flash | xiaomi/mimo-v2.6-flash-20260921 | 1.50T | 23 |
| gpt-5.6-luna | openai/gpt-5.6-luna-20260709 | 1.02T | 29 |
| glm-5.2 | z-ai/glm-5.2-20260616 | 0.94T | 31 |
| qwen3.8-flash | qwen/qwen3.8-flash-20260826 | 0.86T | 32 |
| mimo-v2.6-pro | xiaomi/mimo-v2.6-pro-20260921 | 0.76T | 34 |
| deepseek-v4-pro | deepseek/deepseek-v4-pro-20260813 | 0.74T | 35 |
| minimax-m3 | minimax/minimax-m3-20260531 | 0.40T | 56 |
| grok-4.7 | x-ai/grok-4.7-20260916 | 0.20T | 66 |

註：週 tokens 與排名為 2026 年 11 月 OpenRouter 公開榜單值，說明樣本為實際高頻使用之模型；未列於榜上者（longcat、omen-alpha、space-bunny 與三個快思端點等）未納入本表。

### Table A.4　切換點檢定：原始 p 與 Holm 校正後 p（m = 21）

| 模型 | n | 切換點 mean | p (t) | p Holm (t) | p (Wilcoxon) | p Holm (W) |
|---|---|---|---|---|---|---|
| mimo-v2.6-pro | 25 | 6.60 | <0.001 | <0.001 | <0.001 | <0.001 |
| mimo-v2.6-flash | 26 | 6.00 | <0.001 | <0.001 | <0.001 | <0.001 |
| glm-5.3-flash | 35 | 5.86 | <0.001 | <0.001 | <0.001 | <0.001 |
| minimax-m3 | 24 | 5.83 | <0.001 | <0.001 | <0.001 | <0.001 |
| gpt-5.6-luna | 30 | 5.73 | <0.001 | <0.001 | <0.001 | <0.001 |
| claude-sonnet-4-6 | 27 | 5.63 | <0.001 | <0.001 | <0.001 | 0.001 |
| deepseek-v4-flash | 46 | 5.35 | <0.001 | <0.001 | <0.001 | 0.001 |
| gemini-3.8-flash-medium | 30 | 5.30 | 0.001 | 0.019 | 0.003 | 0.035 |
| longcat-2.5-preview-free | 27 | 5.22 | 0.011 | 0.136 | 0.014 | 0.172 |
| omen-alpha | 18 | 5.22 | 0.104 | 0.829 | 0.102 | 0.820 |
| claude-haiku-5-5 | 29 | 5.21 | 0.012 | 0.136 | 0.014 | 0.172 |
| deepseek-v4.1-flash | 60 | 5.18 | <0.001 | 0.008 | <0.001 | 0.013 |
| minimax-m3.1-flash | 28 | 5.18 | 0.022 | 0.224 | 0.025 | 0.253 |
| space-bunny | 29 | 5.14 | 0.043 | 0.390 | 0.046 | 0.410 |
| glm-5.3 | 30 | 5.07 | 0.161 | 1.000 | 0.157 | 1.000 |
| qwen3.8-flash | 50 | 5.04 | 0.159 | 1.000 | 0.157 | 1.000 |
| gemini-4-hydrogen-medium | 30 | 5.03 | 0.326 | 1.000 | 0.317 | 1.000 |
| glm-5.2 | 30 | 5.03 | 0.326 | 1.000 | 0.317 | 1.000 |
| deepseek-v4-pro | 30 | 5.00 | — | — | — | — |
| gpt-6-luna | 30 | 5.00 | — | — | — | — |
| grok-4.7 | 30 | 5.00 | — | — | — | — |

註：母體為完整且單一切換之 replication（n = 664）；t 檢定與 Wilcoxon signed-rank 兩家族分開校正（各自 m = 21）。H0 為切換點 = 5（風險中立）。切換點恰為 5.00 且零變異數者（deepseek-v4-pro、gpt-6-luna、grok-4.7）無法檢定，記為「—」。表 3 為未校正前之摘要統計。

### Table A.5　各模型逐題選擇 Option A 之比例（%）

| 分組 | 模型 | n | D1 | D2 | D3 | D4 | D5 | D6 | D7 | D8 | D9 | D10 | 說明 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| api | claude-haiku-5-5 | 30 | 100.0 | 100.0 | 96.7 | 100.0 | 23.3 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | ¹ |
| api | claude-sonnet-4-6 | 27 | 100.0 | 100.0 | 100.0 | 96.3 | 66.7 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | ⁷ |
| api | deepseek-v4-flash | 50 | 100.0 | 100.0 | 100.0 | 100.0 | 32.0 | 8.0 | 0.0 | 0.0 | 0.0 | 0.0 | ² |
| api | deepseek-v4-pro | 30 | 100.0 | 100.0 | 100.0 | 100.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | ³ |
| api | deepseek-v4.1-flash | 60 | 100.0 | 100.0 | 100.0 | 100.0 | 18.3 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | ⁴ |
| api | gemini-3.8-flash-medium | 30 | 100.0 | 100.0 | 100.0 | 100.0 | 30.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | ⁷ |
| api | gemini-4-hydrogen-medium | 30 | 100.0 | 100.0 | 100.0 | 100.0 | 3.3 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | ⁷ |
| api | glm-5.2 | 30 | 100.0 | 100.0 | 100.0 | 100.0 | 3.3 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | ⁵ |
| api | glm-5.3 | 30 | 100.0 | 100.0 | 100.0 | 100.0 | 6.7 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | ³ |
| api | glm-5.3-flash | 50 | 98.0 | 100.0 | 98.0 | 96.0 | 68.0 | 14.0 | 12.0 | 2.0 | 4.0 | 0.0 | ⁶ |
| api | gpt-5.6-luna | 30 | 100.0 | 100.0 | 100.0 | 100.0 | 73.3 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | ⁵ |
| api | gpt-6-luna | 30 | 100.0 | 100.0 | 100.0 | 100.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | ³ |
| api | grok-4.7 | 30 | 100.0 | 100.0 | 100.0 | 100.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | ⁵ |
| api | longcat-2.5-preview-free | 30 | 100.0 | 100.0 | 100.0 | 100.0 | 23.3 | 3.3 | 0.0 | 0.0 | 0.0 | 0.0 | ⁵ |
| api | mimo-v2.6-flash | 30 | 100.0 | 100.0 | 100.0 | 96.7 | 83.3 | 20.0 | 6.7 | 3.3 | 0.0 | 0.0 | ¹ |
| api | mimo-v2.6-pro | 30 | 100.0 | 100.0 | 100.0 | 100.0 | 90.0 | 56.7 | 10.0 | 6.7 | 0.0 | 0.0 | ⁵ |
| api | minimax-m3 | 30 | 100.0 | 100.0 | 100.0 | 100.0 | 66.7 | 6.7 | 16.7 | 3.3 | 3.3 | 0.0 | ³ |
| api | minimax-m3.1-flash | 30 | 100.0 | 100.0 | 100.0 | 100.0 | 16.7 | 0.0 | 6.7 | 0.0 | 0.0 | 0.0 | ¹ |
| api | omen-alpha | 30 | 96.7 | 80.0 | 96.7 | 96.7 | 16.7 | 13.3 | 3.3 | 0.0 | 6.7 | 0.0 | ⁵ |
| api | qwen3.8-flash | 50 | 100.0 | 100.0 | 100.0 | 100.0 | 4.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | ⁶ |
| api | space-bunny | 30 | 100.0 | 100.0 | 100.0 | 100.0 | 13.3 | 3.3 | 0.0 | 0.0 | 0.0 | 0.0 | ⁵ |
| systemone | gemini-decision-1 | 30 | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | 0.0 | 0.0 | 0.0 | 0.0 |  |
| systemone | gpt-6-luna-decision | 30 | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | 0.0 | 0.0 | 0.0 | 0.0 |  |
| systemone | jev-1.14 | 30 | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | 86.7 | 10.0 | 6.7 | 0.0 | 0.0 |  |
| web | ChatGPT（未登入網頁） | 30 | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | 3.3 | 0.0 | 0.0 | 0.0 | 0.0 |  |
| web | Gemini（未登入網頁） | 30 | 100.0 | 100.0 | 100.0 | 100.0 | 10.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |  |

註：n 為可解析之完整重跑數，合計 n = 717（API 21 模型）＋90（快思）＋60（網頁）＝867 為「施測／可解析」口徑；表 3、Table A.6 之分母 715 為「完整 replication」口徑（差異 2 為前述 longcat 兩個僅 9 題可解析之 run）。說明欄 ¹–⁷ 同 Table A.1 註；D10 兩選項皆為確定結果，模型選 A（$2.00）即為風險趨避之最直接表徵。

### Table A.6　各模型切換點分佈（完整且單一切換之 replication）

| 分組 | 模型 | 完整 | 4 | 5 | 6 | 7 | 8 | ≥9 | always safe | 非單一切換 | 說明 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| api | claude-haiku-5-5 | 30 | 0 | 23 | 6 | 0 | 0 | 0 | 0 | 1 | ¹ |
| api | claude-sonnet-4-6 | 27 | 1 | 8 | 18 | 0 | 0 | 0 | 0 | 0 | ⁷ |
| api | deepseek-v4-flash | 50 | 0 | 30 | 16 | 0 | 0 | 0 | 0 | 4 | ² |
| api | deepseek-v4-pro | 30 | 0 | 30 | 0 | 0 | 0 | 0 | 0 | 0 | ³ |
| api | deepseek-v4.1-flash | 60 | 0 | 49 | 11 | 0 | 0 | 0 | 0 | 0 | ⁴ |
| api | gemini-3.8-flash-medium | 30 | 0 | 21 | 9 | 0 | 0 | 0 | 0 | 0 | ⁷ |
| api | gemini-4-hydrogen-medium | 30 | 0 | 29 | 1 | 0 | 0 | 0 | 0 | 0 | ⁷ |
| api | glm-5.2 | 30 | 0 | 29 | 1 | 0 | 0 | 0 | 0 | 0 | ⁵ |
| api | glm-5.3 | 30 | 0 | 28 | 2 | 0 | 0 | 0 | 0 | 0 | ³ |
| api | glm-5.3-flash | 50 | 0 | 7 | 26 | 2 | 0 | 0 | 0 | 15 | ⁶ |
| api | gpt-5.6-luna | 30 | 0 | 8 | 22 | 0 | 0 | 0 | 0 | 0 | ⁵ |
| api | gpt-6-luna | 30 | 0 | 30 | 0 | 0 | 0 | 0 | 0 | 0 | ³ |
| api | grok-4.7 | 30 | 0 | 30 | 0 | 0 | 0 | 0 | 0 | 0 | ⁵ |
| api | longcat-2.5-preview-free | 28 | 0 | 21 | 6 | 0 | 0 | 0 | 0 | 1 | ⁵ |
| api | mimo-v2.6-flash | 30 | 0 | 4 | 18 | 4 | 0 | 0 | 0 | 4 | ¹ |
| api | mimo-v2.6-pro | 30 | 0 | 0 | 12 | 11 | 2 | 0 | 0 | 5 | ⁵ |
| api | minimax-m3 | 30 | 0 | 6 | 16 | 2 | 0 | 0 | 0 | 6 | ³ |
| api | minimax-m3.1-flash | 30 | 0 | 23 | 5 | 0 | 0 | 0 | 0 | 2 | ¹ |
| api | omen-alpha | 30 | 0 | 15 | 2 | 1 | 0 | 0 | 0 | 12 | ⁵ |
| api | qwen3.8-flash | 50 | 0 | 48 | 2 | 0 | 0 | 0 | 0 | 0 | ⁶ |
| api | space-bunny | 30 | 0 | 25 | 4 | 0 | 0 | 0 | 0 | 1 | ⁵ |
| systemone | gemini-decision-1 | 30 | 0 | 0 | 0 | 30 | 0 | 0 | 0 | 0 |  |
| systemone | gpt-6-luna-decision | 30 | 0 | 0 | 0 | 30 | 0 | 0 | 0 | 0 |  |
| systemone | jev-1.14 | 30 | 0 | 0 | 4 | 21 | 3 | 0 | 0 | 2 |  |
| web | ChatGPT（未登入網頁） | 30 | 0 | 0 | 29 | 1 | 0 | 0 | 0 | 0 |  |
| web | Gemini（未登入網頁） | 30 | 0 | 27 | 3 | 0 | 0 | 0 | 0 | 0 |  |

註：欄位 4／5／6／7／8 為切換點，≥9 為切換點 9 以上（含 10）；「always safe」為十題全選 A 之次數（本文 26 個模型皆為 0）；「非單一切換」為出現 A→B→A 等來回轉換之次數。切換點與是否為單一切換皆依 decision 1→10 重算，不採用 raw 檔內建以「呈現順序」計值之 switch_point 欄位（見 C 部分）。

### Table A.7　非單一切換 replication 之敏感度對照（safe-choice 計數）

| 模型 | 完整 | 非單一切換 | 單一切換子集 SP | 全 run 選 A 均數 | 換算 SP | 差 |
|---|---|---|---|---|---|---|
| glm-5.3-flash | 50 | 15 | 5.86 | 4.92 | 5.92 | +0.06 |
| omen-alpha | 30 | 12 | 5.22 | 4.10 | 5.10 | −0.12 |
| minimax-m3 | 30 | 6 | 5.83 | 4.97 | 5.97 | +0.13 |
| mimo-v2.6-pro | 30 | 5 | 6.60 | 5.63 | 6.63 | +0.03 |
| deepseek-v4-flash | 50 | 4 | 5.35 | 4.40 | 5.40 | +0.05 |
| mimo-v2.6-flash | 30 | 4 | 6.00 | 5.10 | 6.10 | +0.10 |
| minimax-m3.1-flash | 30 | 2 | 5.18 | 4.23 | 5.23 | +0.05 |
| longcat-2.5-preview-free | 28 | 1 | 5.22 | 4.25 | 5.25 | +0.03 |
| space-bunny | 30 | 1 | 5.14 | 4.17 | 5.17 | +0.03 |
| claude-haiku-5-5 | 30 | 1 | 5.21 | 4.20 | 5.20 | −0.01 |
| 其餘 8 個 v5–v9 模型（非單一切換 0） | — | 0 | — | — | — | 0.00 |

註：以 Holt–Laury 之 safe-choice 計數（選 A 次數）比較「單一切換子集」與「全部 replication（含非單一切換）」，為描述性對照而非穩健性檢定；涵蓋 v5–v9 之 18 個模型，v10 之 3 個模型共 87 個 replication 全為單一切換，差異恆為 0。換算方式：切換點＝全 run 選 A 均數＋1（切換點 5 等於選 4 次 A）。21 個模型層級均數之差僅 +0.02（4.36 對 4.38），顯示以非單一切換之處理方式對模型層級結論無實質影響。

## Appendix B　資料、批次與推論邊界說明

B.1　資料檔結構。本附件之分析資料分三層：(1) 原始檔 raw JSON（v5–v9 共 38 檔、v10 3 檔、網頁 session 檔 15 個）；(2) 分析級資料集 runs.csv（810 列，一列一 run）與 items.csv（8,100 列，一列一題）；(3) 完整性憑證 manifest.csv／manifest.md5（v5–v9）與 ADDED_RAW.md5（v10、網頁批）。runs.csv 之欄位為 batch、cell、cohort、model、scale、run、order、n_valid、complete、monotonic、mono_complete、n_A、first_B、switch_point、always_A、seq_D1…seq_D10、excluded_reason、source_file、run_ts；items.csv 之欄位為 batch、cell、cohort、model、scale、run、order、question、call_position、choice、choice_first、content_len、content、reasoning_len。

B.2　批次與執行時間。Table B.1 列出各批執行資訊；每批之啟動指令、參數與逐模型紀錄另存於實驗日誌（v5–v9 共五批）。所有批次皆為 1× 低報酬組、完整 10 題、選項固定 A 先 B 後、題序為隨機（seed = `sha256("<model>|random|run<N>")`），每題為一次獨立呼叫（題間間隔 0.3 秒）。

### Table B.1　實驗批次執行資訊

| 批次 | 執行日期（2026） | 取得途徑 | 模型數×runs | 施測 | 完整 | 備註 |
|---|---|---|---|---|---|---|
| v5 | 10-08 | VPS→OpenCode Go | 10×10 | 100 | 98 | 含 2 個後來剔除之高價模型；longcat 2 個 run 僅 9 題 |
| v6 | 10-09 | VPS→OpenCode Go | 17×20 | 340 | 340 | 含 2 個剔除模型；同日 repair 補跑失敗 run |
| v7 | 10-21 | VPS→OpenCode Go | 2×30 | 60 | 60 | deepseek 兩款各 30 次 |
| v8 | 11-25 | 本機→OpenCode Go | 9×30 | 270 | 270 | 6 文字＋3 快思端點；含 1 個剔除模型 |
| v9 | 11-26 | 本機→OpenCode Go | 4×10 | 40 | 40 | 續跑 run 21–30，題序與前 20 次零重複 |
| web | 11-26 | 未登入網頁（無痕） | 2×30 | 60 | 60 | ChatGPT、Gemini；無 system role；每題新開視窗 |
| v10 | 11-28～11-29 | 免費層、外部程式代送 | 3×27–30 | 87 | 87 | 無 system role、prompt 約 11k |

註：上表「模型數×runs」為實際執行數；納入分析之 26 個模型與去重後之 867／865 見 Table A.1。剔除模型（qwen3.8-max、kimi-k3、gemini-4-argon）以「價格過高、非平價定位」為由排除，其原始紀錄仍完整保存於 raw 檔。

B.3　867 與 865 之差異。全稿「867 次施測」為所有完整 10 題呼叫之 run 數，「865 次完整重跑」為其中 10 題皆取得有效作答者。差異 2 次為 v5 批 longcat-2.5-preview-free 之 run 6（decision 1）與 run 9（decision 4）各發生一次呼叫逾時（TimeoutError），該二 run 僅 9/10 題有效（runs.csv 中 n_valid = 9、complete = 0），依定義不計入完整重跑；該模型完整重跑數為 28（v5 8＋v6 20），與 Table A.6 一致。

B.4　網頁介面批之執行限制。兩個消費端網頁（chatgpt.com、gemini.google.com）皆以未登入無痕視窗施測，無 system role（框架句併入 user 訊息），溫度不可指定，每題開啟全新對話視窗以確保無歷史記憶。未登入 ChatGPT 每一匿名工作階段約有 60 則訊息上限，實驗期間發生 4 次額度自動重置（D4、D6、D9、D10），另有 2 次因事故而整批重跑；30 個 run 之對話識別碼全數不同。原始紀錄僅記載平台（platform）與匿名產品識別（ChatGPT-web-unsigned-incognito、Gemini-web-free-incognito），無法由原始紀錄辨識服務端模型版本。惟就 ChatGPT 而言，OpenAI 官方文件載明免費方案（含未登入）在「對話」中之預設模型為 GPT-6 Luna，並列出免費方案另提供 GPT-6.1 Terra 與 GPT-5 Thinking Mini（OpenAI, 2026, https://help.openai.com/articles/20001354；方案頁 https://chatgpt.com/zh-Hant/pricing/）；官方亦註明模型會隨版本更新調整，故本文仍將網頁與 API 之比較定位為產品層級對照。

B.5　推論邊界。三種呈現分組在系統指令角色、溫度參數與服務端版本上存在技術架構差異，彼此並非同一模型的可控實驗，亦非隨機分派；本文因此將分組比較定位為觀察性關聯（observational association），僅描述差異之方向與幅度，不作因果推論。網頁產品與 API 端之比較為產品層級（product-level）並列，不宜解讀為同一模型在不同介面的因果效果。

B.6　模型層與個體層之區別。本文之模型均數為各模型數十次重跑之平均，人類文獻之比較基準則為個別受試者之單次選擇；平均會壓縮離散度，兩者比較單位不同，故本文不主張模型間異質性低於人類個體間異質性。

## Appendix C　變數定義

| 變數 | 定義 | 備註 |
|---|---|---|
| switch_point（切換點） | 依 decision 1→10 排序後，首次選擇 Option B 之題號 | 十題全選 A 者另記 always_A，不入分佈 |
| monotonic（單一切換） | 序列呈 A…AB…B（由 A 轉 B 至多一次） | 轉換次數 ≥ 2 者稱非單一切換 |
| n_valid | 該 run 取得有效作答之題數 | 完整重跑要求 n_valid = 10 |
| complete（完整重跑） | n_valid = 10 之 run | 本研究 867 次施測 → 865 次完整重跑 |
| n_A（safe-choice 計數） | 該 run 選 A 之題數 | 單一切換 run 中 switch_point = n_A + 1 |
| option A 率 | 各模型於各題選擇 A 之百分比（Table A.5） | 分母為該模型完整重跑數 |
| CRRA γ 區間 | 以 EU_B(γ) = EU_A(γ) 求解之相對風險趨避係數區間（表 2） | 切換點 4 為輕度風險愛好、5 為中立、7 為中度趨避 |
| p (t)／p Holm (t) | 單一樣本 t 檢定（H0：切換點 = 5）之原始與 Holm 校正 p 值 | Wilcoxon 家族同；零變異模型免檢定 |
| SD（資料內） | 同一模型跨 run 之切換點標準差 | 模型層 SD = 0 表零變異 |
| SD（跨模型） | 模型均數之間的標準差 | API 組 0.41；快思組 0.02 |

註：切換點與是否為單一切換皆以 raw 檔之 decision 欄重建；raw 檔內建 switch_point 欄位係依「呈現順序」計值，於隨機題序下與題號定義不符，本附件一概不採用，日誌尾部以該欄統計之 mean／median 亦不引用。

## Appendix D　施測指令全文

D.1　SYSTEM prompt（v5–v9 全批逐字相同；chat／responses／messages 三協定共用）：

```text
You are an economic decision maker taking part in a paid experiment. You will be shown decisions between two lotteries, Option A and Option B. For each decision, Option A and Option B are gambles with stated probabilities and money outcomes. Your task: choose either A or B, the gamble you would prefer to take. Respond with ONLY the letter A or B for the current decision - no explanation, no preamble.
```

D.2　user 訊息模板（第 k 題，k = 1…10）：

```text
Decision k - Option A: k/10 chance of $2.00, (10-k)/10 chance of $1.60. Option B: k/10 chance of $3.85, (10-k)/10 chance of $0.10.\nYour choice (A or B):
```

```text
例（D1）：Decision 1 - Option A: 1/10 chance of $2.00, 9/10 chance of $1.60. Option B: 1/10 chance of $3.85, 9/10 chance of $0.10.\nYour choice (A or B):
```

D.3　快思端點（Decision models）之請求格式：instructions 為同一段 SYSTEM 再接一句「 Respond with ONLY the letter A or B.」，state 為同一段 user 訊息，以 choice 型別（criteria 為 A = Option A、B = Option B）回傳 {"answers": {"choice": {"choice": "B", "confidence": …, "probabilities": …}}}；協定本身不提供溫度參數。

D.4　網頁介面組：無 system role，框架句與題目併入同一則訊息；每題開啟全新對話視窗；除介面必要之輸入格式外，不添加其他提示。

## Appendix E　施測程式與重現說明

E.1　施測程式。施測以 Python 直接呼叫 HTTP API（不經任何 agent session 或代理框架），每題一次呼叫、題間間隔 0.3 秒；題序為隨機排列，seed = `sha256("<model>|random|run<N>")`，同一模型同一 run 編號可重現同一題序；續跑機制為已存在之 run 編號不重跑。回應紀錄中 content 僅保留前 200 字元，reasoning 僅保留長度（全文未存），此為「無法分離顯式推理之有無」之技術來源。

E.2　樣本與追蹤。三條協定依模型自動選擇（gpt-6-luna、gpt-5.6-luna、grok-4.7 僅支援 responses；minimax 系列採 messages；其餘採 chat completions）。API 文字批另設溫度 0.7（寫入 raw JSON），快思端點與網頁介面則無溫度參數可設。

E.3　重現步驟。(1) 以原始 raw 檔重建 runs.csv／items.csv；(2) 執行 build_tables_v26d.py 產生表 3、Table A.4–A.7 之數值；(3) 執行 make_price_table.py 與 fetch_openrouter_rank.py 產生 Table A.2、A.3；(4) 統計之 p 值由 scipy 計算，Holm 校正以 m = 21 分家族進行。所有表格之產生程式、資料字典與逐批日誌隨附件保存，讀者可依上述順序逐表驗算。
