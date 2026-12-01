# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời chập tối/âm u, sáng hơn phần lớn frame còn lại. Bus Fuso nằm gần như ngang chắn làn, người đi bộ (vis 1.0) ở phía trước đuôi bus. Mặt đường xám chỉ hơi bóng, gần như không thấy vệt mưa — đúng ra là "đêm mưa" theo S-01 nhưng ở đây giống chiều âm u. Dù nhãn khai 16 vật, trong ảnh chỉ thấy đúng bus + 1 người.
- Nhận xét nhãn: Box bus [224,73,579,242] và người [528,208,42,128] đều sát, mask khớp. 14/16 vật (11 car, 3 person) có `bbox_xywh: null` (visibility 0) = bị bus hoặc khung hình che hoàn toàn nên không box được — hợp lý, nhưng cho thấy mật độ khai báo gần như không vào ảnh. Không thấy vật nào nhìn được mà thiếu box.
- Cần cải thiện kịch bản: Xoay bus chếch ~30–45° thay vì ngang hẳn để phần sau bus lộ một nửa xe/người → tạo ca "khuất một phần" thật, thay cho việc che 100% thành null.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Tối hơn, giống đêm, có đèn đường; một tán cây bên trái che một phần đầu bus. Người đứng bên phải, phía sau/ngang đuôi bus chứ không hẳn "băng qua trước bus" như S-01. Mặt đường tối, bóng nhẹ, mưa vẫn không rõ hạt. Khai 41 vật nhưng chỉ thấy bus + 1 người.
- Nhận xét nhãn: Bus [96,52,659,271] visibility tụt còn 0.94 do cây che, box vẫn bao đúng phần thấy; người [620,207,48,145] vis 1.0 sát. 39/41 vật null (29 car, 10 person) — nhiều bất thường, gần như toàn bộ "mật độ" nằm ngoài khung hoặc bị che hẳn. Mask bus bị tán cây cắt, khớp thực tế.
- Cần cải thiện kịch bản: Giảm trần xe từ 40 xuống ~15–20 cho sát số thật vào khung, và đưa người vào vùng trước bus (không nép sau đuôi) để đúng ý "người băng trước bus".

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Đêm rõ, đèn đường sáng hai bên, tối hơn ảnh 01. Bus nằm ngang giữa khung, người đi bộ nhỏ ở phía trước thân bus — đúng kiểu băng trước bus. Đường tối, hơi bóng nước; không thấy hạt mưa. Cảnh sạch, chỉ bus + 1 người.
- Nhận xét nhãn: Chỉ 7 vật, 5 car null. Bus [133,75,569,240] vis 0.99 và người [394,210,40,120] vis 1.0 đều sát, mask ôm đúng. Người tuy nhỏ (40×120) nhưng rõ nét nên GIỮ, không nên lọc. Không thấy vật nào thấy được mà thiếu box.
- Cần cải thiện kịch bản: Góc và nền gần trùng ảnh 01/06 (cùng bus ngang, cùng kiểu nhà) → đổi seed hoặc đoạn đường khác trong Town03 để lô bớt lặp.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đêm, có đèn đường. Bus ngang, người ở phía trước bên trái thân bus. Khác các frame trước: có thêm 1 ô tô nhỏ ở mép phải xa thấy được. Mặt đường tối bóng; mưa vẫn mờ. Khai 37 vật, thực thấy 3 (bus, người, xe xa).
- Nhận xét nhãn: 3 box đều khớp. Xe id16 [774,227,129,39] cao 39px, vis 1.0 → đủ lớn, GIỮ làm ca xe ở xa; nếu gán tay dễ bỏ sót nên nhãn tự sinh bắt được là điểm tốt. Bus vis 0.93, người vis 1.0. 34/37 vật null.
- Cần cải thiện kịch bản: Tăng số xe THỰC trong tầm nhìn camera (đặt vài xe trên làn phía trước) thay vì spawn rải khắp map rồi bị bus/nhà che hết thành null.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đêm; bus rất to và gần, chiếm gần nửa trái khung (box [20,25,713,316]); người đi bộ ngay phía trước thân bus. Bên phải có một khối tối mờ, khó xác định (nhãn không ghi xe thấy được ở đó). Đường bóng nhẹ, mưa mờ. 12 vật khai, thực thấy bus + người + một mẩu xe.
- Nhận xét nhãn: Box bus và người sát, mask ôm. Car id4 [444,295,77,5] cao chỉ 5px, visibility 0.01 — mẩu xe ló cạnh bus; dưới ngưỡng ~20×20px và gần như vô nghĩa → NÊN LỌC nếu phải quyết tay. 9 vật còn lại để null do bị che/ngoài khung, không có vật thấy-được bị bỏ nhãn.
- Cần cải thiện kịch bản: Giữ bus đúng khoảng 10–12 m như S-01 thay vì để bus áp sát che gần hết khung và ép xe khác xuống còn vài pixel.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đêm, đèn đường. Bus ngang giữa khung, người đi bộ ở phía trước bên phải thân bus. Mép phải chỉ là ánh đèn/nền sáng màu xanh, không phải xe. Đường tối bóng nhẹ, mưa mờ. Chỉ thấy bus + 1 người.
- Nhận xét nhãn: Box bus [180,69,628,255] và người [560,208,44,138] đều sát, mask ôm. 8 car và 2 person để null (visibility 0) do bị che hoặc ngoài khung — đã kiểm ảnh gốc, không có vật thấy-được nào bị bỏ nhãn.
- Cần cải thiện kịch bản: Lại là bố cục bus ngang + 1 người giữa; thêm mật độ thật trong khung và đổi góc/đoạn đường để bớt lặp.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đêm, dãy nhà ánh đỏ bên phải, có vạch sang đường; người băng trên vạch ngay trước bus — đúng tinh thần S-01. Thêm 1 ô tô sẫm màu lấn vào từ mép trái. Đường bóng nhẹ, mưa mờ. Đây là một trong số ít frame có nhiều hơn 2 vật thấy được.
- Nhận xét nhãn: Bus [265,88,554,228] và người [500,211,38,119] sát. Car id12 [0,233,207,71] vis 0.94 ở mép trái rõ ràng → GIỮ. Car id7 [428,283,82,18] cao chỉ 18px, vis 0.18, nằm dưới ngưỡng ~20×20 → nên LỌC hoặc bật occluded, giữ thì phải ghi là ca khó. 10 vật null còn lại.
- Cần cải thiện kịch bản: Đây là bố cục tốt (có vạch + xe cắt mép); nên nhân thêm loại frame này. Đổi khoảng cách/hướng ô tô mép trái để không luôn bị cắt nửa.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trông như trong hầm/nhà để xe có mái che và tường gạch trắng, KHÔNG phải đường phố đêm mưa — sai bối cảnh S-01 rõ rệt. Trong hầm thì mưa/đèn trời/sương đều vô nghĩa. Bus đỗ ngang, người ở bên trái đầu bus.
- Nhận xét nhãn: Bus [190,68,606,260] và người [272,208,49,138] sát, vis cao. Car id2 [240,286,38,9] cao 9px, vis 0.03 → LỌC. 18 vật null. Nhãn thì đúng, nhưng bản thân ảnh không dùng được cho mục tiêu "đêm mưa ngoài đường".
- Cần cải thiện kịch bản: Chặn điểm spawn trong hầm/parking của Town03, ép camera chỉ ở đoạn ngoài trời; thêm bước lọc bỏ frame không có bầu trời để tránh ảnh phi thực tế này.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đêm ngoài trời, dãy nhà/khối bê tông bên phải; bus ngang, người băng phía trước thân bus. Đường tối hơi bóng nước, không thấy hạt mưa. Chỉ bus + 1 người thấy được.
- Nhận xét nhãn: Bus [107,52,614,275] vis 0.99 và người [506,209,43,133] vis 1.0, box sát, mask ôm. 6 vật null (2 car, 4 person). Không thấy vật nào nhìn được mà thiếu box.
- Cần cải thiện kịch bản: Tăng tương phản mưa (hạt mưa rơi, splash, phản chiếu đèn trên đường ướt) để thật sự đạt "đêm mưa" thay vì chỉ tối; thêm phương tiện thật trong tầm nhìn.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Chập tối, bãi đất/cỏ và đèn đường bên phải, bus nằm ngang, người phía trước thân bus. Mật độ rất thấp — chỉ 5 vật khai, thực thấy 2. Mưa không rõ, trời còn chút sáng.
- Nhận xét nhãn: Bus [122,67,604,255] vis 0.98 và người [318,210,45,129] vis 1.0 sát. Chỉ 3 vật null (1 car, 2 person). Nhãn sạch, không thiếu.
- Cần cải thiện kịch bản: Cảnh quá vắng so với "tối đa 40 xe/20 người"; hoặc tăng mật độ thật trong khung, hoặc hạ trần khai báo cho khớp. Nền bãi trống nên đổi sang đoạn phố có nhà/mặt tiền.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Chiều tối, đường hơi cong có cây hai bên, bus ngang, người phía trước thân bus. Cảnh vắng, trời còn sáng nhẹ ở chân trời; mưa không rõ. Giống cảnh ngoại ô hơn là phố đêm.
- Nhận xét nhãn: Chỉ 3 vật; bus [157,78,544,239] vis 0.99 và người [479,212,38,115] vis 1.0 đều sát, mask ôm. 1 car null duy nhất. Nhãn sạch.
- Cần cải thiện kịch bản: Mật độ gần như trống và nền ngoại ô lệch khỏi ý "phố đông đêm mưa"; dời sang đoạn phố đông hơn của Town03 và thêm xe/người trong khung.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đêm, nhà cao có cửa sổ sáng bên phải; bus to và gần (chiếm gần nửa khung), người phía trước bên trái thân bus. Khai tới 36 vật nhưng chỉ thấy bus + người. Đường bóng, mưa mờ.
- Nhận xét nhãn: Bus [46,32,680,302] vis 0.98 và người [242,204,52,146] vis 1.0 sát. 34/36 vật null (21 car, 13 person) — cực nhiều vật bị che hẳn, mật độ khai báo gần như không vào ảnh.
- Cần cải thiện kịch bản: Lùi bus ra 10–12 m để lộ phần đường phía sau; đặt bớt xe/người trên làn trước mặt để một phần số null trở thành vật thấy được, có ích cho huấn luyện.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đêm, có vạch sang đường, cây bên trái; bus ngang giữa khung, người băng trên vạch trước bus — đúng S-01. Đường bóng nhẹ, mưa mờ. Thấy bus + người (và vài mẩu xe rất nhỏ ló dưới gầm bus).
- Nhận xét nhãn: Bus [242,94,533,216] và người [513,221,36,113] sát. Car id2 [256,284,80,6] cao 6px, vis 0.03 → LỌC. Car id17 [222,235,23,29] vis 0.27 (23×29) sát ngưỡng và bị bus che nhiều — ca khó: giữ thì bật `occluded`, hoặc lọc. 24 vật null.
- Cần cải thiện kịch bản: Nhiều mẩu xe chỉ ló 5–30px dưới gầm bus tạo box rác; nên đặt xe lệch khỏi trục bus để hoặc thấy hẳn hoặc che hẳn, tránh vùng xám nửa-pixel.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đêm, bus ngang, người phía trước thân bus; có 1 ô tô xanh ngọc rõ ở mép phải khung. Đường bóng nhẹ, mưa mờ. Một trong số ít frame có xe thứ ba thấy rõ.
- Nhận xét nhãn: Bus [130,66,615,263] và người [354,208,48,140] sát. Car id14 [779,227,181,59] vis 0.97, kích thước lớn → GIỮ, box ôm đúng. 30 vật null. Đây là một trong số ít frame có xe nền thật sự thấy rõ và được box đầy đủ.
- Cần cải thiện kịch bản: Nên có thêm nhiều xe nền thấy được và được box như id14 (thay vì để null), đồng thời đa dạng màu/model xe để các frame bớt giống nhau.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đêm, bus ngang; người ở bên phải khung, cạnh một xe hai bánh đỗ bên lề. Khai 43 vật — nhiều nhất lô — nhưng chỉ thấy bus + 1 người. Đường bóng nhẹ, mưa mờ.
- Nhận xét nhãn: Bus [175,86,564,230] và người [650,211,38,122] sát. 41/43 vật null (30 car, 11 person) — chênh lệch khai báo/thực tế lớn nhất. Cần kiểm: figure bên phải là người (đi/đứng cạnh xe máy) đã được box `person`, còn xe máy KHÔNG box — đúng quy tắc; xác nhận không bỏ sót người lái.
- Cần cải thiện kịch bản: Hạ trần 40 xe/20 người, hoặc spawn xe/người đúng vùng camera thấy; 41 vật null khiến nhãn cồng kềnh mà không giúp huấn luyện.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Chập tối, tường đá/cây bên trái, bus ngang; có HAI người đi bộ bên phải — một ở giữa-phải, một cao hơn sát mép phải. Đa dạng người hơn hẳn các frame khác. Mưa mờ.
- Nhận xét nhãn: Bus [142,61,629,271] vis 0.98; person id3 [604,207,48,145] và id7 [759,187,53,187] đều vis 1.0, box sát, mask ôm đúng. Chỉ 4 vật null. Nhãn tốt, bắt được cả hai người.
- Cần cải thiện kịch bản: Đây là loại frame đáng nhân thêm (nhiều người, tư thế/khoảng cách khác nhau); tăng đa dạng trang phục và dáng người để bớt cảnh "chỉ 1 người đứng giữa".

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Nền xa mờ đục, công trình phía sau nhòe — có vẻ đúng với "sương 12" (thể hiện còn rõ hơn mưa). Bus ngang, người phía trước bên trái. Cảnh vắng (3 vật).
- Nhận xét nhãn: Bus [139,39,656,298] vis 0.98 và người [278,206,53,148] vis 1.0 sát, mask ôm. 1 car null. Nhãn sạch.
- Cần cải thiện kịch bản: Nên giữ làm mẫu "sương", nhưng mật độ quá trống; thêm xe/người và tăng chút hạt mưa để kết hợp đúng cả mưa lẫn sương như S-01.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đêm, có vạch sang đường và đèn đường; bus ngang to, người băng trước thân bus. Khai 28 vật, thực thấy 2. Đường bóng, mưa mờ.
- Nhận xét nhãn: Bus [102,46,726,292] vis 0.99 và người [530,205,52,163] vis 1.0 sát, mask ôm. 26/28 null (14 car, 12 person).
- Cần cải thiện kịch bản: Người gần như luôn nằm ở dải y≈205–210 giữa khung; nên đa dạng vị trí/độ sâu người (gần–xa, trái–phải) và đưa bớt xe vào tầm nhìn để giảm null.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Đêm, chung cư sáng đèn bên phải, bus ngang, người phía trước thân bus. Cảnh khá vắng (6 vật). Đường bóng nhẹ, mưa mờ.
- Nhận xét nhãn: Bus [215,80,582,237] vis 0.99 và người [501,210,27,126] vis 1.0 sát (người hơi mảnh, 27px rộng nhưng rõ → GIỮ). 4 vật null. Nhãn sạch.
- Cần cải thiện kịch bản: Lại là bố cục "chung cư phải + bus ngang + 1 người giữa"; thêm mật độ và đổi hướng camera để bớt lặp nền.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh trông như trong nhà xưởng/bãi có mái che bê tông với cột trụ — không phải phố đêm mưa, mưa/sương không áp dụng. Bus ngang, người ở bên phải đầu bus. Giống lỗi bối cảnh của ảnh 08.
- Nhận xét nhãn: Bus [150,63,594,258] vis 0.99 và người [583,209,41,128] vis 1.0 sát, mask ôm. 14 vật null. Nhãn đúng nhưng ảnh không dùng được cho mục tiêu.
- Cần cải thiện kịch bản: Giới hạn spawn ở đoạn ngoài trời; thêm bộ lọc loại frame không có bầu trời (như 08, 20, 24) trước khi đưa vào lô.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đêm, bus ngang, người phía trước bên trái; có 1 ô tô sáng màu ở mép trái khung. Đường bóng nhẹ, mưa mờ. Có xe thứ ba thấy được.
- Nhận xét nhãn: Bus [161,60,687,271] và người [255,206,54,154] sát. Car id4 [49,234,129,77] vis 0.58 (129×77) rõ → GIỮ, bật `occluded` vì bị cắt mép trái. Car id2 [307,294,6,2] chỉ 6×2px, vis≈0 → LỌC, hoàn toàn vô nghĩa. Chỉ 1 vật null.
- Cần cải thiện kịch bản: Xe mép trái bị cắt nửa; dịch spawn để xe vào hẳn khung. Pipeline vẫn sinh box 2–6px cần tự lọc theo ngưỡng.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Đêm, bus ngang (visibility bus chỉ 0.86 → bị che/khuất khoảng 14%, có thể do cắt mép khung), người phía trước bên phải. Đường bóng nhẹ, mưa mờ. Chỉ thấy bus + 1 người.
- Nhận xét nhãn: Bus [230,74,552,249] vis 0.86 và người [574,208,44,137] vis 1.0 sát, mask ôm. 19 vật null (14 car, 5 person) do bị che hoàn toàn hoặc ngoài khung — đã kiểm ảnh gốc, không có vật thấy-được bị bỏ nhãn.
- Cần cải thiện kịch bản: Xác định vật che bus (14%) và quyết giữ hay lọc frame; thêm mật độ thật trong khung thay vì để 19 vật null.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Sáng hơn hẳn phần còn lại của lô — gần như ban ngày/trời sáng, lệch rõ với "mặt trời −8°, đêm mưa". Bus ngang, người phía trước, dãy nhà bên phải. Cảnh vắng (3 vật), mưa không thấy.
- Nhận xét nhãn: Bus [159,51,683,282] vis 0.98 và người [485,206,49,153] vis 1.0 sát, mask ôm. 1 vật null. Nhãn sạch.
- Cần cải thiện kịch bản: Độ sáng không đồng nhất với cả lô — khóa lại tham số giờ/thời tiết (hoặc seed) để mọi frame cùng mức chập tối; đây là frame nên chỉnh tối lại hoặc loại.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Gầm cầu/hầm có cột bê tông lớn chắn giữa khung, che một phần bus — không phải phố đêm mưa. Bus phía sau cột, người phía trước bên trái. Tối, không có mưa/trời.
- Nhận xét nhãn: Bus [109,59,628,274] vis 0.66 (tụt do cột che) — box bao đúng phần thấy, xử lý occlusion hợp lý; người [304,207,53,150] vis 1.0 sát. 1 vật null.
- Cần cải thiện kịch bản: Loại cảnh trong hầm/gầm cầu có cột cố định chắn; nếu muốn ca occlusion thì để vật giao thông (xe, người) che nhau, không để kiến trúc che.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Đêm, giao lộ có vạch sang đường lớn, nhà ánh đỏ phía xa; bus ngang, người băng trên vạch trước bus — đúng S-01. Có 1 xe nhỏ bên phải. Đường bóng, mưa mờ.
- Nhận xét nhãn: Bus [145,69,547,248] và người [538,211,33,117] sát. Car id6 [664,235,57,36] vis 0.46 (57×36) đủ lớn → GIỮ, bật occluded. Car id2 [294,283,3,3] 3×3px vis 0 → LỌC. 13 vật null.
- Cần cải thiện kịch bản: Bố cục giao lộ + vạch rõ là tốt, đáng nhân thêm; nhưng vẫn phải tự lọc box 3px rác dưới gầm bus.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Lại là cảnh nhà xưởng/bãi mái che bê tông có cột — không phải phố đêm mưa (frame lỗi bối cảnh thứ 4, cùng loại 08/20/24). Bus ngang, người phía trước thân bus.
- Nhận xét nhãn: Bus [211,52,654,279] và người [482,209,48,146] sát. Car id4 [113,230,9,4] tuy vis 1.0 nhưng chỉ 9×4px, dưới ngưỡng ~20×20 → LỌC. 4 vật null.
- Cần cải thiện kịch bản: Loại nhóm cảnh trong nhà; 4/30 frame bị lỗi này là tỉ lệ đáng kể, cần chặn spawn trong công trình kín.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đêm, tường tối bên trái che một phần bus (vis bus 0.80); người ở giữa-trái, gần một xe máy có đèn pha sáng loá. Cảnh tối, mưa mờ.
- Nhận xét nhãn: Bus [342,78,492,243] vis 0.80 và người [383,209,29,131] vis 1.0 sát. 12 vật null (6 car, 6 person). Người cạnh xe máy đã box `person`, không box xe máy — đúng quy tắc; cần kiểm mask người có bị đèn pha cắt sáng không.
- Cần cải thiện kịch bản: Occlusion ở đây do tường (kiến trúc) — nên thay bằng che do xe/người; chú ý nguồn sáng mạnh (đèn pha) dễ làm hỏng mask.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đêm, bus ngang, nhà bên phải; có HAI người bên phải — một giữa-phải, một ở sát mép phải khung. Khai 38 vật, thực thấy 3. Đường bóng, mưa mờ.
- Nhận xét nhãn: Bus [97,61,670,274] vis 0.98; person id3 [665,206,53,152] và id29 [904,207,40,92] đều vis 1.0, box sát (id29 nằm sát mép phải, dễ sót nếu gán tay). 35 vật null (22 car, 13 person).
- Cần cải thiện kịch bản: Tốt khi có 2 người, nhưng vẫn 35 null; giảm trần xe/người khai báo hoặc đưa chúng vào khung để nhãn thực sự có ích.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Đêm, đèn đường sáng bên phải, bus ngang, người phía trước thân bus. Mật độ trung bình-thấp. Đường bóng nhẹ, mưa mờ.
- Nhận xét nhãn: Bus [227,75,598,245] vis 0.98 và người [404,209,40,131] vis 1.0 sát, mask ôm. 10 vật null (8 car, 2 person). Nhãn sạch.
- Cần cải thiện kịch bản: Lặp lại bố cục "bus ngang + 1 người giữa + đèn phải"; thêm mật độ thật và đổi góc/đoạn đường để bớt trùng.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đêm, đèn đường sáng bên phải, bus ngang, người phía trước bên phải thân bus. Khai 37 vật, thực thấy bus + người (và một mẩu xe dưới gầm). Đường bóng, mưa mờ.
- Nhận xét nhãn: Bus [275,89,539,226] và người [599,211,38,117] sát. Car id2 [295,278,81,11] cao 11px, vis 0.09, nằm dưới gầm bus → LỌC. 34 vật null (25 car, 9 person).
- Cần cải thiện kịch bản: Lại là box rác dưới gầm bus và mật độ null quá lớn; giảm trần xe và tránh đặt xe ngay sau trục bus để không sinh mẩu 10px.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Mật độ khai báo không vào ảnh.** Gần như mọi frame chỉ thấy đúng bus + 1 người, trong khi phần lớn trong "40 xe/20 người" bị che hoàn toàn (`bbox_xywh: null`, visibility 0). Nhiều frame có >30 vật null (097fbf54: 39, 72f550e0: 41, e04b23dc: 35, 6274601d và f49a4e3a: 34). Nhãn vì thế cồng kềnh mà ít giúp huấn luyện.
  2. **Lô quá lặp, thiếu đa dạng.** Luôn là một chiếc bus Fuso "CARLA" nằm *ngang* chắn đường, người đứng ở dải y≈205–210 giữa khung; nền (chung cư/đèn đường bên phải) và góc camera gần trùng nhau (01, 03, 09, 19, 29…). Chỉ có một kiểu bus, một kiểu tư thế người.
  3. **Box rác + occlusion do kiến trúc.** Pipeline sinh nhiều box 2–11px, visibility ≈0 ló dưới gầm bus (05, 08, 13, 21, 25, 26, 30) phải tự lọc. Có 4/30 frame chụp trong hầm/nhà xưởng/gầm cầu (08, 20, 24, 26) khiến mưa/đêm/sương vô nghĩa và occlusion là do cột/tường chứ không phải do xe-người. Kèm theo: **mưa gần như không thấy** (chỉ mặt đường hơi bóng) và **độ sáng không đồng nhất** (b5167bd2 sáng như ban ngày, 0043cbf5 chập tối, còn lại là đêm).

- Tình huống còn thiếu:
  - **"Người khuất một phần sau bus rồi ló ra"** như S-01 mô tả: thực tế người bị che thì che 100% (null), không có frame nào người ló nửa thân — ca occlusion có ích nhất lại không có.
  - Trẻ em/người thấp, người đi xe máy đúng kiểu Việt Nam, nhóm 2–3 người (chỉ 8a6f0943 và e04b23dc có 2 người).
  - Xe cộ **thật sự thấy được** trong tầm nhìn (khai 40 xe nhưng hầu hết bị che).
  - Mưa rõ (hạt mưa, bắn nước, phản chiếu đèn trên đường ướt) và nhiều mức thời tiết; đa dạng loại bus và góc bus (chếch/chính diện).

- Đề xuất kịch bản cho lần chạy sau:
  - **Góc & khoảng cách bus:** xoay bus 30–45° thay vì ngang hẳn, giữ đúng 10–12 m (tránh áp sát che khung như 2b359456/6274601d) để sau bus lộ một phần xe/người → tạo ca "khuất một phần" thật.
  - **Vị trí spawn:** khóa ở đoạn ngoài trời (loại hầm/parking/gầm cầu); đặt vài xe/người ngay trên làn trước camera thay vì rải khắp map rồi bị che hết.
  - **Mật độ:** hạ trần xuống ~15–20 xe / 8–10 người cho sát số thật vào khung; hoặc giữ trần nhưng chủ đích đặt vật trong FOV.
  - **Người:** thêm trẻ em, người đi xe hai bánh, nhóm vài người; đa dạng vị trí sâu (gần–xa, trái–phải) thay vì luôn ở giữa.
  - **Thời tiết/giờ:** tăng mưa (hạt + splash + phản chiếu), khóa giờ để mọi frame cùng mức chập tối; thêm một ít frame sương dày (như 8ebd5b5d) và mưa to.
  - **Seed/bản đồ:** đổi seed hoặc đoạn đường để nền bớt lặp; cân nhắc Town có phố đông hơn.
  - **Pipeline nhãn:** tự lọc box < 20×20px và visibility dưới ngưỡng (vd 0.1) để bỏ các mẩu 2–11px ló dưới gầm bus. Phần gán lớp nhìn chung đúng: khi xe nền thật sự thấy được thì nhãn bắt đủ (vd 6b3f55f3 id14 vis 0.97) — nên trọng tâm lần sau là đưa thêm xe vào tầm nhìn, không phải sửa nhãn thiếu.
