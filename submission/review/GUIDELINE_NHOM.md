# Gán nhãn đường phố trong CVAT

Road v2.0 · Guideline v0 đề xuất · K5 L2 · Nhóm 5 người

## Phạm vi cho cả hai vòng

Đã xem frame 0, 24, 49 của clip_164 và clip_406. Bốn lớp dưới đây bao phủ các tình huống thấy trong mẫu. Trước khi chốt v0, nhóm đối chiếu thêm 5 clip còn lại, ưu tiên clip overlap. Chỉ gán phần tử đường thuộc phạm vi đã chốt.

| Lớp và hình | Cách gán và thuộc tính | Mốc đối chiếu |
|---|---|---|
| lane · polyline | Bám tim vạch sơn. position = L1/R1 (gần làn xe mình nhất bên trái/phải), L2/R2 (vạch kế tiếp), other. style = solid/dashed, color = white/yellow/other, kind = single/double. | clip_164 f49 có vạch vàng đứt. |
| road_curb · polyline | Bám chân bó vỉa nơi lòng đường tiếp giáp vỉa hè. Dừng nét ở điểm cuối còn thấy rõ. Không có thuộc tính. | clip_164 f0 có bó vỉa bên phải. |
| drivable · polygon | Khoanh phần mặt đường nhìn thấy. area_type = direct cho vùng xe đang đi; alternative cho vùng đường liền kề xe có thể đi vào. Loại vỉa hè và phần bị vật cản che khỏi vùng vẽ. | clip_406 f24 có mặt đường hai bên xe tải. |
| traffic_light · rectangle | Mỗi cụm đèn một hộp sát thân. type = vehicle/pedestrian/beacon. color = red/yellow/green/off/unknown. | clip_164 f0 có cụm đèn xanh phía trên đường. |

## Năm quy tắc khi dùng Track mode

1. **R-TRK-01 · Giữ ID.** Một phần tử nhìn thấy liên tục dùng một track. Với vạch đứt, nối theo tim các đoạn sơn cùng ranh làn. Đối chiếu vạch vàng ở clip_164 f49; tách ID theo từng nét đứt là sai.
2. **R-TRK-02 · Xử lý che khuất.** Còn nhận diện được thì giữ ID, bật Occluded và bám phần có bằng chứng. Khi khuất hoàn toàn, đặt Outside tại frame đầu mất dấu; nối lại ID nếu nhận diện chắc chắn. Ở clip_406 f24, chỉ vẽ mặt đường nhìn thấy quanh xe tải.
3. **R-TRK-03 · Kết thúc.** Khi phần tử ra khỏi ảnh, đặt Outside ở frame đầu tiên nó biến mất. Rà cặp frame cuối còn thấy / đầu mất dấu. Nếu vẫn còn ở f49, giữ nhãn đến hết f49.
4. **R-TRK-04 · Bắt đầu.** Tạo track ở frame đầu nhận diện được một phần tử mới. Ở clip_164 f0, đèn đã xuất hiện nên bắt đầu tại f0. Với một đèn khác đi vào sau đó, tạo ID mới ngay khi nhận diện được.
5. **R-LIGHT-01 · Đổi màu đèn.** Giữ ID và type; đặt keyframe color ở frame đầu thấy màu mới. Dùng unknown khi thấy cụm nhưng không đọc được màu; off khi xác định được đèn tắt. Mốc đối chiếu màu green là clip_164 f0.

## Gán thử và xử lý ca chưa rõ

Cả nhóm gán thử clip_164 f0, f49 và clip_406 f24. Đối chiếu đèn với bảng hiệu, vạch sơn với vết vá và ranh vùng đi được cạnh xe tải. Ghi bất đồng thực tế vào edge_cases.csv theo clip, frame và Rule ID. Sau khi chốt v0, mọi sửa đổi cần CR được duyệt và ghi vào changelog trước khi áp dụng v1.

Nguồn quy ước lớp và thuộc tính: svmlab/taxonomy.py · Road v2.0. Năm quy tắc thao tác là đề xuất để nhóm thử và chốt.
