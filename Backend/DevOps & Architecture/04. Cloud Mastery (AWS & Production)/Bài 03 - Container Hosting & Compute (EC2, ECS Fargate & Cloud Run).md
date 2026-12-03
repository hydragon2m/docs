## I. KHÁI QUÁT (OVERVIEW)

### 1. Đưa Docker Image lên Cloud chạy ở đâu cho hợp lý?
Sau khi bạn đã đóng gói ứng dụng Next.js và NestJS thành Docker Image, câu hỏi thực tế nhất là: **Nên chọn EC2 (VPS), AWS ECS Fargate, Google Cloud Run hay Kubernetes (EKS)?**

Chọn sai dịch vụ Compute sẽ khiến bạn hoặc mất quá nhiều công sức vận hành (quản trị máy ảo, tự vá lỗi bảo mật Linux), hoặc tốn chi phí gấp 5 lần nhu cầu thực tế.

```mermaid
flowchart TD
    Stage{"Quy mô & Giai đoạn dự án"} --> Small["MVP / Side Project / Budget nhỏ"]
    Stage --> Mid["Startup / Team 3-20 dev (Chuẩn Middle)"]
    Stage --> Large["Enterprise / Hàng trăm Microservices"]

    Small --> VPS["EC2 / VPS + Docker Compose + Nginx<br/>(Rẻ nhất, tự quản lý OS)"]
    Mid --> Managed["AWS ECS Fargate / Google Cloud Run<br/>(Không cần quản lý Server, Auto-scale, Zero-downtime)"]
    Large --> K8s["Kubernetes (EKS / GKE)<br/>(Linh hoạt tối đa, cần team DevOps riêng)"]
```

---

## II. CHI TIẾT KỸ THUẬT (DETAILED DEEP DIVE)

### 1. So sánh 4 lựa chọn Compute phổ biến nhất trên Production

| Tiêu chí | EC2 / VPS (Ubuntu + Docker) | AWS ECS Fargate | Google Cloud Run | Kubernetes (EKS/GKE) |
| :--- | :--- | :--- | :--- | :--- |
| **Quản trị máy chủ (OS)** | Tự cài Nginx, SSL, vá lỗi Linux | **Serverless Container** (AWS lo) | **Serverless Container** (GCP lo) | Quản trị Node/Cluster phức tạp |
| **Auto-Scaling** | Thủ công hoặc Auto Scaling Group phức tạp | Tự động scale theo CPU/RAM | **Scale-to-Zero** (không traffic = 0 đồng) | Cực mạnh (HPA/KEDA) |
| **Zero-Downtime Deploy** | Phải tự cấu hình Blue/Green | **Tích hợp sẵn** (Rolling Update + Health Check) | **Tích hợp sẵn** (Traffic splitting 10%/90%) | Tích hợp sẵn |
| **Phù hợp nhất với** | Dự án nhỏ, chi phí tối thiểu (\$5–\$20/tháng) | Hệ thống AWS Production quy mô vừa & lớn | API stateless, Next.js SSR, Webhook | Hệ thống Microservices quy mô rất lớn |

### 2. Cơ chế Zero-Downtime Deployment & Health Check
Khi bạn đẩy bản Docker Image mới lên **ECS Fargate** hoặc **Cloud Run**:
1. Cloud khởi chạy Container phiên bản `v2` song song với `v1`.
2. Load Balancer liên tục gọi endpoint **`GET /health`** của `v2`.
3. Chỉ khi `v2` trả về `200 OK` (đã kết nối xong PostgreSQL & Redis), Load Balancer mới chuyển traffic sang `v2`.
4. Cloud gửi tín hiệu **`SIGTERM`** cho `v1` $\rightarrow$ `v1` ngừng nhận request mới, xử lý nốt các request đang dở (**Graceful Shutdown**) rồi mới tắt hẳn.

---

## III. VÍ DỤ MINH HỌA VÀ PHÂN TÍCH CODE (CODE EXAMPLES & ANALYSIS)

### 1. Thiết lập Health Check & Graceful Shutdown chuẩn Cloud trong NestJS
```typescript
// File: src/main.ts
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  // Bắt buộc bật Shutdown Hooks để nhận tín hiệu SIGTERM từ ECS/Cloud Run/Docker
  // Giúp hoàn tất các HTTP request đang chạy và đóng kết nối DB/Redis an toàn
  app.enableShutdownHooks();

  const port = process.env.PORT || 4000;
  // Lắng nghe trên '0.0.0.0' (KHÔNG để '127.0.0.1' trong Container!)
  await app.listen(port, '0.0.0.0');
}
bootstrap();
```

```typescript
// File: src/health/health.controller.ts
import { Controller, Get } from '@nestjs/common';

@Controller('health')
export class HealthController {
  @Get()
  check() {
    // Load Balancer / ECS gọi endpoint này mỗi 30 giây để kiểm tra container còn sống
    return { status: 'ok', timestamp: new Date().toISOString() };
  }
}
```

### 2. Deploy Container tức thì lên Google Cloud Run (1 lệnh)
```bash
# Build image và deploy kèm HTTPS tự động + Auto-scaling
gcloud run deploy nestjs-api \
  --source . \
  --region asia-southeast1 \
  --port 4000 \
  --min-instances 1 \
  --max-instances 10 \
  --memory 512Mi \
  --allow-unauthenticated
```

---

## IV. LƯU Ý, CẠM BẪY VÀ QUY TẮC CỐT LÕI (PITFALLS & BEST PRACTICES)

### 1. Cạm bẫy quên `enableShutdownHooks()` gây rớt request lúc Deploy
* **Vấn đề:** Khi ECS/Cloud Run tắt container `v1`, nếu NestJS không bắt `SIGTERM`, container bị ngắt ngang giữa chừng $\rightarrow$ người dùng đang thanh toán hoặc lưu đơn hàng nhận lỗi `502 Bad Gateway`.

### 2. Cạm bẫy "Cold Start" trên Cloud Run khi `min-instances = 0`
* **Vấn đề:** Khi không có traffic, Cloud Run tắt hết container về `0`. Người dùng đầu tiên truy cập sau đó phải chờ 2–4 giây để container NestJS khởi động lại.
* ✅ *Best practice:* Với Production API quan trọng, luôn đặt `min-instances = 1` (chi phí rất nhỏ nhưng loại bỏ hoàn toàn Cold Start).

---

## 💡 5 QUY TẮC VÀNG VỀ CONTAINER HOSTING
1. **Đừng vội dùng Kubernetes nếu team chưa có DevOps chuyên trách:** ECS Fargate hoặc Cloud Run giải quyết 95% nhu cầu Production với 1/10 công sức vận hành.
2. **Luôn viết endpoint `/health` nhẹ và chính xác:** Tách biệt Liveness (app còn sống) và Readiness (đã sẵn sàng nhận traffic).
3. **Bật `app.enableShutdownHooks()` cho mọi app Node.js/NestJS:** Đảm bảo Zero-Downtime Deployment thực sự.
4. **Luôn gắn tag phiên bản Docker theo Git Commit SHA (`v1.0.0-a1b2c3d`):** Không dùng tag `:latest` trên Production để có thể Rollback về đúng bản cũ trong 10 giây nếu gặp lỗi.
5. **Tách riêng Container Registry (ECR / Artifact Registry):** Lưu trữ image riêng tư an toàn, tự động quét lỗ hổng bảo mật image.
