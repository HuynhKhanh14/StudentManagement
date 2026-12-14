# Hệ Thống Quản Lý Thông Tin Sinh Viên (Student Management)

Ứng dụng di động Android quản lý thông tin sinh viên và chứng chỉ xây dựng bằng **Kotlin**, **Jetpack Compose (Material 3)** theo kiến trúc **UI – ViewModel – Repository**, tích hợp **Google Firebase** (**Cloud Firestore**, **Firebase Authentication**, **Cloud Storage for Firebase**), kèm giao diện web giả lập & trình xem mã nguồn.

---

## 1. Yêu cầu môi trường

### Dự án Android (`StudentManagement_JetpackCompose`)
- **IDE:** Android Studio phiên bản **Iguana (2023.2.1)** trở lên.
- **JDK:** Java 17 hoặc Java 21 (`Settings → Build, Execution, Deployment → Build Tools → Gradle → Gradle JDK`).
- **Thông số build:**
  - Android Gradle Plugin (AGP): `8.5.2`
  - Gradle Wrapper: `8.7` (`gradle/wrapper/gradle-wrapper.properties`)
  - Kotlin: `1.9.22`
  - Google Services Plugin: `4.4.2`
  - Android SDK: `minSdk = 26`, `compileSdk = 34`, `targetSdk = 34`
- **Thiết bị:** Android Emulator (API 34/35) hoặc điện thoại thật Android 8.0+ có kết nối Internet.

### Trình giả lập Web (tùy chọn)
- **Node.js:** v18 trở lên.

---

## 2. Hướng dẫn chạy ứng dụng Android Studio

### Bước 1: Mở mã nguồn dự án
1. Nếu đang dùng giao diện Web, mở tab **Mã Nguồn Kotlin** và nhấn **Tải Về Trọn Bộ Dự Án (.ZIP)** để tải thư mục `StudentManagement_JetpackCompose`.
2. Giải nén tệp `.zip` vừa tải về.
3. Mở **Android Studio** → **File → Open...** → chọn thư mục `StudentManagement_JetpackCompose`.
4. Chờ Android Studio chạy **Gradle Sync** để tải đầy đủ thư viện.

### Bước 2: Cấu hình Firebase & `google-services.json`
1. Truy cập [Firebase Console](https://console.firebase.google.com/) và tạo một dự án mới (hoặc chọn dự án sẵn có).
2. Chọn **Add app → Android**, điền **Android package name**:
   ```text
   com.example.studentmanagement
   ```
3. Tải tệp `google-services.json` về và chép đè vào:
   ```text
   StudentManagement_JetpackCompose/app/google-services.json
   ```

### Bước 3: Bật 3 dịch vụ Firebase trên Console
1. **Cloud Firestore:**
   - Vào **Firestore Database → Create database**.
   - Ở tab **Rules**, chọn **Test Mode** hoặc dán toàn bộ nội dung tệp `firestore.rules` ở thư mục gốc dự án rồi nhấn **Publish**.
2. **Firebase Authentication:**
   - Vào **Authentication → Sign-in method**.
   - Bật **Email/Password** (có thể bật thêm **Anonymous** để hỗ trợ đồng bộ phiên fallback khi kiểm thử).
3. **Cloud Storage for Firebase:**
   - Vào **Storage → Get started**, chọn **Test Mode** (hoặc cấu hình Rules cho phép `request.auth != null`) để tải ảnh đại diện người dùng (`avatars/`) và ảnh sinh viên (`students/`).

### Bước 4: Chạy ứng dụng
1. Trong Android Studio, nhấn **Sync Project with Gradle Files** nếu vừa thay `google-services.json`.
2. Chọn Emulator hoặc thiết bị Android thật trên thanh công cụ.
3. Nhấn **Run (`Shift + F10`)**.

---

## 3. Tài khoản mẫu & Phân quyền (RBAC)

Có thể nhấn nhanh 3 nút vai trò trên màn hình đăng nhập hoặc nhập thủ công:

| Vai trò | Email | Mật khẩu | Quyền hạn chính |
| :--- | :--- | :--- | :--- |
| **Admin** | `admin@studentapp.com` | `admin123` | Toàn quyền: quản lý tài khoản (thêm, sửa, xóa, khóa/mở khóa), xem lịch sử đăng nhập, quản lý sinh viên & chứng chỉ, nhập/xuất CSV, sửa hồ sơ & đổi ảnh. |
| **Manager** | `manager@studentapp.com` | `manager123` | Thêm/sửa/xóa sinh viên & chứng chỉ, nhập/xuất CSV, tự sửa hồ sơ cá nhân & đổi ảnh. |
| **Employee** | `employee@studentapp.com` | `employee123` | Chỉ xem danh sách sinh viên & chứng chỉ, xuất CSV, tự đổi ảnh đại diện và sửa thông tin cá nhân. |
| **Locked (mẫu)** | `locked@studentapp.com` | `password123` | Tài khoản mẫu bị khóa dùng để kiểm thử chức năng chặn đăng nhập. |

> Tài khoản mới do Admin tạo trong màn hình **Quản lý người dùng** được lưu cả trên Firestore (`users`) lẫn Firebase Authentication, có thể đăng nhập trực tiếp bằng mật khẩu đã thiết lập (mặc định `123456` nếu bỏ trống) và chịu kiểm soát trạng thái `NORMAL` / `LOCKED`.

---

## 4. Định dạng tệp CSV chuẩn UTF-8 (Nhập / Xuất)

- **Sinh viên (`.csv`):**
  ```csv
  MSSV,HoVaTen,NgaySinh,Email,SoDienThoai,NganhHoc,GPA,TrangThai,KhoaHoc
  52300001,Nguyen Van An,2004-05-12,an@student.edu.vn,0901234567,Công nghệ Thông tin,3.75,Đang học,2023
  ```
- **Chứng chỉ (`.csv`):**
  ```csv
  MaSinhVien,TenChungChi,DonViCap,NgayCap,NgayHetHan,SoHieu,DiemSo
  52300001,IELTS Academic,IDP Vietnam,15/06/2025,15/06/2027,IELTS-2025-001,7.5
  ```
  *(Cột `MaSinhVien` nhập đúng MSSV đã có trong hệ thống để tự động ánh xạ tới `studentId` tương ứng).*

---

## 5. Hướng dẫn chạy Web Giả Lập cục bộ (tùy chọn)

```bash
npm install
npm run dev
```

Mở trình duyệt tại `http://localhost:3000` để trải nghiệm giả lập giao diện, kiểm tra dữ liệu Firestore mô phỏng và tải trọn bộ mã nguồn Android Studio.

---

## 6. Cấu trúc thư mục Android chính

```text
StudentManagement_JetpackCompose/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradle/wrapper/gradle-wrapper.properties
├── firestore.rules
├── README.md
└── app/
    ├── build.gradle.kts
    ├── google-services.json
    └── src/main/
        ├── AndroidManifest.xml
        └── java/com/example/studentmanagement/
            ├── MainActivity.kt
            ├── model/            # User, Student, Certificate, LoginHistory
            ├── repository/       # FirebaseRepository (Firestore, Auth, Storage, WriteBatch)
            ├── viewmodel/        # AuthViewModel, StudentViewModel, UserViewModel
            ├── utils/            # CsvHelper (đọc/ghi UTF-8 qua Android SAF)
            └── ui/
                ├── navigation/   # NavGraph, AddEditStudentScreen, LoginHistoryScreen
                └── screens/      # Login, StudentList, StudentDetail, UserManagement, ImportExport, Profile
```
