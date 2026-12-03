## I. KHÁI QUÁT (OVERVIEW)

### 1. Tại sao Nginx là "người gác cổng" tiêu chuẩn của 80% hệ thống Web?
**Nginx** (phát âm là *Engine-X*) là một Web Server kiêm **Reverse Proxy** và **Load Balancer** hiệu năng siêu cao viết bằng C. Khác với mô hình cũ tạo 1 OS thread cho mỗi kết nối (tốn RAM và dễ sập khi gặp bài toán C10K – 10.000 kết nối đồng thời), Nginx sử dụng kiến trúc **Event-Driven, Non-Blocking I/O (Master–Worker)**:
* **1 Master Process:** Đọc cấu hình, mở cổng `80`/`443` và quản lý các Worker (giúp reload cấu hình **Zero-Downtime** mà không rớt request nào).
* **N Worker Processes** (thường bằng số nhân CPU): Mỗi Worker dùng vòng lặp sự kiện (`epoll` trên Linux) để gánh hàng nghìn kết nối đồng thời chỉ với vài MB RAM.

```mermaid
flowchart LR
    Client["Client (Web / App Android)"] -->|"HTTPS (443)"| Nginx["Nginx Edge Proxy<br/>(SSL + Gzip + Rate Limit + Cache)"]

    Nginx -->|"/assets/* (File tĩnh)"| Static["Thư mục dist/ (React SPA)<br/>Cache-Control: immutable"]
    Nginx -->|"/api/* (REST & SSE)"| Upstream["Upstream Cluster (least_conn)"]
    Nginx -->|"/socket.io/* (WebSocket)"| Upstream

    Upstream --> Node1["NestJS Container 1 (:4000)"]
    Upstream --> Node2["NestJS Container 2 (:4000)"]
```

---

## II. CHI TIẾT KỸ THUẬT (DETAILED DEEP DIVE)

### 1. Thứ tự ưu tiên matching của `location` (Cực hay bị nhầm)
Khi có nhiều khối `location` trong cùng một `server`, Nginx **không duyệt từ trên xuống dưới** cho mọi loại mà chọn theo thứ tự ưu tiên sau:
1. **`location = /path`** (Khớp chính xác tuyệt đối – ưu tiên cao nhất).
2. **`location ^~ /prefix/`** (Khớp tiền tố và **dừng kiểm tra Regex**).
3. **`location ~ \.php$`** hoặc **`~*`** (Khớp biểu thức chính quy Regex – có phân biệt / không phân biệt hoa thường, duyệt theo thứ tự từ trên xuống).
4. **`location /prefix/`** (Khớp tiền tố dài nhất – ưu tiên thấp nhất).

### 2. Serve Frontend SPA (React/Vite) chuẩn không lỗi 404 khi F5
Trong React SPA, các route như `/dashboard/orders/123` chỉ tồn tại phía Client (React Router), không có file vật lý trên đĩa. Nếu user bấm **F5**, Nginx tìm file `/dashboard/orders/123` không thấy sẽ trả về `404 Not Found`.
* **Giải pháp:** Dùng `try_files $uri $uri/ /index.html;` để fallback về `index.html`.
* **Chiến lược Cache sống còn cho Frontend:**
  * File `index.html`: **Tuyệt đối không cache** (`Cache-Control: no-cache, no-store, must-revalidate`) để mỗi lần deploy bản mới, user lập tức nhận bản cập nhật.
  * Thư mục `/assets/` (chứa file JS/CSS đã có content hash như `index-a1b2c3.js`): **Cache 1 năm** (`Cache-Control: public, max-age=31536000, immutable`).

### 3. Reverse Proxy cho REST API, WebSocket & AI Streaming (SSE)
* **Truyền ngữ cảnh thật xuống NestJS:** Luôn gắn `Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto` để Backend nhận đúng IP người dùng thật và giao thức HTTPS gốc (bắt buộc cho Cookie `Secure`).
* **WebSocket (Socket.IO):** Bắt buộc cấu hình `proxy_http_version 1.1;`, `proxy_set_header Upgrade $http_upgrade;` và `proxy_set_header Connection "upgrade";`.
* **Server-Sent Events (SSE – Streaming LLM/ChatGPT):** Mặc định Nginx **gom buffer** câu trả lời từ Backend rồi mới trả 1 cục xuống Client, làm hỏng hiệu ứng gõ chữ từng từ! Phải tắt buffer bằng **`proxy_buffering off;`** và **`proxy_cache off;`**.

### 4. Load Balancing (`upstream`) & Keepalive
* **Thuật toán chia tải:**
  * *Round-Robin (Mặc định):* Chia vòng tròn đều nhau.
  * *`least_conn` (Khuyên dùng cho API):* Đẩy request mới vào container đang có ít kết nối mở nhất (rất hiệu quả khi các API có thời gian xử lý nặng/nhẹ khác nhau).
  * *`ip_hash`:* Cố định 1 IP vào 1 server (Sticky Session — chỉ dùng khi chưa có Redis Adapter cho WebSocket).
* **Passive Health Check:** `server api1:4000 max_fails=3 fail_timeout=30s;` — nếu `api1` lỗi 3 lần liên tiếp, Nginx tự cô lập nó trong 30 giây và đẩy toàn bộ traffic sang `api2`.
* **Upstream `keepalive 32;`:** Tái sử dụng kết nối TCP giữa Nginx và NestJS, giảm độ trễ bắt tay TCP mỗi request.

### 5. Rate Limiting & Hardening bảo mật lớp biên
* Dùng `limit_req_zone` (thuật toán **Leaky Bucket**) chặn spam/brute-force ngay tại Nginx trước khi request kịp chạm vào Node.js:
  ```nginx
  # Cho phép tối đa 5 request/phút từ 1 IP vào endpoint đăng nhập
  limit_req_zone $binary_remote_addr zone=login_limit:10m rate=5r/m;
  ```
* **Ẩn phiên bản Nginx:** `server_tokens off;` để hacker không biết bạn đang chạy Nginx bản nào mà dò lỗ hổng CVE.

---

## III. VÍ DỤ MINH HỌA VÀ PHÂN TÍCH CODE (CODE EXAMPLES & ANALYSIS)

### 1. File cấu hình Nginx Production hoàn chỉnh (Fullstack SPA + NestJS Cluster + SSL + Rate Limit)
```nginx
# File: /etc/nginx/conf.d/production.conf

# 1. Vùng bộ nhớ Rate Limit (tính theo IP thật của client)
limit_req_zone $binary_remote_addr zone=api_general:10m rate=30r/s;
limit_req_zone $binary_remote_addr zone=auth_strict:10m rate=5r/m;

# 2. Cụm Backend NestJS (Load Balancing + Passive Health Check + Keepalive)
upstream nestjs_cluster {
    least_conn;
    server 127.0.0.1:4001 max_fails=3 fail_timeout=30s;
    server 127.0.0.1:4002 max_fails=3 fail_timeout=30s;
    keepalive 32;
}

# 3. Ép toàn bộ HTTP (80) chuyển hướng sang HTTPS (443)
server {
    listen 80;
    server_name app.example.com;
    return 301 https://$host$request_uri;
}

# 4. Server HTTPS chính
server {
    listen 443 ssl http2;
    server_name app.example.com;

    # Ẩn version Nginx & bật bảo mật SSL
    server_tokens off;
    ssl_certificate     /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;

    # Security Headers chuẩn OWASP
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "DENY" always;

    # Bật nén Gzip giảm ~70% dung lượng JS/CSS/JSON
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml;

    # Giới hạn dung lượng request body (Fix lỗi 413 Request Entity Too Large)
    client_max_body_size 10M;

    # --- A. Phục vụ Frontend React SPA ---
    root /var/www/frontend/dist;
    index index.html;

    # Cache cứng 1 năm cho static assets đã có hash tên file
    location ^~ /assets/ {
        expires 1y;
        add_header Cache-Control "public, max-age=31536000, immutable";
        access_log off;
    }

    # Không bao giờ cache index.html + fallback SPA routing (Fix 404 khi F5)
    location / {
        try_files $uri $uri/ /index.html;
        add_header Cache-Control "no-cache, no-store, must-revalidate";
    }

    # --- B. Bảo vệ chặt endpoint Đăng nhập chống Brute-Force ---
    location = /api/auth/login {
        limit_req zone=auth_strict burst=3 nodelay;
        limit_req_status 429;

        proxy_pass http://nestjs_cluster;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # --- C. Reverse Proxy cho toàn bộ Backend API ---
    location /api/ {
        limit_req zone=api_general burst=20 nodelay;

        proxy_pass http://nestjs_cluster;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Timeout hợp lý tránh lỗi 504 Gateway Timeout với API xử lý chậm
        proxy_connect_timeout 10s;
        proxy_read_timeout 60s;
    }

    # --- D. WebSocket (Socket.IO) ---
    location /socket.io/ {
        proxy_pass http://nestjs_cluster;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_read_timeout 86400s; # Giữ kết nối WebSocket không bị cắt sau 60s
    }

    # --- E. AI Streaming / Server-Sent Events (SSE) ---
    location /api/ai/stream {
        proxy_pass http://nestjs_cluster;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_buffering off;       # BẮT BUỘC tắt buffer để stream từng token tức thì
        proxy_cache off;
        proxy_read_timeout 300s;
    }
}
```

### 2. Bộ lệnh Vận hành & Cấp chứng chỉ SSL miễn phí (Certbot)
```bash
# 1. Cấp SSL miễn phí từ Let's Encrypt và tự động gia hạn mỗi 90 ngày
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d app.example.com
sudo certbot renew --dry-run

# 2. LUÔN kiểm tra cú pháp trước khi áp dụng (tránh làm sập web toàn hệ thống!)
sudo nginx -t

# 3. Reload cấu hình KHÔNG GIÁN ĐOẠN (Zero-Downtime, không dùng restart nếu không cần)
sudo nginx -s reload

# 4. Xem log lỗi trực tiếp khi debug 502 / 504 / 413
sudo tail -f /var/log/nginx/error.log
```

---

## IV. LƯU Ý, CẠM BẪY VÀ QUY TẮC CỐT LÕI (PITFALLS & BEST PRACTICES)

### 1. Cạm bẫy dấu `/` ở cuối `proxy_pass` (Mất đường dẫn `/api/`)
Đây là lỗi kinh điển khiến 90% người mới cấu hình Nginx bị `404` từ Backend:
* `proxy_pass http://nestjs_cluster;` (**KHÔNG có `/` ở cuối**): Request `/api/users` được chuyển sang Backend là **`/api/users`** (giữ nguyên prefix).
* `proxy_pass http://nestjs_cluster/;` (**CÓ `/` ở cuối**): Request `/api/users` bị cắt bỏ `/api/` và chuyển sang Backend thành **`/users`**.

### 2. Cạm bẫy `413 Request Entity Too Large` & `504 Gateway Timeout`
* Mặc định Nginx chỉ cho phép body tối đa **1MB** (`client_max_body_size 1m;`) $\rightarrow$ upload file hoặc gửi payload JSON lớn sẽ ăn ngay lỗi `413`.
* Mặc định `proxy_read_timeout` là **60 giây** $\rightarrow$ các API xuất báo cáo lớn hoặc WebSocket không cấu hình timeout riêng sẽ bị Nginx ngắt ngang với lỗi `504 Gateway Timeout`.

### 3. Cạm bẫy bị mất toàn bộ `add_header` khi thêm 1 dòng `add_header` trong `location`
* Trong Nginx, nếu bạn đã khai báo các Security Headers ở cấp `server`, nhưng bên trong một `location` bạn viết thêm `add_header Cache-Control ...;`, thì **toàn bộ `add_header` của cấp `server` sẽ KHÔNG được kế thừa vào `location` đó**! Cần lưu ý đưa security headers chung vào file snippet rồi `include` lại khi cần.

---

## 💡 5 QUY TẮC VÀNG VỀ NGINX PRODUCTION
1. **Luôn chạy `nginx -t` trước khi `nginx -s reload`:** Không bao giờ reload mù cấu hình mới trên Production.
2. **Tách biệt chiến lược Cache Frontend:** `index.html` luôn `no-cache`, còn `/assets/*` (có hash) đặt `immutable` 1 năm.
3. **Đặt Rate Limit tại Nginx cho các route nhạy cảm (`/login`, `/otp`, `/register`):** Chặn spam ở tầng C siêu nhẹ trước khi chạm vào ứng dụng Node.js/NestJS.
4. **Tắt `proxy_buffering off` cho SSE và kéo dài `proxy_read_timeout` cho WebSocket:** Đảm bảo luồng thời gian thực và AI Streaming hoạt động mượt mà.
5. **Chú ý tuyệt đối dấu `/` ở cuối `proxy_pass` và truyền đủ `X-Forwarded-Proto`:** Tránh lỗi mất prefix API và lỗi Cookie `Secure` sau Reverse Proxy.
