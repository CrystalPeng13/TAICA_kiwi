---
title: 使用循環一致對抗網路的非配對影像到影像轉換
original_title: Unpaired Image-to-Image Translation using Cycle-Consistent Adversarial Networks
type: paper
authors: [Jun-Yan Zhu, Taesung Park, Phillip Isola, Alexei A. Efros]
year: 2017
venue: CVPR 2017
arxiv: 1703.10593
arxiv_version: v7
raw: raw/papers/1703.10593.pdf
tags: [image-to-image translation, GAN, unpaired data, CycleGAN]
status: summarized
created: 2026-11-24
updated: 2026-11-24
---

# 使用循環一致對抗網路的非配對影像到影像轉換

> 原標題：Unpaired Image-to-Image Translation using Cycle-Consistent Adversarial Networks

## 一句話摘要

CycleGAN 以兩個方向相反的生成器、兩個判別器與雙向循環一致性損失，學習不需要成對影像的跨領域轉換（§3, p.4–5）。

## 研究問題與動機

不少影像轉換任務難以取得成對的輸入與目標影像，例如畫作風格轉換、斑馬↔馬與夏季↔冬季。作者改用兩個影像集合 (X) 與 (Y)，讓模型直接學習兩個領域之間的映射（§1, p.1–2）。

只有對抗損失時，輸出雖可能符合目標領域分布，卻不保證保留輸入內容；多種任意映射都能符合目標分布，訓練也可能發生 mode collapse。作者用循環一致性限制轉換後再轉回時應接近原圖（§1、§3.2, p.2、4）。

## 核心方法

模型使用生成器 (G:X\to Y)、(F:Y\to X)，以及分別對應兩個領域的判別器 (D_Y)、(D_X)。對抗損失讓轉換結果看起來屬於目標領域；循環損失則要求 (F(G(x))\approx x)、(G(F(y))\approx y)，兩方向的 L1 誤差相加後加入完整目標（Eq. 1–4, §3, p.4–5）。

作者使用 least-squares GAN 損失穩定訓練，生成器採用 residual blocks 與 Instance Normalization，判別器為 70×70 PatchGAN。主要設定包含 λ=10、batch size=1、Adam 與 0.0002 初始學習率；判別器另使用保存 50 張歷史生成影像的 buffer（§4, p.5）。

## 實驗與結果

論文測試 Cityscapes 標籤↔照片與 Google Maps 地圖↔航拍照片等任務，另展示畫作風格、馬↔斑馬、蘋果↔橘子、季節轉換與照片景深增強（§5, p.5–9）。

- 地圖↔航拍照片 256×256 AMT 評估中，受試者將 CycleGAN 輸出判為真實的比例，地圖→照片為 26.8%±2.8%，照片→地圖為 23.2%±3.4%（Table 1, p.7）。作者提醒該測試數字只適合與同一實驗條件下的基準比較，不能直接與 pix2pix 原論文數字對照（§5.1.1, p.5–6）。
- Cityscapes 標籤→照片的 FCN 指標中，CycleGAN 的 pixel accuracy、per-class accuracy、class IOU 為 0.52、0.17、0.11；成對訓練的 pix2pix 為 0.71、0.25、0.18（Table 2, p.7）。
- 消融實驗顯示，對抗損失和循環損失都不可少；只用單方向循環也容易不穩定或 mode collapse（§5.1.4、Tables 4–5, p.7）。

## 貢獻與限制

### 貢獻

- 以循環一致性將對抗學習延伸到非配對影像轉換，不依賴任務特定的輸入輸出相似度函數（§2–3, p.3–5）。
- 在畫作、物件外觀、季節與影像品質等任務展示同一架構的適用性（§5.2, p.8–9）。

### 限制

- 對顏色與紋理變化較有效，對幾何變形較弱；dog→cat 例子中模型常只做很小的改變（§6, p.9）。
- 非配對資料無法唯一決定語義對應。照片→標籤任務中，模型有時交換 tree 與 building 標籤（§6, p.9）。
- 訓練資料分布會限制結果；horse↔zebra 訓練資料不含騎乘情境，模型在此類影像會失敗（§6, p.9）。

## 與其他論文／概念的關係

- [[image-to-image-translation|影像到影像轉換]]：CycleGAN 將成對監督改成未配對領域集合與循環約束。
- [[pix2pix|pix2pix]]：成對影像提供直接監督；CycleGAN 以循環一致性補足缺少配對的問題。
- [[diffusion-models|Diffusion 模型]]：後續工作將影像轉換改寫成條件式逐步去噪（[[palette]]）。

## 待查與不確定處

- 循環損失能減少映射自由度，但不能保證語義正確或轉換符合人的期望（§6, p.9）。
