## I. KHÁI QUÁT (OVERVIEW)

### 1. Tại sao Networking là rào cản lớn nhất khi đưa app lên Cloud?
Khi chạy ở máy cá nhân (`localhost:3000`, `localhost:4000`), mọi thứ đều thông suốt. Nhưng ngay khi đưa lên Cloud (AWS/GCP), 80% sự cố đầu tiên đều đến từ mạng: *không kết nối được Database, lỗi CORS/Cookie trên domain thật, timeout Load Balancer, hay để lộ cổng 5432 PostgreSQL ra ngoài Internet bị bot quét tấn công*.

Hiểu rõ **VPC**, **Public vs Private Subnet**, **Security Group**, **DNS** và **Reverse Proxy / Load Balancer** là nền tảng để triển khai hệ thống an toàn chuẩn Production.

```mermaid
flowchart TD
    User["Người dùng (Web / App Android)"] -->|"HTTPS (443)"| DNS["DNS + WAF (Cloudflare / Route53)"]
    DNS --> ALB["Application Load Balancer / Nginx<br/>(Public Subnet - Terminates SSL/TLS)"]

    subgraph VPC["VPC (Mạng riêng ảo trên Cloud)"]
        subgraph PubSub["Public Subnet"]
            ALB
            NAT["NAT Gateway"]
        end
        subgraph PrivSub["Private Subnet (Không có IP Public)"]
            API["NestJS API Containers (Port 4000)"]
            DB[("RDS PostgreSQL (Port 5432)")]
            Redis[("ElastiCache Redis (Port 6379)")]
        end
    end

    ALB -->|"HTTP nội bộ"| API
    API --> DB
    API --> Redis
    API -.->|"Gọi API ngoài (FCM, Stripe...)"| NAT
```

---

## II. CHI TIẾT KỸ THUẬT (DETAILED DEEP DIVE)

### 1. VPC, Public Subnet và Private Subnet
* **VPC (Virtual Private Cloud):** Một mạng LAN riêng biệt hoàn toàn của bạn trên Cloud (ví dụ dải IP `10.0.0.0/16`).
* **Public Subnet:** Có đường dẫn trực tiếp ra **Internet Gateway (IGW)** và được cấp Public IP. **Chỉ đặt** những thành phần buộc phải đón traffic từ ngoài vào: Load Balancer (ALB), Reverse Proxy (Nginx), NAT Gateway.
* **Private Subnet:** **Không có Public IP**, thế giới bên ngoài không thể ping hay truy cập trực tiếp. **Đặt toàn bộ** Backend API, Database (PostgreSQL) và Redis vào đây. Khi Backend cần gọi ra ngoài (gửi FCM, gọi OpenAI/Stripe), traffic đi ra 1 chiều qua **NAT Gateway**.

### 2. Security Groups (Tường lửa tầng dịch vụ)
Security Group hoạt động theo nguyên tắc **Stateful Whitelist** (mặc định chặn tất cả chiều vào – Inbound, chỉ mở đúng cổng và đúng nguồn):
* **SG của Load Balancer:** Chỉ mở Inbound cổng `80` (redirect sang 443) và `443` (HTTPS) từ `0.0.0.0/0`.
* **SG của Backend API:** **Không mở `0.0.0.0/0`!** Chỉ mở cổng `4000` cho duy nhất **SG của Load Balancer**.
* **SG của Database (PostgreSQL):** Chỉ mở cổng `5432` cho duy nhất **SG của Backend API**.

### 3. SSL/TLS Termination & Reverse Proxy (Nginx / ALB)
* Thay vì cấu hình chứng chỉ SSL phức tạp bên trong từng container Node.js/NestJS, ta thực hiện **SSL Termination** ngay tại **ALB (AWS Certificate Manager)** hoặc **Nginx (Let's Encrypt)** / **Cloudflare**.
* **Lưu ý sống còn cho Cookie `Secure` + `SameSite`:** Khi đứng sau Nginx/ALB, NestJS nhận request nội bộ là HTTP nên sẽ tưởng kết nối không an toàn. Phải bật `app.set('trust proxy', 1)` (Express) và truyền header `X-Forwarded-Proto: https` từ Proxy xuống!

---

## III. VÍ DỤ MINH HỌA VÀ PHÂN TÍCH CODE (CODE EXAMPLES & ANALYSIS)

### 1. Cấu hình Nginx Reverse Proxy chuẩn Production cho Web + API
```nginx
# File: /etc/nginx/sites-available/app.conf
server {
    listen 80;
    server_name api.example.com;
    return 301 https://$host$request_uri; # Ép toàn bộ HTTP sang HTTPS
}

server {
    listen 443 ssl http2;
    server_name api.example.com;

    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

    # Giới hạn dung lượng body chống tấn công tràn RAM
    client_max_body_size 10M;

    location / {
        proxy_pass http://127.0.0.1:4000;
        proxy_http_version 1.1;

        # Bắt buộc cho WebSocket / Socket.IO
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        # Giữ nguyên IP thật & giao thức HTTPS gốc cho NestJS (Cookie Secure + Rate Limit)
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 2. Bật `trust proxy` trong NestJS (`src/main.ts`)
```typescript
const app = await NestFactory.create<NestExpressApplication>(AppModule);
// Bắt buộc khi chạy sau ALB / Nginx / Cloudflare để nhận đúng IP thật và HTTPS Cookie
app.set('trust proxy', 1);
```

---

## IV. LƯU Ý, CẠM BẪY VÀ QUY TẮC CỐT LÕI (PITFALLS & BEST PRACTICES)

### 1. Cạm bẫy mở cổng 5432 / 6379 / 22 ra `0.0.0.0/0`
* **Hậu quả:** Chỉ trong vòng 10 phút sau khi mở cổng Redis/PostgreSQL ra Internet công cộng, các bot tự động sẽ dò mật khẩu hoặc mã hóa đòi tiền chuộc dữ liệu.
* ✅ *Best practice:* Để DB trong Private Subnet. Khi lập trình viên cần truy cập DB để debug, dùng **SSH Tunnel** hoặc **AWS SSM Session Manager** (không cần mở cổng 22 SSH ra ngoài).

### 2. Cạm bẫy mất Cookie `HttpOnly` do đặt sai Domain giữa Web và API
* **Giải pháp chuẩn Production:** Luôn đặt Web và API chung một **Root Domain** (ví dụ: `app.example.com` và `api.example.com`) để Cookie dùng `SameSite=Lax` hoạt động mượt mà trên mọi trình duyệt (kể cả Safari chặn Third-Party Cookie).

---

## 💡 5 QUY TẮC VÀNG VỀ CLOUD NETWORKING
1. **Không bao giờ đặt Database/Redis trong Public Subnet:** Cô lập hoàn toàn trong Private Subnet.
2. **Mở Security Group theo chuỗi (SG-to-SG):** ALB $\rightarrow$ API $\rightarrow$ DB, không mở theo dải IP rộng `0.0.0.0/0`.
3. **Bật `trust proxy` trên Backend:** Đảm bảo Rate Limit đọc đúng IP người dùng thật và Cookie `Secure` hoạt động chính xác sau Load Balancer.
4. **Dùng chung Root Domain cho Frontend & Backend:** Tối ưu bảo mật Cookie `SameSite=Lax` và tránh lỗi Cross-Site trên iOS Safari.
5. **Bật HTTPS bắt buộc (HSTS) + Cloudflare WAF:** Miễn phí chống DDoS cơ bản và bảo vệ đường truyền toàn diện.
