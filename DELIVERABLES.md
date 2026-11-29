# 影像生成與轉換：LLM Wiki 作業成果

## 1. Wiki 主題

本 Wiki 以「影像生成與影像轉換」為主題，整理從成對監督的 pix2pix、非配對轉換 CycleGAN，到 DDPM 的逐步去噪基礎，以及 Palette、SDEdit 等條件式影像生成與編輯方法。目標是讓讀者理解不同方法如何取得監督訊號、如何保留輸入內容，以及它們各自的限制。

## 2. 知識庫與簡報

- [Wiki 索引](wiki/index.md)
- [五篇論文頁與概念頁](wiki/)
- [任務整理：配對、非配對與引導](wiki/tasks/paired-unpaired-guided.md)
- [跨論文綜整：從 GAN 到 Diffusion](wiki/syntheses/image-generation-methods-synthesis.md)
- [可瀏覽的教學 HTML 簡報](deliverables/image-generation-and-translation.html)（11 張，可用方向鍵、按鈕、Home／End 操作）

資料夾沿用參考架構：`raw/papers/` 保存原始 PDF、`raw/figures/` 保存從原文擷取並標記來源的圖、`wiki/` 保存論文／任務／綜整頁、`assets/figures/` 保存簡報圖表。

納入的五篇論文：

1. [pix2pix — Image-to-Image Translation with Conditional Adversarial Networks](https://arxiv.org/abs/1611.07004)
2. [CycleGAN — Unpaired Image-to-Image Translation using Cycle-Consistent Adversarial Networks](https://arxiv.org/abs/1703.10593)
3. [DDPM — Denoising Diffusion Probabilistic Models](https://arxiv.org/abs/2006.11239)
4. [Palette — Image-to-Image Diffusion Models](https://arxiv.org/abs/2111.05826)
5. [SDEdit — Guided Image Synthesis and Editing with Stochastic Differential Equations](https://arxiv.org/abs/2108.01073)

## 3. Loop／Graph 設計

```mermaid
flowchart TD
    A[選定五篇論文與主題] --> B[取得 PDF／保留原始來源]
    B --> C{PDF 是否有效、文字與表格是否可讀？}
    C -- 否 --> C1[重新抽取或查看原 PDF 頁面；標記無法確認處]
    C1 --> C
    C -- 是 --> D[逐篇整理研究問題、方法、結果、限制與頁碼]
    D --> E{主張、數字、公式是否能回到原文核對？}
    E -- 否 --> D
    E -- 是 --> F[寫入論文頁、概念頁與術語表]
    F --> G[更新索引與 ingest log]
    G --> H[依 Wiki 整理教學順序與投影片大綱]
    H --> I[加入原論文圖與量化圖表，產生 HTML 投影片]
    I --> J{圖表、引用、數字、導航和版面檢查通過？}
    J -- 否：主張或引用錯 --> D
    J -- 否：投影片結構或操作錯 --> H
    J -- 是 --> K[交付 Wiki、HTML 與執行紀錄]
```

**會重複的步驟：** PDF 抽取不完整時回到原頁確認；主張或數字缺乏可追溯來源時回到論文整理；簡報檢查發現敘述錯誤時回修論文主張，若是教學順序或導覽問題則回修投影片大綱／HTML。

**檢查點與理由：** 先檢查來源可讀性，再整理主張，避免抽取錯誤傳到 Wiki 和投影片；每個重要結果保留章節、頁碼或表格編號，避免將不同資料集與評估條件的數字混在一起；最後檢查簡報導覽和來源連結，確保內容可學習、可追溯、可瀏覽。

## 4. 一次執行與檢查紀錄

- 完成五篇來源 PDF，並建立五篇論文頁、兩篇跨論文概念頁、一篇任務頁與一篇跨論文綜整頁，以及索引、術語表與 ingest log。
- 核對 pix2pix 的 Cityscapes FCN 指標為 0.66／0.23／0.17（Table 1, p.6）；CycleGAN 的地圖→照片與照片→地圖真實判斷比例為 26.8% 與 23.2%（Table 1, p.7）。
- 核對 DDPM 的 CIFAR-10 FID 3.17、Inception Score 9.46，以及實驗取樣步數 T=1000（摘要、§4, p.1、5）。
- 回看 Palette 原 PDF Table 1（p.5）：上色 FID 15.78、Regression 17.89；簡報保留任務與比較條件，沒有把該數字寫成所有任務的總排名。
- 回看 SDEdit 原 PDF Table 1（p.7）：98.09% 是受試者偏好 SDEdit 的比較比例，不是準確率或提升幅度；Table 3（p.9）則記錄與 Laplacian blending 的整體滿意度偏好比例 83.73%。
- 從五篇 PDF 擷取並檢視 pix2pix U-Net、CycleGAN 轉換結果、DDPM 樣本、Palette 上色表與 SDEdit 草圖生成圖；簡報嵌入四張原文圖，並把 Palette Table 1 的同任務 FID 數字重繪成長條圖。
- 檢視簡報 11 張投影片的來源註記、四張原文圖與一張量化圖表；Wiki 中 DDPM 公式的 PDF 文字擷取不完整，因此改用文字解釋並保留原文公式編號，沒有猜補符號。

## 5. 反思與流程調整

最常出錯的節點是 **PDF 抽取與主張整理之間**：雙欄排版、表格和數學公式容易在純文字擷取時失去欄位或符號，若直接摘要，數字可能配錯欄、公式也可能被誤讀。

因此把「抽取品質／版面檢查」提前到逐篇主張整理之前：遇到表格或數字就回看 PDF 頁面，確認欄名、比較基準與單位；遇到公式抽取不完整則只寫可確認的概念和公式編號。完成 Wiki 後，再在簡報生成之前做一次主張與來源核對，產生 HTML 後再逐頁檢查引用與導覽。這次新增了來源品質閘門和簡報前的引用檢查，因為越早發現來源解析問題，越不會讓錯誤傳到多個下游頁面。
