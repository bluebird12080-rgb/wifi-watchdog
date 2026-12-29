# Trạng thái dự án Wi-Fi Watchdog

Tài liệu này là nguồn theo dõi trạng thái hiện tại, mức độ hoàn thiện của 7 lớp AI Software Factory, danh sách quyết định, bằng chứng kiểm chứng và các câu hỏi còn mở của dự án Wi-Fi Watchdog.

---

## 1. Trạng thái hiện tại

- **Giai đoạn tổng thể:** Đang thiết lập nền dự án.
- **Trạng thái triển khai chức năng reconnect:** Chưa triển khai chức năng reconnect.
- **Trạng thái các cổng G0–G4:** G0–G4 **chưa được đánh giá** cho bất kỳ đợt triển khai tool nào (chưa mở đợt Plan/Build triển khai công cụ).
- **Tài liệu nền hiện có:** `AGENTS.md`, `docs/workflow.md`, `docs/roles.md`, `docs/project-state.md`.

---

## 2. Bảng theo dõi 7 lớp của AI Software Factory

> **Quy ước mức trạng thái (không coi 3 mức này là tương đương):**
> - **Mới được mô tả trong tài liệu:** mới viết quy trình/nguyên tắc trên giấy, chưa cài đặt công cụ hay cơ chế thực thi.
> - **Đã cấu hình:** đã thiết lập tệp cấu hình, công cụ, nhánh, pipeline hoặc môi trường sẵn sàng chạy.
> - **Đã kiểm chứng hoạt động:** đã chạy thực tế trên đúng môi trường và có bằng chứng kết quả lưu lại.

| Tên lớp | Đã có gì | Còn thiếu gì | Nguồn/bằng chứng |
| --- | --- | --- | --- |
| **1. Users & Entry Points** | **Mới được mô tả trong tài liệu:** vai trò Người dùng / Chủ dự án xác nhận chuyển bước tại các cổng G0–G4, chốt yêu cầu và đồng ý thao tác rủi ro; bối cảnh phát triển trên PC cho máy đích laptop Windows 10. | **Chưa cấu hình** điểm vào công cụ (CLI/script/hướng dẫn chạy thực tế trên PC và laptop Windows 10) và đầu mối nhận yêu cầu cho đợt triển khai tool cụ thể; **chưa kiểm chứng hoạt động**. | `AGENTS.md`, `docs/roles.md` |
| **2. Agentic SDLC Workflow** | **Mới được mô tả trong tài liệu:** quy trình 5 giai đoạn (`Plan → Build → Verify → Integrate → Deliver`), 5 cổng kiểm soát (`G0–G4`) và mục riêng "Trạng thái kết thúc khi chưa đạt G4" (`Bàn giao còn thiếu kiểm chứng`, `Dừng/hủy`). | Chưa có thông số/tiêu chí nghiệm thu định lượng cho đợt triển khai tool cụ thể; **chưa cấu hình** cơ chế tự động hóa kiểm soát cổng; **chưa kiểm chứng hoạt động** (G0–G4 chưa được đánh giá cho một đợt triển khai tool). | `docs/workflow.md`, `AGENTS.md` |
| **3. AI Agents (Specialized)** | **Mới được mô tả trong tài liệu:** phân công 5 vai trò agent (`Planning`, `Coding`, `Review`, `Security`, `Ops`) theo mô hình đã chọn ban đầu là **1 agent đảm nhiệm tuần tự các vai trò**, phân biệt tự rà soát với review độc lập. | Chưa vận hành đủ vòng đời các vai trò trong một đợt triển khai tool; **chưa kiểm chứng hoạt động** thực tế. *(Việc chưa tạo subagent là lựa chọn chủ động ban đầu, không phải thiếu sót.)* | `docs/roles.md`, `AGENTS.md` |
| **4. Context & Knowledge** | **Đã cấu hình** tệp hướng dẫn gốc `AGENTS.md` và khởi tạo bộ tài liệu nền (`docs/workflow.md`, `docs/roles.md`, `docs/project-state.md`) kèm yêu cầu đọc khi bắt đầu và cập nhật sau mỗi nhiệm vụ. | Chưa có dữ kiện đã xác minh về triệu chứng/nguyên nhân mất kết nối thực tế và môi trường chi tiết của laptop Windows 10; chưa có chuỗi lịch sử cập nhật qua các đợt triển khai tool (**chưa kiểm chứng hoạt động**). | `AGENTS.md`, `docs/workflow.md`, `docs/roles.md`, `docs/project-state.md` |
| **5. Tools & Integrations** | **Đã cấu hình & kiểm chứng hoạt động (mức khởi tạo/push):** Git cục bộ (nhánh `main`), `.gitignore` và repository GitHub công khai `https://github.com/bluebird12080-rgb/wifi-watchdog` (commit `765d5db`). **Mới được mô tả trong tài liệu:** yêu cầu thực hành PR, CI, quy tắc merge và định danh bản phát hành. | **Chưa cấu hình / chưa thiết lập** mẫu PR, workflow CI, quy tắc merge/bảo vệ nhánh, quy ước định danh bản phát hành, công cụ build/test/lint và công cụ chạy trên PC cũng như laptop Windows 10; **chưa kiểm chứng hoạt động** cho luồng PR/CI. | `docs/workflow.md`, `docs/roles.md`, `.gitignore`, `EVD-001` |
| **6. Guardrails** | **Đã cấu hình** các giới hạn hành động và yêu cầu bằng chứng trong `AGENTS.md`, kết hợp `.gitignore` loại trừ `logs/`, `*.log`, `.env`, `.env.*`, `config.local.*` (giữ ngoại lệ `.env.example`); **mới được mô tả trong tài liệu** việc `Security` tham gia xuyên suốt G0–G4 và giới hạn hoàn tác theo phương án đã duyệt/quyền đã cấp. | **Chưa cấu hình** cơ chế tự động quét bí mật hoặc kiểm tra tuân thủ trong CI/hook (lưu ý: `.gitignore` **không phải** cơ chế tự phát hiện mọi bí mật); **chưa kiểm chứng hoạt động** qua một đợt triển khai tool thực tế. | `AGENTS.md`, `docs/roles.md`, `.gitignore` |
| **7. Observability & Outcomes** | **Mới được mô tả trong tài liệu:** yêu cầu bằng chứng thực tế, bảng bằng chứng, phân biệt rõ dữ kiện đã xác minh với giả định/chưa xác minh và tiêu chí đánh giá nghiệm thu cổng G4. | **Chưa cấu hình** cơ chế ghi log vận hành, thu thập bằng chứng chạy thực tế trên laptop Windows 10 và chỉ số nghiệm thu định lượng; **chưa kiểm chứng hoạt động** (chưa có kiểm tra thực thi nào). | `AGENTS.md`, `docs/workflow.md`, `docs/project-state.md` |

---

## 3. Bảng quyết định

> **Nguyên tắc:** Chỉ ghi **Đã xác nhận** khi có nguồn xác nhận rõ ràng từ người dùng hoặc tài liệu nền đã được người dùng chỉ đạo thiết lập. Không tự tạo lời phê duyệt của người dùng.

| Mã quyết định | Nội dung | Đề xuất hay đã xác nhận | Nguồn xác nhận |
| --- | --- | --- | --- |
| `DEC-001` | Áp dụng các giới hạn hành động an toàn: không đổi kết nối/cấu hình mạng trên PC phát triển, không đọc/xuất mật khẩu Wi-Fi, không tự cài tác vụ khởi động/service/chạy nền, xin ý kiến trước thao tác có thể ngắt mạng trên laptop, không gửi dữ liệu riêng tư hay đổi dịch vụ ngoài. | Đã xác nhận | `AGENTS.md` (mục Giới hạn hành động) |
| `DEC-002` | Giữ trạng thái đang thiết lập nền, chưa được triển khai chức năng reconnect; không coi test mô phỏng trên PC là bằng chứng reconnect hoạt động trên laptop Windows 10. | Đã xác nhận | `AGENTS.md` (mục Trạng thái & Yêu cầu về bằng chứng) |
| `DEC-003` | Áp dụng quy trình 5 giai đoạn (`Plan → Build → Verify → Integrate → Deliver`) và 5 cổng (`G0–G4`); G4 chỉ đạt khi toàn bộ tiêu chí nghiệm thu bắt buộc được kiểm chứng đạt trên đúng môi trường và được người dùng xác nhận; tách riêng trạng thái kết thúc khi chưa đạt G4 (`Bàn giao còn thiếu kiểm chứng`, `Dừng/hủy`). | Đã xác nhận | `docs/workflow.md` & `AGENTS.md` (mục Quy trình làm việc) |
| `DEC-004` | Ban đầu dùng 1 agent đảm nhiệm tuần tự các vai trò (`Planning`, `Coding`, `Review`, `Security`, `Ops`); agent đánh giá bằng chứng và đề xuất trạng thái cổng, người dùng xác nhận chuyển bước; `Security` tham gia xuyên suốt; tự rà soát của 1 agent không được mô tả là review độc lập. | Đã xác nhận | `docs/roles.md` & `AGENTS.md` (mục Quy trình làm việc) |
| `DEC-005` | Git, PR, CI và quy tắc merge là yêu cầu thực hành của dự án (hiện chưa thiết lập). | Đã xác nhận | `docs/roles.md` (mục 6. Ops) |
| `DEC-006` | Chỉ thực hiện hoặc hướng dẫn hoàn tác trên laptop Windows 10 theo phương án đã duyệt và quyền đã cấp; nếu chưa có phương án phù hợp thì dừng thử nghiệm, báo trạng thái và xin quyết định tiếp theo. | Đã xác nhận | `docs/roles.md` (mục 6. Ops) |
| `DEC-007` | Phạm vi đợt triển khai công cụ đầu tiên, ngôn ngữ/công nghệ lập trình, kiến trúc và cấu trúc mã nguồn. | Chưa chốt | Chưa có |
| `DEC-008` | Thông số nghiệp vụ/reconnect, tiêu chí nghiệm thu định lượng, ngưỡng coverage, quy ước Git/PR/CI/merge, định danh bản phát hành và phương án đóng gói/hoàn tác. | Chưa chốt | Chưa có |
| `DEC-009` | Khởi tạo Git cục bộ (nhánh `main`) và tạo repository GitHub công khai (`wifi-watchdog`). | Đã xác nhận | Người dùng xác nhận trực tiếp trong phiên làm việc (2026-12-29) |

---

## 4. Bảng bằng chứng

> **Ghi chú:** Hiện **chưa có kiểm tra thực thi mã nguồn, unit test, CI hay kiểm chứng trên laptop Windows 10** (các hạng mục này vẫn ở trạng thái **chưa xác minh**). Bảng dưới đây chỉ ghi nhận các thao tác/kiểm tra đã thực sự chạy.

| Mã bằng chứng | Kiểm tra/thao tác | Phiên bản liên quan | Môi trường | Kết quả | Đường dẫn bằng chứng |
| --- | --- | --- | --- | --- | --- |
| `EVD-001` | Khởi tạo Git cục bộ (`git init -b main`), commit bộ tài liệu nền (5 tệp) và tạo/đẩy lên repository GitHub công khai `wifi-watchdog` (`gh repo create ... --public --push`), đối chiếu `git log -n 1 --oneline` và `git remote -v`. | Commit `765d5db` (chưa gán định danh bản phát hành) | PC phát triển (Windows) & GitHub (`bluebird12080-rgb/wifi-watchdog`) | Đạt (đã tạo nhánh `main`, đẩy thành công lên `origin/main`) | `https://github.com/bluebird12080-rgb/wifi-watchdog/commit/765d5db` |

---

## 5. Việc tiếp theo và những câu hỏi còn mở

### Việc tiếp theo (chờ người dùng quyết định thứ tự và phạm vi)
1. Hoàn thiện phần còn lại của lớp **PR / CI / quy tắc merge** (tạo mẫu PR, workflow CI cơ bản, thiết lập quy tắc bảo vệ nhánh `main` nếu người dùng đồng ý).
2. Bắt đầu giai đoạn **Plan** cho đợt làm việc đầu tiên nhằm chốt đủ 4 nội dung bắt buộc của cổng **G0** (tiêu chí nghiệm thu, kết quả mong đợi, cách kiểm chứng, môi trường kiểm chứng) trước khi chuyển sang **Build**.

### Những câu hỏi còn mở (đang ở trạng thái **chưa chốt**)
- **Bối cảnh sự cố thực tế:** Triệu chứng, tần suất và hoàn cảnh mất kết nối Wi-Fi trên laptop Windows 10 đích là gì?
- **Môi trường máy đích Windows 10:** Phiên bản Windows 10, loại card Wi-Fi/driver, quyền tài khoản người dùng khi chạy công cụ trên laptop là gì?
- **Phạm vi đợt 1:** Đợt đầu tiên tập trung vào công cụ chẩn đoán/ghi log (chỉ đọc, không can thiệp mạng) hay phạm vi nào khác? (Lưu ý: chức năng reconnect hiện chưa được phép triển khai và chưa chốt thông số.)
- **Công nghệ & kiểm thử:** Chọn ngôn ngữ/công nghệ nào (chưa chốt), chạy test bằng công cụ gì và ngưỡng kiểm chứng định lượng (nếu có) ra sao?
- **Quy trình tích hợp (Git/PR/CI):** Chiến lược nhánh, quy ước commit, danh sách check CI, quy tắc merge và quy ước định danh bản phát hành như thế nào?
- **Triển khai & hoàn tác:** Cách đóng gói/chuyển công cụ sang laptop Windows 10, cách thu thập bằng chứng vận hành thực tế và phương án hoàn tác khi gặp sự cố ra sao?
