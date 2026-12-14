# Object Dimension Measurement System – Đo kích thước vật thể bằng xử lý ảnh (OpenCV · ArUco · PCA)

> Đo **chiều dài và chiều rộng (mm)** của vật đặt ở giữa ảnh chụp từ trên xuống, dùng **danh thiếp 90 × 55 mm** hoặc **marker ArUco** làm thước tham chiếu. Dự án môn Xử lý ảnh, gồm bộ script chuẩn bị ảnh, ứng dụng Streamlit thử nghiệm tiền xử lý và chương trình đo `main.py`.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-ArUco-5C3EE8?logo=opencv&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-app-FF4B4B?logo=streamlit&logoColor=white)

## 👥 Sinh viên thực hiện

| Họ và tên | GitHub |
|---|---|
| Lại Đỗ Minh Quân | [@MinhQuan1411](https://github.com/MinhQuan1411) |
| Hồ Ấn Triệu | [@HoAnTrieu](https://github.com/HoAnTrieu) |
| Nguyễn Vũ Thanh | [@Nguyenvuthanh151](https://github.com/Nguyenvuthanh151) |

Repo gốc: [HoAnTrieu/Object-Dimension-Measurement-System](https://github.com/HoAnTrieu/Object-Dimension-Measurement-System). Repo này giữ nguyên lịch sử commit của bản gốc và bổ sung tài liệu. README tiếng Anh cũ nằm ở [`README_EN.md`](README_EN.md).

## 🧩 Sơ đồ khối hệ thống

```mermaid
flowchart LR
    subgraph PREP["① Chuẩn bị"]
        direction TB
        GM["🖨️ gen-marker.py<br/>ArUco DICT_4X4_50 · ID 0<br/>500 × 500 px"]
        DOC["📄 ArUco marker 50x50.docx<br/>bản in 52 × 52 mm"]
        CAM["📷 Chụp ảnh từ trên xuống<br/>vật ở giữa + thẻ 90×55 mm / marker"]
        RS["📐 resize.py → 720 × 960<br/>Crop.py → 720 × 845"]
        GM --> DOC --> CAM --> RS
    end
    subgraph TEST["② Thử nghiệm"]
        direction TB
        DM["🔍 detect-maker.py<br/>CLAHE + unsharp → dò ArUco"]
        TX["🧪 TienXuLy.py (Streamlit)<br/>Otsu / Canny → mask<br/>IoU · Dice"]
    end
    subgraph MEAS["③ Đo kích thước · main.py"]
        direction TB
        SC["📏 Tìm tỉ lệ px/mm<br/>ưu tiên thẻ 90×55 mm<br/>dự phòng ArUco 40 mm"]
        OB["🎯 Tìm vật gần tâm ảnh<br/>ngưỡng → Canny → đường bao"]
        PC["🧮 PCA trên đường bao<br/>dài L · rộng W (px)"]
        SC --> PC
        OB --> PC
    end
    OUT["🖼️ result/<br/>*_result.jpg · *_center.jpg · *_scale.jpg<br/>+ L, W (mm) in ra console"]
    RS --> DM & TX
    RS --> SC & OB
    PC --> OUT
    classDef input fill:#E3F2FD,stroke:#1E88E5,stroke-width:2px,color:#0D47A1
    classDef ctrl fill:#E8F5E9,stroke:#43A047,stroke-width:2px,color:#1B5E20
    classDef comm fill:#FFF8E1,stroke:#F9A825,stroke-width:2px,color:#E65100
    classDef proc fill:#EDE7F6,stroke:#5E35B1,stroke-width:2px,color:#311B92
    classDef store fill:#E0F7FA,stroke:#00ACC1,stroke-width:2px,color:#006064
    classDef out fill:#FFEBEE,stroke:#E53935,stroke-width:2px,color:#B71C1C
    class CAM,DOC input
    class GM,RS,DM,TX comm
    class SC,OB,PC proc
    class OUT out
    style PREP fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:5 3,color:#334155
    style TEST fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:5 3,color:#334155
    style MEAS fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:5 3,color:#334155
```

<sub>🟦 Đầu vào · 🟨 Chuẩn bị / tiền xử lý · 🟪 Xử lý & đo · 🩵 Lưu trữ · 🟥 Đầu ra</sub>

**Nguyên lý đo:** nếu biết một vật tham chiếu trong ảnh có kích thước thật (thẻ 90 mm, marker 40 mm), ta tính được **số điểm ảnh trên 1 mm (ppm)**. Đo vật cần đo bằng điểm ảnh rồi chia cho ppm sẽ ra milimét. Cách này chỉ đúng khi vật và vật tham chiếu **nằm trên cùng mặt phẳng** và camera chụp **vuông góc** với mặt phẳng đó.

## 📁 Các file trong repo

| File | Chức năng |
|---|---|
| `main.py` | **Chương trình đo chính**: đọc mọi ảnh `.jpg/.jpeg/.png` ở thư mục hiện tại, tìm tỉ lệ (thẻ → ArUco), tìm vật gần tâm ảnh, đo bằng PCA, lưu 3 ảnh kết quả vào `result/` |
| `TienXuLy.py` | Ứng dụng **Streamlit** thử nghiệm tiền xử lý trên thư mục `data/`: xám → blur → Canny → ngưỡng Otsu/tay → mask; tạo mask từ Canny (lấp đường bao) và so sánh 2 mask bằng **IoU, Dice**, số vùng liên thông |
| `gen-marker.py` | Sinh marker ArUco `DICT_4X4_50`, ID 0, 500 × 500 px → `aruco_marker_id0.png` |
| `detect-maker.py` | Thử dò ArUco trên 1 ảnh (`img_7000.jpg`): CLAHE → blur → unsharp mask → dò với tinh chỉnh góc sub-pixel |
| `resize.py` | Đổi kích thước mọi ảnh về **720 × 960** (không giữ tỉ lệ) và đặt lại tên `img_01.jpg`, `img_02.jpg`… |
| `Crop.py` | Cắt ảnh rộng 720 px về **720 × 845** (giữ phần trên) |
| `ArUco marker 50x50.docx` | Trang in 9 marker, mỗi hình **52 × 52 mm** (1.872.000 EMU) |
| `img_70.jpg`, `img_700.jpg`, `test_image*.{jpg,png}` | Ảnh mẫu (xem mục Dữ liệu) |

## 📊 Dữ liệu & tiền xử lý

### Ảnh mẫu trong repo

Mình kiểm tra trực tiếp từng file (kích thước, kênh màu, nội dung):

| File | Kích thước | Nội dung |
|---|---|---|
| `img_70.jpg` | 720 × 960, màu | Hộp tròn màu trắng (nắp có logo RoHS) trên nền carton, danh thiếp vàng có dán marker ArUco ở góc dưới trái |
| `img_700.jpg` | 720 × 960, màu (gần như xám) | Cùng cảnh với `img_70.jpg`, đã chuyển gần về thang xám |
| `test_image.png` | 500 × 500, xám | Chính ảnh marker ArUco ID 0 do `gen-marker.py` sinh ra |
| `test_image2.jpg` | 2.560 × 1.920, màu | Danh thiếp có marker, đặt trên nền xốp lốm đốm, chụp tối |
| `test_image3.jpg` | 340 × 255, màu | Bản thu nhỏ của `test_image2.jpg` |

- Dự án **không có bộ dữ liệu huấn luyện** và **không dùng học máy**. Toàn bộ là xử lý ảnh cổ điển với tham số chọn tay.
- **Không có ảnh nào kèm kích thước thật đo bằng thước**, nên chưa thể tính sai số đo (mm) một cách khách quan.
- Ảnh chụp thật có dấu thời gian của điện thoại ("4 tháng 1, 2026") in ở góc trái.

### Các bước tiền xử lý trong `main.py`

```mermaid
flowchart TB
    I["📥 Ảnh BGR H × W × 3"]
    subgraph SCALE["Nhánh tỉ lệ · find_card → detect_and_crop_aruco"]
        direction LR
        C1["⚫ Xám → Blur 7×7"] --> C2["🔲 Ngưỡng thích nghi<br/>Gauss 11 × 11, C = 2"] --> C3["〰️ Canny σ = 0,2<br/>+ CLOSE 5×5"] --> C4["⬛ Đường bao ≥ 3.000 px²<br/>xấp xỉ 4 đỉnh<br/>tỉ lệ cạnh ≈ 90/55 ± 0,15"]
        C4 -->|"không có thẻ"| A1["🔍 Dò ArUco DICT_4X4_50<br/>cạnh 0→1 / 40 mm"]
        C4 -->|"không có cả hai"| A2["⚠️ ppm = 1,0"]
    end
    subgraph OBJ["Nhánh vật · preprocess → get_objects"]
        direction LR
        O1["⚫ Xám → Blur 5×5"] --> O2["🔲 Ngưỡng cố định 50"] --> O3["〰️ Auto Canny σ = 0,33"] --> O4["🧱 CLOSE kernel 3 × 7"] --> O5["⬛ Đường bao ngoài<br/>diện tích ≥ 1.000 px²"] --> O6["🎯 Trọng tâm gần tâm ảnh nhất<br/>approxPolyDP 0,5 %"]
    end
    R["📏 ppm (px/mm)"]
    M["🧮 PCA → L, W (px) ÷ ppm → mm"]
    I --> C1
    I --> O1
    C4 -->|"ppm = TB 2 cạnh"| R
    A1 --> R
    A2 --> R
    R --> M
    O6 --> M
    classDef input fill:#E3F2FD,stroke:#1E88E5,stroke-width:2px,color:#0D47A1
    classDef ctrl fill:#E8F5E9,stroke:#43A047,stroke-width:2px,color:#1B5E20
    classDef comm fill:#FFF8E1,stroke:#F9A825,stroke-width:2px,color:#E65100
    classDef proc fill:#EDE7F6,stroke:#5E35B1,stroke-width:2px,color:#311B92
    classDef store fill:#E0F7FA,stroke:#00ACC1,stroke-width:2px,color:#006064
    classDef out fill:#FFEBEE,stroke:#E53935,stroke-width:2px,color:#B71C1C
    class I input
    class C1,C2,C3,O1,O2,O3,O4 comm
    class C4,A1,O5,O6,M proc
    class R,A2 out
    style SCALE fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:5 3,color:#334155
    style OBJ fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:5 3,color:#334155
```

<sub>🟦 Đầu vào · 🟨 Chuẩn bị / tiền xử lý · 🟪 Xử lý & đo · 🩵 Lưu trữ · 🟥 Đầu ra</sub>

| # | Việc làm | Code | Lý do | Kết quả |
|:-:|---|---|---|---|
| 1 | Đọc ảnh | `cv2.imread` | — | Ảnh BGR H × W × 3 |
| 2 | **Xám + Gaussian Blur 7×7** (nhánh thẻ) | `find_card` | Giảm nhiễu trước khi tìm cạnh thẻ | Ảnh xám mịn |
| 3 | **Ngưỡng thích nghi** Gauss, khối 11 × 11, C = 2 | `cv2.adaptiveThreshold` | Ánh sáng không đều trên ảnh; ngưỡng cục bộ giữ được viền thẻ | Ảnh nhị phân |
| 4 | **Canny σ = 0,2** + CLOSE 5×5 | `auto_canny`, `morphologyEx` | Lấy biên rồi nối các đoạn đứt | Bản đồ biên kín |
| 5 | **Lọc đường bao giống thẻ** | diện tích ≥ 3.000 px², `approxPolyDP(1,5 %)` đúng 4 đỉnh, tỉ lệ cạnh lệch ≤ 0,15 so với 90/55 ≈ 1,64 | Danh thiếp chuẩn 90 × 55 mm là thước tham chiếu sẵn có | ppm = trung bình (cạnh dài / 90, cạnh ngắn / 55) |
| 6 | **Dự phòng ArUco** | `ArucoDetector(DICT_4X4_50)`, cạnh góc 0 → góc 1 chia 40 mm | Marker có 4 góc xác định chính xác, không phụ thuộc màu thẻ | ppm theo marker; không có → **ppm = 1,0** |
| 7 | **Xám + Gaussian Blur 5×5** (nhánh vật) | `preprocess` | Giảm nhiễu nền | Ảnh xám mịn |
| 8 | **Ngưỡng cố định 50** | `cv2.threshold(blur, 50, …)` | Tách vật sáng khỏi nền tối | Ảnh nhị phân |
| 9 | **Auto Canny σ = 0,33** + CLOSE kernel 3 × 7 | `auto_canny`, `morphologyEx` | Lấy biên vật, nối khe hở theo chiều dọc | Bản đồ biên |
| 10 | **Đường bao ngoài ≥ 1.000 px²**, chọn vật có **trọng tâm gần tâm ảnh nhất** | `get_objects`, `find_center_object` | Quy ước đặt vật cần đo ở giữa khung hình | 1 đường bao |
| 11 | **Làm mượt đường bao** | `approxPolyDP(0,5 % chu vi)` | Bớt răng cưa trước khi đo | Đa giác |
| 12 | **PCA** trên các đỉnh | `measure_pca` | Tìm trục dài nhất của vật, nên đo đúng cả khi vật **đặt xoay** | L, W (px) → chia ppm ra mm |

`TienXuLy.py` dùng pipeline giống bước 7–9 nhưng với **Otsu** (hoặc ngưỡng tay), CLOSE/OPEN chỉnh được trên thanh bên, và thêm cách tạo mask bằng **lấp đầy đường bao từ Canny**. Hai mask được so bằng IoU/Dice để chọn cách tách vật tốt hơn. Kết quả lưu vào `output/canny`, `output/binary`, `output/mask`, `output/canny_mask`.

### 🎯 Đầu vào → đầu ra

| Thành phần | Mô tả |
|---|---|
| **Đầu vào** | 1 ảnh màu H × W × 3 chụp từ trên xuống, có **vật ở giữa** và **danh thiếp 90 × 55 mm** hoặc **marker ArUco** cùng mặt phẳng |
| **Đại lượng trung gian** | `ppm` (px/mm) từ vật tham chiếu · đường bao vật (đa giác) |
| **Đầu ra số** | **Chiều dài L** và **chiều rộng W** (mm), in ra console |
| **Đầu ra ảnh** | `result/<tên>_result.jpg` (tô vùng tham chiếu, vẽ đường bao và ghi L, W) · `<tên>_center.jpg` (vật đã cắt) · `<tên>_scale.jpg` (thẻ/marker đã cắt) |

**Vì sao từ cả bức ảnh chỉ còn 2 con số:** người dùng chỉ cần kích thước của vật, nên ảnh được rút gọn thành **1 đường bao**. PCA tìm 2 trục vuông góc của đường bao: trục có độ trải lớn nhất là **chiều dài**, trục còn lại là **chiều rộng**. Nhờ vậy vật đặt nghiêng vẫn đo đúng, khác với `boundingRect` chỉ đo theo trục ngang/dọc của ảnh.

## 📈 Kết quả chạy lại trên ảnh mẫu

Máy kiểm tra có **OpenCV 4.5.4**, chưa có lớp `cv2.aruco.ArucoDetector` (cần ≥ 4.7) nên **không chạy trực tiếp được `main.py`**. Mình chạy một bản chép lại **đúng thuật toán và tham số** của `main.py`, chỉ đổi lời gọi dò ArUco sang API cũ `cv2.aruco.detectMarkers`:

| Ảnh | Thẻ 90×55 | ArUco | Tỉ lệ dùng | Vật ≥ 1.000 px² | Kết quả |
|---|:-:|:-:|---|:-:|---|
| `img_70.jpg` | ✗ | ✗ | ppm = 1,0 | **0** | "No object found in center": ngưỡng 50 biến **99,6 %** ảnh thành trắng nên không còn biên |
| `img_700.jpg` | ✗ | ✗ | ppm = 1,0 | **0** | Tương tự (99,3 % trắng) |
| `test_image2.jpg` | ✗ | ✗ | ppm = 1,0 | 40 | Chọn một đốm nền 72 × 70 px gần tâm, in ra "84,3 mm × 44,3 mm" (thực ra là **pixel**) |
| `test_image3.jpg` | ✗ | ✓ ID 0 | ArUco: ppm = 2,05 | 2 | Vật "ở giữa" là **chính danh thiếp/marker**, đo được 130,8 × 46,4 mm. 4 cạnh marker dài 82,0 / 81,2 / 89,0 / 82,0 px |
| `test_image.png` | ✗ | ✗ | ppm = 1,0 | 1 | Ảnh marker không có viền trắng nên không dò được; in "417,8 mm × 335,1 mm" |

**Nhận xét thẳng thắn:**
- Trên bộ ảnh mẫu đi kèm, **chưa có ảnh nào cho ra kích thước đúng của một vật cần đo**. Ảnh chụp thật (`img_70/700`) không qua được bước ngưỡng cố định.
- Thẻ 90 × 55 mm **không được phát hiện ở ảnh nào**, nên luôn phải dựa vào ArUco hoặc ppm = 1,0.
- Kết quả có thể khác đôi chút với OpenCV ≥ 4.7 (bộ tham số dò ArUco mặc định), nhưng các lỗi ở bước ngưỡng và chọn vật không phụ thuộc phiên bản.

## ⚙️ Cài đặt và chạy

```bash
pip install -r requirements.txt          # opencv-contrib-python>=4.7, numpy, pillow, streamlit
python gen-marker.py                      # sinh marker, in ra (nhớ để lề trắng quanh marker)
python main.py                            # đo mọi ảnh trong thư mục hiện tại → result/
streamlit run TienXuLy.py                 # thử nghiệm tiền xử lý trên ảnh trong data/
python detect-maker.py                    # cần ảnh img_7000.jpg cùng thư mục
```

- `resize.py` đang dùng đường dẫn tuyệt đối `C:\Users\HAT\Desktop\XLAS DATA\DATA\...`: sửa `INPUT_DIR`, `OUTPUT_DIR` trước khi chạy.
- `Crop.py` đọc thư mục `720x960/` và ghi ra `images_cropped/`.

## ✅ Ưu điểm
- **Không cần học máy hay dữ liệu huấn luyện**: chạy nhanh trên CPU, dễ giải thích từng bước.
- **Hai cách lấy tỉ lệ**: danh thiếp chuẩn 90 × 55 mm (vật dụng sẵn có) và marker ArUco (góc xác định chính xác), có thứ tự ưu tiên và dự phòng.
- **Đo bằng PCA** nên không phụ thuộc hướng đặt vật.
- **Lưu ảnh bằng chứng** cho từng bước (ảnh kết quả, vật đã cắt, vùng tham chiếu) để kiểm tra lại.
- `TienXuLy.py` cho **so sánh định lượng** hai cách tạo mask bằng IoU/Dice, tốt cho việc chọn phương pháp.
- `detect-maker.py` có tiền xử lý tăng cường (CLAHE + unsharp mask) và tinh chỉnh góc sub-pixel cho ảnh mờ.

## ⚠️ Nhược điểm / hạn chế
1. **Kích thước marker trong code không khớp bản in**: `ARUCO_SIZE_MM = 40.0`, trong khi file `ArUco marker 50x50.docx` in mỗi marker **52 × 52 mm** (kích thước hình 1.872.000 EMU). Nếu dùng bản in này, mọi kết quả đo qua ArUco bị **phóng to khoảng 30 %** (52/40 = 1,3). Ví dụ `test_image3.jpg`: 130,8 mm sẽ thành khoảng 170 mm nếu tính đúng 52 mm.
2. **Ngưỡng cố định 50** ở nhánh vật: với ảnh nền sáng như `img_70.jpg`, gần như toàn bộ ảnh vượt ngưỡng nên **không tìm được vật nào**.
3. **Không tìm được tham chiếu thì vẫn in "mm"**: `ppm = 1.0`, nên số in ra thực chất là **pixel** nhưng ghi là mm, dễ gây hiểu lầm nghiêm trọng.
4. **`find_card` lấy ứng viên khớp cuối cùng, không phải khớp nhất**: biến `best_err` được gán nhưng không dùng để so sánh. Thẻ cũng không được phát hiện ở ảnh mẫu nào.
5. **Vật "ở giữa" có thể là chính vật tham chiếu**: `find_center_object` không loại vùng thẻ/marker, nên ở `test_image3.jpg` chương trình đo chính danh thiếp.
6. **ArUco chỉ dùng 1 cạnh** (góc 0 → góc 1). Trong `test_image3.jpg` 4 cạnh dài 81,2–89,0 px, chênh tới **9,6 %** do chụp nghiêng; dùng 1 cạnh sẽ mang sai số này vào kết quả.
7. **Không hiệu chỉnh camera và phối cảnh**: không có calibration (méo ống kính) hay biến đổi phối cảnh (homography) theo marker. Ảnh chụp không vuông góc sẽ đo sai.
8. **PCA trên các đỉnh đa giác** sau `approxPolyDP`, không phải trên toàn bộ vùng: chiều dài/rộng phụ thuộc cách chọn đỉnh. Vật tròn như nắp hộp cho kết quả dao động. `cv2.fillConvexPoly` dùng để tô vùng cũng không đúng với đường bao lõm.
9. **`resize.py` không giữ tỉ lệ khung**: ảnh không phải 3:4 bị kéo méo, làm **tỉ lệ px/mm theo chiều ngang và dọc khác nhau**, trong khi `main.py` dùng một ppm cho cả hai trục.
10. `main.py` xử lý **mọi ảnh trong thư mục hiện tại**, kể cả ảnh marker và ảnh thử; không có tham số dòng lệnh để chọn ảnh hoặc chỉnh ngưỡng.
11. Chưa có **ảnh kèm kích thước thật** để tính sai số (mm, %), nên độ chính xác của hệ thống chưa được đánh giá.
12. Code dùng `cv2.aruco.ArucoDetector`, **chỉ có từ OpenCV 4.7**. README gốc chỉ ghi `pip install opencv-python`, không ghi phiên bản.

## 🛠️ Hướng khắc phục & phát triển
- **Sửa hằng số marker** thành kích thước đo thật của bản in (52 mm), hoặc đọc từ tham số dòng lệnh; in marker kèm **viền trắng** (quiet zone) và ghi kích thước lên giấy.
- **Thay ngưỡng cố định** bằng Otsu/ngưỡng thích nghi, hoặc dùng mask tốt nhất chọn từ `TienXuLy.py` (IoU/Dice), rồi đưa vào `main.py`.
- Không có tham chiếu thì **báo lỗi và dừng**, không in "mm".
- `find_card`: giữ ứng viên có `err` nhỏ nhất; thử thêm ngưỡng theo màu (thẻ vàng) hoặc dò 4 góc bằng `goodFeaturesToTrack`.
- **Loại vùng thẻ/marker** khỏi danh sách vật trước khi chọn vật ở giữa; cho phép đo nhiều vật cùng lúc.
- **Dùng cả 4 góc marker**: tính homography để "nắn phẳng" ảnh về góc nhìn vuông góc, sau đó đo trên ảnh đã nắn (sai số phối cảnh gần như mất).
- **Hiệu chỉnh camera** bằng bàn cờ (`cv2.calibrateCamera`) để khử méo ống kính.
- Đo bằng `cv2.minAreaRect` trên toàn bộ vùng (hoặc PCA trên mọi điểm ảnh của mask) cho kết quả ổn định hơn; với vật tròn thì báo đường kính.
- Lập **bộ ảnh kiểm thử có kích thước thật** (thước kẹp) ở nhiều khoảng cách và góc chụp, tính sai số trung bình và lớn nhất.
- Gộp các script thành một chương trình có tham số (`argparse`) và giao diện Streamlit đo trực tiếp từ webcam.

## 🔐 Lỗ hổng còn tồn tại & hướng khắc phục (dành cho người tải về sử dụng)

| # | Lỗ hổng / rủi ro | Mức độ | Hướng khắc phục |
|:-:|---|:-:|---|
| 1 | **Kết quả đo sai nhưng trông hợp lệ**: marker 40 mm trong code so với 52 mm khi in, ppm = 1,0 vẫn in "mm". Dùng số liệu này để gia công hoặc kiểm tra chất lượng có thể gây thiệt hại | 🔴 Cao | Sửa hằng số theo bản in thật; dừng khi không có tham chiếu; luôn in kèm nguồn tỉ lệ và ppm |
| 2 | `main.py` đọc và **ghi đè** ảnh trong thư mục hiện tại và `result/` mà không hỏi | 🟠 Trung bình | Thêm tham số `--input`, `--output`; không chạy trong thư mục chứa dữ liệu quan trọng |
| 3 | `TienXuLy.py` (Streamlit) xử lý **mọi file** trong `data/` và ghi ra `output/`. Nếu mở cổng ra mạng (`--server.address 0.0.0.0`) thì người khác cũng điều khiển được | 🟠 Trung bình | Chỉ chạy trên `localhost`; không đặt dữ liệu nhạy cảm trong `data/` |
| 4 | Ảnh chụp thật có thể chứa **thông tin cá nhân** (danh thiếp, dấu thời gian, đồ vật trong nhà); `result/*_scale.jpg` lưu lại vùng danh thiếp | 🟡 Thấp | Dùng thẻ trắng in kích thước thay danh thiếp thật; che thông tin trước khi chia sẻ ảnh |
| 5 | `requirements.txt` không ghim phiên bản chính xác; `opencv-python` < 4.7 làm `main.py` lỗi `AttributeError` | 🟡 Thấp | Dùng `opencv-contrib-python>=4.7` như file kèm theo, chạy trong môi trường ảo |
| 6 | Repo **chưa có giấy phép (license)** | 🟡 Thấp | Thêm LICENSE (ví dụ MIT) nếu muốn người khác dùng lại hợp pháp |

### ✅ Checklist trước khi chạy
- [ ] Cài `opencv-contrib-python>=4.7` trong môi trường ảo.
- [ ] Đo kích thước marker **sau khi in** bằng thước, sửa `ARUCO_SIZE_MM` cho đúng.
- [ ] In marker có viền trắng, đặt marker/thẻ **cùng mặt phẳng** với vật, chụp **vuông góc** từ trên xuống.
- [ ] Đặt vật cần đo **ở giữa khung hình**, tách xa thẻ/marker.
- [ ] Kiểm tra dòng "Scale from …" trong console: nếu báo "using default ppm=1.0" thì kết quả **không phải mm**.
- [ ] Chạy `main.py` trong thư mục chỉ chứa ảnh cần đo.
