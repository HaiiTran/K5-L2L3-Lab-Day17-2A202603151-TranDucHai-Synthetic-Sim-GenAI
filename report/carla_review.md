# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bus nằm ngang nhưng đầu xe đang bay lên khỏi mặt đường, người băng qua phía trước; trời tối, mặt đường có vài điểm bóng nước mưa. Chỉ có 1 người đi bộ
- Nhận xét nhãn: Box và mask vẽ sát vật, vẽ đủ nhãn cho các vật có trong ảnh.
- Cần cải thiện kịch bản: Thêm rõ mưa, mặt đường ướt/phản chiếu, tạo thêm người ló ra sau bus.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Bus chắn ngang nhưng đầu xe bị cây chồng hình, trông như xuyên vào cây; đường khô.
- Nhận xét nhãn: box và mask ôm sát vật, trường hợp bị chồng hình cũng không bị vẽ nhầm mask vào cây.
- Cần cải thiện kịch bản: Thêm bóng phản chiếu do mưa trên mặt đường ướt. Bổ sung thêm người đi bộ và thêm xe.
## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Trời tối, đường khô, không có xe con.
- Nhận xét nhãn: box ôm sát và mask vẽ đúng vật.
- Cần cải thiện kịch bản: Thêm bóng phản chiếu trên mặt đường ướt, tạo thêm người trên nền và bổ sung xe con.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Trời tối, đường khô, xe bus nằm ngang đường, đuôi xe chèn lên trên đảo nổi ở giữa; có xe con đỏ phía sau; không mưa rõ.
- Nhận xét nhãn: box ôm sát và mask vẽ đúng vật cần vẽ.
- Cần cải thiện kịch bản: Thêm bóng phản chiếu trên mặt đường ướt, tạo thêm người trên nền và bổ sung xe con. Chỉnh lại đuôi xe xuống lòng đường.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Bus chiếm gần hết ảnh, người phía trước; xe đỏ chỉ lộ một dải nhỏ; đường khô.
- Nhận xét nhãn: box và mask ôm sát người đi bộ và xe bus, xác định đúng khi không vẽ xe đỏ phía xa không đủ yếu tố xác nhận để vẽ. Gán nhầm nhãn của car vì bóng xe của bus.
- Cần cải thiện kịch bản: Thêm bóng phản chiếu trên mặt đường ướt, tạo thêm người trên nền và bổ sung xe con.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Bus giữa đường, người cắt ngang; hậu cảnh trống, khô.
- Nhận xét nhãn: box và mask ôm sát người đi bộ và xe bus.
- Cần cải thiện kịch bản: Thêm mưa, mặt đường ướt/phản chiếu, tạo người ló ra sau bus và bổ sung xe con.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Giao lộ có bus, người và xe con ở mép trái/gần bus; không mưa rõ, có xe bus vẽ nằm quá sát xe bus.
- Nhận xét nhãn: box và mask ôm sát người đi bộ và xe con/bus, có vẽ cả xe con qua góc dưới gầm xe bus.
- Cần cải thiện kịch bản: Thêm mưa, mặt đường ướt/phản chiếu, tạo người ló ra sau bus và bổ sung người đi bộ.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Xe ơ dưới đường hầm, chắn ngang toàn bộ phần đường; tối, mặt đường bóng nước dù đang ở trong hầm.
- Nhận xét nhãn: Nhãn các vật chính nhìn thấy cơ bản khớp; phần gầm xe bus đang bị vẽ nhầm 1 nhãn car.
- Cần cải thiện kịch bản: Chỉnh góc độ nằm ngang của xe bus, bổ sung xe con.
## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Bus nằm ngang, người phía trước; cảnh sáng trời tối, đường hơi phản chiếu bóng nước.
- Nhận xét nhãn: box và mask ôm sát người đi bộ và xe bus.
- Cần cải thiện kịch bản: Thêm mưa, mặt đường ướt/phản chiếu, bổ sung xe con và người đi bộ bên đường.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Bus ở giao lộ cong, đầu xe nằm trên vỉa hè, người sát bánh trước; nền cây tối, ít che khuất.
- Nhận xét nhãn: box và mask ôm sát các vật cần gán nhãn có thể nhìn thấy được.
- Cần cải thiện kịch bản: Thêm mưa, mặt đường ướt/phản chiếu, tạo người trên vỉa hè và bổ sung xe con.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Bus giữa phố, người băng qua; trời tối và đường khô.
- Nhận xét nhãn: Box và mask ôm sát xe và người đi bộ.
- Cần cải thiện kịch bản: Thêm mưa rõ, mặt đường ướt/phản chiếu; đặt bus cách 10–12 m ở góc dashcam, tạo mức người ló ra sau bus và bổ sung xe con để gán nhãn.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Bus gần camera, người phía trước; nhà phố hai bên, đường khô.
- Nhận xét nhãn: Nhãn có box cho bus và người đi bộ. Nhãn khớp.
- Cần cải thiện kịch bản: Thêm mưa, mặt đường ướt; đặt bus cách 10–12m, bổ sung xe con/người nền đủ lớn để gán nhãn.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: có người trước bus và xe nền nhỏ; không mưa.
- Nhận xét nhãn: Nhãn các vật chính nhìn thấy cơ bản khớp; vật nhỏ và ở xa như xe con vẫn giữ làm ca che khuất.
- Cần cải thiện kịch bản: Thêm mưa, bổ sung xe con/người nền đủ lớn để gán nhãn.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Bus, người và xe con đỏ rõ; trời tối nhưng khô.
- Nhận xét nhãn: Nhãn các vật chính nhìn thấy cơ bản khớp.
- Cần cải thiện kịch bản: Thêm mưa rõ, mặt đường ướt/phản chiếu; đặt bus cách 10–12 m ở góc dashcam, tạo nhiều mức người ló ra sau bus và bổ sung xe con/người nền đủ lớn để gán nhãn.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Bus chắn ngang, bánh sau của xe chồng hình lên đảo nổi; trời tối, đường khô và cảnh khá trống.
- Nhận xét nhãn: Box và mask ôm sát bus và người đi bộ; không có xe con nhìn thấy rõ.
- Cần cải thiện kịch bản: Thêm mưa và mặt đường phản chiếu; bổ sung xe con và người đi bộ ở nền.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có hai người: một người cạnh đầu bus, người còn lại đứng xa bên phải trên vỉa hè; đường khô.
- Nhận xét nhãn: Box và mask vẽ đủ hai người cùng bus, các nhãn ôm sát vật thể.
- Cần cải thiện kịch bản: Thêm mưa và xe con; tạo thêm người bị bus che khuất một phần.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Người đi bộ ở sát xe bus, đường khô.
- Nhận xét nhãn: Box và mask bus cùng người sát vật; cần giữ ranh giới người riêng với mask bus tại vùng chồng lấp.
- Cần cải thiện kịch bản: Thêm phản chiếu mưa trên đường và bổ sung xe con.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Bus nằm ngang; trời tối, không thấy mưa, đường khô.
- Nhận xét nhãn: Box và mask ôm sát bus và người.
- Cần cải thiện kịch bản: Thêm mưa và xe con ở nền; đặt người ở nhiều vị trí trên vỉa hè.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Người đi bộ nhỏ, mặt đường có bóng mặt nước.
- Nhận xét nhãn: Box/mask khớp bus và người và ôm sát.
- Cần cải thiện kịch bản: Tạo thêm người ở xa và che khuất sau bus; bổ sung mưa, xe con.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh tối có đèn đường; đường khô, không thấy xe con.
- Nhận xét nhãn: Box và mask vẽ đúng bus, người đi bộ.
- Cần cải thiện kịch bản: Thêm mưa và phản chiếu đèn trên đường; bổ sung xe con phía trước và người khuất sau bus.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Có xe con ở bên trái che khuất đuôi xe bus; bus và người đi bộ nằm giữa đường, ánh sáng tối.
- Nhận xét nhãn: Box/mask đúng với bus, người và xe con nhìn rõ; một nhãn car rất nhỏ ở nền chỉ vài pixel, cần loại bỏ.
- Cần cải thiện kịch bản: Thêm mưa trong bối cảnh dưới cầu; loại bỏ nhãn vài pixel và tạo thêm người trên nền.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Bus nằm ngang giữa phố, che khuất bởi trụ đường, mặt đường.
- Nhận xét nhãn: Box và mask ôm sát bus và người; bus bị che một phần nhưng nhãn vẫn theo phần nhìn thấy.
- Cần cải thiện kịch bản: Thêm mưa và xe con, tạo thêm biến thể bus/người ở các vị trí khác nhau.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đầu xe bus nằm trên vỉa hè, đặt sát tường nhà, người ở phía trước; ảnh tối, đường không có phản chiếu mưa rõ.
- Nhận xét nhãn: Box/mask đúng vật thể chính; cần kiểm tra phần bus bị cột che và ranh giới người trong vùng tối.
- Cần cải thiện kịch bản: thêm mưa và các mức che khuất khác nhau, thêm xe con.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bus chồng hình, nằm vào giữa cột trụ; người ở phía trước và mặt đường khô.
- Nhận xét nhãn: Box/mask ôm bus và người
- Cần cải thiện kịch bản: Thêm xe con ở vị trí bị khuất hoặc nhìn rõ.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Bus ngang đường; một người ở trước xe, trời tối và đường khô.
- Nhận xét nhãn: Nhãn bus, người gần và xe con nhìn thấy được; có box nhỏ vẽ pixel bé, cần loại bỏ vì không có đủ bằng chứng xác nhận.
- Cần cải thiện kịch bản: Rà lại nhãn car nền; thêm mưa và mặt phản chiếu nước mưa rõ hơn, thêm lượng người.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Trời tối, người đứng cạnh xe trong vùng bóng; hình ảnh đủ sáng, có xe con ở đằng xa.
- Nhận xét nhãn: Box/mask có cho bus, người và xe con nhỏ; xe con chỉ vài pixel và ở rất xa nên không hữu ích, cần lọc.
- Cần cải thiện kịch bản: Thêm người đi bộ và xe con ở gần.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Bus chồng hình, dính vào trong tường, có người ở ở cuối xe bus, thiếu sáng nhận diện người; đường ướt.
- Nhận xét nhãn: Box và mask gán đủ cho người và bus, các vật chính nhìn thấy đều có nhãn.
- Cần cải thiện kịch bản: Thêm mưa, xe con và thêm tình huống một người bị bus che khuất.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Bus ngang phố, một người đi bộ ở phía trước; nhà cao và đèn sáng ở nền, không thấy mưa.
- Nhận xét nhãn: Box/mask ôm sát bus và người đi bộ; không có xe con nhìn thấy rõ.
- Cần cải thiện kịch bản: Thêm mưa và phản chiếu mặt đường; bổ sung xe con, người ở lề đường.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Bus quay đầu vào cột đèn đường, trời tối, vùng sáng ổn, đường khô.
- Nhận xét nhãn: Box/mask ôm bus và người.
- Cần cải thiện kịch bản: Thêm mưa và xe con đủ rõ; tạo thêm người ló ra sau bus và xe con bị bus che khuất.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Bus ngang đường, người băng qua; cảnh tối và đường khô, vùng sáng vừa phải.
- Nhận xét nhãn: Box, mask cho xe bus và người ôm sát vật. Có box xe con ở dưới gầm xe cần 
- Cần cải thiện kịch bản: Thêm mưa và xe con đủ rõ; tạo thêm người đi bộ ven đường và xe con bị bus che khuất.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) mưa và mặt đường ướt chưa thể hiện rõ ở phần lớn ảnh; (2) chưa tạo đủ người bị che khuất bởi bus; (3) thiếu xe con và người đi bộ ở nền, một số vật thể nền quá nhỏ.
- Tình huống còn thiếu: người vừa ló ra sau bus với nhiều mức che khuất; người đi bộ ở lề và trên vạch qua đường; xe con trong vùng nhìn; mưa đêm có phản chiếu rõ trên mặt đường.
- Đề xuất kịch bản cho lần chạy sau: giữ bối cảnh Town03 và kiểm tra lại đầu ra để mưa, đường ướt đúng yêu cầu, tạo thêm frame người ló ra sau xe, bổ sung xe con và người đi bộ ở nền.
