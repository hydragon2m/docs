## I. KHÁI QUÁT (OVERVIEW)

### 1. Tại sao Production nên dùng Managed Database thay vì tự chạy Postgres trong Docker?
Tự chạy PostgreSQL hoặc Redis trong Docker trên máy dev là tuyệt vời, nhưng tự chạy Database trên một con VPS/EC2 ở Production là **rủi ro nghiệp vụ cực lớn**:
* Ổ cứng máy ảo đầy hoặc hỏng $\rightarrow$ **Mất toàn bộ dữ liệu khách hàng**.
* Bạn phải tự cấu hình Backup hằng ngày, tự cài bản vá bảo mật OS, tự dựng Replication (Primary–Replica) và tự xử lý Failover lúc 2 giờ sáng nếu server sập.

**Managed Services** như **AWS RDS (PostgreSQL)**, **Supabase / Neon** và **AWS ElastiCache (Redis)** giải quyết trọn gói toàn bộ các bài toán sinh tử này.

```mermaid
flowchart LR
    API["NestJS API Cluster<br/>(Nhiều Container)"] --> Pool["RDS Proxy / PgBouncer<br/>(Gom Connection Pool)"]
    Pool --> Primary[("RDS Primary DB<br/>(AZ-1: Đọc & Ghi)")]
    Primary -.->|"Đồng bộ liên tục (Sync Replication)"| Standby[("RDS Standby DB<br/>(AZ-2: Dự phòng Failover)")]
    Primary -.->|"Tự động chụp hằng ngày"| Backup[("S3 Automated Backups<br/>(Point-in-Time Recovery)")]
```

---

## II. CHI TIẾT KỸ THUẬT (DETAILED DEEP DIVE)

### 1. 4 tính năng sống còn của Managed PostgreSQL (AWS RDS)
1. **Multi-AZ Deployment (High Availability):** Tự động duy trì 1 bản sao Standby ở Trung tâm dữ liệu (Availability Zone) khác. Nếu Primary bị sập, RDS tự động chuyển đổi (Automatic Failover) sang Standby trong **60 giây** mà không cần đổi connection string.
2. **Automated Backups & Point-in-Time Recovery (PITR):** Nếu dev lỡ tay chạy `DELETE FROM users` không có `WHERE` lúc 10:15 sáng, bạn có thể khôi phục nguyên vẹn database về đúng **10:14:59** chỉ bằng vài cú click!
3. **Read Replicas (Scale đọc):** Khi hệ thống có 90% truy vấn là đọc (báo cáo, tìm kiếm, xem đơn hàng), tạo thêm Read Replica để tách tải đọc ra khỏi Primary DB.
4. **Connection Pooling (`RDS Proxy` / `PgBouncer`):** PostgreSQL tạo 1 OS process cho mỗi kết nối (tốn ~5–10MB RAM/connection). Nếu bạn scale lên 20 container NestJS/Serverless, mỗi container mở 20 connections = 400 connections $\rightarrow$ **sập DB vì `too many connections`**. Dùng Connection Pooler ở giữa để gom 400 kết nối ứng dụng về 20–30 kết nối thực tới Postgres.

### 2. Managed Redis (AWS ElastiCache / Upstash)
* **Mục đích sử dụng chuẩn:** Session Whitelist (`jti`), Rate Limiting, Distributed Lock, và Cache truy vấn nặng.
* **Chính sách đẩy dữ liệu (`maxmemory-policy`):**
  * Nếu dùng Redis làm **Cache thuần**: đặt `allkeys-lru` (khi đầy RAM tự xóa key ít dùng nhất).
  * Nếu dùng Redis lưu **Session / Queue (BullMQ)**: **BẮT BUỘC đặt `noeviction`** (không tự ý xóa mất session/job của người dùng; khi RAM chạm 80% phải cảnh báo scale lên).

---

## III. VÍ DỤ MINH HỌA VÀ PHÂN TÍCH CODE (CODE EXAMPLES & ANALYSIS)

### 1. Cấu hình Connection Pool & SSL bắt buộc khi kết nối RDS PostgreSQL
```typescript
// File: src/database/database.config.ts
export const getPostgresConfig = () => ({
  type: 'postgres' as const,
  url: process.env.DATABASE_URL,
  // Bắt buộc bật SSL mã hóa đường truyền khi kết nối Managed DB trên Cloud
  ssl: process.env.NODE_ENV === 'production' ? { rejectUnauthorized: true } : false,
  extra: {
    // Giới hạn số kết nối tối đa trên mỗi instance NestJS để không làm nghẽn RDS
    max: Number(process.env.DB_POOL_MAX) || 10,
    idleTimeoutMillis: 30000,
    connectionTimeoutMillis: 5000,
  },
});
```

### 2. Chạy Database Migration an toàn trong quy trình CI/CD
* **Tuyệt đối không bật `synchronize: true`** (TypeORM) trên Production vì chỉ cần đổi tên 1 cột là dữ liệu cột cũ bị xóa sạch!
* **Quy trình chuẩn:** Chạy migration (`prisma migrate deploy` hoặc `typeorm migration:run`) như một bước độc lập trong CI/CD trước khi rollout container mới, tuân thủ nguyên tắc **Expand-and-Contract** (thêm cột mới nullable trước, deploy code mới, rồi mới xóa cột cũ ở đợt release sau).

---

## IV. LƯU Ý, CẠM BẪY VÀ QUY TẮC CỐT LÕI (PITFALLS & BEST PRACTICES)

### 1. Cạm bẫy đặt sai `maxmemory-policy` cho Redis chứa BullMQ / Session
* **Hậu quả:** Khi RAM đầy, Redis tự âm thầm xóa các job hàng đợi hoặc session đang hoạt động của người dùng $\rightarrow$ phát sinh lỗi "ma" cực kỳ khó truy vết.

### 2. Cạm bẫy quên bật Storage Autoscaling trên RDS
* **Hậu quả:** Dung lượng đĩa chạm 100% $\rightarrow$ PostgreSQL tự chuyển sang chế độ Read-Only, toàn bộ chức năng tạo đơn/đăng ký trên toàn hệ thống ngừng hoạt động.

---

## 💡 5 QUY TẮC VÀNG VỀ MANAGED DATABASES
1. **Luôn bật Automated Backup & PITR:** Bảo hiểm duy nhất chống lại lỗi con người xóa nhầm dữ liệu.
2. **Đặt Database trong Private Subnet & bật mã hóa SSL + Encryption at Rest:** Chuẩn an ninh tối thiểu cho dữ liệu người dùng.
3. **Kiểm soát chặt Connection Pool (`max` & PgBouncer/RDS Proxy):** Tránh lỗi `FATAL: sorry, too many clients already` khi auto-scale.
4. **Cấm tuyệt đối `synchronize: true` trên Production:** Mọi thay đổi schema phải đi qua Migration có version control.
5. **Tách biệt Redis Cache (`allkeys-lru`) và Redis Session/Queue (`noeviction`):** Không dùng chung một chính sách xả RAM cho 2 mục đích trái ngược nhau.
