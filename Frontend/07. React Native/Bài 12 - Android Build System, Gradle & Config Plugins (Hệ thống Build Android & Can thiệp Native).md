## I. KHÁI QUÁT (OVERVIEW)

### 1. Tại sao Middle React Native bắt buộc phải hiểu hệ thống Build Android?
Rất nhiều lập trình viên Junior chỉ biết chạy `npx expo start`, nhưng ngay khi cài thêm thư viện native hoặc build bản Release `.apk`/`.aab` gặp lỗi đỏ từ **Gradle**, **ProGuard** hay **Keystore** thì hoàn toàn bế tắc.

Hiểu rõ thư mục `android/`, cơ chế **Expo Prebuild (CNG – Continuous Native Generation)** và **Expo Config Plugins** giúp bạn làm chủ hoàn toàn quá trình đóng gói ứng dụng Android ở cấp độ Production.

```mermaid
flowchart LR
    Config["app.config.ts + Config Plugins"] -->|"npx expo prebuild"| AndroidDir["Thư mục android/ (Gradle, Manifest)"]
    AndroidDir -->|"./gradlew assembleRelease"| ProGuard["R8 / ProGuard (Rút gọn & Obfuscate)"]
    ProGuard -->|"Ký bằng Keystore (.jks)"| Output["File .apk (Cài test) hoặc .aab (Play Store)"]
```

---

## II. CHI TIẾT KỸ THUẬT (DETAILED DEEP DIVE)

### 1. 4 tệp tin cốt lõi bên trong thư mục `android/`
1. **`android/build.gradle` (Root Gradle):** Khai báo phiên bản chung toàn dự án: `minSdkVersion` (Android thấp nhất hỗ trợ, thường API 24 = Android 7.0), `compileSdkVersion`, `targetSdkVersion` (Play Store yêu cầu cập nhật hằng năm, API 34/35), phiên bản Kotlin và kho maven.
2. **`android/app/build.gradle` (App Gradle):** Khai báo `applicationId` (định danh duy nhất trên Play Store như `com.company.app`), `versionCode` (số nguyên tăng dần mỗi lần up Store), `versionName` (`"1.2.0"`), cấu hình `signingConfigs` và bật/tắt `minifyEnabled` (R8/ProGuard).
3. **`android/app/src/main/AndroidManifest.xml`:** Tờ khai quyền hệ thống (`CAMERA`, `INTERNET`, `POST_NOTIFICATIONS`), khai báo `intent-filter` cho Deep Links và các Activity chính.
4. **`android/app/proguard-rules.pro`:** Danh sách ngoại lệ báo cho trình tối ưu mã **R8/ProGuard** không được xóa hoặc đổi tên các class/method được gọi qua Reflection (thường gặp ở các SDK thanh toán, bản đồ, analytics).

### 2. Signing Keystore (`.jks`) & Google Play App Signing
* Android **không cho phép cài đặt** bất kỳ bản Release `.apk`/`.aab` nào chưa được ký số (Digital Signature).
* **Upload Key vs App Signing Key:** Hiện nay Google Play quản lý khóa chính thức (*App Signing Key*) trên server Google; bạn chỉ cần giữ *Upload Key* (hoặc giao cho EAS Credentials quản lý an toàn trên cloud). Nếu mất khóa cục bộ mà chưa bật Play App Signing, bạn sẽ **mất vĩnh viễn quyền cập nhật ứng dụng đó trên Play Store**.

### 3. Expo Config Plugins (Can thiệp file Native sạch sẽ)
Thay vì sửa tay trực tiếp vào `AndroidManifest.xml` hay `build.gradle` (sẽ bị mất mỗi khi chạy `expo prebuild --clean`), Middle RN viết **Config Plugin** bằng TypeScript để tự động chèn cấu hình vào file native mỗi lúc build.

---

## III. VÍ DỤ MINH HỌA VÀ PHÂN TÍCH CODE (CODE EXAMPLES & ANALYSIS)

### 1. Viết một Expo Config Plugin chỉnh `AndroidManifest.xml` tự động
Ví dụ: Thêm cờ `android:usesCleartextTraffic="true"` (chỉ cho bản Staging nội bộ gọi HTTP) hoặc thêm quyền tùy chỉnh vào `AndroidManifest.xml` mà không cần commit thư mục `android/`:

```typescript
// File: plugins/withAndroidCustomConfig.ts
import { ConfigPlugin, withAndroidManifest } from '@expo/config-plugins';

const withAndroidCustomConfig: ConfigPlugin = (config) => {
  return withAndroidManifest(config, (config) => {
    const mainApplication = config.modResults.manifest.application?.[0];
    if (mainApplication?.$) {
      // Cho phép backup dữ liệu hoặc tắt backup (khuyên tắt với app tài chính/auth)
      mainApplication.$['android:allowBackup'] = 'false';
    }
    return config;
  });
};

export default withAndroidCustomConfig;
```

Đăng ký plugin trong `app.config.ts`:
```typescript
// File: app.config.ts
export default {
  expo: {
    name: 'MyAndroidApp',
    slug: 'my-android-app',
    android: {
      package: 'com.company.myandroidapp',
      versionCode: 12,
    },
    plugins: ['./plugins/withAndroidCustomConfig'],
  },
};
```

### 2. Các lệnh Gradle cứu nguy mọi lập trình viên Android phải thuộc
```bash
# 1. Xóa sạch cache build cũ khi gặp lỗi xung đột thư viện Gradle
cd android && ./gradlew clean

# 2. Build trực tiếp file .apk bản Release ngay trên máy cá nhân (không cần chờ queue EAS)
cd android && ./gradlew assembleRelease
# File đầu ra nằm tại: android/app/build/outputs/apk/release/app-release.apk

# 3. Build file .aab để upload thủ công lên Google Play Console
cd android && ./gradlew bundleRelease

# 4. Cài nhanh file .apk vừa build vào máy Android đang cắm cáp USB
adb install -r android/app/build/outputs/apk/release/app-release.apk
```

---

## IV. LƯU Ý, CẠM BẪY VÀ QUY TẮC CỐT LÕI (PITFALLS & BEST PRACTICES)

### 1. Cạm bẫy "Debug chạy ngon, build Release APK mở lên là crash ngay"
* **Nguyên nhân phổ biến nhất:**
  1. Bật `minifyEnabled true` (R8/ProGuard) làm xóa nhầm class của một thư viện Native $\rightarrow$ Thêm rule `-keep class com.sdk.name.** { *; }` vào `proguard-rules.pro`.
  2. Thiếu biến môi trường (`EXPO_PUBLIC_API_URL`) trong profile `eas.json`.
  3. Gọi API `http://` (không có HTTPS) bị Android chặn mặc định ở bản Release.
* **Cách tìm nguyên nhân trong 30 giây:** Chạy `adb logcat *:E` ngay lúc bấm mở app để xem chính xác exception Java/Kotlin hoặc JS bị ném ra.

### 2. Cạm bẫy lộ file Keystore (`.jks`) và mật khẩu lên Git
* **Hậu quả:** Hacker có thể giả mạo bản cập nhật app chứa mã độc ký bằng chính khóa của bạn.
* ✅ *Best practice:* Luôn thêm `*.jks`, `*.keystore`, `google-services.json` vào `.gitignore` và lưu trữ bảo mật qua **EAS Secrets** hoặc **GitHub Actions Secrets**.

---

## 💡 5 QUY TẮC VÀNG VỀ ANDROID BUILD SYSTEM
1. **Ưu tiên CNG (Expo Prebuild + Config Plugins):** Giữ thư mục `android/` sạch và dễ nâng cấp phiên bản Expo/React Native về sau.
2. **Luôn test bản Release APK trên máy thật trước khi nộp Play Store:** Không bao giờ chỉ test trên chế độ Debug/Expo Go.
3. **Tắt `android:allowBackup="false"` cho app có dữ liệu nhạy cảm:** Ngăn việc sao lưu trái phép dữ liệu ứng dụng qua `adb backup`.
4. **Dùng `.apk` cho QA/Test nội bộ và `.aab` cho Google Play Store:** Play Store bắt buộc định dạng `.aab` để tự tối ưu dung lượng tải theo từng dòng CPU điện thoại.
5. **Sao lưu Keystore ở nơi bảo mật độc lập:** Không bao giờ commit file `.jks` lên repository mã nguồn.
