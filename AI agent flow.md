# Sổ tay AI Agent Workflow (5 Stage — State-driven)

Tài liệu hướng dẫn nhanh cách vận hành luồng AI Agent bằng file Markdown theo từng stage cho dự án `time-attendance` (dùng tốt cho Codex trên Ubuntu chạy 1 session và review chéo với Antigravity).

---

## 1. Cấu trúc thư mục `.agent/`

> Thư mục `.agent/` đã được thêm vào `.git/info/exclude` nên không xuất hiện trong `git status` và không thể bị commit nhầm lên MR.

```text
.agent/
├── README.md                  # Hướng dẫn nhanh
├── rules/                     # Bộ luật dùng chung (Single Source of Truth)
│   ├── project-rules.md       # Rule kỹ thuật: Timezone/Legacy UTC, Lock/Transaction, Stateful Test, Diff < 800 LOC
│   ├── mr-review-workflow.md  # Quy trình Phase 1 (AI Agent) & Phase 2 (Human Review / Code Freeze)
│   ├── commit.md              # Quy ước commit & Git safety
│   ├── jira.md                # Quy ước tạo Story / Sub-task / Task
│   ├── ability.md             # Quy ước AuthX / CASL
│   └── abilityService.md      # Quy ước AbilityService
├── workflows/                 # 5 Stage Playbook (khóa rõ Read-only vs Write)
│   ├── plan.md                # 01 · PLAN       (Read-only) -> plan.md
│   ├── implement.md           # 02 · IMPLEMENT  (Code+Test) -> implementation.md
│   ├── review.md              # 03 · REVIEW     (Read-only) -> review-report.md
│   ├── fix-review.md          # 04 · FIX        (Code+Test) -> fix-report.md
│   └── verify.md              # 05 · VERIFY     (Read-only) -> verify-report.md
└── tasks/                     # State lưu theo từng Jira task (không phụ thuộc trí nhớ chat)
    ├── ACTIVE_TASK.md         # Ghi mã task đang làm (VD: TA-455)
    ├── _template/             # Mẫu chuẩn cho task mới
    └── <TASK_ID>/
        ├── requirement.md
        ├── plan.md
        ├── implementation.md
        ├── review-report.md
        ├── agent-review.md
        ├── human-review.md
        ├── fix-report.md
        └── verify-report.md
```

---

## 2. Luồng A — Làm Task / Sub-task mới (VD: `TA-455`)

```mermaid
flowchart LR
    A["01 · plan.md<br/>(Read-only)"] -->|"Bạn duyệt plan"| B["02 · implement.md<br/>(Code + Test)"]
    B -->|"/new hoặc đổi model"| C["03 · review.md<br/>(Read-only độc lập)"]
    C -->|"CHANGES_REQUESTED"| D["04 · fix-review.md<br/>(Sửa + Test biên)"]
    D --> E["05 · verify.md<br/>(CI + Diff Gate)"]
    C -->|"PASS"| E
    E -->|"READY_TO_COMMIT"| F["Bạn commit & push"]
    E -->|"BLOCKED"| D
```

### Bước 1 — Lập kế hoạch (`plan.md`)
Dán thẳng nội dung Jira vào ô chat Codex:
```text
run .agent/workflows/plan.md
```
- Agent **tự tạo** `.agent/tasks/TA-455/`, **tự ghi** `TA-455` vào `ACTIVE_TASK.md`, lưu `requirement.md` và xuất `plan.md`.
- Bạn mở `plan.md` đọc và duyệt trước khi cho code.

### Bước 2 — Triển khai Code & Test (`implement.md`)
```text
run .agent/workflows/implement.md
```
- Agent code đúng phạm vi `plan.md`, viết test đúng biên, chạy `pnpm lint`, test liên quan, `pnpm build`, kiểm tra `< 800 LOC`, rồi xuất `implementation.md`.

### Bước 3 — Review độc lập (`review.md`)
- Trên Ubuntu (Codex 1 session): gõ `/new` (hoặc thoát mở lại `codex`) để xóa sạch context cũ, rồi chạy:
  ```text
  run .agent/workflows/review.md
  ```
- **Mẹo hay:** Với task nhạy cảm (lock, transaction, timezone, phân quyền), gửi lệnh trên cho **Antigravity** để 2 model khác nhau soi chéo.
- Agent chỉ đọc (cấm sửa code) và xuất `review-report.md` với Verdict `PASS` hoặc `CHANGES_REQUESTED`.

### Bước 4 — Sửa lỗi review (`fix-review.md`) *(nếu `CHANGES_REQUESTED`)*
```text
run .agent/workflows/fix-review.md
```
- Agent xử lý triệt để từng finding, bổ sung test biên và xuất `fix-report.md`.

### Bước 5 — Chốt & Verify trước khi commit (`verify.md`)
```text
run .agent/workflows/verify.md
```
- Agent chạy đủ `pnpm lint`, `pnpm test` (full suite), `pnpm build`, kiểm tra diff `< 800 LOC`, rồi xuất `verify-report.md` (`READY_TO_COMMIT` / `BLOCKED`) kèm lệnh `git add` / `git commit` cho bạn chốt.

---

## 3. Luồng B — Fix comment review trên GitLab MR

### Phase 1 (AI Agent Review) hoặc Phase 2 (Human Review)
1. Dán thẳng comment trên GitLab vào chat kèm mã task và loại review (`agent-review` hoặc `human-review`):
   ```text
   run .agent/workflows/fix-review.md
   TA-455 - human-review
   <dán comment GitLab vào đây>
   ```
   - Agent tự lưu vào `agent-review.md` hoặc `human-review.md`, cập nhật `ACTIVE_TASK.md`, đối chiếu đúng/sai bằng code thật, sửa code + test, và xuất `fix-report.md` kèm **commit message chuẩn** & **mẫu reply từng thread trên GitLab**.
2. Chốt lại trước khi commit & batch push:
   ```text
   run .agent/workflows/verify.md
   ```

---

## 4. Các quy tắc vận hành cần nhớ

| Tình huống | Cách xử lý |
| :--- | :--- |
| **Chuyển giữa nhiều task làm song song** | Đổi 1 dòng mã task trong `.agent/tasks/ACTIVE_TASK.md` |
| **Task đã merge xong** | Xóa thư mục `.agent/tasks/<TASK_ID>/` cho gọn |
| **Stage & Commit Git** | Luôn `git add <từng file cụ thể>`, tuyệt đối không `git add .` |
| **Giới hạn CI MR** | Tổng diff tính từ `merge-base` phải `< 800 LOC` |
| **Human Review phát hiện kiểu lỗi mới** | Thêm 1 gạch đầu dòng vào `.agent/rules/project-rules.md` để tất cả các stage sau tự động tránh |
