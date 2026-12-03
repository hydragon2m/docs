## I. KHÁI QUÁT (OVERVIEW)

### 1. Sự khác biệt giữa Junior và Middle khi app Android bị lag hoặc crash
Trên máy iPhone đời mới hay máy tính dev mạnh, app React Native viết ẩu vẫn có vẻ chạy mượt. Nhưng khi đưa lên điện thoại **Android tầm trung (RAM 4GB, CPU yếu)** của người dùng thật:
* Cuộn danh sách tụt xuống 20 FPS, hình ảnh chớp trắng hoặc tải chậm.
* Dùng 15 phút app tự văng (Out Of Memory – OOM Crash).
* Dung lượng tải APK phình to lên 80–100MB khiến người dùng bỏ cài đặt.

Một **Middle Mobile Developer** không đoán mò nguyên nhân mà sử dụng đúng bộ công cụ **Profiling & Debugging** để đo đạc chính xác điểm nghẽn nằm ở **JS Thread**, **UI Thread**, **Memory** hay **Network**.

```mermaid
flowchart TD
    Issue["Sự cố Hiệu năng / Crash Android"] --> FPS["Tụt khung hình (Lag / Drop FPS)"]
    Issue --> Mem["Tăng RAM liên tục / OOM Crash"]
    Issue --> Size["Dung lượng APK / AAB quá lớn"]

    FPS --> JSThread["JS Thread < 60 FPS<br/>(Re-render thừa, vòng lặp nặng)"]
    FPS --> UIThread["UI Thread < 60 FPS<br/>(Ảnh quá lớn, view lồng quá sâu)"]
    Mem --> Leak["Memory Leak<br/>(Quên cleanup listener / timer / ảnh lớn)"]
    Size --> Optimize["Bật Hermes, R8/ProGuard, tách ABI (.aab)"]
```

---

## II. CHI TIẾT KỸ THUẬT (DETAILED DEEP DIVE)

### 1. Bộ 3 công cụ Đo lường & Gỡ lỗi bắt buộc trên Android
1. **Perf Monitor tích hợp (Shake / `Ctrl+M` $\rightarrow$ Show Perf Monitor):**
   * Quan sát 2 chỉ số trực tiếp trên màn hình: **JS FPS** và **UI FPS**.
   * Nếu **JS tụt còn 15 FPS** còn UI vẫn 60 FPS $\rightarrow$ Lỗi do code React/JS (re-render hàng loạt, xử lý JSON lớn, quên `React.memo`).
   * Nếu **UI tụt còn 20 FPS** còn JS vẫn 60 FPS $\rightarrow$ Lỗi do vẽ giao diện nặng (ảnh độ phân giải 4K không resize, shadow/blur phức tạp, view lồng nhau 20 tầng).
2. **React Native DevTools (từ RN 0.76+):** Tích hợp sẵn Chrome DevTools chính chủ để đặt breakpoint JS, xem Console, Network và chạy **React Profiler** (Flamegraph tìm component render chậm).
3. **Android Studio Profiler & `adb logcat`:**
   * **Memory Profiler** trong Android Studio cho phép chụp **Heap Dump**, phát hiện chính xác rò rỉ bộ nhớ ở cả tầng Native (Bitmap ảnh chưa giải phóng) lẫn tầng JS.
   * **`adb logcat`** xem log hệ thống theo thời gian thực khi app crash trên bản Release.

### 2. Tối ưu Ảnh & Dung lượng APK trên Android
* **Thay `<Image>` mặc định bằng `expo-image`:** Thư viện `expo-image` sử dụng **Glide** dưới tầng Native Android — tự động caching bộ nhớ đĩa (disk cache), giải mã ảnh ngoài Main Thread, hỗ trợ WebP/AVIF và hiệu ứng mờ chuyển tiếp (`blurhash`) mượt mà hơn hẳn `<Image>` gốc.
* **Tắt `console.log` trong bản Production:** Trên Android, mỗi lệnh `console.log` có thể tốn vài mili-giây trên JS Thread; nếu đặt trong `onScroll` hoặc `renderItem` sẽ làm tụt FPS nghiêm trọng. Sử dụng plugin `babel-plugin-transform-remove-console` cho môi trường production.
* **Giảm dung lượng bản cài đặt:**
  * Bật **Hermes** (nhỏ hơn JSC đáng kể).
  * Nén ảnh tĩnh sang định dạng **WebP**.
  * Xuất định dạng **`.aab`** lên Google Play để tự tách kiến trúc CPU (`arm64-v8a`, `armeabi-v7a`) thay vì nhồi tất cả vào 1 file `.apk` khổng lồ.

---

## III. VÍ DỤ MINH HỌA VÀ PHÂN TÍCH CODE (CODE EXAMPLES & ANALYSIS)

### 1. Thay thế `<Image>` bằng `expo-image` chuẩn Production
```tsx
// File: src/components/ProductThumbnail.tsx
import React from 'react';
import { Image } from 'expo-image';
import { StyleSheet } from 'react-native';

interface Props {
  uri: string;
  blurhash?: string;
}

export const ProductThumbnail = React.memo(({ uri, blurhash }: Props) => {
  return (
    <Image
      source={{ uri }}
      placeholder={{ blurhash }}
      contentFit="cover"
      transition={200}
      cachePolicy="memory-disk" // Tận dụng Glide cache RAM + Disk trên Android
      recyclingKey={uri}        // Quan trọng khi dùng bên trong FlashList/FlatList
      style={styles.image}
    />
  );
});

const styles = StyleSheet.create({
  image: {
    width: 120,
    height: 120,
    borderRadius: 10,
    backgroundColor: '#E2E8F0',
  },
});
```

### 2. Cấu hình tự động xóa `console.log` khi build Production (`babel.config.js`)
```javascript
module.exports = function (api) {
  api.cache(true);
  const isProd = process.env.NODE_ENV === 'production';

  return {
    presets: ['babel-preset-expo'],
    plugins: [
      ...(isProd ? [['transform-remove-console', { exclude: ['error', 'warn'] }]] : []),
      'react-native-reanimated/plugin', // Luôn đặt ở cuối cùng
    ],
  };
};
```

### 3. Tích hợp Sentry bắt lỗi Crash Production trên Android
```typescript
// File: app/_layout.tsx
import * as Sentry from '@sentry/react-native';

Sentry.init({
  dsn: process.env.EXPO_PUBLIC_SENTRY_DSN,
  tracesSampleRate: 0.2, // Lấy mẫu 20% performance traces
  enableAutoSessionTracking: true,
});

// Gắn ngữ cảnh user sau khi đăng nhập (KHÔNG gửi password/token)
export function bindSentryUser(userId: string, role: string) {
  Sentry.setUser({ id: userId, segment: role });
}
```

---

## IV. LƯU Ý, CẠM BẪY VÀ QUY TẮC CỐT LÕI (PITFALLS & BEST PRACTICES)

### 1. Cạm bẫy Memory Leak từ `EventListener`, `setInterval` và `AppState`
* **Vấn đề:** Đăng ký lắng nghe `AppState.addEventListener`, `BackHandler`, `NetInfo` hoặc WebSocket trong `useEffect` nhưng quên trả về hàm `return () => subscription.remove()`.
* **Hậu quả:** Mỗi lần người dùng mở đi mở lại màn hình, một listener mới lại bám chặt vào bộ nhớ RAM và chạy trùng lặp logic nhiều lần.

### 2. Cạm bẫy đánh giá hiệu năng khi đang bật chế độ Debug
* **Lưu ý:** Chế độ Development/Debug chạy chậm hơn bản Release rất nhiều do bật các kiểm tra dev và không bật tối ưu mã. **Luôn đo hiệu năng thực tế trên bản Release APK** trên máy Android thật!

---

## 💡 5 QUY TẮC VÀNG VỀ HIỆU NĂNG & GỠ LỖI ANDROID
1. **Đo trước khi tối ưu:** Luôn tách bạch lỗi thuộc **JS Thread** hay **UI Thread** bằng Perf Monitor & React Profiler.
2. **Dùng `expo-image` kèm `recyclingKey`:** Chấm dứt hoàn toàn hiện tượng chớp ảnh cũ khi cuộn nhanh trong `FlashList`/`FlatList`.
3. **Loại bỏ `console.log` ở bản Production:** Bảo vệ JS Thread khỏi độ trễ không đáng có.
4. **Kiểm tra Memory Leak bằng Android Studio Profiler:** Đặc biệt sau khi điều hướng qua lại một màn hình nặng 10 lần liên tiếp.
5. **Tích hợp Sentry / Firebase Crashlytics ngay từ ngày đầu:** Tự động nhận stacktrace chi tiết kèm model máy Android và phiên bản OS mỗi khi người dùng thật bị crash.
