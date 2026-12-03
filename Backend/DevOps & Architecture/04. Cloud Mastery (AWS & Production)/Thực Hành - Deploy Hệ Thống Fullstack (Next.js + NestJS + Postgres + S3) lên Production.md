Bài thực hành tổng hợp này giúp bạn kết nối trọn vẹn toàn bộ kiến thức **Frontend (Next.js) + Mobile (React Native Android) + Backend (NestJS) + Database (PostgreSQL & Redis) + Cloud** để đưa một hệ thống chạy thật trên Internet với tên miền HTTPS, upload ảnh Presigned URL và CI/CD tự động.

---

## I. KIẾN TRÚC TRIỂN KHAI PRODUCTION (TỐI ƯU CHI PHÍ CHO CÁ NHÂN / STARTUP)

```mermaid
flowchart TD
    User["Web Browser / App Android (.apk)"] --> CF["Cloudflare DNS + SSL/TLS + WAF"]

    CF -->|"app.yourdomain.com"| Web["Next.js Web<br/>(Vercel hoặc Cloud Run)"]
    CF -->|"api.yourdomain.com"| API["NestJS API Container<br/>(Cloud Run / ECS Fargate / EC2 + Nginx)"]
    CF -->|"cdn.yourdomain.com"| CDN["CloudFront / Cloudflare R2<br/>(Ảnh / Media tĩnh)"]

    API --> DB[("Managed PostgreSQL<br/>(AWS RDS / Neon / Supabase)")]
    API --> Redis[("Managed Redis<br/>(ElastiCache / Upstash)")]
    User -.->|"PUT Presigned URL trực tiếp"| CDN
    API -.->|"Log lỗi & Performance"| Sentry["Sentry Observability"]
```

---

## II. 6 BƯỚC TRIỂN KHAI END-TO-END

### Bước 1: Chuẩn bị Domain & Bảo mật tài khoản Cloud
1. Thiết lập **AWS Budget Alert** (\$5 hoặc \$10/tháng) hoặc dùng gói miễn phí an toàn (Cloudflare R2 + Vercel + Neon Postgres + Upstash Redis + Google Cloud Run / EC2 Free Tier).
2. Trỏ DNS trên **Cloudflare** theo cấu trúc chung Root Domain (giúp `HttpOnly Cookie` với `SameSite=Lax` chạy mượt giữa Web và API):
   * `app.yourdomain.com` $\rightarrow$ Frontend Next.js
   * `api.yourdomain.com` $\rightarrow$ Backend NestJS
   * `cdn.yourdomain.com` $\rightarrow$ Object Storage (S3/R2)

### Bước 2: Đóng gói Backend NestJS chuẩn Production (`Dockerfile` Multi-stage)
```dockerfile
# Stage 1: Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production Image siêu nhẹ (chạy bằng user non-root)
FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/package*.json ./
RUN npm ci --omit=dev
COPY --from=builder /app/dist ./dist
USER node
EXPOSE 4000
CMD ["node", "dist/main.js"]
```

### Bước 3: Kiểm tra 4 cấu hình sống còn trước khi chạy thật
* **Trust Proxy:** Bật `app.set('trust proxy', 1)` trong NestJS `main.ts`.
* **CORS & Cookie:**
  * `origin: ['https://app.yourdomain.com']`, `credentials: true`.
  * Cookie đặt `httpOnly: true`, `secure: true`, `sameSite: 'lax'`, `domain: '.yourdomain.com'`.
* **Health Check & Graceful Shutdown:** Có `GET /health` và bật `app.enableShutdownHooks()`.
* **Database:** Đã tắt `synchronize: true`, bật `ssl: true`, chạy Migration trước khi mở traffic.

### Bước 4: Cấu hình Upload Ảnh bằng Presigned URL (S3 / Cloudflare R2)
1. Tạo Private Bucket (tắt Public Access).
2. Cấu hình CORS Policy cho phép `PUT` từ `https://app.yourdomain.com`.
3. Kiểm thử upload ảnh từ cả Web Next.js lẫn App Android React Native (chụp ảnh hóa đơn $\rightarrow$ xin Presigned URL $\rightarrow$ `PUT` thẳng lên S3/R2 $\rightarrow$ hiển thị ảnh qua `https://cdn.yourdomain.com/...`).

### Bước 5: Tự động hóa Deploy bằng GitHub Actions
* Mỗi khi merge PR vào nhánh `main`:
  1. Chạy `typecheck`, `lint`, `test` (Vitest).
  2. Build Docker image tag theo `${{ github.sha }}` và push lên Container Registry.
  3. Chạy DB Migration an toàn.
  4. Rolling deploy bản mới $\rightarrow$ kiểm tra `GET https://api.yourdomain.com/health` trả `200 OK`.

### Bước 6: Kiểm thử thực tế trên Production (Smoke Test)
* [ ] Đăng nhập trên `https://app.yourdomain.com` $\rightarrow$ Mở DevTools kiểm tra Cookie có đủ 3 cờ `HttpOnly ✓`, `Secure ✓`, `SameSite=Lax`.
* [ ] Mở App Android `.apk` kết nối tới `https://api.yourdomain.com` $\rightarrow$ Đăng nhập, chụp ảnh upload lên S3/R2 và nhận được Push Notification FCM.
* [ ] Cố tình tạo 1 lỗi runtime $\rightarrow$ Xác nhận Sentry gửi thông báo lỗi kèm đúng dòng code TypeScript (Source Map).
* [ ] Chạy **SSL Labs** / **Lighthouse** trên domain thật $\rightarrow$ Điểm Performance & Best Practices đạt $\ge 90$.
