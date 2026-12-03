# 營運儀表板

[![Python](https://img.shields.io/badge/Python-3-3776AB)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-Framework-092E20)](https://www.djangoproject.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-4.1-7952B3)](https://getbootstrap.com/)

以一個按摩椅公司為案例進行需求分析，設計營運儀表板，涵蓋庫存管理、員工績效、銷售數據等。

## 團隊成員

| 角色 | 成員 |
|------|------|
| **前端設計** | 侯文家、謝佩芸、李玟霓、劉建昱、趙子嘉 |
| **後端開發** | 侯文家、謝佩芸、李玟霓 |

## 技術堆疊

| 類別 | 技術 |
|------|------|
| **前端** | HTML, CSS, Bootstrap |
| **後端** | Python, Django |

## 專案目的

讓專案成員深入理解軟體開發過程中的各個具體步驟，並透過實際的專案經驗學習如何進行專案管理。實現一個可供企業營運者使用的儀表板，通過該系統可以即時了解企業內部的運營狀況，從而幫助管理層做出數據驅動的決策。

## 完成度

目前專案的雛形已經完成，系統能夠實現基本的數據輸入與存儲功能：
- 用戶可以通過表單提交數據，並且這些數據能夠被成功存儲到資料庫中。
- 系統基本具備了查看和管理資料的功能，為後續擴展其他功能打下了基礎。

## 未來展望

### 介面優化
- 優化頁面的排版和元素間距
- 增加更多響應式設計
- 增強交互設計

### 資料庫優化
- 增加資料表間的外鍵關聯
- 對資料庫進行正規化
- 深化對 Django ORM 的掌握

## 系統設計

### 架構

```
瀏覽器（CoolAdmin 版型 + Chart.js 圖表）
   │  頁面請求／AJAX
   ▼
Django views（finalapp）── 以 ORM 的 Sum、Count、annotate 彙整指標
   │
   ▼
SQLite（客戶、銷售、進貨、分店、業務員、損益、滿意度等資料表）
```

指標都在後端以 Django ORM 彙整後交給模板，前端只負責用 Chart.js 畫圖；業務員頁面切換人員時以 AJAX 呼叫 `get-salesperson-data` 取得 JSON，不必重新載入整頁。

### 儀表板

| 網址 | 儀表板 | 主要內容 |
|------|--------|----------|
| `/index/` | 公司總覽 | 3～6 月本期與去年同期銷售額比較、整體目標與達成 |
| `/branch/<分店代號>/` | 分店 | 各業務員業績、分店目標達成率、新舊客戶、2022 與 2023 年損益比較 |
| `/customer/<分店代號>/` | 客戶 | 當月新客數、最常見需求與得知管道、年齡分布、各品牌與機型銷售 |
| `/c2stage/<分店代號>/<需求>` | 客群細分 | 指定需求客群的性別與職業分布 |
| `/salesindex/` | 業務員 | 業績、達成率、最常售出的機型類型（經濟實惠／實用按摩／高級豪華） |
| `/chair/` | 商品 | 品牌（FUJI、HY、Tokuyo、OSIM）銷售占比、機型排行、品牌滿意度，並可登錄進貨 |
| `/test/` | 滿意度調查 | 填寫品牌滿意度，結果彙整到商品儀表板 |

分店代號：`B001` 中壢中原店、`B002` 中壢中大店、`B003` 中壢中北店、`B004` 中壢原大店。

### 資料模型

| 類別 | Model |
|------|-------|
| 客戶與銷售 | `customer`、`SalesDetail`、`Coupon`、`CouponUsage`、`Satisfaction` |
| 商品與庫存 | `MassageChair`、`purchase`（進貨）、`EXM` |
| 分店與人員 | `Branch`、`Salesperson`、`SalesTarget`、`KPI`、`Attendance` |
| 財務 | `profit`（各分店每月損益） |

## 專案結構

```
SE_Project/
├── src/
│   ├── manage.py           # Django 管理指令
│   ├── final/              # Django 專案設定
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   ├── finalapp/           # 主要 App
│   │   ├── admin.py
│   │   ├── forms.py
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── urls.py
│   │   └── migrations/     # 含 0005 預設資料（客戶、進貨、銷售明細、按摩椅）
│   ├── static/             # 靜態資源（CoolAdmin 版型、Bootstrap 4.1、Chart.js 等）
│   └── templates/          # 模板
├── requirements.txt
├── .gitattributes
├── .gitignore
└── README.md
```

## 快速開始

```bash
pip install -r requirements.txt
cd src
python manage.py migrate
python manage.py createsuperuser   # 建立後台帳號
python manage.py runserver
```

- 首頁：<http://127.0.0.1:8000/index/>
- 後台：<http://127.0.0.1:8000/admin/>
- `migrate` 會一併建立客戶、進貨、銷售明細與按摩椅的預設資料；分店（Branch）、損益（profit）與客戶的分店代號請在後台新增，「分店」與「客戶」儀表板（如 `/branch/B001/`、`/customer/B001/`）會依這些資料顯示。
