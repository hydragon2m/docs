## I. KHÁI QUÁT (OVERVIEW)

### 1. Hai cơn ác mộng đắt giá nhất khi dùng Cloud: Lộ khóa IAM & "Cháy ví" cuối tháng
Rất nhiều lập trình viên mới chạm vào AWS/GCP gặp phải 2 tai nạn thực tế:
1. Đẩy nhầm `AWS_ACCESS_KEY_ID` và `AWS_SECRET_ACCESS_KEY` (hoặc file `.env`) lên GitHub công khai $\rightarrow$ Trong **chưa đầy 2 phút**, bot tự động quét GitHub sẽ lấy key đó bật 50 máy chủ GPU đào coin, để lại hóa đơn **\$10.000+**.
2. Bật thử NAT Gateway, RDS Multi-AZ hoặc Elastic IP rồi quên tắt $\rightarrow$ Cuối tháng nhận hóa đơn hàng trăm USD dù không có người dùng nào.

Hiểu rõ **IAM Role (không dùng Static Access Key)**, **Secrets Manager** và **Cloud FinOps (Quản trị chi phí)** là dấu hiệu nhận biết kỹ sư có kinh nghiệm thực chiến.

```mermaid
flowchart LR
    Container["ECS Task / EC2 / Cloud Run"] -->|"Gắn IAM Role trực tiếp<br/>(KHÔNG lưu Access Key!)"| STS["AWS STS<br/>(Cấp Temporary Credentials tự xoay vòng)"]
    STS -->|"Chỉ được đọc đúng 1 Bucket"| S3[("S3 Bucket: my-uploads")]
    STS -->|"Chỉ được đọc đúng 1 Secret"| SM["AWS Secrets Manager<br/>(DATABASE_URL, JWT_SECRET)"]
```

---

## II. CHI TIẾT KỸ THUẬT (DETAILED DEEP DIVE)

### 1. Nguyên tắc Đặc quyền tối thiểu (Least Privilege) & IAM Role
* **Tuyệt đối không dùng tài khoản Root** để chạy ứng dụng hay làm việc hằng ngày (bật MFA cho Root rồi cất đi).
* **Không tạo Static Access Key (`AKIA...`) cho Server trên Cloud:** Thay vào đó, gắn **IAM Role** (ECS Task Role / EC2 Instance Profile / GCP Service Account) trực tiếp cho Container. AWS SDK tự động lấy token tạm thời và tự động xoay vòng mỗi giờ — không có bất kỳ khóa bí mật nào nằm trên ổ cứng hay file `.env`!
* **GitHub Actions CI/CD không cần lưu AWS Key:** Sử dụng **OIDC Federation** giữa GitHub và AWS IAM để GitHub Actions chỉ xin được quyền deploy tạm thời đúng lúc chạy workflow.

### 2. Quản lý biến bí mật (Secrets Management)
* **Không bao giờ** hardcode mật khẩu DB, `JWT_ACCESS_SECRET` trong `Dockerfile` hoặc `docker-compose.yml` commit lên Git.
* Lưu trữ tập trung tại **AWS Secrets Manager** hoặc **AWS Systems Manager Parameter Store (SecureString)** — có sẵn lịch sử truy cập (Audit Log) và hỗ trợ tự động xoay vòng mật khẩu Database (Auto-Rotation).

### 3. FinOps cơ bản – 4 "cái bẫy tốn tiền ngầm" trên Cloud
1. **NAT Gateway:** Tốn cố định ~\$32/tháng/AZ + phí xử lý dữ liệu. Với môi trường Dev/Staging cá nhân, không nên dựng NAT Gateway trừ khi thật sự cần.
2. **Egress Bandwidth (Băng thông ra Internet):** Tải ảnh/video trực tiếp từ S3 ra ngoài đắt hơn rất nhiều so với đi qua CloudFront CDN hoặc dùng Cloudflare R2.
3. **Unattached EBS Volumes & Idle Elastic IPs:** Xóa máy ảo EC2 nhưng quên xóa ổ đĩa EBS đi kèm hoặc IP tĩnh không gắn máy vẫn bị tính tiền đều đặn mỗi ngày.
4. **CloudWatch Logs không đặt Retention:** Mặc định log giữ **vĩnh viễn (Never Expire)** $\rightarrow$ luôn đặt TTL giữ log **14–30 ngày**.

---

## III. VÍ DỤ MINH HỌA VÀ PHÂN TÍCH CODE (CODE EXAMPLES & ANALYSIS)

### 1. Viết IAM Policy chuẩn Least Privilege (Chỉ cho phép upload đúng 1 thư mục S3)
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowUploadOnlyToUploadsPrefix",
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::my-app-prod-media/uploads/*"
    }
  ]
}
```
*Phân tích:* Nếu Backend chẳng may bị lỗ hổng bảo mật, kẻ tấn công cũng **không thể** xóa Bucket, không thể đọc Bucket backup DB, và không thể bật thêm máy chủ EC2 khác.

### 2. Thiết lập Billing Alert (Bắt buộc làm ngay ngày đầu tạo tài khoản AWS)
1. Vào **AWS Billing and Cost Management $\rightarrow$ Budgets $\rightarrow$ Create budget**.
2. Chọn **Zero spend budget** (cảnh báo ngay khi phát sinh dù chỉ \$0.01) hoặc đặt ngưỡng cứng (ví dụ \$10 / \$50) gửi email cảnh báo khi đạt **50%, 80%, 100%**.

---

## IV. LƯU Ý, CẠM BẪY VÀ QUY TẮC CỐT LÕI (PITFALLS & BEST PRACTICES)

### 1. Cạm bẫy đặt biến bí mật vào tiền tố `NEXT_PUBLIC_` hoặc `EXPO_PUBLIC_`
* **Vấn đề:** Mọi biến môi trường có tiền tố `NEXT_PUBLIC_` (Next.js) hay `EXPO_PUBLIC_` (Expo/React Native) đều được **nhúng thẳng dưới dạng văn bản rõ vào JS bundle gửi xuống trình duyệt / file `.apk`**.
* **Hậu quả:** Bất kỳ ai giải nén file `.apk` hoặc mở DevTools đều đọc được ngay khóa bí mật đó.
* ✅ *Best practice:* Chỉ đặt URL API công khai, Sentry DSN hoặc Public Key vào biến `PUBLIC_`; mọi khóa bí mật (Stripe Secret Key, OpenAI Key, AWS Secret) **bắt buộc chỉ được nằm ở Backend**.

---

## 💡 5 QUY TẮC VÀNG VỀ IAM, SECRETS & FINOPS
1. **Bật MFA cho tài khoản Root và cài AWS Budget Alert ngay phút đầu tiên.**
2. **Dùng IAM Role / OIDC thay cho Static Access Key:** Loại bỏ nguy cơ lộ khóa trên GitHub và máy chủ.
3. **Áp dụng Least Privilege cho mọi Policy:** Tuyệt đối không gắn `AdministratorAccess` cho ứng dụng.
4. **Phân tách môi trường Staging & Production rõ ràng:** Tốt nhất tách thành 2 AWS Account riêng để lỗi test ở Staging không bao giờ ảnh hưởng Production.
5. **Đặt Retention cho Log & Lifecycle cho S3:** Tránh chi phí lưu trữ tăng âm thầm không kiểm soát.
