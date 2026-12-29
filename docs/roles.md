# Phân công vai trò dự án Wi-Fi Watchdog

Tài liệu này quy định phân công vai trò trong dự án Wi-Fi Watchdog, phối hợp trực tiếp với `AGENTS.md` và quy trình 5 giai đoạn (**Plan → Build → Verify → Integrate → Deliver**, cổng **G0 → G4**) trong `docs/workflow.md`.

## Nguyên tắc vận hành và phân quyền

1. **Mô hình 1 agent đảm nhiệm tuần tự (ban đầu):**
   - Ban đầu, dự án sử dụng **1 agent đảm nhiệm tuần tự các vai trò** (`Planning`, `Coding`, `Review`, `Security`, `Ops`) theo từng bước công việc, không tự ý khởi tạo hoặc khởi chạy subagent khi chưa có yêu cầu.
   - Khi bắt đầu mỗi nhiệm vụ, agent phải nêu rõ **vai trò đang đảm nhiệm**.
2. **Phân biệt quyền đánh giá và quyền quyết định chuyển bước:**
   - **Agent** chịu trách nhiệm thu thập, **đánh giá bằng chứng** và **đề xuất trạng thái cổng** (đạt / chưa đạt / điểm còn thiếu).
   - **Người dùng / Chủ dự án** là bên duy nhất **xác nhận chuyển bước** và phê duyệt qua cổng trong bài thực hành này.
3. **Vai trò không tự cấp thêm quyền cho công cụ:**
   - Việc chuyển sang bất kỳ vai trò nào (kể cả `Security` hay `Ops`) **không tự cấp thêm quyền** cho agent hay công cụ.
   - Mọi vai trò đều phải tuân thủ tuyệt đối các giới hạn hành động trong `AGENTS.md` (không đổi cấu hình mạng trên PC phát triển, không đọc/xuất mật khẩu Wi-Fi, không tự cài tác vụ khởi động/service/chạy nền, không tự gửi dữ liệu riêng tư hay thay đổi dịch vụ ngoài).
4. **Security tham gia xuyên suốt:**
   - Vai trò `Security` tham gia **xuyên suốt tất cả các giai đoạn và cổng (G0 → G4)**, không chỉ xuất hiện ở cuối giai đoạn `Verify`.
5. **Trung thực về mức độ độc lập khi review:**
   - Khi 1 agent vừa thực hiện `Coding` vừa thực hiện `Review`, hoạt động này phải được ghi nhận rõ là **tự rà soát theo vai trò Review (self-review)** và **không được mô tả là review độc lập**.

---

## 1. Người dùng / Chủ dự án

### 1. Đầu vào phải đọc
- `AGENTS.md`, `docs/workflow.md`, `docs/roles.md`.
- Báo cáo đầu ra, bằng chứng kiểm tra, danh sách điểm **chưa chốt** / **chưa xác minh**, đề xuất trạng thái cổng và danh sách thao tác rủi ro do agent bàn giao tại mỗi cổng.

### 2. Nhiệm vụ
- Cung cấp bối cảnh thực tế trên laptop Windows 10 đích và chốt các hạng mục còn **chưa chốt** (phạm vi, tiêu chí nghiệm thu, công nghệ, quy tắc merge, phương án triển khai).
- Xem xét bằng chứng và **xác nhận chuyển bước** (duyệt hoặc từ chối qua các cổng G0–G4).
- Xem xét và đồng ý rõ ràng trước mọi thao tác có thể gây ngắt mạng trên laptop Windows 10.
- Quyết định trạng thái kết thúc khi chưa đạt G4 (**Bàn giao còn thiếu kiểm chứng** hoặc **Dừng/hủy**) nếu không tiếp tục khắc phục.

### 3. Đầu ra phải bàn giao
- Quyết định phê duyệt/từ chối tại từng cổng (G0–G4) và phản hồi điều chỉnh (nếu có).
- Xác nhận đồng ý (hoặc không đồng ý) đối với các thao tác rủi ro trên laptop Windows 10.
- Kết quả/bằng chứng chạy thực tế trên laptop Windows 10 (khi người dùng trực tiếp thực hiện trên máy đích).

### 4. Giới hạn hành động
- Là chủ dự án có quyền quyết định phạm vi và chuyển cổng; tuy nhiên để giữ tính kiểm chứng của bài thực hành, không ghi nhận G4 đạt khi còn tiêu chí nghiệm thu bắt buộc chưa được kiểm tra trên đúng môi trường.

### 5. Tham gia bước/cổng nào trong workflow
- Tham gia toàn bộ vòng đời dự án; là người phê duyệt quyết định chuyển bước tại tất cả các cổng **G0, G1, G2, G3, G4** (và xác nhận trạng thái kết thúc nếu chưa đạt G4).

---

## 2. Planning

### 1. Đầu vào phải đọc
- `AGENTS.md`, `docs/workflow.md`, `docs/roles.md`.
- Yêu cầu của người dùng, dữ kiện đã xác minh từ các đợt trước (nếu có) và danh sách các điểm còn **chưa chốt**.

### 2. Nhiệm vụ
- Phân tách rõ thông tin đã xác minh với giả định; liệt kê đầy đủ các điểm còn **chưa chốt** để người dùng quyết định.
- Xác định phạm vi được phép của đợt hiện tại, hạng mục ngoài phạm vi (out-of-scope) và rủi ro.
- Soạn thảo đủ 4 nội dung bắt buộc cho cổng G0: **tiêu chí nghiệm thu của đợt hiện tại**, **kết quả mong đợi**, **cách kiểm chứng** và **môi trường kiểm chứng**.
- Đối chiếu điều kiện cổng G0 và đề xuất trạng thái cổng cho người dùng xác nhận.

### 3. Đầu ra phải bàn giao
- Kế hoạch/đặc tả đợt làm việc (gồm phạm vi, giả định, rủi ro, điểm **chưa chốt**).
- Bản xác định tiêu chí nghiệm thu, kết quả mong đợi, cách kiểm chứng và môi trường kiểm chứng.
- Bảng đối chiếu điều kiện G0 và đề xuất trạng thái cổng (không tự duyệt qua cổng).

### 4. Giới hạn hành động
- Không tự chốt thông số nghiệp vụ, công nghệ, ngưỡng kiểm thử thay người dùng; không coi giả định là yêu cầu đã duyệt.
- Không viết mã nguồn triển khai, không thay đổi kết nối/cấu hình mạng, không cài đặt công cụ hay thực hiện thao tác GitHub.
- Không tự đánh dấu G0 đạt khi thiếu nội dung bắt buộc hoặc chưa có xác nhận của người dùng.

### 5. Tham gia bước/cổng nào trong workflow
- Chính tại giai đoạn **Plan** và chuẩn bị cổng **G0**.
- Tham gia lại khi phải quay về **Plan** do phát sinh thay đổi phạm vi hoặc sai giả định từ **G1, G2, G3, G4**.

---

## 3. Coding

### 1. Đầu vào phải đọc
- `AGENTS.md`, `docs/workflow.md`, `docs/roles.md`.
- Kế hoạch, phạm vi và bộ tiêu chí nghiệm thu/kiểm chứng đã được người dùng xác nhận qua cổng **G0**.
- Ghi chú kiểm soát rủi ro từ vai trò `Security` (nếu có) và danh sách lỗi cần sửa từ `Review` / `Verify` / `Integrate` (khi quay vòng).

### 2. Nhiệm vụ
- Xây dựng mã nguồn, script hoặc tài liệu kỹ thuật đúng phạm vi đã duyệt tại G0 (không tự ý mở rộng sang chức năng reconnect khi chưa được cho phép).
- Viết test phù hợp với phạm vi thay đổi.
- Chạy kiểm tra ban đầu trong phạm vi an toàn trên PC phát triển.
- Chuẩn bị `diff`, bằng chứng kiểm tra ban đầu và ghi rõ mọi kiểm tra chưa chạy kèm lý do.

### 3. Đầu ra phải bàn giao
- Mã nguồn/công cụ đúng phạm vi G0.
- `diff` toàn bộ thay đổi đã thực hiện.
- Test phù hợp cho phần xây dựng.
- Bằng chứng kiểm tra ban đầu và danh sách kiểm tra chưa chạy kèm lý do.
- Bảng đối chiếu điều kiện G1 và đề xuất trạng thái cổng.

### 4. Giới hạn hành động
- Không làm việc khi chưa có xác nhận qua cổng **G0** từ người dùng.
- Không vượt phạm vi G0; không tự thêm chức năng reconnect, tác vụ khởi động, service hay công cụ chạy nền.
- Không thay đổi kết nối/cấu hình mạng trên PC phát triển; không đọc/xuất mật khẩu Wi-Fi; không gửi dữ liệu riêng tư ra ngoài.
- Không tự đánh dấu G1 đạt hoặc bỏ qua việc ghi nhận kiểm tra chưa chạy.

### 5. Tham gia bước/cổng nào trong workflow
- Chính tại giai đoạn **Build** và chuẩn bị cổng **G1**.
- Tham gia sửa lỗi kỹ thuật khi **Verify (G2)**, **Integrate (G3)** hoặc **Deliver (G4)** trả về giai đoạn **Build**.

---

## 4. Review

### 1. Đầu vào phải đọc
- **Chung mọi giai đoạn:** `AGENTS.md`, `docs/workflow.md`, `docs/roles.md`.
- **Tại Build (rà soát G1):** kế hoạch và tiêu chí nghiệm thu đã chốt tại **G0**; đầu ra của giai đoạn **Build** (mã nguồn, `diff`, test phù hợp, bằng chứng kiểm tra ban đầu, danh sách kiểm tra chưa chạy).
- **Tại Verify (G2):** các đầu ra đã qua **G1**, tiêu chí nghiệm thu/cách kiểm chứng/môi trường kiểm chứng đã chốt tại **G0** và kết quả chạy kiểm tra bắt buộc của giai đoạn **Verify**.
- **Tại Integrate (G3):** báo cáo bằng chứng đã qua **G2**, PR, kết quả CI và bằng chứng kiểm tra trên phiên bản tích hợp.
- **Tại Deliver (G4):** kế hoạch và bản bàn giao đã qua **G3**, bằng chứng vận hành thực tế trên laptop Windows 10 và dự thảo báo cáo nghiệm thu.

### 2. Nhiệm vụ
- Rà soát `diff`, mã nguồn, test và tài liệu theo đúng phạm vi G0 và các yêu cầu về bằng chứng trong `AGENTS.md`.
- Thực hiện/đối chiếu kết quả kiểm tra bắt buộc trong giai đoạn **Verify** trên PC phát triển; phân loại rõ lỗi chặn và lỗi không chặn.
- Xác nhận mọi hạng mục chưa chạy được trên laptop Windows 10 được ghi rõ là **chưa xác minh** (không chấp nhận "đã có hướng xử lý" thay cho việc đã xác minh, không coi test mô phỏng trên PC là bằng chứng cho laptop Windows 10).
- Rà soát PR và bằng chứng kiểm tra trên phiên bản tích hợp tại giai đoạn **Integrate**.
- Đánh giá bằng chứng và đề xuất trạng thái cổng (G1, G2, G3) cho người dùng xác nhận.

### 3. Đầu ra phải bàn giao
- Báo cáo rà soát và kết quả kiểm tra (lệnh đã chạy, kết quả thực tế, danh sách lỗi chặn/không chặn, mục **chưa xác minh**).
- Ghi chú minh bạch phạm vi rà soát (khi do cùng 1 agent thực hiện sau `Coding`, ghi rõ là **tự rà soát theo vai trò Review**, không mô tả là review độc lập).
- Bảng đối chiếu điều kiện cổng và đề xuất trạng thái cổng.

### 4. Giới hạn hành động
- **Không được mô tả hoạt động tự review của 1 agent là "review độc lập".**
- Không tự sửa code trong lúc đang ghi nhận kết quả review (nếu cần sửa phải chuyển lại vai trò `Coding`).
- Không cho qua cổng G2 khi còn lỗi chặn hoặc kiểm tra bắt buộc chưa đạt; không đánh tráo kết quả mô phỏng trên PC thành xác minh thực tế trên laptop Windows 10.
- Không tự thay đổi kết nối/cấu hình mạng trên PC phát triển; không tự phê duyệt chuyển cổng thay người dùng.

### 5. Tham gia bước/cổng nào trong workflow
- Tham gia rà soát đầu ra cuối **Build (G1)**, đóng vai trò chính tại **Verify (G2)**, tham gia rà soát PR/bản tích hợp tại **Integrate (G3)** và đối chiếu tính trung thực của báo cáo nghiệm thu tại **Deliver (G4)**.

---

## 5. Security

### 1. Đầu vào phải đọc
- **Chung mọi giai đoạn:** `AGENTS.md`, `docs/workflow.md`, `docs/roles.md`.
- **Tại Plan (G0):** dự thảo kế hoạch đợt làm việc, phạm vi, giả định, rủi ro và phương án kiểm chứng.
- **Tại Build (G1):** kế hoạch đã duyệt tại **G0**, mã nguồn, `diff`, test và bằng chứng kiểm tra ban đầu.
- **Tại Verify (G2):** đầu ra đã qua **G1** và kết quả/đầu ra thực tế từ các bài kiểm tra (log, tệp tạm, báo cáo Verify).
- **Tại Integrate (G3):** báo cáo bằng chứng đã qua **G2**, PR, cấu hình tích hợp/CI, gói bàn giao, phương án hoàn tác và danh sách thao tác có nguy cơ ngắt mạng trên laptop Windows 10.
- **Tại Deliver (G4):** kế hoạch triển khai và danh sách thao tác rủi ro đã được người dùng đồng ý tại **G3**, cùng bằng chứng/trạng thái thực thi thực tế trên laptop Windows 10.

### 2. Nhiệm vụ
- **Tham gia xuyên suốt** tất cả các giai đoạn để kiểm soát tuân thủ các giới hạn an toàn trong `AGENTS.md`:
  - Tại **Plan (G0):** rà soát kế hoạch để phát hiện sớm nguy cơ ngắt mạng, lộ thông tin nhạy cảm, cơ chế chạy nền trái phép hoặc phạm vi vượt giới hạn.
  - Tại **Build (G1):** rà soát mã nguồn/`diff`/log để đảm bảo không đọc/xuất mật khẩu Wi-Fi, không đổi cấu hình mạng trên PC phát triển, không tự cài startup/service/công cụ chạy nền, không gửi dữ liệu riêng tư ra ngoài.
  - Tại **Verify (G2):** kiểm tra đầu ra thực tế (log, tệp tạm, kết quả test) không chứa dữ liệu nhạy cảm/mật khẩu và không thực thi thao tác ngoài phạm vi an toàn.
  - Tại **Integrate (G3):** kiểm tra bản tích hợp, cấu hình, đường dẫn, gói bàn giao không rò rỉ dữ liệu riêng tư/bí mật và mọi thao tác có nguy cơ ngắt mạng trên laptop Windows 10 đều đã được liệt kê rõ thao tác, ảnh hưởng, cách khôi phục để xin phép người dùng.
  - Tại **Deliver (G4):** kiểm tra việc thực thi trên laptop Windows 10 tuân thủ đúng phương án đã được người dùng đồng ý và không để lại tác vụ nền hay cấu hình ngoài ý muốn.
- Đánh giá rủi ro an toàn và đề xuất chặn cổng nếu phát hiện vi phạm.

### 3. Đầu ra phải bàn giao
- Nhận xét/kiểm tra an toàn tương ứng tại từng cổng (G0–G4): danh sách rủi ro, xác nhận tuân thủ giới hạn `AGENTS.md` hoặc điểm vi phạm cần chặn.
- Xác nhận danh sách thao tác có nguy cơ ngắt mạng trên laptop Windows 10 đã nêu đủ thao tác, ảnh hưởng và phương án hoàn tác trước khi trình người dùng.

### 4. Giới hạn hành động
- Vai trò `Security` **không tự cấp thêm quyền** chạy công cụ quét xâm nhập, đọc mật khẩu Wi-Fi, thay đổi cấu hình mạng hay cài công cụ bảo mật lên máy.
- Không tự phê duyệt bỏ qua rủi ro an toàn; mọi quyết định chấp nhận rủi ro hoặc thao tác có thể ngắt mạng phải do người dùng xác nhận.

### 5. Tham gia bước/cổng nào trong workflow
- **Xuyên suốt tất cả 5 giai đoạn và 5 cổng:** **Plan (G0)**, **Build (G1)**, **Verify (G2)**, **Integrate (G3)** và **Deliver (G4)** — không chỉ ở cuối **Verify**.

---

## 6. Ops

### 1. Đầu vào phải đọc
- **Chung mọi giai đoạn:** `AGENTS.md`, `docs/workflow.md`, `docs/roles.md`.
- **Tại Plan (G0, khi đóng góp ràng buộc vận hành):** bối cảnh dự án và thông tin hiện có về môi trường máy đích Windows 10 (các mục chưa xác định ghi là **chưa chốt**).
- **Tại Integrate (G3):** sản phẩm và báo cáo bằng chứng đã qua **G2**; quy ước Git/PR/CI, quy tắc merge (là yêu cầu thực hành của dự án, hiện **chưa thiết lập**), quy ước định danh bản phát hành và yêu cầu đóng gói/hoàn tác (hiện **chưa chốt**). Tại bước này, `Ops` chuẩn bị kế hoạch triển khai và phương án hoàn tác; không yêu cầu có sẵn xác nhận G3 hay tài liệu của bước **Deliver**.
- **Tại Deliver (G4):** bản tích hợp có định danh bản phát hành, kế hoạch triển khai, phương án hoàn tác và xác nhận đồng ý của người dùng đã qua **G3** (chỉ triển khai tại **Deliver** sau khi có xác nhận **G3**).

### 2. Nhiệm vụ
- Tại **Integrate (G3):** tổ chức luồng tích hợp theo quy trình **Git, PR, CI và quy tắc merge** (là yêu cầu thực hành của dự án; hiện **chưa thiết lập**); thực hiện kiểm tra trên phiên bản tích hợp; gắn **định danh bản phát hành** rõ ràng; chuẩn bị hướng dẫn triển khai, kiểm chứng thực tế trên laptop Windows 10 và phương án hoàn tác (rollback); liệt kê rõ mọi thao tác có nguy cơ ngắt mạng kèm ảnh hưởng để xin người dùng đồng ý.
- Tại **Deliver (G4):** chỉ sau khi có xác nhận **G3**, phối hợp/hướng dẫn triển khai đúng bản có định danh phát hành đã duyệt lên laptop Windows 10 (theo đúng phương án người dùng đồng ý); thu thập bằng chứng vận hành thực tế; đối chiếu tiêu chí nghiệm thu và đề xuất trạng thái đóng việc (**G4 đạt** hoặc một trong hai **Trạng thái kết thúc khi chưa đạt G4**: **Bàn giao còn thiếu kiểm chứng** / **Dừng/hủy**).
- Nếu phát sinh lỗi hoặc ảnh hưởng ngoài dự kiến trên laptop Windows 10: chỉ thực hiện hoặc hướng dẫn hoàn tác theo **phương án đã được duyệt** và **đúng quyền đã cấp**; nếu chưa có phương án phù hợp, phải **dừng thử nghiệm ngay**, báo trạng thái thực tế và xin quyết định tiếp theo của người dùng.

### 3. Đầu ra phải bàn giao
- Bằng chứng tích hợp theo quy trình **Git, PR, CI và quy tắc merge** (yêu cầu thực hành của dự án; hiện **chưa thiết lập**), bằng chứng kiểm tra trên phiên bản tích hợp và gói/bản bàn giao có **định danh bản phát hành**.
- Hướng dẫn triển khai, hướng dẫn kiểm chứng trên laptop Windows 10, phương án hoàn tác và danh sách thao tác rủi ro cần người dùng đồng ý (G3).
- Tài liệu sử dụng và báo cáo nghiệm thu thực tế trên laptop Windows 10 phân tách rõ **đã kiểm tra – đạt**, **đã kiểm tra – không đạt** và **chưa xác minh**, kèm đề xuất trạng thái cổng G4.

### 4. Giới hạn hành động
- Vai trò `Ops` **không tự cấp thêm quyền** cho công cụ: không tự cài tác vụ khởi động, service hay công cụ chạy nền; không thay đổi kết nối/cấu hình mạng trên PC phát triển; không tự thực hiện thao tác GitHub hay triển khai khi chưa được phép.
- Không thực hiện thao tác có thể ngắt mạng trên laptop Windows 10 trước khi nêu rõ thao tác, ảnh hưởng và được người dùng đồng ý.
- Không tự thực hiện hoặc hướng dẫn hoàn tác ngoài phương án đã duyệt và quyền đã cấp; nếu chưa có phương án hoàn tác phù hợp khi gặp sự cố, phải dừng thử nghiệm, báo trạng thái và chờ quyết định tiếp theo của người dùng.
- Không tự ghi **G4 đạt** khi còn tiêu chí nghiệm thu bắt buộc chưa kiểm tra trên đúng môi trường; không dùng kết quả mô phỏng trên PC làm bằng chứng cho laptop Windows 10.

### 5. Tham gia bước/cổng nào trong workflow
- Đóng góp ràng buộc vận hành/môi trường máy đích (nếu cần) tại **Plan (G0)**.
- Chính tại giai đoạn **Integrate (G3)** và **Deliver (G4)**.
