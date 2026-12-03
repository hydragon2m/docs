## I. KHÁI QUÁT (OVERVIEW)

### 1. Tại sao Push Notifications & Deep Linking là kỹ năng bắt buộc của Middle Mobile?
Trong ứng dụng sản phẩm thực tế (thương mại điện tử, ngân hàng, giao đồ ăn), **Push Notification** là kênh giữ chân người dùng quan trọng nhất. Tuy nhiên, triển khai thông báo trên Android có nhiều lớp phức tạp hơn web rất nhiều:
* Phải đi qua hạ tầng **Firebase Cloud Messaging (FCM)** của Google.
* Phải xử lý đầy đủ **3 trạng thái vòng đời ứng dụng**: **Foreground** (đang mở app), **Background** (app chạy ngầm), và **Killed / Quit** (người dùng đã vuốt tắt hẳn app).
* Khi người dùng bấm vào thông báo, app phải tự động điều hướng thẳng vào đúng màn hình chi tiết (ví dụ `/orders/ORD-999`) thông qua **Deep Linking / Android App Links**.

```mermaid
sequenceDiagram
    autonumber
    participant App as App Android (Expo)
    participant FCM as Firebase Cloud Messaging
    participant BE as Backend Server

    App->>FCM: Xin quyền POST_NOTIFICATIONS & Lấy Device Push Token
    FCM-->>App: Trả về FCM Token (ExponentPushToken / fcmToken)
    App->>BE: POST /users/device-token (Lưu Token vào DB)
    Note over BE,FCM: Khi có sự kiện (ví dụ: Đơn hàng đã giao)
    BE->>FCM: Gửi Payload + data { url: "/orders/999" }
    FCM-->>App: Đẩy thông báo xuống máy Android
    App->>App: User bấm vào thông báo -> Expo Router mở /orders/999
```

---

## II. CHI TIẾT KỸ THUẬT (DETAILED DEEP DIVE)

### 1. Đặc thù Push Notification trên Android (Android 8+ & Android 13+)
1. **Runtime Permission (`POST_NOTIFICATIONS` – Android 13 / API 33+):**
   * Từ Android 13 trở đi, ứng dụng **bắt buộc phải xin quyền hiển thị thông báo lúc chạy** (tương tự iOS). Nếu bỏ qua bước này, mọi thông báo gửi từ FCM sẽ bị hệ điều hành âm thầm chặn.
2. **Notification Channels (Bắt buộc từ Android 8 / API 26+):**
   * Android phân loại thông báo theo từng kênh (ví dụ: `order-updates` mức độ `MAX` có âm thanh + rung; `promotions` mức độ `LOW` im lặng).
   * Nếu không khai báo Notification Channel, thông báo có thể không phát âm thanh hoặc không hiện dạng heads-up banner.
3. **Phân biệt `notification` payload và `data` payload:**
   * `notification`: Hệ điều hành Android tự động hiển thị trên thanh trạng thái khi app ở Background/Killed.
   * `data`: Dữ liệu ẩn kèm theo (như `orderId`, `deepLinkUrl`) để code React Native đọc và điều hướng khi người dùng chạm vào thông báo.

### 2. Deep Linking & Android App Links
* **Custom URL Scheme (`myapp://orders/999`):** Dễ cấu hình trong `app.json` (`"scheme": "myapp"`), dùng tốt cho nội bộ app và OAuth callback, nhưng không mở được trình duyệt dự phòng nếu máy chưa cài app.
* **Android App Links (`https://shop.example.com/orders/999`):** Chuẩn Production. Khi user bấm link HTTPS từ Zalo/Email, Android tự động mở thẳng app thay vì Chrome. Yêu cầu đặt file xác thực `/.well-known/assetlinks.json` (chứa chữ ký `SHA-256` của Keystore Android) trên tên miền web.

---

## III. VÍ DỤ MINH HỌA VÀ PHÂN TÍCH CODE (CODE EXAMPLES & ANALYSIS)

### 1. Thiết lập Notification Channel, Xin quyền & Điều hướng khi bấm thông báo
```typescript
// File: src/services/notifications.ts
import * as Notifications from 'expo-notifications';
import * as Device from 'expo-device';
import { Platform } from 'react-native';

// Cấu hình cách hiển thị thông báo khi app đang mở (Foreground)
Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowAlert: true,
    shouldPlaySound: true,
    shouldSetBadge: true,
    shouldShowBanner: true,
    shouldShowList: true,
  }),
});

export async function registerForAndroidPushNotifications(): Promise<string | null> {
  if (!Device.isDevice) {
    console.warn('Push Notification cần chạy trên máy Android thật hoặc Emulator có Google Play Services.');
    return null;
  }

  // 1. Bắt buộc tạo Notification Channel trên Android 8+
  if (Platform.OS === 'android') {
    await Notifications.setNotificationChannelAsync('orders', {
      name: 'Cập nhật đơn hàng',
      importance: Notifications.AndroidImportance.MAX,
      vibrationPattern: [0, 250, 250, 250],
      lightColor: '#2563EB',
    });
  }

  // 2. Xin quyền POST_NOTIFICATIONS (Android 13+)
  const { status: existingStatus } = await Notifications.getPermissionsAsync();
  let finalStatus = existingStatus;
  if (existingStatus !== 'granted') {
    const { status } = await Notifications.requestPermissionsAsync();
    finalStatus = status;
  }

  if (finalStatus !== 'granted') return null;

  // 3. Lấy Device Token (FCM Token gốc hoặc Expo Push Token)
  const tokenData = await Notifications.getDevicePushTokenAsync();
  return tokenData.data;
}
```

### 2. Lắng nghe sự kiện bấm thông báo ở cả 3 trạng thái app (`app/_layout.tsx`)
```tsx
import { useEffect } from 'react';
import * as Notifications from 'expo-notifications';
import { router } from 'expo-router';

export function useNotificationDeepLink() {
  useEffect(() => {
    // 1. Xử lý trường hợp App bị Killed (tắt hẳn) rồi mới mở lên từ thông báo
    Notifications.getLastNotificationResponseAsync().then((response) => {
      const url = response?.notification.request.content.data?.url as string | undefined;
      if (url) router.push(url as any);
    });

    // 2. Xử lý trường hợp App đang ở Foreground hoặc Background
    const sub = Notifications.addNotificationResponseReceivedListener((response) => {
      const url = response.notification.request.content.data?.url as string | undefined;
      if (url) router.push(url as any);
    });

    return () => sub.remove();
  }, []);
}
```

---

## IV. LƯU Ý, CẠM BẪY VÀ QUY TẮC CỐT LÕI (PITFALLS & BEST PRACTICES)

### 1. Cạm bẫy quên file `google-services.json` khi build Android
* **Vấn đề:** Trên Android, FCM bắt buộc phải có file `google-services.json` tải từ Firebase Console và khai báo trong `app.json` (`android.googleServicesFile`).
* **Hậu quả:** App chạy dev với Expo Go không báo lỗi, nhưng khi build `.apk` chạy thật thì `getDevicePushTokenAsync()` crash hoặc không bao giờ nhận được thông báo.

### 2. Cạm bẫy rò rỉ token khi người dùng Đăng xuất
* **Vấn đề:** User A đăng xuất trên máy Android, User B đăng nhập trên cùng máy đó nhưng Backend vẫn giữ `fcmToken` gắn với User A.
* **Hậu quả:** Thông báo riêng tư (số dư, đơn hàng) của User A vẫn bắn thẳng vào máy User B!
* ✅ *Best practice:* Luôn gọi API hủy liên kết `DELETE /users/device-token` khi người dùng bấm Đăng xuất.

---

## 💡 5 QUY TẮC VÀNG VỀ PUSH NOTIFICATIONS & DEEP LINKING
1. **Luôn tạo Notification Channel trên Android:** Phân rõ kênh quan trọng (`MAX`) và kênh tiếp thị (`DEFAULT`/`LOW`) để người dùng tùy chỉnh mà không tắt luôn toàn bộ thông báo app.
2. **Xử lý đủ 3 trạng thái app:** Đừng quên `getLastNotificationResponseAsync()` cho trạng thái Killed (Cold Start).
3. **Cấu hình `google-services.json` chuẩn theo từng môi trường:** Tách riêng project Firebase cho Staging và Production.
4. **Dùng Android App Links (`https://`) cho Production:** Đảm bảo có file `assetlinks.json` khớp mã SHA-256 của Google Play App Signing.
5. **Gỡ bỏ Device Token khi Logout:** Tránh tuyệt đối sự cố gửi nhầm thông báo sang tài khoản khác trên cùng thiết bị.
