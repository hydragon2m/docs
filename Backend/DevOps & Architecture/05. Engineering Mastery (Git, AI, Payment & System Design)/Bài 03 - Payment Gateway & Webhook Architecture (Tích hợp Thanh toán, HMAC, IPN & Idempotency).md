## I. KHÁI QUÁT (OVERVIEW)

### 1. Tại sao Thanh toán (Payment) là "bài kiểm tra bản lĩnh" của kỹ sư Fullstack?
Khi đụng tới tiền thật (Stripe, VNPay, MoMo, ZaloPay, VietQR/SePay), một lỗi nhỏ của Junior có thể gây thiệt hại tài chính ngay lập tức:
* Tin vào kết quả `?status=success` trên URL trình duyệt trả về $\rightarrow$ Hacker chỉ cần tự gõ URL đó lên trình duyệt là **mua hàng 0 đồng**!
* Người dùng bấm nút "Thanh toán" 2 lần khi mạng lag $\rightarrow$ Bị **trừ tiền thẻ 2 lần** cho 1 đơn hàng.
* Cổng thanh toán gửi lại cùng 1 Webhook 3 lần (retry) $\rightarrow$ Hệ thống **cộng tiền vào ví người dùng 3 lần**!

```mermaid
sequenceDiagram
    autonumber
    actor User as Khách hàng (Web / Android)
    participant API as NestJS Backend
    participant DB as PostgreSQL
    participant GW as Cổng thanh toán (Stripe / VNPay / MoMo)

    User->>API: POST /payments (Kèm Idempotency-Key)
    API->>DB: Tạo đơn hàng trạng thái PENDING
    API->>GW: Xin tạo phiên thanh toán (Kèm orderId & amount từ DB)
    GW-->>API: Trả về checkoutUrl / QR Code
    API-->>User: Mở trang thanh toán hoặc mã QR
    User->>GW: Thực hiện quét mã / nhập thẻ thanh toán
    Note over User,GW: Hai luồng xảy ra ĐỘC LẬP & BẤT ĐỒNG BỘ
    GW-->>User: Redirect về Return URL (CHỈ để hiển thị giao diện chờ)
    GW->>API: POST /webhooks/payment (IPN Server-to-Server + Chữ ký HMAC)
    API->>API: 1. Verify chữ ký HMAC bằng rawBody
    API->>DB: 2. Transaction + Lock: Kiểm tra PENDING -> Đổi thành PAID (Idempotent)
    API-->>GW: Trả về 200 OK ngay lập tức
```

---

## II. CHI TIẾT KỸ THUẬT (DETAILED DEEP DIVE)

### 1. Nguyên tắc bất di bất dịch: Return URL chỉ để hiển thị, IPN/Webhook mới là chân lý
* **Return URL (Browser Redirect):** Dễ bị giả mạo trên thanh địa chỉ, hoặc người dùng đóng trình duyệt ngay sau khi chuyển khoản trước khi kịp redirect về web. **Tuyệt đối không cập nhật trạng thái `PAID` ở Return URL!**
* **IPN / Webhook (Server-to-Server):** Cổng thanh toán gọi trực tiếp vào API Backend của bạn. Chỉ khi Webhook xác thực hợp lệ, Backend mới chuyển trạng thái đơn hàng thành `PAID`.
* **Phía Frontend (Web / Android) sau khi quay về Return URL:** Hiển thị màn hình *"Đang xác nhận giao dịch..."* và gọi Polling nhẹ (2s/lần) hoặc nhận sự kiện WebSocket/SSE từ Backend để chuyển sang màn hình Thành công ngay khi Webhook xử lý xong.

### 2. Xác thực chữ ký Webhook (HMAC-SHA256) với Raw Body
* Mọi cổng thanh toán uy tín đều ký payload Webhook bằng một **Webhook Secret** dùng chung và gửi chữ ký trong Header (ví dụ `stripe-signature` hoặc `vnp_SecureHash`).
* **Điểm chết kỹ thuật:** Khi verify chữ ký (đặc biệt với Stripe), bạn **bắt buộc dùng `rawBody` (Buffer gốc chưa bị `JSON.parse`)** và so sánh chữ ký bằng **`crypto.timingSafeEqual`** (chống Timing Attack).

### 3. Hai tầng chống trùng lặp (Idempotency)
1. **Tầng tạo thanh toán (Client $\rightarrow$ Backend):** Frontend tạo một `Idempotency-Key` (UUID) gắn theo phiên bấm nút thanh toán. Nếu mạng lag client retry, Backend nhận diện `Idempotency-Key` cũ và trả về đúng `checkoutUrl` đã tạo thay vì tạo giao dịch mới trừ tiền 2 lần.
2. **Tầng nhận Webhook (Gateway $\rightarrow$ Backend):** Cổng thanh toán luôn gửi Webhook theo cơ chế **At-Least-Once**. Backend phải cập nhật có điều kiện trong Transaction (`UPDATE orders SET status = 'PAID' WHERE id = $1 AND status = 'PENDING'`) hoặc lưu `transaction_id` có `UNIQUE constraint` để Webhook gửi lại lần 2, lần 3 sẽ được bỏ qua an toàn.

---

## III. VÍ DỤ MINH HỌA VÀ PHÂN TÍCH CODE (CODE EXAMPLES & ANALYSIS)

### 1. Verify chữ ký HMAC & Xử lý Webhook Idempotent trong NestJS
```typescript
// File: src/payments/payment-webhook.controller.ts
import { Controller, Post, Headers, Req, UnauthorizedException, HttpCode } from '@nestjs/common';
import { createHmac, timingSafeEqual } from 'crypto';

@Controller('webhooks')
export class PaymentWebhookController {
  @Post('payment')
  @HttpCode(200) // Cổng thanh toán yêu cầu trả về 200 OK nhanh chóng (< 5s)
  async handlePaymentWebhook(
    @Headers('x-payment-signature') signature: string,
    @Req() req: any // Đã bật rawBody: true trong NestFactory.create(AppModule, { rawBody: true })
  ) {
    if (!signature || !req.rawBody) {
      throw new UnauthorizedException('Thiếu chữ ký xác thực Webhook');
    }

    // 1. Tính lại chữ ký HMAC-SHA256 từ rawBody gốc
    const expectedSig = createHmac('sha256', process.env.PAYMENT_WEBHOOK_SECRET!)
      .update(req.rawBody)
      .digest('hex');

    const sigBuffer = Buffer.from(signature, 'utf8');
    const expectedBuffer = Buffer.from(expectedSig, 'utf8');

    // So sánh an toàn thời gian hằng số (chống Timing Attack)
    if (sigBuffer.length !== expectedBuffer.length || !timingSafeEqual(sigBuffer, expectedBuffer)) {
      throw new UnauthorizedException('Chữ ký Webhook không hợp lệ');
    }

    const { gatewayTransactionId, orderId, amount, status } = req.body;

    // 2. Xử lý Idempotent trong Database Transaction
    // (Kiểm tra amount khớp với DB + UPDATE ... WHERE status = 'PENDING')
    await this.paymentService.confirmOrderPaidIdempotent({
      gatewayTransactionId,
      orderId,
      paidAmount: amount,
      status,
    });

    return { received: true };
  }
}
```

---

## IV. LƯU Ý, CẠM BẪY VÀ QUY TẮC CỐT LÕI (PITFALLS & BEST PRACTICES)

### 1. Cạm bẫy dùng kiểu `FLOAT` / `DOUBLE` lưu tiền tệ
* **Vấn đề:** Trong JavaScript/SQL, `0.1 + 0.2 === 0.30000000000000004`. Lưu tiền bằng `FLOAT` sẽ gây lệch sổ kế toán.
* ✅ *Best practice:* Luôn lưu tiền bằng **số nguyên nhỏ nhất (`BIGINT`)** (ví dụ: VND lưu nguyên đồng `150000`, USD lưu theo cent `1999` = \$19.99) hoặc kiểu **`DECIMAL(18, 2)`** trong PostgreSQL.

### 2. Cạm bẫy tin tưởng giá tiền (`amount`) gửi từ Frontend lên
* **Hậu quả:** Hacker sửa JSON request `amount: 500000` thành `amount: 1000` để mua hàng với giá 1.000đ.
* ✅ *Best practice:* Frontend chỉ gửi `productId` và `quantity`. Backend **tự tính tổng tiền từ Database** và ở bước Webhook phải đối chiếu lại `paidAmount === order.totalAmount`.

---

## 💡 5 QUY TẮC VÀNG VỀ PAYMENT & WEBHOOK
1. **Không bao giờ cập nhật trạng thái thanh toán từ Return URL phía Client:** Chỉ tin tưởng Webhook/IPN có chữ ký hợp lệ.
2. **Luôn verify chữ ký HMAC bằng `rawBody` và `timingSafeEqual`.**
3. **Bắt buộc Idempotent ở cả 2 đầu:** `Idempotency-Key` lúc tạo thanh toán và `UNIQUE transaction_id` / `WHERE status = 'PENDING'` lúc nhận Webhook.
4. **Trả về `200 OK` cực nhanh ở Webhook:** Nếu cần gửi email/xuất hóa đơn PDF sau khi trả tiền, đẩy vào Queue (SQS/BullMQ) xử lý nền thay vì làm chậm phản hồi Webhook.
5. **Đối soát số tiền (`paidAmount === order.totalAmount`) và lưu tiền bằng `BIGINT` / `DECIMAL`.**
