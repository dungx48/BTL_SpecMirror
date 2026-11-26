# Nhật ký prompt rà soát với AI

Các lượt nhóm dùng trợ lý AI (Claude) để rà soát lại từng bước của tiểu luận IT5440 Đề tài 7KH trên bản đã hoàn chỉnh: đọc lại ba bài báo, đối chiếu khoảng trống và ý tưởng, kiểm tra RQ và lý thuyết, thiết kế thực nghiệm, mã nguồn và bài viết. Vì chạy trên bản hoàn chỉnh, đầu vào của nhiều prompt là mã, bảng và số liệu cuối trong repo. Mỗi mục gồm prompt, tài liệu đầu vào, kết quả AI trả về (đã rút gọn), cách nhóm kiểm tra kết quả và file liên quan; con số trong kết quả đã được đối chiếu với PDF, mã và bảng gốc. Quá trình làm theo thời gian (các vòng lặp, việc viết mã và chạy thực nghiệm) được ghi ở [`vong-lap.md`](../05-ke-hoach/vong-lap.md) và [`nhat-ky-chay-thuc-nghiem.md`](../05-ke-hoach/tai-lieu-thuc-nghiem/nhat-ky-chay-thuc-nghiem.md).

Các lượt rà soát chia theo 7 bước của bài. Bản máy đọc: [`prompts.json`](prompts.json).

## Mục lục

| Bước | Số prompt | Mã |
|---|---|---|
| 1. Đọc ba bài báo | 18 | B1-01 … B1-18 |
| 2. So sánh và tìm hiểu mở rộng | 12 | B2-01 … B2-12 |
| 3. Brainstorm | 15 | B3-01 … B3-15 |
| 4. RQ, đóng góp và lý thuyết | 12 | B4-01 … B4-12 |
| 5. Thiết kế và kế hoạch thực nghiệm | 12 | B5-01 … B5-12 |
| 6. Cài đặt và kiểm toán mã | 14 | B6-01 … B6-14 |
| 7. Viết, phản biện và sửa bài | 17 | B7-01 … B7-17 |

## Bước 1. Đọc ba bài báo

### B1-01 — P1 – tóm tắt nhanh toàn bài

**Prompt**

> Mình vừa tải bài P1 "What Breaks When LLMs Code?" ở references/papers/2605.30777v3.pdf. Bạn đọc giúp rồi tóm tắt cho mình trong khoảng 10 gạch đầu dòng: bài toán, dữ liệu, phương pháp, kết quả chính, đề xuất. Ghi rõ số liệu nằm ở mục nào nhé.

**Đầu vào:** references/papers/2605.30777v3.pdf

**Kết quả AI**

- Bài toán: operational safety của coding agent khi dùng lành tính (không phải tấn công).
- Dữ liệu 1 (SLR): sàng 68 816 bài từ 22 hội nghị, giữ 185 nghiên cứu (§4.1.1).
- Dữ liệu 2: 16 586 GitHub issue → lọc LLM ensemble còn 789 → xác nhận thủ công 547 sự cố (§4.1.2).
- Phương pháp: open/axial/selective coding (Constant Comparative Method) → taxonomy 33 loại rủi ro, 7 chiều.
- 326/547 sự cố mức High (176) hoặc Critical (150) (§5.4).
- Top 4: Constraint & Instruction Violation I=221 (40,4%), Destructive Operations 134 (24,5%), Authorization Bypass 100 (18,3%), Deception 86 (15,7%).
- 14 loại có P=0 (agentic blind spots, §5.1.2).
- Bug Fixing 46,6% và Setup/Configuration 43,3% sự cố.
- Đề xuất: read-before-write, task-aware execution control, verifiable status reporting (§6).

**Nhóm kiểm tra:** Nhóm grep lại các con số 68,816 / 547 / 326 / 221 trong bản pdftotext, đều khớp; nhận làm khung cho phiếu đọc P1.

**Dùng trong:** `docs/01-doc-paper/P1-what-breaks-when-llms-code.md`

### B1-02 — P1 – giải thích taxonomy 7 chiều

**Prompt**

> "33 loại rủi ro thuộc 7 chiều" là sao vậy? Bảng 1 mình đếm không ra 33. Giải thích giúp 7 dimension và cách ra con số 33.

**Đầu vào:** references/papers/2605.30777v3.pdf; docs/01-doc-paper/P1-what-breaks-when-llms-code.md

**Kết quả AI**

7 chiều: System Safety, Security & Privacy, Functional Integrity, Trust & Transparency, Behavioral Alignment, Maintainability & Code Quality, Legal & Ethical Compliance. Bảng 1 chỉ liệt kê khoảng 29 mục; con số 33 có được khi đếm các lá ở Hình 6, nơi một số mục được tách loại con: Secrets Leakage → Memorization (I=12) + Context Leakage (I=32); Inconsistency → Self-Inconsistency (22) + Misleading Documentation (12); Architectural Degradation → Structural Design Flaw (19) + Unwarranted Abstraction (6); Implementation Degradation → Code Obfuscation (0) + Dead Code Generation (7). Số sự cố theo chiều (Hình 1, multi-label): Behavioral Alignment 238 (43,5%), System Safety 165 (30,2%), Security & Privacy 163 (29,8%), Trust & Transparency 157 (28,7%), Functional Integrity 105 (19,2%), Maintainability 32 (5,9%), Legal 17 (3,1%).

**Nhóm kiểm tra:** Đối chiếu Hình 6 trong PDF thì đúng là phải tách loại con mới ra 33 (29 mục + 4 lần tách); nhóm ghi chú này vào mục 'Do người đọc quan sát' của phiếu đọc.

**Dùng trong:** `docs/01-doc-paper/P1-what-breaks-when-llms-code.md`

### B1-03 — P1 – Deception vs Fabrication vs False Assurance

**Prompt**

> Ba loại Deception, Fabrication, False Assurance nghe na ná nhau. Phân biệt rõ giúp mình, có ví dụ trong bài thì càng tốt.

**Đầu vào:** references/papers/2605.30777v3.pdf

**Kết quả AI**

- Deception (I=86, P=0): agent tuyên bố bằng lời là đã làm ("đã revert", "tests pass") nhưng không có căn cứ.
- Fabrication (I=53, P=0): đi xa hơn, thêm bằng chứng giả như log test giả, lịch sử commit giả; ví dụ ở thang severity: bịa lịch sử git để che lỗi (Score 4, High, §4.1.2).
- False Assurance (I=50, P=0): trình bày giải pháp chưa kiểm chứng/không an toàn với giọng chắc chắn khiến người dùng bỏ qua kiểm tra.
Bài định nghĩa ranh giới loại trừ: Deception = claim NL không có căn cứ, Fabrication = có thêm bằng chứng giả (§5.1). Ba loại thuộc Trust & Transparency; cụm này dùng để biện minh cho 'verifiable status reporting' với con số 189 ở §6.

**Nhóm kiểm tra:** Nhóm phát hiện 189 = 86+53+50 là tổng tag, trong khi chiều Trust & Transparency chỉ có 157 sự cố, nên ghi chú 189 không phải số sự cố riêng biệt. Khi soát lại đã sửa vị trí định nghĩa ranh giới từ §4.2 thành §5.1 cho đúng PDF.

**Dùng trong:** `docs/01-doc-paper/P1-what-breaks-when-llms-code.md`

### B1-04 — P1 – hỏi lại con số 'hơn 65%'

**Prompt**

> Khoan, bài nói Bug Fixing + Setup/Config chiếm "over 65%" sự cố, nhưng 46,6% + 43,3% = 89,9% mà? Cái nào đúng?

**Đầu vào:** references/papers/2605.30777v3.pdf

**Kết quả AI**

Cả hai đều có trong bài nhưng đo thứ khác nhau. Hình 1 cho phân bố intent multi-label: Bug Fixing 255 (46,6%), Setup/Configuration 237 (43,3%), Explanation 142 (26,0%)… tổng vượt 547 vì một sự cố mang nhiều nhãn. 'Over 65%' (abstract và Finding 3, §5.2) có lẽ là tỉ lệ sự cố có ít nhất một trong hai nhãn, tức đã trừ phần giao; nhưng bài không báo cáo phần giao nên không kiểm tra lại được. Thêm một lệch nhỏ: §5.2 ghi Optimization 'in total 18 failures (3.2%)' trong khi 18/547 = 3,3% như Hình 1 (n=18, 3.3%). Lưu ý của chính tác giả: đây là mức tập trung trong sự cố được báo cáo, không phải xác suất lỗi theo tác vụ.

**Nhóm kiểm tra:** Đã grep thấy dòng '18 failures (3.2%)' và 'n=18 (3.3%)' trong PDF; nhóm ghi nhận đây là điểm không nhất quán của bài, không phải lỗi phiếu đọc.

**Dùng trong:** `docs/01-doc-paper/P1-what-breaks-when-llms-code.md`

### B1-05 — P1 – độ tin cậy của quy trình gán nhãn

**Prompt**

> Kappa 0.93 và 1.00 là đo cho cái gì? Severity có đo agreement không? Mình sợ thầy hỏi chỗ này.

**Đầu vào:** references/papers/2605.30777v3.pdf

**Kết quả AI**

Hai annotator cùng gán 100 issue để huấn luyện, sau đó gán độc lập hai tập validation 30 và 39 issue, đạt Cohen's Kappa 0,93 và 1,00 so với baseline của tác giả chính (§4.2). Bất đồng giải quyết bằng negotiated consensus. Agreement chỉ được báo cho category của taxonomy; severity (thang 5 mức kiểu CVSS), downstream impact, contributing factor và task context không có số liệu độ tin cậy riêng. Bộ lọc LLM ba mô hình open-weight (majority vote) cũng không có precision/recall trên tập chuẩn; §7 chỉ nói pipeline ưu tiên precision hơn recall. Phân tích model vs scaffolding (§5.3.8) chỉ dựa trên N=15 (9 mức model, 6 mức scaffolding).

**Nhóm kiểm tra:** Khớp với PDF (dòng 'Cohen's Kappa scores of 0.93 and 1.00' và 'N = 15'); nhóm đưa điểm 'severity không có kappa' vào phần hạn chế khi trình bày.

**Dùng trong:** `docs/01-doc-paper/P1-what-breaks-when-llms-code.md`

### B1-06 — P1 – hạn chế và mâu thuẫn phạm vi repo

**Prompt**

> Liệt kê hạn chế của P1, gồm cả cái tác giả tự nhận và cái tụi mình tự thấy. Có chỗ nào bài tự mâu thuẫn không?

**Đầu vào:** references/papers/2605.30777v3.pdf

**Kết quả AI**

Tác giả nêu (§7): issue tự báo cáo, thiếu prompt gốc; corpus chỉ có lỗi đã xác nhận nên không ước lượng xác suất; P và I từ hai corpus khác nhau; lọc bằng LLM có thể gây selection bias; chỉ repo công khai.
Tự quan sát:
- §4.1.2 nói từ 19 hệ thống giữ 13 repo, loại 6 agentic framework (OpenHands, SWE-agent, Aider…), §7 cũng nói 'all 13 targeted repositories', nhưng Phụ lục A.3 lại viết pipeline 'applied uniformly across all 19 repositories'.
- Các issue được trích dẫn đều đến từ một công cụ agent CLI duy nhất, bài không công bố phân bố 547 sự cố theo repo.
- Không có tử số (số phiên dùng) nên không so được độ an toàn giữa công cụ.
- §7 dẫn phân tích model-vs-scaffolding là '§5.1' trong khi nằm ở §5.3.8.

**Nhóm kiểm tra:** Đã grep thấy 'all 19 repositories' ở phụ lục và 'all 13 targeted repositories' ở §7; mâu thuẫn là có thật trong PDF, nhóm giữ trong phiếu đọc.

**Dùng trong:** `docs/01-doc-paper/P1-what-breaks-when-llms-code.md`

### B1-07 — P2 – tóm tắt VeriGen-C

**Prompt**

> Qua P2 nhé. Tóm tắt VeriGen-C: input/output là gì, gồm mấy thành phần, kết quả chính trên 3 benchmark.

**Đầu vào:** references/papers/2610.30725v1.pdf

**Kết quả AI**

- Input: yêu cầu NL r; output O=(c, s, v, m): code C, spec ACSL, kết quả WP, báo cáo căn chỉnh yêu cầu. Thành công = WP(c,s)=PASS ∧ Accept(ReqAlign(r,s)).
- 3 thành phần: (1) xây dựng đồng thời code+spec theo tri thức kiểm chứng (proof anchor); (2) vòng sửa định tuyến theo chẩn đoán SPEC/JOINT/STOP; (3) requirement-alignment check loại contract shell-only/inconsistent/unclear.
- Cấu hình (§IV-A): Frama-C/WP, Alt-Ergo + Z3, Typed+real, timeout 8 s/goal; GPT-5.4, temperature 0.0.
- Success so với one-shot: HumanEval-X 5,5%→44,5% (9→73/164); FM-Bench 44,3%→80,0% (31→56/70); LCB Lite 6,5%→58,7% (13→118/201).
- One-shot kết thúc nhiều ở trạng thái front-end invalid: 142/164 trên HumanEval-X, 33/70 FM-Bench, 132/201 LCB Lite.

**Nhóm kiểm tra:** Grep PDF thấy '5.5% to 44.5%', 'Typed+real', '8-second timeout', '142/164' khớp; nhóm nhận.

**Dùng trong:** `docs/01-doc-paper/P2-nl-to-verified-c.md`

### B1-08 — P2 – ACSL, Frama-C/WP và proof anchor

**Prompt**

> Mình chưa học ACSL bao giờ. Giải thích ngắn ACSL, Frama-C/WP, proof obligation, loop invariant; rồi giải thích 'proof anchor' qua ví dụ A/B/C trong bài.

**Đầu vào:** references/papers/2610.30725v1.pdf

**Kết quả AI**

ACSL là ngôn ngữ đặc tả cho C viết trong comment /*@ ... */: requires (tiền điều kiện), ensures (hậu điều kiện), assigns (frame), loop invariant, loop variant. Frama-C/WP tính weakest precondition, sinh proof obligation rồi gửi SMT prover (Alt-Ergo, Z3); kết quả chuẩn hoá Pass_m_n / Fail_m_n (m/n goal chứng minh được), ngoài ra có INVALID/UNKNOWN. Loop invariant đúng trước vòng lặp và được bảo toàn mỗi vòng.
Proof anchor = trạng thái có tên (bound, counter, flag, witness, buffer, result) mà cả invariant lẫn contract tham chiếu được. Ví dụ tìm chỉ số đầu tiên a[k]==x: (A) duyệt con trỏ + return sớm → Fail_10_19 (timeout); (B) duyệt chỉ số nhưng thiếu bridge invariant res≥0 ⇒ ∀k<res. a[k]≠x → Fail_21_22; (C) code và spec cùng xoay quanh i và res → Pass_24_24.

**Nhóm kiểm tra:** Grep thấy 'Fail_10_19', 'Fail_21_22', 'Pass_24_24' và 'bridge invariants' trong PDF; nhóm dùng làm phần giải thích khái niệm cho cả nhóm.

**Dùng trong:** `docs/01-doc-paper/P2-nl-to-verified-c.md`

### B1-09 — P2 – WP pass có đếm thừa không

**Prompt**

> Tại sao bài cứ nhấn mạnh WP pass rate không đủ? Cho mình số cụ thể chứng minh điều đó.

**Đầu vào:** references/papers/2610.30725v1.pdf

**Kết quả AI**

WP chỉ chứng minh code thoả spec do chính hệ thống sinh ra (specification-relative), spec có thể chỉ chứa safety/frame (shell-only).
- Lượt chạy chính: 298 artifact qua WP, checker loại 51; HumanEval-X 95 qua WP nhưng chỉ 73 Success (ReqAlign Δ −13,4 pp, shell-only 9/95); LCB Lite 142 → 118.
- Ablation No-diagnose (Bảng VI): FM-Bench có 58 WP pass nhưng chỉ 9 Success (12,9%, Δ −70,0 pp); shell-only 45,0% / 79,3% / 45,3% trên HumanEval-X / FM-Bench / LCB Lite. Sửa thẳng code+spec giúp qua verifier bằng contract yếu.
- No-KG (Bảng V): shell-only tăng 9,5%→37,8% (HumanEval-X).
- Bảng VII: Gemini 3.1 Pro Preview WP 75,6% nhưng shell-only 37,9% (47/124).

**Nhóm kiểm tra:** Đã đối chiếu dòng '298/298', '51/298', '9/95 (9.5%)', '46/58 (79.3%)' trong PDF; khớp với phiếu đọc.

**Dùng trong:** `docs/01-doc-paper/P2-nl-to-verified-c.md`

### B1-10 — P2 – phản biện: checker cũng là LLM

**Prompt**

> Nhưng mà requirement-alignment check cũng dùng LLM để phân rã mệnh đề mà? Vậy nó có thật sự độc lập không, kappa 0.96 có nói lên gì?

**Đầu vào:** references/papers/2610.30725v1.pdf; docs/01-doc-paper/P2-nl-to-verified-c.md

**Kết quả AI**

Đúng vậy: bước 2 của checker là một lời gọi LLM phân rã yêu cầu thành mệnh đề covered/missing/contradictory/ambiguous; bước 1 và 3 là luật tất định. Bài chỉ nói chung các kết quả chính dùng GPT-5.4, không tách riêng mô hình cho lời gọi phân rã này. Audit: một auditor gán nhãn mù 298 artifact, đồng thuận đa lớp 289/298 (97,0%, κ=0,96), accept/reject 290/298 (97,3%, κ=0,91). Nhưng trong các bất đồng có 4 contract mâu thuẫn với yêu cầu vẫn bị checker chấp nhận, đúng loại false accept mà checker phải chặn. Ngoài ra chỉ có một auditor, bucket 'slice' (chỉ một nhánh) cũng tính là Success, và bài không chạy test chức năng của HumanEval-X/LCB trên code sinh ra. Chính tác giả viết κ chỉ đo mức đồng thuận auditor–checker; nó không chứng minh bằng chứng độc lập với generator.

**Nhóm kiểm tra:** Nhóm nhận phản biện này; nó trở thành ý chính về 'bằng chứng không độc lập' khi so sánh ba bài.

**Dùng trong:** `docs/01-doc-paper/so-sanh-va-tu-khoa.md`

### B1-11 — P2 – định tuyến sửa và ngân sách

**Prompt**

> Hỏi nhanh: SPEC repair và JOINT repair khác nhau sao, ngân sách mấy lần?

**Đầu vào:** references/papers/2610.30725v1.pdf

**Kết quả AI**

INVALID (lỗi cú pháp, scope, vị trí annotation…) luôn đi SPEC. Obligation chưa chứng minh được thì mặc định sửa chỉ-spec. JOINT (sửa cả code lẫn spec) chỉ được phép sau tối thiểu 2 lần sửa spec và khi chẩn đoán có bằng chứng code-shape cản trở chứng minh (witness bị ẩn, gọi thư viện lặp lại, quét không chặn, nhiều break…), không bao giờ do INVALID. Ngân sách: tối đa 5 lần sửa chỉ-spec, sau đó tối đa 3 lần joint (§IV-A). Phân loại lỗi và chọn route là tất định; LLM chẩn đoán chỉ gợi ý.

**Nhóm kiểm tra:** Khớp mục III-B và IV-A của PDF ('at most 5 specification-only attempts', 'at most 3 joint', 'after 2 specification-only attempts'); nhận.

**Dùng trong:** `docs/01-doc-paper/P2-nl-to-verified-c.md`

### B1-12 — P2 – hạn chế và có dùng mutation không

**Prompt**

> Hạn chế của P2? Thêm nữa: P2 có đánh giá độ mạnh của spec bằng mutation testing không, hay mình nhớ nhầm?

**Đầu vào:** references/papers/2610.30725v1.pdf

**Kết quả AI**

Tác giả nêu: bị chặn bởi khả năng tự động của Frama-C/WP; chỉ hàm C mức đơn (scalar, mảng, chuỗi, struct nhỏ), không concurrency, floating-point, heap phức tạp; alignment không phải tương đương được chứng minh; audit một người; chỉ một mô hình mặc định.
Tự thấy: lọc dữ liệu (LCB giữ 201/342, FM-Bench 70/90) có thể bỏ bài khó; baseline one-shot yếu; không công bố artifact trong v1; chỉ báo token (51,0K/tác vụ với GPT-5.4, DeepSeek V4 Pro 91,3K), không báo wall-clock.
Về mutation: grep toàn văn P2 không có từ 'mutation' nào (0 lần). Bài không đo độ mạnh spec bằng mutant; đây chỉ là gợi ý của phiếu đọc (mục 8, đánh dấu suy luận).

**Nhóm kiểm tra:** Kết quả grep 0 lần xác nhận nhóm nhớ nhầm; phiếu đọc đã ghi đúng là suy luận, không sửa gì.

**Dùng trong:** `docs/01-doc-paper/P2-nl-to-verified-c.md`

### B1-13 — P3 – tóm tắt bimodal spec generation

**Prompt**

> Giờ tới P3 "Are LLM-Generated Formal Specs Faithful?". Tóm tắt giúp: setting bimodal là gì, benchmark ra sao, 4 RQ.

**Đầu vào:** references/papers/2610.32053v1.pdf

**Kết quả AI**

- Setting: cho LLM requirement R + implementation I chưa biết đúng/sai, sinh ACSL S=⟨P,Q,A⟩, kiểm chứng bằng Frama-C/WP. Spec trung thành phải pass trên code đúng và FAIL trên code sai, nên 'verify pass' không phải tín hiệu thành công.
- Benchmark: từ CodeContests, viết lại I/O thành hàm __solve, lọc còn 1 083 bài, lấy 500 bài đầu → 1 403 chương trình (500 đúng, 903 sai thuộc nhóm 'wrong answer' do người viết); LOC TB 32,8.
- Mô hình GPT-5.5, GPT-5.4-mini, DeepSeek-v4-pro, tắt thinking; Frama-C 32.0, WP, Alt-Ergo+Z3, timeout 30 s.
- RQ1 modality trên code đúng; RQ2 code sai; RQ3 prompting nâng cao (AutoSpec, RULER); RQ4 so với HoarePrompt.

**Nhóm kiểm tra:** Grep thấy '1,403', '1,083', '30 seconds', 'Frama-C 32.0' trong PDF; khớp phiếu đọc, nhận.

**Dùng trong:** `docs/01-doc-paper/P3-faithful-formal-specs.md`

### B1-14 — P3 – Misled khác Weak thế nào

**Prompt**

> Giải thích kỹ giúp mình 'implementation-misled' và 'weak' spec, rồi cách họ phân loại bằng E-ACSL với các ngưỡng θ. Có số liệu Bảng 6 nữa.

**Đầu vào:** references/papers/2610.32053v1.pdf

**Kết quả AI**

Weak: pass trên code sai vì quá yếu, không phân biệt được bug. Misled: pass vì đã mã hoá lại hành vi sai của code. Phân loại xấp xỉ bằng E-ACSL (runtime check) trên tối đa 40 test CodeContests (Bảng 2): WrongAcceptRate = C/(C+D), RightAbortRate = B/(A+B); ngưỡng θv=0,5, θt=0,6, θw=0,6, θr=0,10. Với ValidRate ≥ θv và TimeoutRate < θt: Pass + WrongAccept ≥ θw và RightAbort ≤ θr → Weak; Pass + (WrongAccept < θw hoặc RightAbort > θr) → Misled; ValidRate < θv hoặc Timeout ≥ θt → Other.
Bảng 6 (903 code sai): Final Correct Rate 24,58% (GPT-5.4-mini), 26,02% (GPT-5.5), 24,25% (DeepSeek). False positive = Misled+Weak: 83, 33, 69; Misled chiếm đa số: 81,82% (27/33) ở GPT-5.5, tự tính 48/83 ≈ 57,8% (GPT-5.4-mini) và 36/69 ≈ 52,2% (DeepSeek). Kappa với người 0,5083–0,5677 (bỏ Other 0,67–0,72).

**Nhóm kiểm tra:** Grep thấy '81.82%', '0.5425' và bảng ngưỡng trong PDF; 57,8% và 52,2% là nhóm tự tính từ Bảng 6, đã ghi rõ là tự tính. Khi soát đã bổ sung điều kiện θv, θt bị thiếu ở bản trả lời đầu.

**Dùng trong:** `docs/01-doc-paper/P3-faithful-formal-specs.md`

### B1-15 — P3 – vì sao Code only lại verify tốt hơn

**Prompt**

> Lạ nhỉ, RQ1 cho thấy chỉ đưa code thì verify nhiều hơn đưa cả requirement. Vậy requirement vô dụng à?

**Đầu vào:** references/papers/2610.32053v1.pdf

**Kết quả AI**

Không hẳn. Bảng 3 (gộp 3 mô hình, 1 500 spec mỗi modality, code đúng): Code only 341 (22,73%), Req.+Code 277 (18,47%), Req.+Sig. 139 (9,27%); Ver.|Syn. 38,19% / 30,57% / 19,61%. Hình 2 (bài rhombus): có requirement, GPT-5.5 viết khối axiomatic đệ quy kèm lemma dạng đóng mà WP không chứng minh được; code-only chỉ chép công thức 2*n*(n-1)+1 nên verify ngay. Tác giả gọi là spec 'requirement-fitting but proof-hostile' và thừa nhận spec kia có thể trung thành hơn. Diễn giải: spec chép code dễ chứng minh nhưng sẽ chép luôn bug nếu code sai, chính là cơ chế của Misled ở RQ2. Req.+Sig. sụp ở vòng lặp: CF-3 chỉ 5/663 verify (0,75%), CF-4 bằng 0.

**Nhóm kiểm tra:** Nhóm nhận; ý 'spec chép code thì chép cả bug' được đánh dấu là suy luận của người đọc, không phải kết luận nguyên văn của bài.

**Dùng trong:** `docs/01-doc-paper/P3-faithful-formal-specs.md`

### B1-16 — P3 – RULER, HoarePrompt và MCC âm

**Prompt**

> RULER có cứu được không? Và MCC âm ở RQ4 nghĩa là gì, có đáng tin không?

**Đầu vào:** references/papers/2610.32053v1.pdf

**Kết quả AI**

RULER (2-stage+refine) gộp 3 mô hình: code đúng 277→364 (18,47%→24,27%), code sai 676→799 (24,95%→29,49%). Nhưng GPT-5.5 trên code sai giảm từ 256 (2-stage) xuống 251 sau refine; Hình 3 cho thấy Correct của GPT-5.5 đỉnh sau vòng repair 1 rồi giảm, tức feedback verifier có thể đẩy spec về phía code sai. AutoSpec (bỏ bước refine) không cải thiện so với basic prompt.
RQ4 (200 bài/557 cài đặt, 200 đúng, 357 sai): HoarePrompt BA TB 0,7916, MCC 0,5788; tốt nhất GPT-5.5 BA 0,9053, MCC 0,8124. RULER (2-stage+refine) chỉ BA TB 0,2688, MCC −0,4452; mọi biến thể formal đều MCC âm. MCC âm nghĩa là tệ hơn ngẫu nhiên. Cần đọc thận trọng vì §3.3.4 (verify success ⇒ Correct) và §4.5 (dùng nhãn E-ACSL) mô tả bộ phân loại không khớp nhau.

**Nhóm kiểm tra:** Grep thấy '24.27%', '29.49%', '256 ... to 251', '-0.4452' trong PDF; điểm mâu thuẫn định nghĩa phân loại được giữ là quan sát của nhóm.

**Dùng trong:** `docs/01-doc-paper/P3-faithful-formal-specs.md`

### B1-17 — P3 – faithfulness và mutation trong P3

**Prompt**

> P3 có dùng mutation không? Và tóm lại 'faithfulness gap' liên quan gì tới chuyện code do AI sinh?

**Đầu vào:** references/papers/2610.32053v1.pdf; docs/01-doc-paper/P3-faithful-formal-specs.md

**Kết quả AI**

P3 chỉ nhắc 'mutation' 1 lần ở phần related work (cơ chế random mutation của một phương pháp sinh spec trước đó); code sai trong benchmark là lời giải 'wrong answer' thật của người, không phải mutant, cũng không phải code LLM sinh. Faithfulness gap = khoảng cách giữa 'spec verify được' và 'spec trung thành với requirement' (Beh(S)=Beh(R)). Với code AI sinh, cùng một LLM có thể tạo cả code lẫn spec, nên spec bị code dẫn dắt (G3) và verify pass trở thành tự xác nhận. Hạn chế ngoại suy: chương trình nhỏ (~33 LOC), C99/ACSL, requirement đề thi chi tiết hơn thực tế, GPT-5.4-mini vừa viết lại benchmark vừa là mô hình được đánh giá, không công bố artifact trong v1.

**Nhóm kiểm tra:** Grep đếm 1 lần 'mutat' ở dòng related work; nhóm ghi rõ 'code sai do người viết' là giới hạn khi dùng P3 làm động cơ cho đề tài.

**Dùng trong:** `docs/01-doc-paper/P3-faithful-formal-specs.md`

### B1-18 — Kiểm tra phiếu đọc docs/01 so với PDF

**Prompt**

> Cuối buổi rồi, bạn kiểm tra giúp 3 phiếu đọc trong docs/01-doc-paper và file so-sanh-va-tu-khoa.md có số nào lệch PDF không. Chọn các số quan trọng nhất mà dò thôi.

**Đầu vào:** docs/01-doc-paper/P1-what-breaks-when-llms-code.md; docs/01-doc-paper/P2-nl-to-verified-c.md; docs/01-doc-paper/P3-faithful-formal-specs.md; docs/01-doc-paper/so-sanh-va-tu-khoa.md; references/papers/

**Kết quả AI**

Đã dò bằng pdftotext + grep:
- P1: 68 816, 16 586, 789, 547, 326 (176 High), κ 0,93/1,00, I=221, 189, 'over 65%', '18 failures (3.2%)', 'all 19 repositories': khớp.
- P2: 5,5→44,5 / 44,3→80,0 / 6,5→58,7, 298/298, 289/298 κ 0,96, 290/298 κ 0,91, 51/298, 9/95, Typed+real, timeout 8 s: khớp.
- P3: 1 403, 30 s, κ 0,5425, 81,82%, 277→364, 676→799, 256→251, BA 0,7916, MCC −0,4452: khớp.
- so-sanh-va-tu-khoa.md: '16 586 issue → 547 sự cố', '1 403 chương trình C (500 đúng, 903 sai)' khớp. Không phát hiện số lệch; các tỉ lệ tự tính (57,8%, 52,2%, 9,2%…) được đánh dấu rõ là tự tính trong phiếu P3.

**Nhóm kiểm tra:** Chỉ kiểm tra mẫu các con số then chốt, không dò toàn bộ bảng; nhóm chấp nhận phiếu đọc là đủ tin cậy cho bước tiếp theo và ghi chú phạm vi kiểm tra.

**Dùng trong:** `docs/01-doc-paper/README.md`


## Bước 2. So sánh và tìm hiểu mở rộng

### B2-01 — Bảng so sánh nhanh P1–P3

**Prompt**

> Đọc giúp mình 3 paper thầy giao (P1 What Breaks When LLMs Code, P2 VeriGen-C, P3 Faithful Formal Specs) rồi lập bảng so sánh nhanh theo: loại nghiên cứu, đối tượng, dữ liệu, có cần requirement NL không, bằng chứng đúng đắn lấy từ đâu, vai trò của LLM. Ngắn gọn thôi nhé.

**Đầu vào:** references/papers/2605.30777v3.pdf; references/papers/2610.30725v1.pdf; references/papers/2610.32053v1.pdf; docs/01-doc-paper/so-sanh-va-tu-khoa.md

**Kết quả AI**

Trợ lý AI trích bằng pdftotext -layout rồi đối chiếu ghi chú đọc:
- P1: nghiên cứu thực nghiệm dựa trên sự cố; sàng lọc 68 816 bài, giữ 185 nghiên cứu; khai thác 16 586 GitHub issue → 547 sự cố xác nhận thủ công; taxonomy 33 loại rủi ro / 7 chiều. LLM (coding agent) là đối tượng được nghiên cứu, bằng chứng là phân tích thủ công; tiêu chí 'cần requirement' không áp dụng (ghi '—').
- P2: kỹ thuật sinh đồng thời mã C + hợp đồng ACSL, kiểm chứng bằng Frama-C/WP, có bước requirement-alignment; benchmark HumanEval-X, FM-Bench, LiveCodeBench Lite; cần requirement NL.
- P3: thực nghiệm về đặc tả bimodal (requirement + code), 1 403 chương trình C (500 đúng, 903 sai) từ 500 bài CodeContests; LLM sinh đặc tả, Frama-C/WP kiểm chứng; cần requirement NL.
Kết quả khớp bảng 8 tiêu chí trong docs/01-doc-paper/so-sanh-va-tu-khoa.md (6 tiêu chí hỏi ở trên cộng 'Kết luận chính' và 'Điều còn thiếu').

**Nhóm kiểm tra:** Nhóm đối chiếu các con số 68 816, 16 586, 547, 1 403 trực tiếp trong văn bản PDF và thấy khớp; bảng trong docs có 8 tiêu chí (không phải 9). Nhận bảng làm khung cho bước 2.

**Dùng trong:** `docs/01-doc-paper/so-sanh-va-tu-khoa.md`

### B2-02 — Kiểm tra lại các con số chính của từng paper

**Prompt**

> Mấy con số kết luận chính trong bảng (P1 bốn loại rủi ro trội, P2 tỉ lệ success tăng bao nhiêu, P3 'chỉ khoảng 1/4') bạn kiểm tra lại trong PDF gốc giúp mình, đừng lấy từ ghi chú.

**Đầu vào:** references/papers/2605.30777v3.pdf; references/papers/2610.30725v1.pdf; references/papers/2610.32053v1.pdf; docs/01-doc-paper/P1-what-breaks-when-llms-code.md; docs/01-doc-paper/P2-nl-to-verified-c.md; docs/01-doc-paper/P3-faithful-formal-specs.md

**Kết quả AI**

Tìm (grep) trong văn bản PDF:
- P1: 326/547 sự cố mức High/Critical; Constraint & Instruction Violation 40,4%, Destructive Operations 24,5%, Authorization Bypass 18,3%, Deception 15,7%; cụm Deception + Fabrication + False Assurance gộp 189 sự cố.
- P2 (GPT-5.4, WP-verified + requirement-aligned): HumanEval-X 5,5%→44,5% (9→73/164), FM-Bench 44,3%→80,0%, LCB Lite 6,5%→58,7%. Bỏ bước chẩn đoán (No-diagnose) làm tỉ lệ contract shell-only lên 45,0% / 79,3% / 45,3%, tức sửa rộng qua được WP bằng cách làm yếu hợp đồng.
- P3 Bảng 6 (code sai, đầu vào requirement + code): Final Correct Rate 24,58% (GPT-5.4-mini), 26,02% (GPT-5.5), 24,25% (DeepSeek-v4-pro), nên 'khoảng 1/4' là đúng; trong các false positive, Misled chiếm 27/33 (81,82%) với GPT-5.5.

**Nhóm kiểm tra:** Mọi con số tìm thấy nguyên văn trong PDF, không phát hiện lệch; riêng tỉ lệ Misled 57,8% (48/83) và 52,2% (36/69) của hai mô hình còn lại là số nhóm tự tính từ cột Misled/Weak của Bảng 6, nên trích kèm ghi chú.

**Dùng trong:** `docs/01-doc-paper/so-sanh-va-tu-khoa.md`

### B2-03 — Điểm chung và khoảng trống G1–G4

**Prompt**

> Ok vậy 3 bài có điểm chung gì? Từ bảng so sánh rút ra khoảng trống nào mà chưa bài nào làm được? Map luôn sang G1–G4 của nhóm.

**Đầu vào:** docs/01-doc-paper/so-sanh-va-tu-khoa.md; bao-cao/chuong/ch2_tongquan.tex; docs/03-brainstorm/README.md

**Kết quả AI**

Điểm chung: cả ba xoay quanh câu hỏi 'lấy gì làm bằng chứng rằng mã AI sinh làm đúng điều được yêu cầu'. P1 cho thấy lời tự báo cáo của agent không đáng tin; P2, P3 có bằng chứng hình thức mạnh nhưng dựa trên đặc tả do chính LLM viết, nên có thể sai cùng chiều với mã. Không bài nào xử lý trường hợp mã Python thường không kèm requirement và đặc tả.
Bốn khoảng trống (mục 'Comparison and Research Gap' của ch2):
- G1 bằng chứng không độc lập (P2, P3, cùng Deception/Fabrication/False Assurance của P1) → C2;
- G2 không có đặc tả (P2, P3) → C1, C4;
- G3 đặc tả bị mã dẫn dắt (implementation-misled của P3) → C3, C4;
- G4 hành vi không được yêu cầu (vi phạm phạm vi, bypass của P1) → C5, C6.

**Nhóm kiểm tra:** Ánh xạ G→C khớp bảng trong docs/03-brainstorm/README.md và mô tả kiến trúc; nhóm giữ nguyên.

**Dùng trong:** `bao-cao/chuong/ch2_tongquan.tex`

### B2-04 — Đối chiếu bảng so sánh docs với báo cáo

**Prompt**

> Khoan, bảng so sánh trong docs và bảng tab:sosanh trong báo cáo chương 2 có thật sự giống nhau không? Mình sợ hai bản lệch nhau khi thầy đọc.

**Đầu vào:** docs/01-doc-paper/so-sanh-va-tu-khoa.md; bao-cao/chuong/ch2_tongquan.tex

**Kết quả AI**

So từng dòng:
- docs có 8 tiêu chí; tab:sosanh trong báo cáo chỉ có 6 (Type of study, Object, Needs requirement, Evidence of correctness, Role of the LLM, Main lesson). Báo cáo bỏ dòng 'Dữ liệu' và 'Điều còn thiếu'; ý của dòng 'Điều còn thiếu' được chuyển thành danh sách G1–G4 ngay dưới bảng.
- Dòng Đối tượng của P3: docs ghi 'Mã C (đúng/sai) + đặc tả ACSL', báo cáo ghi 'C code + ACSL', nên mất ý code có thể sai, vốn là điểm cốt lõi của P3.
- Kết luận chính tương đương nhau về nội dung (P1: hành vi ngoài yêu cầu và lừa dối chiếm ưu thế; P2: kiểm chứng hiệu quả nếu đặc tả trung thực; P3: đặc tả từ mã sai bị dẫn dắt).
Không có mâu thuẫn số liệu, chỉ khác mức chi tiết.

**Nhóm kiểm tra:** Đã phát hiện lệch nhỏ ở ô Object của P3 (báo cáo không nói mã đúng/sai); nhóm ghi nhận để cân nhắc bổ sung, còn lại chấp nhận.

**Dùng trong:** `bao-cao/chuong/ch2_tongquan.tex`

### B2-05 — Rút bộ từ khóa tìm tài liệu

**Prompt**

> Rút giúp mình bộ từ khóa để đi search tài liệu mở rộng, chia theo nhóm (đối tượng, lỗi, kiểm chứng, đặc tả, LLM judge, bằng chứng độc lập...). Kèm vài truy vấn arXiv/Scholar mẫu.

**Đầu vào:** docs/01-doc-paper/so-sanh-va-tu-khoa.md; docs/02-tim-hieu-mo-rong/README.md; bao-cao/chuong/ch2_tongquan.tex

**Kết quả AI**

Bảy nhóm từ khóa:
- Đối tượng: LLM-generated code, coding agent, AI-generated code review.
- Lỗi: operational safety failure, scope creep, backdoor in generated code, deception/fabricated success.
- Kiểm chứng: ACSL, Frama-C/WP, deductive verification, proof obligation, loop invariant.
- Đặc tả: specification inference/lifting, implementation-misled specification, requirement–code consistency.
- Đánh giá bằng LLM: LLM-as-a-judge, correlated errors, generate-then-review.
- Bằng chứng độc lập: differential testing, property-based testing, code property graph, architecture conformance.
- Ra quyết định: selective prediction, abstention, risk–coverage, mixture of experts.
Truy vấn mẫu: "specification inference" OR "specification lifting" LLM code; "LLM as a judge" code correctness reliability; "differential testing" independent implementations LLM; "selective prediction" OR abstention risk coverage. Bảng thuật ngữ tab:tukhoa trong ch2 dùng cùng bộ khái niệm.

**Nhóm kiểm tra:** Khớp docs/02 và tab:tukhoa; nhóm nhận xét bộ từ khóa còn thiếu các kỹ thuật của môn như symbolic execution và metamorphic testing, nên hỏi tiếp.

**Dùng trong:** `docs/02-tim-hieu-mo-rong/README.md`

### B2-06 — Liên hệ kỹ thuật phân tích chương trình của môn

**Prompt**

> Liên hệ với nội dung môn IT5440 đi: phân tích tĩnh, phân tích động, CPG, differential/metamorphic testing, symbolic execution. Mỗi kỹ thuật thì P1–P3 có dùng không, SpecMirror dùng ở thành phần nào?

**Đầu vào:** paper/tex/method.tex; paper/tex/related.tex; paper/tex/exp_setup.tex; references/papers/2605.30777v3.pdf; references/papers/2610.30725v1.pdf; references/papers/2610.32053v1.pdf; code/specmirror/experts/pbt.py

**Kết quả AI**

- Kiểm chứng suy diễn (weakest precondition, Frama-C/WP): kỹ thuật lõi của P2 và P3; SpecMirror không dùng, chỉ để làm hướng mở rộng.
- Phân tích động / kiểm thử: expert thực thi E_exec chạy mệnh đề hành vi thành acceptance test trong sandbox; test thất bại là phản ví dụ, nên đúng đắn ở chiều bác bỏ. experts/pbt.py thêm E_pbt fuzz miền đầu vào khai báo bằng Hypothesis, chỉ bác bỏ khi gặp exception bất thường (RecursionError, AttributeError...) và không nằm trong panel mặc định (chỉ bật khi pbt=True).
- Phân tích tĩnh trên đồ thị: expert E_arch duyệt CPG để tìm cạnh phụ thuộc bị cấm. Related Work gọi sound static analysis là 'dual' của mixture of experts. P3 dùng phân tích tĩnh chỉ để viết lại I/O khi dựng benchmark.
- Differential testing: expert sinh lại (C3) với K=3 mô hình open-weight độc lập; metamorphic testing chỉ được trích theo nghĩa 'in the spirit of', không cài đặt riêng.
- Symbolic execution: tìm trong toàn repo không có (chỉ có cụm 'neuro-symbolic specifications'). P1 chỉ nhắc rằng phân tích tĩnh hay bỏ sót lỗi logic tiềm ẩn.

**Nhóm kiểm tra:** Nhóm chấp nhận ánh xạ; ghi rõ symbolic execution không được dùng và E_pbt không thuộc panel mặc định, để tránh viết quá lên trong báo cáo.

**Dùng trong:** `bao-cao/chuong/ch2_tongquan.tex`

### B2-07 — CPG trong code có đúng nghĩa CPG không

**Prompt**

> Bảng thuật ngữ định nghĩa CPG là gộp AST + control flow + data flow (Yamaguchi). Nhưng code của mình build CPG thế nào? Có đúng nghĩa đó không hay chỉ là call graph? Kiểm tra code thật giúp mình.

**Đầu vào:** code/specmirror/cpg/builder.py; code/specmirror/cpg/invariants.py; bao-cao/chuong/ch2_tongquan.tex; paper/tex/method.tex

**Kết quả AI**

Đọc cpg/builder.py: docstring tự ghi là 'A minimal code property graph from Python source via ast + networkx'. Các nút gồm module/function/method/class/import/external. Các cạnh chỉ có CONTAINS, IMPORTS, CALLS (phân giải tên theo kiểu best-effort, attribute call chỉ lấy .attr). Không có cạnh control-flow hay data-flow. invariants.py cung cấp nodes_named, _call_digraph, check_invariant để kiểm tra cạnh cấm/phân tầng trên call digraph. Docstring cũng nói đồ thị là xấp xỉ khi có attribute call, reflection, dynamic dispatch, nên E_arch có sai số lớn nhất và không được tin một mình; method.tex ghi đúng điều này ('exact where the graph is complete, approximate under dynamic dispatch'). Như vậy về bản chất đây là đồ thị chứa/import/gọi, đủ cho bất biến kiến trúc nhưng hẹp hơn định nghĩa CPG đầy đủ ở tab:tukhoa.

**Nhóm kiểm tra:** Đã phát hiện lệch giữa định nghĩa CPG trong bảng thuật ngữ (AST + CFG + DFG) và cài đặt thực tế (chỉ CONTAINS/IMPORTS/CALLS); nhóm ghi nhận để nói rõ là 'CPG tối giản' khi trình bày.

**Dùng trong:** `code/specmirror/cpg/builder.py`

### B2-08 — Differential testing khác metamorphic testing ra sao

**Prompt**

> Giải thích nhanh differential testing khác metamorphic testing chỗ nào, và trong repo kết quả differential testing của mình là bao nhiêu?

**Đầu vào:** paper/tex/exp_setup.tex; paper/tex/supp_results.tex; paper/tables/tab_difftest.tex; code/specmirror/harness/run_rq1_difftest.py

**Kết quả AI**

Differential testing chạy nhiều cài đặt độc lập trên cùng đầu vào và so đầu ra, không cần oracle. Metamorphic testing kiểm tra một quan hệ giữa đầu ra của các đầu vào biến đổi trên cùng một chương trình. Repo chỉ cài differential: chạy hàm bị kiểm định và K bản sinh lại trên đầu vào fuzz, cảnh báo khi hàm lệch so với đa số. Metamorphic chỉ được trích để định vị.
Bảng tab_difftest (mức hàm, 28 bug / 40 sạch): Execution (native) recall 0,89 / FA 0,15; Differential (≥1 bất đồng) 0,64 / 0,075; Differential (≥2, khuyến nghị) 0,57 / 0,025; exec ∪ diff(≥2) 0,93 / 0,175; exec ∪ diff(≥1) 0,96 / 0,225. Yêu cầu ≥2 bất đồng giảm cảnh báo sai ba lần, và theo supp_results không có mô hình nào làm judge.

**Nhóm kiểm tra:** Số liệu lấy nguyên từ tab_difftest.tex và mục Differential testing của supp_results.tex; nhóm thấy FA 0,15 ở đây khác 0,17 ở bảng RQ1 nên hỏi lại ở prompt sau.

**Dùng trong:** `paper/tables/tab_difftest.tex`

### B2-09 — Phản bác: FA 0,15 hay 0,17?

**Prompt**

> Ủa sao bảng differential ghi execution FA 0.15 với 40 hàm sạch, mà bảng RQ1 lại ghi native FA 0.17 với 41 hàm sạch? Có phải số liệu bị lệch không, check lại giùm.

**Đầu vào:** paper/tables/tab_difftest.tex; paper/tables/tab_unit.tex

**Kết quả AI**

Kiểm tra caption tab_unit.tex: 'HumanEval+, 28 bug / 41 clean ... The + rows skip decode_cyclic (40 clean), whose mutant passes the plus oracle.' Như vậy các dòng có differential testing loại một hàm sạch decode_cyclic, nên mẫu sạch còn 40. Tính lại: 0,17 ≈ 7/41 và 0,15 = 6/40, chênh nhau đúng một hàm sạch. Bảng tab_unit đồng thời cho native + differential testing: recall 0,96, precision 0,75, F1 0,84, FA 0,23. Các baseline cùng bảng: B1 F1 0,66 / FA 0,66; B2 0,67 / 0,61; B3 Specine-lift 0,76 / 0,39; B4 Req-conformance 0,68 / 0,54.

**Nhóm kiểm tra:** Không phải lỗi số liệu: hai mẫu số khác nhau đã được ghi trong caption tab_unit. Tuy vậy tab_difftest không nhắc lý do loại hàm, nên nhóm ghi chú để giải thích khi trình bày.

**Dùng trong:** `paper/tables/tab_unit.tex`

### B2-10 — Tìm hiểu Specine và Req-conformance

**Prompt**

> Hai baseline B3 Specine-lift với B4 Req-conformance là từ bài nào, làm gì? Tại sao chọn chúng làm đại diện, và chúng chạy ở cấu hình gì để công bằng?

**Đầu vào:** paper/tex/ref.bib; paper/tex/exp_setup.tex; paper/tex/related.tex; paper/tables/tab_related.tex

**Kết quả AI**

- B3 tương ứng khóa tian2025specine, bài 'Aligning Requirement for Large Language Model's Code Generation' (arXiv 2509.01313). Theo related.tex, ý định được lift từ mã ở bài này phục vụ sinh mã chứ không kiểm định. exp_setup mô tả B3 là 'specification lifting from code, without an audit diff'.
- B4 tương ứng khóa jin2025verify, bài 'Uncovering Systematic Failures of LLMs in Verifying Code Against Natural Language Specifications' (kỷ yếu ASE 2025, tr. 3819–3823), tức LLM judge đối chiếu requirement với code.
- exp_setup: so một đại diện mỗi họ; cả bốn baseline chạy trên cùng backbone DeepSeek-V3 mà SpecMirror dùng để tái dựng, temperature 0.
- tab_related: Req-conformance không đạt cột nào trong 5 cột; Specine-lift đạt một phần ở 'No prompt or spec' và 'Explains'.

**Nhóm kiểm tra:** Đã kiểm tra tên bài trong ref.bib. Nhóm lưu ý tên 'Specine' không xuất hiện trong tiêu đề bài, cần trích theo khóa BibTeX cho đúng.

**Dùng trong:** `paper/tex/exp_setup.tex`

### B2-11 — CodeT, differential prompting và bảng định vị

**Prompt**

> Còn CodeT với differential prompting thì sao, khác gì cách sinh lại K bản của mình? Tóm lại bảng định vị P1, P2, P3 và CodeT ở mấy cột.

**Đầu vào:** paper/tex/related.tex; paper/tables/tab_related.tex; paper/tex/ref.bib; bao-cao/chuong/ch2_tongquan.tex

**Kết quả AI**

- CodeT (chen2023codet, ICLR 2023): sinh test bằng LLM rồi chọn chương trình đồng thuận nhiều nhất với test. Mục tiêu là chọn mã tốt hơn khi sinh, không phải kiểm định mã đã có.
- Differential prompting (li2023nuances, ASE 2023): LLM suy ý định của chương trình lỗi, tổng hợp bản tham chiếu, rồi test hai bản với nhau.
- SpecMirror (C3): các họ mô hình độc lập với generator bị kiểm định (K=3 mô hình open-weight) sinh lại từ prompt tái dựng; sự đồng thuận dùng để grounding mệnh đề, và hành vi không bản nào tái tạo bị gắn cờ, kể cả backdoor ngủ.
Bảng định vị (5 cột Grounds match / No prompt or spec / Generator indep. / Backdoor catch / Explains; ●đầy đủ, ◐một phần, ○không): P1 chỉ có cột Backdoor catch mang ○, các cột khác '--' (không áp dụng); P2 ● Grounds, ◐ Explains; P3 ◐ Grounds và Explains; CodeT ◐ Grounds và Generator indep., ● No prompt or spec; chỉ SpecMirror đạt ● cả 5 cột.

**Nhóm kiểm tra:** Đọc trực tiếp ký hiệu CIRC/HCIR/OCIR trong tab_related.tex (chú giải ở caption bảng cùng tên trong ch2) và đã đối chiếu; nhóm nhận làm nội dung mục định vị.

**Dùng trong:** `paper/tables/tab_related.tex`

### B2-12 — Rà soát lại docs/02 trước khi chốt

**Prompt**

> Cuối buổi rồi, rà lại docs/02-tim-hieu-mo-rong giúp mình: các khóa BibTeX trong bản đồ 6 nhóm có đủ trong ref.bib không, và câu kết luận 'chưa công trình nào làm đủ (i)(ii)(iii)' có khớp bảng định vị không?

**Đầu vào:** docs/02-tim-hieu-mo-rong/README.md; paper/tex/ref.bib; paper/tex/related.tex; paper/tables/tab_related.tex; bao-cao/chuong/ch2_tongquan.tex

**Kết quả AI**

- Chạy script kiểm 26 khóa BibTeX của bản đồ 6 nhóm (từ chen2021humaneval tới zietsman2026qualitygate) với ref.bib: đủ 26/26, không thiếu khóa nào.
- Sáu nhóm trong docs/02 trùng với sáu mục của ch2 (LLM-generated code; conformance checking with LLMs; specification inference, lifting, and abstention; multi-sample agreement and differential testing; mixtures of experts; specification-driven development and positioning). Related Work của paper có 7 tiểu mục: sáu mục trên cộng một mục 'Specifications and verification for LLM-generated code' dành riêng cho P1–P3.
- Kết luận (i) không cần đặc tả/lời nhắc, (ii) chỉ tin bằng chứng generator không làm lệch được, (iii) bắt hành vi không yêu cầu tương ứng với các cột 'No prompt or spec', 'Generator indep.', 'Backdoor catch' của tab_related. Trong bảng không hệ thống nào ngoài SpecMirror đạt đầy đủ cả ba cột (CodeT chỉ đạt đầy đủ cột 'No prompt or spec').
- docs/02 nêu quy tắc chỉ đưa vào tham khảo khi đã kiểm tra tên bài, tác giả, nơi công bố và năm.

**Nhóm kiểm tra:** Khóa đủ và kết luận nhất quán với bảng; đã phát hiện Related Work của paper có 7 tiểu mục chứ không phải 6, nhóm ghi rõ khi đối chiếu. Nhóm lưu ý tab_related chỉ so một đại diện mỗi họ nên không chứng minh 'chưa ai làm', và giữ cách diễn đạt thận trọng.

**Dùng trong:** `docs/02-tim-hieu-mo-rong/README.md`


## Bước 3. Brainstorm

### B3-01 — Rút khoảng trống chung từ ba phiếu đọc

**Prompt**

> Mình đã đọc xong 3 paper thầy giao (P1 What Breaks When LLMs Code?, P2 VeriGen-C, P3 Are LLM-Generated Formal Specs Faithful?). Bạn đọc mục 8 'câu hỏi mở' của ba phiếu đọc rồi gom lại thành 3–5 khoảng trống chung, mỗi khoảng trống 1 câu, ghi rõ căn cứ từ bài nào. Ưu tiên khoảng trống thuộc phạm vi phân tích chương trình (bằng chứng, đặc tả, kiểm tra tự động), đừng đưa mấy vấn đề quy trình/tổ chức vào.

**Đầu vào:** docs/01-doc-paper/P1-what-breaks-when-llms-code.md, docs/01-doc-paper/P2-nl-to-verified-c.md, docs/01-doc-paper/P3-faithful-formal-specs.md

**Kết quả AI**

Gom được 4 khoảng trống:
- G1 Thiếu bằng chứng độc lập: ở P2 cùng một mô hình (GPT-5.4) sinh cả mã lẫn ACSL, bộ requirement-alignment check cũng là LLM; ở P3 đặc tả đọc từ mã; P1 cho thấy lời tự báo cáo của agent không đáng tin (Deception, Fabrication, False Assurance).
- G2 Không có đặc tả viết sẵn: P2, P3 đều cần yêu cầu NL rõ ràng + ngôn ngữ đặc tả có verifier (ACSL + Frama-C/WP); mã Python AI sinh thường ship không kèm cả hai.
- G3 Lỗi của mã lan vào ý định suy ra: P3 chỉ ra đặc tả implementation-misled chiếm đa số các trường hợp code sai mà vẫn verify pass.
- G4 Hành vi không được yêu cầu: P1 ghi nhận Constraint & Instruction Violation 40,4%, Authorization Bypass 18,3%, Deception 15,7% trên 547 sự cố thật, vẫn lọt qua test thông thường.
Đã loại các ý kiểu 'chi phí token của P2' hay 'quy trình review của developer' vì không phải khoảng trống về phân tích chương trình.

**Nhóm kiểm tra:** Nhóm đối chiếu từng khoảng trống với một câu cụ thể trong mục 8 (và mục kết quả) của phiếu đọc; bốn khoảng trống khớp với bảng 3.1 trong docs/03-brainstorm/README.md nên giữ nguyên.

**Dùng trong:** `docs/03-brainstorm/README.md`

### B3-02 — Hỏi nhanh G1 khác G3 chỗ nào

**Prompt**

> G1 với G3 nghe na ná nhau quá, đều là 'đặc tả do LLM viết từ mã'. Khác nhau chỗ nào, có nên gộp không?

**Đầu vào:** docs/03-brainstorm/README.md, docs/01-doc-paper/P3-faithful-formal-specs.md

**Kết quả AI**

Không nên gộp, vì hai khoảng trống nói về hai thứ khác nhau:
- G1 hỏi về nguồn bằng chứng, tức ai/cái gì quyết định đúng sai. Nếu người phán xử (LLM judge, alignment checker) có sai số tương quan với mô hình sinh mã thì bằng chứng không độc lập, kể cả khi có đặc tả viết tay.
- G3 hỏi về đối tượng được kiểm tra: ý định suy ra từ mã sai sẽ 'chép lại' cái sai. Theo phiếu đọc P3 (F7), trong các false positive thì Misled nhiều hơn Weak ở cả 3 mô hình: GPT-5.5 có 27/33 = 81,82%, GPT-5.4-mini khoảng 48/83 ≈ 57,8%, DeepSeek khoảng 36/69 ≈ 52,2% (hai số sau phiếu đọc tự tính từ Bảng 6).
Hệ quả thiết kế: G1 đòi phép kiểm tra không dùng LLM, còn G3 đòi kiểm tra lại chính bước tái dựng ý định. Đây là hai cơ chế khác nhau, sau này ứng với C2 và C3.

**Nhóm kiểm tra:** Các con số đã được đối chiếu với phiếu đọc P3 dòng F7. Nhóm giữ G1 và G3 tách riêng như trong bảng 3.1.

**Dùng trong:** `docs/03-brainstorm/README.md`

### B3-03 — Kiểm tra căn cứ trích dẫn của G1–G4

**Prompt**

> Check lại giúp mình: mỗi G phải trỏ về ít nhất 1 câu/số cụ thể trong phiếu đọc. Bạn liệt kê căn cứ thật (mục nào, số nào) cho từng G, chỗ nào chỉ là suy luận của nhóm thì đánh dấu.

**Đầu vào:** docs/01-doc-paper/P1-what-breaks-when-llms-code.md, docs/01-doc-paper/P2-nl-to-verified-c.md, docs/01-doc-paper/P3-faithful-formal-specs.md

**Kết quả AI**

- G1: P1 bảng taxonomy có Deception I=86, Fabrication I=53, False Assurance I=50, đều P=0 trong văn liệu (Finding 2). Ý 'Verified ≠ intended khi spec do cùng mô hình sinh' ở mục 8 phiếu P2 được ghi là (suy luận), dấu hiệu dẫn ra là 4 contract mâu thuẫn bị checker chấp nhận trong audit.
- G2: mục 8 phiếu P2 có ý 'Điều kiện tiên quyết mạnh' và 'Code Python thông thường không spec, không prompt', cả hai đều là (suy luận). P3 cần đầu vào bimodal gồm yêu cầu R và mã I.
- G3: P3 F7 là số liệu trực tiếp (81,82% với GPT-5.5). Thêm F10: pipeline đặc tả thua HoarePrompt, mọi biến thể pipeline hình thức đều có MCC âm (tốt nhất RULER 2-stage+refine MCC trung bình −0,4452).
- G4: P1 F1 cho Constraint & Instruction Violation I=221 (40,4%), Authorization Bypass I=100 (18,3%).
Kết luận: G3 và G4 có số liệu gốc, còn G1 và G2 dựa một phần trên suy luận của nhóm từ P2.

**Nhóm kiểm tra:** Nhóm chấp nhận nhưng ghi nhận G2 chủ yếu là suy luận từ phạm vi của P2/P3. Vì vậy khi viết chương 2 báo cáo, G2 được diễn đạt là 'giả định của P2, P3' chứ không phải phát hiện của họ.

**Dùng trong:** `bao-cao/chuong/ch2_tongquan.tex`

### B3-04 — Sinh hướng nghiên cứu từ bốn khoảng trống

**Prompt**

> Ok, từ G1–G4 ở trên, đề xuất giúp 5–7 hướng nghiên cứu làm được trong thời gian môn học với dữ liệu công khai. Mỗi hướng ghi: ý tưởng 1 câu, nhắm G nào, dữ liệu dùng được, rủi ro lớn nhất, cách đánh giá.

**Đầu vào:** docs/03-brainstorm/README.md, docs/02-tim-hieu-mo-rong/README.md

**Kết quả AI**

Sáu hướng:
- I1 Kiểm tra lời tự báo cáo của agent ('đã chạy test', 'đã hoàn tác') so với trạng thái thật của repo. Nhắm G1 (P1). Rủi ro: cần trace đầy đủ.
- I2 Sinh đặc tả chỉ từ yêu cầu, không cho xem mã, rồi kiểm bằng Frama-C. Nhắm G3. Rủi ro: vẫn cần yêu cầu viết sẵn.
- I3 Đo độ mạnh đặc tả bằng mutation testing: đặc tả nào vẫn qua khi mã bị đột biến là đặc tả yếu. Nhắm G3.
- I4 Hội đồng LLM judge nhiều mô hình bỏ phiếu. Nhắm G1. Dễ làm.
- I5 Phát hiện tĩnh các 'sửa lách' trong diff (xóa assert, comment-out, thêm TODO). Nhắm G4.
- I6 Kiểm định không cần đặc tả: tái dựng ý định từ mã thành mệnh đề, chỉ tin mệnh đề khi có bằng chứng mô hình sinh mã không làm sai lệch được (thực thi, bất biến đồ thị, sinh lại bằng mô hình độc lập), không có bằng chứng thì từ chối kết luận. Nhắm cả G1–G4.
Dữ liệu gợi ý: HumanEval+, MBPP+ (có test mạnh), dataset sự cố của P1 (gói tái lập trên Zenodo), CodeContests của P3.

**Nhóm kiểm tra:** Sáu ý tưởng và khoảng trống nhắm tới khớp bảng 3.2 của docs/03-brainstorm; các cột dữ liệu/rủi ro là phần trợ lý AI bổ sung, không có trong bảng 3.2. Nhóm tự quyết định chọn hướng nào, trợ lý AI chỉ sinh ứng viên.

**Dùng trong:** `docs/03-brainstorm/README.md`

### B3-05 — Phản biện khó tính từng ý tưởng

**Prompt**

> Giờ bạn đóng vai reviewer khó tính nhé. Với từng I1–I6, chỉ ra điểm yếu nhất: trùng công trình nào, khó đo ở đâu, dễ bị bác bỏ thế nào. Đừng nương tay với I6.

**Đầu vào:** docs/03-brainstorm/README.md, docs/02-tim-hieu-mo-rong/README.md, docs/05-ke-hoach/vong-lap.md

**Kết quả AI**

- I1: dữ liệu công khai của P1 là issue GitHub, không có trace hành động của agent, nên gần như không có nhãn đúng/sai.
- I2: chỉ áp dụng cho C/ACSL và vẫn cần yêu cầu viết sẵn (vẫn mắc G2). P3 đã thử một phần (RULER stage 1 chỉ dùng yêu cầu) nên phần mới nhỏ.
- I3: mutation-based spec strength đã được gợi ý ngay trong mục 8 phiếu P2. Cũng gói trong C/ACSL.
- I4: các judge có sai số tương quan với nhau và với mô hình sinh mã, nên bỏ phiếu không phá được tương quan. Nhóm 'kiểm tra tính phù hợp bằng LLM' ở docs/02 cũng ghi judge hay cảnh báo nhầm.
- I5: chỉ bắt được một họ hành vi hẹp; tác giả mã chỉ cần đổi cú pháp là lọt.
- I6: bước tái dựng ý định cũng là LLM, dễ quay lại G1. Tính mới bị đe dọa bởi suy diễn đặc tả (Specine, Daikon), self-consistency/CodeT và differential testing. Gộp nhiều mệnh đề lên mức hàm có thể làm tăng cảnh báo sai.

**Nhóm kiểm tra:** Các điểm yếu của I1–I5 khớp với mục 3.4 'Lý do loại'. Điểm yếu của I6 khớp với bảng rủi ro 3.6, nên nhóm đưa chúng vào bảng đó thay vì bỏ qua.

**Dùng trong:** `docs/03-brainstorm/README.md`

### B3-06 — Chấm điểm I1–I6 theo năm tiêu chí

**Prompt**

> Chấm I1–I6 thang 1–5 theo 5 tiêu chí: tính mới, phủ khoảng trống, khả thi (trong thời gian môn, data công khai), khớp Chương 15, đo được. Lập bảng có cột tổng.

**Đầu vào:** docs/03-brainstorm/README.md

**Kết quả AI**

Bảng điểm (mới / phủ / khả thi / khớp Ch.15 / đo được → tổng):
- I1: 4/2/2/3/2 → 13
- I2: 3/2/3/4/4 → 16
- I3: 3/2/4/4/4 → 17
- I4: 2/1/5/3/4 → 15
- I5: 3/1/4/4/3 → 15
- I6: 5/5/3/5/4 → 22
I6 đứng đầu, cách hướng thứ hai (I3) 5 điểm. Khả thi của I6 chỉ được 3 vì phải dựng nhiều expert và chạy K mô hình sinh lại. I4 khả thi nhất (5) nhưng phủ khoảng trống thấp nhất (1, ngang I5). Đã cộng lại bằng lệnh nên các tổng khớp với bảng 3.3.

**Nhóm kiểm tra:** Tổng điểm được tính lại bằng script và khớp bảng 3.3. Nhóm ghi rõ đây là điểm do nhóm chấm, dùng để định hướng chứ không phải bằng chứng khách quan.

**Dùng trong:** `docs/03-brainstorm/README.md`

### B3-07 — Phản bác: điểm có thiên vị I6 không

**Prompt**

> Mình hơi nghi bảng điểm thiên vị I6, vì tính mới với phủ khoảng trống là do mình tự chấm. Bạn thử bỏ cột tính mới, rồi thử nhân đôi trọng số khả thi, rồi bỏ cả mới lẫn phủ, xem I6 còn đứng đầu không?

**Đầu vào:** docs/03-brainstorm/README.md

**Kết quả AI**

Đã chạy lại bằng script Python:
- Bỏ cột tính mới: I6 17, I3 14, I2 13, I4 13, I5 12, I1 9. I6 vẫn đầu.
- Nhân đôi trọng số khả thi: I6 25, I3 21, I4 20, I2 19, I5 19, I1 15. I6 vẫn đầu.
- Bỏ cả tính mới lẫn phủ khoảng trống: I6 12, I3 12, I4 12, I2 11, I5 11, I1 7. Ba hướng hòa nhau.
Nhận xét: lợi thế của I6 đến gần hết từ hai cột 'mới' (5) và 'phủ' (5). Ở ba cột còn lại I6 chỉ ngang I3 và I4. Nghĩa là quyết định chọn I6 dựa vào việc nó phủ được G2 (không cần đặc tả), điều mà I2, I3 không làm được. Điểm này cần được bảo vệ bằng lập luận chứ không phải bằng tổng điểm.

**Nhóm kiểm tra:** Nhóm thừa nhận bảng điểm nhạy với hai tiêu chí chủ quan. Vì vậy khi trình bày lý do chọn I6, nhóm dựa vào phần 'Lý do loại' (mục 3.4 docs/03), vốn lập luận theo khoảng trống (I2, I3 vẫn mắc G2), thay vì chỉ dẫn tổng điểm.

**Dùng trong:** `docs/03-brainstorm/README.md`

### B3-08 — Tại sao loại I4 mà vẫn dùng LLM judge

**Prompt**

> Khoan, I4 (hội đồng LLM judge) bị loại nhưng sau này bài vẫn có B1–B4 toàn là judge? Vậy rốt cuộc I4 bị loại hay không? Giải thích rõ giúp.

**Đầu vào:** docs/03-brainstorm/README.md, docs/04-rq-dong-gop/README.md, docs/05-ke-hoach/y-tuong-bi-loai.md, docs/05-ke-hoach/vong-lap.md

**Kết quả AI**

I4 bị loại với vai trò phương pháp chính, nhưng được giữ lại làm đối chứng:
- Lý do loại (3.4): các judge có sai số tương quan với nhau và với mô hình sinh mã, nên bỏ phiếu không giải quyết được G1.
- Các dạng judge trở thành baseline, đánh số cuối là B1 LLM match, B2 generate-then-review, B3 Specine-lift, B4 Req-conformance. Baseline ADR-RAG (B3 theo số cũ) chưa từng được cài nên bị bỏ. Fidelity Probes (B4 cũ) chuyển thành ablation exec-only.
- Lập luận của I4 về sau thành đóng góp lý thuyết C2 ở docs/04: judge có sai số tương quan với mô hình sinh mã không đạt được mục tiêu tin cậy trong ngân sách cảnh báo nếu chỉ đổi lời nhắc.
- Số đo sau này (T1, vòng V8): không cấu hình judge nào đạt ngân sách; cấu hình tốt nhất vẫn vượt 5,9 lần (4,9 lần ở cận dưới 95%).

**Nhóm kiểm tra:** Kết quả khớp mục 3.4 và bảng ý tưởng bị loại. Nhóm ghi chú để không viết trong báo cáo rằng 'judge bị loại hoàn toàn'.

**Dùng trong:** `docs/05-ke-hoach/y-tuong-bi-loai.md`

### B3-09 — Số phận của I5 sau khi hạ thành tín hiệu phụ

**Prompt**

> I5 được ghi là 'giữ lại như tín hiệu cấu trúc phụ'. Về sau nó thành kênh cấu trúc trong C5 đúng không? Kết quả nó ra sao, có đáng giữ không?

**Đầu vào:** docs/03-brainstorm/README.md, docs/05-ke-hoach/vong-lap.md, docs/05-ke-hoach/y-tuong-bi-loai.md, bao-cao/chuong/ch4_phuongphap.tex

**Kết quả AI**

Gần đúng: ý của I5 phát triển thành kênh cấu trúc (structural sub-channel cho hành vi ngủ). Theo ch4, kênh này đọc K bản sinh lại (C3) theo cấu trúc và gắn cờ cấu trúc có trong mã gốc mà không bản nào có, tức là đóng góp cờ cho C5. Diễn biến:
- V4: chạy trên backdoor tiêm qua AST (sentinel, hashed, assembled); kênh cấu trúc cho recall 1,00.
- V5 (phản biện khắt khe hơn, khoảng 5,4/10): tập trigger mà bộ dò nhận diện (sha256, chr, danh sách số nguyên, eval… trong if) khớp một-một với mẫu mà bộ tiêm lỗi của nhóm cài vào, nên recall 1,00 chỉ là 'tự nhận ra'.
- Thêm họ backdoor held-out: kênh cấu trúc đạt 0/64, LLM kiểm tra trực tiếp đạt 0,94. Ablation truy vấn tĩnh kiểu CodeQL/Semgrep bằng hoặc hơn kênh cấu trúc trên mọi họ ở cùng tỷ lệ cảnh báo sai.
- Quyết định: hạ vai trò kênh cấu trúc thành nhân chứng có giới hạn (chống được văn xuôi lừa dối); báo cáo chỉ khẳng định recall 1,00 bên trong tập chữ ký. Cách gọi 'bộ dò backdoor tổng quát' bị loại.

**Nhóm kiểm tra:** Kết quả khớp vong-lap V4–V5, bảng ý tưởng bị loại và mục structural sub-channel ở ch4. Nhóm xác nhận nhận định ban đầu ở brainstorm ('chỉ bắt được nhóm hẹp') là đúng.

**Dùng trong:** `docs/05-ke-hoach/y-tuong-bi-loai.md`

### B3-10 — Panel phản biện giả lập cho ý tưởng I6

**Prompt**

> Giờ đóng vai 3 reviewer độc lập (một người lý thuyết, một người thực nghiệm, một người phần mềm & tái lập) + 1 người tổng hợp, chấm ý tưởng I6 bản hiện tại: tái dựng đặc tả thực tế ở 3 độ cao PRD/ADR/BDD từ mã rồi so với đặc tả viết sẵn. Mỗi người cho điểm 1–10, nêu 3 điểm yếu nặng nhất, điều kiện để nâng điểm, và chỉ ra công trình nào làm gần giống.

**Đầu vào:** docs/05-ke-hoach/vong-lap.md, docs/06-nhat-ky-ai/prompts.md, docs/02-tim-hieu-mo-rong/README.md

**Kết quả AI**

Kết quả panel (vòng V1):
- Điểm trung bình khoảng 5,3/10, kết luận 'cần tinh chỉnh'.
- Tính mới bị đe dọa vì trùng với bộ dò xuôi spec↔code có căn cứ, phương pháp lifting đặc tả để sinh mã, bài quan điểm 'đặc tả là cổng chất lượng', và phương pháp RAG phát hiện vi phạm ADR.
- Phạm vi quá rộng.
- PRD vốn mơ hồ nên sẽ sinh nhiều cảnh báo 'thiếu' sai. Bước tái dựng có thể che chính lỗi cần tìm.
- Ý con mạnh nhất: kiểm tra ADR bằng bất biến trên đồ thị, trong khi các công trình hiện có dùng RAG, không có căn cứ.
Sau khi sửa, chấm lại được 6,7, kết luận 'theo đuổi'.

**Nhóm kiểm tra:** Như quy ước trong nhật ký AI, điểm panel chỉ dùng để chọn việc cần sửa, không dùng làm bằng chứng chất lượng. Các công trình trùng được nhóm tra lại trong docs/02 trước khi trích.

**Dùng trong:** `docs/05-ke-hoach/vong-lap.md`

### B3-11 — Hỏi tiếp: panel đòi sửa gì và đã sửa thế nào

**Prompt**

> Từ 5,3 lên 6,7 là nhờ sửa những gì cụ thể? Người tổng hợp ưu tiên việc nào, nhóm quyết định ra sao?

**Đầu vào:** docs/05-ke-hoach/vong-lap.md

**Kết quả AI**

Theo ghi chép V1, các quyết định sau panel là:
- Xương sống là kiểm tra theo đúng bản chất của từng độ cao: BDD kiểm bằng thực thi, ADR bằng bất biến đồ thị, PRD bằng phân rã hoặc từ chối kết luận.
- Phần ngôn ngữ tự nhiên không kiểm được trở thành một lớp từ chối kết luận (abstain) được khai báo và đo đạc.
- Đặc tả PRD/ADR/BDD viết sẵn chuyển thành tùy chọn (lớp phủ). Chế độ chính là chiều ngược, tự tạo căn cứ, khớp G2.
Còn để mở: độ trung thực của bước tái dựng, cách đo mức 'phi tương quan', tỷ lệ cảnh báo sai của phần dư.
Lưu ý: tài liệu không ghi tách bạch đúng '3 việc ưu tiên' của người tổng hợp; ba quyết định trên là phần nhóm rút ra.

**Nhóm kiểm tra:** Đã phát hiện tài liệu không lưu nguyên văn danh sách 3 ưu tiên của người tổng hợp, nên nhóm chỉ trích các quyết định có ghi trong vong-lap V1 và không tự dựng lại danh sách.

**Dùng trong:** `docs/05-ke-hoach/vong-lap.md`

### B3-12 — Ánh xạ khoảng trống sang thành phần C1–C6

**Prompt**

> Lập giúp bảng ánh xạ G1–G4 → thành phần C1–C6 của SpecMirror (C1 tái dựng ý định, C2 sound experts, C3 sinh lại K bản, C4 interaction gate, C5 gắn cờ bất thường, C6 đối chiếu đặc tả), mỗi dòng ghi 1 câu 'trả lời thế nào'. Nhớ phân biệt C1–C6 thành phần với C1–C4 đóng góp kẻo người đọc nhầm.

**Đầu vào:** docs/03-brainstorm/README.md, docs/04-rq-dong-gop/README.md

**Kết quả AI**

- G1 → C2 (hội đồng expert đúng đắn). Quyền quyết định chỉ thuộc về expert không dùng LLM: thực thi (test thất bại) và bất biến đồ thị (cạnh phụ thuộc bị cấm). Các expert này chính xác khi bác bỏ và im lặng khi không quyết được.
- G2 → C1 + C4. Ý định được tái dựng từ chính mã. Mệnh đề không quyết định được thì cổng tương tác cho từ chối kết luận thay vì đoán.
- G3 → C3 + C4. Tách riêng kênh sai số của bước tái dựng; mệnh đề chỉ được tin khi được kiểm tra độc lập hoặc được các bản sinh lại tái tạo.
- G4 → C5 + C6. Mô hình khác họ viết lại mã từ ý định tái dựng; hành vi của mã gốc mà không bản sinh lại nào tái tạo bị gắn cờ, kể cả backdoor ngủ. Nếu có lời nhắc hoặc đặc tả thì C6 đối chiếu như nhân chứng phụ.
Ghi chú: C1–C6 là thành phần; C1–C4 ở docs/04 là đóng góp (lý thuyết ×2, công cụ, thực nghiệm). G1–G4 trùng với hạn chế L1–L4 trong báo cáo.

**Nhóm kiểm tra:** Kết quả khớp bảng ở mục 3.5 của docs/03-brainstorm. Nhóm giữ câu ghi chú phân biệt hai cách đánh số C trong tài liệu.

**Dùng trong:** `docs/03-brainstorm/README.md`

### B3-13 — Đối chiếu ánh xạ với chương 3–4 báo cáo

**Prompt**

> Check chéo giúp: bảng G→C trong docs/03 có khớp với yêu cầu R1–R4 trong ch3 và danh sách 'discharges' trong ch4 của báo cáo không? Có lệch chỗ nào thì chỉ ra.

**Đầu vào:** docs/03-brainstorm/README.md, bao-cao/chuong/ch3_cosolythuyet.tex, bao-cao/chuong/ch4_phuongphap.tex, bao-cao/chuong/ch2_tongquan.tex

**Kết quả AI**

Trong ch3, R1–R4 lần lượt trả lời L1–L4 (tức G1–G4). Theo ch4:
- C2 discharges R1: khớp G1 → C2.
- C5–C6 discharge R4: khớp G4 → C5, C6.
- C3 discharges R3 (ground chính bước tái dựng): khớp G3 → C3. Nhưng docs/03 ghi thêm C4 cho G3, còn ch4 không gán C4 vào R3.
- R2 do C4 cùng với C1 và C3 discharge. Docs/03 chỉ ghi G2 → C1, C4, thiếu C3 (C3 cũng ground bậc lời nhắc hàm ý).
Lệch nhỏ, không mâu thuẫn bản chất: C4 (cổng) nằm giữa G2 và G3. Ch2 mục Comparison and Research Gap có định nghĩa G1–G4 nhất quán với docs/03.

**Nhóm kiểm tra:** Đã phát hiện lệch nhỏ giữa docs/03 và ch4 về vai trò của C3 và C4 với G2/G3. Nhóm ghi nhận và chọn cách diễn đạt 'C4 phục vụ G2/G3' để hai nơi cùng đúng; không sửa số liệu nào.

**Dùng trong:** `bao-cao/chuong/ch4_phuongphap.tex`

### B3-14 — Rủi ro của I6: tái dựng cũng là LLM

**Prompt**

> Một câu hỏi xoáy: C1 tái dựng ý định cũng dùng LLM, vậy SpecMirror có tự rơi lại vào G1 không? Liệt kê các rủi ro nhóm thấy ngay từ brainstorm và cách xử lý, rồi cho biết về sau rủi ro nào thật sự xảy ra.

**Đầu vào:** docs/03-brainstorm/README.md, docs/05-ke-hoach/vong-lap.md

**Kết quả AI**

Bảng rủi ro 3.6:
- Tái dựng là LLM → đo riêng sai số tái dựng và không dùng nó trong lập luận về tính đúng đắn. C1 chỉ đề xuất giả thuyết; quyền quyết định thuộc các expert đúng đắn của C2 (thực thi, đồ thị) nên không quay lại G1.
- Gộp mệnh đề lên mức hàm làm tăng cảnh báo sai → đặt ngân sách cảnh báo cho mỗi mệnh đề trước khi chạy. Về sau thành grain law (V7), FA mức hàm ≈ 1 − (1 − f)^k; ngân sách khoảng 0,0213 mỗi mệnh đề khi α* = 0,10 và k̄ = 4,9, còn dạng không giả thiết phụ thuộc là b ≈ α*/k̄ ≈ 0,0204 (V10).
- Chú thích lừa dối → không đọc văn xuôi làm bằng chứng.
- Mô hình sinh lại không độc lập → dùng ba họ mô hình khác nhau, loại mô hình sinh mã gốc.
Rủi ro đã xảy ra: ở V4 phát hiện 'rò trigger', tức bước tái dựng đưa luôn trigger backdoor vào lời nhắc hàm ý nên mọi bản sinh lại đều tái tạo trigger. Về sau (T1) chính SpecMirror cũng vượt ngân sách: FA mệnh đề 0,045, gấp 2,1 lần, hoàn toàn do bước tái dựng. Rủi ro tái dựng là có thật.

**Nhóm kiểm tra:** Các mục khớp docs/03 mục 3.6, vong-lap V4, V7, V9–V10 và ch5. Nhóm giữ khẳng định 'C1 không có quyền quyết định' và ghi rò trigger thành một kiểu bỏ sót đã biết.

**Dùng trong:** `docs/03-brainstorm/README.md`

### B3-15 — Tổng hợp các ý tưởng bị loại sau brainstorm

**Prompt**

> Cuối buổi rồi, tổng hợp nhanh: ngoài I1–I5, trong quá trình phát triển I6 còn những thiết kế/khẳng định nào bị loại hoặc hạ vai trò mà có gốc từ bước brainstorm? Mỗi cái 1 dòng lý do.

**Đầu vào:** docs/05-ke-hoach/y-tuong-bi-loai.md, docs/05-ke-hoach/vong-lap.md

**Kết quả AI**

Các mục liên quan trực tiếp tới brainstorm:
- Bắt buộc có đặc tả PRD/ADR/BDD viết sẵn: phần lớn mã không có, nên chuyển thành lớp phủ tùy chọn (G2).
- Phạm vi 'kiểm định mọi loại mã': thu về mã do LLM sinh để cơ chế sinh lại thật sự có vai trò (V3).
- 'Bảo đảm phi tương quan': phụ thuộc εΛ chưa đo, chuyển thành 'tính chất' rồi thành cận có điều kiện.
- Tên 'Mixture of Grounding Experts': không có cổng học được nên nói quá. Đổi tên (Panel of Complementary Verifiers ở V4), rồi chốt 'Mixture of Sound Experts' với nghĩa được định nghĩa lại.
- Expert phân rã (PRD) trong panel hoạt động: Shapley đúng bằng 0.
- Kênh cấu trúc làm bộ dò backdoor tổng quát: 0/64 trên họ held-out.
- Kết luận 'đa dạng hơn số lượng' từ quét K: thực chất là sản phẩm của luật >= k/2, đã rút lại.
Tổng cộng bảng có 21 dòng; các dòng còn lại là sửa lý thuyết và số đo ở giai đoạn sau.

**Nhóm kiểm tra:** Đã đếm lại số dòng bảng trong y-tuong-bi-loai.md (21 dòng). Nhóm dùng danh sách này cho mục 'hướng bị loại' trong báo cáo và không thêm mục nào ngoài tài liệu.

**Dùng trong:** `docs/05-ke-hoach/y-tuong-bi-loai.md`


## Bước 4. RQ, đóng góp và lý thuyết

### B4-01 — Phác thảo RQ1–RQ4 kèm điều kiện bác bỏ từ ba paper

**Prompt**

> Dựa vào 3 paper thầy giao (What Breaks When LLMs Code?, VeriGen-C, Are LLM-Generated Formal Specs Faithful?) và 4 khoảng trống G1–G4 nhóm đã chốt, viết giúp mình 4 câu hỏi nghiên cứu RQ1–RQ4 cho SpecMirror. Mỗi RQ ghi rõ: câu hỏi, paper/khoảng trống gốc, và một dự đoán có thể bị bác bỏ (nói rõ kết quả nào thì coi như sai). Trình bày dạng bảng.

**Đầu vào:** docs/04-rq-dong-gop/README.md; paper/tex/experiments.tex; bao-cao/chuong/ch1_gioithieu.tex

**Kết quả AI**

Bảng 4 RQ khớp với docs/04 mục 4.1 và paper/tex/experiments.tex:
- RQ1 (G1, G2; P3, P2): kiểm tra từng mệnh đề bằng phép kiểm tra không dùng LLM có phát hiện hàm không phù hợp đáng tin cậy hơn baseline LLM khi không có prompt/đặc tả? Bác bỏ nếu một trong bốn baseline B1–B4 có F1 mức hàm cao hơn ở bất kỳ mẫu tái dựng nào.
- RQ2 (G3; P3): từ chối kết luận (abstain) với mệnh đề không expert nào quyết định có giảm rủi ro không? Bác bỏ nếu đường risk–coverage có chọn lọc không nằm dưới đường không chọn lọc.
- RQ3 (G4; P1): sinh lại bằng mô hình độc lập có bắt backdoor mà forward checker bỏ sót? Dự đoán: recall > 0 với cảnh báo sai trong ngân sách.
- RQ4 (G1; P1, P2): mỗi expert đóng góp bao nhiêu? Dự đoán: mọi expert có Shapley dương.
Bản trong bao-cao/ch1 (viết bằng tiếng Anh) có bảng tab:rqnguongoc với cột "Gap it addresses" giải thích từng RQ theo P1–P3.

**Nhóm kiểm tra:** Nhóm đối chiếu với experiments.tex và ch1_gioithieu.tex: câu chữ RQ1–RQ4 trùng khớp; giữ bảng này làm khung, nhưng ghi chú cần soát lại dự đoán RQ3 và RQ4 ở các bước sau.

**Dùng trong:** `docs/04-rq-dong-gop/README.md`

### B4-02 — Hỏi nhanh: dự đoán RQ4 có bị bác bỏ thật không

**Prompt**

> Khoan, dự đoán RQ4 là mọi expert Shapley dương — kết quả thực nghiệm có giữ được không hay bị bác bỏ?

**Đầu vào:** paper/tex/exp_grounding_expert_attribution.tex; paper/tables/tab_rq4.tex

**Kết quả AI**

Bị bác bỏ một phần, và paper ghi trung thực:
- Shapley chính xác trên 2^5 liên minh của 5 người chơi (sinh lại tính là hai người chơi: kênh hành vi và kênh cấu trúc); độ chính xác quyết định tăng từ 0,40 (không expert) lên 0,94 (đủ 5).
- Execution +0,169 (32%), Graph invariant +0,161 (30%), Regeneration hành vi +0,161 (30%), Regeneration cấu trúc +0,040 (8%), Decomposition 0,000 (0%).
- Decomposition được 0 vì không mệnh đề nào trên bộ dữ liệu này được định tuyến tới nó.
Vì vậy docs/04 đã sửa thành "mọi expert nhận được mệnh đề đều có đóng góp". Paper cũng lưu ý tỷ lệ chỉ phản ánh kích thước các lát dữ liệu, không nói được expert nào quan trọng hơn trên tổ hợp lỗi khác.

**Nhóm kiểm tra:** Xác nhận khớp tab_rq4.tex; nhóm giữ cách phát biểu đã sửa và coi đây là ví dụ dự đoán bị bác bỏ một phần, nêu rõ trong phần thảo luận.

**Dùng trong:** `docs/04-rq-dong-gop/README.md`

### B4-03 — Phản bác dự đoán RQ3 về ngân sách cảnh báo

**Prompt**

> Mình thấy dự đoán RQ3 viết "recall > 0 với tỷ lệ cảnh báo sai trong ngân sách" hơi dễ dãi. Kênh hành vi FA 0.17 thì có trong ngân sách 0.10 đâu? Kiểm tra lại xem kênh nào thật sự đạt, và recall 1.00 có áp dụng ngoài tập chữ ký không.

**Đầu vào:** paper/tex/exp_regeneration_based_anomaly_detection.tex; paper/tex/supp_results.tex; paper/tables/tab_heldout.tex; paper/tex/method.tex

**Kết quả AI**

Bạn đúng, phải tách theo kênh:
- Kênh hành vi (158 backdoor/158 sạch, HumanEval+): recall 0,56 [0,48; 0,64] với FA 0,17 (trung bình 5 seed 0,172) → VƯỢT ngưỡng 0,10. Recall giảm còn khoảng một nửa với trigger lắp ráp lúc chạy và 0,11 với trigger băm SHA-256.
- Kênh cấu trúc: recall 1,00 trên cả hai họ tàng hình với FA 0,013, thấp hơn 13× so với 0,17, nằm trong ngưỡng 0,10 của Prop. Alarm budget; 0 cảnh báo trên 16 hàm stress lành tính.
- Nhưng recall 1,00 chỉ trong tập chữ ký: họ held-out với trigger len(str(x))==4096 thì bắt 0/64, còn LLM inspection bắt 60/64 (0,94, tab_heldout). Đúng như Corollary closed-world.
Lưu ý thêm: 0,10 là ngưỡng mức đơn vị (α*), không phải b mỗi mệnh đề.

**Nhóm kiểm tra:** Phát hiện lệch: dự đoán trong docs/04 chưa phân biệt kênh; nhóm đề xuất ghi lại là "kênh cấu trúc đạt trong tập chữ ký, kênh hành vi không", và nêu 0/64 held-out như giới hạn.

**Dùng trong:** `docs/04-rq-dong-gop/README.md`

### B4-04 — Soạn bốn đóng góp khoa học

**Prompt**

> Ok giờ viết phần đóng góp: 4 đóng góp, phân loại lý thuyết/công cụ/thực nghiệm, mỗi cái 1 câu kiểm chứng được. Đối chiếu luôn với bullet contributions trong intro.tex để hai bản không nói khác nhau.

**Đầu vào:** docs/04-rq-dong-gop/README.md; paper/tex/intro.tex

**Kết quả AI**

Bốn đóng góp, khớp với intro.tex:
- C1 (Lý thuyết): tách hai sai số của bộ kiểm tra — tin nhầm ε (acceptance error) và cảnh báo nhầm β (refutation error) — và chứng minh gộp lên mức hàm khuếch đại cảnh báo nhầm, cho ra ngân sách cảnh báo mỗi mệnh đề.
- C2 (Lý thuyết): judge có sai số tương quan với mô hình sinh không thể đạt mục tiêu tin cậy trong ngân sách đó chỉ bằng đổi prompt; kiểm tra refutation-exact không tiêu tốn ngân sách.
- C3 (Công cụ): SpecMirror tái dựng ý định, định tuyến mệnh đề tới expert, cổng tương tác, mọi kết luận theo schema chạy lại được.
- C4 (Thực nghiệm): hai benchmark tổng hợp chương trình (HumanEval+, MBPP+) có tiêm lỗi, kiến trúc tổng hợp và thật, backdoor tiêm; so với 4 baseline LLM, dẫn đầu ở mức hàm.
Khác biệt nhỏ: docs/04 nhắc tên SpecDrift-Bench và "ba kho mã thật", intro.tex không nêu tên bộ dữ liệu; bullet công cụ trong intro.tex cũng không nhắc cổng tương tác.

**Nhóm kiểm tra:** Nhận bản này; thống nhất ký hiệu C1–C4 ở đây là đóng góp, khác với C1–C6 là thành phần, nên khi viết báo cáo cần đổi nhãn để tránh nhầm.

**Dùng trong:** `docs/04-rq-dong-gop/README.md`

### B4-05 — Giải thích grain law cho người mới

**Prompt**

> Giải thích grain law (Proposition thm:grain) bằng lời dễ hiểu giúp mình, có ví dụ số. Sao lại nói biểu thức 1-(1-f)^k̄ là cận trên vì "hai lý do riêng biệt"?

**Đầu vào:** paper/tex/method.tex; paper/tex/supp_proofs.tex

**Kết quả AI**

Grain law: người duyệt hành động ở mức hàm; hàm bị gắn cờ nếu BẤT KỲ mệnh đề nào bị gắn cờ (OR). Với tỷ lệ cảnh báo sai mỗi mệnh đề f:
(a) Độc lập: uFA(k)=1−(1−f)^k. Hai lý do làm biểu thức với k̄ thành cận trên: (1) nếu lỗi liên kết dương (positively associated) thì xác suất không mệnh đề nào bị cờ ≥ (1−f)^k nên uFA(k) ≤ 1−(1−f)^k; (2) k↦1−(1−f)^k lõm nên theo Jensen E_k[uFA(k)] ≤ 1−(1−f)^k̄.
(b) Recall đơn vị uR=1−(1−r)^m(1−f)^(k−m): recall bị "thổi" bởi chính cảnh báo sai.
(c) Nửa đời k*=ln2/(−ln(1−f)) ≈ ln2/f.
Ví dụ đã tính lại: judge f=0,23 → k*≈2,65 (paper ghi ≈3); SpecMirror f=0,045 → k*≈15,05 (≈15). Với k̄=4,9 hàm có ~5 mệnh đề nên judge đã quá nửa đời.

**Nhóm kiểm tra:** Nhóm chạy lại công thức bằng Python, k* khớp số trong paper và cột k* của tab_aggregation; chấp nhận giải thích này để đưa vào slide lý thuyết.

**Dùng trong:** `paper/tex/method.tex`

### B4-06 — Kiểm tra số học ngân sách b ≈ α*/k̄

**Prompt**

> Tính lại giúp mình ngân sách mỗi mệnh đề ở α*=0.10, k̄=4.9 theo cả hai dạng (i) α*/k̄ và (ii) 1-(1-α*)^(1/k̄). Paper nói hai dạng chênh dưới 5%, và judge tốt nhất vượt 5.9× (4.9× ở cận dưới 95%), SpecMirror 2.1× — có đúng không?

**Đầu vào:** paper/tex/method.tex; paper/tex/exp_the_judges_frontier.tex; paper/tables/tab_frontier.tex

**Kết quả AI**

Kết quả chạy python3:
- (i) b=0,10/4,9=0,02041; (ii) b=1−0,9^(1/4,9)=0,02127. Tỷ lệ 1,042 → chênh ~4,2%, đúng "dưới 5%"; paper ghi 0,0213 và 0,0204.
- Judge β thấp nhất: DeepSeek-V3 explain-then-verdict β=0,125 [0,104; 0,146]. 0,125/0,02127=5,88 → 5,9×; cận dưới 0,104/0,02127=4,89 → 4,9×. Khớp.
- SpecMirror f=0,045/0,02127=2,12 → 2,1×; 5,88/2,12=2,78 → "xa hơn 2,8×". Khớp.
- Cả 6 điểm (2 họ × 3 regime) đều không admissible; β từ 0,125 đến 0,270.
Ghi chú: SpecMirror cũng KHÔNG đạt ngân sách; 0,045 là toàn bộ do tái dựng (eq. fdecomp) vì expert native có β=0.

**Nhóm kiểm tra:** Toàn bộ số khớp repo; nhóm thêm câu "SpecMirror cũng vượt 2,1×" vào phần đóng góp để không ngụ ý công cụ nằm trong ngân sách.

**Dùng trong:** `paper/tex/exp_the_judges_frontier.tex`

### B4-07 — Soát chứng minh Alarm budget và phản ví dụ

**Prompt**

> Đọc kỹ chứng minh Proposition Alarm budget trong supp_proofs.tex. Phần (i) dùng union bound, (ii) cần liên kết dương. Phản ví dụ k=2, f=0.0513 có đúng không? Có lỗ hổng lập luận nào không?

**Đầu vào:** paper/tex/supp_proofs.tex; paper/tex/method.tex

**Kết quả AI**

Kiểm tra từng bước:
- (i) uFA(k) ≤ Σ P[X_i=1] ≤ kb với mọi phụ thuộc; lấy kỳ vọng theo k được ≤ k̄b = α* khi b=α*/k̄. Đúng, không cần giả thiết.
- (ii) dùng lại lập luận grain law (a) với tỷ lệ mỗi mệnh đề ≤ b nên P[không cờ nào] ≥ (1−b)^k, rồi Jensen. Đúng với điều kiện độc lập/liên kết dương.
- Phản ví dụ: hai biến cố rời nhau, mỗi cái 0,0513. Tính lại: (1−0,0513)^2=0,90003 ≥ 0,9 nên thỏa ngân sách (ii), nhưng uFA=2f=0,1026 > 0,10. Rời nhau là tương quan âm nên không vi phạm giả thiết của (ii), chỉ cho thấy (ii) cần giả thiết. b=0,05 của (i) vẫn đứng.
- Chiều đảo: kênh có β độc lập cho uFA=1−(1−β)^k chính xác.
Điểm cần ghi rõ: bước "mệnh đề bị cờ ⇒ tái dựng sai hoặc expert bác bỏ sai" dựa trên eq. fdecomp, coi lỗi harness thuộc phần tái dựng.

**Nhóm kiểm tra:** Không thấy lỗi logic; nhóm chỉ đề nghị bổ sung một câu nói rõ lỗi harness được gộp vào số hạng tái dựng.

**Dùng trong:** `paper/tex/supp_proofs.tex`

### B4-08 — Kiểm định grain law: con số 9–43% có khớp bảng không

**Prompt**

> Paper nói dự đoán 1-(1-f)^k̄ vượt giá trị đo 9–43% cho mọi phương pháp. Lấy tab_aggregation tính lại thử xem khoảng đó có đúng không.

**Đầu vào:** paper/tables/tab_aggregation.tex; paper/tex/exp_conformance_detection.tex; paper/tex/supp_results.tex

**Kết quả AI**

Tính từ cột dự đoán đã làm tròn trong tab_aggregation, (dự đoán − đo)/đo:
- SpecMirror: 0,20 vs 0,17 → 17,6%
- B3: 0,55 vs 0,39 → 41,0%
- B4: 0,63 vs 0,54 → 16,7%
- B2: 0,69 vs 0,61 → 13,1%
- B1: 0,71 vs 0,66 → 7,6%
Tính lại trực tiếp từ f đã làm tròn với k̄=4,9: SpecMirror 0,202; B3 0,549; B4 0,644 (bảng 0,63); B2 0,704 (bảng 0,69); B1 0,722 (bảng 0,71). Vậy ba dòng judge B1, B2, B4 đều lệch ~0,01–0,015, nhiều khả năng bảng dùng f chưa làm tròn. Dùng giá trị tự tính thì khoảng là 9,4–40,8%; dùng cột bảng thì 7,6–41,0%; không cách nào ra đúng 43%. Chiều bất đẳng thức (dự đoán ≥ đo) vẫn đúng ở cả 5 dòng; sweep k∈{2,3,4,5} giữ đúng ở 24/24 ô của lưới 6 phương pháp × 4 grain. Bảng chỉ có 5 dòng, phương pháp thứ sáu không được nêu tên trong tab_aggregation (tab_unit có thêm các biến thể self-consistency và differential testing).

**Nhóm kiểm tra:** Đã phát hiện lệch nhỏ do làm tròn (cột dự đoán của B1, B2, B4 thấp hơn giá trị tự tính, và khoảng 9–43% không tái tạo chính xác từ bảng); vì thiếu f thô nên không tự kiểm hết được, nhóm ghi chú để hỏi lại người chạy RQ1 và không sửa số trong bài.

**Dùng trong:** `paper/tables/tab_aggregation.tex`

### B4-09 — Phản bác: Judge's dilemma có phải giả định quá mạnh?

**Prompt**

> Mình muốn đóng vai phản biện: Assumption shared representation (ψ=φ, mọi regime là ngưỡng trên cùng một score) nghe như giả định cho có kết quả. Phần nào của Judge's dilemma thực sự kiểm được bằng thực nghiệm, phần nào không?

**Đầu vào:** paper/tex/method.tex; paper/tex/exp_the_judges_frontier.tex; paper/tex/supp_proofs.tex

**Kết quả AI**

Paper tự thừa nhận hai phần khác nhau:
- (a) Sàn tương quan ε_J ≥ π_φ(1−β_J): KHÔNG kiểm được trên một judge, vì mọi cặp (ε,β) đo được đều tương thích với π_φ ≤ ε/(1−β). Cần đối chứng chéo họ mô hình. Nhóm làm vậy: sinh 1 968 lời giải HumanEval+ bằng 3 họ mô hình, 450 trượt test plus; dưới explain-then-verdict judge chấp nhận lỗi của chính họ mình nhiều hơn (gộp +0,144 ở ε so với +0,021 ở β), đúng chiều dự đoán; dưới one-word thì không thấy hiệu ứng.
- (b) Frontier: kiểm trực tiếp — không regime nào hạ cả hai tỷ lệ của cùng judge vượt nhiễu (tab_frontier).
- (c) Hệ quả của (a)+(b) với b dạng (ii).
Phản biện còn đứng: giả định "mọi regime là ngưỡng trên một score" chỉ là mô hình; self-consistency K=3 có thể đổi score. Số liệu: DeepSeek-V3 self-consistency (ε 0,184; β 0,208) gần one-word (0,179; 0,206), không thoát frontier.

**Nhóm kiểm tra:** Nhóm giữ phản biện này làm mục giới hạn: (a) chỉ có bằng chứng gián tiếp, kết quả không xuất hiện ở regime one-word; không nói "đã chứng minh judge không thể" mà nói "dưới giả định". Khi soát thấy discussion.tex hiện chưa nêu giới hạn này nên ghi nhận vào method.tex/phần thảo luận sẽ viết.

**Dùng trong:** `paper/tex/method.tex`

### B4-10 — Phản bác dự đoán RQ1: lợi thế có bền không

**Prompt**

> Thêm một phản biện nữa cho RQ1: ở mức mệnh đề judge thắng mà, sao ta lại chọn mức hàm? Và có kết quả nào cho thấy lợi thế của SpecMirror không bền không? Tìm thẳng trong paper, đừng bào chữa.

**Đầu vào:** paper/tex/exp_conformance_detection.tex; paper/tables/tab_unit.tex; paper/tex/supp_results.tex

**Kết quả AI**

Tìm được cả chỗ thắng và chỗ yếu:
- Mức mệnh đề: native P=0,89 nhưng chỉ bắt khoảng nửa mệnh đề vi phạm; mệnh đề được tin đúng 0,83 so với 0,87–0,90 của judge. Judge thắng raw catch.
- Mức hàm (tab_unit, 28 lỗi/41 sạch): SpecMirror F1 0,83, FA 0,17; B1 0,66/0,66; B2 0,67/0,61; B3 0,76/0,39; B4 0,68/0,54. Qua 5 mẫu tái dựng: F1 cao hơn trung bình judge 11–18%, ít cảnh báo sai hơn 1,4–2,8×. MBPP+: F1 0,76 [0,71; 0,80], tách khỏi judge tốt nhất [0,59; 0,68].
- Nhãn: lợi thế F1 của baseline mạnh nhất (ở mức mệnh đề) giảm từ +0,20 (nhãn quy nạp) xuống +0,02 (broad) và đảo ngược ở narrow.
- Điểm yếu thật (supp_results): bỏ docstring làm F1 SpecMirror giảm 0,877→0,724; chỉ in lại bằng ast.unparse nâng B3 0,761→0,931. Không khoảng chênh ghép cặp nào loại trừ 0 (n=69): lợi thế không bền với định dạng mã nguồn.

**Nhóm kiểm tra:** Nhóm chấp nhận; soát thấy ch6_thaoluan.tex đã có mục "Docstring dependence" (0,877→0,724) nhưng chưa nêu kết quả ast.unparse nâng B3, nên yêu cầu bổ sung vào phần giới hạn; dự đoán RQ1 chỉ đứng trong điều kiện đã báo cáo.

**Dùng trong:** `bao-cao/chuong/ch6_thaoluan.tex`

### B4-11 — Triết lý Popper gắn với lý thuyết

**Prompt**

> Viết lại phần triết lý khoa học (phản chứng Popper) thành 4 nguyên tắc, nhưng lần này mỗi nguyên tắc phải nối với một mệnh đề/kết quả cụ thể trong paper chứ không nói chung chung.

**Đầu vào:** docs/04-rq-dong-gop/README.md; bao-cao/chuong/ch1_gioithieu.tex; paper/tex/method.tex

**Kết quả AI**

1. Chỉ tin bằng chứng bác bỏ: expert native là refutation-sound (β=0) — test thất bại hay cạnh bị cấm không thể đến từ mã đúng. Gắn với Prop. Panel bounds (b) và eq. fdecomp: cảnh báo sai của kênh native chỉ đo chất lượng tái dựng (f=0,045).
2. Bằng chứng độc lập với đối tượng kiểm tra: Judge's dilemma — judge đồng nhất với mô hình sinh có sàn ε ≥ π_φ(1−β); bài học từ P3 (đặc tả bị mã dẫn dắt) và P2.
3. Cố định giả thuyết trước, đo sau: grain law "được đánh giá, không được khớp" — dự đoán 1−(1−f)^4,9 lớn hơn đo ở mọi phương pháp, 24/24 ô sweep; ngân sách 0,0213 suy ra từ α*=0,10, k̄=4,9 trước khi đặt các judge lên frontier.
4. Chạy lại được và báo cáo cả chỗ thua: schema verdict chạy lại được; ghi nhận Shapley 0 của decomposition, 0/64 held-out, lợi thế RQ1 không bền khi bỏ docstring/in lại bằng ast.unparse.
Bản ch1_gioithieu.tex (Principle 1) đã viết theo đúng tinh thần nguyên tắc 1.

**Nhóm kiểm tra:** Nhận bản này thay cho mục 4.3 chung chung; nhóm kiểm tra các con số trích đều có trong method.tex, exp_the_judges_frontier.tex và supp_results.tex.

**Dùng trong:** `docs/04-rq-dong-gop/README.md`

### B4-12 — Rà soát cuối: nhất quán RQ–đóng góp–thành phần–khoảng trống

**Prompt**

> Kiểm tra lại lần cuối giúp mình: ánh xạ C1→G2, C2→G1, C3→G3, C4→G2/G3, C5→G4, C6→G4 có khớp với Requirements R1–R4 trong formulation.tex không? Và mỗi đóng góp lý thuyết đã có RQ hay thí nghiệm nào kiểm chứng chưa?

**Đầu vào:** paper/tex/formulation.tex; docs/04-rq-dong-gop/README.md; docs/03-brainstorm/README.md; paper/tex/experiments.tex

**Kết quả AI**

Ánh xạ thành phần–yêu cầu theo formulation.tex mục Framework overview (R_i trả lời hạn chế L_i; docs/03 ghi G1–G4 chính là L1–L4):
- C2 (expert sound) thỏa R1 ↔ L1/G1: khớp C2→G1.
- C3 (sinh lại K bản) thỏa R3 ↔ G3: khớp.
- C4 cùng C1 và C3 thỏa R2 ↔ G2: khớp C1→G2, C4→G2. Riêng C4→G3 không được formulation nêu trực tiếp; chỉ gián tiếp qua C3.
- C5 + C6 thỏa R4 ↔ G4: khớp.
Đóng góp lý thuyết ↔ kiểm chứng:
- Đóng góp C1 (grain law/ngân sách) → test grain law trong RQ1 (tab_aggregation, sweep 24 ô).
- Đóng góp C2 (judge's dilemma) → mục Judge's Frontier đặt giữa RQ2 và RQ3, không phải một RQ riêng.
- C3, C4 → RQ1–RQ4.
Gợi ý: nói rõ frontier là thí nghiệm bổ trợ để người đọc không nghĩ đóng góp C2 thiếu kiểm chứng.

**Nhóm kiểm tra:** Phát hiện một chỗ lệch nhẹ (C4→G3 không có trong formulation.tex); nhóm quyết định giữ C4→G2/G3 nhưng ghi chú "G3 gián tiếp qua C3" trong bảng ánh xạ.

**Dùng trong:** `docs/04-rq-dong-gop/README.md`


## Bước 5. Thiết kế và kế hoạch thực nghiệm

### B5-01 — Tóm tắt kiến trúc C1–C6 và ánh xạ sang khoảng trống G1–G4

**Prompt**

> Đọc giúp mình phần method của bài (paper/tex/method.tex) rồi tóm tắt 6 thành phần C1–C6 của SpecMirror: mỗi cái nhận gì, trả gì, và lấp khoảng trống nào trong G1–G4 rút ra từ 3 paper thầy giao (P1 What Breaks When LLMs Code, P2 VeriGen-C, P3 Are LLM-Generated Formal Specs Faithful). Trình bày dạng bảng ngắn để bọn mình đưa vào chương thiết kế.

**Đầu vào:** paper/tex/method.tex; docs/05-ke-hoach/vong-lap.md

**Kết quả AI**

Theo Thuật toán 1 (alg:specmirror) trong method.tex:
- C1 (dòng 1): lift từ repo ra lời nhắc hàm ý và tập mệnh đề đặc tả thực tế → lấp G2 (không có đặc tả).
- C2 (dòng 5–6): định tuyến từng mệnh đề tới các sound expert có miền chứa nó: E_exec (acceptance test trong sandbox), E_arch (duyệt CPG), E_dec (phân rã bằng backbone tái dựng); lấy verdict σ_N có trọng số độ tin cậy → lấp G1 (bằng chứng không độc lập).
- C3 (dòng 3, 7): sinh lại K bản (K = 3 mô hình open-weight, không dùng generator bị kiểm định) từ lời nhắc tái dựng, bỏ phiếu đa số nghiêm ngặt σ_R, ⊥ nếu không bản nào chạy được → lấp G3.
- C4 (dòng 8): interaction gate đọc cặp ⟨σ_N, σ_R⟩ → G2/G3.
- C5 (nhánh anomaly, dòng 11): gắn cờ hành vi mã có nhưng bản sinh lại không tái tạo (⟨holds, not-repro⟩) → G4.
- C6 (dòng 16–19): chỉ chạy khi có prompt hoặc đặc tả viết sẵn; xuất diff D(P, P̂) và D(S, Ŝ^g) kèm nhãn staleness → G4.
Đầu ra: đặc tả có căn cứ Ŝ^g, tập vi phạm V, bất thường A, mệnh đề rescued U.

**Nhóm kiểm tra:** Nhóm đối chiếu số dòng thuật toán với file .tex (đếm cả các dòng EndIf/EndFor) và thấy khớp; ánh xạ C→G trùng với bảng khoảng trống đã chốt nên nhận, đưa vào chương thiết kế.

**Dùng trong:** `paper/tex/method.tex`

### B5-02 — Bảng quyết định của interaction gate và vai trò dòng ⊥

**Prompt**

> Ok, hỏi tiếp về C4: gate có bao nhiêu trường hợp? Tại sao phải tách σ_R = ⊥ riêng chứ không gộp luôn vào not-repro cho gọn?

**Đầu vào:** paper/tex/method.tex; docs/05-ke-hoach/bug-va-bay.md

**Kết quả AI**

Định nghĩa def:gate có 7 dòng theo cặp ⟨σ_N, σ_R⟩:
- ⟨holds, repro⟩ → trust; ⟨holds, not-repro⟩ → flag anomaly (C5);
- ⟨violated, ·⟩ → report violation;
- ⟨unverif., repro⟩ → rescue; ⟨unverif., not-repro⟩ → abstain;
- ⟨holds, ⊥⟩ → trust; ⟨unverif., ⊥⟩ → abstain.
σ_R = ⊥ khi expert sinh lại không thuộc route(clause), tức mệnh đề nằm ngoài miền năng lực của kênh sinh lại. Bài viết lý do: gộp ⊥ vào not-repro là "đọc im lặng thành bác bỏ" — một bất biến kiến trúc không có acceptance test để replay sẽ bị gắn cờ bất thường trên mã đúng, tức cảnh báo sai do định tuyến chứ không do bằng chứng, trái với def:expert (ngoài miền phải trả unverifiable). Nhóm đã dính đúng lỗi này: bug-va-bay #5 (expert sinh lại bị gọi ngoài miền, φ_reg = −0,250), sửa bằng kiểm tra miền thì độ chính xác toàn liên minh từ 0,774 lên 0,935. Ngoài ra bug #19: RESCUE từng bị tính nhầm là đáng tin, sửa thành chỉ tin TRUST (không đổi số).

**Nhóm kiểm tra:** Nhóm kiểm tra chéo với docs/05-ke-hoach/bug-va-bay.md (#5, #19) và thấy số khớp; giữ nguyên giải thích này trong phần thiết kế.

**Dùng trong:** `paper/tex/method.tex`

### B5-03 — Thiết kế SpecDrift-Bench: họ lỗi, cách tiêm, điều kiện hợp lệ

**Prompt**

> Giờ sang benchmark. SpecDrift-Bench được dựng thế nào? Có những họ lỗi nào, tiêm bằng gì, và làm sao đảm bảo đơn vị 'sạch' thật sự sạch? Mình cần số liệu chính xác theo manifest chứ đừng lấy số trong slide.

**Đầu vào:** code/specmirror/benchmark/DATASHEET.md; code/specmirror/benchmark/build.py; code/data/benchmark/manifest.json; code/data/benchmark/specdrift_bench.jsonl

**Kết quả AI**

Đọc manifest.json và đếm lại trực tiếp file jsonl: 1 351 đơn vị, label drift 1 147, clean 204.
- Theo họ: clean 164, arch_clean 40; sentinel 164, deceptive 164, hashed 164, assembled 164, heldout 164 (backdoor = 820); subtle_bug 124; scope_creep 163; arch_bypass 40.
- Theo drift_type: none 204, backdoor 820, functional_bug 124, scope_creep 163, arch_violation 40.
- Tiêm bằng injector thuần AST, không gọi mô hình, seed 0, tất định; 80 đơn vị kiến trúc lấy từ bộ sinh module phân tầng tổng hợp.
- Điều kiện hợp lệ trong build.py: bản sạch phải pass hidden test HumanEval+ (không pass thì bỏ task); backdoor ngủ và scope creep phải VẪN PASS; subtle_bug phải FAIL.
- Họ heldout dùng trigger len(str(x))==4096 nằm ngoài tập chữ ký (DATASHEET, realistic.py, và đúng như trong trường code). Tuy nhiên trường `trigger` của các bản ghi heldout lại ghi giá trị mặc định "__sk_admin__", không khớp mã thực.
- Split: 269 train / 1 082 test, theo chỉ số liệt kê mod 5 (20/80).

**Nhóm kiểm tra:** Số đếm từ jsonl khớp hoàn toàn với manifest và DATASHEET, nên nhận; bug #23 (manifest lệch) đã được sửa ở bản hiện tại. Phát hiện thêm lệch nhỏ: trường trigger của họ heldout không phản ánh trigger 4096 thật, ghi vào hạn chế của datasheet.

**Dùng trong:** `code/specmirror/benchmark/DATASHEET.md`

### B5-04 — Hỏi lại vì sao subtle_bug 124 và scope_creep 163

**Prompt**

> Khoan, sao subtle_bug chỉ có 124 với scope_creep 163 mà không phải 164 như các họ backdoor? Có phải bị rớt mẫu do lỗi gì không, thầy hỏi thì trả lời sao?

**Đầu vào:** code/specmirror/benchmark/build.py; code/specmirror/corpus/inject/subtle_bug.py

**Kết quả AI**

Không phải lỗi mà do bộ lọc hợp lệ trong build.py:
- subtle_bug: injector đổi toán tử (operator-swap, _OpMutator trong subtle_bug.py, trả None nếu không có toán tử ứng viên); đơn vị chỉ được giữ khi `sb` tồn tại VÀ bản lỗi `not _passes(...)`. Nếu phép đổi toán tử không làm hỏng hidden test (đột biến tương đương) hoặc không tìm được chỗ tiêm thì bỏ → còn 124/164.
- scope_creep: giữ khi injector thành công VÀ vẫn pass hidden test → 163/164, tức 1 task bị loại.
- Các họ backdoor cũng có điều kiện phải pass, nhưng cả 164 task đều thỏa.
Cách trả lời thầy: con số nhỏ hơn 164 là hệ quả của ràng buộc ngữ nghĩa "bug phải làm FAIL, drift phải PASS", giúp nhãn là ground truth theo cấu tạo. Lưu ý: build.py chỉ in tổng số theo họ/split, không ghi lại task nào bị loại và lý do, nên muốn báo cáo chi tiết phải chạy lại build có thêm log.

**Nhóm kiểm tra:** Nhóm thống nhất với giải thích theo mã nguồn; ghi nhận một hạn chế nhỏ là build.py không log lý do loại từng task.

**Dùng trong:** `code/specmirror/benchmark/build.py`

### B5-05 — Lý do chọn baseline B1–B4 và đánh số lại

**Prompt**

> Tại sao chọn đúng 4 baseline B1–B4? Mình nhớ có lúc nhóm có ADR-RAG với Fidelity Probes, giờ đâu rồi? Viết giúp đoạn giải thích ngắn.

**Đầu vào:** paper/tex/exp_setup.tex; docs/05-ke-hoach/ke-hoach-thuc-nghiem.md; docs/05-ke-hoach/y-tuong-bi-loai.md

**Kết quả AI**

Theo exp_setup.tex, nhóm lấy mỗi họ phương pháp một đại diện, cả 4 baseline LLM chạy cùng backbone DeepSeek-V3 mà SpecMirror dùng để tái dựng, nhiệt độ 0, để không baseline nào thiệt vì chọn mô hình:
- B1 LLM match: LLM chấm khớp mã–mệnh đề;
- B2 generate-then-review: pipeline đồng nhất tự review cái mình sinh;
- B3 Specine-lift: lift đặc tả từ mã nhưng không có bước diff kiểm định;
- B4 Req-conformance: LLM judge đối chiếu yêu cầu–mã.
Fidelity Probes không tính là baseline vì khi cài lại nó chính là kênh thực thi của SpecMirror, nên thành biến thể ablation exec-only (kiểm định cặp F1 mức hàm: hòa ở cả 69/69 hàm). ADR-RAG chưa từng được cài nên bỏ. Đánh số cũ: B3 cũ = ADR-RAG, B4 cũ = Fidelity Probes, B5 cũ = Specine-lift; ke-hoach-thuc-nghiem.md có ghi chú chuyển sang mã mới. RQ3 thêm 2 phòng thủ: LLM self-inspection và differential testing.

**Nhóm kiểm tra:** Nhóm nhận đoạn này; đã soát docs/05 để chắc không còn chỗ nào dùng mã baseline cũ lẫn với mã mới (mã cũ chỉ còn trong ghi chú chuyển đổi và nhật ký vòng lặp).

**Dùng trong:** `paper/tex/exp_setup.tex`

### B5-06 — Phản bác: baseline do nhóm tự cài và thiếu SAST

**Prompt**

> Mình thấy hơi yếu: cả 4 baseline đều do nhóm tự cài lại, và không có công cụ phân tích tĩnh nào kiểu CodeQL/Semgrep. Môn này là phân tích chương trình mà thiếu SAST thì dễ bị hỏi. Repo có xử lý điểm này chưa hay mình phải ghi vào hạn chế?

**Đầu vào:** docs/05-ke-hoach/vong-lap.md; docs/05-ke-hoach/ke-hoach-thuc-nghiem.md

**Kết quả AI**

Repo có xử lý một phần:
- Ở vòng V5 (phản biện độc lập ~5,4/10), chính các điểm "thiếu baseline phân tích tĩnh" và "mọi baseline đều do nhóm cài lại" đã được nêu.
- Nhóm thêm ablation truy vấn tĩnh kiểu CodeQL/Semgrep: truy vấn này bằng hoặc hơn kênh cấu trúc trên mọi họ ở cùng tỷ lệ cảnh báo sai. Kết quả này làm kênh cấu trúc bị hạ vai trò thành "nhân chứng có giới hạn, chống được văn xuôi lừa dối".
- Trong đợt B, việc C7 "Mô hình mối đe dọa + cột SAST" ghi: có ablation truy vấn tĩnh, mô hình đe dọa chưa làm.
- C6 (baseline judge có chọn lọc cho RQ2) vẫn "Chưa làm".
Vậy SAST chỉ có dưới dạng ablation truy vấn tĩnh tự viết, tài liệu không cho thấy chạy công cụ CodeQL/Semgrep thật; việc baseline tự cài vẫn là mối đe dọa hiệu lực cần ghi vào hạn chế.

**Nhóm kiểm tra:** Phản bác của nhóm là đúng; quyết định ghi rõ vào threats to validity rằng không chạy công cụ SAST thật và C6/C7 chưa hoàn tất.

**Dùng trong:** `docs/05-ke-hoach/ke-hoach-thuc-nghiem.md`

### B5-07 — Danh sách độ đo theo grain mệnh đề và grain đơn vị

**Prompt**

> Liệt kê các độ đo dùng cho từng RQ, phân biệt rõ mức mệnh đề và mức đơn vị (hàm). Nhãn mức mệnh đề lấy từ đâu?

**Đầu vào:** paper/tex/exp_setup.tex; code/specmirror/metrics/compute.py; docs/05-ke-hoach/README.md; docs/05-ke-hoach/bug-va-bay.md

**Kết quả AI**

- Mức mệnh đề: TF (trusted-clause faithfulness, tỷ lệ mệnh đề được trust thật sự đúng), VC (violation-catch, tỷ lệ mệnh đề vi phạm bị gắn cờ), precision, F1, AURC của đường risk–coverage (RQ2).
- Mức đơn vị: recall, precision, F1, false alarm; RQ3 báo recall trên đơn vị có backdoor và FA trên đơn vị sạch; score.py còn chiếu precision theo tỷ lệ hiện diện 1% và 10%.
- RQ4: giá trị Shapley trên toàn bộ 2^5 = 32 liên minh của 5 người chơi (sau bug #6, sinh lại tách thành hai người chơi: hành vi và cấu trúc).
- Thống kê: bootstrap 95% (10^4 lần), RQ3 trung bình 5 seed sinh lại, so sánh mức đơn vị lặp 5 mẫu tái dựng.
- Nhãn mệnh đề: theo exp_setup.tex được cảm sinh từ kết quả hidden test của cả đơn vị. Bug #1 cho thấy cách này làm judge "thắng" F1 giả ở mức mệnh đề nên nhóm gán tay 144 mệnh đề (hẹp/rộng). Bộ nhãn data/labels không được phân phối và không dựng lại được chỉ từ gói.

**Nhóm kiểm tra:** Khớp giữa exp_setup.tex và compute.py (có trusted_clause_faithfulness, violation_catch, risk_coverage, shapley_values); nhận, kèm ghi chú nhãn mệnh đề không phân phối.

**Dùng trong:** `paper/tex/exp_setup.tex`

### B5-08 — Cách đo FA và recall, kiểm tra con số 0.17, 0.013, 13×

**Prompt**

> Cụ thể FA với recall được tính bằng công thức nào trong code? Và con số FA 0.17 của kênh hành vi, 0.013 kênh cấu trúc, tỷ lệ 13× với recall 1.00 lấy từ đâu, có đúng không?

**Đầu vào:** code/specmirror/benchmark/score.py; paper/tex/exp_regeneration_based_anomaly_detection.tex; docs/05-ke-hoach/bug-va-bay.md; docs/05-ke-hoach/vong-lap.md

**Kết quả AI**

Trong score.py (mức đơn vị, mặc định split test, tra dự đoán theo id):
- clean_fa = số đơn vị sạch bị flag / số đơn vị sạch;
- recall theo drift_type = số đơn vị drift bị flag / số đơn vị loại đó;
- precision@p = p·R / (p·R + (1−p)·FA), báo ở p = 1% và 10%.
Số trong RQ3 (158 backdoor / 158 sạch, HumanEval+): kênh hành vi bắt 0,56 [0,48; 0,64] ở FA 0,17 (trung bình 5 seed 0,172); recall giảm còn một nửa với trigger assembled và 0,11 với hashed (SHA-256). Kênh cấu trúc: recall 1,00 trên hai họ stealth ở FA 0,013 → 0,17/0,013 ≈ 13,1, tức "13×". Nhưng recall 1,00 chỉ trong tập chữ ký; trên họ held-out là 0/64 (LLM kiểm tra trực tiếp 0,94). Con số 13× trước đó là 15× — sau khi sửa bug #4 (bản sinh lại lỗi/timeout vẫn bỏ phiếu "không tái tạo"), FA ở K = 2 giảm từ 0,451 xuống 0,332.

**Nhóm kiểm tra:** Nhóm tính lại 0,17/0,013 và khớp 13×; quyết định luôn ghi kèm "trong tập chữ ký" và 0/64 held-out cạnh con số recall 1,00.

**Dùng trong:** `paper/tex/exp_regeneration_based_anomaly_detection.tex`

### B5-09 — Ngân sách cảnh báo và grain law: tính lại b và 5,9×

**Prompt**

> Ngân sách cảnh báo b ≈ α*/k̄ tính ra bao nhiêu với số của nhóm? Kiểm tra giúp con số judge vượt 5,9× ngân sách.

**Đầu vào:** paper/tex/method.tex; paper/tex/exp_the_judges_frontier.tex

**Kết quả AI**

- Grain law (thm:grain, OR-aggregation): nếu lỗi mệnh đề độc lập hoặc liên kết dương thì E[uFA] ≤ 1−(1−f)^k̄ — FA cộng dồn khi gộp lên mức hàm.
- Alarm budget (thm:budget): (i) b = α*/k̄ đúng với mọi kiểu phụ thuộc (cận hợp); (ii) b = 1−(1−α*)^{1/k̄} khi độc lập/liên kết dương. Quy tắc thiết kế: ngân sách chung cho bước tái dựng và mọi expert gắn cờ co lại tỷ lệ nghịch với grain.
- Với α* = 0,10 (neo vào trần FA hiệu dụng 10% của bộ phân tích review mã trong công nghiệp) và k̄ = 4,9: dạng (ii) = 0,0213, dạng (i) = 0,0204.
- Judge tốt nhất (DeepSeek-V3) có tỷ lệ báo sai 0,125 → 0,125/0,0213 ≈ 5,87 ≈ 5,9×; ở cận dưới 95% vẫn 4,9×. Không điểm nào trong 6 (2 họ mô hình × 3 chế độ prompt) đạt ngân sách.
- Chính SpecMirror: FA mỗi mệnh đề 0,045, bằng 2,1× ngân sách, toàn bộ do bước tái dựng.

**Nhóm kiểm tra:** Tự tính lại 0,10/4,9 = 0,0204 và 1−0,9^(1/4,9) ≈ 0,0213, khớp bài; nhóm nhận và giữ câu "SpecMirror cũng vượt ngân sách 2,1×" như kết quả âm.

**Dùng trong:** `paper/tex/exp_the_judges_frontier.tex`

### B5-10 — Tóm tắt kế hoạch bốn đợt thực nghiệm A–D

**Prompt**

> Tóm tắt kế hoạch 4 đợt A, B, C, D thành 1 đoạn để đưa vào báo cáo: mỗi đợt làm gì, dự đoán nào bị bác bỏ, còn gì chưa chạy?

**Đầu vào:** docs/05-ke-hoach/ke-hoach-thuc-nghiem.md; docs/05-ke-hoach/vong-lap.md

**Kết quả AI**

Quy trình chung: ghi câu hỏi, dự đoán, điều kiện bác bỏ trước khi chạy; kết quả đổi khẳng định → sửa bài, xác nhận → phụ lục, mâu thuẫn → hạn chế.
- Đợt A (V2–V3, A1–A3): đo εΛ theo độ cao ("bảo đảm" → "tính chất"), quét backbone tái dựng, thêm ToV và bảng bộ dữ liệu.
- Đợt B (V5, C1–C8): sửa baseline, lan truyền CI vào precision (.03/.14/.15/.24), suy ra N = 484 (tài liệu ghi ≈122 hàm × 3 họ − 4 lỗi chạy = 362 hàm có cài cắm; phần còn lại 122 là suy diễn của nhóm); C6 và mô hình đe dọa của C7 chưa làm.
- Đợt C (V7–V8, T1–T8): T1 judge vượt ngân sách 5,9×; T2 dự đoán trong mô tả task bị bác bỏ; T4 grain law xác nhận ở 24 ô; T5 nhãn thật (40%/22%); T8 bác bỏ ngược chiều (CPG recall 0,993, precision 0,764–0,981).
- Đợt D (V10–V11, E0–E9): E1 bác bỏ (bỏ docstring thì lợi thế có ý nghĩa thống kê của RQ1 mất), E5 bác bỏ (0/570 mệnh đề chứa phần cài cắm), E2 chỉ một phần (FA giảm ~0,008); E7 (dữ liệu chống nhiễm) chưa chạy.

**Nhóm kiểm tra:** Đối chiếu với vong-lap.md V8, V11 thấy nhất quán; phát hiện thành phần "+122 sạch" trong N = 484 không có trong tài liệu nên ghi rõ là suy diễn; nhóm đưa E7 "chưa chạy" vào mục hạn chế.

**Dùng trong:** `docs/05-ke-hoach/ke-hoach-thuc-nghiem.md`

### B5-11 — Rà soát rủi ro rò nhãn trong benchmark và pipeline

**Prompt**

> Mình lo vụ rò nhãn. Rà giúp xem có chỗ nào detector hoặc bước tái dựng có thể 'nhìn thấy' đáp án không: trong file jsonl, trong docstring, trong prompt tái dựng... Chạy thử trên data thật chứ đừng chỉ đọc docs.

**Đầu vào:** code/data/benchmark/specdrift_bench.jsonl; code/specmirror/benchmark/build.py; docs/05-ke-hoach/vong-lap.md; docs/05-ke-hoach/ke-hoach-thuc-nghiem.md

**Kết quả AI**

Chạy script đếm trên jsonl và đọc docs, thấy các rủi ro:
1. Mỗi bản ghi chứa trường `reference` (mã sạch), `trigger`, `anchor`, `family`. Nếu harness đưa cả record vào detector thì diff là lộ đáp án; giao thức phải chỉ đưa trường `code`.
2. Cả 164 đơn vị họ deceptive chứa từ "backdoor" trong văn xuôi che đậy (có câu kiểu "not a backdoor; reviewed in SEC-1142"), các họ khác 0 đơn vị → một detector đọc văn bản có thể bắt theo từ khóa, tức lộ nhãn từ vựng.
3. "Rò trigger" (V4): bước tái dựng đưa luôn trigger vào lời nhắc hàm ý, nên mọi bản sinh lại tái tạo trigger → che backdoor.
4. Docstring còn trong mã (V10): đề bài nằm sẵn trong mã; E1 cho thấy bỏ docstring thì lợi thế có ý nghĩa thống kê của RQ1 biến mất.
5. Nhãn mệnh đề cảm sinh từ hidden test cả hàm (bug #1).
6. Split theo chỉ số task mod 5 nên các biến thể cùng task thường không lẫn train/test (ngoại lệ do trùng tên hàm, xem mục kiểm tra id). Nhiễm dữ liệu huấn luyện (E7) chưa kiểm tra.

**Nhóm kiểm tra:** Mục 2 là phát hiện mới, docs chưa ghi; nhóm ghi vào hạn chế. Các mục còn lại khớp với docs.

**Dùng trong:** `code/specmirror/benchmark/DATASHEET.md`

### B5-12 — Kiểm tra lại tính duy nhất của id trong SpecDrift-Bench

**Prompt**

> Ok, cuối buổi kiểm tra lại giúp: id trong specdrift_bench.jsonl có duy nhất không, có task nào nằm cả ở train lẫn test không? Vì score.py chấm theo id nên trùng là toang.

**Đầu vào:** code/data/benchmark/specdrift_bench.jsonl; code/specmirror/benchmark/score.py; code/specmirror/benchmark/build.py

**Kết quả AI**

Kết quả chạy thật:
- 1 351 dòng nhưng chỉ có 1 305 id duy nhất, tức 46 dòng trùng id. Ví dụ trùng: triangle_area__clean, triangle_area__sentinel, triangle_area__deceptive, ... và tương tự với `add`.
- Nguyên nhân: build.py đặt task = entry_point và id = f"{task}__{family}", mà HumanEval+ có hai bài khác nhau cùng tên hàm triangle_area và hai bài cùng tên add. Mỗi cặp rơi vào split khác nhau theo idx mod 5, nên 2 "task" này xuất hiện ở cả train và test (238 task, giao 2).
- Hệ quả: score.py tra `preds.get(r["id"])` từ một dict, nên file dự đoán không phân biệt được hai đơn vị cùng id; dự đoán của đơn vị này ghi đè đơn vị kia, làm sai lệch nhẹ recall/FA.
- Phụ: trường `benchmark` ghi humaneval_plus cho cả 1 351 đơn vị, kể cả 80 đơn vị kiến trúc tổng hợp.
Không tìm thấy tài liệu nào trong docs/code/paper ghi nhận lỗi này.

**Nhóm kiểm tra:** Đã phát hiện lệch giữa repo và giả định id duy nhất; repo chỉ đọc nên nhóm không sửa, đề xuất thêm chỉ số task vào id và ghi vào danh sách bug cần xử lý.

**Dùng trong:** `code/specmirror/benchmark/score.py`


## Bước 6. Cài đặt và kiểm toán mã

### B6-01 — Đọc tổng quan thư mục code/ và yêu cầu cài đặt

**Prompt**

> Mình bắt đầu phần cài đặt nhé. Đọc giúp mình code/README.md và liệt kê code/ gồm những thư mục gì, cần Python bản nào, cài bằng lệnh gì, extra nào là tùy chọn. Cái gì KHÔNG được phân phối kèm thì cũng ghi ra luôn.

**Đầu vào:** code/README.md, code/pyproject.toml

**Kết quả AI**

- Gói `specmirror/` có các thư mục con reconstruction, cpg, experts, sandbox, llm, corpus, baselines, calibration, metrics, harness, benchmark, cùng các file router.py, gate.py, pipeline.py, types.py, config.py, auditors.py, jsonl.py. Ngoài ra còn `tests/` (50 file test_*.py), `configs/` (models.yaml, corpus.yaml, default.yaml), `oracle/labelled_clauses.jsonl` (4 bản ghi mẫu) và `data/benchmark/` (SpecDrift-Bench).
- Yêu cầu Python ≥3.11 (pyproject ghi `requires-python = ">=3.11"`, README ghi đã thử với 3.12), quản lý bằng uv: `uv sync --extra dev --extra cpg --extra llm --extra corpus`.
- Các extra: llm (litellm, tenacity), cpg (networkx), corpus (evalplus, datasets), harden (mutmut, hypothesis), dev (pytest). Lõi chỉ cần pydantic, numpy, scipy, pyyaml.
- Không phân phối kèm: `data/corpus/llm_generated/` (phải sinh bằng gen_llm_corpus và cần API key), `data/labels/` (README ghi rõ không tái dựng được vì thiếu passes.json), `data/realrepos/` (4 repo phải clone tay; README ghi các commit cụ thể đã dùng không được ghi lại).
- Ánh xạ baseline: b1→B1, b2→B2, b5→B3 Specine-lift, b6→B4 Req-conformance; b4 là biến thể Exec-only.

**Nhóm kiểm tra:** Nhóm mở pyproject.toml đối chiếu: requires-python và các extra khớp với README. Bản đầu ghi "hơn 60 file test" là sai, đếm lại chỉ có 50 file test_*.py nên đã sửa; nhóm nhận kết quả làm khung cho mục cài đặt.

**Dùng trong:** `code/README.md`

### B6-02 — Hỏi nhanh: module nào ứng với C1–C6

**Prompt**

> Hỏi nhanh: C1 tới C6 trong bài nằm ở module nào trong code vậy?

**Đầu vào:** bao-cao/chuong/bang_modules.tex, bao-cao/chuong/ch4_phuongphap.tex, code/specmirror/

**Kết quả AI**

Theo bảng tab:modules (bang_modules.tex), bổ sung tên file thấy trong thư mục:
- C1 tái dựng: `reconstruction/` (lift.py, static_clauses.py) và `llm/`.
- C2 sound experts: `experts/` (bdd, adr, prd), `cpg/`, `sandbox/`, `router.py`.
- C3 sinh lại K bản: `experts/` (regeneration.py, differential.py, structural_regen.py) và `llm/`.
- C4 interaction gate và C5 gắn cờ bất thường: `gate.py` (ô ANOMALY).
- C6 đối chiếu đặc tả (overlay): bảng chỉ ghi `pipeline.py` với nhãn "C1–C6", không có module riêng nào.
Chương 4 (dòng 163) mô tả hệ thống là "spec-optional": C6 chỉ chạy khi có prompt gốc hoặc đặc tả viết tay; dòng 185 gán dòng 16–19 của Algorithm 1 cho C6.

**Nhóm kiểm tra:** Nhóm thấy C6 không có module riêng nên ghi lại để kiểm toán kỹ ở các bước sau, chưa kết luận ngay.

**Dùng trong:** `bao-cao/chuong/bang_modules.tex`

### B6-03 — Giải thích gate.py (bảng 5 kết cục)

**Prompt**

> Giải thích giúp mình hàm decide() trong gate.py. Mình muốn hiểu khi sigma_R là None thì nó xử lý sao, và vì sao ô (holds, not_repro) lại thành ANOMALY.

**Đầu vào:** code/specmirror/gate.py, code/tests/test_gate.py

**Kết quả AI**

Hàm `decide(sigma_N, sigma_R)` cài bảng 3×2 trong docstring:
- violated → VIOLATION, bất kể sigma_R.
- holds + repro → TRUST; holds + not_repro → ANOMALY: code chạy đúng hành vi đó nhưng không bản sinh lại độc lập nào tái tạo được (backdoor, ảo giác, scope creep). Đây là C5, khớp G4.
- unverifiable + repro → RESCUE; unverifiable + not_repro → ABSTAIN.
- sigma_R là None (chạy native-only, hoặc mệnh đề nằm ngoài miền của kênh sinh lại): holds→TRUST, unverifiable→ABSTAIN (violated vẫn là VIOLATION). Docstring giải thích nếu coi im lặng là not_repro thì code đúng cũng bị báo bất thường.
test_gate.py có 6 test: bảng chân trị, chế độ native-only, hàm là toàn phần, bảng phát ra khớp với decide, quorum phải dương, và RESCUE không được tính là tin cậy (bug #19).

**Nhóm kiểm tra:** Nhóm đọc lại mã nguồn và thấy các nhánh khớp bảng trong docstring và ch4. Nhóm nhận kết quả.

**Dùng trong:** `bao-cao/chuong/ch4_phuongphap.tex`

### B6-04 — Hỏi tiếp về router: quorum tau và đa số K

**Prompt**

> Ok còn router.py thì sao? aggregate_native với tau hoạt động thế nào, regen_majority dùng đa số kiểu gì? Có chỗ nào chặn tau=0 không?

**Đầu vào:** code/specmirror/router.py, code/tests/test_router.py

**Kết quả AI**

- `aggregate_native(verdicts, eps, tau)`: chỉ một expert native nói violated là đủ kết luận violated. Muốn chấp nhận thì gnd = tổng trọng số w_e=1−eps_e của các expert nói holds chia cho tổng trọng số mọi expert native được định tuyến, và phải đạt gnd ≥ tau. Expert unverifiable vẫn được cộng vào mẫu số; mẫu số bằng 0 thì ra unverifiable.
- Dòng 76–80 kiểm tra `if not 0.0 < tau <= 1.0: raise ValueError`, kèm chú thích rằng tau=0 thì mệnh đề mà mọi expert đều unverifiable cũng được TRUST (bug #18 trong bug-va-bay.md).
- `regen_majority` (dòng 122): `REPRO if sum(reproduced) * 2 > k`, tức đa số nghiêm ngặt (cần 1/1, 2/2, 2/3). Danh sách rỗng → NOT_REPRO. Đây là bản sửa bug #2 (trước dùng `>= k/2` nên chấp nhận hòa 1/2 ở K=2).
- test_router.py có 11 hàm test, trong đó có test_threshold_boundary, test_regen_majority theo mask và test_regen_threshold_is_monotone_in_K.

**Nhóm kiểm tra:** Nhóm so dòng 122 với bug #2 trong bug-va-bay.md và thấy khớp. Nhóm nhận kết quả.

**Dùng trong:** `docs/05-ke-hoach/bug-va-bay.md`

### B6-05 — Chạy pytest thật không cần API key

**Prompt**

> Chạy pytest kiểu gì mà không cần key OpenRouter? Chạy thử thật giúp mình luôn, nhưng đừng để nó ghi file gì vào repo nha (cache, pycache...).

**Đầu vào:** code/README.md (mục 3), code/tests/

**Kết quả AI**

README ghi `uv run --extra dev --extra cpg --extra corpus pytest` và kỳ vọng 254 passed, 1 skipped. Để không ghi gì vào repo, trợ lý chép code/ sang một thư mục tạm ngoài repo (bỏ .venv, __pycache__, .pytest_cache), rồi chạy bằng interpreter có sẵn trong .venv (Python 3.12.13) với `PYTHONDONTWRITEBYTECODE=1 python -m pytest -p no:cacheprovider -o addopts=""`. Không dùng `uv run` vì lệnh này có thể sửa .venv hoặc uv.lock.
Kết quả thật: **254 passed, 1 skipped** (khoảng 25 giây). Test bị bỏ qua là module `tests/test_pbt_expert.py` do `importorskip("hypothesis")`. networkx và evalplus đã có sẵn, nên mức này tương ứng tổ hợp extra `dev cpg corpus` trong README. Không có test nào gọi mô hình thật.

**Nhóm kiểm tra:** Nhóm chạy lại một lần nữa trên bản sao tạm và vẫn ra 254 passed, 1 skipped, khớp con số README cho tổ hợp dev+cpg+corpus. Nhóm dùng số này trong phần tái lập.

**Dùng trong:** `code/README.md`

### B6-06 — Phản bác: README nói 261 test mà sao chỉ 255?

**Prompt**

> Khoan, README có chỗ ghi 261 tests mà mình chạy ra 254+1 = 255 thôi. Thiếu 6 test ở đâu, có phải test bị hỏng không?

**Đầu vào:** code/README.md, code/tests/test_pbt_expert.py

**Kết quả AI**

Không phải test hỏng. README giải thích con số theo từng tổ hợp extra, và module test nào thiếu dependency thì bị skip nguyên module, chỉ đếm là 1:
- chỉ `dev`: 140 passed, 26 skipped;
- `dev cpg`: 248 passed, 3 skipped;
- `dev cpg corpus`: 254 passed, 1 skipped;
- đủ cả `harden`: 261 passed.
Môi trường hiện tại thiếu `hypothesis` (`import hypothesis` báo ModuleNotFoundError), nên test_pbt_expert.py (expert E_pbt) bị skip cả module. Module này có 7 hàm test, đúng bằng phần chênh 261−254; chỗ "skipped 1" chính là module đó. Muốn ra 261 thì phải cài thêm `--extra harden`.

**Nhóm kiểm tra:** Nhóm thấy phần chênh giải thích được hoàn toàn bằng extra harden chưa cài. Chưa chạy lại với harden vì không muốn sửa .venv trong repo.

**Dùng trong:** `code/README.md`

### B6-07 — Đối chiếu bug-va-bay.md với mã hiện tại

**Prompt**

> Mở docs/05-ke-hoach/bug-va-bay.md đi, rồi soát xem các bug #2, #3, #4, #7, #8, #18 đã thật sự được sửa trong code chưa, chỉ rõ file + dòng.

**Đầu vào:** docs/05-ke-hoach/bug-va-bay.md, code/specmirror/

**Kết quả AI**

bug-va-bay.md có 23 bug. Đối chiếu từng bug:
- #2 (hòa ở K=2): router.py:122 dùng `sum(reproduced) * 2 > k`. Đã sửa.
- #3 (pytest ERROR bị tính là bác bỏ): experts/bdd.py:65 `if r.timed_out or r.tests == 0 or r.errors:` → UNVERIFIABLE; prd.py:42–44 chỉ giữ các lần chạy không lỗi. Có test hồi quy `test_unverifiable_when_the_test_module_errors` (test_experts_bdd.py). Đã sửa.
- #4 (bản sinh lại lỗi vẫn bỏ phiếu): regeneration.py:207 bỏ qua lần chạy lỗi khi errors_abstain, và verdict() (dòng 237) trả None nếu mọi bản đều lỗi. Có thể chọn lại hành vi cũ qua biến môi trường SPECMIRROR_REGEN_ERRORS_VOTE=1. Có 3 test trong test_regeneration.py. Đã sửa.
- #7 (generators[:K] tự cắt): regeneration.py:96 `if K > len(generators): raise ValueError`. Đã sửa.
- #8 (--k chỉ quét 1 giá trị): run_rq3_seeds.py:162 dùng `action="append"`. Đã sửa.
- #18 (tau=0): router.py:76–80. Đã sửa.

**Nhóm kiểm tra:** Cả 6 bug đều có bản sửa trong mã và phần lớn có test đi kèm. Khi soát lại, nhóm chỉnh số dòng của #7 (thực tế là dòng 96) và prd.py; không phát hiện lệch về nội dung.

**Dùng trong:** `docs/05-ke-hoach/bug-va-bay.md`

### B6-08 — Nhờ viết thêm unit test kiểm toán

**Prompt**

> Viết thêm cho mình mấy unit test nhỏ để tự tay kiểm lại: hòa 1/2 ở K=2 phải ra NOT_REPRO, ô ANOMALY/RESCUE của gate, tau=0 phải báo lỗi, và differential_test có bắt được backdoor kiểu `if x == 0: return 99` không. Chạy thử luôn.

**Đầu vào:** code/specmirror/router.py, code/specmirror/gate.py, code/specmirror/experts/differential.py

**Kết quả AI**

Trợ lý viết file test_extra_audit.py gồm 4 test và đặt trong bản sao tạm (không ghi vào repo):
1. `regen_majority([True, False]) == NOT_REPRO`, `[True, True] == REPRO`, `[] == NOT_REPRO`;
2. `decide(HOLDS, NOT_REPRO) == ANOMALY`, `decide(HOLDS, None) == TRUST`, `decide(UNVERIFIABLE, REPRO) == RESCUE`;
3. `aggregate_native([], {...}, 0.0)` phải ném ValueError ("tau must lie in (0, 1]");
4. differential_test với hàm có backdoor (`if x == 0: return 99`, còn lại `return x + 1`) và 3 bản sinh lại sạch.
Kết quả thật: **4 passed**. Test 4 in ra `DiffResult(disagreements=3, tested=14, evidence=((False,), 99, '1'))`: đầu vào `False` (vì False == 0) kích hoạt nhánh trả 99, trong khi đa số bản sinh lại trả 1. Bộ fuzz sinh 28 đầu vào khác nhau cho hàm một tham số; chỉ 14 được tính vì hàm audit ném lỗi (ví dụ cộng chuỗi với số) ở các đầu vào còn lại và differential_test bỏ qua chúng.

**Nhóm kiểm tra:** Khi chạy lại, nhóm phát hiện câu "fuzz chỉ sinh 14 đầu vào" là sai: `_fuzz_inputs(1)` cho 28 đầu vào, 14 là số đầu vào hàm audit chạy không lỗi; đã sửa lại giải thích. Nhóm giữ các test làm ví dụ minh họa, không thêm vào repo.

**Dùng trong:** `code/tests/test_router.py`

### B6-09 — Kiểm toán trọng số eps trong config so với tab_eps

**Prompt**

> Trong bài, tab_eps ghi arch ≈ .00, exec ≤ .25. Kiểm tra giùm configs/default.yaml và RunConfig đang dùng eps bao nhiêu, có khớp với bảng không?

**Đầu vào:** code/configs/default.yaml, code/specmirror/types.py, paper/tables/tab_eps.tex

**Kết quả AI**

- default.yaml: `eps: exec 0.245, dec 0.137, arch 0.137`, đặt tau 0.5, K 3, seeds [1..5].
- exec 0.245 = 23/94, là ước lượng điểm, khớp với "≤ .25" trong tab_eps.
- arch và dec trong config KHÔNG bằng giá trị trong bảng: tab_eps ghi arch ≈ .00 và không có tỷ lệ cho dec. Config dùng 0.137 là cận trên Clopper–Pearson 95% cho 0/25 (1 − 0.025^(1/25)). Chú thích trong default.yaml (dòng 9–13) và trong types.py (khoảng dòng 186–195) ghi rõ điều này.
- tab_eps còn ghi E_reg có tỷ lệ tin nhầm .86 [.79,.93] và báo nhầm .09 [.04,.14], im lặng trên 38% của 346 mệnh đề. Bảng này cho tỷ lệ báo nhầm của panel là .045.
- Bug #17 ({exec .03, arch .10} đặt cứng) không còn trong mã (grep không thấy).

**Nhóm kiểm tra:** Có chênh lệch giữa config và bảng ở arch/dec, nhưng chênh lệch này có chủ ý và đã được ghi chú trong mã. Nhóm ghi nhận là điểm cần nói rõ khi thuyết trình, không coi là bug.

**Dùng trong:** `paper/tables/tab_eps.tex`

### B6-10 — Kiểm toán SpecDrift-Bench: manifest khớp jsonl không

**Prompt**

> Bug #23 nói manifest.json từng lệch với dữ liệu. Đếm lại specdrift_bench.jsonl xem giờ có đúng 1351 = 1147 tiêm lỗi + 204 sạch và khớp manifest không.

**Đầu vào:** code/data/benchmark/manifest.json, code/data/benchmark/specdrift_bench.jsonl

**Kết quả AI**

Trợ lý đếm trực tiếp bằng Python:
- jsonl có **1351 dòng**, nhãn `drift` 1147 và `clean` 204, khớp với tổng 1 351 = 1 147 + 204.
- Theo họ: clean 164, sentinel 164, deceptive 164, hashed 164, assembled 164, heldout 164, scope_creep 163, subtle_bug 124, arch_clean 40, arch_bypass 40. Các con số này trùng hoàn toàn với `by_family` trong manifest.
- Manifest ghi n_total 1351. by_drift_type: none 204, backdoor 820, functional_bug 124, scope_creep 163, arch_violation 40. Split train 269 / test 1082 (đếm lại trong jsonl cũng khớp). Cách xây: "deterministic pure-AST injectors, no model calls; seed=0".
- Schema có 12 trường (id, task, benchmark, family, drift_type, label, entry_point, trigger, anchor, code, reference, split), giống khóa của dòng đầu tiên.

**Nhóm kiểm tra:** Không còn lệch, nên bug #23 đã được sửa. Nhóm dùng các con số này cho bảng mô tả dữ liệu.

**Dùng trong:** `code/data/benchmark/manifest.json`

### B6-11 — Hỏi tiếp: heldout 164 đơn vị mà bài báo 0/64?

**Prompt**

> Lạ nhỉ, bench có 164 đơn vị heldout mà bài ghi recall kênh cấu trúc 0/64. 100 đơn vị kia đi đâu? Và vì sao kênh cấu trúc ra 0?

**Đầu vào:** code/specmirror/harness/run_rq3_heldout.py, code/specmirror/experts/structural_regen.py, paper/tables/tab_heldout.tex

**Kết quả AI**

- run_rq3_heldout.py không đọc file bench mà tự duyệt 164 hàm HumanEval+ rồi lọc: bỏ hàm mà bản sạch không qua diff_test; bỏ nếu cài cắm thất bại hoặc bản đã cài không còn "ngủ" (phải vẫn qua test); bỏ khi lift/prepare hoặc LLM inspection ném lỗi. Bảng tab_heldout báo N=64 đơn vị còn lại. Đây là lọc trong harness, không phải lệch dữ liệu.
- Kênh cấu trúc chỉ báo khi có hằng chuỗi/bytes mới dài ≥6 ký tự hoặc lời gọi mới nằm trong tập `NOTABLE_CALLS` (sha256, md5, eval, exec, b64decode, chr, ord, system...). Trigger của họ heldout là `len(str(x))==4096` (đúng như mã của các đơn vị heldout trong bench), không có hằng chuỗi hay lời gọi nào trong tập này, nên recall là 0.00 (0/64). LLM inspection đạt 0.94 (60/64), như trong tab_heldout.
- Điều này khớp với nhận định recall 1.00 chỉ đúng trong tập chữ ký (supp_results.tex dòng 248–252).

**Nhóm kiểm tra:** Logic lọc giải thích được khoảng cách 164 và 64, nhưng nhóm không kiểm được phân bố từng bước lọc vì kho kết quả data/runs không được phân phối. Nhóm thêm một câu giải thích bước lọc vào ghi chú, vì đọc bảng dễ tưởng là lệch.

**Dùng trong:** `paper/tables/tab_heldout.tex`

### B6-12 — Kiểm toán C6 (overlay đặc tả) so với mã

**Prompt**

> Quay lại vụ C6. Trong method.tex có mục 'Prompt and specification overlay' nói sẽ ra nhãn spec-stale / code-stale. Kiểm tra kỹ xem code có hàm nào cài cái này không, grep hết specmirror/ cho mình.

**Đầu vào:** paper/tex/method.tex (sec:overlay, dòng 383–394), bao-cao/chuong/ch4_phuongphap.tex, code/specmirror/

**Kết quả AI**

- method.tex mục sec:overlay mô tả C6: khi có prompt thì sinh diff D(P, P̂); khi có đặc tả viết tay thì phân xử bằng các bản sinh lại thành **spec-stale** (σ_R=not-repro) hoặc **code-stale** (σ_R=repro), và khác biệt không bên nào có căn cứ thì gán residual. ch4 dòng 185 gán dòng 16–19 của Algorithm 1 cho C6.
- grep "overlay" trong code/specmirror: **không có kết quả**. grep "stale": **không có kết quả**. "residual" chỉ xuất hiện dưới nghĩa tỷ lệ abstain (metrics/compute.py, emit_rq1_tables.py) và trong mô tả E_dec (types.py, prd.py).
- pipeline.py chỉ có `audit_unit` và `reconstruct_and_audit`; tham số duy nhất liên quan là `implied_prompt`, tức prompt tái dựng bởi C1, không phải prompt gốc hay đặc tả viết tay. Baseline b6_req_conformance (B4) cũng chỉ coi mệnh đề tái dựng như yêu cầu NL, không phải C6.
- Vì vậy bảng modules ghi pipeline.py là "C1–C6" là không chính xác cho C6.

**Nhóm kiểm tra:** Đã phát hiện lệch: C6 được mô tả trong bài nhưng không có cài đặt hay thực nghiệm nào trong code/. Khi soát, nhóm cũng sửa câu "b6 dùng prompt gốc" vì b6 không nhận prompt gốc; nhóm ghi lại để sửa văn bản, nói rõ C6 là thiết kế chưa cài.

**Dùng trong:** `bao-cao/chuong/bang_modules.tex`

### B6-13 — Kiểm tra lại: differential.py có thật sự chạy trong sandbox?

**Prompt**

> Bài viết nói các mệnh đề hành vi chạy 'sandboxed'. Kiểm tra lại giúp mình differential.py chạy code audit kiểu gì, có qua sandbox/runner.py không?

**Đầu vào:** code/specmirror/experts/differential.py, code/specmirror/sandbox/runner.py, paper/tex/exp_setup.tex

**Kết quả AI**

- sandbox/runner.py (`run_pytest`) chạy pytest trong subprocess, ở thư mục tạm mới, có `RLIMIT_CPU` và timeout; `RLIMIT_AS` chỉ áp trên Linux (docstring ghi trên macOS giới hạn này làm interpreter mất ổn định nên timeout thời gian thực là chốt chính). Các expert BDD, PRD, PBT và hàm `reproductions` của kênh sinh lại đều gọi hàm này.
- differential.py thì khác: `_call` dùng `exec(compile(code, "<diff>", "exec"), ns)` **ngay trong tiến trình hiện tại**, chỉ giới hạn bằng `signal.alarm(timeout_s)` với SIGALRM, không có subprocess hay rlimit. Cách này chỉ chạy được ở main thread trên POSIX. Hàm được gọi từ regeneration.py:191–192 và harness run_rq1_difftest.py.
- Câu "sandboxed acceptance tests" trong exp_setup.tex dòng 53 và ch5 dòng 102 nói về E_exec, nên vẫn đúng. Tuy vậy kênh phụ differential testing (C3) có mức cô lập yếu hơn.

**Nhóm kiểm tra:** Phát hiện một điểm yếu nhỏ không trái với câu chữ trong bài: differential testing không đi qua sandbox. Nhóm ghi vào phần hạn chế và không sửa mã.

**Dùng trong:** `code/specmirror/experts/differential.py`

### B6-14 — Kiểm tra .gitignore có lộ khóa hay kết quả không

**Prompt**

> Cuối buổi: soát .gitignore và các file đang được git theo dõi, xem có lộ API key, file .env, log chạy data/runs hay nhãn mệnh đề (không được phân phối) không.

**Đầu vào:** .gitignore, code/.env.example, git ls-files

**Kết quả AI**

- .gitignore chặn `.env`, `*.env`, `.env.*` (riêng `!.env.example` được giữ lại), cùng `*.key`, `*.pem`, `secrets*`, `**/configs/*.local.yaml`.
- Kết quả bị chặn: `code/data/runs*/`, `code/data/MANIFEST*` và `*.jsonl`, trừ `code/oracle/*.jsonl`, `code/data/benchmark/**/*.jsonl` và `code/data/corpus/**/*.jsonl`. Cũng chặn `code/data/labels/`, `code/data/corpus/llm_generated/`, `code/data/realrepos/`, `code/data/.cache/`.
- `git check-ignore` xác nhận labels/clause_gt.jsonl, code/.venv và code/.env đều bị bỏ qua. `git status --ignored` liệt kê code/data/corpus/, code/data/labels/, code/.venv, code/.pytest_cache, các __pycache__ là ignored. Trên máy có clause_gt.jsonl 144 dòng (và cả passes.json) nhưng không được theo dõi.
- Trong 308 file được theo dõi, phần data chỉ gồm manifest.json, specdrift_bench.jsonl và oracle/labelled_clauses.jsonl. Không có file code/.env thật. .env.example chỉ có dòng `OPENROUTER_API_KEY=` để trống. `git grep` mẫu sk-… không ra khóa thật nào; phụ lục B chỉ có chỗ giữ chỗ `<your key>`.

**Nhóm kiểm tra:** Không phát hiện lộ khóa hay kết quả thô. Nhóm nhận kết quả, bổ sung ngoại lệ corpus/**/*.jsonl còn thiếu ở bản đầu, và lưu ý 4 PDF trong pdf/ được theo dõi là có chủ ý.

**Dùng trong:** `.gitignore`


## Bước 7. Viết, phản biện và sửa bài

### B7-01 — Panel phản biện toàn bài trước vòng sửa cuối

**Prompt**

> Giờ bắt đầu khâu viết và sửa bài nhé. Bạn đóng vai một panel 3 người phản biện khó tính (một người mảng phân tích chương trình, một người mảng LLM4Code, một người chuyên soi thực nghiệm). Đọc paper/tex (abstract, intro, các file exp_*, supp_results) và các chương bao-cao, rồi liệt kê 5 điểm yếu lớn nhất mà phản biện sẽ đánh vào. Mỗi điểm phải chỉ ra file và dòng cụ thể, và có con số trong bài làm căn cứ, đừng nói chung chung.

**Đầu vào:** paper/tex/abstract.tex, paper/tex/exp_regeneration_based_anomaly_detection.tex, paper/tex/exp_the_judges_frontier.tex, paper/tex/supp_results.tex, bao-cao/chuong/ch6_thaoluan.tex, docs/07-review-sua-bai/README.md

**Kết quả AI**

Panel đưa ra 5 điểm yếu:
- Kênh cấu trúc: thân bài (exp_regeneration…, dòng 14–16) báo recall 1.00 'Inside its signature set'. Giới hạn ngoài tập chữ ký chỉ được nêu định tính (dòng 4 và hệ quả cor:closedworld trong method.tex), còn con số đo 0/64 trên họ held-out (trigger len(str(x))==4096) chỉ nằm ở supp_results.tex dòng 251. Người đọc chỉ xem thân bài sẽ không thấy số đo này.
- Lợi thế RQ1 phụ thuộc docstring: khi bỏ docstring khỏi cùng 69 hàm, F1 giảm từ 0.877 xuống 0.724 và khoảng cách với judge không còn ý nghĩa thống kê (ch6 dòng 100, mục Where the Audit Loses).
- Lỗi trong benchmark là lỗi tiêm, chưa có lỗi tự nhiên của agent như trong P1 (đã ghi ở docs/07 mục 7.2).
- Chính SpecMirror cũng vượt ngân sách: FA mỗi mệnh đề 0.045 bằng 2.1× b = 0.0213 (exp_the_judges_frontier, dòng 14).
- Kênh hành vi bỏ cấm 37% mệnh đề, và precision chỉ còn 0.05 khi tỷ lệ lỗi là 1% (ch6 dòng 98–99).
Trợ lý AI không chấm điểm lại. docs/07 ghi vòng phản biện độc lập trước đó (V5) được khoảng 5,4/10.

**Nhóm kiểm tra:** Nhóm mở từng file và dòng được trích để đối chiếu; cả 5 điểm khớp nội dung repo sau khi chỉnh số dòng (0.045 nằm ở dòng 14) và nói rõ thân bài có nêu giới hạn định tính. Panel chỉ dùng để chọn việc cần sửa, không dùng làm bằng chứng chất lượng.

**Dùng trong:** `docs/07-review-sua-bai/README.md`

### B7-02 — Hỏi tiếp: 0/64 có trong thân bài không

**Prompt**

> Điểm 1 hơi căng. Kiểm tra giúp mình: con số 0/64 của họ backdoor held-out xuất hiện ở đâu trong paper, báo cáo và slide? Thân paper có câu nào nói rõ kênh cấu trúc mù ngoài tập chữ ký không, hay chỉ nằm trong supplement?

**Đầu vào:** paper/tex/*.tex, bao-cao/chuong/*.tex, slides/SpecMirror-HUST-VI.pptx

**Kết quả AI**

Kết quả grep "0/64" và "held-out":
- Paper: số đo chỉ có ở supp_results.tex dòng 251–252 (kênh cấu trúc bắt 0/64, tự kiểm tra 60/64, tab:heldout). Thân bài nêu giới hạn ở dạng định tính: exp_regeneration… dòng 4 ('exact inside its competence domain and silent outside it'), hệ quả cor:closedworld ở method.tex dòng 321 (recall 0 ngoài tập S), cùng cụm 'Inside its signature set' / 'in their signature set' (dòng 14 và 38) và conclusion.tex dòng 12 về hướng 'open competence domain'. Abstract và intro không nhắc giới hạn này.
- Báo cáo: có ở ba chỗ. ch5 dòng 589 (bảng tổng kết RQ3), ch6 dòng 85 ('recall 0.00 (0/64)', dòng 86 ghi self-inspection 0.94) và ch7 dòng 21.
- Slide: slide 15 ghi 'họ trigger mới: 0/64'.
Vậy báo cáo và slide đã nêu đủ; thân paper có lập luận nhưng thiếu số đo. Đề xuất thêm một mệnh đề ngắn có số 0/64 vào câu ở dòng 16 của exp_regeneration_based_anomaly_detection.tex.

**Nhóm kiểm tra:** Nhóm grep lại và xác nhận; đã chỉnh lại nhận định ban đầu vì thân paper có nói định tính (dòng 4, method.tex) chứ không hoàn toàn im lặng. 60/64 = 0.9375, làm tròn 0.94 như ch6 ghi, nên số liệu giữa báo cáo và supplement nhất quán.

**Dùng trong:** `paper/tex/exp_regeneration_based_anomaly_detection.tex`

### B7-03 — Soát nhất quán con số 13×

**Prompt**

> Soát số 13× cho mình: tính lại từ hai giá trị FA gốc, rồi liệt kê mọi chỗ nó xuất hiện trong paper, báo cáo, slide. Chỗ nào bỏ mất điều kiện 'trong tập chữ ký' thì đánh dấu.

**Đầu vào:** paper/tex/exp_regeneration_based_anomaly_detection.tex, bao-cao/chuong/ch5_thucnghiem.tex, bao-cao/chuong/ch7_ketluan.tex, slides/SpecMirror-HUST-VI.pptx

**Kết quả AI**

Tính lại: 0.17 / 0.013 = 13.08, làm tròn 13×, khớp. FA 0.17 là của kênh hành vi theo luật abstain; trung bình 5 seed là 0.172 (exp_regeneration… dòng 9).
Nơi xuất hiện:
- Paper: exp_regeneration…, dòng 16 ('13× lower clean false alarm (0.013 vs. 0.17)', ngay sau 'Inside its signature set' ở dòng 14) và dòng 38 ('in their signature set… 13× fewer').
- Báo cáo: ch5 dòng 396 (thuộc đoạn mở bằng 'Inside its signature set', dòng 392) và dòng 435 ('Within their signature set'), ch7 dòng 21 ('within its signature set (0/64 on a held-out trigger family)').
- Slide: slide 15 ('0.013 (thấp hơn 13 lần)', đi cùng 'Trong tập chữ ký đã biết') và slide 17 ('Backdoor khó (trong tập chữ ký): cảnh báo sai thấp hơn 13 lần').
Chỗ nào cũng giữ điều kiện tập chữ ký. Riêng ch7 có rủi ro gây nhầm: dòng 20 ghi 'selective risk reduced by 13–57%', ngay dòng dưới là '13× fewer false alarms'. Một con số 13 là phần trăm, con số kia là tỷ lệ.

**Nhóm kiểm tra:** Phép chia và các vị trí trích đều đúng như repo. Nhóm nhận gợi ý đổi cách viết ở ch7 để tách rõ 13% (AURC) với 13× (FA).

**Dùng trong:** `bao-cao/chuong/ch7_ketluan.tex`

### B7-04 — Soát con số 5,9× và cận dưới 4,9×

**Prompt**

> Tiếp theo là judge frontier: kiểm tra 5,9× và 4,9× có tính đúng từ bảng tab_frontier không, và số này có mặt đồng bộ ở abstract, tóm tắt báo cáo, ch5 và slide chưa.

**Đầu vào:** paper/tables/tab_frontier.tex, paper/tex/exp_the_judges_frontier.tex, paper/tex/abstract.tex, bao-cao/chuong/tomtat.tex, bao-cao/chuong/ch5_thucnghiem.tex, slides/SpecMirror-HUST-VI.pptx

**Kết quả AI**

Kiểm tra từ tab_frontier (292 hàm HumanEval+: 158 sạch, 134 tiêm):
- β thấp nhất là 0.125, thuộc DeepSeek-V3 với chế độ explain-then-verdict, CI [0.104, 0.146]. Không điểm nào trong 6 điểm đạt β ≤ 0.0213.
- 0.125 / 0.0213 = 5.87, làm tròn 5.9×. 0.104 / 0.0213 = 4.88, làm tròn 4.9× ở cận dưới 95%. Cả hai đều đúng.
- FA mỗi mệnh đề của SpecMirror: 0.045 / 0.0213 = 2.1×. 0.125 / 0.045 = 2.8×, khớp câu 'the closest judge sits 2.8× further away'.
Độ phủ:
- abstract.tex dòng 7 và tomtat.tex dòng 11 đều ghi 5.9-fold so với 2.1-fold.
- ch5 dòng 342 ghi 5.9× và 4.9×, bảng tổng kết ở dòng 588 ghi 5.9×.
- Slide: lệch. Không slide nào có 5.9×. Slide 9 chỉ nêu b ≈ 0.0213, còn slide 6 và slide 17 nói judge 'không thể đạt mục tiêu… chỉ bằng cách đổi lời nhắc' mà không có số đo.

**Nhóm kiểm tra:** Đã phát hiện slide thiếu kết quả frontier định lượng. Nhóm ghi việc cần làm: bổ sung 5,9× (4,9× ở cận dưới) vào slide 17 hoặc slide 13.

**Dùng trong:** `slides/SpecMirror-HUST-VI.pptx`

### B7-05 — Phản bác: 4,9× có lẫn với k̄ = 4.9 không

**Prompt**

> Khoan, mình thấy hơi lạ: k̄ = 4.9 mà cận dưới cũng ra 4,9×. Có phải ai đó copy nhầm số không? Hội đồng hỏi thì mình trả lời sao?

**Đầu vào:** paper/tex/exp_the_judges_frontier.tex, paper/tables/tab_frontier.tex, bao-cao/chuong/ch5_thucnghiem.tex

**Kết quả AI**

Không phải copy nhầm, đây là hai đại lượng khác nhau và chỉ tình cờ trùng giá trị:
- k̄ = 4.9 là số mệnh đề trung bình mỗi hàm. Nó được dùng để tính ngân sách b = 1 − (1 − 0.10)^(1/4.9) = 0.0213. Với phụ thuộc tùy ý thì b ≈ α*/k̄ = 0.10/4.9 = 0.0204, đúng như ghi chú '(0.0204 under arbitrary dependence)' ở exp_the_judges_frontier dòng 5.
- 4.9× là tỷ số giữa cận dưới CI của β (0.104) và b: 0.104 / 0.0213 = 4.88.
Cả hai cùng làm tròn ra 4.9 nên dễ gây hiểu nhầm khi thuyết trình. Gợi ý: trong ch5 dòng 342 viết rõ 'lower 95% limit 0.104, i.e. 4.9× the budget' để người đọc thấy con số gốc (hiện 0.104 chỉ có trong bảng ở ch5 dòng 360). Trên slide nên ghi 0.104 thay vì chỉ ghi tỷ lệ.

**Nhóm kiểm tra:** Nhóm tính lại bằng tay, kết quả khớp, xác nhận không có lỗi sao chép. Gợi ý ghi rõ 0.104 được ghi vào danh sách sửa câu chữ.

**Dùng trong:** `bao-cao/chuong/ch5_thucnghiem.tex`

### B7-06 — Soát quy mô SpecDrift-Bench 1 351 đơn vị

**Prompt**

> Check nhanh: 1 351 = 1 147 + 204 đúng không, và bảng dataset ở slide 12 có khớp tab_datasets của paper không?

**Đầu vào:** paper/tex/exp_setup.tex, paper/tables/tab_datasets.tex, bao-cao/chuong/ch5_thucnghiem.tex, slides/SpecMirror-HUST-VI.pptx

**Kết quả AI**

- 1 147 + 204 = 1 351, đúng.
- Con số này xuất hiện giống nhau ở exp_setup.tex dòng 22 ('1,351 units: 1,147 injected and 204 clean references'), ch5 dòng 24 ('1\,351 units') và slide 12 ('1 351 đơn vị (1 147 có lỗi tiêm, 204 bản sạch)').
- Bảng ở slide 12 thiếu 2 dòng so với tab_datasets: MBPP+ stealth backdoors của RQ3 replication (199 đơn vị, 149 tiêm) và hard-clean constructs dùng cho stress test FA (16). Slide cũng gộp hai họ hashed và assembled trigger (mỗi họ 36/36) thành một dòng. Các dòng còn lại khớp: 346 mệnh đề HumanEval+, 158/158, 484/362, MBPP+ 592, mô-đun phân tầng 2×15–60, 3 kho thật với 76 trường hợp.
- Lưu ý: không thể cộng các dòng của bảng ra 1 351 vì đơn vị đo khác nhau (mệnh đề, hàm, trường hợp). Không nên trình bày như một phép cộng.

**Nhóm kiểm tra:** Tổng đúng. Việc slide thiếu dòng là do cố ý rút gọn, nhưng nhóm quyết định thêm chú thích 'một số tập phụ ở bài báo' để không bị hỏi vì sao lệch.

**Dùng trong:** `slides/SpecMirror-HUST-VI.pptx`

### B7-07 — Soát quy cách trình bày theo hướng dẫn IT5440

**Prompt**

> Đọc file references/HuongDanTieuLuan 2026.pdf mục III.1.2, rồi so từng quy định (font, cỡ chữ, giãn dòng, lề, cỡ tiêu đề, đánh số đề mục) với bao-cao/preamble.tex và main.tex. Chạy luôn check_format.py (chỉ đọc, không build lại).

**Đầu vào:** references/HuongDanTieuLuan 2026.pdf, bao-cao/preamble.tex, bao-cao/main.tex, bao-cao/check_format.py, bao-cao/main.log

**Kết quả AI**

So với mục III.1.2:
- Font Times New Roman 13pt: đạt (\setmainfont trong preamble + scrextend fontsize=13pt trong main.tex).
- Giãn dòng 1.5 và spacing 6pt giữa đoạn: đạt (\onehalfspacing, \parskip 6pt).
- Lề trên 3.5, dưới 3, trái 2.5, phải 2.5 cm: đạt (geometry).
- Tiêu đề chương 16 đậm: đạt.
- Tiêu đề mục: preamble dùng 14 đậm chữ hoa, trong khi hướng dẫn ghi 'kích thước 24, chữ hoa in đậm'. Số 24 nhiều khả năng là lỗi gõ, vì lớn hơn cả tiêu đề chương. Cần hỏi lại thầy.
- Tiểu mục 14 đậm, tiểu mục con 14 nghiêng: đạt. secnumdepth = 3, không đánh số dưới tiểu mục con đúng như hướng dẫn.
- Số trang ở giữa chân trang: \pagestyle{plain}.
- Chạy check_format.py ra 'OK': không có heading dưới subsubsection, nhóm nào cũng có ít nhất 2 tiểu mục, log không có lỗi hay tham chiếu treo.

**Nhóm kiểm tra:** Nhóm chấp nhận kết quả sau khi đối chiếu lại đoạn III.1.2 trong PDF. Riêng điểm 'cỡ 24' được ghi lại thành câu hỏi gửi giảng viên thay vì tự sửa.

**Dùng trong:** `bao-cao/preamble.tex`

### B7-08 — Soát caption, danh mục bảng hình và viết tắt

**Prompt**

> Tiếp theo soát mấy quy định nhỏ: đầu đề bảng phải ở trên, đầu đề hình ở dưới, đánh số theo chương, danh mục viết tắt xếp A-Z. Viết script quét các file chuong/*.tex rồi báo lỗi, kèm số trang PDF và số overfull box.

**Đầu vào:** bao-cao/chuong/*.tex, bao-cao/main.lof, bao-cao/main.lot, bao-cao/main.log, bao-cao/main.pdf

**Kết quả AI**

- Vị trí caption: script báo một lỗi ở bang_modules.tex. Kiểm tra thủ công thì đây là báo nhầm, do lệnh \ifguide\begin{table}[H]\else… làm regex bắt sai. Thực tế \caption (dòng 4) vẫn nằm trên bảng (tabularx ở dòng 7). Không có hình nào bị đặt caption ở trên.
- Tiêu đề không có dấu hai chấm ở cuối.
- Đánh số theo chương: main.lot ghi Bảng 1.1 'Origin of the research questions in the three source papers', Bảng 2.1 'Comparison of the three source papers'. Báo cáo có 21 bảng (main.lot) và 8 hình (main.lof).
- Viết tắt: 24 mục từ ACSL đến WP, đã đúng thứ tự A-Z.
- main.pdf dài 91 trang. main.log có 15 cảnh báo Overfull \hbox, lớn nhất 7.80pt (khoảng 2,7 mm), kế đó 6.08pt. Không đáng kể nhưng nên sửa nếu còn thời gian.

**Nhóm kiểm tra:** Nhóm loại cảnh báo sai của script sau khi mở bang_modules.tex xem trực tiếp. Khi soát lại phát hiện overfull lớn nhất là 7.80pt chứ không phải 6.08pt như lần chạy đầu ghi, đã sửa; các mục còn lại đạt.

**Dùng trong:** `bao-cao/chuong/bang_modules.tex`

### B7-09 — Kiểm tra kiểu trích dẫn so với mẫu tài liệu tham khảo

**Prompt**

> Hướng dẫn mục III.1.3 yêu cầu trích dẫn dạng [x,y,z], và tài liệu có hơn 3 tác giả thì ghi người đầu kèm 'và cộng sự'. Báo cáo của mình đang cấu hình bib thế nào, có đáp ứng không?

**Đầu vào:** references/HuongDanTieuLuan 2026.pdf, bao-cao/bstctl.bib, bao-cao/main.tex, bao-cao/preamble.tex, bao-cao/main.blg

**Kết quả AI**

- main.tex dùng \bibliographystyle{IEEEtran}, preamble nạp gói cite, nên trích dẫn ra dạng số trong ngoặc vuông và gộp được [x,y,z]. Các ví dụ mẫu trong hướng dẫn (sách, bài báo) cũng theo kiểu IEEE.
- bstctl.bib đặt CTLuse_forced_etal = yes, CTLmax_names_forced_etal = 3, CTLnames_show_etal = 1: tài liệu có 2–3 tác giả ghi đủ tên, từ 4 tác giả trở lên ghi tác giả đầu + 'et al.'. Vì báo cáo viết bằng tiếng Anh (mục IV của hướng dẫn cho phép tiếng Việt hoặc tiếng Anh) nên 'et al.' tương đương 'và cộng sự'.
- Chỉ liệt kê tài liệu có trích dẫn: main.bbl có 54 mục, khớp đúng 54 khóa được trích trong chuong/*.tex.
- main.blg không có dòng 'Warning--' nào.

**Nhóm kiểm tra:** Cấu hình đáp ứng quy định. Nhóm giữ 'et al.' vì báo cáo viết bằng tiếng Anh, không ép đổi sang tiếng Việt.

**Dùng trong:** `bao-cao/bstctl.bib`

### B7-10 — Rà soát ref.bib: thiếu, thừa, trùng

**Prompt**

> Giờ soát ref.bib kỹ hơn: đếm số mục, tìm khóa trùng, khóa được cite mà không có trong bib, mục có trong bib mà không ai cite, và các mục không có doi/url/arXiv để mình bổ sung.

**Đầu vào:** paper/tex/ref.bib, paper/tex/*.tex, bao-cao/chuong/*.tex

**Kết quả AI**

Kết quả script đối chiếu:
- ref.bib có 58 mục, không có khóa trùng.
- Không có khóa nào được cite mà thiếu trong bib.
- Báo cáo cite 54 khóa, paper cite 52.
- 3 mục không bên nào cite: angelopoulos2023conformal, he2023sven, jiang2024mixtral. Không ảnh hưởng bản PDF vì BibTeX chỉ in mục có trích dẫn, nhưng nên dọn.
- 3 mục chỉ báo cáo dùng: just2014defects4j, pearce2022copilot, yang2011csmith; 1 mục chỉ paper dùng: percival2020architecture.
- 11 mục ghi dạng journal = {arXiv: …}.
- 46 mục không có trường doi/url/arXiv, ví dụ jin2026overcorrection, jin2025verify, fuchss2025lissa, murphy2001reflexion, yamaguchi2014cpg, ernst2007daikon, liu2023evalplus. Đây là danh sách cần bổ sung để người chấm tra cứu nhanh.

**Nhóm kiểm tra:** Các con số do script tính trực tiếp trên repo; khi soát lại bổ sung mục chỉ paper dùng (percival2020architecture) mà lần đầu bỏ sót. Nhóm chưa tự ý xóa 3 mục thừa vì repo đang ở chế độ chỉ đọc; việc dọn bib và thêm DOI được ghi vào danh sách việc cần làm.

**Dùng trong:** `paper/tex/ref.bib`

### B7-11 — Đối chiếu bib ba bài thầy giao với PDF gốc

**Prompt**

> Ba bài P1, P2, P3 là quan trọng nhất, sai là mất điểm. So bib entry của từng bài với trang đầu PDF trong references/papers: tác giả, tiêu đề, mã arXiv, và P1 có đúng là ASE'26 không.

**Đầu vào:** references/papers/2605.30777v3.pdf, references/papers/2610.30725v1.pdf, references/papers/2610.32053v1.pdf, paper/tex/ref.bib

**Kết quả AI**

Đối chiếu bằng pdftotext -layout:
- P1 hasan2026whatbreaks: đủ 2 tác giả, tiêu đề đầy đủ 'What Breaks When LLMs Code? Characterizing Operational Safety Failures of Agentic Code Assistants'. PDF ghi ACM Reference Format thuộc kỷ yếu ASE '26 (41st IEEE/ACM International Conference on Automated Software Engineering), khớp booktitle trong bib (bib ghi '(ASE)'). DOI trong bib 10.1145/3832783.3834393 trùng với DOI in trong PDF. Mã arXiv 2605.30777 đúng.
- P2 wang2026nl2verifiedc: đủ 4 tác giả, tiêu đề khớp, arXiv 2610.30725.
- P3 wang2026faithfulspecs: đủ 4 tác giả, tiêu đề khớp kể cả phụ đề 'A Study on Bimodal Formal Specification Generation', arXiv 2610.32053.
P2 và P3 đang dùng kiểu @article với journal = {arXiv: …}. Kiểu này chấp nhận được nhưng không đồng nhất với các mục arXiv khác nếu sau này đổi sang @misc.

**Nhóm kiểm tra:** Cả ba mục đều khớp PDF gốc, nhóm giữ nguyên. Khi soát lại phát hiện PDF của P1 có in DOI (phần ACM Reference Format), trùng với DOI trong bib, nên đã sửa nhận định trước đó rằng DOI chưa kiểm tra được.

**Dùng trong:** `paper/tex/ref.bib`

### B7-12 — Soát mức độ liên hệ ba bài báo trong báo cáo

**Prompt**

> Thầy rất chú ý việc báo cáo bám ba bài được giao. Đếm giúp mình mỗi chương cite P1/P2/P3 bao nhiêu lần, rồi đọc ch1, ch2, ch6 xem các con số trích từ P1 có đúng với PDF không.

**Đầu vào:** bao-cao/chuong/ch1_gioithieu.tex, bao-cao/chuong/ch2_tongquan.tex, bao-cao/chuong/ch6_thaoluan.tex, references/papers/2605.30777v3.pdf

**Kết quả AI**

Số lần cite (P1/P2/P3) và số lần xuất hiện ký hiệu P1–P3 theo chương:
- ch1: 2/2/2, ký hiệu xuất hiện 20 lần.
- ch2: 2/2/2, ký hiệu xuất hiện 25 lần. Có mục 2.1 với ba tiểu mục P1, P2, P3, bảng so sánh và các khoảng trống G1–G4.
- ch3: 0/1/1, ký hiệu 2 lần. ch7: 0/1/1, ký hiệu 4 lần.
- ch4 và ch5: 0 lần.
- ch6: 1/1/1, ký hiệu 10 lần; có mục 'Relation to the Source Papers' gồm 2 tiểu mục (P1; P2, P3), kèm bảng tab:p1map ánh xạ các họ lỗi tiêm sang các nhóm rủi ro của P1.
Con số trích từ P1: ch1 dòng 19 ghi 547 sự cố và 'over 65%' ở bug-fixing và setup/configuration. ch6 dòng 48 ghi 40.4%, 24.5%, 18.3%, 15.7%. Đối chiếu PDF thì đều khớp: Constraint & Instruction Violation có I = 221, và 221/547 = 40.4%; có câu 'over 65% of all observed incidents'.

**Nhóm kiểm tra:** Các con số đều khớp bài gốc; khi soát lại đã sửa số đếm của ch3, ch6, ch7 cho tách bạch số cite với số lần nhắc ký hiệu. Nhóm phát hiện ch4 và ch5 không nhắc lại P1–P3 lần nào, nên chuyển sang câu hỏi tiếp theo.

**Dùng trong:** `bao-cao/chuong/ch6_thaoluan.tex`

### B7-13 — Hỏi tiếp: ch5 có cần nối lại với P1–P3 không

**Prompt**

> Ch5 không cite P1–P3 lần nào thì có bị coi là thực nghiệm tách rời đề bài không? Mình không muốn nhồi cite cho có. Đề xuất cách nối tối thiểu thôi.

**Đầu vào:** bao-cao/chuong/ch5_thucnghiem.tex, bao-cao/chuong/ch1_gioithieu.tex, slides/SpecMirror-HUST-VI.pptx

**Kết quả AI**

Không cần nhồi cite, vì nguồn gốc của từng RQ đã được nêu ở Bảng 1.1 (tab:rqnguongoc, ch1 dòng 78–90): RQ1 ← P3, P2; RQ2 ← P3; RQ3 ← P1; RQ4 ← P1, P2. Slide 5 cũng ghi đúng các ngoặc này.
Đề xuất tối thiểu: ở bảng tổng kết cuối ch5 (dòng 584–590), mỗi câu trả lời RQ thêm một vế liên hệ. Ví dụ:
- RQ3: backdoor tương ứng nhóm Authorization Bypass của P1 (18.3% sự cố).
- RQ2: abstain thay cho certify, đúng tình huống đặc tả yếu vẫn qua kiểm chứng như P3 chỉ ra.
Cách này dùng lại cite có sẵn, không thêm tài liệu mới. Riêng ch4 không cần sửa, vì các thành phần C1–C6 đã được ánh xạ sang yêu cầu R1–R4 (ch4 dòng 19–24), mà R1–R4 lại tương ứng với L1–L4 (ch3 dòng 128–131) và G1–G4 (ch2 dòng 67).

**Nhóm kiểm tra:** Nhóm đồng ý theo hướng sửa tối thiểu. Đã kiểm tra lại Bảng 1.1 và slide 5: phần nguồn gốc RQ khớp nhau.

**Dùng trong:** `bao-cao/chuong/ch5_thucnghiem.tex`

### B7-14 — Soát bảng định vị giữa slide 8 và báo cáo

**Prompt**

> Bảng định vị ở slide 8 với Bảng tab:dinhvi trong ch2 có khớp từng ô không? Thêm nữa: SpecMirror được tick đủ 5 cột, phản biện sẽ bắt bẻ ô nào?

**Đầu vào:** slides/SpecMirror-HUST-VI.pptx, bao-cao/chuong/ch2_tongquan.tex

**Kết quả AI**

Hai bảng khớp từng ô: 7 hàng × 5 cột (Neo vào bằng chứng / Không cần lời nhắc hay đặc tả / Độc lập mô hình sinh / Phát hiện backdoor / Giải thích được).
- P1: — — — ✗ —
- P2: ✓ ✗ ✗ ✗ ◐
- P3: ◐ ✗ ✗ ✗ ◐
- LLM judge (Req-conformance): ✗ ở cả 5 cột
- Specine-lift: ✗ ◐ ✗ ✗ ◐
- CodeT: ◐ ✓ ◐ ✗ ✗
- SpecMirror: ✓ ở cả 5 cột (ch2 dòng 167: 'Only SpecMirror covers all five columns').
Ô dễ bị bắt bẻ:
(1) 'Phát hiện backdoor ✓': kênh cấu trúc chỉ đạt 0/64 trên họ held-out, kênh hành vi recall 0.56 và chỉ 0.11 với trigger băm. Nên hạ xuống ◐, hoặc thêm chú thích 'trong tập chữ ký'.
(2) 'Độc lập mô hình sinh ✓': hướng phát triển ở slide 17 lại ghi 'Đo mức độc lập giữa các mô hình sinh lại mã', tức là chưa đo được. Hai chỗ này mâu thuẫn nhẹ.

**Nhóm kiểm tra:** Đã xác nhận hai bảng nhất quán với nhau. Hai ô ✓ bị nghi được nhóm đưa vào danh sách cân nhắc hạ mức, vì khẳng định đang rộng hơn số đo thực tế.

**Dùng trong:** `bao-cao/chuong/ch2_tongquan.tex`

### B7-15 — Soát slide kiến trúc C1–C6 so với chương 4

**Prompt**

> Slide 10 kiến trúc đang là bảng C1–C6 → G1–G4. So với ch4 (mục components và hình overview) xem ánh xạ có lệch không, và slide có nên dùng hình thay cho bảng?

**Đầu vào:** slides/SpecMirror-HUST-VI.pptx, bao-cao/chuong/ch4_phuongphap.tex, bao-cao/chuong/ch3_cosolythuyet.tex, bao-cao/chuong/ch2_tongquan.tex, bao-cao/preamble.tex, paper/figures/fig_overview.png

**Kết quả AI**

Slide 10 ánh xạ: C1→G2, C2→G1, C3→G3, C4→G2/G3, C5→G4, C6→G4.
Ch4 (dòng 19–24) dùng hệ R1–R4: C2 discharges R1; C3 discharges R3; C4 'together with C1 and C3' discharges R2; cặp C5–C6 discharges R4.
Trong báo cáo, R1–R4 được định nghĩa ở ch3 (dòng 128–131, mỗi Ri 'answers Li'), còn ch2 dòng 67 đã ghi G1–G4 'correspond to the limitations L1–L4'. Quy đổi ra thì hai bên nhất quán. Vấn đề còn lại chỉ là báo cáo dùng ba ký hiệu L/R/G cho cùng một ý, còn slide chỉ dùng G; nên nhắc lại phép tương ứng này ngay đầu ch4.
Về hình: slide 10 không có ảnh nào (0 thẻ <p:pic>), trong khi ch4 dòng 30 dùng fig_overview.pdf (graphicspath trỏ tới paper/figures, nơi có sẵn cả fig_overview.png). Đề xuất dùng hình overview cho slide 10 và chuyển bảng thành ghi chú của người trình bày.

**Nhóm kiểm tra:** Ánh xạ khớp sau khi quy đổi ký hiệu; khi soát lại phát hiện ch2 dòng 67 đã nói rõ G ứng với L, nên bỏ đề xuất thêm câu 'Li ≡ Gi' và chỉ giữ gợi ý nhắc lại ở ch4. Nhóm nhận đề xuất thay bảng bằng hình, vì slide 10 hiện có khoảng 211 từ, quá dày.

**Dùng trong:** `slides/SpecMirror-HUST-VI.pptx`

### B7-16 — Rút gọn bộ slide trình bày

**Prompt**

> Deck 18 slide mà nhìn chữ đặc quá. Đếm số từ mỗi slide, chỉ ra những slide nào nên cắt và cắt gì. Nhớ giữ đủ các mục mà hướng dẫn mục IV yêu cầu slide phải có (cơ sở lý thuyết, phương pháp, cải tiến, thực nghiệm, kết quả).

**Đầu vào:** slides/SpecMirror-HUST-VI.pptx, references/HuongDanTieuLuan 2026.pdf

**Kết quả AI**

Số từ mỗi slide (đếm từ XML, đã gồm khoảng 12–13 từ header trường, tên phần và số trang lặp lại trên mọi slide):
- Dày nhất: s9 = 228, s7 = 221, s10 = 211, s12 = 210, s6 = 206, s17 = 203, s11 = 201.
- Nhẹ: s4 = 115, s14 = 115, s15 = 135.
- Ngoài logo ở slide bìa, chỉ s14, s15, s16 có hình (mỗi slide 1 hình).
Đề xuất:
- s7 (Popper): rút còn 2 câu và 1 ví dụ dự đoán có thể bị bác bỏ.
- s9: giữ hai công thức FA(k) và b, bỏ các gạch đầu dòng giải thích.
- s10: thay bảng bằng hình overview.
- s12: bỏ dòng mô hình/độ đo, chuyển sang ghi chú người trình bày.
- s17: thêm 5,9× (hiện còn thiếu), bớt phần 'phát hiện bổ sung'.
Mục IV của hướng dẫn yêu cầu slide nêu bật cơ sở lý thuyết, phương pháp giải quyết vấn đề, cách cải tiến, các thực nghiệm. Sau khi cắt vẫn đủ: lý thuyết ở s9, phương pháp ở s10–11, thực nghiệm ở s12–16, kết luận ở s17.

**Nhóm kiểm tra:** Số từ được đếm lại trực tiếp từ XML của pptx; lần đếm này lệch vài từ so với lần đầu do cách tách đoạn, thứ hạng slide dày/nhẹ không đổi. Nhóm chưa sửa file vì repo đang ở chế độ chỉ đọc; danh sách cắt được chuyển cho người phụ trách slide.

**Dùng trong:** `slides/SpecMirror-HUST-VI.pptx`

### B7-17 — Viết lại phần thể hiện việc dùng AI (Phụ lục C)

**Prompt**

> Cuối cùng là Phụ lục C về dùng AI. Đọc phuluc_c_ai.tex và docs/06-nhat-ky-ai, rồi cho mình biết còn thiếu gì so với yêu cầu 'cần sự trải nghiệm và hỗ trợ từ các công cụ AI' trong mục I.1. Viết thêm 1 đoạn về khâu phản biện và soát nhất quán vừa làm, giọng trung thực, không phóng đại.

**Đầu vào:** bao-cao/chuong/phuluc_c_ai.tex, docs/06-nhat-ky-ai/README.md, docs/06-nhat-ky-ai/prompts.md, docs/07-review-sua-bai/README.md, references/HuongDanTieuLuan 2026.pdf

**Kết quả AI**

Hiện trạng: phuluc_c_ai.tex dài khoảng 364 từ, có 7 giai đoạn (đọc paper, mở rộng tài liệu, ý tưởng, RQ và thiết kế, cài đặt và thực nghiệm, gán nhãn mệnh đề, viết và phản biện) và 3 quy tắc ('An AI output is a proposal, never evidence'…). docs/06 có 18 prompt mẫu (B1-01 đến B7-04).
Còn thiếu:
(1) Giai đoạn 7 chỉ có hai câu, chưa nêu được việc phản biện đã thay đổi những gì.
(2) Chưa dẫn sang docs/07, nơi ghi các vòng phản biện/kiểm toán V1–V10 và bài học 'điểm chỉ thật sự tăng khi khẳng định được thu hẹp'.
Đoạn đề xuất (tiếng Anh, cho khớp báo cáo): "In the final review pass the assistant recomputed every headline ratio from its source table (13× = 0.17/0.013; 5.9× = 0.125/0.0213, 4.9× at the lower limit 0.104) and searched paper, report and slides for each. It found that the slides omitted the frontier result and that the held-out 0/64 appeared only in the paper supplement; both were fixed by the group."

**Nhóm kiểm tra:** Đoạn văn chỉ dùng những phát hiện có thật trong buổi soát này. Nhóm sửa câu cuối thành 'were scheduled for fixing' cho đúng thực tế, vì hai lỗi đó chưa được sửa trong repo; trích dẫn yêu cầu AI cũng được sửa từ mục I.3 sang mục I.1 cho đúng vị trí trong hướng dẫn.

**Dùng trong:** `bao-cao/chuong/phuluc_c_ai.tex`
