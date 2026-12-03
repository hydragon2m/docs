Bài thực hành cuối cùng này đưa bạn chạm ngưỡng **Middle $\rightarrow$ Senior Frontend**: chia sẻ code giữa **Web (Next.js/React)** và **Mobile Android (React Native/Expo)** trong cùng một **Turborepo Monorepo**, viết **Generic TypeScript Component** chặt chẽ, thiết lập **GitHub Actions CI/CD** và tích hợp **Sentry Error Tracking**.

---

## I. MỤC TIÊU KỸ THUẬT (MIDDLE $\rightarrow$ SENIOR CHECKLIST)

* Thiết kế **Monorepo bằng Turborepo + pnpm workspaces**: chia sẻ chung types, Zod schemas và business logic giữa Web và Android app mà không cần copy-paste.
* Viết **Strict TypeScript Generic Component** (`<DataTable<T>>`) với ràng buộc kiểu (`keyof T`) và zero `any`.
* Cấu hình pipeline **CI tự động bằng GitHub Actions**: tự động chạy `typecheck`, `lint`, `test` và `build` cho mọi Pull Request (tận dụng Turborepo caching).
* Tích hợp **Sentry** để bắt lỗi Runtime kèm Source Maps và gắn ngữ cảnh người dùng (`Sentry.setUser`).

---

## II. KIẾN TRÚC MONOREPO CHIA SẺ WEB + ANDROID

```text
my-fullstack-monorepo/
├── apps/
│   ├── web/                     # Next.js / React Vite
│   └── mobile/                  # React Native Expo (Android)
├── packages/
│   ├── shared/                  # Chia sẻ TypeScript types, Zod schemas, formatCurrency()
│   │   ├── src/
│   │   │   ├── schemas/order.ts
│   │   │   └── index.ts
│   │   └── package.json         # "@repo/shared"
│   └── ui/                      # Thư viện Web UI Generic Components ("@repo/ui")
├── .github/
│   └── workflows/
│       └── ci.yml               # Pipeline CI tự động
├── pnpm-workspace.yaml
└── turbo.json
```

---

## III. KHUNG MÃ NGUỒN CỐT LÕI

### 1. Cấu hình `turbo.json`
```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": [".next/**", "dist/**"]
    },
    "typecheck": {
      "dependsOn": ["^typecheck"]
    },
    "lint": {},
    "test": {}
  }
}
```

### 2. Generic DataTable chuẩn TypeScript Strict (`packages/ui/src/DataTable.tsx`)
```tsx
import React from 'react';

export interface ColumnDef<T> {
  key: keyof T;
  header: string;
  render?: (value: T[keyof T], row: T) => React.ReactNode;
}

interface DataTableProps<T extends { id: string | number }> {
  data: T[];
  columns: ColumnDef<T>[];
  emptyMessage?: string;
}

export function DataTable<T extends { id: string | number }>({
  data,
  columns,
  emptyMessage = 'Không có dữ liệu',
}: DataTableProps<T>) {
  if (data.length === 0) {
    return <p className="py-8 text-center text-sm text-slate-500">{emptyMessage}</p>;
  }

  return (
    <table className="w-full border-collapse text-left text-sm">
      <thead className="border-b bg-slate-50">
        <tr>
          {columns.map((col) => (
            <th key={String(col.key)} className="px-4 py-3 font-semibold text-slate-700">
              {col.header}
            </th>
          ))}
        </tr>
      </thead>
      <tbody className="divide-y">
        {data.map((row) => (
          <tr key={row.id} className="hover:bg-slate-50">
            {columns.map((col) => {
              const rawValue = row[col.key];
              return (
                <td key={String(col.key)} className="px-4 py-3">
                  {col.render ? col.render(rawValue, row) : String(rawValue)}
                </td>
              );
            })}
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```

### 3. Pipeline CI tự động trên GitHub Actions (`.github/workflows/ci.yml`)
```yaml
name: Frontend CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  quality-gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
        with:
          version: 9
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'pnpm'

      - run: pnpm install --frozen-lockfile
      - run: pnpm turbo run typecheck lint test build
```

---

## IV. TIÊU CHÍ TỰ ĐÁNH GIÁ (RUBRIC ĐẠT CHUẨN MIDDLE $\rightarrow$ SENIOR)

- [ ] Sửa một Zod schema trong `packages/shared` $\rightarrow$ cả `apps/web` lẫn `apps/mobile` (Android) lập tức nhận kiểu TypeScript mới và báo lỗi compile nếu có trường không khớp.
- [ ] Component `<DataTable<User>>` báo lỗi đỏ ngay lúc gõ nếu truyền `key: 'wrongField'` không tồn tại trong interface `User`.
- [ ] Chạy `pnpm turbo run build` lần thứ 2 hiển thị **`FULL TURBO`** (cache hit) trong < 1 giây.
- [ ] Tạo 1 lỗi cố tình ở Pull Request $\rightarrow$ GitHub Actions chặn merge và báo đỏ chính xác bước fail (`typecheck` hoặc `test`).
