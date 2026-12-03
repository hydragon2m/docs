## I. KHÁI QUÁT (OVERVIEW)

### 1. Tại sao KHÔNG BAO GIỜ lưu ảnh/video trên ổ cứng Server API?
Một sai lầm kinh điển của dự án Junior là dùng `multer` lưu ảnh người dùng upload trực tiếp vào thư mục `/uploads` trên máy chủ Node.js/NestJS:
* Khi scale lên 2 server (Server A và Server B), ảnh upload vào Server A thì request vào Server B sẽ báo lỗi **404 Not Found**.
* Khi deploy container Docker mới, toàn bộ file lưu trong container bị **xóa sạch**.
* Nếu 100 người cùng upload video 50MB đi qua Node.js, RAM và băng thông của API Server sẽ bị **tắc nghẽn và sập ngay lập tức**.

**Giải pháp chuẩn Production:** Lưu toàn bộ tệp tĩnh (ảnh, video, PDF, hóa đơn) trên **Object Storage** (**AWS S3** / **Cloudflare R2**) kết hợp **CDN** (**CloudFront**) và tải lên trực tiếp từ Client bằng **Presigned URL**.

```mermaid
sequenceDiagram
    autonumber
    actor Client as Web / App Android
    participant API as NestJS API
    participant S3 as AWS S3 (Private Bucket)
    participant CDN as CloudFront CDN

    Client->>API: POST /uploads/presigned-url (filename, contentType, size)
    API->>API: Kiểm tra Auth, loại file, dung lượng tối đa
    API->>S3: Xin tạo Presigned PUT URL (hết hạn sau 60s)
    S3-->>API: Trả về URL có chữ ký tạm thời
    API-->>Client: Trả về { uploadUrl, fileKey }
    Client->>S3: PUT uploadUrl (Đẩy file TRỰC TIẾP lên S3, không qua API!)
    S3-->>Client: 200 OK
    Client->>API: POST /posts (Lưu fileKey vào Database)
    Note over Client,CDN: Khi người dùng khác xem ảnh
    Client->>CDN: GET https://cdn.example.com/fileKey (Tốc độ Edge < 30ms)
```

---

## II. CHI TIẾT KỸ THUẬT (DETAILED DEEP DIVE)

### 1. Cơ chế Presigned URL (Tải lên trực tiếp không qua Backend)
* **Backend chỉ làm vai trò "người cấp giấy phép":** Kiểm tra xem user đã đăng nhập chưa, loại file có hợp lệ không (`image/jpeg`, `image/webp`), kích thước có vượt giới hạn không, rồi dùng AWS SDK ký một **Presigned URL** sống đúng 60–120 giây.
* **Client (Web / React Native) tự bắn file thẳng lên S3** bằng `PUT` request.
* **Lợi ích khổng lồ:** API Server tiêu tốn **0% RAM và 0% băng thông** cho việc truyền tải file, chịu tải hàng chục ngàn lượt upload đồng thời.

### 2. Kiến trúc Private Bucket + CloudFront OAC (Origin Access Control)
* **Tuyệt đối tắt Public Access** trên S3 Bucket.
* Chỉ cấp quyền cho **CloudFront CDN** đọc từ S3 thông qua **OAC (Origin Access Control)**.
* CDN sẽ cache ảnh tại các máy chủ biên (Edge Locations ở Việt Nam/Singapore), giúp giảm **80–90% chi phí băng thông S3** và giảm thời gian tải ảnh xuống dưới 30ms.

### 3. Cloudflare R2 (Lựa chọn tối ưu chi phí tương thích 100% S3 SDK)
* AWS S3 tính phí **Egress (băng thông tải ra)** khá đắt nếu app có nhiều ảnh/video.
* **Cloudflare R2** sử dụng chung 100% thư viện `@aws-sdk/client-s3` nhưng **miễn phí 100% băng thông tải ra (Zero Egress Fee)** — cực kỳ phổ biến cho startup và sản phẩm có lượng media lớn.

---

## III. VÍ DỤ MINH HỌA VÀ PHÂN TÍCH CODE (CODE EXAMPLES & ANALYSIS)

### 1. Backend NestJS tạo Presigned PUT URL (`src/uploads/uploads.service.ts`)
```typescript
import { Injectable, BadRequestException } from '@nestjs/common';
import { S3Client, PutObjectCommand } from '@aws-sdk/client-s3';
import { getSignedUrl } from '@aws-sdk/s3-request-presigner';
import { randomUUID } from 'crypto';

const ALLOWED_MIME_TYPES = ['image/jpeg', 'image/png', 'image/webp'];
const MAX_FILE_SIZE_BYTES = 5 * 1024 * 1024; // 5MB

@Injectable()
export class UploadsService {
  private readonly s3 = new S3Client({
    region: process.env.AWS_REGION || 'ap-southeast-1',
    // Nếu dùng Cloudflare R2, chỉ cần thêm endpoint: process.env.R2_ENDPOINT
  });

  async createPresignedUploadUrl(userId: string, contentType: string, contentLength: number) {
    if (!ALLOWED_MIME_TYPES.includes(contentType)) {
      throw new BadRequestException('Chỉ hỗ trợ định dạng ảnh JPEG, PNG, WEBP');
    }
    if (contentLength > MAX_FILE_SIZE_BYTES) {
      throw new BadRequestException('Dung lượng ảnh tối đa 5MB');
    }

    const ext = contentType.split('/')[1];
    const fileKey = `uploads/${userId}/${randomUUID()}.${ext}`;

    const command = new PutObjectCommand({
      Bucket: process.env.S3_BUCKET_NAME,
      Key: fileKey,
      ContentType: contentType,
      ContentLength: contentLength, // S3 sẽ từ chối nếu client cố tình gửi file lớn hơn!
    });

    const uploadUrl = await getSignedUrl(this.s3, command, { expiresIn: 60 });

    return {
      uploadUrl,
      fileKey,
      publicUrl: `${process.env.CDN_BASE_URL}/${fileKey}`,
    };
  }
}
```

### 2. Frontend / React Native upload trực tiếp bằng Presigned URL
```typescript
export async function uploadFileDirectToS3(file: Blob, contentType: string) {
  // Bước 1: Xin Presigned URL từ Backend
  const res = await fetch('/api/uploads/presigned-url', {
    method: 'POST',
    credentials: 'include',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ contentType, contentLength: file.size }),
  });
  const { uploadUrl, fileKey } = await res.json();

  // Bước 2: Đẩy thẳng file lên S3 (KHÔNG gửi credentials/cookie sang S3)
  const uploadRes = await fetch(uploadUrl, {
    method: 'PUT',
    headers: { 'Content-Type': contentType },
    body: file,
  });

  if (!uploadRes.ok) throw new Error('Tải tệp lên Object Storage thất bại');
  return fileKey;
}
```

---

## IV. LƯU Ý, CẠM BẪY VÀ QUY TẮC CỐT LÕI (PITFALLS & BEST PRACTICES)

### 1. Cạm bẫy quên cấu hình CORS trên S3 Bucket
* **Vấn đề:** Web chạy ở `https://app.example.com` gọi `PUT` trực tiếp lên `https://my-bucket.s3.amazonaws.com` sẽ bị trình duyệt chặn CORS nếu chưa cấu hình CORS Policy trên S3 Bucket (cho phép method `PUT`, `GET` từ đúng `AllowedOrigins`).

### 2. Cạm bẫy "Orphan Files" (File rác chiếm dung lượng)
* **Vấn đề:** User upload ảnh lên S3 xong nhưng đóng tab không bấm "Lưu bài viết" $\rightarrow$ ảnh nằm vĩnh viễn trên S3 tốn tiền.
* ✅ *Best practice:* Upload vào prefix `tmp/` có **S3 Lifecycle Rule** tự động xóa sau 24 giờ; chỉ khi user lưu bài thành công mới copy sang `permanent/` (hoặc chạy cron dọn file chưa gắn DB).

---

## 💡 5 QUY TẮC VÀNG VỀ OBJECT STORAGE & CDN
1. **Không bao giờ đẩy file lớn đi qua API Server:** Luôn dùng mô hình **Presigned URL**.
2. **Luôn ràng buộc `ContentType` và `ContentLength` khi ký URL:** Ngăn chặn kẻ xấu upload file 10GB hoặc file `.html`/`.exe` độc hại.
3. **Đặt S3 Bucket ở chế độ Private + phục vụ qua CloudFront CDN:** Vừa bảo mật vừa giảm chi phí băng thông và tăng tốc độ tải ảnh.
4. **Dùng UUID làm tên file trên S3:** Tránh ghi đè file trùng tên và tránh lộ thông tin nhạy cảm từ tên file gốc của người dùng.
5. **Thiết lập Lifecycle Rule dọn file tạm:** Tránh hóa đơn lưu trữ phình to theo thời gian bởi ảnh rác.
