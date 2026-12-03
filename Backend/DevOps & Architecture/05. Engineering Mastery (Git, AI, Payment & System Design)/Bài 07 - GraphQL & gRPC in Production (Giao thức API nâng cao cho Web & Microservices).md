## I. KHÁI QUÁT (OVERVIEW)

### 1. Khi nào REST API không còn tối ưu và ta cần đến GraphQL hoặc gRPC?
**REST API (HTTP + JSON)** vẫn là lựa chọn mặc định tốt nhất cho 85% dự án vì đơn giản, dễ cache HTTP và dễ debug. Tuy nhiên, ở các hệ thống phức tạp, REST bộc lộ 2 điểm yếu lớn:
1. **Phía Client (Web + Mobile):** Gặp lỗi **Over-fetching** (gọi `/users/1` trả về 50 trường dù Mobile chỉ cần `name` và `avatar`) và **Under-fetching** (phải gọi 4 API nối tiếp nhau để dựng 1 màn hình Dashboard) $\rightarrow$ **GraphQL** ra đời để giải quyết bài toán này.
2. **Giao tiếp nội bộ giữa các Microservices (Server-to-Server):** Gửi chuỗi JSON text qua HTTP/1.1 khá nặng CPU (parse JSON) và chậm $\rightarrow$ **gRPC** (chạy trên **HTTP/2 + Protocol Buffers nhị phân**) nhanh hơn REST từ **5–10 lần** và ép kiểu cực chặt giữa nhiều ngôn ngữ (NestJS $\leftrightarrow$ Go / Python / Java).

```mermaid
flowchart LR
    Web["Web / App Android"] -->|"GraphQL (1 Endpoint /graphql)<br/>Lấy đúng field cần dùng"| BFF["API Gateway / BFF (NestJS)"]
    BFF -->|"gRPC (HTTP/2 + Protobuf nhị phân)<br/>Siêu nhanh, Strict Contract"| OrderSvc["Order Microservice"]
    BFF -->|"gRPC"| InvSvc["Inventory Microservice"]
```

---

## II. CHI TIẾT KỸ THUẬT (DETAILED DEEP DIVE)

### 1. So sánh thực chiến: REST vs GraphQL vs gRPC

| Tiêu chí | REST API | GraphQL | gRPC |
| :--- | :--- | :--- | :--- |
| **Định dạng dữ liệu** | JSON (Text) | JSON (Text) | **Protocol Buffers (Nhị phân)** |
| **Giao thức truyền tải** | HTTP/1.1 hoặc HTTP/2 | HTTP (thường `POST /graphql`) | **HTTP/2** (Multiplexing, Bi-directional Streaming) |
| **Ưu điểm lớn nhất** | Đơn giản, tận dụng CDN/HTTP Cache cực tốt | Client tự chọn đúng trường cần lấy, mạnh cho Mobile & UI phức tạp | Tốc độ siêu cao, tự sinh code Type-safe đa ngôn ngữ |
| **Nhược điểm lớn nhất** | Over-fetching / Under-fetching | Khó HTTP cache, dễ dính lỗi **N+1 Query** | Trình duyệt không gọi trực tiếp được (cần gRPC-Web proxy) |
| **Dùng ở đâu chuẩn nhất?** | Public API, CRUD tiêu chuẩn | **Client $\leftrightarrow$ BFF/Gateway** (đặc biệt Mobile app) | **Microservice $\leftrightarrow$ Microservice** nội bộ |

### 2. Bài toán sống còn của GraphQL: N+1 Query & DataLoader
* **Vấn đề:** Client query danh sách 50 đơn hàng kèm tên chủ đơn (`orders { id user { name } }`). Nếu viết Resolver ngây thơ, GraphQL sẽ chạy **1 query** lấy 50 đơn hàng + **50 query riêng lẻ** lấy 50 users = **51 queries vào PostgreSQL**!
* **Giải pháp bắt buộc:** Dùng thư viện **`DataLoader`** để gom (Batch) 50 `userId` trong cùng 1 tick Event Loop thành **duy nhất 1 câu SQL**: `SELECT * FROM users WHERE id IN (...)`.

### 3. Cơ chế Schema-First của gRPC (`.proto`)
* Bạn định nghĩa hợp đồng dữ liệu (Contract) trong 1 file `.proto` duy nhất.
* Công cụ `protoc` tự động sinh ra code TypeScript (NestJS), Go, Java... $\rightarrow$ Đảm bảo 100% không bao giờ lệch kiểu dữ liệu giữa các service.

---

## III. VÍ DỤ MINH HỌA VÀ PHÂN TÍCH CODE (CODE EXAMPLES & ANALYSIS)

### 1. GraphQL Query linh hoạt cho Mobile (Chỉ lấy đúng 3 trường cần thiết)
```graphql
query GetOrderDashboard($limit: Int!) {
  orders(limit: $limit) {
    id
    totalAmount
    customer {
      name
      avatarUrl
    }
  }
}
```

### 2. Định nghĩa hợp đồng gRPC (`.proto`) giao tiếp giữa Order & Inventory Service
```protobuf
// File: proto/inventory.proto
syntax = "proto3";

package inventory;

service InventoryService {
  // Gọi RPC kiểm tra và trừ tồn kho siêu tốc giữa 2 Microservice
  rpc DeductStock (DeductStockRequest) returns (DeductStockResponse);
}

message DeductStockRequest {
  string order_id = 1;
  string product_id = 2;
  int32 quantity = 3;
}

message DeductStockResponse {
  bool success = 1;
  int32 remaining_stock = 2;
}
```

---

## IV. LƯU Ý, CẠM BẪY VÀ QUY TẮC CỐT LÕI (PITFALLS & BEST PRACTICES)

### 1. Cạm bẫy bảo mật Query Depth Attack trong GraphQL
* **Vấn đề:** Hacker gửi 1 truy vấn lồng nhau 20 tầng (`user { friends { friends { orders { user { ... } } } } }`) làm CPU và Database treo cứng ngay lập tức!
* ✅ *Best practice:* Luôn bật giới hạn **Query Depth Limit** (tối đa 5–7 tầng) và **Query Complexity Limit** trên GraphQL Server, đồng thời tắt Introspection/Playground ở Production.

---

## 💡 5 QUY TẮC VÀNG VỀ GRAPHQL & gRPC
1. **Mặc định chọn REST nếu chưa có lý do rõ ràng:** Đừng dùng GraphQL chỉ vì "nghe sang" cho một CRUD app đơn giản.
2. **Dùng GraphQL khi có nhiều loại Client (Web, Android, iOS) cần hình dạng dữ liệu khác nhau từ cùng một Backend.**
3. **Bắt buộc dùng `DataLoader` trong mọi GraphQL Resolver có quan hệ:** Chống sập DB do N+1 Query.
4. **Dùng gRPC cho giao tiếp nội bộ giữa các Microservices:** Tận dụng tốc độ Protobuf và Streaming 2 chiều của HTTP/2.
5. **Luôn đặt giới hạn độ sâu (Depth/Complexity) và Rate Limit cho GraphQL Production.**
