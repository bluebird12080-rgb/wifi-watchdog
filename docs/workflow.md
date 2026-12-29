# Quy trình làm việc dự án Wi-Fi Watchdog

Tài liệu này mô tả quy trình 5 giai đoạn (**Plan → Build → Verify → Integrate → Deliver**) và 5 cổng kiểm soát (**G0 → G4**) áp dụng cho dự án Wi-Fi Watchdog, tuân thủ các giới hạn hành động và yêu cầu bằng chứng trong `AGENTS.md`.

> **Nguyên tắc ghi nhận thông tin:** Mọi yêu cầu, thông số nghiệp vụ, công nghệ, ngưỡng kiểm thử hoặc quyết định chưa được người dùng xác nhận đều được ghi là **chưa chốt** và không được xem là yêu cầu đã duyệt.

---

## 1. Plan

### Đầu vào cần có
- Bối cảnh, trạng thái hiện tại, giới hạn hành động và yêu cầu bằng chứng từ `AGENTS.md`.
- Mô tả vấn đề mất kết nối thực tế trên laptop Windows 10 đích: **chưa chốt**.
- Mục tiêu phạm vi cho từng đợt (chẩn đoán/ghi log hay tính năng khác; lưu ý hiện chưa được triển khai chức năng reconnect): **chưa chốt**.
- Ràng buộc môi trường máy đích Windows 10 (quyền hạn tài khoản, phiên bản Windows, phần cứng Wi-Fi): **chưa chốt**.

### Công việc cần làm
- Làm rõ bài toán và phân tách rõ thông tin đã xác minh với giả định.
- Xác định phạm vi công việc của đợt hiện tại, các hạng mục không làm (out-of-scope) và rủi ro có thể gây ngắt mạng hoặc vi phạm giới hạn trong `AGENTS.md`.
- Xác định rõ **tiêu chí nghiệm thu của đợt hiện tại**, **kết quả mong đợi**, **cách kiểm chứng** và **môi trường kiểm chứng** (tách biệt rõ phần kiểm chứng trên PC phát triển và phần bắt buộc kiểm chứng trên laptop Windows 10).
- Liệt kê các hạng mục còn **chưa chốt** cần người dùng quyết định (thông số nghiệp vụ, công nghệ, kiến trúc, ngưỡng kiểm thử).

### Đầu ra phải bàn giao
- Tài liệu kế hoạch/đặc tả đợt làm việc (phạm vi, giả định, rủi ro, danh sách điểm **chưa chốt**): **chưa chốt** tên tệp và mẫu tài liệu cụ thể.
- Bản xác định **tiêu chí nghiệm thu của đợt hiện tại**, **kết quả mong đợi**, **cách kiểm chứng** và **môi trường kiểm chứng**.

### Điều kiện qua cổng G0 (cuối Plan – trước Build)
- **Bắt buộc có đầy đủ** 4 nội dung cho đợt hiện tại trước khi cho phép chuyển sang Build:
  1. Tiêu chí nghiệm thu của đợt hiện tại.
  2. Kết quả mong đợi.
  3. Cách kiểm chứng.
  4. Môi trường kiểm chứng.
- Người dùng đã duyệt phạm vi, kế hoạch và 4 nội dung bắt buộc nêu trên.
- Mọi điểm còn **chưa chốt** ảnh hưởng trực tiếp tới bước Build đã được chốt hoặc được người dùng đồng ý để mở có kiểm soát.
- Kế hoạch tuân thủ đầy đủ giới hạn hành động trong `AGENTS.md` (không đổi cấu hình mạng trên PC phát triển, không đọc/xuất mật khẩu Wi-Fi, không tự cài tác vụ khởi động/service/chạy nền, không gửi dữ liệu riêng tư hay đổi dịch vụ ngoài).
- Thông số nghiệp vụ và công nghệ cụ thể cho từng đợt: **chưa chốt**.

### Nếu không đạt G0 thì xử lý thế nào
- **Dừng, chưa chuyển sang Build.**
- Liệt kê rõ các nội dung bắt buộc còn thiếu (tiêu chí nghiệm thu, kết quả mong đợi, cách kiểm chứng, môi trường kiểm chứng) hoặc các điểm còn **chưa chốt**, gửi lại người dùng xác nhận và cập nhật kế hoạch cho đến khi đạt G0.

---

## 2. Build

### Đầu vào cần có
- Kế hoạch và bộ tiêu chí nghiệm thu/kiểm chứng đã qua cổng **G0** và được người dùng phê duyệt.
- Quyết định về ngôn ngữ, công nghệ, cấu trúc thư mục mã nguồn: **chưa chốt**.
- Bộ quy ước code, cấu hình, định dạng log: **chưa chốt**.

### Công việc cần làm
- Xây dựng mã nguồn, script hoặc tài liệu kỹ thuật đúng phạm vi đã duyệt tại G0 (không tự ý mở rộng sang reconnect khi chưa được cho phép).
- Viết test phù hợp với phạm vi thay đổi (loại test và công cụ cụ thể: **chưa chốt**).
- Thực hiện kiểm tra ban đầu trong giới hạn an toàn trên PC phát triển (không thay đổi kết nối/cấu hình mạng trên PC, không đọc/xuất mật khẩu Wi-Fi, không tự cài tác vụ chạy nền/khởi động/service).
- Chuẩn bị `diff` thay đổi, lưu bằng chứng kiểm tra ban đầu, và ghi rõ danh sách các kiểm tra chưa chạy kèm lý do.

### Đầu ra phải bàn giao
- Mã nguồn/công cụ đúng phạm vi G0 (cấu trúc tệp cụ thể: **chưa chốt**).
- `diff` toàn bộ thay đổi đã thực hiện.
- Test phù hợp cho phần vừa xây dựng.
- Bằng chứng kiểm tra ban đầu (lệnh/cách chạy và kết quả thực tế).
- Danh sách các kiểm tra chưa chạy và lý do cụ thể (ví dụ: yêu cầu chạy trên laptop Windows 10 đích hoặc ngoài phạm vi an toàn trên PC phát triển).

### Điều kiện qua cổng G1 (cuối Build – trước Verify)
- Các hạng mục trong phạm vi G0 đã được xây dựng đầy đủ, không vượt phạm vi đã duyệt và không vi phạm giới hạn hành động trong `AGENTS.md`.
- Đã bàn giao đủ: `diff` thay đổi, test phù hợp và bằng chứng kiểm tra ban đầu.
- Đã ghi rõ mọi kiểm tra chưa chạy và lý do tương ứng; không bỏ sót hoặc che giấu hạng mục chưa chạy.
- Mã nguồn/công cụ sẵn sàng cho bước Verify trong môi trường an toàn.
- Tiêu chí kỹ thuật chi tiết bổ sung (ví dụ: công cụ lint/format, cấu hình build): **chưa chốt**.

### Nếu không đạt G1 thì xử lý thế nào
- **Ở lại giai đoạn Build, chưa chuyển sang Verify.**
- Bổ sung `diff`, test phù hợp, bằng chứng kiểm tra ban đầu hoặc sửa các lỗi cú pháp/logic/vi phạm giới hạn `AGENTS.md`.
- Nếu phát hiện yêu cầu mâu thuẫn hoặc phát sinh ngoài phạm vi đã duyệt, quay lại **Plan** để cập nhật và chốt lại **G0** với người dùng.

---

## 3. Verify

### Đầu vào cần có
- Sản phẩm, `diff`, test phù hợp, bằng chứng kiểm tra ban đầu và danh sách kiểm tra chưa chạy đã qua cổng **G1**.
- Tiêu chí nghiệm thu, kết quả mong đợi, cách kiểm chứng và môi trường kiểm chứng đã chốt tại **G0**.
- Bộ kịch bản kiểm thử chi tiết (unit test, mô phỏng trên PC, kịch bản kiểm tra an toàn): **chưa chốt**.

### Công việc cần làm
- Chạy đầy đủ các bài kiểm tra bắt buộc được phép trên PC phát triển (không thay đổi kết nối/cấu hình mạng của PC).
- Đối chiếu kết quả thực tế với kết quả mong đợi đã chốt tại G0.
- Ghi nhận đầy đủ bằng chứng kiểm tra: lệnh đã chạy, kết quả thực tế, lỗi phát hiện (nếu có).
- Ghi rõ mọi hạng mục chưa chạy được (đặc biệt là kiểm chứng trên laptop Windows 10) là **chưa xác minh**.
- Không suy diễn kết quả test mô phỏng trên PC thành bằng chứng hoạt động thực tế trên laptop Windows 10.

### Đầu ra phải bàn giao
- Báo cáo kết quả kiểm tra (đã sửa gì, chạy kiểm tra gì, kết quả thực tế, mục nào **chưa xác minh**).
- Danh sách lỗi phát hiện (phân loại lỗi chặn và lỗi không chặn nếu có).

### Điều kiện qua cổng G2 (cuối Verify – trước Integrate)
- Toàn bộ kiểm tra bắt buộc trong phạm vi Verify đã chạy và đạt kết quả mong đợi, có bằng chứng rõ ràng.
- **Không còn lỗi chặn** và **không có kiểm tra bắt buộc nào chưa đạt**; trường hợp mới chỉ **"đã có hướng xử lý"** **không được thay thế cho việc đã xác minh**.
- Các hạng mục chưa thể kiểm tra trên máy đích được ghi nhận minh bạch là **chưa xác minh**, không đánh tráo bằng kết quả mô phỏng trên PC.
- Ngưỡng định lượng (ví dụ: ngưỡng coverage, chỉ số hiệu năng): **chưa chốt**.

### Nếu không đạt G2 thì xử lý thế nào
- **Không chuyển sang Integrate.**
- Nếu có lỗi chặn hoặc kiểm tra bắt buộc chưa đạt: quay lại **Build** để sửa triệt để, chạy lại kiểm tra và xác minh lại từ **G1 → Verify** (không cho qua chỉ vì đã có hướng xử lý).
- Nếu do thiếu tiêu chí hoặc sai giả định ban đầu: quay lại **Plan** để làm rõ với người dùng và chốt lại **G0**.

---

## 4. Integrate

> **Lưu ý:** Phần này chỉ mô tả quy trình tích hợp chuẩn; hiện tại **chưa thực hiện thao tác GitHub** (tạo repo, mở PR, cấu hình CI hay merge thực tế).

### Đầu vào cần có
- Sản phẩm và báo cáo bằng chứng đã qua cổng **G2**.
- Quy ước Git (chiến lược nhánh, quy ước commit), mẫu PR, quy trình CI và quy tắc merge: **chưa chốt**.
- Quy ước định danh bản phát hành (version/tag/commit hash): **chưa chốt**.
- Danh sách thao tác dự kiến chạy trên laptop Windows 10 (kèm đánh giá nguy cơ ngắt mạng): **chưa chốt**.

### Công việc cần làm
- Quản lý thay đổi bằng **Git** theo nhánh làm việc sạch, tách biệt rõ phạm vi đợt hiện tại (chi tiết chiến lược nhánh: **chưa chốt**).
- Tạo **Pull Request (PR)** đính kèm mô tả thay đổi, `diff`, bằng chứng Verify từ G2 và danh sách mục còn **chưa xác minh**.
- Chạy kiểm tra **CI** tự động trên PR (danh sách job/check CI cụ thể: **chưa chốt**).
- Thực hiện review và **merge** theo đúng **quy tắc merge** đã chốt (điều kiện phê duyệt, điều kiện CI pass, giải quyết xung đột: **chưa chốt**).
- Thực hiện **kiểm tra trên phiên bản tích hợp** (sau khi ghép nối/merge trên nhánh tích hợp) để xác nhận không phát sinh lỗi tích hợp, không phụ thuộc môi trường riêng của PC phát triển và không rò rỉ dữ liệu riêng tư hay mật khẩu Wi-Fi.
- Gắn **định danh bản phát hành** (ví dụ: mã phiên bản/tag/commit cụ thể; quy ước đặt tên: **chưa chốt**) để truy vết chính xác bản sẽ đưa sang laptop Windows 10.
- Chuẩn bị quy trình chạy thử trên laptop Windows 10; nếu có bất kỳ thao tác nào có thể làm ngắt mạng trên laptop, phải nêu rõ **thao tác, ảnh hưởng và cách khôi phục** để chờ người dùng đồng ý trước khi triển khai.

### Đầu ra phải bàn giao
- PR đã qua review/CI và bản mã đã merge trên nhánh tích hợp theo quy tắc merge (khi dự án áp dụng Git/PR/CI).
- Bằng chứng **kiểm tra trên phiên bản tích hợp**.
- Gói/bản tích hợp có **định danh bản phát hành** rõ ràng (định dạng đóng gói: **chưa chốt**).
- Hướng dẫn triển khai, hướng dẫn kiểm chứng thực tế trên laptop Windows 10, phương án hoàn tác (rollback: **chưa chốt**) và danh sách thao tác rủi ro cần người dùng xác nhận.

### Điều kiện qua cổng G3 (cuối Integrate – trước triển khai)
- Thay đổi đã được đưa qua quy trình Git, PR, CI và tuân thủ quy tắc merge (các thông số quy tắc cụ thể: **chưa chốt**).
- Đã hoàn tất **kiểm tra trên phiên bản tích hợp** và đạt kết quả có bằng chứng, không vi phạm giới hạn hành động trong `AGENTS.md`.
- Phiên bản chuẩn bị triển khai có **định danh bản phát hành** rõ ràng, nhất quán giữa mã nguồn, gói bàn giao và tài liệu hướng dẫn.
- Đã kiểm tra không rò rỉ dữ liệu riêng tư, mật khẩu Wi-Fi hay cơ chế tự cài đặt chạy nền trái phép.
- Người dùng đã xem và đồng ý rõ ràng với kế hoạch triển khai/chạy thử trên laptop Windows 10 (đặc biệt với mọi thao tác có thể gây ngắt mạng).

### Nếu không đạt G3 thì xử lý thế nào
- **Dừng, chưa triển khai lên laptop Windows 10.**
- Nếu CI lỗi, vi phạm quy tắc merge, xung đột Git hoặc kiểm tra trên phiên bản tích hợp thất bại: quay lại **Build** (hoặc **Verify**) để sửa, kiểm chứng lại và thực hiện lại quy trình PR/CI trước khi xét lại **G3**.
- Nếu thiếu định danh bản phát hành hoặc tài liệu triển khai chưa khớp bản tích hợp: cập nhật và rà soát lại tại **Integrate**.
- Nếu người dùng chưa đồng ý thao tác có rủi ro ngắt mạng: điều chỉnh phương án an toàn hơn hoặc quay lại **Plan** để chốt lại phạm vi.

---

## 5. Deliver

### Đầu vào cần có
- Bản tích hợp có định danh bản phát hành, bằng chứng G3 và kế hoạch triển khai đã được người dùng đồng ý.
- Quyền truy cập hoặc hướng dẫn để người dùng chạy thực tế trên laptop Windows 10: **chưa chốt**.

### Công việc cần làm
- Thực hiện triển khai/chạy kiểm chứng đúng bản có **định danh bản phát hành** đã duyệt tại G3 trên laptop Windows 10 (chỉ chạy thủ công hoặc theo cơ chế đã duyệt; không tự cài startup/service/công cụ chạy nền).
- Thu thập bằng chứng vận hành thực tế trên laptop Windows 10 (định dạng thu thập: **chưa chốt**).
- Đối chiếu kết quả thực tế với **tiêu chí nghiệm thu** và **kết quả mong đợi** đã chốt tại G0; phân tách rõ tiêu chí **đã kiểm tra – đạt**, **đã kiểm tra – không đạt** và **chưa kiểm tra / chưa xác minh**.
- Bàn giao tài liệu sử dụng, ghi chú giới hạn hiện tại và xác định đúng trạng thái đóng việc.

### Đầu ra phải bàn giao
- Công cụ và tài liệu bàn giao gắn với định danh bản phát hành (danh mục tệp cuối cùng: **chưa chốt**).
- Báo cáo nghiệm thu thực tế trên laptop Windows 10 (nêu rõ trạng thái từng tiêu chí nghiệm thu, bằng chứng thực tế, các mục **chưa xác minh** và đề xuất cho đợt sau nếu có).

### Điều kiện qua cổng G4 (sau triển khai – trước đóng việc)
- **G4 chỉ được ghi ĐẠT** khi toàn bộ tiêu chí nghiệm thu bắt buộc của đợt hiện tại đã được kiểm chứng thực tế trên đúng môi trường kiểm chứng (bao gồm laptop Windows 10 nếu nằm trong phạm vi G0), đều đạt và được người dùng xác nhận (trạng thái **Hoàn thành đạt nghiệm thu**).
- Báo cáo bàn giao trung thực, phân biệt rõ dữ kiện đã xác minh với giả định; **không được ghi là đạt đối với bất kỳ tiêu chí nào chưa kiểm tra**, và không dùng test mô phỏng trên PC làm bằng chứng cho laptop Windows 10.
- Tiêu chí nghiệm thu định lượng cụ thể của từng đợt: **chưa chốt**.

### Trạng thái kết thúc khi chưa đạt G4
Hai trạng thái dưới đây **không được tính là G4 đạt** và tuyệt đối không được ghi đạt cho các tiêu chí chưa kiểm tra:
- **Bàn giao còn thiếu kiểm chứng:** đã bàn giao sản phẩm/tài liệu nhưng còn tiêu chí bắt buộc chưa kiểm tra được; báo cáo ghi rõ từng mục **chưa xác minh** và người dùng xác nhận chấp nhận bàn giao ở trạng thái thiếu kiểm chứng.
- **Dừng/hủy:** người dùng quyết định dừng hoặc hủy đợt làm việc trước khi đạt nghiệm thu; ghi rõ lý do dừng/hủy, trạng thái hiện tại và kết quả đã hoàn tác (nếu có).

### Nếu không đạt G4 thì xử lý thế nào
- **Không đóng việc ở trạng thái G4 đạt ("Hoàn thành đạt nghiệm thu").**
- Nếu phát sinh lỗi hoặc ảnh hưởng ngoài dự kiến trên laptop Windows 10: dừng thao tác ngay, thực hiện hoàn tác theo phương án đã chuẩn bị (nếu có) và báo cáo trạng thái thực tế cho người dùng.
- Xử lý theo nguyên nhân:
  - Lỗi kỹ thuật/tương thích Windows 10 → quay lại **Build → Verify → Integrate** để khắc phục, tích hợp và kiểm chứng lại.
  - Sai giả định về nguyên nhân mất kết nối hoặc cần đổi hướng tiếp cận → quay lại **Plan** để cập nhật dữ kiện mới và chốt lại **G0**.
  - Nếu người dùng chọn không tiếp tục khắc phục ở đợt này → kết thúc theo đúng một trong hai **Trạng thái kết thúc khi chưa đạt G4** (**Bàn giao còn thiếu kiểm chứng** hoặc **Dừng/hủy**), không tính là G4 đạt và tuyệt đối không ghi đạt cho tiêu chí chưa kiểm tra.
