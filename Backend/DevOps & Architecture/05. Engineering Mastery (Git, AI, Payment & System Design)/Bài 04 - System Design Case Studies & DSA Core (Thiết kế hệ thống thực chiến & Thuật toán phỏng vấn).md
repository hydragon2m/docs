## I. KHÁI QUÁT (OVERVIEW)

### 1. Cách vượt qua vòng phỏng vấn System Design & Thuật toán ở mức Middle $\rightarrow$ Senior
Khi đi phỏng vấn Middle/Senior, người phỏng vấn không mong bạn thuộc lòng một sơ đồ có sẵn. Họ đánh giá **cách bạn phân rã vấn đề, ước lượng tải và giải thích Trade-off (được gì – mất gì)** cho từng quyết định thiết kế.

Khung trả lời System Design chuẩn 4 bước (gói gọn trong 35–45 phút):
1. **Làm rõ yêu cầu (5 phút):** Tính năng cốt lõi (Functional), quy mô tải & độ trễ (Non-Functional: DAU, QPS, Read-heavy hay Write-heavy?).
2. **Thiết kế tổng thể (High-Level Design – 10 phút):** Vẽ Client $\rightarrow$ CDN/Nginx $\rightarrow$ API $\rightarrow$ Cache/DB/Queue.
3. **Đào sâu điểm nghẽn (Deep Dive – 15 phút):** Xử lý Race Condition, Bottleneck, Single Point of Failure, Caching Invalidation.
4. **Trade-off & Vận hành (5 phút):** Chi phí, Monitoring, Rollback, phương án nâng cấp sau này.

---

## II. 3 CASE STUDY SYSTEM DESIGN KINH ĐIỂN (GHÉP TOÀN BỘ KIẾN THỨC ĐÃ HỌC)

### Case Study 1: Hệ thống Flash Sale (100 sản phẩm, 50.000 người bấm mua cùng giây)
* **Điểm nghẽn chí mạng:** Nếu 50.000 request chọc thẳng xuống PostgreSQL (`UPDATE products SET stock = stock - 1`) $\rightarrow$ Lock Contention làm **chết đứng Database** và dễ gây **Overselling** (bán âm kho `-15`).
* **Kiến trúc giải quyết chuẩn Production:**
  1. **Tầng Biên (CDN + Rate Limit):** Trang chi tiết Flash Sale cache tĩnh trên CDN; Nginx chặn bot spam theo IP/User.
  2. **Tầng Chống quá tải (Redis Atomic Lua Script):** Nạp tồn kho Flash Sale (`stock = 100`) vào Redis. Mỗi request mua hàng chạy 1 **Lua Script nguyên tử** (`IF stock > 0 THEN DECR stock ELSE RETURN 0`). Redis xử lý 100.000 ops/giây trong RAM $\rightarrow$ 49.900 request thừa bị từ chối trong < 1ms, **không chạm vào DB**.
  3. **Tầng Ghi bền vững (Queue + DB):** Chỉ đúng 100 người giữ suất thành công mới được đẩy vào **Queue (SQS/RabbitMQ)** để Worker tạo đơn hàng trong PostgreSQL (kèm **Idempotency** chống trùng lặp và **TTL 10 phút** hoàn kho nếu không thanh toán).

```mermaid
flowchart LR
    Users["50.000 Users bấm Mua"] --> Nginx["Nginx Rate Limit"]
    Nginx --> API["Order API"]
    API -->|"Lua Script: Check & DECR Atomic"| Redis[("Redis RAM<br/>(Chỉ cho qua đúng 100 người)")]
    Redis -->|"100 suất hợp lệ"| Queue["SQS / RabbitMQ"]
    Queue --> Worker["Order Worker (Idempotent)"]
    Worker --> PG[("PostgreSQL (Tạo đơn + Thanh toán)")]
```

---

### Case Study 2: Hệ thống Chat Real-time đa thiết bị (Web + Android)
* **Thách thức:** Người dùng A nối WebSocket vào Server 1, người dùng B nối vào Server 2. Làm sao tin nhắn từ A bay tới B tức thì, không mất tin khi mất mạng và đẩy Push Notification khi B tắt app?
* **Kiến trúc giải quyết:**
  1. **WebSocket Cluster + Redis Pub/Sub:** Các server Socket.IO/WS kết nối chung qua **Redis Pub/Sub Adapter** để định tuyến tin nhắn giữa các node khác nhau.
  2. **Lưu trữ & Thứ tự tin nhắn:** Lưu tin nhắn vào PostgreSQL/MongoDB dùng **UUIDv7** (tăng dần theo thời gian) kết hợp **Cursor Pagination** (tuyệt đối không dùng `OFFSET` vì chậm khi lịch sử dài).
  3. **Online Presence & Push Fallback:** Lưu trạng thái online trên Redis có TTL (Heartbeat 30s). Nếu B offline $\rightarrow$ đẩy job vào Queue gọi **FCM Push Notification** xuống điện thoại Android của B.
  4. **Client Optimistic UI (Mobile/Web):** Khi A gửi tin, hiển thị ngay tin nhắn với `clientTempId` ở trạng thái *"Đang gửi"*; lưu cục bộ SQLite/IndexedDB để tự gửi lại khi có mạng.

---

### Case Study 3: Thiết kế Newsfeed / Danh sách E-Commerce tốc độ cao
* **Pagination:** Dùng **Cursor-Based Pagination** (`WHERE id < last_seen_id ORDER BY id DESC LIMIT 20`) thay vì `OFFSET` để đạt độ phức tạp $O(\log N)$ ổn định dù đang ở trang thứ 10.000.
* **Caching đa tầng:** Browser/TanStack Query (`staleTime`) $\rightarrow$ CDN Edge Cache (ảnh/HTML tĩnh) $\rightarrow$ Redis Cache-Aside (dữ liệu nóng) $\rightarrow$ PostgreSQL Read Replica.
* **Chống Cache Stampede (Thundering Herd):** Khi 1 key cực nóng hết hạn và 1.000 request ập vào cùng lúc, dùng **Redis Distributed Lock** (chỉ cho 1 request đi query DB nạp lại cache, 999 request kia chờ vài chục mili-giây đọc từ cache mới).

---

## III. 6 DẠNG THUẬT TOÁN (DSA) CỐT LÕI CHO PHỎNG VẤN MIDDLE PRODUCT

Nếu bạn ứng tuyển công ty Product lớn (Shopee, Grab, VNG, MoMo, Zalo...), không cần cày 500 bài LeetCode Hard — chỉ cần nắm chắc **6 mẫu tư duy (Patterns)** phủ 85% đề phỏng vấn thực tế:

| STT | Mẫu thuật toán (Pattern) | Dấu hiệu nhận biết đề bài | Độ phức tạp mục tiêu | Ứng dụng thực tế trong FE/BE |
| :---: | :--- | :--- | :---: | :--- |
| 1 | **HashMap / Set** | Tìm cặp phần tử, đếm tần suất, kiểm tra trùng lặp (`Two Sum`, `Group Anagrams`) | $O(N)$ | Chuẩn hóa State (Normalized Store), Deduplicate mảng |
| 2 | **Two Pointers** | Mảng đã sắp xếp, tìm cặp tổng, kiểm tra đối xứng, xóa trùng tại chỗ | $O(N)$ | Merge danh sách đã sort, xử lý range/selection |
| 3 | **Sliding Window** | Chuỗi con / mảng con liên tiếp dài nhất hoặc ngắn nhất thỏa điều kiện | $O(N)$ | **Rate Limiter Sliding Window**, Virtual Scroll tính cửa sổ hiển thị |
| 4 | **Stack / Monotonic Stack** | Kiểm tra ngoặc hợp lệ, Undo/Redo, phần tử lớn hơn tiếp theo | $O(N)$ | Navigation History Stack, Parser JSX/HTML, Undo/Redo |
| 5 | **Tree Traversal (BFS / DFS)** | Duyệt cây phân cấp, độ sâu tối đa, đường đi ngắn nhất | $O(V + E)$ | **DOM Tree / Virtual DOM Diffing**, Cây danh mục đa cấp, Comment lồng nhau |
| 6 | **Binary Search** | Mảng đã sắp xếp hoặc tìm ngưỡng tối ưu (Search on Answer) | $O(\log N)$ | `git bisect`, tìm dòng tương ứng vị trí cuộn trong Virtualized List |

---

## IV. LƯU Ý, CẠM BẪY VÀ QUY TẮC CỐT LÕI (PITFALLS & BEST PRACTICES)

### 1. Cạm bẫy Over-Engineering trong phỏng vấn System Design
* **Lỗi hay gặp:** Đề bài chỉ có 10.000 user/ngày nhưng ứng viên vẽ ngay Kafka + Kubernetes + Sharding 16 mảnh DB + Microservices.
* ✅ *Best practice:* Luôn bắt đầu từ **kiến trúc đơn giản nhất đáp ứng được tải hiện tại** (Modular Monolith + 1 Postgres + 1 Redis + CDN), sau đó mới chỉ ra: *"Khi tải tăng gấp 10 lần, nút thắt đầu tiên nằm ở X và tôi sẽ nâng cấp bằng Y"*.

---

## 💡 5 QUY TẮC VÀNG CHO SYSTEM DESIGN & PHỎNG VẤN MIDDLE
1. **Hỏi lại yêu cầu trước khi vẽ:** Đừng bao giờ cắm đầu vẽ ngay sau khi nghe đề bài 10 giây.
2. **Luôn nói rõ Trade-off:** Mọi lựa chọn kỹ thuật đều có cái giá của nó (Consistency vs Availability, Latency vs Cost, Complexity vs Speed).
3. **Nắm vững con số ước lượng thực tế:** 1 server Postgres tốt chịu vài nghìn QPS; 1 node Redis chịu ~100.000 ops/s; độ trễ RAM (~ns) vs SSD (~ms) vs Network (~10–100ms).
4. **Trong vòng Code/DSA, luôn nói thành tiếng (Think out loud):** Trình bày hướng Brute-force trước $\rightarrow$ phân tích độ phức tạp $\rightarrow$ tối ưu $\rightarrow$ test bằng edge case (`[]`, 1 phần tử, số âm).
5. **Kể được "vết sẹo" từ dự án thật của chính mình:** Một câu chuyện thật về lần bạn tự debug lỗi Memory Leak, lỗi Release APK hay lỗi Race Condition có sức nặng hơn 10 câu trả lời lý thuyết thuộc lòng.
