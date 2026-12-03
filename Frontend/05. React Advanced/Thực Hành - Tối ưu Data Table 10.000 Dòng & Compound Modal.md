Bài thực hành này rèn luyện kỹ năng tối ưu hiệu năng React ở cấp độ **Middle Frontend**: xử lý tập dữ liệu lớn (10.000 bản ghi) mượt mà 60 FPS không giật lag khi gõ tìm kiếm, kết hợp thiết kế **Compound Component Modal** sử dụng Portal.

---

## I. MỤC TIÊU KỸ THUẬT (MIDDLE FE CHECKLIST)

* Phân tách đúng khi nào cần và không cần `React.memo`, `useMemo`, `useCallback`.
* Dùng **`useDeferredValue`** / **`useTransition`** để ưu tiên phản hồi phím gõ (input) trước tác vụ lọc mảng nặng.
* Áp dụng **Windowing / Virtualization** (`@tanstack/react-virtual`) để DOM luôn chỉ render ~20 dòng thay vì 10.000 dòng.
* Xây dựng **Compound Component (`<Modal>`)** dùng `createPortal`, hỗ trợ đóng bằng phím `Escape`, click backdrop và khóa cuộn nền.
* Viết Custom Hook **`useDebounce`** chuẩn TypeScript có cleanup timer.

---

## II. YÊU CẦU CHỨC NĂNG

Xây dựng màn hình **Quản lý 10.000 Giao dịch (Transaction Explorer)** gồm:
1. **Thanh tìm kiếm & Bộ lọc trạng thái:** Gõ từ khóa theo tên/mã giao dịch và lọc theo `ALL | SUCCESS | PENDING | FAILED`. Khi gõ liên tục, ô input **không được trễ/khựng**.
2. **Bảng dữ liệu ảo hóa (Virtualized Table):** Hiển thị 10.000 dòng dữ liệu giả lập, cuộn mượt 60 FPS.
3. **Chọn nhiều dòng (Bulk Selection):** Tick chọn từng dòng mà **chỉ dòng được tick bị re-render** (kiểm chứng bằng React DevTools Profiler).
4. **Chi tiết giao dịch bằng Compound Modal:** Click vào 1 dòng sẽ mở `<Modal>` render qua `ReactDOM.createPortal` vào `#modal-root`.

---

## III. CẤU TRÚC THƯ MỤC ĐỀ XUẤT

```text
src/
├── data/
│   └── mockTransactions.ts      # Hàm sinh 10.000 giao dịch mẫu
├── hooks/
│   └── useDebounce.ts           # Custom hook debounce
├── components/
│   ├── Modal/
│   │   └── Modal.tsx            # Compound Component + Portal
│   └── TransactionTable/
│       ├── TransactionRow.tsx   # Memoized row component
│       └── TransactionTable.tsx # Virtualized list + useDeferredValue
└── App.tsx
```

---

## IV. KHUNG MÃ NGUỒN CỐT LÕI

### 1. Custom Hook `useDebounce` (`src/hooks/useDebounce.ts`)
```typescript
import { useEffect, useState } from 'react';

export function useDebounce<T>(value: T, delay = 250): T {
  const [debouncedValue, setDebouncedValue] = useState<T>(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer); // Bắt buộc cleanup tránh memory leak
  }, [value, delay]);

  return debouncedValue;
}
```

### 2. Compound Component Modal với Portal (`src/components/Modal/Modal.tsx`)
```tsx
import React, { createContext, useContext, useEffect } from 'react';
import { createPortal } from 'react-dom';

interface ModalContextType {
  onClose: () => void;
}

const ModalContext = createContext<ModalContextType | null>(null);

function useModalContext() {
  const ctx = useContext(ModalContext);
  if (!ctx) throw new Error('Modal sub-components phải nằm bên trong <Modal>');
  return ctx;
}

interface ModalProps {
  isOpen: boolean;
  onClose: () => void;
  children: React.ReactNode;
}

export function Modal({ isOpen, onClose, children }: ModalProps) {
  useEffect(() => {
    if (!isOpen) return;
    const handleKeyDown = (e: KeyboardEvent) => {
      if (e.key === 'Escape') onClose();
    };
    document.body.style.overflow = 'hidden';
    window.addEventListener('keydown', handleKeyDown);
    return () => {
      document.body.style.overflow = '';
      window.removeEventListener('keydown', handleKeyDown);
    };
  }, [isOpen, onClose]);

  if (!isOpen) return null;

  return createPortal(
    <ModalContext.Provider value={{ onClose }}>
      <div
        className="fixed inset-0 z-50 flex items-center justify-center bg-black/50 p-4"
        onClick={onClose}
        role="dialog"
        aria-modal="true"
      >
        <div
          className="w-full max-w-lg rounded-xl bg-white p-6 shadow-xl"
          onClick={(e) => e.stopPropagation()}
        >
          {children}
        </div>
      </div>
    </ModalContext.Provider>,
    document.body
  );
}

Modal.Header = function ModalHeader({ children }: { children: React.ReactNode }) {
  const { onClose } = useModalContext();
  return (
    <div className="mb-4 flex items-center justify-between border-b pb-3">
      <h3 className="text-lg font-bold text-slate-900">{children}</h3>
      <button onClick={onClose} aria-label="Đóng modal" className="text-slate-500 hover:text-slate-800">
        ✕
      </button>
    </div>
  );
};

Modal.Body = function ModalBody({ children }: { children: React.ReactNode }) {
  return <div className="text-sm text-slate-700">{children}</div>;
};
```

### 3. Tối ưu Lọc + Render dòng (`TransactionRow.tsx` & `TransactionTable.tsx`)
```tsx
// Gợi ý luồng tối ưu trong TransactionTable.tsx:
const [query, setQuery] = useState('');
const deferredQuery = useDeferredValue(query); // Nhường ưu tiên cho input
const isStale = query !== deferredQuery;

const filtered = useMemo(() => {
  const q = deferredQuery.trim().toLowerCase();
  return transactions.filter((tx) => {
    const matchStatus = status === 'ALL' || tx.status === status;
    const matchText = !q || tx.code.toLowerCase().includes(q) || tx.customer.toLowerCase().includes(q);
    return matchStatus && matchText;
  });
}, [transactions, deferredQuery, status]);

// Kết hợp useCallback để giữ nguyên tham chiếu hàm truyền xuống React.memo(TransactionRow)
const handleToggleSelect = useCallback((id: string) => {
  setSelectedIds((prev) => {
    const next = new Set(prev);
    next.has(id) ? next.delete(id) : next.add(id);
    return next;
  });
}, []);
```

---

## V. TIÊU CHÍ TỰ ĐÁNH GIÁ (RUBRIC ĐẠT CHUẨN MIDDLE)

- [ ] Mở **Chrome DevTools $\rightarrow$ Elements**: Số lượng thẻ dòng giao dịch trong DOM luôn `< 30` kể cả khi tổng dữ liệu là 10.000.
- [ ] Mở **React DevTools Profiler** (bật *"Highlight updates"*): Khi tick chọn 1 dòng, các dòng còn lại **không nhấp nháy re-render**.
- [ ] Gõ nhanh liên tục 20 ký tự vào ô tìm kiếm: không bị drop frame, hiển thị mờ nhẹ (`opacity-60`) khi `isStale === true`.
- [ ] Nhấn `Escape` hoặc click ra ngoài backdrop sẽ đóng Modal và khôi phục cuộn trang.
- [ ] **Thử thách nâng cao:** Thay thế Modal tạo giao dịch mới bằng **React 19 `useActionState`** + **`useOptimistic`**.
