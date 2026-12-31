# 市面上開架商品一次性塑膠贈品之材質選擇與分佈研究
**Material Selection and Distribution of Single-Use Plastic Promotional Gifts in Over-the-Counter (OTC) Retail Products**

- **作者 / Author**：陳瑋嫺（0153B016）
- **課程專案**：115-1 Python 資料分析期末專題
- **研究期間**：2024 – 2026 年

---

## 1. 研究動機與問題意識（Research Motivation & Questions）

在台灣的超商、藥妝店與超市等開架通路中，食品飲料、美妝保養與日用清潔品牌常以「滿額贈」、「加價購」或「集點兌換」形式附贈低實用性、純裝飾性的塑膠小物（如公仔、吊飾、微縮模型、積木與絨毛複合玩偶）。這類贈品不僅在行銷上刺激消費，也衍生一次性塑膠與複合材質難以回收的環境議題。

本研究旨在探討以下核心問題：
1. **材質類型分佈**：市面上開架商品所附贈的一次性塑膠贈品，其主要選用的塑膠材質類型（如 PVC、ABS、PMMA 壓克力、PET/PP 複合纖維）分佈為何？
2. **通路與年份差異**：不同開架通路（7-11、全家、屈臣氏、康是美、寶雅、全聯）與不同年份（2024–2026）的贈品材質選擇是否存在顯著差異？
3. **回收分類現況**：若依據台灣環境部「塑膠材質回收辨識碼（1–7 號）」分類，這些贈品主要落入哪些回收類別？

---

## 2. 資料來源與研究方法（Data Sources & Methodology）

### 2.1 資料來源
1. **通路抽樣與活動紀錄（Primary Dataset）**：彙整 2024–2026 年台灣主要開架通路（**7-11、全家、康是美、屈臣氏、寶雅、全聯**）共 **50 筆**附有塑膠類贈品或加價購之開架商品活動紀錄（`data/2024-2026_開架通路塑膠類贈品資料庫_v3_回收分類.csv`；若與專案同目錄存放則為 `data_2024-2026_開架通路塑膠類贈品資料庫_v3_回收分類.csv`）。
2. **官方分類標準（Reference Standards）**：
   - 環境部資源循環署 — 塑膠資源循環平台（塑膠材質回收辨識碼 1–7 號規範）
   - 環境部環境資料開放平臺 — 塑膠包裝與廢棄物統計數據
   - 環境部 — 《零售商品包裝循環永續指引》

### 2.2 分類架構與資料欄位
- **資料完整性**：共 **50 筆**紀錄、**9 個欄位**（`編號`、`塑膠材質分類`、`品牌 / 活動主體`、`贈品 / 加購小物名稱`、`常見通路`、`年份`、`材質特性說明`、`回收標誌分類(1~7號)`、`細部回收編號`），全數無缺漏值。
- **聚合物與形態分類（4 大類）**：
  1. `ABS積木/微縮模型`（14 項，28.0%）
  2. `聚酯纖維娃娃/3D複合類`（13 項，26.0%）
  3. `PVC軟膠公仔/吊飾`（12 項，24.0%）
  4. `壓克力(PMMA)立牌/吊飾`（11 項，22.0%）
- **1–7 號塑膠回收辨識碼對應**：
  - **7 號（OTHER 其他類：ABS / 壓克力）**：ABS 硬質積木/微縮模型與 PMMA 壓克力立牌/吊飾。
  - **7 號（OTHER 複合材質：1 號 PET 纖維 ＋ 5 號 PP 棉）**：外層聚酯纖維絨毛布料搭配內部 PP 填充棉與 ABS 珠鏈之複合娃娃。
  - **3 號（PVC 聚氯乙烯）**：單一材質軟膠公仔與立體吊飾。

---

## 3. 分析結果與視覺化圖表（Results & Visualizations）

### 3.1 塑膠材質與形態總體分佈
在 50 筆開架塑膠贈品中，以**ABS 積木/微縮模型（14 項，28.0%）**居首，其次依序為**聚酯纖維娃娃/3D 複合類（13 項，26.0%）**、**PVC 軟膠公仔/吊飾（12 項，24.0%）**，以及**壓克力（PMMA）立牌/吊飾（11 項，22.0%）**，四大類別整體分佈相當均衡。

![2024–2026 開架通路一次性塑膠贈品材質分佈](./image/fig1_material_distribution.png)

> **圖 1 說明**：呈現 2024–2026 年共 50 項開架通路一次性塑膠贈品於四大材質類別的數量與佔比。長條高度顯示各類數量差異不大（11–14 項，佔比皆落於 22.0%–28.0% 之間），其中 ABS 積木/微縮模型略高於其他類別，反映品牌近年偏好以具組裝與展示性的硬質塑膠小物提升收集誘因。

---

### 3.2 依「年份」與「單一通路」之材質分佈比較
- **年度趨勢**：2024 年共 13 項、2025 年達高峰（21 項，ABS 積木/模型、壓克力與絨毛複合類各佔 6 項）、2026 年共 16 項（PVC 軟膠公仔 6 項與 ABS 積木/模型 5 項合計佔比近七成）。

| 年份 | ABS積木/微縮模型 | 聚酯纖維娃娃/3D複合類 | PVC軟膠公仔/吊飾 | 壓克力(PMMA)立牌/吊飾 | 合計 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **2024** | 3 | 4 | 3 | 3 | **13** |
| **2025** | 6 | 6 | 3 | 6 | **21** |
| **2026** | 5 | 3 | 6 | 2 | **16** |
| **總計** | **14** | **13** | **12** | **11** | **50** |

- **通路差異（含跨通路活動計次，共 66 次）**：
  - **超商（7-11 出現 22 次、全家 8 次）**：高度集中於 **ABS 積木/微縮模型**（7-11 佔 10 項），常搭配飲料零食推出品牌販賣機、攤車與組裝積木。
  - **藥妝通路（屈臣氏 14 次、康是美 11 次、寶雅 8 次）**：完全無 ABS 積木/模型，集中於 **PVC 公仔吊飾**、**壓克力立牌**與**絨毛複合娃娃**（IP 聯名美妝保養滿額贈）。

| 單一通路 | PVC軟膠公仔/吊飾 | ABS積木/微縮模型 | 聚酯纖維娃娃/3D複合類 | 壓克力(PMMA)立牌/吊飾 | 出現總次數 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **7-11** | 4 | 10 | 4 | 4 | **22** |
| **屈臣氏** | 6 | 0 | 4 | 4 | **14** |
| **康是美** | 4 | 0 | 4 | 3 | **11** |
| **全家** | 2 | 3 | 1 | 2 | **8** |
| **寶雅** | 3 | 0 | 3 | 2 | **8** |
| **全聯** | 1 | 1 | 1 | 0 | **3** |
| **總計** | **20** | **14** | **17** | **15** | **66** |

![依年份與單一通路分佈之塑膠材質分類](./image/fig2_year_and_channel.png)

> **圖 2 說明**：採雙欄堆疊長條圖對照「年度變化」與「通路結構」。左圖顯示 50 項樣本的年度分佈（2025 年為高峰 21 項），右圖將跨通路活動拆解為單一通路後合計 66 次出現紀錄，可明顯看出 **7-11 與全家偏好 ABS 積木/微縮模型**，而**屈臣氏、康是美、寶雅等藥妝通路則集中於 PVC 軟膠、壓克力與複合絨毛娃娃**，兩大通路體系的贈品材質策略壁壘分明。

---

### 3.3 依「1–7 號塑膠回收標誌」分類統計
將 50 項贈品對應至台灣 1–7 號塑膠回收辨識碼後，呈現高度集中於 **7 號（OTHER）** 與 **3 號（PVC）** 的現象：
- **7 號（OTHER 其他類：ABS / 壓克力）**：**25 項（50.0%）**（細部拆解為 `7號 OTHER (ABS樹脂)` 14 項、`7號 OTHER (PMMA壓克力)` 11 項）
- **7 號（OTHER 複合材質：1 號 PET 纖維 ＋ 5 號 PP 棉）**：**13 項（26.0%）**
- **3 號（PVC 聚氯乙烯）**：**12 項（24.0%）**

![依1~7號塑膠回收標誌分類統計](./image/fig3_ric_1_to_7.png)

> **圖 3 說明**：左圖依 1–7 號塑膠回收標誌主分類統計，顯示 50 項贈品全數集中於 **7 號 OTHER（含複合材質，合計 38 項 / 76.0%）** 與 **3 號 PVC（12 項 / 24.0%）**，完全無常見單一容器塑料（1 號 PET、2 號 HDPE、5 號 PP）。右圖進一步拆解細部聚合物組成，呈現 ABS 樹脂、PMMA 壓克力、PET/PP 複合絨毛與 PVC 軟膠各自佔比，凸顯後端回收分選與再利用的困難度。

---

### 3.4 各通路之「1–7 號塑膠回收標誌」組成結構（雙聯圖交叉分析）
為進一步探討不同開架通路的贈品在後端回收分類上的結構差異，本節將跨通路活動拆解為單一通路（共 66 次）後，與 1–7 號回收標誌主分類進行交叉分析：
- **超商通路（7-11、全家）**：**7 號 OTHER（ABS / 壓克力）** 佔比超過六成（7-11 達 63.6%、全家達 62.5%），主因來自高比例的硬質微縮模型與組裝積木。
- **藥妝通路（屈臣氏、康是美、寶雅）**：**3 號 PVC**（如屈臣氏達 42.9%）與 **7 號複合材質（PET/PP 絨毛娃娃）** 合計佔比皆超過六成，反映 IP 聯名軟膠與絨毛吊飾帶來的回收與拆解挑戰。

![各通路之1~7號塑膠回收標誌組成結構](./image/fig4_channel_ric_composition.png)

> **圖 4 說明**：採雙聯圖設計對照各通路在回收分類上的絕對數量與相對結構。左圖呈現各通路贈品在不同回收標誌下的**出現次數（共 66 次）**，右圖則以 **100% 堆疊長條圖**標準化呈現各通路內部的回收材質比例。透過雙圖對照，可清楚看出超商通路集中於硬質 7 號 OTHER（ABS/壓克力），而藥妝通路則有顯著更高比例的 3 號 PVC 與 7 號複合材質絨毛小物。

---

## 4. 結論與環境意涵（Conclusions）

1. **高度依賴非主流回收塑料（7 號與 3 號佔 100%）**：50 項開架贈品無一屬於常見單一容器塑料（1 號 PET、2 號 HDPE、5 號 PP），而是全數落入 **7 號 OTHER（含複合材質，共 76.0%）** 或 **3 號 PVC（24.0%）**，後端回收分選與再利用難度極高。
2. **通路行銷策略決定材質選擇**：超商偏好以 ABS 打造高精細度的品牌微縮模型與積木；藥妝通路則以 IP 聯名的 PVC 軟膠、壓克力立牌與複合絨毛娃娃為主。
3. **非容器類塑膠小物之回收盲點**：此類贈品屬一般塑膠製品而非公告應回收「廢塑膠容器」，消費者淘汰後多半直接進入焚化爐，建議品牌端未來優先採用單一可回收材質或減量設計。

---

## 5. 如何執行與重現圖表（How to Run）

在 Google Colab 或本機 Python 環境執行以下程式碼，即可自動下載 `NotoSansTC` 繁體中文字型、讀取 `data/` 內的 CSV 並將四張圖表輸出至 `image/` 資料夾（執行前請確認 `CSV_PATH` 與實際檔案位置一致，若下載字型遇網路逾時建議改用本機快取）：

```python
import os, urllib.request
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib.font_manager as fm

# 1. 下載並載入繁體中文字型（Noto Sans TC）
font_path = 'NotoSansTC-Regular.otf'
if os.path.exists(font_path) and os.path.getsize(font_path) < 100000:
    os.remove(font_path)
if not os.path.exists(font_path):
    url = 'https://github.com/googlefonts/noto-cjk/raw/main/Sans/OTF/TraditionalChinese/NotoSansCJKtc-Regular.otf'
    urllib.request.urlretrieve(url, font_path)

zh_font = fm.FontProperties(fname=font_path)
plt.rcParams['axes.unicode_minus'] = False

# 2. 讀取資料集並建立 image 輸出資料夾
df = pd.read_csv('data/2024-2026_開架通路塑膠類贈品資料庫_v3_回收分類.csv', encoding='utf-8-sig')
total_items = len(df)
os.makedirs('image', exist_ok=True)
colors = ['#4E79A7', '#F28E2B', '#59A14F', '#E15759']
cat_order = ['PVC軟膠公仔/吊飾', 'ABS積木/微縮模型', '聚酯纖維娃娃/3D複合類', '壓克力(PMMA)立牌/吊飾']

# 3. 輸出圖 1：塑膠材質分類總覽 -> image/fig1_material_distribution.png
cat_counts = df['塑膠材質分類'].value_counts()
fig, ax = plt.subplots(figsize=(9, 5.5), dpi=150)
bars = ax.bar(cat_counts.index, cat_counts.values, color=colors, width=0.55, edgecolor='#333333', linewidth=0.8)
for bar in bars:
    h = bar.get_height()
    ax.annotate(f'{h} 項 ({h/total_items*100:.1f}%)', xy=(bar.get_x() + bar.get_width()/2, h),
                xytext=(0, 5), textcoords='offset points', ha='center', va='bottom', fontproperties=zh_font, fontsize=10.5)
ax.set_title(f'2024–2026 台灣開架通路一次性塑膠贈品材質分佈（共 {total_items} 項）', fontproperties=zh_font, fontsize=13, pad=15)
ax.set_xlabel('塑膠材質分類', fontproperties=zh_font, fontsize=11, labelpad=8)
ax.set_ylabel('品項數量（項）', fontproperties=zh_font, fontsize=11, labelpad=8)
for label in ax.get_xticklabels():
    label.set_fontproperties(zh_font)
    label.set_fontsize(10)
ax.set_ylim(0, cat_counts.max() * 1.2)
ax.grid(axis='y', linestyle='--', alpha=0.4)
ax.spines['top'].set_visible(False)
ax.spines['right'].set_visible(False)
plt.tight_layout()
plt.savefig('image/fig1_material_distribution.png', dpi=300, bbox_inches='tight')
plt.close(fig)

# 4. 輸出圖 2：年份與單一通路分佈 -> image/fig2_year_and_channel.png
by_year = pd.crosstab(df['年份'], df['塑膠材質分類'])[cat_order]
df_exp = df.assign(通路單項=df['常見通路'].str.split('、')).explode('通路單項')
df_exp['通路單項'] = df_exp['通路單項'].str.strip()
by_channel = pd.crosstab(df_exp['通路單項'], df_exp['塑膠材質分類'])[cat_order]
by_channel = by_channel.loc[by_channel.sum(axis=1).sort_values(ascending=False).index]
total_channel_hits = int(by_channel.values.sum())

fig, axes = plt.subplots(1, 2, figsize=(15, 6), dpi=150)
by_year.plot(kind='bar', stacked=True, ax=axes[0], color=colors, width=0.5, edgecolor='#333333', linewidth=0.7)
axes[0].set_title(f'依「年份」分佈之塑膠材質分類（共 {total_items} 項）', fontproperties=zh_font, fontsize=12, pad=12)
axes[0].set_xlabel('年份', fontproperties=zh_font, fontsize=11)
axes[0].set_ylabel('品項數量（項）', fontproperties=zh_font, fontsize=11)
axes[0].tick_params(axis='x', rotation=0)
for label in axes[0].get_xticklabels():
    label.set_fontproperties(zh_font)
    label.set_fontsize(10)
axes[0].set_ylim(0, by_year.sum(axis=1).max() * 1.2)
axes[0].grid(axis='y', linestyle='--', alpha=0.4)
axes[0].spines['top'].set_visible(False)
axes[0].spines['right'].set_visible(False)
for idx, total in enumerate(by_year.sum(axis=1)):
    axes[0].annotate(f'{total} 項', xy=(idx, total), xytext=(0, 4), textcoords='offset points', ha='center', va='bottom', fontproperties=zh_font, fontsize=10)

by_channel.plot(kind='bar', stacked=True, ax=axes[1], color=colors, width=0.55, edgecolor='#333333', linewidth=0.7)
axes[1].set_title(f'依「單一通路」分佈之塑膠材質分類（共 {total_channel_hits} 次）', fontproperties=zh_font, fontsize=12, pad=12)
axes[1].set_xlabel('通路（跨通路活動各自計入）', fontproperties=zh_font, fontsize=11)
axes[1].set_ylabel('出現次數（次）', fontproperties=zh_font, fontsize=11)
axes[1].tick_params(axis='x', rotation=0)
for label in axes[1].get_xticklabels():
    label.set_fontproperties(zh_font)
    label.set_fontsize(10)
axes[1].set_ylim(0, by_channel.sum(axis=1).max() * 1.2)
axes[1].grid(axis='y', linestyle='--', alpha=0.4)
axes[1].spines['top'].set_visible(False)
axes[1].spines['right'].set_visible(False)
for idx, total in enumerate(by_channel.sum(axis=1)):
    axes[1].annotate(f'{total} 次', xy=(idx, total), xytext=(0, 4), textcoords='offset points', ha='center', va='bottom', fontproperties=zh_font, fontsize=10)

handles, labels = axes[0].get_legend_handles_labels()
axes[0].legend_.remove()
axes[1].legend_.remove()
fig.legend(handles, labels, loc='upper center', bbox_to_anchor=(0.5, 1.03), ncol=4, frameon=True, prop=zh_font, fontsize=10)
plt.tight_layout(rect=[0, 0, 1, 0.95])
plt.savefig('image/fig2_year_and_channel.png', dpi=300, bbox_inches='tight')
plt.close(fig)

# 5. 輸出圖 3：1~7 號塑膠回收標誌統計 -> image/fig3_ric_1_to_7.png
ric_main = df['回收標誌分類(1~7號)'].value_counts()
ric_detail = df['細部回收編號'].value_counts()
fig, axes = plt.subplots(1, 2, figsize=(15, 5.8), dpi=150)
bars1 = axes[0].bar(ric_main.index, ric_main.values, color=['#E15759', '#4E79A7', '#59A14F'], width=0.5, edgecolor='#333333', linewidth=0.8)
axes[0].set_title(f'依「1~7號塑膠回收標誌」主分類統計（共 {total_items} 項）', fontproperties=zh_font, fontsize=12, pad=12)
axes[0].set_ylabel('品項數量（項）', fontproperties=zh_font, fontsize=11)
axes[0].set_ylim(0, ric_main.max() * 1.2)
axes[0].tick_params(axis='x', rotation=12)
for label in axes[0].get_xticklabels():
    label.set_fontproperties(zh_font)
    label.set_fontsize(9.5)
axes[0].grid(axis='y', linestyle='--', alpha=0.4)
axes[0].spines['top'].set_visible(False)
axes[0].spines['right'].set_visible(False)
for bar in bars1:
    h = bar.get_height()
    axes[0].annotate(f'{h} 項 ({h/total_items*100:.1f}%)', xy=(bar.get_x() + bar.get_width()/2, h),
                     xytext=(0, 5), textcoords='offset points', ha='center', va='bottom', fontproperties=zh_font, fontsize=10)

bars2 = axes[1].bar(ric_detail.index, ric_detail.values, color=['#E15759', '#F28E2B', '#59A14F', '#76B7B2'], width=0.55, edgecolor='#333333', linewidth=0.8)
axes[1].set_title('依「1~7號回收標誌」細部聚合物拆解', fontproperties=zh_font, fontsize=12, pad=12)
axes[1].set_ylabel('品項數量（項）', fontproperties=zh_font, fontsize=11)
axes[1].set_ylim(0, ric_detail.max() * 1.2)
axes[1].tick_params(axis='x', rotation=12)
for label in axes[1].get_xticklabels():
    label.set_fontproperties(zh_font)
    label.set_fontsize(9.5)
axes[1].grid(axis='y', linestyle='--', alpha=0.4)
axes[1].spines['top'].set_visible(False)
axes[1].spines['right'].set_visible(False)
for bar in bars2:
    h = bar.get_height()
    axes[1].annotate(f'{h} 項', xy=(bar.get_x() + bar.get_width()/2, h),
                     xytext=(0, 5), textcoords='offset points', ha='center', va='bottom', fontproperties=zh_font, fontsize=10)
plt.tight_layout()
plt.savefig('image/fig3_ric_1_to_7.png', dpi=300, bbox_inches='tight')
plt.close(fig)

# 6. 輸出圖 4：各通路之「1~7號塑膠回收標誌」組成結構（雙聯圖）-> image/fig4_channel_ric_composition.png
ch_ric = pd.crosstab(df_exp['通路單項'], df_exp['回收標誌分類(1~7號)'])
ch_ric = ch_ric.loc[ch_ric.sum(axis=1).sort_values(ascending=False).index]
ch_ric_pct = ch_ric.div(ch_ric.sum(axis=1), axis=0) * 100
ric_colors = ['#E15759', '#4E79A7', '#59A14F']

fig, axes = plt.subplots(1, 2, figsize=(15, 6), dpi=150)

# 左圖：各通路出現次數堆疊長條圖
ch_ric.plot(kind='bar', stacked=True, ax=axes[0], color=ric_colors, width=0.55, edgecolor='#333333', linewidth=0.7)
axes[0].set_title(f'各通路之回收標誌「出現次數」分佈（共 {total_channel_hits} 次）', fontproperties=zh_font, fontsize=12, pad=12)
axes[0].set_xlabel('通路（跨通路活動各自計入）', fontproperties=zh_font, fontsize=11)
axes[0].set_ylabel('出現次數（次）', fontproperties=zh_font, fontsize=11)
axes[0].tick_params(axis='x', rotation=0)
for label in axes[0].get_xticklabels():
    label.set_fontproperties(zh_font)
    label.set_fontsize(10)
axes[0].set_ylim(0, ch_ric.sum(axis=1).max() * 1.2)
axes[0].grid(axis='y', linestyle='--', alpha=0.4)
axes[0].spines['top'].set_visible(False)
axes[0].spines['right'].set_visible(False)
for idx, total in enumerate(ch_ric.sum(axis=1)):
    axes[0].annotate(f'{total} 次', xy=(idx, total), xytext=(0, 4), textcoords='offset points', ha='center', va='bottom', fontproperties=zh_font, fontsize=10)

# 右圖：各通路回收標誌 100% 堆疊比例圖
ch_ric_pct.plot(kind='bar', stacked=True, ax=axes[1], color=ric_colors, width=0.55, edgecolor='#333333', linewidth=0.7)
axes[1].set_title('各通路之回收標誌「比例結構」（100% 堆疊）', fontproperties=zh_font, fontsize=12, pad=12)
axes[1].set_xlabel('通路（跨通路活動各自計入）', fontproperties=zh_font, fontsize=11)
axes[1].set_ylabel('佔比（%）', fontproperties=zh_font, fontsize=11)
axes[1].set_ylim(0, 108)
axes[1].tick_params(axis='x', rotation=0)
for label in axes[1].get_xticklabels():
    label.set_fontproperties(zh_font)
    label.set_fontsize(10)
axes[1].grid(axis='y', linestyle='--', alpha=0.4)
axes[1].spines['top'].set_visible(False)
axes[1].spines['right'].set_visible(False)

handles, labels = axes[0].get_legend_handles_labels()
axes[0].legend_.remove()
axes[1].legend_.remove()
fig.legend(handles, labels, loc='upper center', bbox_to_anchor=(0.5, 1.03), ncol=3, frameon=True, prop=zh_font, fontsize=9.5)
plt.tight_layout(rect=[0, 0, 1, 0.95])
plt.savefig('image/fig4_channel_ric_composition.png', dpi=300, bbox_inches='tight')
plt.close(fig)
```