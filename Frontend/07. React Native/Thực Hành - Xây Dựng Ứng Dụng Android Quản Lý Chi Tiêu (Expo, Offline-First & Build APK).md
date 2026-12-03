Bài thực hành này hướng dẫn trọn vẹn quy trình xây dựng một ứng dụng **Android thực tế bằng React Native (Expo + TypeScript)** ở cấp độ Middle: từ cấu hình môi trường Android/ADB, thiết kế điều hướng, tối ưu danh sách, tích hợp phần cứng Android (Camera, Vân tay, nút Back cứng), lưu trữ **Offline-First** cho tới **đóng gói file `.apk`** cài trực tiếp lên điện thoại thật.

---

## I. MỤC TIÊU KỸ THUẬT (ANDROID REACT NATIVE CHECKLIST)

* Thiết lập chuẩn môi trường chạy Android (Android Emulator & máy thật qua `adb`).
* Điều hướng đa tầng bằng **Expo Router** (Bottom Tabs + Stack + Modal) theo chuẩn Material Design Android.
* Tối ưu hiệu năng danh sách dài bằng **`FlatList` / `@shopify/flash-list`** đạt 60 FPS trên máy Android tầm trung.
* Xử lý đặc thù hệ điều hành Android: **`BackHandler`** (bấm nút Back cứng 2 lần để thoát), **`StatusBar` Edge-to-Edge**, **`KeyboardAvoidingView`**, xin quyền Runtime Permissions (`Camera`).
* Lưu trữ **Offline-First** (`expo-sqlite` hoặc `AsyncStorage`/`MMKV`) kết hợp `NetInfo` tự động đồng bộ khi có mạng trở lại.
* Đóng gói **file `.apk`** bằng **EAS Build** (`buildType: "apk"`) và kiểm tra crash bằng `adb logcat`.

---

## II. CHUẨN BỊ MÔI TRƯỜNG ANDROID (BẮT BUỘC NẮM VỮNG)

### 1. Cài đặt SDK & Kết nối thiết bị
1. Cài **Android Studio** $\rightarrow$ vào **SDK Manager** cài **Android SDK Platform (API 34/35)** và **Android SDK Platform-Tools** (`adb`).
2. Thêm biến môi trường (`~/.bashrc` hoặc `~/.zshrc` trên Linux/macOS):
   ```bash
   export ANDROID_HOME=$HOME/Android/Sdk
   export PATH=$PATH:$ANDROID_HOME/emulator:$ANDROID_HOME/platform-tools
   ```
3. Kiểm tra kết nối máy thật (đã bật *Developer Options $\rightarrow$ USB Debugging*) hoặc máy ảo:
   ```bash
   adb devices
   ```

### 2. Khởi tạo dự án Expo + TypeScript
```bash
npx create-expo-app@latest expense-tracker-android --template tabs
cd expense-tracker-android

# Cài các thư viện thiết yếu cho app Android thực tế
npx expo install expo-sqlite expo-image-picker expo-local-authentication \
  @react-native-community/netinfo react-native-reanimated react-native-gesture-handler
```

Chạy trực tiếp trên máy ảo / máy thật Android:
```bash
npx expo run:android
```

---

## III. YÊU CẦU CHỨC NĂNG ỨNG DỤNG "QUẢN LÝ CHI TIÊU (OFFLINE-FIRST)"

1. **Màn hình Khóa sinh trắc học (Biometric Lock):** Khi mở app, cho phép mở khóa bằng **Vân tay / Khuôn mặt Android** (`expo-local-authentication`).
2. **Màn hình Trang chủ (`/(tabs)/index`):**
   * Hiển thị tổng chi tiêu tháng hiện tại + thanh cảnh báo trạng thái mạng (*"Đang Offline – dữ liệu sẽ tự đồng bộ khi có mạng"*).
   * Danh sách 500+ khoản chi tiêu mượt mà, hỗ trợ **vuốt ngang để xóa (Swipe-to-delete)** và **Pull-to-Refresh**.
   * Bấm nút Back cứng của Android ở màn hình Home: hiện Toast *"Bấm lần nữa để thoát ứng dụng"*.
3. **Màn hình Thêm khoản chi (`/add-expense`):**
   * Nhập số tiền, danh mục, ghi chú + nút **Chụp ảnh hóa đơn** từ Camera Android (`expo-image-picker`).
   * Lưu ngay vào **SQLite cục bộ** với cờ `synced = 0` (chạy hoàn hảo kể cả khi tắt Wi-Fi / 4G).
4. **Tự động Đồng bộ nền (Background Sync):** Khi `NetInfo` phát hiện có kết nối Internet trở lại, tự động gửi các bản ghi `synced = 0` lên API và cập nhật `synced = 1`.

---

## IV. CẤU TRÚC THƯ MỤC ĐỀ XUẤT

```text
expense-tracker-android/
├── app/
│   ├── _layout.tsx                 # Root Stack + GestureHandlerRootView + StatusBar
│   ├── (tabs)/
│   │   ├── _layout.tsx             # Bottom Tabs (Home, Thống kê, Cài đặt)
│   │   ├── index.tsx               # Danh sách chi tiêu + BackHandler Android
│   │   └── stats.tsx               # Biểu đồ chi tiêu theo danh mục
│   └── add-expense.tsx             # Modal thêm chi tiêu + Chụp ảnh hóa đơn
├── src/
│   ├── db/
│   │   └── sqlite.ts               # Khởi tạo bảng & CRUD SQLite Offline-First
│   ├── hooks/
│   │   ├── useAndroidBackExit.ts   # Custom hook xử lý nút Back cứng Android
│   │   └── useOfflineSync.ts       # Lắng nghe NetInfo & đồng bộ tự động
│   └── components/
│       └── ExpenseItem.tsx         # React.memo item tối ưu cho FlatList
├── app.json                        # Cấu hình package Android (com.yourname.expense)
└── eas.json                        # Cấu hình build file .apk & .aab
```

---

## V. KHUNG MÃ NGUỒN CỐT LÕI ĐẶC THÙ ANDROID

### 1. Xử lý nút Back cứng trên Android (`src/hooks/useAndroidBackExit.ts`)
```typescript
import { useEffect, useRef } from 'react';
import { BackHandler, Platform, ToastAndroid } from 'react-native';

export function useAndroidBackExit(isHomeFocused: boolean) {
  const lastBackPressed = useRef<number>(0);

  useEffect(() => {
    if (Platform.OS !== 'android' || !isHomeFocused) return;

    const subscription = BackHandler.addEventListener('hardwareBackPress', () => {
      const now = Date.now();
      if (now - lastBackPressed.current < 2000) {
        BackHandler.exitApp();
        return true;
      }
      lastBackPressed.current = now;
      ToastAndroid.show('Nhấn Back lần nữa để thoát ứng dụng', ToastAndroid.SHORT);
      return true; // Chặn hành vi thoát ngay lập tức mặc định
    });

    return () => subscription.remove();
  }, [isHomeFocused]);
}
```

### 2. Chụp ảnh hóa đơn & Xin quyền Camera Android (`app/add-expense.tsx`)
```typescript
import * as ImagePicker from 'expo-image-picker';
import { Alert } from 'react-native';

export async function takeReceiptPhoto(): Promise<string | null> {
  const { status } = await ImagePicker.requestCameraPermissionsAsync();
  if (status !== 'granted') {
    Alert.alert('Thiếu quyền Camera', 'Vui lòng cấp quyền Camera trong Cài đặt Android để chụp hóa đơn.');
    return null;
  }

  const result = await ImagePicker.launchCameraAsync({
    mediaTypes: ['images'],
    quality: 0.7, // Nén ảnh giảm dung lượng lưu trữ & upload
    allowsEditing: true,
  });

  if (result.canceled || !result.assets?.[0]) return null;
  return result.assets[0].uri;
}
```

### 3. Lưu trữ Offline-First bằng SQLite (`src/db/sqlite.ts`)
```typescript
import * as SQLite from 'expo-sqlite';

export interface Expense {
  id: number;
  title: string;
  amount: number;
  category: string;
  receiptUri: string | null;
  synced: number; // 0 = chưa đồng bộ, 1 = đã đồng bộ
  createdAt: string;
}

const db = SQLite.openDatabaseSync('expenses.db');

export function initDatabase() {
  db.execSync(`
    CREATE TABLE IF NOT EXISTS expenses (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      title TEXT NOT NULL,
      amount REAL NOT NULL,
      category TEXT NOT NULL,
      receiptUri TEXT,
      synced INTEGER DEFAULT 0,
      createdAt TEXT NOT NULL
    );
  `);
}

export function insertExpense(title: string, amount: number, category: string, receiptUri: string | null) {
  db.runSync(
    'INSERT INTO expenses (title, amount, category, receiptUri, synced, createdAt) VALUES (?, ?, ?, ?, 0, ?)',
    [title, amount, category, receiptUri, new Date().toISOString()]
  );
}

export function getUnsyncedExpenses(): Expense[] {
  return db.getAllSync<Expense>('SELECT * FROM expenses WHERE synced = 0');
}
```

### 4. Cấu hình đóng gói file `.apk` cài thẳng lên điện thoại Android (`eas.json`)
```json
{
  "cli": { "version": ">= 12.0.0" },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal",
      "android": {
        "buildType": "apk"
      }
    },
    "production": {
      "android": {
        "buildType": "app-bundle"
      }
    }
  }
}
```

Lệnh build file `.apk` để test trên máy Android thật:
```bash
npm install -g eas-cli
eas login
eas build -p android --profile preview
```

> [!TIP]
> **Debug lỗi crash Native trên máy Android thật:**
> Khi cài file `.apk` lên điện thoại mà bị văng app (force close), cắm cáp USB và chạy lệnh sau để xem đúng dòng stacktrace gây crash:
> ```bash
> adb logcat *:E | grep -E "ReactNativeJS|AndroidRuntime"
> ```

---

## VI. TIÊU CHÍ TỰ ĐÁNH GIÁ (RUBRIC ĐẠT CHUẨN MIDDLE MOBILE)

- [ ] App chạy mượt ở **60 FPS** trên máy Android thật/Emulator khi cuộn 500 bản ghi (dùng `React.memo`, `keyExtractor`, `getItemLayout` hoặc `FlashList`).
- [ ] Tắt Wi-Fi/4G hoàn toàn, thêm 3 khoản chi kèm ảnh chụp hóa đơn, tắt hẳn app (force stop) rồi mở lại $\rightarrow$ toàn bộ dữ liệu vẫn còn nguyên trong SQLite.
- [ ] Bật lại mạng $\rightarrow$ `useOfflineSync` tự động kích hoạt và chuyển trạng thái `synced` từ `0` sang `1`.
- [ ] Nút Back cứng Android hoạt động đúng: ở màn hình con thì quay lại, ở màn hình Home thì hiện `ToastAndroid` yêu cầu bấm 2 lần.
- [ ] Build thành công file **`.apk`** qua `eas build -p android --profile preview` (hoặc local `./gradlew assembleRelease`) và cài chạy được độc lập trên điện thoại Android.
