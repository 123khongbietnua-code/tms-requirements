# TMS Requirements

> Cổng thông tin quản lý yêu cầu, công việc và truy vết cho dự án TMS.

## Bắt đầu

- Tạo yêu cầu bằng một trong bốn [issue template](.github/ISSUE_TEMPLATE/): Feature Request, User Story, Bug Report hoặc Change Request.
- Dùng taxonomy trong [labels.yml](.github/labels.yml).
- Theo dõi tiến độ trên GitHub Projects với sáu trạng thái: Backlog → In Analysis → Specified → In Dev → In Review → Done.
- Chia kế hoạch theo ba milestone: Phase 1 (MVP, tháng 1–4), Phase 2 (Enhanced, tháng 5–8), Phase 3 (Advanced, tháng 9–12).
- Duy trì quan hệ yêu cầu–Epic–Story–Task trong [ma trận truy vết](docs/traceability-matrix.md) và Wiki page `Traceability Matrix`.

## Cách liên kết công việc

- Epic đại diện cho một nhóm NEED/FEAT.
- User Story ghi nhận một UC và liên kết về Epic/NEED cha.
- Task ghi nhận một SUPL và được liên kết từ Story bằng task list: `- [ ] #<issue>`.
- Mỗi issue nên có nhãn loại, mã NEED khi phù hợp, ưu tiên P0–P3, trạng thái và khía cạnh FURPS+ liên quan.

## Cấu hình GitHub

- Tạo labels theo [taxonomy](.github/labels.yml).
- Dùng hướng dẫn [board và automation](docs/board-automation.md) để cấu hình sáu cột và ba quy tắc tự động.
- Tạo Wiki page `Traceability Matrix` từ khung trong `docs/traceability-matrix.md`.

## Trạng thái khởi tạo

Đây là bộ khung; chưa có issue nghiệp vụ mẫu. Thêm yêu cầu của dự án trước khi điền các hàng trong ma trận truy vết.
