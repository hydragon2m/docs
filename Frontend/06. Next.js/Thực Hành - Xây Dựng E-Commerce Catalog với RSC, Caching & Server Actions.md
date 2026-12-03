Bài thực hành này giúp bạn làm chủ toàn bộ tư duy **Next.js App Router (15+)** ở mức Middle FE: tách biệt ranh giới Server/Client Components, kiểm soát **Caching & Revalidation**, sử dụng **Server Actions** kết hợp **Optimistic UI** và bảo vệ route bằng **Middleware**.

---

## I. MỤC TIÊU KỸ THUẬT (MIDDLE FE CHECKLIST)

* Thiết kế cây component đẩy `"use client"` xuống sâu nhất có thể (Leaf Client Components) để giảm JS bundle.
* Sử dụng **Streaming SSR** với `<Suspense>` và `loading.tsx` để không block toàn trang khi gọi API chậm.
* Làm chủ cơ chế Caching mới của Next.js 15+: khai báo tường minh `next: { tags: [...] }`, `revalidateTag`, `revalidatePath`.
* Xử lý Mutation bằng **Server Actions** có validate bằng **Zod** và trả lỗi chi tiết từng field qua `useActionState`.
* Xây dựng **Next.js Middleware** kiểm tra `HttpOnly Cookie` trước khi cho vào khu vực `/admin`.

---

## II. YÊU CẦU CHỨC NĂNG

Xây dựng ứng dụng **Mini E-Commerce Catalog & Admin Panel**:
1. **Trang danh sách sản phẩm (`/products`):**
   * Server Component đọc `searchParams` (`?q=...&category=...&page=...`) để lọc sản phẩm phía Server.
   * Phần thống kê gợi ý tải chậm (giả lập delay 1.5s) được bọc trong `<Suspense fallback={<Skeleton />}>` để danh sách sản phẩm chính hiển thị ngay lập tức.
2. **Trang chi tiết sản phẩm (`/products/[slug]`):**
   * Sinh **Dynamic Metadata** (`generateMetadata`) chuẩn SEO (`title`, `description`, `openGraph`).
   * Nút **"Yêu thích (Like)"** dùng `useOptimistic` + Server Action để tăng số tim tức thì và tự rollback nếu server báo lỗi.
3. **Trang Quản trị (`/admin/products`):**
   * Được bảo vệ bởi `src/middleware.ts` (chưa có cookie `accessToken` $\rightarrow$ redirect `/login`).
   * Form thêm sản phẩm mới dùng **Server Action + Zod**, sau khi thêm thành công gọi `revalidateTag('products')` để trang `/products` tự động cập nhật dữ liệu mới.

---

## III. CẤU TRÚC THƯ MỤC ĐỀ XUẤT

```text
src/
├── app/
│   ├── (shop)/
│   │   └── products/
│   │       ├── page.tsx                 # Server Component + Suspense
│   │       ├── loading.tsx              # Skeleton toàn trang
│   │       └── [slug]/page.tsx          # Dynamic Route + generateMetadata
│   ├── admin/
│   │   └── products/
│   │       ├── page.tsx                 # Trang quản lý sản phẩm
│   │       └── actions.ts               # 'use server' + Zod + revalidateTag
│   └── login/page.tsx
├── components/
│   ├── ProductSearchBar.tsx             # 'use client' đồng bộ URL searchParams
│   ├── LikeButton.tsx                   # 'use client' + useOptimistic
│   └── CreateProductForm.tsx            # 'use client' + useActionState
├── lib/
│   └── products.ts                      # Hàm fetch có gắn cache tag
└── middleware.ts                        # Edge Guard kiểm tra HttpOnly Cookie
```

---

## IV. KHUNG MÃ NGUỒN CỐT LÕI

### 1. Data Fetching có gắn Cache Tag (`src/lib/products.ts`)
```typescript
export interface Product {
  id: string;
  slug: string;
  name: string;
  price: number;
  likes: number;
}

export async function getProducts(query?: string): Promise<Product[]> {
  const url = new URL('https://api.example.com/products');
  if (query) url.searchParams.set('q', query);

  const res = await fetch(url.toString(), {
    // Next.js 15+: Khai báo tường minh chiến lược cache + tag để invalidate chủ động
    next: { revalidate: 60, tags: ['products'] },
  });

  if (!res.ok) throw new Error('Không thể tải danh sách sản phẩm');
  return res.json();
}
```

### 2. Server Action Validate bằng Zod & Xóa Cache (`src/app/admin/products/actions.ts`)
```typescript
'use server';

import { z } from 'zod';
import { revalidateTag } from 'next/cache';

const createProductSchema = z.object({
  name: z.string().min(3, 'Tên sản phẩm tối thiểu 3 ký tự'),
  price: z.coerce.number().positive('Giá phải lớn hơn 0'),
});

export type ActionState = {
  success: boolean;
  message?: string;
  errors?: Record<string, string[]>;
};

export async function createProductAction(
  _prevState: ActionState,
  formData: FormData
): Promise<ActionState> {
  const parsed = createProductSchema.safeParse({
    name: formData.get('name'),
    price: formData.get('price'),
  });

  if (!parsed.success) {
    return {
      success: false,
      errors: parsed.error.flatten().fieldErrors,
    };
  }

  // Ghi DB / gọi Backend API tại đây...
  // Sau khi thành công, xóa ngay Data Cache mang nhãn 'products'
  revalidateTag('products');

  return { success: true, message: 'Tạo sản phẩm thành công!' };
}
```

### 3. Edge Middleware bảo vệ khu vực Admin (`src/middleware.ts`)
```typescript
import { NextResponse, type NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  const hasSession = request.cookies.has('accessToken') || request.cookies.has('refreshToken');

  if (request.nextUrl.pathname.startsWith('/admin') && !hasSession) {
    const loginUrl = new URL('/login', request.url);
    loginUrl.searchParams.set('redirect', request.nextUrl.pathname);
    return NextResponse.redirect(loginUrl);
  }

  return NextResponse.next();
}

export const config = {
  matcher: ['/admin/:path*'],
};
```

---

## V. TIÊU CHÍ TỰ ĐÁNH GIÁ (RUBRIC ĐẠT CHUẨN MIDDLE)

- [ ] Chạy `npm run build` thành công, kiểm tra cột **First Load JS** không bị phình to do đặt `"use client"` sai ở layout cha.
- [ ] Vào `/products`: Danh sách chính render ngay lập tức trong khi widget phụ vẫn đang hiển thị Skeleton (`<Suspense>`).
- [ ] Vào `/admin/products` ở tab ẩn danh (chưa có Cookie): bị chặn ngay tại Edge và chuyển sang `/login?redirect=/admin/products`.
- [ ] Thêm sản phẩm ở Admin $\rightarrow$ quay lại `/products` thấy sản phẩm mới xuất hiện ngay nhờ `revalidateTag('products')`.
- [ ] View Page Source (`Ctrl + U`) ở `/products/[slug]`: thấy đầy đủ `<title>` và thẻ `<meta property="og:title">` sinh động từ `generateMetadata`.
