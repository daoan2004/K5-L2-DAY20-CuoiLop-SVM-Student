# Phân công nhóm 5 người — Lab Day 20 Road/SVM

Đây là kế hoạch làm việc, chưa phải kết quả gán nhãn hay báo cáo chất lượng. Ghi tài khoản GitHub tương ứng của 5 thành viên trong TEAM.md. Đào Bình An là lead nhóm. Mã nhóm: … · Ngày lab: …

## 1. Phân vai và đầu ra

Nhóm có 1 overlap clip và 6 clip riêng bắt buộc theo `submission/session.md`. Trong bảng này, P1–P6 là 6 clip riêng theo đúng thứ tự trong tệp đó; không phải tên clip để đặt trong XML.

| Thành viên | Vai chính | Phần gán nhãn | Hồ sơ phụ trách |
|---|---|---|---|
| Đào Bình An | Nhóm trưởng, Data lead, Annotator A | Overlap độc lập cả v0/v1 và clip P1 | Chuẩn bị fork, dữ liệu, `session.md`, `TEAM.md`, `clip_metadata.csv`; ghép hồ sơ, chạy verify và push |
| Nguyễn Nhật Minh | Annotator B | Overlap độc lập cả v0/v1 và clip P2 | Chạy IAA v0 và báo cáo 2 vòng; cùng nhóm viết phân tích tối đa 3 bất đồng |
| Nguyễn Minh Triết | Annotator C | Overlap độc lập cả v0/v1 và clip P3 | Review pre-label tối đa 10 track trên P3; giữ XML gốc/đã sửa; tạo `prelabel_report.md` |
| Nguyễn Hữu Thịnh | Reviewer / QA | Clip P4; chủ trì phân xử overlap sau khi đã lưu đủ v1 độc lập | Task team-gold, `qc2_sheet.csv`, `gold_report.md`, `decision.md` |
| Đinh Hữu Thái An | Guideline owner | Clip P5 và P6; được Đào Bình An, Nguyễn Nhật Minh và Nguyễn Minh Triết hỗ trợ thao tác khi họ đã lưu v1 | Guideline v0/v1, `edge_cases.csv`, hồ sơ CR, `changelog.md`, tổng hợp `present.pdf` và retro |

Đinh Hữu Thái An có 2 clip riêng nên Đào Bình An, Nguyễn Nhật Minh và Nguyễn Minh Triết cần hỗ trợ tổng hợp slide, ca khó và hồ sơ theo bảng dưới. Mọi người tự ghi kết quả thực tế; không điền số liệu dự kiến vào báo cáo.

## 2. Lịch thực hiện theo task

Các thời lượng dưới đây lấy từ `lab/AGENTS.md`. Tổng các task là 195 phút trong buổi 240 phút; 45 phút còn lại dùng cho đầu buổi, chuyển bước và xử lý phát sinh theo Coach.

| Task | Thời lượng | Phân công | Điều kiện bàn giao |
|---|---|---|---|
| 1 — Guideline v0 | 20 phút | Đinh Hữu Thái An chủ trì; cả 5 người xem clip, chọn 4–5 lớp, viết 5 quy tắc, gán thử 3 frame | Có guideline v0 tối đa 1 trang và ít nhất 3 dòng ca khó; thống nhất phạm vi dùng cho cả 2 vòng |
| 2 — Pre-label | 20 phút | Nguyễn Minh Triết review tối đa 10 track đầu theo ID trên P3 và chạy script; Đào Bình An ghi nguồn/model; Đinh Hữu Thái An tiếp tục hoàn thiện guideline | Giữ XML gốc, XML đã sửa, danh sách ID review và báo cáo; giữ nguyên track chưa review |
| 3 — Round 1 | 35 phút | Đào Bình An/Nguyễn Nhật Minh/Nguyễn Minh Triết gán overlap độc lập; sau đó làm P1/P2/P3. Nguyễn Hữu Thịnh làm P4; Đinh Hữu Thái An làm P5/P6 | Lưu 3 XML overlap v0 trước khi trao đổi bất đồng; tiếp tục giữ công việc clip riêng cho vòng 2 |
| 4 — IAA v0 | 20 phút | Nguyễn Nhật Minh chạy IAA trên 3 bản v0; Đào Bình An/Nguyễn Minh Triết kiểm tra file và cùng Nguyễn Hữu Thịnh/Đinh Hữu Thái An xem bất đồng | Có số liệu thật và tối đa 3 ca phân tích có clip/frame; không sửa đè XML v0 |
| 5 — Triage và CR | 20 phút | Đinh Hữu Thái An tổng hợp ít nhất 5 ca và gửi ít nhất 3 CR; Đào Bình An, Nguyễn Nhật Minh, Nguyễn Minh Triết và Nguyễn Hữu Thịnh cung cấp bằng chứng, câu chữ đề nghị | Ghi trạng thái từng CR và phản hồi; chỉ áp dụng CR đã duyệt; rubric yêu cầu ít nhất 1 CR được duyệt |
| 6 — Round 2 và QA | 25 phút | Đào Bình An/Nguyễn Nhật Minh/Nguyễn Minh Triết sửa overlap theo rule hiện hành, xuất v1 độc lập; sau đó Nguyễn Hữu Thịnh phân xử gold. Cả nhóm hoàn tất clip riêng và kiểm chéo | Có 3 XML overlap v1 độc lập, 1 XML team-gold, 6 XML clip riêng cuối; QC ít nhất 60 nhãn hợp lệ |
| 7 — Trình bày | 10 phút chuẩn bị + 45 phút trình bày của lớp | Mỗi người làm nội dung 1 slide; Đinh Hữu Thái An ghép PDF; nhóm chuẩn bị phần nói 4 phút và hỏi đáp 1 phút | `present.pdf` đủ 5 slide có số liệu thật |

Nếu CR chưa được duyệt trước vòng 2, tiếp tục dùng quy tắc v0 tương ứng. Nếu chưa áp dụng thay đổi nào, nội dung guideline v1 giữ như v0 và changelog ghi `Chưa áp dụng thay đổi`. Không tự ghi CR đã duyệt khi chưa có phản hồi.

## 3. Kiểm chéo và lấy mẫu QC

Chỉ bắt đầu phân xử overlap sau khi đã lưu đủ 3 bản v1 độc lập. Đào Bình An/Nguyễn Nhật Minh/Nguyễn Minh Triết giữ nguyên người gán và bí danh giữa 2 vòng. Sau mốc này mới đổi vai sang kiểm chéo.

| Nguồn XML cuối | Người gán / phân xử | Người kiểm chéo | Mục tiêu nhãn QC khác nhau |
|---|---|---|---|
| Overlap team-gold | Nguyễn Hữu Thịnh chủ trì, đối chiếu 3 bản v1 | Đinh Hữu Thái An | 12 |
| P1 | Đào Bình An | Nguyễn Nhật Minh | 8 |
| P2 | Nguyễn Nhật Minh | Nguyễn Minh Triết | 8 |
| P3 | Nguyễn Minh Triết | Nguyễn Hữu Thịnh | 8 |
| P4 | Nguyễn Hữu Thịnh | Đào Bình An | 8 |
| P5 | Đinh Hữu Thái An | Đào Bình An | 8 |
| P6 | Đinh Hữu Thái An | Nguyễn Minh Triết | 8 |
| **Tổng mục tiêu** | | | **60** |

- Đây là kế hoạch lấy mẫu, không phải số nhãn đã kiểm. Chọn ở đầu, giữa và cuối clip; chỉ ghi sau khi kiểm thật.
- Một nhãn được xác định bằng `clip,frame,track_id` trong XML cuối. Một nhãn có nhiều dòng lỗi vẫn chỉ tính là 1 nhãn đã kiểm.
- Nếu clip có ít nhãn hơn mục tiêu, kiểm trên số có thật và bù từ clip bắt buộc khác; mỗi clip có nhãn phải có mẫu. Clip không có nhãn cần được mở lại trong CVAT để xác nhận.
- Không dùng clip stretch để bù mẫu QC bắt buộc. Dùng team-gold làm nguồn kiểm overlap.
- Nguyễn Hữu Thịnh hợp nhất phiếu, kiểm trùng, kiểm ID với XML và chạy `gold_compare`; các ứng viên từ `check_tracks` phải được người kiểm xác nhận trong CVAT.
- Mã QCV-21, QCV-22, QCV-24 có mức chính; QCV-23 có mức nhẹ. Dòng có lỗi phải có mã, mức độ và Rule ID. Nhãn đạt để trống cả mã lỗi và mức độ.
- Nếu nhãn QC vẫn mơ hồ vì quy tắc chờ duyệt, ghi `ambiguous_pending=yes`; không tự bỏ trạng thái này để đạt Release.

## 4. Bàn giao file và báo cáo

| Người | File hoặc nội dung phải bàn giao |
|---|---|
| Đào Bình An | `TEAM.md`; `submission/session.md`; `submission/clip_metadata.csv`; XML của mình; kết quả kiểm gói nộp |
| Nguyễn Nhật Minh | `submission/iaa_report.md` được tạo bằng lệnh IAA 2 vòng trên 3 annotator; phân tích bất đồng do nhóm cùng xác nhận; XML của mình |
| Nguyễn Minh Triết | `submission/prelabel_report.md`; XML gốc/đã sửa trong `submission/prelabel/`; XML độc lập và clip riêng của mình |
| Nguyễn Hữu Thịnh | XML team-gold; `submission/qc2_sheet.csv`; `submission/gold_report.md` so đủ 3 annotator v1 với gold; `submission/decision.md`; XML P4 |
| Đinh Hữu Thái An | `submission/guideline_v0.pdf`; `submission/guideline_v1.pdf`; `submission/edge_cases.csv`; `submission/cr_ids.txt` hoặc `cr_form.csv`; `submission/changelog.md`; XML P5/P6; `submission/present.pdf`; bản retro nhóm |
| Cả 5 người | Mỗi người trả lời 3 câu tự chấm trong exit ticket dưới tài khoản GitHub của mình, hoặc điền form Coach chỉ định; cung cấp bằng chứng ca khó và kiểm chéo được giao |

Lưu XML overlap v0 ở `submission/cvat_export/v0/`. Lưu 3 bản overlap v1 độc lập, team-gold và 6 clip riêng cuối ở `submission/cvat_export/v1/`. Dùng mẫu `team_clip_annotator.xml`; xuất CVAT for video 1.1 đủ 50 frame/clip và giữ cùng bí danh ở v0/v1.

## 5. Phân công 5 slide

| Slide | Người chuẩn bị | Nội dung |
|---|---|---|
| 1 | Nguyễn Minh Triết | Clip và nguồn pre-label; số track review, tỷ lệ accept/edit/delete, số missed |
| 2 | Đào Bình An | Quy trình, 5 vai, cách chia 7 clip bắt buộc và kiểm chéo |
| 3 | Nguyễn Nhật Minh | Chỉ số v0 → v1; dẫn số liệu báo cáo và giải thích thay đổi |
| 4 | Đinh Hữu Thái An | 2 edge case, Rule ID, CR và trạng thái duyệt thực tế |
| 5 | Nguyễn Hữu Thịnh | Quyết định, cỡ mẫu QC, số lỗi/tỷ lệ lỗi và 1 bài học |

Đinh Hữu Thái An ghép đúng 5 slide và xuất PDF. Mỗi người dự kiến nói 40–50 giây để tổng thời gian nằm trong 4 phút.

## 6. Checklist trước khi nộp

- [ ] Đào Bình An: nhận đúng pool và session code; tạo phân clip bằng lệnh README; giữ nguyên `session.md`.
- [ ] Đinh Hữu Thái An: guideline chọn 4–5 lớp nhất quán; ít nhất 5 ca khó, 3 CR; trạng thái duyệt đúng thực tế; Rule ID khớp giữa guideline, ca khó, CR, changelog và QC.
- [ ] Đào Bình An/Nguyễn Nhật Minh/Nguyễn Minh Triết: đủ XML độc lập v0/v1 trên cùng overlap; không dùng bản phân xử thay bản độc lập.
- [ ] Nguyễn Hữu Thịnh: đủ team-gold và 6 XML clip riêng cuối; QC ít nhất 60 nhãn khác nhau, phủ mọi clip bắt buộc có nhãn.
- [ ] Đào Bình An: chạy `py scripts/selftest.py`; làm sạch bản sao XML nộp bằng `py -m svmlab.cvat_video scrub submission`; giữ bản xuất gốc ở máy.
- [ ] Nguyễn Nhật Minh/Nguyễn Hữu Thịnh: tạo lại báo cáo IAA và Gold sau khi XML được làm sạch hoặc thay đổi; Nguyễn Nhật Minh điền phân tích, Nguyễn Hữu Thịnh điền memo theo báo cáo mới nhất.
- [ ] Nguyễn Hữu Thịnh: ghi đúng một quyết định `✓ Release`, `⏸ Hold` hoặc `↻ Rework` khớp Gold; mỗi kết luận chất lượng có số liệu đi kèm.
- [ ] Đinh Hữu Thái An: đủ 2 PDF guideline, 5 slide và exit ticket/retro theo nơi Coach thu.
- [ ] Đào Bình An: chạy `session verify --submission` theo SUBMISSION.md bằng đúng mã nhóm, mã phiên và pool; sửa các mục được báo rồi kiểm lại.
- [ ] Đào Bình An: chỉ stage `TEAM.md` và `submission/`, xem danh sách trước khi commit; không đưa clip, ảnh có mặt/biển số rõ, `.env` hoặc thông tin cá nhân lên fork Public.
- [ ] Cả 5 người: mỗi người nộp cùng link fork nhóm trên LMS trước 23:59 giờ Việt Nam ngày lab, trừ thông báo khác của Coach.

Nguồn đối chiếu: [README](README.md), [nhiệm vụ lab](lab/AGENTS.md), [hồ sơ nộp](SUBMISSION.md), [rubric](Rubric.md).
