# QA nhóm 264 · kiểm bản làm việc

Đã chồng 2 track của `264_clip_308_huuthinh.xml` lên video tương ứng, xem ở độ rộng 480 px. Mẫu gồm 60 nhãn khác nhau trong 30 frame (0–9, 20–29 và 40–49). SHA-256 của XML là `32ceb266ec645be08caf78316b68541935bdbefc01083ea9d6a5bffe81877cbe`.

- Track 0 có 30 quan sát về đường bó vỉa bên trái. Cần xem ở độ phân giải gốc để đo sai lệch theo pixel.
- Track 1 có 30 quan sát. Ở frame 6 nét đỏ rơi sát ca-pô. Ở các frame 8, 43, 45, 47 và 49 cần rà đầu mút. Khi sửa, đối chiếu R-TRK-01 cho phần nối các đoạn sơn cùng ranh làn.
- Mẫu chỉ phủ 1/7 clip. Người kiểm cũng đã tạo bản nháp này. Phiếu theo từng nhãn nằm ở `kiem_bang_mat_60_nhan.csv`.

## Clip 198

`264_clip_198_review.xml` có 3 track bó vỉa do trợ lý chọn điểm trên video và nội suy tuyến tính giữa các frame mốc. Đây là bản làm việc để đối chiếu với export của người phụ trách. Các vùng drivable và vạch làn còn cần gán và kiểm tra.

## Trạng thái bàn giao

Chưa đủ 3 export v1 có nguồn độc lập của clip 086 và chưa có team-gold đã phân xử. Chưa tính điểm Gold, tỷ lệ lỗi toàn nhóm hay quyết định phát hành. Cần kiểm chéo trên XML cuối của từng clip.

## Cập nhật clip 308

Bản `264_clip_308_huuthinh_sua.xml` chứa 6 nét vạch trái đã vẽ lại trên video ở độ phân giải gốc. Ở các frame 6, 8, 43, 45, 47 và 49, đường nối đi qua phần sơn thấy được của các đoạn cùng ranh làn theo R-TRK-01. Bảng `264_clip_308_sua_vach_lan.csv` ghi các điểm trước và sau.

Bản sửa có 2 track và 100 nhãn theo frame. Số cảnh báo tự động chuyển từ 49 sang 49. Cần kiểm cặp frame tại biên các đoạn sửa, rà 44 frame vạch trái còn lại và hoàn thiện phần nhãn khác theo guideline. SHA-256 của bản sửa là `7df958f92a52bffb088ad657b69aff75385ed1ad235a120d0e7c3e020e94877c`. Phiếu 60 quan sát ở trên dẫn đến phiên bản trước khi sửa.

## Kiểm bản nháp clip 198

Đã xem chồng nhãn ở 8 frame đầu, giữa và cuối clip (0, 5, 10, 16, 24, 32, 40, 49) tại độ rộng 480 px. Có 11 quan sát theo frame và track trong `kiem_ban_nhap_clip_198.csv`. Hai chỗ cần sửa rõ nhất là đoạn ngang của track 1 ở frame 10 và cạnh trước của track 2 ở frame 49. Mẫu lấy từ XML nháp đã nội suy. SHA-256 là `2e93b46745b759e894f7d20278d074cd25812239fa68a6c69df67accc361471c`. Khi nhận XML cuối của Minh Triết, cần đối chiếu lại ID và hình học trước khi ghi vào phiếu QC 2.

Lệnh `session verify --submission` dừng ở đầu vào `data/pool.txt` vì tệp chưa có trong repo.


## Bổ sung nhãn và sửa bó vỉa

- Bản sửa clip 308 có 3 track, 117 nhãn theo frame và 58 cảnh báo tự động. Track 2 thêm vạch trắng đứt bên phải tại 17 frame có đoạn sơn được chọn bằng mắt. Các vị trí còn lại của vạch phải và phần nối giữa các đoạn sơn cần rà lại trên video. SHA-256 hiện tại là `1282e597e75d96d56489797a485e3df167caf2d8f845ac3eddce260e6470072e`.
- Bản sửa clip 198 lưu trong `264_clip_198_review_sua.xml`. Track 1 tại frame 10 và track 2 tại frame 49 được chỉnh theo chân bó vỉa đã quan sát. Hai bản XML cùng có 3 track và 64 nhãn theo frame.


## Slide 5 · QA bản review

- Cỡ mẫu review là 71 nhãn trên 2/7 clip, gồm 60 nhãn của clip 308 và 11 nhãn của clip 198.
- Có 8 nhãn trong mẫu đã được chỉnh sau khi xem lại video. Tỷ lệ 8/71 mô tả số nhãn được chỉnh trong mẫu review. Tỷ lệ lỗi trên các bản cuối chưa được đo.
- Bài học từ clip 308 là kiểm cả hướng lẫn đầu mút khi một vạch đứt đi qua mép ảnh. Ví dụ, tại frame 6, cần bám đoạn sơn còn thấy và nối theo cùng ranh làn.
- Kết quả Gold và quyết định cuối chờ 3 XML v1 độc lập của overlap và phiếu QC trên các XML cuối.
