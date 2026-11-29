---
title: SDEdit：使用隨機微分方程引導影像生成與編輯
original_title: SDEdit: Guided Image Synthesis and Editing with Stochastic Differential Equations
type: paper
authors: [Chenlin Meng, Yutong He, Yang Song, Jiaming Song, Jiajun Wu, Jun-Yan Zhu, Stefano Ermon]
year: 2021
venue: arXiv preprint
arxiv: 2108.01073
arxiv_version: v2
raw: raw/papers/2108.01073.pdf
tags: [diffusion model, image editing, image synthesis, SDE]
status: summarized
created: 2026-11-24
updated: 2026-11-24
---

# SDEdit：使用隨機微分方程引導影像生成與編輯

> 原標題：SDEdit: Guided Image Synthesis and Editing with Stochastic Differential Equations

## 一句話摘要

SDEdit 對使用者提供的草圖、筆畫或影像合成指引加入可調程度的高斯雜訊，再執行預訓練 SDE 模型的反向去噪，以取得兼顧真實感與指引保真度的結果（§3, p.4–6）。

## 研究問題與動機

引導式影像生成要同時滿足兩件事：輸出看起來真實，又要符合使用者給的筆畫、草圖或局部編輯。條件式 GAN 通常需要成對的編輯資料與重新訓練；GAN inversion 則需針對任務設計反演與損失流程（§1–2, p.1–2）。

## 核心方法

使用者輸入 guide (x^{(g)})，SDEdit 先從指定時間 (t_0) 的加噪分布取樣，對 guide 加入高斯雜訊，再從該狀態解反向 SDE，逐步去噪成輸出影像（§3, p.4–6）。

關鍵參數 (t_0) 控制真實感與保真度的取捨：較大的 (t_0) 加入更多雜訊，反向生成更有機會產生真實影像，但輸出也可能偏離原始 guide；若 (t_0) 太小，輸出會更接近 guide，但保留其不自然的瑕疵。作者對合理 guide 的實驗常使用 (t_0\in[0.3,0.6])（§3, p.4–5）。

## 實驗與結果

作者在筆畫影像生成、筆畫編輯與影像合成上評估 SDEdit，使用 LSUN 與 CelebA-HQ 等資料集，並與 GAN 反演和傳統混合方法比較（§5, p.7–9）。

- LSUN bedroom 的使用者筆畫生成中，受試者在真實感比較上偏好 SDEdit 勝過 StyleGAN2-ADA 的比例為 98.09%，整體滿意度比較為 91.72%（Table 1, p.7）。
- CelebA-HQ 影像合成中，SDEdit 的整體滿意度勝過 Laplacian blending 的比例為 83.73%（Table 3, p.9）。
- 實驗也顯示調高 (t_0) 會增加輸出真實感、降低與輸入 guide 的接近程度（Fig. 3, p.4）。

## 貢獻與限制

### 貢獻

- 使用單一預訓練 SDE 生成模型處理多種像素層級的引導式生成與編輯，不需為每種新任務蒐集 guide 配對資料並重訓（§1、§4、§6, p.1–2、6、9–10）。
- 提供一個直觀可調的真實感與輸入保真度控制方式，即加噪起始時間 (t_0)（§3, p.4–5）。

### 限制

- 輸出品質受 guide 品質與 (t_0) 選擇影響；(t_0) 過大時可能生成逼真但不忠於指引的影像（§3, p.4–5）。
- 依賴預訓練生成模型與反向 SDE 多步取樣，需付出迭代推論成本（§3、Algorithm 1, p.4、6）。
- 作者指出 SDE 生成影像難以用當時針對 GAN 設計的偵測器辨識；高真實度影像也可能被用於誤導，因此需要發展相應鑑識方法（Ethics Statement, p.10）。

## 與其他論文／概念的關係

- [[diffusion-models|Diffusion 模型]]：沿用逐步加噪與反向生成的思想，並從中途的加噪 guide 啟動反向過程（§2–3, p.2–5）。
- [[image-to-image-translation|影像到影像轉換]]：處理輸入 guide 到生成影像的條件轉換。
- [[cyclegan-2017|CycleGAN]]、[[pix2pix|pix2pix]]：兩者需要訓練影像轉換映射；SDEdit 使用預訓練生成先驗，以推論時加噪與去噪實現多種編輯。

## 待查與不確定處

- 本頁記錄 arXiv v2 的版本資訊；此份 PDF 標示為 preprint under review，因此 venue 欄保留為 arXiv preprint，不推定正式會議版本。
