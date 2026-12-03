## I. KHÁI QUÁT (OVERVIEW)

### 1. Tại sao hệ thống lớn không bao giờ "click tay" tạo hạ tầng trên AWS Console?
Khi dự án nhỏ, bạn có thể vào giao diện web AWS bấm tay tạo VPC, S3, RDS, Security Group. Nhưng khi cần dựng lại y hệt môi trường Staging, Production, hoặc khôi phục sau thảm họa:
* Không ai nhớ nổi hôm trước đã tick ô nào, mở cổng nào (**Configuration Drift**).
* **Infrastructure as Code (IaC – Terraform)** biến toàn bộ hạ tầng Cloud thành **mã nguồn nằm trong Git** — có thể review qua Pull Request, chạy `terraform plan` xem trước thay đổi, và dựng lại toàn bộ hạ tầng trong vài phút.
* **Kubernetes (K8s)** là hệ thống điều phối (Orchestrator) tự động quản lý, tự hồi phục (Self-healing) và auto-scale hàng trăm đến hàng nghìn Docker Container trên nhiều máy chủ vật lý.

```mermaid
flowchart LR
    Code["Terraform Code (.tf trong Git)"] -->|"terraform apply"| Cloud["Hạ tầng Cloud (VPC, RDS, S3, EKS)"]
    subgraph K8s["Kubernetes Cluster"]
        Ingress["Ingress Controller (Nginx/ALB)"] --> Svc["Service (Internal Load Balancer)"]
        Svc --> Pod1["Pod 1 (NestJS Container)"]
        Svc --> Pod2["Pod 2 (NestJS Container)"]
        HPA["HPA (Auto-Scaler theo CPU/RAM)"] -.->|"Tự tăng giảm số Pod"| Pod2
    end
    Cloud --> K8s
```

---

## II. CHI TIẾT KỸ THUẬT (DETAILED DEEP DIVE)

### 1. 4 khái niệm cốt lõi của Terraform
1. **Declarative HCL (HashiCorp Configuration Language):** Bạn chỉ khai báo **trạng thái mong muốn** (ví dụ: *"Tôi muốn 1 S3 Bucket ở chế độ Private"*), Terraform tự tính toán cần tạo mới, sửa hay xóa gì.
2. **State File (`terraform.tfstate`):** Tệp ghi nhớ trạng thái thực tế hạ tầng hiện tại. **Quy tắc Production:** Không bao giờ lưu file state trên máy cá nhân hay commit lên Git; phải lưu trên **Remote Backend (AWS S3 + State Locking)** để cả team dùng chung mà không ghi đè nhau.
3. **Quy trình 3 bước chuẩn:**
   * `terraform init`: Tải provider (AWS, GCP, Cloudflare).
   * `terraform plan`: Chạy thử (Dry-run) in ra chi tiết tài nguyên nào sẽ thêm/sửa/xóa (`+`, `~`, `-`) **trước khi chạm vào Cloud thật**.
   * `terraform apply`: Thực thi thay đổi lên Cloud.

### 2. 5 đối tượng (Objects) cốt lõi của Kubernetes mà Dev cần biết
1. **Pod:** Đơn vị nhỏ nhất trong K8s, bọc 1 (hoặc vài) Docker Container chạy chung mạng. Pod là tạm thời — có thể chết và được thay thế bất kỳ lúc nào.
2. **Deployment:** Quản lý số lượng bản sao (`replicas: 3`) của Pod, đảm nhiệm **Rolling Update** (deploy không gián đoạn) và **Rollback** nhanh chóng.
3. **Service:** Cung cấp một địa chỉ IP/DNS nội bộ cố định để các thành phần khác gọi vào nhóm Pod (vì IP của từng Pod liên tục thay đổi khi Pod tái tạo).
4. **Ingress:** Cổng tiếp nhận traffic HTTP/HTTPS từ bên ngoài (tương tự Nginx Reverse Proxy) và định tuyến theo domain/path vào đúng Service nội bộ.
5. **ConfigMap & Secret + HPA:** `ConfigMap`/`Secret` bơm biến môi trường vào Pod; **HPA (Horizontal Pod Autoscaler)** tự động tăng số lượng Pod khi CPU/RAM vượt ngưỡng (ví dụ > 70%).

---

## III. VÍ DỤ MINH HỌA VÀ PHÂN TÍCH CODE (CODE EXAMPLES & ANALYSIS)

### 1. Khai báo một S3 Bucket Private bằng Terraform (`infra/s3.tf`)
```hcl
resource "aws_s3_bucket" "media" {
  bucket = "my-app-prod-media-bucket"
}

# Khóa tuyệt đối Public Access bằng code (không lo bấm nhầm trên giao diện)
resource "aws_s3_bucket_public_access_block" "media_block" {
  bucket                  = aws_s3_bucket.media.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

### 2. File Kubernetes Deployment chuẩn cho NestJS (`k8s/api-deployment.yaml`)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nestjs-api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nestjs-api
  template:
    metadata:
      labels:
        app: nestjs-api
    spec:
      containers:
        - name: api
          image: my-registry/nestjs-api:v1.2.0
          ports:
            - containerPort: 4000
          resources:
            requests: { cpu: "250m", memory: "256Mi" }
            limits:   { cpu: "500m", memory: "512Mi" }
          # Readiness Probe: Chỉ mở traffic khi app đã kết nối xong DB/Redis
          readinessProbe:
            httpGet: { path: /health, port: 4000 }
            initialDelaySeconds: 10
            periodSeconds: 10
          # Liveness Probe: Nếu app bị treo -> K8s tự động khởi động lại Pod
          livenessProbe:
            httpGet: { path: /health, port: 4000 }
            initialDelaySeconds: 30
            periodSeconds: 20
```

---

## IV. LƯU Ý, CẠM BẪY VÀ QUY TẮC CỐT LÕI (PITFALLS & BEST PRACTICES)

### 1. Cạm bẫy quên khai báo `resources.requests` & `limits` trong K8s
* **Hậu quả:** 1 container Node.js bị memory leak có thể ăn hết 100% RAM của cả Node máy chủ vật lý, kéo sập luôn toàn bộ các service khác đang chạy cùng máy!

### 2. Cạm bẫy chạy `terraform destroy` nhầm môi trường Production
* ✅ *Best practice:* Luôn gắn `lifecycle { prevent_destroy = true }` cho các tài nguyên chứa dữ liệu sống còn như **RDS Database** và **S3 Bucket**.

---

## 💡 5 QUY TẮC VÀNG VỀ TERRAFORM & KUBERNETES
1. **Chỉ dùng Kubernetes khi quy mô thực sự cần:** Với team nhỏ/vừa, ECS Fargate hoặc Cloud Run tiết kiệm rất nhiều công sức vận hành.
2. **Luôn lưu `terraform.tfstate` trên Remote Backend (S3) có Locking:** Không bao giờ commit file state lên Git.
3. **Bật `prevent_destroy = true` cho Database & Storage trong Terraform.**
4. **Khai báo đầy đủ `readinessProbe`, `livenessProbe` và `resources` (CPU/RAM limits) cho mọi Pod K8s.**
5. **Review `terraform plan` kỹ trên Pull Request trước khi `apply`:** Đọc kỹ mọi dòng có dấu `-` (destroy) màu đỏ.
