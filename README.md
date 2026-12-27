# glasses-mobile

Repository initialized. Project documentation and source code will be added separately.

## Platform 開發契約與資料設計

資料庫表及 ERD 由 Platform Backend 單一維護，不在本倉複製 schema：

- [PostgreSQL／MinIO 資料設計與 ERD](https://github.com/CurrentTi1024/glasses-platform-backend/tree/main/docs/database)
- [八張資料表欄位、型別、索引及約束](https://github.com/CurrentTi1024/glasses-platform-backend/blob/main/docs/database/tables.md)
- [Native APP ↔ Platform 接口](https://github.com/CurrentTi1024/glasses-platform-backend/tree/main/contracts)

APP 與管理前端只透過 Platform API 存取業務資料，不能直接連 PostgreSQL 或取得 MinIO 憑證。資料表不等於 API DTO；實作以雙方確認的契約版本為準。
