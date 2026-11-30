# 雲擎科技 CloudForge

> 擎雲而上，穩築未來。  
> Engineering Reliability. Empowering Growth.

雲擎科技專注於 DevOps、SRE、雲端基礎架構與網站開發，協助新創及中小企業建立可維護、可擴展、可持續交付的數位服務。

**[官方網站](https://viruskingkk.github.io/cloudforge-web/)** · **[服務與收費](https://viruskingkk.github.io/cloudforge-web/services/#pricing)** · **[聯絡我們](https://viruskingkk.github.io/cloudforge-web/contact/)**

## 企業 IT 0→1 導入與顧問服務

提供新創環境導入、地端搬雲、單次或月度技術顧問，以及網站上線合作。各方向的交付、驗收及計費方式請見[方案比較](https://viruskingkk.github.io/cloudforge-web/services/#it-launch)。

## 核心服務

| 服務 | 專業領域 | 參考起價（NT$） |
|---|---|---:|
| DevOps | CI/CD、自動化部署、Kubernetes、IaC、多雲架構 | 8,000／次 |
| [CDN 供應商媒合與技術協調](https://viruskingkk.github.io/cloudforge-web/services/#cdn) | 依地區與流量媒合 CDN 業者、協助比價、上線對接與問題追蹤 | 依需求報價 |
| SRE | 系統健檢、監控告警、可靠性改善、維護 | 6,000／月（基礎維護） |
| Web | 響應式網站、品牌形象、SEO、持續交付 | 12,000／案 |
| 業務商務網站建立 | 產品型錄、詢價入口、潛在客戶表單、B2B 商務網站及 CRM 串接評估 | 依需求報價 |

價格為參考起價，實際服務範圍及費用以書面報價為準。

## 互動技術作品｜CloudForge Demo Center V2

| Demo | 展示內容 |
|---|---|
| [CI/CD 部署與回滾](https://viruskingkk.github.io/cloudforge-web/demos/cicd/) | 建置、測試、部署、健康檢查與版本回滾模擬 |
| [SRE 監控儀表板](https://viruskingkk.github.io/cloudforge-web/demos/monitor/) | 流量、CPU、延遲、錯誤率、故障告警與恢復 |
| [B2B 購物車商城](https://viruskingkk.github.io/cloudforge-web/demos/catalog/) | 商品搜尋、規格、購物車、詢價結算 |
| [響應式網站](https://viruskingkk.github.io/cloudforge-web/demos/responsive/) | 手機、平板、桌面版面與頁面切換 |

CI/CD 與 SRE 展示使用瀏覽器模擬資料，不連線真實生產環境，也不代表客戶實績。

## 技術架構

- 原生 HTML5、CSS3、JavaScript、SVG
- 響應式設計與共用品牌樣式
- Git 版本控制
- GitHub Pages：由 main 分支根目錄發布
- 靜態架構，無資料庫、無外部套件依賴

## 專案結構

```text
cloudforge-web/
├── index.html
├── services/index.html
├── portfolio/index.html
├── about/index.html
├── contact/index.html
├── privacy/index.html
├── demos/
│   ├── cicd/index.html
│   ├── monitor/index.html
│   ├── responsive/index.html
│   └── catalog/index.html
├── assets/
│   ├── style.css
│   ├── demo.css
│   └── cloud.svg
├── 404.html
└── .nojekyll
```

## 本機預覽

環境需有 Git 與 Python 3。

```bash
git clone https://github.com/viruskingkk/cloudforge-web.git
cd cloudforge-web
python -m http.server 8080
```

瀏覽 http://localhost:8080/ 即可預覽。部署與變更紀錄可在 [GitHub Actions](https://github.com/viruskingkk/cloudforge-web/actions) 查閱。

## 關於創辦人

Albert.Chou 具備 13 年以上 IT 實務經驗、7 年以上 DevOps／SRE 經驗，涵蓋 AWS、GCP、Azure、阿里雲、騰訊雲與華為雲，以及地端基礎架構、容器化、自動化、監控與技術團隊管理。

## 聯絡資訊

- 聯絡人：Albert.Chou
- 電話：[0935-264-549](tel:+886935264549)
- Email：[viruskingkk@gmail.com](mailto:viruskingkk@gmail.com)
- 初次需求諮詢 30 分鐘免費，正式技術服務另行報價。

請勿在公開 Issues 提供密碼、憑證、個資或客戶機密。

---
© CloudForge 雲擎科技
