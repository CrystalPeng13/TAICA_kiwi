---
title: Palette：影像到影像擴散模型
original_title: Palette: Image-to-Image Diffusion Models
type: paper
authors: [Chitwan Saharia, William Chan, Huiwen Chang, Chris A. Lee, Jonathan Ho, Tim Salimans, David J. Fleet, Mohammad Norouzi]
year: 2022
venue: ACM SIGGRAPH 2022
arxiv: 2111.05826
arxiv_version: v2
raw: raw/papers/2111.05826.pdf
tags: [diffusion model, image-to-image translation, image restoration]
status: summarized
created: 2026-11-24
updated: 2026-11-24
---

# Palette：影像到影像擴散模型

> 原標題：Palette: Image-to-Image Diffusion Models

## 一句話摘要

Palette 將 diffusion 的去噪過程條件化於輸入影像，使用同一套框架處理上色、修補、擴圖與 JPEG 修復等影像到影像任務（§3、§5, p.3–8）。

## 研究問題與動機

影像轉換常是多解問題，例如同一張灰階圖可能有多種合理配色。作者研究 diffusion 是否能作為通用影像轉換框架，並以一致資料與評估方式比較不同任務（§1、§4, p.1、3–4）。

## 核心方法

Palette 建模條件分布 (p(y|x))，其中 (x) 是輸入影像、(y) 是輸出影像。訓練時先對目標影像 (y) 加雜訊，再讓 U-Net 依輸入影像 (x) 與雜訊程度預測並移除雜訊；推論時由雜訊開始逐步生成符合條件的輸出（§3, p.3）。

主要架構沿用 diffusion U-Net，並將來源影像與目前去噪狀態串接作為條件。作者以 L2 去噪目標為主，消融實驗顯示 L2 比 L1 產生較多樣的輸出（§3、§5.6, p.3、7–8）。

## 實驗與結果

Palette 在 ImageNet 等資料上測試四項任務：灰階上色、遮罩區域修補、向外擴圖與 JPEG 壓縮瑕疵修復；論文報告在這些任務上優於所比較的 GAN 與回歸基準（§5, p.4–8）。

- 上色任務的 ImageNet 表格中，Palette FID 為 15.78，Regression 為 17.89；人工評估 fool rate 分別為 47.80% 與 39.45%（Table 1, p.5）。
- 修補任務中，Palette 在 ImageNet 自由形狀遮罩設定的 FID 為 5.2，DeepFillv2 為 9.4（Table 2, p.5）。
- 多任務訓練的 Palette 在 JPEG QF=5 修復上優於任務專用版本，但在上色與修補上略低於任務專用模型（Table 7, p.8）。

## 貢獻與限制

### 貢獻

- 證明條件式 diffusion 可用單一設計處理多種影像轉換任務，不必為每個任務更換架構或額外損失函數（摘要、§5, p.1、4–8）。
- 提出較統一的影像轉換評估方案，結合影像品質指標、樣本多樣性與人類評估（§4, p.3–4）。

### 限制

- 論文指出 Palette 的取樣速度比 GAN 慢；在 TPUv4 上，1000 張測試影像平均每張需 0.8 秒（§5.5, p.6–7）。
- 通用多任務模型不會在所有任務都勝過專用模型；上色與修補的多任務結果略低於各自專用版本（§5.7, p.8）。
- 本文比較範圍受限於可取得的基準與任務設定，作者並未比較所有相關修補與擴圖方法（§5.2–5.3, p.5）。

## 與其他論文／概念的關係

- [[diffusion-models|Diffusion 模型]]：將 DDPM 的反向去噪程序條件化於來源影像（[[ddpm-2020]] §2–3, p.2–4）。
- [[image-to-image-translation|影像到影像轉換]]：Palette 以條件式生成分布處理多解任務。
- [[pix2pix|pix2pix]]：Palette 在上色任務中直接比較 pix2pix 基準（§5.1, p.4–5）。
- [[cyclegan-2017|CycleGAN]]：兩者皆做影像領域轉換，但 CycleGAN 依賴雙向生成器與循環損失，Palette 使用逐步條件去噪。

## 待查與不確定處

- L2 比 L1 產生更多樣本，是本文特定架構與任務中的消融結果，不應直接推廣為所有 diffusion 任務的普遍規則（§5.6, p.7–8）。
