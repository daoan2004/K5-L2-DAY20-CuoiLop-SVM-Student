# Phân công nhóm 5 người — Lab Day 20 Road/SVM

Đây là kế hoạch làm việc, chưa phải kết quả gán nhãn hay báo cáo chất lượng. Ghi tài khoản GitHub tương ứng của 5 thành viên trong TEAM.md. Đào Bình An là lead nhóm. Mã nhóm: `264` · Level: L2 · Ngày lab: điền theo buổi Coach tổ chức.

Mã phiên (session code) Coach cấp: `D20-AI20k`.

Sau khi đặt đủ clip ở `data/clips/` cùng danh sách `data/pool.txt`, Đào Bình An chạy trong PowerShell tại thư mục repo:

```powershell
$teamCode = '264'
$sessionCode = 'D20-AI20k'
py -m svmlab.session assign --team $teamCode --code $sessionCode --pool data/pool.txt --clips-dir data/clips --out submission/session.md
```

Giữ nguyên `submission/session.md` do script sinh. Dùng cùng mã nhóm và mã phiên này khi kiểm gói nộp:

```powershell
py -m svmlab.session verify --team $teamCode --code $sessionCode --pool data/pool.txt --submission submission
```

## Việc bắt đầu ngay và trạng thái dữ liệu

- Đã kiểm tra kỹ thuật 7/7 clip trong `data/clips/`: mỗi clip 50 frame, 10 giây, 5 fps, 1280×720, không có track âm thanh; tổng 350 frame. Đây không phải kết quả gán nhãn hay QC.
- Tải trực tiếp MP4 lên task video CVAT; không cần tách thành ảnh. Nhóm đã chọn dùng 5 bản tải mới chưa làm mờ. Metadata nộp bài phải ghi đúng trạng thái thực tế, không sao chép tuyên bố làm mờ của bản Coach sang các bản tải mới.
- `pool.txt` có 30 mã, còn thư mục làm việc chỉ giữ 7 clip bắt buộc. Lệnh `assign --clips-dir` sẽ báo thiếu 23 clip; lead cần lấy đủ pool hoặc nhận hướng dẫn riêng của Coach. Không đổi pool xuống 7 mã để vượt kiểm tra.
- Cả 5 người cùng chọn 4–5 lớp, viết 5 quy tắc và gán thử 3 frame trước khi gán chính thức. Chỉ gán trong phiên đã bắt đầu theo Coach.
- Nguyễn Minh Triết nhận nguồn pre-label cho `clip_198` từ Coach; nếu chưa có thì báo Coach, không tự tạo nhãn mồi hoặc số liệu acceptance.

## 1. Phân vai và đầu ra

Với pool 30 mã hiện có, mã nhóm `264` và mã phiên `D20-AI20k`, hàm phân clip của repo cho overlap `clip_086` và 6 clip riêng: `clip_011`, `clip_164`, `clip_198`, `clip_308`, `clip_406`, `clip_421`. Lead cần đối chiếu pool với bản chuẩn của Coach và hoàn tất `submission/session.md` do script tạo. Bảng này không thay thế báo cáo phân clip.

| Thành viên | Vai chính | Phần gán nhãn | Hồ sơ phụ trách |
|---|---|---|---|
| Đào Bình An | Nhóm trưởng, Data lead, Annotator A | Overlap độc lập cả v0/v1 và clip clip_011 | Chuẩn bị fork, dữ liệu, `session.md`, `TEAM.md`, `clip_metadata.csv`; ghép hồ sơ, chạy verify và push |
| Nguyễn Nhật Minh | Annotator B | Overlap độc lập cả v0/v1 và clip clip_164 | Chạy IAA v0 và báo cáo 2 vòng; cùng nhóm viết phân tích tối đa 3 bất đồng |
| Nguyễn Minh Triết | Annotator C | Overlap độc lập cả v0/v1 và clip clip_198 | Review pre-label tối đa 10 track trên clip_198; giữ XML gốc/đã sửa; tạo `prelabel_report.md` |
| Nguyễn Hữu Thịnh | Reviewer / QA | Clip clip_308; chủ trì phân xử overlap sau khi đã lưu đủ v1 độc lập | Task team-gold, `qc2_sheet.csv`, `gold_report.md`, `decision.md` |
| Đinh Hữu Thái An | Guideline owner | Clip clip_406 và clip_421; được Đào Bình An, Nguyễn Nhật Minh và Nguyễn Minh Triết hỗ trợ thao tác khi họ đã lưu v1 | Guideline v0/v1, `edge_cases.csv`, hồ sơ CR, `changelog.md`, tổng hợp `present.pdf` và retro |

Đinh Hữu Thái An có 2 clip riêng nên Đào Bình An, Nguyễn Nhật Minh và Nguyễn Minh Triết cần hỗ trợ tổng hợp slide, ca khó và hồ sơ theo bảng dưới. Mọi người tự ghi kết quả thực tế; không điền số liệu dự kiến vào báo cáo.

## Quy ước task CVAT và tên XML

Tạo 9 task gán ban đầu: 3 task riêng cho overlap và 6 task cho clip riêng. Sau khi xuất đủ 3 bản overlap v1 độc lập, Nguyễn Hữu Thịnh tạo thêm 1 task phân xử. Các task cùng clip phải dùng cùng tên tệp video nguồn, toàn bộ 50 frame và bộ nhãn `cvat/labels.json`.

| Người phụ trách | Tên task / tên XML bỏ đuôi | Nơi lưu XML |
|---|---|---|
| Đào Bình An | `264_clip_086_binhan` | Cả `cvat_export/v0/` và `cvat_export/v1/` |
| Nguyễn Nhật Minh | `264_clip_086_nhatminh` | Cả `cvat_export/v0/` và `cvat_export/v1/` |
| Nguyễn Minh Triết | `264_clip_086_minhtriet` | Cả `cvat_export/v0/` và `cvat_export/v1/` |
| Đào Bình An | `264_clip_011_binhan` | Bản cuối ở `cvat_export/v1/` |
| Nguyễn Nhật Minh | `264_clip_164_nhatminh` | Bản cuối ở `cvat_export/v1/` |
| Nguyễn Minh Triết | `264_clip_198_minhtriet` | Bản cuối ở `cvat_export/v1/` |
| Nguyễn Hữu Thịnh | `264_clip_308_huuthinh` | Bản cuối ở `cvat_export/v1/` |
| Đinh Hữu Thái An | `264_clip_406_thaian` | Bản cuối ở `cvat_export/v1/` |
| Đinh Hữu Thái An | `264_clip_421_thaian` | Bản cuối ở `cvat_export/v1/` |
| Nguyễn Hữu Thịnh | `264_clip_086_team-gold` | Bản phân xử ở `cvat_export/v1/` |

Các đường dẫn trong bảng đều nằm dưới `submission/`. Tên XML thêm `.xml` vào tên task. V0 cần 3 XML độc lập; v1 cần 10 XML (3 overlap độc lập + 1 gold + 6 clip riêng). Dùng Track mode; xuất CVAT for video 1.1, tắt Save images nếu có. Không sửa đè v0 và không lấy team-gold làm bản độc lập v1.

Các bí danh này trùng TEAM.md và phải giữ nguyên ở 2 vòng. Tài khoản GitHub chưa được cung cấp; mỗi người bổ sung tài khoản thật vào TEAM.md.

## 2. Lịch thực hiện theo task

Các thời lượng dưới đây lấy từ `lab/AGENTS.md`. Tổng các task là 195 phút trong buổi 240 phút; 45 phút còn lại dùng cho đầu buổi, chuyển bước và xử lý phát sinh theo Coach.

| Task | Thời lượng | Phân công | Điều kiện bàn giao |
|---|---|---|---|
| 1 — Guideline v0 | 20 phút | Đinh Hữu Thái An chủ trì; cả 5 người xem clip, chọn 4–5 lớp, viết 5 quy tắc, gán thử 3 frame | Có guideline v0 tối đa 1 trang và ít nhất 3 dòng ca khó; thống nhất phạm vi dùng cho cả 2 vòng |
| 2 — Pre-label | 20 phút | Nguyễn Minh Triết review tối đa 10 track đầu theo ID trên clip_198 và chạy script; Đào Bình An ghi nguồn/model; Đinh Hữu Thái An tiếp tục hoàn thiện guideline | Giữ XML gốc, XML đã sửa, danh sách ID review và báo cáo; giữ nguyên track chưa review |
| 3 — Round 1 | 35 phút | Đào Bình An/Nguyễn Nhật Minh/Nguyễn Minh Triết gán overlap độc lập; sau đó làm clip_011/clip_164/clip_198. Nguyễn Hữu Thịnh làm clip_308; Đinh Hữu Thái An làm clip_406/clip_421 | Lưu 3 XML overlap v0 trước khi trao đổi bất đồng; tiếp tục giữ công việc clip riêng cho vòng 2 |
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
| clip_011 | Đào Bình An | Nguyễn Nhật Minh | 8 |
| clip_164 | Nguyễn Nhật Minh | Nguyễn Minh Triết | 8 |
| clip_198 | Nguyễn Minh Triết | Nguyễn Hữu Thịnh | 8 |
| clip_308 | Nguyễn Hữu Thịnh | Đào Bình An | 8 |
| clip_406 | Đinh Hữu Thái An | Đào Bình An | 8 |
| clip_421 | Đinh Hữu Thái An | Nguyễn Minh Triết | 8 |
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
| Nguyễn Hữu Thịnh | XML team-gold; `submission/qc2_sheet.csv`; `submission/gold_report.md` so đủ 3 annotator v1 với gold; `submission/decision.md`; XML clip_308 |
| Đinh Hữu Thái An | `submission/guideline_v0.pdf`; `submission/guideline_v1.pdf`; `submission/edge_cases.csv`; `submission/cr_ids.txt` hoặc `cr_form.csv`; `submission/changelog.md`; XML clip_406/clip_421; `submission/present.pdf`; bản retro nhóm |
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

Đinh Hữu Thái An ghép đúng 5 slide và xuất PDF. Mỗi người dự kiến nói 45 giây: 5 × 45 = 225 giây, còn 15 giây chuyển phần trong suất trình bày 4 phút.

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
