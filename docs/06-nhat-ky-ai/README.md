# Bước 6 — Nhật ký làm việc với AI

Môn học yêu cầu dùng công cụ AI trong cả quá trình (mục I.3 hướng dẫn). File này ghi **cách** nhóm dùng AI ở từng bước, các **prompt mẫu**, và **quy tắc kiểm tra** đầu ra. Mục 6.3 tóm tắt AI được dùng ở đâu và kiểm tra thế nào.

**Nhật ký prompt rà soát** (các lượt dùng AI rà soát lại từng bước trên bản hoàn chỉnh, theo 7 bước, mỗi prompt kèm đầu vào, kết quả, cách nhóm kiểm tra và file liên quan): [`prompts.md`](prompts.md); bản máy đọc: [`prompts.json`](prompts.json).

## 6.1 Nguyên tắc

1. Đầu ra của AI là **đề xuất**, không phải bằng chứng. Nhận định về một bài báo phải đối chiếu với bài báo; con số phải đối chiếu với bảng gốc hoặc file kết quả.
2. Không đưa tài liệu nào vào danh mục tham khảo nếu chưa tự tìm thấy và kiểm tra.
3. Nhóm quyết định mọi thay đổi về nội dung, phương pháp và cách diễn đạt kết luận.
4. Không đưa khóa API, cấu hình thật, log chạy thô lên repo.

## 6.2 Prompt mẫu theo từng bước

### Bước 1 — Đọc bài báo

> Đọc toàn văn bài báo [PDF] (kể cả bảng và phụ lục). Viết phiếu đọc tiếng Việt theo 9 mục: thông tin; tóm tắt một đoạn; bài toán và RQ; phương pháp; kết quả chính, mỗi kết quả kèm con số và bảng/mục nguồn; hạn chế (tác giả nêu và em tự thấy); 10–15 từ khóa; 6–10 câu hỏi còn mở **dưới góc nhìn phân tích chương trình cho mã do AI sinh**; BibTeX. Không bịa số. Đánh dấu nhận định riêng là "(suy luận)".

Kiểm tra: đối chiếu ngẫu nhiên các con số với bảng gốc; đọc lại phần câu hỏi mở.

### Bước 2 — Mở rộng tài liệu

> Từ bộ từ khóa [danh sách], đề xuất truy vấn tìm kiếm và 15–20 tài liệu liên quan, chia theo nhóm hướng. Với mỗi tài liệu ghi: tác giả, năm, nơi công bố, một câu "liên quan thế nào tới khoảng trống của P1–P3". Đánh dấu tài liệu nào em không chắc là có thật.

Kiểm tra: tra từng tài liệu trên arXiv/Crossref; loại tài liệu không tìm thấy.

### Bước 3 — Brainstorm

> Đây là bốn khoảng trống G1–G4 rút ra từ P1–P3 [mô tả]. Đề xuất 5–7 hướng nghiên cứu, mỗi hướng: ý tưởng một câu, khoảng trống nhắm tới, dữ liệu công khai có thể dùng, rủi ro lớn nhất, cách đánh giá. Sau đó đóng vai người phản biện khó tính và chỉ ra điểm yếu nhất của từng hướng.

Kiểm tra: nhóm tự chấm theo 5 tiêu chí (xem `docs/03-brainstorm`).

### Bước 4 — RQ và dự đoán

> Với ý tưởng đã chọn [mô tả], viết 3–5 câu hỏi nghiên cứu. Với mỗi câu: kết quả nào sẽ **bác bỏ** giả thuyết, cần dữ liệu và baseline gì, độ đo gì.

### Bước 5 — Cài đặt

> Viết module [tên] theo đặc tả [giao diện, hành vi], kèm unit test không gọi mô hình thật. Không thay đổi các module khác.

Kiểm tra: chạy `uv run pytest`; đọc lại diff trước khi nhận.

**Mã được viết như thế nào.** Nhóm không viết mã bằng từng prompt nhỏ. Quy trình là: cùng trợ lý AI lập một **kế hoạch** cài đặt/thực nghiệm chi tiết (mỗi việc có dự đoán, lệnh chạy, đầu ra, tiêu chí chấp nhận), rồi giao trợ lý AI **thực hiện kế hoạch đó** bằng các lệnh ngắn ("lên plan thực hiện cho tôi", "làm cho tôi", "chạy tiếp đi", "còn những vấn đề gì, giải quyết hết cho tôi"); trợ lý viết mã, test, chạy và báo kết quả, nhóm kiểm tra test, gate và số liệu sau mỗi lượt. Vì vậy dấu vết của việc viết mã nằm ở các **file kế hoạch** ([`tai-lieu-thuc-nghiem/`](../05-ke-hoach/tai-lieu-thuc-nghiem/), [`ke-hoach-thuc-nghiem.md`](../05-ke-hoach/ke-hoach-thuc-nghiem.md)) và **log các phiên chạy kế hoạch** ([`nhat-ky-chay-thuc-nghiem.md`](../05-ke-hoach/tai-lieu-thuc-nghiem/nhat-ky-chay-thuc-nghiem.md)), không phải ở một chuỗi prompt viết từng module.

### Bước 7 — Phản biện và sửa bài

> Đóng vai người phản biện cho [bài báo/chương]. Liệt kê các khẳng định không được số liệu hỗ trợ, chỗ mâu thuẫn giữa văn bản–bảng–hình, và chỗ chưa liên hệ với ba bài báo được giao. Không tự sửa số liệu.

### Panel phản biện giả lập

> Đóng vai ba người phản biện độc lập (một người về lý thuyết, một về thực nghiệm, một về phần mềm và tính tái lập) cùng một người tổng hợp. Mỗi người cho điểm 1–10, liệt kê 3 điểm yếu nghiêm trọng nhất và điều kiện để nâng điểm. Người tổng hợp chọn ra 3 việc ưu tiên nhất.

Panel này được dùng ở các vòng V1–V4 và V9 (xem `docs/05-ke-hoach/vong-lap.md`). Điểm của panel chỉ được dùng để chọn việc cần sửa, không dùng làm bằng chứng về chất lượng. Ở V5, nhóm yêu cầu một lượt phản biện khắt khe hơn: đọc mã nguồn của bộ dò đặt cạnh mã của bộ tiêm lỗi. Chính lượt này phát hiện ra vấn đề "tự nhận ra".

### Kiểm toán mã bằng AI

> Đọc mã của [router / gate / expert / harness] và đối chiếu với mô tả trong bài. Liệt kê mọi chỗ mã làm khác với bài, mọi phép tính có thể làm sai số liệu, mọi nhánh không bao giờ được chạy. Với mỗi điểm, đưa ra một đầu vào cụ thể làm lộ lỗi.

Cách này đã tìm ra phần lớn bug trong `docs/05-ke-hoach/bug-va-bay.md`. Mỗi bug được tái hiện bằng một unit test trước khi sửa.

## 6.3 AI được dùng ở đâu, kiểm tra thế nào

Công cụ: **Claude (Anthropic)**, dùng qua giao diện trò chuyện và trợ lý lập trình.

| Bước | AI làm gì | Nhóm kiểm tra bằng cách |
|---|---|---|
| Đọc P1–P3 | Trích theo mẫu 9 mục, liệt kê câu hỏi mở | Đối chiếu từng con số với bảng gốc; đọc lại phần câu hỏi mở |
| Mở rộng tài liệu | Đề xuất từ khóa, truy vấn, tài liệu ứng viên | Tra từng tài liệu trên arXiv/Crossref; loại tài liệu không tìm thấy |
| Brainstorm | Sinh hướng nghiên cứu, đóng vai người phản biện từng hướng | Nhóm chấm theo 5 tiêu chí (`docs/03`) |
| RQ và dự đoán | Soạn RQ, dự đoán, điều kiện bác bỏ | Ngân sách cảnh báo suy ra sau các vòng thăm dò; dự đoán của mỗi đợt kiểm chứng được ghi trước khi chạy |
| Cài đặt | Viết module và unit test theo đặc tả giao diện | Chạy `pytest`, đọc diff trước khi nhận |
| Kiểm toán mã | Đối chiếu mã với mô tả trong bài, tìm phép tính sai | Tái hiện mỗi bug bằng một unit test trước khi sửa (`docs/05-ke-hoach/bug-va-bay.md`) |
| Gán nhãn mệnh đề | Hai lượt gán nhãn hẹp độc lập; mỗi nhãn phải dẫn một nhân chứng thực thi (chạy bản lỗi và bản chuẩn) | Đo độ đồng thuận (κ = 0,94); 4 mệnh đề bất đồng giữ nhãn gốc |
| Phản biện bài | Panel phản biện giả lập; soát nhất quán văn bản–bảng–hình | Điểm panel chỉ dùng để chọn việc cần sửa |
| Soát quy cách | So báo cáo với hướng dẫn IT5440 | `bao-cao/check_format.py`; build không lỗi |
