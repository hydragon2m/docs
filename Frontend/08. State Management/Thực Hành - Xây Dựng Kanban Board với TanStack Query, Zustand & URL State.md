Bài thực hành này kiểm tra năng lực quan trọng nhất của một **Middle Frontend Engineer** về quản lý trạng thái: **không nhét mọi thứ vào một global store**, mà phân bổ đúng công cụ cho đúng loại State (Server State, Client UI State, URL State và Form State).

---

## I. MỤC TIÊU KỸ THUẬT (MIDDLE FE CHECKLIST)

* **Server State (`@tanstack/react-query`):** Quản lý dữ liệu bảng công việc, `queryKey` chuẩn phân cấp, **Optimistic Update** khi chuyển cột thẻ và **Rollback** tự động nếu API thất bại.
* **Client UI State (`zustand`):** Quản lý trạng thái giao diện thuần (Sidebar đóng/mở, chế độ xem Compact/Expanded, thẻ đang được chọn) bằng selector tránh re-render thừa.
* **URL State (`searchParams`):** Đồng bộ từ khóa tìm kiếm, người được giao (`?assignee=...&priority=HIGH`) lên URL để F5 hoặc copy link gửi đồng nghiệp vẫn giữ nguyên bộ lọc.
* **Form State (`react-hook-form` + `zod`):** Form tạo/sửa task không re-render toàn form mỗi lần gõ phím.

---

## II. YÊU CẦU CHỨC NĂNG (MINI KANBAN BOARD)

1. **Hiển thị 3 cột trạng thái:** `TODO`, `IN_PROGRESS`, `DONE` nạp từ Mock API (giả lập độ trễ 600ms và tỷ lệ lỗi ngẫu nhiên 20% để kiểm chứng Rollback).
2. **Chuyển trạng thái Task (Optimistic UI):** Khi bấm chuyển task từ `TODO` $\rightarrow$ `IN_PROGRESS`, giao diện cập nhật **ngay lập tức (0ms)**. Nếu API trả lỗi, thẻ tự động nhảy về cột `TODO` và hiện Toast thông báo lỗi.
3. **Bộ lọc đồng bộ URL:** Lọc theo `priority` và `search`. Khi reload trang (`F5`), kết quả lọc vẫn giữ nguyên.
4. **Thanh cài đặt UI (Zustand Persist):** Nút bật/tắt chế độ xem thu gọn (`compactMode`) lưu vào `localStorage` qua middleware `persist`.

---

## III. KHUNG MÃ NGUỒN CỐT LÕI

### 1. Tách biệt Zustand chỉ giữ Client UI State (`src/stores/useBoardUIStore.ts`)
```typescript
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface BoardUIState {
  compactMode: boolean;
  selectedTaskId: string | null;
  toggleCompactMode: () => void;
  setSelectedTaskId: (id: string | null) => void;
}

export const useBoardUIStore = create<BoardUIState>()(
  persist(
    (set) => ({
      compactMode: false,
      selectedTaskId: null,
      toggleCompactMode: () => set((s) => ({ compactMode: !s.compactMode })),
      setSelectedTaskId: (id) => set({ selectedTaskId: id }),
    }),
    {
      name: 'kanban-ui-prefs',
      partialize: (state) => ({ compactMode: state.compactMode }), // Chỉ persist cài đặt giao diện
    }
  )
);
```

### 2. Optimistic Update + Rollback với TanStack Query (`src/features/board/useMoveTask.ts`)
```typescript
import { useMutation, useQueryClient } from '@tanstack/react-query';

export type TaskStatus = 'TODO' | 'IN_PROGRESS' | 'DONE';

export interface Task {
  id: string;
  title: string;
  status: TaskStatus;
  priority: 'LOW' | 'MEDIUM' | 'HIGH';
}

export function useMoveTask(moveTaskApi: (id: string, status: TaskStatus) => Promise<Task>) {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: ({ id, status }: { id: string; status: TaskStatus }) => moveTaskApi(id, status),

    // 1. Chạy NGAY LẬP TỨC trước khi API trả về
    onMutate: async ({ id, status }) => {
      await queryClient.cancelQueries({ queryKey: ['tasks'] });

      // Lưu snapshot dữ liệu cũ để phòng trường hợp cần rollback
      const previousTasks = queryClient.getQueryData<Task[]>(['tasks']);

      // Cập nhật lạc quan vào cache
      queryClient.setQueryData<Task[]>(['tasks'], (old = []) =>
        old.map((task) => (task.id === id ? { ...task, status } : task))
      );

      return { previousTasks };
    },

    // 2. Nếu API lỗi -> khôi phục lại đúng trạng thái trước đó
    onError: (_err, _vars, context) => {
      if (context?.previousTasks) {
        queryClient.setQueryData(['tasks'], context.previousTasks);
      }
    },

    // 3. Luôn đồng bộ lại với server sau khi xong (thành công lẫn thất bại)
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: ['tasks'] });
    },
  });
}
```

---

## IV. TIÊU CHÍ TỰ ĐÁNH GIÁ (RUBRIC ĐẠT CHUẨN MIDDLE)

- [ ] **Không lưu dữ liệu API vào Zustand:** Toàn bộ danh sách tasks được quản lý 100% bởi TanStack Query cache.
- [ ] **Dùng Atomic Selector trong Zustand:** Component chỉ subscribe đúng field cần dùng (`useBoardUIStore(s => s.compactMode)`), không destructure toàn store.
- [ ] **Test Rollback thành công:** Bật chế độ giả lập API lỗi $\rightarrow$ chuyển cột task $\rightarrow$ thấy thẻ nhảy sang cột mới rồi tự quay về cột cũ mượt mà khi API trả lỗi `500`.
- [ ] **URL là Single Source of Truth cho Filter:** Copy URL `?priority=HIGH&q=auth` dán sang tab mới vẫn hiển thị đúng danh sách đã lọc.
