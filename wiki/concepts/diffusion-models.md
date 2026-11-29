---
title: Diffusion 模型
original_name: Diffusion models
type: concept
aliases: [擴散模型, diffusion model]
tags: [image generation, denoising, generative model]
created: 2026-11-24
updated: 2026-11-24
---

# Diffusion 模型

## 定義

Diffusion 模型透過兩個相反方向的過程生成資料：前向過程逐步加入雜訊，反向過程由神經網路學習逐步去除雜訊，將隨機狀態還原成影像（[[ddpm-2020]] §2, p.2）。

## 運作方式／內容

1. **加噪**：從訓練影像出發，依雜訊排程逐步降低影像訊號，使狀態逐漸接近高斯雜訊（[[ddpm-2020]] Eq. 2, §2, p.2）。
2. **學習去噪**：訓練網路預測前向過程加入的雜訊或反向轉移分布（[[ddpm-2020]] §3, p.3–4）。
3. **生成或轉換**：從雜訊狀態開始，反覆執行反向去噪；若加入條件影像或使用者 guide，可控制生成內容（[[palette]] §3, p.3；[[sdedit]] §3, p.4–6）。

DDPM 的實驗使用 1000 次反向模型評估，說明逐步生成會帶來推論成本（[[ddpm-2020]] §4, p.5）。Palette 也指出取樣比 GAN 慢，但同一條件式 diffusion 設計可支援多種修復與轉換任務（[[palette]] §5.5, p.6–7）。

## 出現在哪些論文

- [[ddpm-2020|去噪擴散機率模型]] — 無條件影像生成的擴散基礎（§2–4, p.2–6）。
- [[palette|Palette：影像到影像擴散模型]] — 條件式影像轉換（§3、§5, p.3–8）。
- [[sdedit|SDEdit：使用隨機微分方程引導影像生成與編輯]] — 從已加噪的使用者輸入啟動反向 SDE（§2–3, p.2–5）。

## 不同論文說法的差異

- DDPM 聚焦從隨機雜訊生成影像；Palette 把輸入影像納入條件，學習輸出影像的條件分布。
- SDEdit 以使用者像素 guide 作為中途初始化，並以加噪程度調整輸出對 guide 的保留程度（[[ddpm-2020]] §2–3, p.2–4；[[palette]] §3, p.3；[[sdedit]] §3, p.4–5）。

## 待查與不確定處

- DDPM 與 SDEdit 在數學描述中使用的離散 diffusion 與連續時間 SDE 設定不完全相同；此頁只整理其共同的逐步加噪／去噪直覺，不把兩者的公式視為相同。
