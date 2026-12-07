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
1. **通路抽樣與活動紀錄（Primary Dataset）**：彙整 2024–2026 年台灣主要開架通路（**7-11、全家、康是美、屈臣氏、寶雅、全聯**）共 **46 筆**附有塑膠類贈品或加價購之開架商品活動紀錄（`data/2024-2026_開架通路塑膠類贈品資料庫_v3_回收分類.csv`）。
2. **官方分類標準（Reference Standards）**：
   - 環境部資源循環署 — 塑膠資源循環平台（塑膠材質回收辨識碼 1–7 號規範）
   - 環境部環境資料開放平臺 — 塑膠包裝與廢棄物統計數據
   - 環境部 — 《零售商品包裝循環永續指引》

### 2.2 分類架構
- **聚合物與形態分類（4 大類）**：
  1. `PVC軟膠公仔/吊飾`（12 項）
  2. `ABS積木/微縮模型`（12 項）
  3. `聚酯纖維娃娃/3D複合類`（12 項）
  4. `壓克力(PMMA)立牌/吊飾`（10 項）
- **1–7 號塑膠回收辨識碼對應**：
  - **3 號（PVC 聚氯乙烯）**：單一材質軟膠公仔與立體吊飾。
  - **7 號（OTHER 其他類：ABS / 壓克力）**：ABS 硬質積木/微縮模型與 PMMA 壓克力立牌/吊飾。
  - **7 號（OTHER 複合材質：1 號 PET 纖維 ＋ 5 號 PP 棉）**：外層聚酯纖維絨毛布料搭配內部 PP 填充棉與 ABS 珠鏈之複合娃娃。

---

## 3. 分析結果與視覺化圖表（Results & Visualizations）

### 3.1 塑膠材質與形態總體分佈
在 46 筆開架塑膠贈品中，**PVC 軟膠公仔/吊飾（12 項，26.1%）**、**ABS 積木/微縮模型（12 項，26.1%）**與**聚酯纖維娃娃/3D 複合類（12 項，26.1%）**三者並列大宗，其次為**壓克力（PMMA）立牌/吊飾（10 項，21.7%）**。

![2024–2026 開架通路一次性塑膠贈品材質分佈](./image/fig1_material_distribution.png)

---

### 3.2 依「年份」與「單一通路」之材質分佈比較
- **年度趨勢**：2024 年共 13 項、2025 年達高峰（20 項，壓克力與絨毛複合類各佔 6 項）、2026 年共 13 項（PVC 軟膠公仔與 ABS 積木/模型合計佔比逾七成）。
- **通路差異（含跨通路活動計次，共 62 次）**：
  - **超商（7-11 出現 19 次、全家 7 次）**：高度集中於 **ABS 積木/微縮模型**（7-11 佔 9 項），常搭配飲料零食推出品牌販賣機、攤車與組裝積木。
  - **藥妝通路（屈臣氏 14 次、康是美 11 次、寶雅 8 次）**：完全無 ABS 積木/模型，集中於 **PVC 公仔吊飾**、**壓克力立牌**與**絨毛複合娃娃**（IP 聯名美妝保養滿額贈）。

| 單一通路 | PVC軟膠公仔/吊飾 | ABS積木/微縮模型 | 聚酯纖維娃娃/3D複合類 | 壓克力(PMMA)立牌/吊飾 | 出現總次數 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **7-11** | 4 | 9 | 3 | 3 | **19** |
| **屈臣氏** | 6 | 0 | 4 | 4 | **14** |
| **康是美** | 4 | 0 | 4 | 3 | **11** |
| **寶雅** | 3 | 0 | 3 | 2 | **8** |
| **全家** | 2 | 2 | 1 | 2 | **7** |
| **全聯** | 1 | 1 | 1 | 0 | **3** |
| **總計** | **20** | **12** | **16** | **14** | **62** |

![依年份與單一通路分佈之塑膠材質分類](./image/fig2_year_and_channel.png)

---

### 3.3 依「1–7 號塑膠回收標誌」分類統計
將 46 項贈品對應至台灣 1–7 號塑膠回收辨識碼後，呈現高度集中於 **7 號（OTHER）** 與 **3 號（PVC）** 的現象：
- **7 號（OTHER 其他類：ABS / 壓克力）**：**22 項（47.8%）**
- **3 號（PVC 聚氯乙烯）**：**12 項（26.1%）**
- **7 號（OTHER 複合材質：1 號 PET 纖維 ＋ 5 號 PP 棉）**：**12 項（26.1%）**

![依1~7號塑膠回收標誌分類統計](./image/fig3_ric_1_to_7.png)

---

## 4. 結論與環境意涵（Conclusions）

1. **高度依賴非主流回收塑料（7 號與 3 號佔 100%）**：46 項開架贈品無一屬於常見單一容器塑料（1 號 PET、2 號 HDPE、5 號 PP），而是全數落入 **3 號 PVC** 或 **7 號 OTHER（含複合材質）**，後端回收分選與再利用難度極高。
2. **通路行銷策略決定材質選擇**：超商偏好以 ABS 打造高精細度的品牌微縮模型與積木；藥妝通路則以 IP 聯名的 PVC 軟膠、壓克力立牌與複合絨毛娃娃為主。
3. **非容器類塑膠小物之回收盲點**：此類贈品屬一般塑膠製品而非公告應回收「廢塑膠容器」，消費者淘汰後多半直接進入焚化爐，建議品牌端未來優先採用單一可回收材質或減量設計。

---

## 5. 如何執行與重現圖表（How to Run）

在 Google Colab 或本機 Python 環境執行以下程式碼，即可讀取 `data/` 內的 CSV 並自動將三張圖表輸出至 `image/` 資料夾：

```python
import os
import matplotlib.font_manager as fm
import matplotlib.pyplot as plt
import pandas as pd

# 1. 建立 image 輸出資料夾並設定中文字體
os.makedirs('image', exist_ok=True)
font_candidates = [
    '/usr/share/fonts/opentype/noto/NotoSansCJK-Regular.ttc',
    '/usr/share/fonts/truetype/noto/NotoSansCJK-Regular.ttc',
    'C:/Windows/Fonts/msjh.ttc',
    '/System/Library/Fonts/PingFang.ttc',
]
for fp in font_candidates:
  if os.path.exists(fp):
    fm.fontManager.addfont(fp)
    prop = fm.FontProperties(fname=fp)
    plt.rcParams['font.family'] = prop.get_name()
    break
plt.rcParams['axes.unicode_minus'] = False

# 2. 讀取資料集
df = pd.read_csv('data/2024-2026_開架通路塑膠類贈品資料庫_v3_回收分類.csv')

# 3. 輸出圖 1：塑膠材質分類總覽 -> image/fig1_material_distribution.png
cat_counts = df['塑膠材質分類'].value_counts()
fig, ax = plt.subplots(figsize=(9, 5.5), dpi=150)
colors = ['#4E79A7', '#F28E2B', '#59A14F', '#E15759']
bars = ax.bar(
    cat_counts.index,
    cat_counts.values,
    color=colors,
    width=0.55,
    edgecolor='#333333',
)
for bar in bars:
  h = bar.get_height()
  ax.annotate(
      f'{h} 項 ({h/len(df)*100:.1f}%)',
      xy=(bar.get_x() + bar.get_width() / 2, h),
      xytext=(0, 5),
      textcoords='offset points',
      ha='center',
      va='bottom',
      fontweight='bold',
  )
ax.set_title(
    '2024–2026 台灣開架通路一次性塑膠贈品材質分佈（共 46 項）',
    fontsize=13,
    fontweight='bold',
)
ax.set_ylim(0, 15)
ax.spines['top'].set_visible(False)
ax.spines['right'].set_visible(False)
plt.tight_layout()
plt.savefig('image/fig1_material_distribution.png', dpi=300, bbox_inches='tight')
plt.close()

# 4. 輸出圖 2：年份與單一通路分佈 -> image/fig2_year_and_channel.png
cat_order = [
    'PVC軟膠公仔/吊飾',
    'ABS積木/微縮模型',
    '聚酯纖維娃娃/3D複合類',
    '壓克力(PMMA)立牌/吊飾',
]
by_year = pd.crosstab(df['年份'], df['塑膠材質分類'])[cat_order]
df_exp = df.assign(通路單項=df['常見通路'].str.split('、')).explode('通路單項')
df_exp['通路單項'] = df_exp['通路單項'].str.strip()
by_channel = pd.crosstab(df_exp['通路單項'], df_exp['塑膠材質分類'])[cat_order]
by_channel = by_channel.loc[by_channel.sum(axis=1).sort_values(ascending=False).index]

fig, axes = plt.subplots(1, 2, figsize=(15, 6), dpi=150)
by_year.plot(
    kind='bar',
    stacked=True,
    ax=axes[0],
    color=colors,
    width=0.5,
    edgecolor='#333333',
)
axes[0].set_title(
    '依「年份」分佈之塑膠材質分類（共 46 項）', fontweight='bold'
)
axes[0].tick_params(axis='x', rotation=0)
axes[0].set_ylim(0, 24)

by_channel.plot(
    kind='bar',
    stacked=True,
    ax=axes[1],
    color=colors,
    width=0.55,
    edgecolor='#333333',
)
axes[1].set_title(
    '依「單一通路」分佈之塑膠材質分類（共 62 次）', fontweight='bold'
)
axes[1].tick_params(axis='x', rotation=0)
axes[1].set_ylim(0, 24)
plt.tight_layout()
plt.savefig('image/fig2_year_and_channel.png', dpi=300, bbox_inches='tight')
plt.close()

# 5. 輸出圖 3：1~7 號塑膠回收標誌統計 -> image/fig3_ric_1_to_7.png
ric_main = df['回收標誌分類(1~7號)'].value_counts()
ric_detail = df['細部回收編號'].value_counts()
fig, axes = plt.subplots(1, 2, figsize=(15, 5.8), dpi=150)
axes[0].bar(
    ric_main.index,
    ric_main.values,
    color=['#E15759', '#4E79A7', '#59A14F'],
    width=0.5,
    edgecolor='#333333',
)
axes[0].set_title('依「1~7號塑膠回收標誌」主分類統計', fontweight='bold')
axes[0].tick_params(axis='x', rotation=12)

axes[1].bar(
    ric_detail.index,
    ric_detail.values,
    color=['#E15759', '#F28E2B', '#59A14F', '#76B7B2'],
    width=0.55,
    edgecolor='#333333',
)
axes[1].set_title('依「1~7號回收標誌」細部聚合物拆解', fontweight='bold')
axes[1].tick_params(axis='x', rotation=12)
plt.tight_layout()
plt.savefig('image/fig3_ric_1_to_7.png', dpi=300, bbox_inches='tight')
plt.close()