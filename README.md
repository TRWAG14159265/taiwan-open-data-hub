# 台灣公開資料分析入口（Taiwan Open Data Hub）

彙整多個以**台灣政府公開資料**製作的互動式分析儀表板，透過 GitHub Pages 提供免註冊、直接瀏覽的統一入口。

👉 **入口網站**：https://trwag14159265.github.io/taiwan-open-data-hub/

## 收錄專案

| 分類 | 專案 | 互動網站 | 程式碼 | 資料來源 |
|---|---|---|---|---|
| 交通 | 🛣️ 北台灣國道車速分析（M05A） | [開啟](https://trwag14159265.github.io/freeway-tracker/) | [Repo](https://github.com/TRWAG14159265/freeway-tracker) | 高公局 TDCS M05A、NLSC |
| 交通 | 🚇 雙北捷運深度分析（北捷＋新北捷運） | [開啟](https://trwag14159265.github.io/mrt-analytics/) | [Repo](https://github.com/TRWAG14159265/mrt-analytics) | 臺北市資料大平臺、新北捷運公司 |
| 交通 | 🚨 北北基宜桃 易肇事路口熱點地圖 | [開啟](https://trwag14159265.github.io/traffic-accident-map/) | [Repo](https://github.com/TRWAG14159265/traffic-accident-map) | 內政部警政署 A1/A2、NLSC |
| 房市 | 🏠 北北基宜桃 實價登錄分析（2012–2026） | [開啟](https://trwag14159265.github.io/real-estate-tracker/) | [Repo](https://github.com/TRWAG14159265/real-estate-tracker) | 內政部實價登錄 |
| 房市 | 💰 北北基宜桃 房價所得比地圖 | [開啟](https://trwag14159265.github.io/house-income-ratio/) | [Repo](https://github.com/TRWAG14159265/house-income-ratio) | 內政部實價登錄、財政部綜所稅 |
| 人口／社會 | 👥 北北基宜桃 人口與社會變遷 | [開啟](https://trwag14159265.github.io/pop-tracker/) | [Repo](https://github.com/TRWAG14159265/pop-tracker) | 內政部戶政司 OpenData API |
| 公共政策 | 🏛️ 立法院第 11 屆議案檢索與政黨統計 | [開啟](https://trwag14159265.github.io/ly-bill-tracker/) | [Repo](https://github.com/TRWAG14159265/ly-bill-tracker) | 立法院開放資料 API |
| 能源／環境 | ⚡ 台電發電與碳排互動儀表板 | [開啟](https://trwag14159265.github.io/taipower-tracker/) | [Repo](https://github.com/TRWAG14159265/taipower-tracker) | 台灣電力公司開放資料 |
| 金融／總經 | 💹 台美股・匯・債・利率 總經分析 | [開啟](https://trwag14159265.github.io/macro-market-hub/) | [Repo](https://github.com/TRWAG14159265/macro-market-hub) | Yahoo Finance、美國財政部、FRED、TWSE |
| 觀光／旅遊 | ✈️ 台灣觀光客分析：來台 vs. 出國 × 日圓匯率 | [開啟](https://trwag14159265.github.io/taiwan-tourism-tracker/) | [Repo](https://github.com/TRWAG14159265/taiwan-tourism-tracker) | 交通部觀光署、Yahoo Finance |

## 新增專案方式

編輯 [`docs/index.html`](docs/index.html) 中的 `ITEMS` 陣列，加上新專案的 `title`、`cat`、`href`、`repo` 等欄位後推送到 `main`，GitHub Pages 會自動更新。

## 聲明

本站所有資料皆來自台灣政府公開資料平台，僅供資訊整理、視覺化與研究參考，不代表任何官方或政黨立場。
