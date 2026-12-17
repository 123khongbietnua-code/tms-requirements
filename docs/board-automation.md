# Project board và automation

## Board

Tạo GitHub Project gắn với repository `tms-requirements`, dùng trường `Status` dạng board với sáu cột theo thứ tự:

1. Backlog
2. In Analysis
3. Specified
4. In Dev
5. In Review
6. Done

Các tên trạng thái cũng có trong [taxonomy labels](../.github/labels.yml) để dùng nhất quán trong issue.

## Built-in automation

Thiết lập trong tab **Workflows** của GitHub Projects:

- Issue mới trong repository → tự động thêm vào project và đặt ở `Backlog`.
- Issue/item được đóng → chuyển `Status` sang `Done`.
- Pull request được merge → chuyển `Status` sang `In Review` theo yêu cầu bài tập.

Nếu giao diện GitHub hiện tại không cung cấp sự kiện `PR merged → In Review` trong built-in workflow, ghi nhận giới hạn đó và cấu hình quy tắc tương đương sau khi xác định Project ID/token; không lưu token trong repository.
