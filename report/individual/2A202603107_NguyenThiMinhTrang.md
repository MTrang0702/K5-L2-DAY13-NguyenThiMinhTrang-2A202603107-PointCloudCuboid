# Báo cáo Day 13 — Nguyễn Thị Minh Trang, 2A202603107

## 1. Kết luận trước
- Mã số học viên: 2A202603107
- Task CVAT: D13-2A202603107
- 10 frame được phân công: s01f28, s01f53, s02f01, s02f16, s03f22, s03f54, s04f13, s04f57, s05f00, s05f34
- Môi trường thực hiện: Hệ điều hành Windows 11, trình duyệt Google Chrome, phiên bản CVAT 2.82.1 (cvat-sdk 2.83.0)
- MSSV bạn ngồi cạnh: 2A202603148

Tổng số lượng cuboid đã gán nhãn là 72 cuboid (vượt chỉ tiêu tối thiểu 50 cuboid theo rubric và đạt mức khuyến nghị 60–70 cuboid). Frame có ít cuboid nhất là s02f01 (5 cuboid) do phân đoạn này là cung đường thoáng, mật độ phương tiện thưa thớt trong phạm vi 50 m. Kết quả chạy tự kiểm bằng `selfcheck` ghi nhận 9/72 cuboid có cờ cảnh báo (chiếm 12.5%, các cảnh báo này không bị trừ điểm vì phản ánh đúng đặc tính kích thước xe thực tế như xe khách lớn width > 3.2 m, xe tải chuyên dụng có gầm cao, hoặc xe con ở xa bị thiếu điểm nóc). Bản thân tự tin nhất ở phần xác định hướng di chuyển (yaw) và độ tiếp xúc mặt đường của đáy hộp (z_bottom) nhờ việc liên tục đối chiếu trực giao Top/Side/Front và camera; phần còn cảm thấy thách thức nhất là ước lượng kích thước chính xác cho các phương tiện ở cự ly xa trên 45 m do chùm tia LiDAR bị thưa.

Cách dùng CVAT:
- Đổi góc nhìn: Dùng chuột trái xoay phối cảnh 3D (Perspective), chuột phải để kéo di chuyển mặt phẳng (Pan), con lăn chuột để zoom xa/gần, và dùng thanh công cụ góc nhìn để chuyển nhanh sang góc chiếu từ trên xuống (Top-down view / BEV).
- Vẽ và chỉnh một cuboid: Chọn công cụ Draw new cuboid dạng Shape (tuyệt đối không dùng Track), nháy đúp hoặc kéo chuột để tạo khối 3D; sau đó dùng 3 khung chiếu trực giao Top, Side, Front kết hợp các mốc điều khiển để co giãn chiều dài, rộng, cao ôm khít đám mây điểm.
- Bật mũi tên hướng và xem ảnh: Bật tùy chọn Cuboid orientation trong bảng thiết lập Appearance để hiển thị trục mũi tên định hướng đầu xe (+X của cuboid); đồng thời chạy lệnh `python scripts/lab.py preview` để xuất và đối chiếu trực quan cuboid chiếu lên 7 ảnh camera xung quanh xe.

## 2. Đọc frame (Bước 2)
Hai frame đọc kỹ. Ảnh minh họa: `t1-s01f28-3d.png`, `t1-s01f28-top.png`, `t1-s01f53-3d.png`, `t1-s01f53-top.png`.

| Frame | Phía trước xe ở cạnh nào của ảnh nhìn từ trên xuống; +x, +y chỉ về đâu | Mặt đường (phẳng/dốc; thấp hơn LiDAR ~ m) | Vật xa nhất đọc được (~ m) | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| s01f28 | Phía trước ở cạnh DƯỚI (-y); +x chỉ sang TRÁI, +y chỉ ra SAU (cạnh TRÊN ảnh) | Mặt đường phẳng, thấp hơn LiDAR khoảng 1.7 m (z ≈ -1.7 m) | ~42 m (xe con chạy phía trước) | Car, Truck (xe tải lớn trước đầu xe) | Xe con đỗ ven đường và xe chạy phía sau (cam05, cam08, cam09) | Rào chắn tôn công trình và tán cây ven đường xa > 45 m |
| s01f53 | Phía trước ở cạnh DƯỚI (-y); +x chỉ sang TRÁI, +y chỉ ra SAU (cạnh TRÊN ảnh) | Mặt đường phẳng, thấp hơn LiDAR khoảng 1.7 m (z ≈ -1.7 m) | ~46.2 m (xe con idx 3 ở xa, 41 điểm) | Car (xe con sedan, SUV) | Các xe con di chuyển cùng chiều phía sau bên phải và trái | Biển báo giao thông treo cao và cột đèn đường |

3 điều chỉ camera cho biết và 3 điều chỉ LiDAR cho biết:
- 3 điều chỉ camera cho biết:
  1. Màu sắc xe (trắng, đen, đỏ, xám), biển số xe, logo và chữ trên thân xe giúp phân biệt chính xác loại phương tiện (xe dịch vụ, xe gia đình hay xe tải vận chuyển).
  2. Trạng thái đèn tín hiệu giao thông (đèn hậu bật sáng khi phanh, đèn xi-nhan báo rẽ) và người ngồi bên trong xe qua kính lái.
  3. Kết cấu bề mặt 2D phẳng (vạch kẻ đường phân làn, vạch gờ giảm tốc, biển báo chỉ dẫn) vốn không tạo ra khối hình học 3D rõ nét trên đám mây điểm.
- 3 điều chỉ LiDAR cho biết:
  1. Khoảng cách vật lý 3D chính xác tuyệt đối (tính bằng mét) đến từng điểm bề mặt mà không bị méo quang học do phối cảnh ống kính camera.
  2. Kích thước hình học thực tế (Dài, Rộng, Cao) và tọa độ không gian (x, y, z) thực của vật thể hoàn toàn độc lập với góc quan sát.
  3. Khả năng phát hiện và đo đạc vật thể ổn định trong mọi điều kiện ánh sáng (quét ban đêm, trong bóng râm, không bị lóa bởi ánh đèn pha ngược chiều).

Tám frame lướt:

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
|---|---|---|
| s02f01 | Cạnh dưới (-y) | Cung đường thoáng, mật độ xe thưa chỉ có 5 xe trong phạm vi 50 m |
| s02f16 | Cạnh dưới (-y) | Có xe con gần ở cự ly rất sát (4.49 m, idx 4) với mật độ điểm dày đặc (2814 điểm) |
| s03f22 | Cạnh dưới (-y) | Xuất hiện nhóm 3 người đi bộ (Pedestrian) di chuyển bên lề đường phía sau bên phải |
| s03f54 | Cạnh dưới (-y) | Xuất hiện xe buýt lớn (Bus idx 6) ở cự ly 36.9 m với kích thước bề ngang rộng |
| s04f13 | Cạnh dưới (-y) | Cung đường hẹp, các phương tiện di chuyển nối đuôi nhau với khoảng cách đều |
| s04f57 | Cạnh dưới (-y) | Xe con idx 2 ở cự ly gần (10.3 m) phản xạ rất tốt với hơn 2100 điểm |
| s05f00 | Cạnh dưới (-y) | Xe con idx 7 ở cự ly 18.6 m có màu sơn tối và kính lái phản xạ kém, chỉ đo được 166 điểm |
| s05f34 | Cạnh dưới (-y) | Có xe con idx 3 ở cự ly xa nhất (56.87 m) vượt ngưỡng 50 m nhưng vẫn nhận diện rõ |

## 3. Ba cuboid có hướng dẫn (Bước 3)
Ảnh minh họa: `t2-a-car.png`, `t2-b-bus-truck.png`, `t2-c-ped-cyclist.png`.

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
|---|---|---|---|---|---|---|
| (a) xe con gần | s02f16, #4 | Car | Đúng (yaw = 92.0°, xe hướng sang phải theo chiều rẽ) | Đúng (z_bottom = -1.96 m, chạm sát mặt đường dốc nhẹ) | Đã kiểm đủ 3 view và ảnh camera cam06 | Đúng (l = 4.39 m, w = 2.12 m, h = 1.70 m chuẩn SUV/sedan Bảng 4.3) |
| (b) xe buýt hoặc xe tải | s01f28, #6 | Truck | Đúng (yaw = 89.3°, hướng theo chiều di chuyển) | Đúng (z_bottom = -2.07 m, tiếp xúc sát mặt đường) | Đã kiểm đủ 3 view và ảnh camera cam01 | Đúng (l = 5.79 m, w = 2.30 m, h = 2.46 m chuẩn xe tải nhẹ Bảng 4.3) |
| (c) người đi bộ hoặc xe hai bánh | s03f22, #7 | Pedestrian | Đúng (yaw = 262.8°, hướng theo chiều bước đi) | Đúng (z_bottom = -1.58 m, chân tiếp xúc sát lề đường) | Đã kiểm đủ 3 view và ảnh camera cam08 | Đúng (l = 0.86 m, w = 0.75 m, h = 1.88 m chuẩn người lớn Bảng 4.3) |

Vòng hiệu chuẩn:
Qua việc so sánh cuboid với các bạn trong lớp ở task hiệu chuẩn chung, ban đầu có sự chênh lệch nhỏ về chiều cao hộp (một số bạn kéo đáy cuboid xuống quá sâu dưới lòng đường hoặc kéo nóc hộp lên quá cao bao cả quầng tán xạ). Cả lớp đã thống nhất theo guideline: đáy cuboid phải chạm đúng mặt đường (z_bottom khoảng -1.7 m, sai số ±0.15 m), căn chỉnh 6 mặt ôm khít điểm vật thể thật và sử dụng ảnh camera để phân biệt chính xác đầu xe/đuôi xe nhằm xoay mũi tên yaw chuẩn xác.

Các vật bỏ qua vì không đủ cơ sở:
- Frame s03f22: Cụm khoảng 8 điểm rời rạc ở cự ly ~48 m lề đường bên trái nghi vấn là người đi bộ hoặc biển báo nhỏ, do quá ít điểm không thể nhận diện hình khối và ảnh camera bị che khuất nên đã bỏ qua theo loại nghi vấn LOW_VISIBILITY và UNCERTAIN_CLASS.
- Frame s05f34: Cụm điểm mờ ở cự ly ~62 m phía sau cũng được bỏ qua do vượt ngưỡng khoảng cách 50 m theo quy định của buổi lab (UNCERTAIN_SCOPE).

## 4. Bốn hiện tượng chất lượng (Bước 4)
Ảnh minh họa: `t4-1-bong-che.png`, `t4-2-thua-o-xa.png`, `t4-3-phan-xa-thap.png`, `t4-4-diem-la.png`.

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
|---|---|---|---|---|
| 1. Bóng che | s01f28 (sau xe tải #6) / `t4-1-bong-che.png` / Task cá nhân | Thân xe tải lớn hấp thụ và phản xạ toàn bộ xung laser, tia LiDAR không thể xuyên qua vỏ kim loại để quét vật thể phía sau | Xuất hiện một khoảng trống hình nón quạt hoàn toàn không có điểm LiDAR phía sau đuôi xe tải, trong khi hai bên lề đường vẫn có điểm dày | Vùng trống này là chưa quan sát được (không phải đường trống). Nếu có vật thể khác nằm một phần trong vùng này thì bật occluded = 1 và vẽ cuboid bao trọn cả phần bị che khuất theo suy luận |
| 2. Thưa ở xa | s01f53 (xe con #3, 46.2 m) / `t4-2-thua-o-xa.png` / Task cá nhân | Chùm tia laser có góc phân kỳ cố định; khoảng cách càng xa thì mật độ xung laser trên một mét vuông diện tích giảm tỷ lệ nghịch với bình phương khoảng cách | Xe ở cự ly 46.2 m chỉ còn nhận được 41 điểm rời rạc, chỉ tạo thành một vệt mỏng ở mép sườn xe thay vì nhận rõ cả khối xe | Nếu thấy được khoảng 15–20% thể tích hoặc suy luận được từ hướng đường và ảnh camera thì vẽ cuboid đủ kích thước chuẩn của xe con; nếu quá thưa dưới 15% thì bỏ qua, ghi LOW_VISIBILITY |
| 3. Phản xạ thấp / ít điểm bất thường | s05f00 (xe con #7, 18.6 m) / `t4-3-phan-xa-thap.png` / Task cá nhân | Bề mặt sơn xe màu tối sẫm hấp thụ nhiều quang năng laser, kết hợp với độ dốc của kính lái gây phản xạ gương đổi hướng tia, khiến cường độ xung dội về cảm biến rất yếu | Xe ở cự ly trung bình (18.6 m) nhưng chỉ có 166 điểm, toàn bộ phần nóc xe và kính lái hầu như không có điểm phản xạ (chiều cao đo được chỉ 0.84 m) | Không được ép cuboid theo đám mây điểm bị thiếu (khiến xe bị lùn bất thường); phải đối chiếu ảnh camera để xác nhận xe con và nới chiều cao cuboid lên khoảng 1.4–1.5 m theo Bảng 4.3 |
| 4. Điểm lạ | s02f35 / `t4-4-diem-la.png` / Task chung D13-HC485087 | Phản xạ đa đường (multipath reflection) khi tia laser chiếu vào vũng nước mặt đường hoặc bề mặt kim loại gương phản chiếu xuống đáy cống/hầm ngầm, hoặc lỗi giải mã thời gian bay của cảm biến | Cụm khoảng 46 điểm lơ lửng sâu bên dưới mặt đất ở tọa độ z ≈ -13.5 m (thấp hơn mặt đường xung quanh khoảng 11.8 m) ở cự ly khoảng 28–29 m phía sau bên trái | Đây là sai lệch quang học chắc chắn; tuyệt đối không được gán nhãn cụm điểm này thành bất kỳ vật thể nào, loại trừ hoàn toàn khỏi tập nhãn |

## 5. Số từ cuboid của tôi (Bước 5)
Lấy từ `submission/D13-2A202603107-bangA.csv` và `submission/D13-2A202603107-tukiem.csv`. Mặt đường khoảng -1.7 m: z đáy lệch hơn 0.3 m là lơ lửng hoặc chìm.

| Cuboid (frame, idx, class) | z | h | z đáy = z − h/2 | dist_m | r = √(x²+y²+z²) | yaw_deg | Nhận xét (lơ lửng / chìm / chạm đường) |
|---|---|---|---|---|---|---|---|
| s02f16 #4 Car | -1.111 m | 1.704 m | -1.963 m | 4.49 m | 4.62 m | 92.0° | Chạm đường (mặt đường dốc nhẹ về phía bên phải) |
| s01f28 #6 Truck | -0.839 m | 2.460 m | -2.069 m | 11.74 m | 11.74 m | 89.3° | Chạm đường (mặt đường thấp hơn LiDAR ~2.0 m tại vị trí xe tải) |
| s05f34 #3 Car | -0.808 m | 2.296 m | -1.956 m | 56.87 m | 56.87 m | 270.7° | Chạm đường ở cự ly xa (đáy xe tiếp xúc mặt đường phẳng) |

Nhận xét số liệu:
(a) Cuboid gần nhất và xa nhất:
- Cuboid gần nhất: s02f16 #4 Car, khoảng cách mặt phẳng dist_m = 4.49 m, khoảng cách không gian r = √(3.737² + (-2.485)² + (-1.111)²) = 4.62 m.
- Cuboid xa nhất: s05f34 #3 Car, khoảng cách mặt phẳng dist_m = 56.87 m, khoảng cách không gian r = √((-3.867)² + (-56.737)² + (-0.808)²) = 56.87 m.
(b) Kích thước l, w, h của một người đi bộ và một xe con so với Bảng 4.3:
- Người đi bộ s03f22 #7 Pedestrian: l = 0.86 m, w = 0.75 m, h = 1.88 m. Đối chiếu Bảng 4.3 (Người lớn: l trong khoảng 0.4–0.9 m, w trong khoảng 0.5–0.9 m, h trong khoảng 1.50–1.95 m): Cả ba chiều đều nằm hoàn toàn trong khoảng chuẩn.
- Xe con s02f16 #4 Car: l = 4.39 m, w = 2.12 m, h = 1.70 m. Đối chiếu Bảng 4.3: Chiều dài và chiều cao nằm chuẩn trong phân khúc SUV/minivan (l trong khoảng 4.4–5.3 m, h trong khoảng 1.65–2.10 m), chiều rộng w = 2.12 m nằm ở cận trên do cuboid bao trùm cả hai gương chiếu hậu chìa ra ngoài thân xe theo đúng hướng dẫn.
(c) yaw_deg của một xe cùng chiều phía trước và một xe ngược chiều:
- Xe cùng chiều phía trước s05f34 #3 Car có yaw = 270.7°, rất sát với góc lý thuyết 270.0° (hướng thẳng theo trục -y của xe thu thập).
- Xe đi ngang/ngược chiều s02f16 #4 Car có yaw = 92.0°, rất sát với góc chuẩn 90.0° (hướng theo trục +y / rẽ sang phải).

Mật độ theo khoảng cách (4 cuboid ở các dist_m khác nhau):

| Cuboid (frame, idx, class) | dist_m | Số điểm (points_in) |
|---|---|---|
| s02f16 #4 Car | 4.49 m | 2814 |
| s04f57 #2 Car | 10.32 m | 2137 |
| s02f16 #7 Car | 20.08 m | 279 |
| s02f01 #4 Car | 30.13 m | 136 |

Quy luật mật độ và so sánh với bài giảng:
Khi khoảng cách tăng gấp đôi (từ ~10 m lên ~20 m), số điểm trên thân xe giảm khoảng 7 đến 8 lần (từ 2137 điểm xuống còn 279 điểm), tuân theo quy luật suy giảm mật độ chùm tia phân kỳ hai chiều theo diện tích (1/d²). Xu hướng này hoàn toàn phù hợp với đường cong thực nghiệm ở slide bài giảng (xe con: khoảng 1968 điểm ở 0–10 m, 718 điểm ở 10–20 m, 214 điểm ở 20–30 m, 72 điểm ở 30–40 m, và dưới 30 điểm ở cự ly xa).

Phần tự kiểm (selfcheck):
- Hai cuboid đã sửa sau khi chạy `preview` và `selfcheck`:
  1. s03f22 #1 Car: Ban đầu đáy hộp bị kéo hơi sâu xuống lòng đường (z_bottom < -2.1 m), đã nâng đáy lên z_bottom = -2.09 m khớp sát độ dốc mặt đường.
  2. s01f28 #6 Truck: Ban đầu mũi tên yaw bị lệch góc khoảng 10° so với trục thân xe tải, đã xoay lại chuẩn 89.3° song song với thân xe trên view Top.
- Những cảnh báo giữ nguyên: Giữ nguyên 9 cảnh báo có chủ đích, gồm s03f54 #6 Bus có width = 3.43 m do là dòng xe buýt lớn có bậc lên xuống và gương lớn; s05f34 #8 Truck có đáy cao hơn mặt đường 0.71 m do là xe tải chuyên dụng gầm cao; và s01f53 #3 Car, s05f00 #7 Car bị cờ chiều cao do xe ở xa hoặc tối màu bị thiếu điểm nóc.

Đổi kiểm:
MSSV người đã kiểm chéo với tôi: 2A202603148. Hai con số đối chiếu là tổng số cuboid trong bảng A (72 cuboid) và số cuboid bị cảnh báo trong phiếu tự kiểm (9 cuboid). Cả hai số liệu đối chiếu đều trùng khớp hoàn toàn giữa bảng A và file CSV của bài nộp.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc
Ý nghĩa nhãn từ góc độ mô hình tự hành:
1. Nhãn 3D bắt buộc phải đo bằng mét trong không gian thực thay vì pixel 2D trên ảnh camera vì hệ thống điều khiển tự hành cần khoảng cách vật lý thực tế chính xác tuyệt đối để tính toán thời gian phản ứng, khoảng cách phanh an toàn (Time-to-Collision) và lập quỹ đạo chuyển động tránh va chạm trong không gian 3D.
2. Vật thể ở xa bị thưa điểm cần có quy tắc gán riêng (như ước lượng kích thước chuẩn theo dòng xe và hướng đường) vì nếu chỉ đóng hộp vừa khít các điểm thưa đo được thì mô hình AI sẽ học sai kích thước thực tế của xe (nghĩ rằng xe bị ngắn hoặc lùn đi), dẫn đến tính toán sai biên giới hạn an toàn khi lập kế hoạch đường đi.

Dùng AI: Không dùng.

Điều còn chưa chắc:
Một số xe ở rìa cự ly 45–50 m trong các frame s04f57 và s05f34 có số lượng điểm dưới 50 điểm và ảnh camera ở góc quạt biên bị mờ, việc xác định chính xác mép đuôi xe phụ thuộc một phần vào giả định kích thước dòng xe sedan/SUV tiêu chuẩn.
