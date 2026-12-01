# Ảnh sinh bằng AI

- **Model / công cụ:** Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`), chạy trên **Google Colab GPU T4** bằng thư viện `diffusers` (weights fp16).
  - *Lý do chọn:* miễn phí, đề có sẵn code mẫu; chấp nhận chất lượng thấp hơn công cụ trả phí để lấy luôn dữ liệu cho mục "lỗi thường gặp".
  - *Tham số sinh:* 768×432, `num_inference_steps=30`, `guidance_scale=8.0`, negative prompt dùng chung; mỗi nhóm 6 ảnh, **seed riêng theo nhóm** (`g1=1000+i`, `g2=2000+i`, …, `g5=5000+i`) để 5 nhóm khác khung và vẫn tái lập được.
  - *Ghi chú rút kinh nghiệm:* bản prompt đầu dùng một đoạn "BASE" rất dài (cấu hình camera) đứng đầu và giống nhau ở cả 5 nhóm → vượt giới hạn **77 token của CLIP (SD 1.5)**, phần đặc trưng từng nhóm bị cắt nên **cả 5 nhóm ra cảnh giống nhau**. Đã sửa: rút ngắn prompt, đưa từ khóa đặc trưng lên đầu, bỏ các cụm camera mà SD không vẽ được.

- **Prompt (ghi các prompt đã dùng — bản đã sửa, thực tế dùng để sinh ảnh nộp):**

  *Negative prompt (chung mọi nhóm):*
  ```
  distorted limbs, extra limbs, deformed hands, fused bodies, mutated, warped wheels,
  duplicate objects, blurry, low quality, jpeg artifacts, unreadable text, watermark,
  signature, illustration, cartoon, painting, aerial view, drone view
  ```

  *Đuôi chung (TAIL) nối sau phần riêng mỗi nhóm:*
  ```
  , realistic photo, dashcam view from inside a car, street level, Vietnam
  ```

  *Phần riêng mỗi nhóm (từ khóa đặc trưng đặt đầu, rồi + TAIL):*

  - **G1 — Trẻ em ló ra sau xe buýt đỗ (ban ngày âm u):**
    ```
    overcast daytime residential street, a parked city bus at the curb, a child stepping out
    from behind the bus, a few cars nearby, dry road
    ```

  - **G2 — Đêm mưa, người băng qua trước bus:**
    ```
    night, heavy rain, dark sky, wet asphalt with bright reflections, a pedestrian crossing
    the road in front of a bus, cars with headlights on
    ```

  - **G3 — Ngõ hẹp ban ngày, xe đỗ hai bên, nhiều người:**
    ```
    narrow alley in bright daytime, cars and motorbikes parked on both sides, several people
    walking close to the parked cars, sunny
    ```

  - **G4 — Sương mù dày, tầm nhìn thấp:**
    ```
    thick dense fog, very low visibility, grey misty air, a bus and cars ahead fading into
    the fog, a person standing on the roadside, glowing headlights
    ```

  - **G5 — Giờ tan tầm đông đúc:**
    ```
    crowded street at rush hour, late afternoon, heavy traffic jam with many cars buses and
    motorbikes, a dense crowd of pedestrians near a crossing
    ```

- **Số ảnh sinh ra:** 30 (5 nhóm × 6 ảnh). **Số ảnh giữ lại:** **23** (G1: 4, G2: 4, G3: 5, G4: 4, G5: 6 — mỗi nhóm ≥4, tổng trong khoảng 20–30).
  - Số ảnh đã loại: **7** (G1 loại 2, G2 loại 2, G3 loại 1, G4 loại 2, G5 loại 0). Lý do loại: người/xe biến dạng nặng (chi thừa/thiếu, thân xe méo, dính vào nhau) hoặc ảnh không rõ vật để gán box.

- **Lỗi thường gặp ở ảnh AI:**
  - **Người và xe máy trong cảnh đông (G5) dính/nhoè vào nhau**, khó tách thành từng vật để kẻ box sát.
  - **Ảnh đêm mưa (G2) bị nhoè chuyển động** (vệt đèn, xe thành vệt sáng), ranh giới xe không rõ.
  - **Vật biến dạng**: ví dụ `g1_02.png` có một khối màu cam méo mó giữa đường không ra hình xe.
  - **Xe ở xa trong sương (G4) chỉ còn là vệt đèn**, không đủ hình để box.
  - **Chữ trên biển hiệu / biển số là ký tự vô nghĩa**; tỉ lệ và bánh xe đôi khi sai (hệ quả của SD1.5 chạy 768×432, không phải kích thước gốc 512×512).
  - Kịch bản G1 "trẻ em ló ra sau bus" phần lớn **không render ra trẻ em**, chủ yếu chỉ có bus và nhà.

- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Hơn:** đa dạng bối cảnh thật của Việt Nam hơn hẳn (phố cổ, ngõ hẹp, giờ tan tầm, đêm mưa, sương mù) trong khi lô CARLA chỉ lặp một bus Fuso nằm ngang + 1 người giữa khung; mật độ người–xe trong khung đông và tự nhiên hơn, nhiều xe máy đúng giao thông Việt Nam.
  - **Kém:** không có nhãn chính xác tự động — phải gán box tay, không có mask/instance/visibility như CARLA; hình học và tỉ lệ kém tin cậy, dễ méo người/xe; không kiểm soát được số lượng, vị trí, thời tiết, seed như mô phỏng; cảnh đông thì vật dính nhau khó box sát; không có ground-truth 3D/khoảng cách.
