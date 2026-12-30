# LAB 01: Kiểm thử đơn vị với JUnit

Bài thực hành làm quen với kiểm thử đơn vị (Unit Test), thiết kế bảng test case và chạy kiểm thử tự động bằng JUnit trên Apache NetBeans 25.

## Thông tin sinh viên
- **Họ và tên:** Nguyễn Thành Phát
- **MSSV:** 1250080138
- **Lớp:** 12_ĐH_CNPM2

## Môi trường thực hành
- **IDE:** Apache NetBeans IDE 25
- **Java (JDK):** 25.0.4.1
- **Maven & Surefire Plugin:** 3.5.3
- **JUnit Jupiter:** 6.1.1

## Cấu trúc thư mục nộp bài
- `Lab01_JUnit/`: Dự án Maven gồm `TestJUnit`, `App` / `AppTest` và bài tập thêm `MathUtils` / `MathUtilsTest`.
- `Lab01_ThucHanh/`: Dự án Maven gồm phần thực hành trên lớp (`MayTinh`, `MayTinhTest`, `MayTinhCsvTest`, `ChuoiTienIch`, `ChuoiTienIchTest`).
- `1250080138_NguyenThanhPhat_12CNPM2_LAB01.docx`: Báo cáo Word kèm bảng test case và ảnh chụp kết quả Output thực tế.
- `1250080138_NguyenThanhPhat_Lab01_TestCase.xlsx`: File Excel tổng hợp chi tiết các bảng test case.

## Nội dung và kết quả đạt được
| Dự án | Lớp kiểm thử | Số test chạy | Kết quả |
| :--- | :--- | :---: | :---: |
| `Lab01_JUnit` | `TestJUnit`, `AppTest` | 3 | BUILD SUCCESS |
| `Lab01_JUnit` | `MathUtilsTest` | 15 | BUILD SUCCESS |
| `Lab01_ThucHanh` | `MayTinhTest`, `MayTinhCsvTest`, `ChuoiTienIchTest` | 18 | BUILD SUCCESS |

*(Có thực hiện thêm bước cố ý làm FAIL ở `AppTest` và `ChuoiTienIchTest` để đọc thông báo lỗi `expected / but was` và đã khôi phục lại code chuẩn trước khi nộp).*

## Cách chạy kiểm thử
1. Mở **Apache NetBeans IDE 25**.
2. Chọn **File → Open Project...**, mở `Lab01_JUnit` hoặc `Lab01_ThucHanh`.
3. Chờ Maven tải xong thư viện (`junit-jupiter 6.1.1`).
4. Chuột phải vào dự án → chọn **Test** (hoặc nhấn `Alt + F6`) để chạy toàn bộ test case.
```[cite: 1, 3]

---

*Lưu ý nhỏ:* Bạn chỉ cần chỉnh lại đúng tên file Word/Excel trong mục *Cấu trúc thư mục nộ
