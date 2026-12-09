# Hybrid TPA-Agent — AI 成功路徑分析、文獻總結與論文架構交付庫

> 本專案整理自團隊期末專題 **Hybrid Technical & Price Action Agent (Hybrid TPA-Agent)**（原團隊程式碼庫：[bob0127/AIoT_LLM_Trader](https://github.com/bob0127/AIoT_LLM_Trader)），包含課堂 **Deep Learning Success Paths (1986–2027)** 技術路徑辨識、潛在強化方案分析、17 篇實證查核文獻總結表、完整可編譯 Overleaf LaTeX 論文包、互動式 HTML+SVG 資訊圖表及可直接繳交之 PDF 檔案。

---

## 📁 檔案導覽

| 類別 | 檔案 | 用途說明 |
| :--- | :--- | :--- |
| **線上互動圖表** | [`index.html`](index.html) / [`docs/04_Hybrid_TPA_Infographic.html`](docs/04_Hybrid_TPA_Infographic.html) | **互動式架構與技術路徑資訊圖表**（含四層八模組架構、Success Paths 對應矩陣、期望值 $E = W \times \text{RR} - (1 - W)$ 模擬器） |
| **向量／高解析圖檔** | [`assets/Hybrid_TPA_Agent_Infographic.svg`](assets/Hybrid_TPA_Agent_Infographic.svg) · [`.png`](assets/Hybrid_TPA_Agent_Infographic.png) · [`.pdf`](assets/Hybrid_TPA_Agent_Infographic.pdf) | **獨立匯出之資訊圖表**（SVG 向量檔、2x 高解析 PNG、向量 PDF，可直接貼入簡報、Word 或 Overleaf） |
| **繳交 1（PDF / MD）** | [`docs/繳交1_對話紀錄整理_Hybrid_TPA_Agent.pdf`](docs/繳交1_對話紀錄整理_Hybrid_TPA_Agent.pdf) · [`docs/01_對話紀錄整理_繳交1.md`](docs/01_對話紀錄整理_繳交1.md) | **【繳交 1：對話紀錄／問答整理】**（核心痛點、DL Success Paths 辨識、4 項可外掛強化技術與架構權衡） |
| **繳交 2（PDF / MD）** | [`docs/繳交2_專題報告與文獻總結表_Hybrid_TPA_Agent.pdf`](docs/繳交2_專題報告與文獻總結表_Hybrid_TPA_Agent.pdf) · [`docs/02_專題報告與文獻總結表_繳交2.md`](docs/02_專題報告與文獻總結表_繳交2.md) | **【繳交 2：專題報告初稿與文獻總結表】**（Introduction、Related Work、17 篇 Article Summary Table、Proposed Scheme 與嵌入資訊圖表） |
| **Overleaf 完整包** | [`overleaf/main.tex`](overleaf/main.tex) + [`overleaf/Hybrid_TPA_Agent_Infographic.pdf`](overleaf/Hybrid_TPA_Agent_Infographic.pdf) | **IEEE Conference (`IEEEtran`) 完整可編譯 LaTeX 專案**（含雙欄摘要、跨頁 `table*` 文獻表、`Algorithm 1`、`Fig. 1` 與 17 筆書目） |

---

## 🧠 核心架構與 Deep Learning Success Paths 對應

1. **Model / Hybrid Architecture**：嚴格解耦「確定性 S&D 空間演算法（Python）」＋「XGBoost 勝率分類器」＋「CoT LLM 情境推理」，未來可延伸 **Regime-Aware MoE**。
2. **Sequential Modeling**：針對高頻 OHLCV 時序特徵，提出融合 **Mamba-2 / S-Mamba ($\mathcal{O}(N)$)** 時序編碼器補足純表格分類器之長程脈絡。
3. **Data Engineering**：結合 Volume Profile（HVN）、ATR 與 **Active Data Selection** 過濾低流動性掃盤假突破雜訊。
4. **Agentic RAG & Uncertainty Quantification**：導入 **Corrective / Adaptive RAG** 感知突發黑天鵝新聞，並以 **Adaptive Conformal Inference (ACI)** 線上校準非平穩市場下的勝率下界。

---

## 🌐 開啟 GitHub Pages 線上展示圖表

在 GitHub Repo 的 **Settings → Pages** 中，將 **Branch** 設為 `main` / `/ (root)` 並儲存，即可透過 GitHub Pages 直接在瀏覽器互動操作 `index.html` 資訊圖表。
