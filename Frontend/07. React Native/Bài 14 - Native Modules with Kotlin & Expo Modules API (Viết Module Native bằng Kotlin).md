## I. KHÁI QUÁT (OVERVIEW)

### 1. Khi nào lập trình viên React Native cần tự viết Native Module bằng Kotlin?
95% tính năng thông thường đã có sẵn trong **Expo SDK** hoặc cộng đồng. Nhưng trong các dự án doanh nghiệp thực tế tại Việt Nam và quốc tế, bạn sẽ sớm gặp 5% tình huống đặc thù mà không có thư viện npm nào hỗ trợ sẵn:
* Tích hợp **SDK thanh toán nội địa / eKYC / đọc thẻ CCCD gắn chip NFC** do đối tác chỉ cung cấp file `.aar` (Android) / `.xcframework` (iOS).
* Kết nối **máy in hóa đơn nhiệt Bluetooth**, máy quét mã vạch công nghiệp Android (Zebra, Sunmi).
* Thực hiện tác vụ tính toán cực nặng (xử lý ảnh, mã hóa) cần chạy trực tiếp bằng **Kotlin / C++**.

Với **Expo Modules API** (chạy trực tiếp trên **JSI** của Kiến trúc mới), việc viết một Native Module bằng **Kotlin** đã trở nên cực kỳ ngắn gọn, an toàn kiểu dữ liệu (Type-safe) và dễ bảo trì hơn rất nhiều so với cách viết Bridge Java cũ.

```mermaid
flowchart LR
    TS["Code TypeScript (React Native)<br/>DeviceInfo.getBatteryLevel()"] -->|"Gọi trực tiếp qua JSI"| Module["Expo Module (Kotlin)<br/>class DeviceInfoModule : Module()"]
    Module -->|"Truy cập Android SDK"| OS["Android OS APIs<br/>(BatteryManager, NFC, Bluetooth...)"]
    OS -->|"Trả kết quả trực tiếp"| TS
```

---

## II. CHI TIẾT KỸ THUẬT (DETAILED DEEP DIVE)

### 1. Kiến trúc của một Local Expo Module
Bạn có thể tạo một Native Module cục bộ nằm ngay trong dự án bằng 1 lệnh duy nhất:
```bash
npx create-expo-module@latest --local
```
Lệnh này tự động tạo cấu trúc thư mục `modules/<ten-module>/` gồm:
* `index.ts`: Giao diện TypeScript xuất ra cho app React Native gọi.
* `android/src/main/java/.../<TenModule>.kt`: Mã nguồn Native Android viết bằng **Kotlin**.
* `ios/<TenModule>.swift`: Mã nguồn Native iOS viết bằng **Swift** (nếu cần hỗ trợ song song).
* `expo-module.config.json`: File đăng ký để Expo tự động liên kết (Autolinking) vào Gradle mà không cần chỉnh tay `MainApplication.kt`.

### 2. Các khối xây dựng (DSL) chính trong Kotlin Expo Module
* **`Name("...")`:** Tên định danh duy nhất của module để JS tìm thấy qua `requireNativeModule`.
* **`Function("...")`:** Hàm chạy **đồng bộ (Synchronous)** qua JSI — trả về giá trị ngay lập tức (thích hợp cho đọc cấu hình, trạng thái nhẹ).
* **`AsyncFunction("...")`:** Hàm chạy **bất đồng bộ (Asynchronous)** trả về `Promise` trong JS — bắt buộc dùng cho tác vụ I/O, Bluetooth, mạng hoặc tác vụ nặng để không làm đơ UI Thread.
* **`Events("onBatteryChange")` + `sendEvent(...)`:** Bắn sự kiện real-time từ Android Native ngược lên React Native (ví dụ: sự kiện quét thẻ NFC, sự kiện máy in hết giấy).

---

## III. VÍ DỤ MINH HỌA VÀ PHÂN TÍCH CODE (CODE EXAMPLES & ANALYSIS)

### 1. Viết Native Module đọc dung lượng Pin & Trạng thái sạc từ Android OS bằng Kotlin
```kotlin
// File: modules/android-battery/android/src/main/java/expo/modules/androidbattery/AndroidBatteryModule.kt
package expo.modules.androidbattery

import android.content.Context
import android.os.BatteryManager
import expo.modules.kotlin.modules.Module
import expo.modules.kotlin.modules.ModuleDefinition

class AndroidBatteryModule : Module() {
  override fun definition() = ModuleDefinition {
    // 1. Khai báo tên Module (phải khớp với requireNativeModule ở TypeScript)
    Name("AndroidBattery")

    // 2. Hàm đồng bộ qua JSI: Đọc phần trăm pin trực tiếp từ Android BatteryManager
    Function("getBatteryLevel") {
      val context = appContext.reactContext
        ?: throw Exception("Android Context chưa sẵn sàng")

      val batteryManager = context.getSystemService(Context.BATTERY_SERVICE) as BatteryManager
      batteryManager.getIntProperty(BatteryManager.BATTERY_PROPERTY_CAPACITY)
    }

    // 3. Hàm bất đồng bộ trả về Promise cho JS
    AsyncFunction("isChargingAsync") {
      val context = appContext.reactContext
        ?: throw Exception("Android Context chưa sẵn sàng")

      val batteryManager = context.getSystemService(Context.BATTERY_SERVICE) as BatteryManager
      batteryManager.isCharging
    }
  }
}
```

### 2. Tạo lớp bọc TypeScript an toàn kiểu dữ liệu (`modules/android-battery/index.ts`)
```typescript
import { requireNativeModule } from 'expo-modules-core';

interface AndroidBatteryNativeModule {
  getBatteryLevel(): number;
  isChargingAsync(): Promise<boolean>;
}

const AndroidBattery = requireNativeModule<AndroidBatteryNativeModule>('AndroidBattery');

export function getBatteryLevel(): number {
  return AndroidBattery.getBatteryLevel();
}

export async function isCharging(): Promise<boolean> {
  return AndroidBattery.isChargingAsync();
}
```

### 3. Sử dụng trực tiếp trong màn hình React Native
```tsx
import React, { useEffect, useState } from 'react';
import { Text, View } from 'react-native';
import { getBatteryLevel, isCharging } from '../modules/android-battery';

export function BatteryStatusCard() {
  const [charging, setCharging] = useState(false);
  // Gọi đồng bộ trực tiếp qua JSI không cần await
  const level = getBatteryLevel();

  useEffect(() => {
    isCharging().then(setCharging);
  }, []);

  return (
    <View>
      <Text>Pin Android hiện tại: {level}%</Text>
      <Text>Trạng thái: {charging ? 'Đang sạc' : 'Không sạc'}</Text>
    </View>
  );
}
```

---

## IV. LƯU Ý, CẠM BẪY VÀ QUY TẮC CỐT LÕI (PITFALLS & BEST PRACTICES)

### 1. Cạm bẫy chạy Expo Go với Local Native Module
* **Vấn đề:** Expo Go là app đóng gói sẵn, nó **không chứa mã Kotlin bạn vừa tự viết**.
* **Cách chạy đúng:** Luôn chạy bằng Development Build (`npx expo run:android`) để Gradle biên dịch mã Kotlin vào app Android của bạn.

### 2. Cạm bẫy chặn Main Thread trong Kotlin
* **Vấn đề:** Dùng `Function(...)` (đồng bộ) để thực hiện quét Bluetooth hoặc đọc file lớn.
* **Hậu quả:** Làm đóng băng toàn bộ màn hình Android và dễ gây lỗi hệ thống **ANR (Application Not Responding)**.
* ✅ *Best practice:* Mọi tác vụ có thời gian chạy > 16ms đều phải dùng **`AsyncFunction`** hoặc Kotlin Coroutines (`Dispatchers.IO`).

---

## 💡 5 QUY TẮC VÀNG KHI VIẾT NATIVE MODULE ANDROID
1. **Dùng Expo Modules API (Kotlin) thay vì Bridge Java cũ:** Code ngắn hơn 70%, chạy thẳng trên JSI và tự động kiểm tra kiểu dữ liệu giữa TS và Kotlin.
2. **Không bao giờ block Main Thread:** Chỉ dùng `Function` đồng bộ cho thao tác tức thì; dùng `AsyncFunction` cho I/O và tác vụ nặng.
3. **Luôn xử lý `null` an toàn trong Kotlin:** Kiểm tra `appContext.reactContext` và `currentActivity` trước khi gọi API Android để tránh `NullPointerException` gây crash app.
4. **Đóng gói file `.aar` của đối tác vào `android/libs/`:** Khai báo trong `build.gradle` của module cục bộ thay vì nhét bừa vào root `android/`.
5. **Chỉ viết Native Module khi thật sự cần:** Luôn kiểm tra Expo SDK và React Native Directory trước để tránh tự bảo trì code native không cần thiết.
