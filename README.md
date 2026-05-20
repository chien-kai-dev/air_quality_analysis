# air_quality_analysis

## 功能

- 以[政府資料開放平臺](https://data.gov.tw/)提供之[空氣品質指標(AQI)](https://data.gov.tw/dataset/40448)數據作為資料來源，使用Power BI進行資料擷取、轉換及載入
- 使用DAX函數區分空氣品質等級，以利視覺化數據呈現使用
- 透過Power BI內建地圖視覺化呈現空氣品質數據。AQI平均數值50(含)以下顯示綠燈；AQI平均數值100(含)以下顯示黃燈；AQI平均數值150(含)以下顯示橘燈；AQI平均數值150以上顯示紅燈


## 成果展示

<img width="1212" height="690" alt="image" src="https://github.com/user-attachments/assets/b155fedc-342f-4624-b774-d5d0069e0259" />



## 資料表

| 資料表名稱 | 說明 |
|------|------|
| aqx_p_488 | 原始空氣品質資料，資料來源：[政府資料開放平臺](https://data.gov.tw/) / [空氣品質指標(AQI)](https://data.gov.tw/dataset/40448) |
| aqx_p_488_api_data | 移除非必要欄位，保留縣市、站點、AQI指標、風速、風向、經緯度、觀測時間等欄位 |
| aqx_p_488_api_data_group | 移除重複資料並計算各站點平均空氣品質數值，以DAX函數區分空氣品質等級 |


## ETL流程

### 1. Extract(擷取)
- 自[政府資料開放平臺](https://data.gov.tw/)擷取[空氣品質指標(AQI)](https://data.gov.tw/dataset/40448)數據
### 2. Transform(轉換)
- 移除非必要欄位，保留縣市、站點、AQI指標、風速、風向、經緯度、觀測時間等欄位
- 合併重複站點並計算其平均空氣品質數值(AQI)
- 使用DAX函數區分空氣品質等級，以供地圖視覺化使用
### 3. Load(載入)
- 載入Power BI資料模型
- 建立資料關聯


## 地圖視覺化
- 使用Power BI內建地圖呈現各站點平均空氣品質數值
- 依據站點經緯度以氣泡圖案標示
- 氣泡顏色代表空氣品質等級。AQI平均數值50(含)以下顯示綠燈；AQI平均數值100(含)以下顯示黃燈；AQI平均數值150(含)以下顯示橘燈；AQI平均數值150以上顯示紅燈


## 授權

本資料整理自[政府資料開放平臺](https://data.gov.tw/) [空氣品質指標(AQI)](https://data.gov.tw/dataset/40448)，資料集：40448，更新頻率：每小時。
<br />
原始資料以[政府資料開放授權條款-第1版](https://data.gov.tw/license)授權。

