# 存股族的分散風險迷思：台灣熱門高股息 ETF 成分股重疊度與產業集中度實證分析

## About Me
我是一位大一新生,同時也在學習如何用python寫程式去分析我想做的主題

## My Question
這些 ETF 是否過度集中於特定產業（如電子代工、半導體或航運），導致在特定景氣循環下面臨同步下跌的系統性風險？

## My Dataset
本分析整理 `0056`、`00878`、`00919`、`00713` 等台灣熱門高股息 ETF 的成分股與產業分類資料，並計算成分股 Jaccard 重疊度與各 ETF 的 HHI 產業集中度。此資料集用於課程實作與視覺化分析，持股內容與產業分類會隨成分股調整與市場變動，不構成投資建議。

## Tools
1. Python
2. Pandas
3. Matplotlib

## Results
<img width="4466" height="1843" alt="image" src="https://github.com/user-attachments/assets/544baf8e-6493-4da9-9cc0-9c3f00c5a70c" />

## Code I Can Explain
1. 整理多檔高股息 ETF 的成分股與權重資料（第 56～71 行）
   ```python
csv_files = glob.glob("*.csv")
xlsx_files = glob.glob("*.xlsx")

if csv_files:
    df = pd.read_csv(csv_files[0])
elif xlsx_files:
    df = pd.read_excel(xlsx_files[0])
else:
    df = get_sample_data()

df["權重"] = pd.to_numeric(df["權重"], errors="coerce").fillna(0)

這段程式負責把不同來源的 ETF 持股明細（包含 ETF 代號、股票代號、產業與權重）統一讀進 df，若沒有額外上傳檔案就載入內建示範資料，並把「權重」轉成數值、缺值補 0，確保後續在算重疊與產業比例時不會因為格式問題而算錯

2.計算各檔高股息ETF的產業結構與HHI集中度(第86～89行)

industry_pivot = df.pivot_table(index="ETF", columns="產業", values="權重", aggfunc="sum", fill_value=0)
industry_share = industry_pivot.div(industry_pivot.sum(axis=1), axis=0) * 100
hhi_series = ((industry_share / 100) ** 2).sum(axis=1).round(3)

這段程式是為了回答「高股息 ETF 是否過度集中在特定產業」：先把各檔 ETF 在不同產業的權重加總並換算成百分比（industry_share），再用 HHI 集中度公式把各產業占比平方後加總，用來量化哪一檔 ETF 的產業配置更集中、更容易受單一景氣循環影響

3.視覺化成分股 Jaccard 重疊度熱力圖（第 101～109 行）

sns.heatmap(
    overlap_matrix,
    annot=True,
    fmt=".1f",
    cmap="YlOrRd",
    vmin=0,
    vmax=100,
    cbar_kws={"label": "重疊度 (%)"},
    ax=axes[0]
)
這段程式把各檔高股息 ETF 之間的成分股重疊度畫成熱力圖，用來檢視「同時買進多檔高股息 ETF 是否真的有分散持股」；顏色越深、數值越高，代表兩檔 ETF 的選股池越相似，重疊度越高

4.並排呈現產業分佈與 HHI 集中度數值（第 116～138 行）

industry_share.plot(
    kind="bar",
    stacked=True,
    colormap="Set3",
    ax=axes[1],
    width=0.55
)
for idx, etf_name in enumerate(industry_share.index):
    axes[1].text(idx, 102, f"HHI: {hhi_series[etf_name]:.3f}", ha="center", va="bottom", fontsize=9.5, fontweight="bold", color="#333333")

plt.tight_layout()
plt.savefig("etf_overlap_industry_analysis.png", dpi=300, bbox_inches="tight")

這段程式在右邊子圖畫出各檔 ETF 的產業權重堆疊長條圖，並在每根長條上方標註對應的 HHI 值，讓看報告的人可以一眼看出「各 ETF 到底壓在哪些產業」以及「整體集中度有多高」，最後存成圖檔放進報告展示

## How I Used GenAi
我在發想分析指標（例如重疊度與產業集中度要看檔數還是權重）以及排解 pandas 分組與畫圖語法錯誤時，有使用 GenAI 協助提供思路與解釋程式邏輯。使用後我會實際跑過程式碼、核對加總結果是否合理，並確保每一段放上來的程式我都能用自己的話說明。

## What I Learned
透過這次專題，我學會了如何用 Python 整理多檔 ETF 的成分股與產業資料、計算重疊度與集中度指標並畫出圖表，也練習把分析流程與 Colab 連結整理到 GitHub 上

## Notebook
https://colab.research.google.com/drive/1PWtmi3KKb4Yt6U7jMR3ZaJj7oyv9Z7-d#scrollTo=ZdQovDKKKPka

## Project Demonstratiom Video
