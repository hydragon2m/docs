## I. KHÁI QUÁT (OVERVIEW)

### 1. Tại sao i18n & Timezone hay gây ra những lỗi "dở khóc dở cười" ở Production?
Khi sản phẩm mở rộng ra ngoài thị trường nội địa (hoặc phục vụ người dùng ở nhiều múi giờ):
* Server đặt ở Singapore (`UTC+8`), Database chạy giờ `UTC`, còn người dùng ở Việt Nam (`UTC+7`) hoặc Mỹ (`UTC-5`) $\rightarrow$ Báo cáo doanh thu ngày hôm nay bị lệch sang ngày hôm qua, hoặc lịch hẹn gửi nhắc nhở sai lệch 7 tiếng!
* Chuỗi dịch thuật bị hardcode rải rác trong code, dịch sang tiếng Đức/Nhật bị dài gấp đôi làm vỡ nút bấm giao diện, hoặc tiếng Ả Rập viết từ phải sang trái (**RTL**).

```mermaid
flowchart LR
    Client["Client (Web / Android)<br/>Hiển thị theo Timezone & Locale của User"] -->|"Gửi ISO-8601 UTC<br/>2026-12-03T03:00:00Z"| API["Backend API (NestJS)<br/>Tính toán hoàn toàn trên UTC"]
    API -->|"Lưu TIMESTAMPTZ"| DB[("PostgreSQL (UTC)")]
    DB -->|"Trả về UTC"| API
    API -->|"Format bằng Intl API / date-fns-tz"| Client
```

---

## II. CHI TIẾT KỸ THUẬT (DETAILED DEEP DIVE)

### 1. Quy tắc bất di bất dịch về Thời gian & Múi giờ (Timezone)
1. **Lưu trữ & Truyền tải luôn là UTC:**
   * Trong PostgreSQL luôn dùng kiểu **`TIMESTAMPTZ` (`TIMESTAMP WITH TIME ZONE`)** — không dùng `TIMESTAMP` thường.
   * API luôn nhận và trả chuẩn **ISO-8601 UTC** có hậu tố `Z` (ví dụ `2026-12-03T03:30:00.000Z`).
2. **Chỉ chuyển đổi sang múi giờ địa phương ở tầng hiển thị (Frontend / Mobile):**
   * Dùng `Intl.DateTimeFormat` có sẵn của trình duyệt/Hermes hoặc `date-fns-tz` / `dayjs`.
3. **Ngoại lệ "Lịch hẹn tương lai" (Floating Local Time):** Nếu người dùng đặt lịch báo thức *07:00 sáng mỗi ngày ở New York*, hãy lưu kèm cột `iana_timezone = 'America/New_York'` vì Mỹ có giờ mùa hè (**DST – Daylight Saving Time**) thay đổi độ lệch UTC 2 lần/năm!

### 2. Kiến trúc Đa ngôn ngữ (`i18n`) chuẩn Production
* **Web Next.js:** Dùng **`next-intl`** (hỗ trợ cả Server Components lẫn Client Components, định tuyến theo URL `/vi/products`, `/en/products` cực tốt cho SEO).
* **React SPA / React Native:** Dùng **`i18next` + `react-i18next`** kết hợp `expo-localization` để tự nhận ngôn ngữ mặc định của điện thoại Android.
* **Tách file dịch theo Namespace:** Không dồn 5.000 câu dịch vào 1 file `vi.json` khổng lồ; tách theo module (`common.json`, `auth.json`, `checkout.json`) để Lazy Load theo trang.
* **Hỗ trợ RTL (Right-to-Left):** Dùng CSS Logical Properties (`margin-inline-start` / `ms-4`, `padding-inline-end` / `pe-4` trong Tailwind) thay vì `margin-left` / `padding-right`.

### 3. Định dạng Tiền tệ & Số theo chuẩn `Intl` (Không tự viết Regex!)
Trình duyệt và Node.js/Hermes đã tích hợp sẵn **ECMAScript Internationalization API (`Intl`)**, xử lý chính xác dấu chấm/phẩy thập phân, ký hiệu tiền tệ và số ít/số nhiều cho mọi quốc gia.

---

## III. VÍ DỤ MINH HỌA VÀ PHÂN TÍCH CODE (CODE EXAMPLES & ANALYSIS)

### 1. Bộ tiện ích Format Tiền tệ, Ngày giờ & Số chuẩn `Intl` (`src/shared/utils/format.ts`)
```typescript
// 1. Format tiền tệ chuẩn theo từng Quốc gia (150000 -> "150.000 ₫" hoặc "$150.00")
export function formatCurrency(amount: number, currency: 'VND' | 'USD' | 'JPY', locale = 'vi-VN') {
  return new Intl.NumberFormat(locale, {
    style: 'currency',
    currency,
    maximumFractionDigits: currency === 'VND' || currency === 'JPY' ? 0 : 2,
  }).format(amount);
}

// 2. Chuyển chuỗi UTC từ API sang múi giờ địa phương của User
export function formatLocalDateTime(utcIsoString: string, locale = 'vi-VN', timeZone?: string) {
  return new Intl.DateTimeFormat(locale, {
    dateStyle: 'medium',
    timeStyle: 'short',
    timeZone: timeZone || Intl.DateTimeFormat().resolvedOptions().timeZone,
  }).format(new Date(utcIsoString));
}
```

### 2. Định nghĩa khóa dịch an toàn kiểu dữ liệu (Type-safe i18n)
```json
// File: locales/vi/orders.json
{
  "itemCount_one": "{{count}} sản phẩm",
  "itemCount_other": "{{count}} sản phẩm",
  "greeting": "Xin chào, {{name}}!"
}
```
*Lưu ý:* Luôn dùng **Interpolation (`{{name}}`)** thay vì cộng chuỗi trong code (`t('hello') + ' ' + name`), vì trật tự câu ở tiếng Việt, tiếng Anh và tiếng Nhật hoàn toàn khác nhau!

---

## IV. LƯU Ý, CẠM BẪY VÀ QUY TẮC CỐT LÕI (PITFALLS & BEST PRACTICES)

### 1. Cạm bẫy Hydration Mismatch trong Next.js khi format ngày giờ
* **Vấn đề:** Server Next.js (chạy UTC) render `03:00`, còn trình duyệt user ở VN (`UTC+7`) render `10:00` $\rightarrow$ React báo lỗi đỏ **Hydration Mismatch**!
* ✅ *Best practice:* Truyền `timezone` của user qua Cookie lên Server Component, hoặc chỉ format giờ địa phương bên trong Client Component sau khi đã mount (hoặc gắn `suppressHydrationWarning` cho thẻ `<time>`).

---

## 💡 5 QUY TẮC VÀNG VỀ i18n & TIMEZONE
1. **Database & API chỉ nói chuyện bằng UTC (`TIMESTAMPTZ` + ISO-8601).**
2. **Dùng `Intl.NumberFormat` và `Intl.DateTimeFormat` có sẵn:** Nhẹ 0KB bundle, chuẩn xác mọi ngôn ngữ.
3. **Không bao giờ nối chuỗi dịch thuật:** Luôn dùng biến nội suy (`{{variable}}`) và hỗ trợ số ít/số nhiều (Pluralization).
4. **Dùng CSS Logical Properties (`ms-`, `me-`, `ps-`, `pe-`):** Sẵn sàng hỗ trợ giao diện đảo chiều RTL.
5. **Tách file dịch theo Namespace:** Tránh làm phình First Load JS của trang web.
