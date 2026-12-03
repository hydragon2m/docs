Bài thực hành này giúp bạn lắp ghép hoàn chỉnh phần "xương sống" của một ứng dụng Frontend cấp doanh nghiệp: tổ chức thư mục **Feature-Based**, tầng **API Client thuần HttpOnly Cookie** có hàng đợi Silent Refresh, phân quyền **RBAC**, và phủ đủ 2 tầng kiểm thử (**Unit Test với Vitest + RTL** và **E2E Test với Playwright**).

---

## I. MỤC TIÊU KỸ THUẬT (MIDDLE FE CHECKLIST)

* Tổ chức dự án theo **Feature-Based Architecture** (không import chéo nội bộ giữa các feature, chỉ đi qua file `index.ts` công khai).
* Xây dựng tầng HTTP Client (`apiClient`) dùng **HttpOnly Cookie** (`withCredentials: true`) và **Queue Silent Refresh** xử lý đồng thời nhiều request bị `401`.
* Triển khai phân quyền hai lớp: Route Guard + UI `<RoleGuard>`.
* Viết **Unit Test** cho Hook/Component bằng **Vitest + React Testing Library** (mock API bằng MSW hoặc `vi.fn()`).
* Viết **E2E Test** luồng đăng nhập $\rightarrow$ kiểm tra HttpOnly Cookie $\rightarrow$ truy cập trang Admin bằng **Playwright**.

---

## II. CẤU TRÚC THƯ MỤC FEATURE-BASED CHUẨN

```text
src/
├── app/                         # Router, Providers (QueryClient, ErrorBoundary)
├── shared/                      # Thành phần dùng chung toàn dự án
│   ├── api/apiClient.ts         # Axios withCredentials: true + Silent Refresh Queue
│   ├── components/RoleGuard.tsx
│   └── utils/
└── features/                    # Tách theo nghiệp vụ (Domain)
    ├── auth/
    │   ├── api/authApi.ts
    │   ├── components/LoginForm.tsx
    │   ├── components/LoginForm.test.tsx  # Unit Test (Vitest + RTL)
    │   └── index.ts                       # Public API của feature
    └── users/
        ├── api/usersApi.ts
        ├── components/UserList.tsx
        └── index.ts
e2e/
└── auth-flow.spec.ts            # E2E Test (Playwright)
```

---

## III. BÀI TẬP THỰC HÀNH CỐT LÕI

### 1. Unit Test cho `RoleGuard` bằng Vitest & React Testing Library
```tsx
// File: src/shared/components/RoleGuard.test.tsx
import { render, screen } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import { RoleGuard } from './RoleGuard';

describe('RoleGuard', () => {
  it('hiển thị nút Xóa khi user có quyền admin', () => {
    render(
      <RoleGuard currentRole="admin" allowedRoles={['admin']}>
        <button>Xóa người dùng</button>
      </RoleGuard>
    );

    expect(screen.getByRole('button', { name: 'Xóa người dùng' })).toBeInTheDocument();
  });

  it('ẩn nút Xóa và hiện fallback khi user chỉ có quyền viewer', () => {
    render(
      <RoleGuard
        currentRole="viewer"
        allowedRoles={['admin']}
        fallback={<p>Không đủ quyền</p>}
      >
        <button>Xóa người dùng</button>
      </RoleGuard>
    );

    expect(screen.queryByRole('button', { name: 'Xóa người dùng' })).not.toBeInTheDocument();
    expect(screen.getByText('Không đủ quyền')).toBeInTheDocument();
  });
});
```

### 2. E2E Test luồng Auth thuần Cookie với Playwright (`e2e/auth-flow.spec.ts`)
```typescript
import { test, expect } from '@playwright/test';

test.describe('Luồng Xác thực & Phân quyền chuẩn HttpOnly Cookie', () => {
  test('đăng nhập thành công, set HttpOnly cookie và mở được trang Dashboard', async ({ page, context }) => {
    await page.goto('http://localhost:3000/login');

    await page.getByLabel('Email').fill('admin@example.com');
    await page.getByLabel('Mật khẩu').fill('Password123@');
    await page.getByRole('button', { name: /đăng nhập/i }).click();

    await expect(page).toHaveURL(/\/dashboard/);

    // Kiểm chứng token nằm trong HttpOnly Cookie (JS document.cookie không đọc được)
    const cookies = await context.cookies();
    const accessCookie = cookies.find((c) => c.name === 'accessToken');
    expect(accessCookie?.httpOnly).toBe(true);

    const jsCookies = await page.evaluate(() => document.cookie);
    expect(jsCookies).not.toContain('accessToken');
  });
});
```

---

## IV. TIÊU CHÍ TỰ ĐÁNH GIÁ (RUBRIC ĐẠT CHUẨN MIDDLE)

- [ ] Kích hoạt cùng lúc 3 API khi Access Token hết hạn: Network tab chỉ gửi **duy nhất 1 request** `POST /auth/refresh`, sau đó tự động retry đủ cả 3 API ban đầu thành công `200 OK`.
- [ ] Chạy `npx vitest run` pass 100% các test case của `RoleGuard`, `LoginForm` và `apiClient` interceptor.
- [ ] Chạy `npx playwright test` pass luồng đăng nhập, kiểm chứng được `accessToken` là `HttpOnly` và bị ẩn khỏi `document.cookie`.
- [ ] Chạy Lighthouse trên bản build Production: **LCP < 2.5s**, **CLS < 0.1**, không có cảnh báo Accessibility nghiêm trọng.
