## I. KHÁI QUÁT (OVERVIEW)

### 1. Tại sao nghe gọi Audio/Video phải dùng WebRTC mà không dùng WebSocket/HTTP?
WebSocket và HTTP chạy trên giao thức **TCP**: nếu mất 1 gói tin, TCP bắt dừng toàn bộ luồng để chờ gửi lại (Head-of-Line Blocking) $\rightarrow$ cuộc gọi bị trễ 2–5 giây, méo tiếng và giật đứng hình.

**WebRTC (Web Real-Time Communication)** chạy chủ yếu trên **UDP** (kèm mã hóa bắt buộc DTLS/SRTP), chấp nhận bỏ qua vài khung hình bị mất để giữ độ trễ siêu thấp (**< 150ms**), cho phép hai thiết bị (Web $\leftrightarrow$ Web, Web $\leftrightarrow$ Android, Android $\leftrightarrow$ Android) truyền trực tiếp âm thanh, hình ảnh và dữ liệu theo thời gian thực.

```mermaid
sequenceDiagram
    autonumber
    actor Caller as Người gọi (Web / Android)
    participant Sig as Signaling Server (NestJS Socket.IO)
    participant STUN as STUN / TURN Server
    actor Callee as Người nghe (Android / Web)

    Caller->>STUN: Hỏi địa chỉ IP/Port Public (ICE Gathering)
    STUN-->>Caller: Trả về ICE Candidates
    Caller->>Sig: Gửi SDP Offer (Codec Audio/Video)
    Sig-->>Callee: Chuyển tiếp SDP Offer
    Callee->>STUN: Hỏi địa chỉ IP/Port Public
    STUN-->>Callee: Trả về ICE Candidates
    Callee->>Sig: Gửi SDP Answer
    Sig-->>Caller: Chuyển tiếp SDP Answer
    Caller<<->>Sig: Trao đổi các ICE Candidates qua lại
    Sig<<->>Callee: Trao đổi các ICE Candidates qua lại
    Note over Caller,Callee: Kết nối trực tiếp P2P (hoặc qua TURN Relay) - Độ trễ < 150ms
    Caller<<->>Callee: Luồng Audio / Video mã hóa SRTP (UDP)
```

---

## II. CHI TIẾT KỸ THUẬT (DETAILED DEEP DIVE)

### 1. 4 khái niệm cốt lõi bắt buộc phải thông suốt
1. **Signaling Server (Máy chủ báo hiệu):**
   * WebRTC **không quy định** cách 2 máy tìm thấy nhau ban đầu. Bạn tự dùng **NestJS WebSocket (Socket.IO)** làm "người mai mối" để truyền qua lại 2 thứ: **SDP** và **ICE Candidates**. Sau khi 2 máy nối được với nhau, Signaling Server không phải gánh 1 byte video nào (với mô hình P2P).
2. **SDP (Session Description Protocol – Offer & Answer):**
   * Đoạn văn bản mô tả năng lực media của thiết bị: có bật camera không, dùng codec nào (VP8, H.264, Opus), độ phân giải bao nhiêu. Người gọi tạo **Offer**, người nghe đáp lại **Answer**.
3. **STUN vs TURN Server (Điểm sống còn trên Production):**
   * **STUN (Miễn phí, ví dụ `stun:stun.l.google.com:19302`):** Giúp thiết bị đứng sau router Wi-Fi nhà biết được Public IP/Port của mình để nối P2P trực tiếp (~80% trường hợp thành công).
   * **TURN (Bắt buộc phải có ở Production, ví dụ tự dựng Coturn hoặc dùng Cloudflare/Twilio):** Khi người dùng dùng **4G/5G Symmetric NAT** hoặc **Wi-Fi công ty chặn tường lửa**, 2 máy không thể nối trực tiếp P2P được. TURN Server đóng vai trò trạm trung chuyển (Relay) chuyển tiếp gói tin Audio/Video giữa 2 bên. **Thiếu TURN = 15–20% cuộc gọi thực tế bị đen màn hình và tịt tiếng!**
4. **ICE Candidates (Interactive Connectivity Establishment):**
   * Danh sách mọi "con đường mạng" khả dĩ (IP LAN nội bộ, IP Public từ STUN, IP Relay từ TURN). WebRTC tự động thử từng đường và chọn đường nhanh nhất.

### 2. Kiến trúc gọi 1-1 vs Gọi nhóm (Mesh vs SFU)

| Mô hình | Cách hoạt động | Số người tối đa | Khi nào dùng |
| :--- | :--- | :---: | :--- |
| **P2P Mesh** | Mọi máy nối thẳng tới mọi máy khác ($N-1$ kết nối/người) | **2–4 người** | Gọi 1-1 (Tư vấn, CSKH, hẹn hò). Miễn phí băng thông media (trừ phần qua TURN). |
| **SFU (LiveKit / mediasoup)** | Mỗi máy chỉ upload **1 luồng** lên SFU Server; SFU nhân bản gửi xuống những người còn lại | **5–100+ người** | **Chuẩn Production cho gọi nhóm / phòng họp / Livestream.** Hỗ trợ Simulcast (tự hạ chất lượng video cho máy mạng yếu). |

> [!TIP]
> **Kinh nghiệm thực chiến Production:** Nếu chỉ làm gọi **1-1 đơn giản**, bạn có thể tự code `RTCPeerConnection` + NestJS Socket.IO + Coturn. Nhưng nếu làm **gọi nhóm, chia sẻ màn hình, ghi âm cuộc gọi, hoặc chạy ổn định đa nền tảng Web + Android + iOS**, hãy dùng **LiveKit** (Open-source SFU tự host bằng Docker hoặc LiveKit Cloud) — tiết kiệm hàng tháng trời xử lý edge-case mạng di động!

### 3. Đặc thù nghe gọi trên React Native Android
1. **Thư viện:** Dùng `react-native-webrtc` (cho P2P thuần) hoặc `@livekit/react-native` (cho SFU) — **bắt buộc dùng Development Build (`npx expo run:android`)**, không chạy được trên Expo Go.
2. **Quản lý âm thanh & cảm biến tiệm cận (`react-native-incall-manager`):** Chuyển đổi giữa **Loa trong (Earpiece)** / **Loa ngoài (Speaker)** / **Tai nghe Bluetooth**, và tự tắt màn hình khi người dùng áp điện thoại lên tai.
3. **Đổ chuông cuộc gọi đến khi app Android đang tắt (Killed):** WebSocket sẽ bị Android ngắt khi app chạy nền. Phải gửi **FCM High-Priority Data-Only Message** để đánh thức app và hiển thị màn hình cuộc gọi đến toàn màn hình (dùng `react-native-callkeep` / Android ConnectionService).

---

## III. VÍ DỤ MINH HỌA VÀ PHÂN TÍCH CODE (CODE EXAMPLES & ANALYSIS)

### 1. Backend NestJS Signaling Gateway (`src/call/call.gateway.ts`)
```typescript
import {
  WebSocketGateway,
  SubscribeMessage,
  MessageBody,
  ConnectedSocket,
} from '@nestjs/websockets';
import { Socket } from 'socket.io';

@WebSocketGateway({ cors: { origin: true, credentials: true } })
export class CallGateway {
  // Người gọi gửi SDP Offer vào phòng
  @SubscribeMessage('call:offer')
  handleOffer(@MessageBody() data: { roomId: string; sdp: any }, @ConnectedSocket() client: Socket) {
    client.to(data.roomId).emit('call:offer', { sdp: data.sdp, from: client.id });
  }

  // Người nghe gửi SDP Answer ngược lại
  @SubscribeMessage('call:answer')
  handleAnswer(@MessageBody() data: { roomId: string; sdp: any }, @ConnectedSocket() client: Socket) {
    client.to(data.roomId).emit('call:answer', { sdp: data.sdp, from: client.id });
  }

  // Trao đổi ICE Candidates giữa 2 thiết bị
  @SubscribeMessage('call:ice-candidate')
  handleIce(
    @MessageBody() data: { roomId: string; candidate: any },
    @ConnectedSocket() client: Socket
  ) {
    client.to(data.roomId).emit('call:ice-candidate', { candidate: data.candidate });
  }
}
```

### 2. Frontend Web khởi tạo `RTCPeerConnection` (Kèm hàng đợi ICE tránh race condition)
```typescript
// File: src/lib/webrtc.ts
const rtcConfig: RTCConfiguration = {
  iceServers: [
    { urls: 'stun:stun.l.google.com:19302' },
    // BẮT BUỘC thêm TURN Server cho môi trường Production (4G/5G/Firewall)
    {
      urls: 'turn:turn.yourdomain.com:3478',
      username: 'temporary-hmac-user',
      credential: 'temporary-hmac-password',
    },
  ],
};

export async function createPeerConnection(
  socket: any,
  roomId: string,
  onRemoteStream: (stream: MediaStream) => void
) {
  const pc = new RTCPeerConnection(rtcConfig);
  const pendingCandidates: RTCIceCandidateInit[] = [];

  // 1. Lấy luồng Camera & Mic của thiết bị
  const localStream = await navigator.mediaDevices.getUserMedia({
    video: true,
    audio: { echoCancellation: true, noiseSuppression: true },
  });
  localStream.getTracks().forEach((track) => pc.addTrack(track, localStream));

  // 2. Khi tìm thấy đường mạng ICE mới -> gửi sang đầu kia qua NestJS Signaling
  pc.onicecandidate = (event) => {
    if (event.candidate) {
      socket.emit('call:ice-candidate', { roomId, candidate: event.candidate });
    }
  };

  // 3. Khi nhận được luồng Audio/Video từ người bên kia
  pc.ontrack = (event) => {
    if (event.streams[0]) onRemoteStream(event.streams[0]);
  };

  // 4. Hàm thêm ICE Candidate an toàn (tránh lỗi khi remoteDescription chưa sẵn sàng)
  const addIceCandidateSafe = async (candidate: RTCIceCandidateInit) => {
    if (pc.remoteDescription) {
      await pc.addIceCandidate(new RTCIceCandidate(candidate));
    } else {
      pendingCandidates.push(candidate);
    }
  };

  const flushPendingCandidates = async () => {
    for (const c of pendingCandidates) {
      await pc.addIceCandidate(new RTCIceCandidate(c));
    }
    pendingCandidates.length = 0;
  };

  // 5. Dọn dẹp triệt để khi kết thúc cuộc gọi (tắt đèn camera/mic!)
  const hangUp = () => {
    localStream.getTracks().forEach((track) => track.stop());
    pc.close();
  };

  return { pc, localStream, addIceCandidateSafe, flushPendingCandidates, hangUp };
}
```

---

## IV. LƯU Ý, CẠM BẪY VÀ QUY TẮC CỐT LÕI (PITFALLS & BEST PRACTICES)

### 1. Cạm bẫy thiếu TURN Server ("Ở nhà gọi mượt, ra 4G đen thui")
* **Nguyên nhân:** Ở nhà 2 máy dùng chung Wi-Fi nên nối trực tiếp qua LAN/STUN. Ra ngoài dùng 4G Viettel/Vinaphone có Symmetric NAT $\rightarrow$ không có TURN thì ICE thất bại (`iceConnectionState: 'failed'`).
* ✅ *Best practice:* Luôn cấu hình TURN Server (dùng credential tạm thời sinh theo HMAC, không hardcode mật khẩu TURN cố định ở Client).

### 2. Cạm bẫy chạy trên HTTP (không có HTTPS)
* Trình duyệt **cấm tuyệt đối** gọi `navigator.mediaDevices.getUserMedia()` trên `http://` (chỉ ngoại lệ `localhost`). Mọi môi trường Staging/Production bắt buộc phải có **HTTPS**.

### 3. Cạm bẫy quên `track.stop()` khi gác máy
* Nếu chỉ gọi `pc.close()` mà quên `localStream.getTracks().forEach(t => t.stop())`, đèn báo Camera/Micro trên laptop và điện thoại Android **vẫn tiếp tục sáng đỏ** dù đã thoát màn hình cuộc gọi!

---

## 💡 5 QUY TẮC VÀNG KHI LÀM NGHE GỌI WEBRTC
1. **Production bắt buộc phải có TURN Server:** Đừng bao giờ deploy WebRTC chỉ với mỗi STUN miễn phí của Google.
2. **Dùng P2P cho gọi 1-1, dùng SFU (LiveKit) cho gọi nhóm / sản phẩm nghiêm túc:** Đừng cố tự viết SFU từ đầu.
3. **Luôn có hàng đợi ICE Candidate Queue:** Xử lý trường hợp `ice-candidate` tới trước khi `setRemoteDescription` hoàn tất.
4. **Dọn dẹp toàn bộ Media Tracks (`track.stop()`) khi rời phòng:** Giải phóng phần cứng Camera/Micro và tránh rò rỉ pin trên Android.
5. **Kết hợp FCM High-Priority + CallKeep trên Android:** Để cuộc gọi đến vẫn đổ chuông ngay cả khi người dùng đã tắt app.
