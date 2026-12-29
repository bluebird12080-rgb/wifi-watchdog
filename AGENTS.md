# Hướng dẫn dự án Wi-Fi Watchdog

## Bối cảnh
- Phát triển trên PC đang mở dự án này.
- Máy đích là một laptop khác chạy Windows 10.
- Chưa xác định đầy đủ nguyên nhân mất kết nối.
- Mục tiêu là thực hành quy trình và tạo công cụ có thể kiểm chứng.

## Trạng thái
- Đang thiết lập nền dự án.
- Chưa được triển khai chức năng reconnect.

## Giới hạn hành động
- Không thay đổi kết nối hoặc cấu hình mạng trên PC phát triển.
- Không đọc hoặc xuất mật khẩu Wi-Fi.
- Không tự cài tác vụ khởi động, service hoặc công cụ chạy nền.
- Trước khi thử thao tác có thể ngắt mạng trên laptop,
  phải nêu thao tác, ảnh hưởng và chờ người dùng đồng ý.
- Không tự gửi dữ liệu riêng tư hoặc thay đổi dịch vụ bên ngoài.

## Yêu cầu về bằng chứng
- Phân biệt thông tin đã xác minh với giả định.
- Báo rõ đã sửa gì, chạy kiểm tra gì và kết quả thực tế.
- Kiểm tra chưa chạy được phải ghi là chưa xác minh.
- Không coi test mô phỏng trên PC là bằng chứng
  reconnect đã hoạt động trên laptop Windows 10.

## Quy trình làm việc
- Đọc `docs/workflow.md`, `docs/roles.md` và `docs/project-state.md`
  khi bắt đầu công việc dự án.
- Khi bắt đầu một đợt công việc hoặc nhiệm vụ, nêu giai đoạn hiện tại,
  vai trò đảm nhiệm, phạm vi được phép và đầu ra cần bàn giao.
- Cập nhật trạng thái và liên kết bằng chứng trong `docs/project-state.md`
  sau mỗi nhiệm vụ.
- Chỉ ghi quyết định đã xác nhận khi có nguồn xác nhận rõ ràng.
- Khi kết thúc giai đoạn, đối chiếu điều kiện cổng,
  liệt kê bằng chứng và điểm còn thiếu.
- Không tự đánh dấu cổng đạt nếu thiếu bằng chứng bắt buộc
  và không bịa kết quả kiểm tra.
- Việc sửa tài liệu thiết lập hiện tại không đồng nghĩa
  dự án đã qua G0 hoặc được phép viết chức năng reconnect.