# NSW EV Fast-Charging Station Data Integration | 新南威尔士州快充站数据整合

[English](#english) | [简体中文](#简体中文) | [繁體中文](#繁體中文)

## English

### Overview

This project integrates historical charging data to fill gaps in connector-type information for DC fast-charging records in New South Wales, Australia. It links a government charging catalogue to external charging records and measures how much of the catalogue can be described using the available evidence.

### Data and methods

| Stage | What the project did |
| --- | --- |
| Prepare | Select catalogue records labelled as DC charging and standardise fields across saved source snapshots. |
| Match | Compare location and operator information to link catalogue records with external observations. |
| Enrich | Attach connector-type descriptions from selected source observations and retain their provenance. |
| Assess | Measure connector-type coverage across the DC catalogue records and review the reasons some values remain missing. |

The analysis used Python, pandas and NumPy for tabular processing, GeoPandas for upstream geographic classification, and Beautiful Soup for parsing saved web content. The [methodology and diagrams](docs/methodology_summary.md) describe the data flow and enrichment workflow.

### Findings and limitations

Historical source observations supplied connector-type information for part of the catalogue. The other records retained missing values. The coverage measure counts catalogue records with connector-type information as a share of all in-scope DC catalogue records. A separate reference set would be needed to measure match accuracy. The historical snapshots reflect availability and reporting at the time of collection.

### References and reuse

The transport catalogue and geographic boundary reference are maintained by Transport for NSW and the Australian Bureau of Statistics, respectively. [EV Charging Locations](https://opendata.transport.nsw.gov.au/data/dataset/ev-charging-locations) · [Australian Statistical Geography Standard](https://www.abs.gov.au/statistics/standards/australian-statistical-geography-standard-asgs)

The complete implementation is maintained locally. Reuse of source data is subject to the terms of its providers.

---

## 简体中文

### 项目概述

本项目整合历史充电数据，为澳大利亚新南威尔士州的直流快充记录补充缺失的接头类型信息。项目将政府充电设施目录与外部充电记录关联，并评估现有数据能为多少目录记录提供接头类型。

### 数据与方法

| 环节 | 实际处理 |
| --- | --- |
| 数据准备 | 筛选目录中标记为直流充电的记录，并统一已保存的各来源数据快照中的字段。 |
| 记录匹配 | 比较位置和运营商信息，将目录记录与外部观测记录关联。 |
| 字段补全 | 引入选定外部记录中的接头类型说明，并保留其数据来源。 |
| 质量评估 | 计算直流充电目录记录的接头类型覆盖率，并分析仍然缺失的原因。 |

项目使用 Python、pandas 和 NumPy 处理表格数据，使用 GeoPandas 完成上游地理归类，并使用 Beautiful Soup 解析已保存的网页内容。[方法说明及流程图](docs/methodology_summary.md)展示了数据整合与字段补全流程。

### 结果与局限

历史外部记录为部分目录记录提供了接头类型信息，其余记录保留缺失值。覆盖率的分子是具有接头类型信息的目录记录数，分母是纳入分析的全部直流充电目录记录数。评估匹配准确率需要独立的核验数据集。历史数据快照反映了采集时的可用数据和填报情况。

### 参考资料与数据使用

充电设施目录和地理边界参考资料分别由新南威尔士州交通部门和澳大利亚统计局维护。[充电设施位置目录](https://opendata.transport.nsw.gov.au/data/dataset/ev-charging-locations) · [澳大利亚统计地理标准](https://www.abs.gov.au/statistics/standards/australian-statistical-geography-standard-asgs)

完整实现保存在本地。复用源数据须遵守各提供方的条款。

---

## 繁體中文

### 專案概述

本專案整合歷史充電資料，補齊澳洲新南威爾斯州直流快充紀錄缺漏的接頭類型資訊。專案將政府充電設施目錄與外部充電紀錄連結，並評估現有資料能為多少目錄紀錄提供接頭類型。

### 資料與方法

| 階段 | 實際處理 |
| --- | --- |
| 資料準備 | 篩選目錄中標記為直流充電的紀錄，並統一各來源歷史快照的欄位。 |
| 紀錄比對 | 比較位置及營運商資訊，將目錄紀錄與外部觀測紀錄連結。 |
| 欄位補齊 | 帶入選定外部紀錄的接頭類型描述，並保留資料來源。 |
| 品質評估 | 計算直流充電目錄紀錄的接頭類型涵蓋率，並檢視欄位仍缺漏的原因。 |

專案使用 Python、pandas 與 NumPy 處理表格資料，使用 GeoPandas 進行上游地理分類，並使用 Beautiful Soup 解析已儲存的網頁內容。[方法說明及流程圖](docs/methodology_summary.md)呈現了資料整合與欄位補齊的流程。

### 結果與限制

歷史外部紀錄為部分目錄紀錄提供了接頭類型資訊，其餘紀錄仍保留缺值。涵蓋率的分子是含有接頭類型資訊的目錄紀錄數，分母是納入分析的全部直流充電目錄紀錄數。評估比對正確率需要獨立的驗證資料集。歷史資料快照反映了蒐集當時的資料可得性與填報情況。

### 參考資料與資料使用

充電設施目錄與地理邊界參考資料分別由新南威爾斯州交通部門與澳洲統計局維護。[充電設施位置目錄](https://opendata.transport.nsw.gov.au/data/dataset/ev-charging-locations) · [澳洲統計地理標準](https://www.abs.gov.au/statistics/standards/australian-statistical-geography-standard-asgs)

完整實作保存在本機。再利用來源資料須遵守各提供者的條款。
