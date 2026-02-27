# Báo cáo Phân tích Mã nguồn & Kiến trúc Dự án VFDashboard

## 1. Giới thiệu tổng quan
**VFDashboard** (VinFast Dashboard - VF9 Club Edition) là một dự án mã nguồn mở cung cấp giao diện bảng điều khiển cho người sử dụng xe điện VinFast. Dự án đóng vai trò như một "Digital Twin" (Bản sao kỹ thuật số), hiển thị trực quan và the thời gian thực các thông tin về tình trạng xe như: % pin, quãng đường, tốc độ, áp suất lốp, tình trạng cửa xe, v.v.

Dự án này là hoàn toàn phi lợi nhuận, không lưu trữ dữ liệu người dùng (toàn bộ dữ liệu nằm trên thiết bị/trình duyệt và gọi trực tiếp qua hệ thống VinFast), được phát triển bởi cộng đồng VF9 Club Vietnam.

## 2. Công nghệ (Tech Stack)
Dự án sử dụng các công nghệ Web hiện đại, tối ưu cho cả giao diện máy tính và thiết bị di động:
- **Framework Chính:** **Astro 5** (chạy chế độ SSR trên Cloudflare).
- **Giao diện Người dùng:** **React 19** kết hợp với **Tailwind CSS v4** cho styling.
- **Quản lý trạng thái (State Management):** **Nanostores** (`@nanostores/react`) - phù hợp tuyệt vời cho kiến trúc Island của Astro.
- **Bản đồ:** Tích hợp `react-leaflet` và `leaflet`.
- **Giao tiếp Thời gian thực (Real-time):** Giao thức **MQTT qua WebSocket** (`mqtt.js`) kết nối thẳng tới AWS IoT Core của VinFast để stream dữ liệu telemetry (nhanh, độ trễ ~500ms).
- **Lưu trữ Caches:** **Cloudflare KV** (lưu telemetry aliases).
- **Môi trường Deploy Khuyến nghị:** Cloudflare Pages (với Astro Cloudflare adapter).

## 3. Kiến trúc dự án (Project Structure)
Dự án theo chuẩn cấu trúc của Astro 5.
### `/src/`
Nơi chứa toàn bộ mã nguồn của Frontend và API:
- `pages/`: 
  - `index.astro`, `login.astro`: Giao diện chính và trang đăng nhập theo chuẩn Astro.
  - `api/`: Các endpoint API của Astro SSR đóng vai trò trung gian/xử lý.
- `components/`: Các React Component chia UI thành các khối riêng biệt (Island):
  - `DigitalTwin.jsx`, `CarStatus.jsx`, `TireCard.jsx`: Hiển thị trạng thái xe.
  - `DashboardApp.jsx`, `VehicleHeader.jsx`: Layout và Control.
  - `ChargingHistory.jsx`, `TelemetryDrawer.jsx`: Các Modal / Drawer phân tích sâu.
- `services/`: 
  - `api.js`: File cực kỳ quan trọng, wrap các REST HTTP Request lên server VinFast (hoặc qua proxy).
  - `mqttClient.js`: Xử lý luồng kết nối WebSocket/MQTT, subscribe topic đẩy dữ liệu real-time.
- `stores/`: Chứa state management bằng `nanostores`: `authStore.ts`, `vehicleStore.ts`, `mqttStore.ts`, `chargingHistoryStore.ts`.
- `layouts/`, `styles/`, `utils/`, `config/`, `constants/`: Cấu hình, tiện ích và CSS toàn cục.

### Các thư mục Proxy
Xung quanh dự án gốc là một hệ sinh thái **"Multi-Proxy Routing"** để bypass Rate Limit (429 Too Many Requests) hoặc CORS của VinFast Server:
- `cf-worker-proxy-X` (Thường từ 1 đến 2): Proxy chạy trên Cloudflare Workers.
- `vercel-proxy` (Từ proxy gốc tới `vercel-proxy-9`): Proxy chạy trên Vercel Edge / Serverless Functions.
- `vps-proxy`: Proxy chạy trên một VPS cá nhân bằng Node.js.
Hệ thống Frontend sẽ Rotate/Fail-over qua các Proxy này nếu như IP kết nối bị chặn/giới hạn tần suất bởi WAF của VinFast.

## 4. Các tính năng chính (Key Features)
1. **Đăng nhập & Xác thực:** 
   - Sử dụng cơ chế Auth0 chuẩn của VinFast.
   - Credentials (thông tin) được redirect chứ không bị lưu lại, đảm bảo tính bảo mật.
2. **Theo dõi Telemetry Qua MQTT:**
   - Hoàn toàn thời gian thực. Bỏ polling truyền thống, dùng MQTT qua WebSocket.
   - Thể hiện trạng thái đóng/mở cửa, pin, điều hoà qua mô hình **Bản sao kỹ thuật số** (Digital Twin) trên React.
3. **Quản lý nhiều xe (Multi-Vehicle):**
   - Hỗ trợ đổi xe qua lại không độ trễ do được lưu cache trạng thái trên Client.
4. **Lịch sử sạc & Phân tích chuyên sâu:**
   - Xem lại các chu kỳ sạc.
   - Hiển thị đầy đủ thông số lỗi (Warning Alerts) như áp suất lốp, cảnh báo xâm nhập.

## 5. Đánh giá bảo mật và hiệu năng
- **Bảo mật:** Theo đánh giá nhanh, do hệ thống không thực sự sở hữu Backend database để lưu mật khẩu (tất cả chỉ là Proxy pass-through về server VinFast) nên đảm bảo an toàn nếu chủ kho lưu chuyển mã nguồn không sửa đổi chèn mã độc.
- **Hiệu năng:** Khá tốt nhờ sử dụng **Astro SSR** giúp render giao diện ban đầu siêu nhẹ. React chỉ được hydrate khi cần thiết. Việc cập nhật UI bằng Nanostore + MQTT Event rất mượt đối với việc thay đổi UI liên tục.

## 6. Kết luận
Dự án được xây dựng rất chỉnh chu, cấu trúc rõ ràng và ứng dụng công nghệ cực kỳ hiện đại (Astro 5 + React 19 + MQTT WebSocket + Multi-Cloud Proxy). Mã nguồn có thể là nguồn tham khảo lý tưởng cho các hệ thống theo dõi thiết bị IoT thời gian thực, hoặc làm app Dashboard cho xe cá nhân.
