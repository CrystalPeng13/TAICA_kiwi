---
title: 使用條件式對抗網路進行影像到影像轉換
original_title: Image-to-Image Translation with Conditional Adversarial Networks
type: paper
authors: [Phillip Isola, Jun-Yan Zhu, Tinghui Zhou, Alexei A. Efros]
year: 2017
venue: CVPR 2017
arxiv: 1611.07004
arxiv_version: v3
raw: raw/papers/1611.07004.pdf
tags: [image-to-image translation, conditional GAN, paired data]
status: summarized
created: 2026-11-24
updated: 2026-11-24
---

# 使用條件式對抗網路進行影像到影像轉換

> 原標題：Image-to-Image Translation with Conditional Adversarial Networks

## 一句話摘要

pix2pix 將條件式生成對抗網路（cGAN）用於成對影像轉換，搭配 L1 損失保留輸入與目標的對應，並以 U-Net 與 PatchGAN 產生清晰、符合條件的影像（§3–4, p.3–6）。

## 研究問題與動機

語義標籤圖轉照片、邊緣圖轉物件照片、黑白影像上色等任務，都可視為將一種影像表示轉成另一種表示。過去通常為各任務分別設計模型與損失函數；作者探討能否用同一套條件式對抗架構處理多種任務（§1, p.1–2）。

逐像素距離（例如 L1）能保留整體對應，但在多個輸出都合理時容易產生模糊結果。對抗損失鼓勵輸出像真實影像，但單獨使用可能產生視覺瑕疵，因此作者結合兩種損失（§1、§3.1, p.2–3；§4.2, p.6）。

## 核心方法

模型將輸入影像 (x) 提供給生成器 (G)，產生輸出 (G(x))；判別器同時查看輸入與輸出，判斷影像配對是否真實。總目標由條件式對抗損失與加權 L1 損失組成，讓結果兼顧影像真實感與輸入對應（Eq. 1–4, §3.1, p.3）。

- **U-Net 生成器**：編碼器與解碼器的對稱層透過 skip connections 傳遞低階空間資訊，適合輸入與輸出結構大致對齊的轉換（§3.2.1, p.3）。
- **PatchGAN 判別器**：逐一判斷局部影像區塊是否真實，並將區塊判斷彙總；L1 損失補足低頻的整體對應（§3.2.2, p.4）。
- **L1 + cGAN**：消融結果顯示，L1 單獨使用偏模糊，cGAN 單獨使用較清晰但可能有瑕疵；合併後能兼顧兩者（§4.2, p.6）。

## 實驗與結果

作者測試語義標籤↔照片、建築立面標籤→照片、地圖↔航拍照、黑白→彩色、邊緣→照片、日景→夜景與修補缺損照片等任務（§4, p.4–5）。在 Cityscapes 標籤→照片的 FCN 評估中，L1+cGAN 的 pixel accuracy、per-class accuracy、class IOU 分別為 0.66、0.23、0.17；真實照片參考值為 0.80、0.26、0.21（Table 1, p.6）。

作者指出，即使資料集不大也能取得不錯結果：立面資料集有 400 張影像，日夜轉換資料集有 91 個不同 webcam；在 Titan X GPU 上，立面任務訓練少於兩小時，測試時每張圖遠低於一秒（§4, p.5）。

## 貢獻與限制

### 貢獻

- 展示一套通用條件式 GAN 架構能處理多種像素到像素的任務（§1、§4, p.1–2、4–5）。
- 將 cGAN 與 L1、U-Net、PatchGAN 結合，分別處理輸出逼真度、空間對應與局部影像細節（§3, p.3–4）。

### 限制

- 方法需要成對輸入與目標影像，取得配對資料可能昂貴或困難；這也是後續 CycleGAN 探索非配對轉換的動機（CycleGAN §1, p.1–2）。
- 作者指出模型輸出的隨機性有限，尚未充分捕捉給定輸入下的多種合理輸出（§3.1, p.3）。
- PatchGAN 著重局部區塊；論文指出局部判別器可能造成超出觀察範圍的拼接感瑕疵（§4.4, p.7）。

## 與其他論文／概念的關係

- [[image-to-image-translation|影像到影像轉換]]：本文是以成對監督為主的代表方法。
- [[cyclegan-2017|CycleGAN]]：沿用影像到影像轉換框架，但改用非配對資料與循環一致性損失（CycleGAN §3, p.4–5）。
- [[palette|Palette]]：將相同任務領域拓展至條件式 diffusion（Palette §3、§5, p.3–8）。

## 待查與不確定處

- 本頁的 FCN 指標反映語義可辨識度，不等同於所有影像品質面向；不同任務需搭配適合的評估方法（§4.1, p.5–6）。
