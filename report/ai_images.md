# Ảnh sinh bằng AI

- Model / công cụ: GPT-6
- Prompt (ghi các prompt đã dùng):
```
G1 — Trẻ em xuất hiện sau xe buýt
Tạo một ảnh giả lập tổng hợp, phong cách ảnh dashcam, khung ngang 16:9, nhìn qua kính chắn gió từ trong một ô tô đang dừng ở đường dân cư Việt Nam ban ngày. Một xe buýt đang đỗ bên trái đường. Một trẻ em, thấy toàn thân rõ ràng, vừa bước ra từ phía trước xe buýt vào lòng đường. Giữ trẻ em tách biệt rõ khỏi thân xe buýt để có thể gán nhãn riêng. Có một vài ô tô nhỏ ở xa. Tỷ lệ cơ thể và xe hợp lý, phối cảnh đường phố tự nhiên. Không xe máy, không xe đạp, không chữ, không logo, không khung ghép, không chú thích.

G2 — Người băng qua đường trong đêm mưa
Tạo một ảnh giả lập tổng hợp, phong cách ảnh dashcam, khung ngang 16:9, nhìn từ trong ô tô trên đường phố Việt Nam ban đêm. Trời đang mưa; mặt đường ướt phản chiếu ánh đèn đường và đèn xe. Một người trưởng thành, thấy toàn thân, đang đi bộ băng qua đường từ trái sang phải. Có một xe buýt dừng sát lề và một ô tô ở phía trước. Các vật thể phải tách biệt, nhìn rõ và có tỷ lệ thực tế. Không xe máy, không xe đạp, không chữ, không logo, không khung ghép, không chú thích.

G3 — Ngõ hẹp ban ngày
Tạo một ảnh giả lập tổng hợp, phong cách ảnh dashcam, khung ngang 16:9, nhìn qua kính chắn gió khi ô tô đi chậm trong một ngõ dân cư Việt Nam ban ngày. Nhà thấp tầng nằm sát hai bên ngõ. Có hai người đi bộ ở sát lề và hai ô tô con đang đỗ. Mỗi người và mỗi xe phải có hình dáng đầy đủ, không dính vào vật thể khác, đủ rõ để gán nhãn. Phối cảnh ngõ thẳng, ánh sáng tự nhiên. Không xe máy, không xe đạp, không chữ, không logo, không khung ghép, không chú thích.

G4 — Đường có sương mù
Tạo một ảnh giả lập tổng hợp, phong cách ảnh dashcam, khung ngang 16:9, nhìn từ trong ô tô trên đường hai làn ở Việt Nam vào buổi sáng có sương mù nhẹ. Vẫn nhìn thấy mép đường. Có một xe buýt ở phía trước, một ô tô ở xa và một người đi bộ thấy toàn thân đang đứng an toàn bên lề. Sương không được che khuất các vật thể chính; giữ xe và người tách biệt, dễ nhận diện. Không xe máy, không xe đạp, không chữ, không logo, không khung ghép, không chú thích.

G5 — Giao thông giờ tan tầm
Tạo một ảnh giả lập tổng hợp, phong cách ảnh dashcam, khung ngang 16:9, nhìn từ trong ô tô trên đường phố Việt Nam vào giờ tan tầm. Giao thông đông vừa phải: một xe buýt, một số ô tô con riêng biệt và vài người đi bộ trên vỉa hè. Giữ khoảng trống giữa các xe để đường viền từng phương tiện nhìn rõ; không để giao thông dồn thành một khối hoặc người bị biến dạng. Ánh sáng ban ngày, phối cảnh đường phố tự nhiên. Không xe máy, không xe đạp, không chữ, không logo, không khung ghép, không chú thích.
```
- Số ảnh sinh ra: 25            Số ảnh giữ lại: 23
- Lỗi thường gặp ở ảnh AI: mất nét, mất cạnh, không vẽ rõ biển báo, hình ảnh không được chân thực và tự nhiên
- So với ảnh CARLA, ảnh AI hơn gì và kém gì: ảnh AI có bối cảnh đa dạng hơn, bám sát được vào bối cảnh việt nam hơn ảnh CARLA. Ảnh AI tuy chân thực và tự nhiên hơn nhưng nét vật thể như nét người đi bộ vẫn không được rõ nét và chi tiết, có cảm giác bất hợp lý ở khung chân hay tay của người.
