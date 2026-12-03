## I. KHÁI QUÁT (OVERVIEW)

### 1. Tại sao Git & Code Review là kỹ năng "lộ trình độ" nhanh nhất khi đi làm?
Trong môi trường công ty, không ai chỉ đánh giá bạn qua việc code chạy được trên máy cá nhân. Đồng nghiệp và Tech Lead đánh giá bạn mỗi ngày qua **lịch sử commit**, **cách xử lý conflict**, **chất lượng Pull Request (PR)** và **cách review code**.

Một kỹ sư Middle không bao giờ đẩy 1 commit nặng 2.000 dòng mang tên `"fix bug"`, không làm hỏng lịch sử nhánh `main`, và biết cách cứu code trong 30 giây khi gặp sự cố Git.

```mermaid
flowchart LR
    Main["Nhánh main (Production - Luôn chạy được)"] -->|"git checkout -b feat/..."| Feat["Nhánh tính năng ngắn hạn (1-3 ngày)"]
    Feat -->|"git rebase -i main"| Clean["Dọn commit sạch + Giải quyết Conflict"]
    Clean -->|"Mở Pull Request"| CI["CI Gate (Lint + Typecheck + Test)"]
    CI -->|"Code Review Approved"| Merge["Squash & Merge vào main"]
    Merge --> Deploy["Auto Deploy Staging / Production"]
```

---

## II. CHI TIẾT KỸ THUẬT (DETAILED DEEP DIVE)

### 1. Chiến lược Phân nhánh: Trunk-Based Development vs GitFlow
* **Trunk-Based Development (Chuẩn hiện đại cho Web/API):** Mọi dev tách nhánh ngắn hạn (`feat/...`, `fix/...`) từ `main`, merge về `main` trong 1–2 ngày, kết hợp **Feature Flags** để ẩn tính năng chưa xong. Ưu điểm: ít conflict, CI/CD liên tục.
* **GitFlow (`main` + `develop` + `release/*`):** Phù hợp cho **Mobile App (Android/iOS)** hoặc phần mềm cần duy trì nhiều phiên bản phát hành song song trên Store.

### 2. 5 lệnh Git "cứu mạng" bắt buộc thuộc ở level Middle
1. **`git rebase -i HEAD~5` (Interactive Rebase):** Gộp (`squash` / `fixup`) 5 commit lặt vặt (`"wip"`, `"fix typo"`) thành 1 commit gọn gàng trước khi mở PR.
2. **`git cherry-pick <commit-hash>`:** Nhặt đúng 1 commit sửa lỗi nóng (hotfix) từ nhánh `main` sang nhánh `release/v2.1` mà không kéo theo các tính năng khác.
3. **`git bisect` (Tìm kiếm nhị phân commit gây bug):** Khi phát hiện bug nhưng có tới 128 commit kể từ bản chạy ổn định gần nhất, `git bisect` chỉ cần tối đa **7 bước** ($\log_2 128$) để chỉ đích danh commit nào đã làm hỏng tính năng!
4. **`git reflog` (Cỗ máy thời gian cứu code):** Lỡ tay chạy `git reset --hard` hoặc xóa nhầm nhánh? Git vẫn lưu toàn bộ lịch sử di chuyển `HEAD` trong 30–90 ngày. Gõ `git reflog` $\rightarrow$ tìm hash trước lúc lỡ tay $\rightarrow$ `git checkout -b rescue <hash>` là lấy lại 100% code!
5. **`git push --force-with-lease`:** Sau khi `rebase` nhánh cá nhân cần force push, **tuyệt đối không dùng `--force`**. Dùng `--force-with-lease` để Git từ chối ghi đè nếu có đồng nghiệp vừa push commit mới lên cùng nhánh đó.

### 3. Quy chuẩn Conventional Commits & Pull Request
* **Format Commit:** `<type>(<scope>): <mô tả ngắn gọn>`
  * `feat(auth): implement silent refresh queue with httponly cookie`
  * `fix(android): handle hardware back button double tap on home`
  * `refactor(table): virtualize 10k rows with tanstack virtual`
* **Nguyên tắc vàng của Pull Request:**
  * Kích thước lý tưởng: **200–400 dòng thay đổi** (PR trên 1.000 dòng rất khó review và dễ lọt bug).
  * Luôn đính kèm: **Mục tiêu (Why)**, **Thay đổi chính (What)**, **Ảnh/Video minh họa UI** và **Cách test**.

---

## III. VÍ DỤ MINH HỌA VÀ PHÂN TÍCH CODE (CODE EXAMPLES & ANALYSIS)

### 1. Truy tìm đúng commit gây bug bằng `git bisect`
```bash
# 1. Bắt đầu phiên tìm kiếm nhị phân
git bisect start

# 2. Đánh dấu commit hiện tại đang bị lỗi
git bisect bad

# 3. Đánh dấu một commit/tag trong quá khứ chắc chắn còn chạy đúng
git bisect good v1.4.0

# 4. Git tự checkout commit ở giữa -> bạn chạy test rồi báo lại:
git bisect good   # nếu vẫn chạy đúng
# hoặc
git bisect bad    # nếu đã xuất hiện lỗi

# 5. Lặp lại vài bước -> Git in ra chính xác Commit Hash thủ phạm!
# Kết thúc phiên bisect và quay về nhánh ban đầu:
git bisect reset
```

### 2. Checklist Review Code chuẩn Middle (Dành cho người đi Review)
Khi review PR của đồng nghiệp, đừng chỉ soi dấu chấm phẩy (hãy để ESLint/Prettier làm việc đó). Hãy tập trung vào 5 điểm:
1. **Logic & Edge Cases:** Nếu mảng rỗng `[]`, `null`, mạng chậm, hoặc bấm nút Submit 2 lần liên tiếp (double-click) thì sao?
2. **Bảo mật:** Có lưu token vào `localStorage` không? Có lỗ hổng XSS (`dangerouslySetInnerHTML`), lộ biến `NEXT_PUBLIC_` không?
3. **Hiệu năng:** Có gây re-render thừa, thiếu cleanup trong `useEffect`, hay query N+1 ở Backend không?
4. **Tính dễ đọc & Bảo trì:** Đặt tên biến/hàm có rõ nghĩa không? Có tách nhỏ component/service hợp lý không?
5. **Giao tiếp tích cực:** Phân biệt rõ góp ý bắt buộc sửa (`[Blocker]`) và góp ý nhỏ (`[Nit]`).

---

## IV. LƯU Ý, CẠM BẪY VÀ QUY TẮC CỐT LÕI (PITFALLS & BEST PRACTICES)

### 1. Cạm bẫy chạy `git rebase` trên nhánh công cộng (`main`, `develop`)
* **Hậu quả:** `rebase` viết lại toàn bộ Commit Hash. Nếu chạy trên nhánh nhiều người đang dùng chung sẽ gây xung đột hàng loạt cho cả team.
* ✅ *Quy tắc vàng:* **Chỉ `rebase` nhánh cá nhân của mình**; không bao giờ `rebase` nhánh đã chia sẻ cho người khác.

---

## 💡 5 QUY TẮC VÀNG VỀ GIT & CODE REVIEW
1. **Không bao giờ dùng `git push --force`:** Luôn dùng `--force-with-lease`.
2. **Giữ PR nhỏ, tập trung 1 mục tiêu duy nhất:** Không trộn refactor format toàn dự án vào chung PR sửa bug.
3. **Tự review PR của chính mình trên GitHub trước khi tag đồng nghiệp:** Phát hiện sớm `console.log`, file thừa và code nháp.
4. **Dùng `git bisect` thay vì đoán mò khi tìm bug hồi quy (Regression Bug).**
5. **Nhớ `git reflog` là phao cứu sinh:** Gần như mọi thao tác lỡ tay trong Git đều khôi phục được miễn là bạn đã từng commit.
