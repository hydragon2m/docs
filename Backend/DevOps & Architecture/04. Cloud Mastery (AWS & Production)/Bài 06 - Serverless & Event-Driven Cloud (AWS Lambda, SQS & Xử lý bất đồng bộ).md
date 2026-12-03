## I. KHÁI QUÁT (OVERVIEW)

### 1. Khi nào nên dùng Serverless (AWS Lambda + SQS) thay vì nhồi hết vào NestJS API?
Một hệ thống Production tốt không bắt Server API chính phải gánh mọi tác vụ nặng và chậm:
* User vừa upload ảnh đại diện 5MB lên S3 $\rightarrow$ Cần **resize thành 3 kích thước WebP** (Thumbnail, Medium, Large).
* User vừa đặt hàng thành công $\rightarrow$ Cần **xuất hóa đơn PDF**, **gửi Email xác nhận** và **bắn Push Notification FCM** xuống app Android.

Nếu xử lý đồng bộ ngay trong request HTTP của NestJS, người dùng sẽ phải chờ xoay vòng 5–10 giây và CPU của API Server bị nghẽn. Kết hợp **SQS (Hàng đợi managed)** + **AWS Lambda (Hàm không máy chủ)** giúp tách hoàn toàn các tác vụ nền, tự động scale lên hàng nghìn tiến trình song song khi có flash sale và **trả tiền đúng theo số mili-giây chạy thực tế**.

```mermaid
flowchart LR
    Client["Client upload ảnh lên S3"] --> S3[("AWS S3 Bucket")]
    S3 -->|"S3 Event Trigger"| SQS["AWS SQS Queue<br/>(Đệm chống sốc tải + Retry)"]
    SQS -->|"Trigger theo Batch"| Lambda["AWS Lambda (Sharp Image Resizer)<br/>(Tự scale, trả tiền theo ms)"]
    Lambda -->|"Ghi ảnh WebP tối ưu"| S3Out[("S3 CDN Bucket")]
    SQS -.->|"Thất bại quá 3 lần"| DLQ["Dead Letter Queue (DLQ)"]
```

---

## II. CHI TIẾT KỸ THUẬT (DETAILED DEEP DIVE)

### 1. AWS SQS (Simple Queue Service) – Hàng đợi Cloud siêu bền
* **Standard Queue:** Thông lượng gần như vô hạn, đảm bảo **At-Least-Once Delivery** (có thể gửi trùng $\rightarrow$ Lambda Consumer phải thiết kế **Idempotent** giống hệt bài học Transactional Outbox).
* **FIFO Queue:** Đảm bảo đúng thứ tự tuyệt đối và chống trùng lặp (**Exactly-Once Processing**) — dùng cho giao dịch tài chính, trừ điểm, cập nhật số dư.
* **Visibility Timeout & DLQ:** Khi Lambda đang xử lý 1 message, SQS tạm ẩn message đó trong khoảng `Visibility Timeout` (ví dụ 60s). Nếu Lambda crash trước khi xong, message tự hiện lại để thử lại; sau `maxReceiveCount = 3` lần thất bại, SQS tự đẩy thẳng sang **Dead Letter Queue (DLQ)**.

### 2. AWS Lambda – Những giới hạn kỹ thuật bắt buộc nhớ
* **Thời gian chạy tối đa:** 15 phút / lượt gọi (không dùng cho tác vụ chạy liên tục nhiều giờ).
* **Stateless hoàn toàn:** Mọi file tạm ghi ở `/tmp` sẽ mất sau khi container Lambda bị thu hồi.
* **Concurreny & DB Connection:** Nếu SQS kích hoạt đồng thời 200 Lambda cùng kết nối thẳng vào PostgreSQL $\rightarrow$ sẽ làm sập Database! Luôn đặt **Reserved Concurrency** (ví dụ tối đa 10–20 Lambda song song) hoặc đi qua **RDS Proxy**.

---

## III. VÍ DỤ MINH HỌA VÀ PHÂN TÍCH CODE (CODE EXAMPLES & ANALYSIS)

### 1. NestJS đẩy Job gửi Email/Notification vào AWS SQS
```typescript
// File: src/queue/sqs.service.ts
import { Injectable } from '@nestjs/common';
import { SQSClient, SendMessageCommand } from '@aws-sdk/client-sqs';

@Injectable()
export class SqsService {
  private readonly sqs = new SQSClient({ region: process.env.AWS_REGION || 'ap-southeast-1' });

  async enqueueOrderNotification(orderId: string, userId: string) {
    const command = new SendMessageCommand({
      QueueUrl: process.env.ORDER_NOTIFICATION_QUEUE_URL,
      MessageBody: JSON.stringify({
        eventId: `order-noti-${orderId}`, // Dùng làm Idempotency Key ở Lambda
        orderId,
        userId,
        createdAt: new Date().toISOString(),
      }),
    });

    await this.sqs.send(command);
  }
}
```

### 2. Hàm AWS Lambda nhận Batch từ SQS có hỗ trợ Partial Batch Failure
```typescript
// File: lambdas/order-notification/handler.ts
import type { SQSEvent, SQSBatchResponse } from 'aws-lambda';

export const handler = async (event: SQSEvent): Promise<SQSBatchResponse> => {
  const batchItemFailures: { itemIdentifier: string }[] = [];

  for (const record of event.Records) {
    try {
      const payload = JSON.parse(record.body);
      // 1. Kiểm tra Idempotency (đã gửi thông báo cho eventId này chưa?)
      // 2. Gọi FCM / Email Provider gửi thông báo
      console.log(`Đã gửi thông báo thành công cho đơn hàng: ${payload.orderId}`);
    } catch (error) {
      console.error(`Lỗi xử lý message ${record.messageId}:`, error);
      // Chỉ báo lỗi đúng message bị fail -> các message thành công khác KHÔNG bị chạy lại!
      batchItemFailures.push({ itemIdentifier: record.messageId });
    }
  }

  return { batchItemFailures };
};
```

---

## IV. LƯU Ý, CẠM BẪY VÀ QUY TẮC CỐT LÕI (PITFALLS & BEST PRACTICES)

### 1. Cạm bẫy không dùng `ReportBatchItemFailures` khi Lambda đọc Batch từ SQS
* **Vấn đề:** Lambda nhận 10 message cùng lúc từ SQS. Message thứ 10 bị lỗi và ném `throw error`.
* **Hậu quả:** Toàn bộ 9 message đã gửi email thành công trước đó bị SQS trả về hàng đợi và **gửi lại email trùng lặp lần 2** cho khách hàng!
* ✅ *Best practice:* Luôn bật `ReportBatchItemFailures` và trả về danh sách `batchItemFailures` như đoạn code trên.

### 2. Cạm bẫy vòng lặp vô tận (Infinite Recursion) với S3 $\rightarrow$ Lambda $\rightarrow$ S3
* **Vấn đề:** Cấu hình Lambda lắng nghe sự kiện upload trên Bucket A, resize ảnh xong lại ghi ảnh mới vào **chính Bucket A** $\rightarrow$ kích hoạt Lambda vô tận, tiêu tốn hàng ngàn USD trong vài giờ!
* ✅ *Best practice:* Ghi ảnh đầu ra sang **Bucket B riêng biệt** hoặc lọc chặt theo prefix (`raw/` $\rightarrow$ `processed/`).

---

## 💡 5 QUY TẮC VÀNG VỀ SERVERLESS & EVENT-DRIVEN CLOUD
1. **Dùng SQS làm bộ đệm trước mọi tác vụ nền quan trọng:** Không bao giờ để API chờ tác vụ gửi email, tạo PDF hay resize ảnh.
2. **Luôn cấu hình Dead Letter Queue (DLQ) & CloudWatch Alarm:** Để biết ngay khi có job chết sau 3 lần retry.
3. **Bật `ReportBatchItemFailures` cho mọi SQS Lambda:** Tránh xử lý lặp lại các message đã thành công trong cùng batch.
4. **Thiết kế Lambda luôn Idempotent:** Sẵn sàng đón nhận message trùng lặp từ SQS Standard.
5. **Giới hạn Concurrency của Lambda kết nối Database:** Bảo vệ PostgreSQL khỏi cơn bão kết nối đột ngột.
