# QA nhóm 264 · kiểm bản làm việc

Đã chồng 2 track của `264_clip_308_huuthinh.xml` lên video tương ứng, xem ở độ rộng 480 px. Mẫu gồm 60 nhãn khác nhau trong 30 frame (0–9, 20–29 và 40–49). SHA-256 của XML là `32ceb266ec645be08caf78316b68541935bdbefc01083ea9d6a5bffe81877cbe`.

- Track 0 có 30 quan sát về đường bó vỉa bên trái. Cần xem ở độ phân giải gốc để đo sai lệch theo pixel.
- Track 1 có 30 quan sát. Ở frame 6 nét đỏ rơi sát ca-pô. Ở các frame 8, 43, 45, 47 và 49 cần rà đầu mút. Khi sửa, đối chiếu R-TRK-01 cho phần nối các đoạn sơn cùng ranh làn.
- Mẫu chỉ phủ 1/7 clip. Người kiểm cũng đã tạo bản nháp này. Phiếu theo từng nhãn nằm ở `kiem_bang_mat_60_nhan.csv`.

## Clip 198

`264_clip_198_review.xml` có 3 track bó vỉa do trợ lý chọn điểm trên video và nội suy tuyến tính giữa các frame mốc. Đây là bản làm việc để đối chiếu với export của người phụ trách. Các vùng drivable và vạch làn còn cần gán và kiểm tra.

## Trạng thái bàn giao

Chưa đủ 3 export v1 có nguồn độc lập của clip 086 và chưa có team-gold đã phân xử. Chưa tính điểm Gold, tỷ lệ lỗi toàn nhóm hay quyết định phát hành. Cần kiểm chéo trên XML cuối của từng clip.
