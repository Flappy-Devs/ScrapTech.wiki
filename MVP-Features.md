# 🗑️ MVP - Hệ Thống Thu Gom Phế Liệu

> **Wiki này mô tả Sản Phẩm Tối Thiểu Dùng Được (MVP)** cho nền tảng kết nối người bán phế liệu với đơn vị thu mua, sử dụng Impact-Effort Matrix để xác định ưu tiên tính năng.

---

## 📋 Mục Lục

1. [Tổng Quan Sản Phẩm](#1-tổng-quan-sản-phẩm)
2. [Danh Sách Toàn Bộ Tính Năng](#2-danh-sách-toàn-bộ-tính-năng)
3. [Impact-Effort Matrix](#3-impact-effort-matrix)
4. [Tính Năng Cốt Lõi MVP](#4-tính-năng-cốt-lõi-mvp)
5. [Lý Do Lựa Chọn](#5-lý-do-lựa-chọn)
6. [Lộ Trình Phát Triển](#6-lộ-trình-phát-triển)

---

## 1. Tổng Quan Sản Phẩm

### Vấn Đề Cần Giải Quyết

Việc bán phế liệu hiện nay còn nhiều bất cập:
- Người bán không biết **giá thị trường** tại thời điểm hiện tại
- Khó **đặt lịch** thu mua linh hoạt, phải chờ xe đi qua
- Không có **minh bạch** về loại phế liệu và giá cả
- Thiếu **kết nối trực tiếp** giữa người bán và đơn vị thu mua uy tín

### Đối Tượng Người Dùng

| Nhóm | Mô tả |
|------|-------|
| 🏠 **Người bán** | Hộ gia đình, văn phòng có phế liệu cần bán | 
| 🚛 **Đơn vị thu mua/admin** | Vựa ve chai, công ty tái chế |
---

## 2. Danh Sách Toàn Bộ Tính Năng

### Nhóm A — Đặt Lịch Thu Gom *(Tính năng cốt lõi theo yêu cầu)*

| ID | Tính Năng | Mô Tả |
|----|-----------|-------|
| A1 | 📸 **Chụp ảnh phế liệu** | Người dùng chụp hoặc tải ảnh phế liệu cần bán |
| A2 | 🗂️ **Chọn loại phế liệu** | Phân loại: sắt, nhôm, đồng, giấy, nhựa, điện tử... |
| A3 | 💰 **Xem giá phế liệu real-time** | Hiển thị bảng giá thu mua tại thời điểm đặt lịch |
| A4 | 📅 **Hẹn giờ thu mua** | Chọn ngày, khung giờ phù hợp |
| A5 | 📍 **Chọn địa chỉ thu mua** | Nhập hoặc dùng GPS tự động lấy vị trí |

### Nhóm B — Quản Lý Tài Khoản

| ID | Tính Năng | Mô Tả |
|----|-----------|-------|
| B1 | 🔐 **Đăng ký / Đăng nhập** | Xác thực qua số điện thoại (OTP) |
| B2 | 👤 **Hồ sơ người dùng** | Tên, địa chỉ, lịch sử giao dịch |
| B3 | 📒 **Sổ địa chỉ** | Lưu nhiều địa chỉ thu gom thường dùng |

### Nhóm C — Theo Dõi & Thông Báo

| ID | Tính Năng | Mô Tả |
|----|-----------|-------|
| C1 | 🔔 **Thông báo xác nhận lịch** | Push notification khi lịch được xác nhận |
| C2 | 🚛 **Theo dõi trạng thái đơn** | Chờ xác nhận → Đã xác nhận → Đang đến → Hoàn thành |
| C3 | ⏰ **Nhắc nhở trước giờ thu** | Gửi nhắc nhở 1 giờ trước lịch hẹn |
| C4 | 📲 **Thông báo thay đổi giá** | Cảnh báo khi giá phế liệu biến động mạnh |

### Nhóm D — Thanh Toán & Giao Dịch

| ID | Tính Năng | Mô Tả |
|----|-----------|-------|
| D1 | 🧾 **Lịch sử giao dịch** | Xem lại các lần bán, số tiền nhận được |
| D2 | 💳 **Thanh toán điện tử** | Chuyển khoản qua ví điện tử / ngân hàng |
| D3 | 🏅 **Tích điểm thưởng** | Điểm tích lũy đổi ưu đãi cho người bán thường xuyên |

### Nhóm E — Đánh Giá & Cộng Đồng

| ID | Tính Năng | Mô Tả |
|----|-----------|-------|
| E1 | ⭐ **Đánh giá đơn vị thu mua** | Rating và nhận xét sau mỗi lần giao dịch |
| E2 | 💬 **Chat với đơn vị thu mua** | Nhắn tin trực tiếp để thỏa thuận chi tiết |
| E3 | 📰 **Tin tức tái chế** | Bài viết về môi trường, hướng dẫn phân loại rác |

### Nhóm F — Quản Trị Hệ Thống

| ID | Tính Năng | Mô Tả |
|----|-----------|-------|
| F1a | 📋 **Danh sách đơn hàng** | App xem toàn bộ đơn: lọc theo ngày, trạng thái, khu vực |
| F1b | 🔍 **Chi tiết đơn hàng** | Xem ảnh phế liệu, loại, ước tính khối lượng, thông tin người đặt + địa chỉ, giờ hẹn + bản đồ lộ trình, lịch sử thay đổi trạng thái |
| F1c | ✅ **Xác nhận / Từ chối đơn** | Admin duyệt hoặc từ chối đơn, có thể chỉnh sửa giờ hẹn khi xác nhận |
| F1d | 🔄 **Cập nhật trạng thái đơn** | Đánh dấu "Đang đến" và "Hoàn thành" theo tiến trình thực tế |
| F2 | 💹 **Quản lý bảng giá** | Cập nhật giá theo thị trường, theo khu vực |
| F3 | 🗺️ **Quản lý vùng phục vụ** | Định nghĩa vùng hoạt động của từng đơn vị thu mua |

---

## 3. Impact-Effort Matrix

Ma trận phân loại tính năng theo **Tác động đến người dùng** (Impact) và **Nỗ lực phát triển** (Effort):

```
    HIGH IMPACT
         │
   Quick │ Strategic
    Wins │  Bets
  ───────┼───────────
   Small │  Time
  Tasks  │ Sinks
         │
    LOW IMPACT
    
  LOW EFFORT ──── HIGH EFFORT
```

### Bảng Đánh Giá Chi Tiết

| ID | Tính Năng | Impact (1-5) | Effort (1-5) | Phân Loại | MVP? |
|----|-----------|:---:|:---:|-----------|:---:|
| **A1** | Chụp ảnh phế liệu | 5 | 2 | 🟢 Quick Win | ✅ |
| **A2** | Chọn loại phế liệu | 5 | 2 | 🟢 Quick Win | ✅ |
| **A3** | Xem giá real-time | 5 | 3 | 🟢 Quick Win | ✅ |
| **A4** | Hẹn giờ thu mua | 5 | 3 | 🟢 Quick Win | ✅ |
| **A5** | Chọn địa chỉ (GPS) | 5 | 2 | 🟢 Quick Win | ✅ |
| **B1** | Đăng ký / Đăng nhập | 5 | 2 | 🟢 Quick Win | ✅ |
| **C1** | Thông báo xác nhận | 5 | 2 | 🟢 Quick Win | ✅ |
| **C2** | Theo dõi trạng thái | 4 | 3 | 🟢 Quick Win | ✅ |
| **F2** | Quản lý bảng giá | 5 | 3 | 🟢 Quick Win | ✅ |
| **B2** | Hồ sơ người dùng | 3 | 2 | 🟡 Small Task | ✅ |
| **D1** | Lịch sử giao dịch | 4 | 2 | 🟢 Quick Win | ✅ |
| **E1** | Đánh giá thu mua | 4 | 2 | 🟢 Quick Win | ✅ |
| **C3** | Nhắc nhở trước giờ | 3 | 2 | 🟡 Small Task | ⬜ |
| **B3** | Sổ địa chỉ | 3 | 2 | 🟡 Small Task | ⬜ |
| **E2** | Chat với thu mua | 4 | 4 | 🔵 Strategic Bet | ⬜ |
| **D2** | Thanh toán điện tử | 4 | 4 | 🔵 Strategic Bet | ⬜ |
| **D3** | Tích điểm thưởng | 3 | 3 | 🔵 Strategic Bet | ⬜ |
| **C4** | Thông báo biến động giá | 3 | 3 | 🔵 Strategic Bet | ⬜ |
| **F1a** | Danh sách đơn hàng (app) | 5 | 2 | 🟢 Quick Win | ✅ |
| **F1b** | Chi tiết đơn hàng | 5 | 3 | 🟢 Quick Win | ✅ |
| **F1c** | Xác nhận / Từ chối / Chỉnh giờ | 5 | 3 | 🟢 Quick Win | ✅ |
| **F1d** | Cập nhật trạng thái đơn | 5 | 2 | 🟢 Quick Win | ✅ |
| **F3** | Quản lý vùng phục vụ | 3 | 4 | 🔴 Time Sink | ⬜ |
| **E3** | Tin tức tái chế | 2 | 3 | 🔴 Time Sink | ⬜ |

### Biểu Đồ Ma Trận

```
HIGH IMPACT (5)
     │
  5  │  A3 A4 F1b F1c    A1 A2 A5 B1 C1
     │  F2                D1 E1 F1a F1d
  4  │            E2      C2
     │            D2
  3  │  C4 D3    C3 B3
     │  F3
  2  │         E3
     │
  1  │
     └──────────────────────────────────
LOW  1     2     3     4     5   HIGH
IMPACT             EFFORT
         
  🟢 Quick Win (High Impact, Low Effort)      → ƯU TIÊN NGAY
  🔵 Strategic Bet (High Impact, High Effort) → KẾ HOẠCH SAU
  🟡 Small Task (Low Impact, Low Effort)      → LÀM KHI RẢNH
  🔴 Time Sink (Low Impact, High Effort)      → TRÁNH / BỎ QUA
```

---

## 4. Tính Năng Cốt Lõi MVP

Dựa trên ma trận, MVP bao gồm **16 tính năng** trong góc phần tư **Quick Win** và một số **Small Task** thiết yếu:

### 🎯 Luồng 1 — Người Bán Đặt Lịch Thu Gom

```
[1] Đăng ký/Đăng nhập (B1)
        ↓
[2] Chụp ảnh phế liệu (A1)
        ↓
[3] Chọn loại phế liệu (A2)
        ↓
[4] Xem giá real-time (A3)
        ↓
[5] Chọn địa chỉ + Hẹn giờ (A4, A5)
        ↓
[6] Xác nhận đặt lịch
        ↓
[7] Nhận thông báo xác nhận (C1)
        ↓
[8] Theo dõi trạng thái đơn (C2)
        ↓
[9] Hoàn thành → Đánh giá (E1) + Lịch sử (D1)
```

### 🖥️ Luồng 2 — Admin Xử Lý Đơn Hàng (App)

```
[1] Đăng nhập Admin (B1)
        ↓
[2] Xem danh sách đơn hàng mới (F1a)
    │   Lọc: theo ngày / trạng thái / khu vực
        ↓
[3] Mở chi tiết đơn (F1b)
    │   ├─ Ảnh phế liệu + loại + ước tính khối lượng
    │   ├─ Thông tin người đặt + địa chỉ
    │   ├─ Giờ hẹn + bản đồ lộ trình
    │   └─ Lịch sử thay đổi trạng thái
        ↓
[4] Xác nhận / Từ chối / Chỉnh giờ hẹn (F1c)
    │   → Hệ thống tự gửi thông báo cho người bán (C1)
        ↓
[5] Cập nhật "Đang đến" → "Hoàn thành" (F1d)
    │   → Người bán thấy trạng thái thay đổi real-time (C2)
        ↓
[6] Đơn hoàn thành → Người bán đánh giá (E1)
```

### 📦 Danh Sách Tính Năng MVP

| # | ID | Tính Năng | Lý Do Chọn |
|---|-----|-----------|-----------|
| 1 | B1 | Đăng ký / Đăng nhập (OTP) | Nền tảng bắt buộc cho cả 2 phía |
| 2 | A1 | Chụp ảnh phế liệu | Xác minh loại hàng, giảm tranh chấp |
| 3 | A2 | Chọn loại phế liệu | Định giá chính xác |
| 4 | A3 | Xem giá real-time | Giá trị cốt lõi, tạo sự tin tưởng |
| 5 | A4 | Hẹn giờ thu mua | Tính năng chủ lực của sản phẩm |
| 6 | A5 | Chọn địa chỉ (GPS) | Thiết yếu cho thu mua tại nhà |
| 7 | C1 | Thông báo xác nhận | Trải nghiệm cơ bản, tránh bỏ lỡ |
| 8 | C2 | Theo dõi trạng thái đơn | Minh bạch, giảm lo lắng cho người bán |
| 9 | D1 | Lịch sử giao dịch | Quản lý cá nhân, tạo tin tưởng |
| 10 | E1 | Đánh giá đơn vị thu mua | Kiểm soát chất lượng dịch vụ |
| 11 | F2 | Quản lý bảng giá (Admin) | Đảm bảo dữ liệu giá chính xác |
| 12 | B2 | Hồ sơ người dùng cơ bản | Cần thiết cho quản lý tài khoản |
| 13 | F1a | Danh sách đơn hàng — Web Dashboard | Admin không thể vận hành nếu thiếu tính năng này |
| 14 | F1b | Chi tiết đơn hàng | Cung cấp đủ thông tin để Admin ra quyết định |
| 15 | F1c | Xác nhận / Từ chối / Chỉnh giờ hẹn | Nghiệp vụ cốt lõi của vận hành thu gom |
| 16 | F1d | Cập nhật trạng thái đơn | Đồng bộ thông tin giữa Admin và người bán |

---

## 5. Lý Do Lựa Chọn

### ✅ Vì Sao Chọn Các Tính Năng Này?

#### 1. Giải Quyết Đúng Pain Point Cốt Lõi
> **"Người dùng muốn bán phế liệu nhanh, biết đúng giá, đặt lịch dễ dàng."**

Bộ tính năng A1–A5 giải quyết hoàn toàn pain point này mà không cần bất kỳ tính năng phụ nào.

#### 2. Nguyên Tắc "Đủ Để Hoạt Động"
MVP không cần đẹp — cần **hoạt động được**. Luồng đặt lịch 9 bước ở trên tạo ra giá trị ngay lập tức cho người dùng.

#### 3. Kiểm Chứng Giả Thuyết Kinh Doanh
| Giả thuyết | Tính Năng Kiểm Chứng |
|-----------|---------------------|
| Người dùng sẵn sàng đặt lịch trực tuyến | A4 — Hẹn giờ thu mua |
| Minh bạch giá tăng tỷ lệ chuyển đổi | A3 — Xem giá real-time |
| Ảnh giúp định giá chính xác hơn | A1 — Chụp ảnh |
| Admin có thể xử lý đơn hiệu quả qua app | F1a-F1d — Admin App |

#### 4. Vì Sao Admin Dashboard Là MVP Bắt Buộc

> **Không có Admin Dashboard = hệ thống chỉ nhận đơn nhưng không xử lý được.**

Người bán đặt lịch thành công, nhưng nếu đơn vị thu mua không có công cụ để **thấy đơn → duyệt → cập nhật trạng thái**, toàn bộ luồng phía người dùng sẽ bị "treo" và mất tín nhiệm ngay từ lần đầu.

| Sub-feature | Lý Do Không Thể Thiếu |
|-------------|----------------------|
| F1a — Danh sách đơn | Không thể xử lý đơn nếu không biết đơn nào đang chờ |
| F1b — Chi tiết đơn | Cần ảnh + địa chỉ + giờ hẹn để chuẩn bị xe và nhân sự |
| F1c — Xác nhận / Từ chối | Nghiệp vụ cốt lõi, trigger thông báo cho người bán |
| F1d — Cập nhật trạng thái | Đồng bộ "Đang đến / Hoàn thành" để người bán tin tưởng |

**Tại sao Impact = 5, Effort = 2-3 (không phải 4)?**  
Web dashboard CRUD đơn hàng là tính năng kỹ thuật tương đối đơn giản — không cần AI, không cần tích hợp payment, chỉ cần hiển thị dữ liệu đã có và cho phép thay đổi trạng thái. Effort thấp nhưng tác động vận hành cực kỳ cao.

#### 5. Tính Năng Bị Loại & Lý Do

| Tính Năng | Lý Do Loại Khỏi MVP |
|-----------|---------------------|
| 💳 Thanh toán điện tử | Có thể thanh toán tiền mặt trực tiếp, không cần tích hợp phức tạp |
| 💬 Chat với thu mua | Có thể dùng số điện thoại ban đầu, tích hợp chat tốn effort cao |
| 🏅 Tích điểm thưởng | Chỉ có giá trị khi đã có lượng người dùng đủ lớn |
| 📰 Tin tức tái chế | Không ảnh hưởng đến hành vi đặt lịch của người dùng |
| 🗺️ Quản lý vùng phục vụ | Có thể hard-code vùng phục vụ ban đầu |

---

## 6. Lộ Trình Phát Triển

```
┌──────────────────────────────────────────────────────────┐
│  GIAI ĐOẠN 1 — MVP (Tháng 1-3)                           │
│                                                           │
│  👤 Phía người bán (Mobile App)                           │
│  ✅ Đặt lịch thu gom (A1-A5)                              │
│  ✅ Xác thực & Hồ sơ (B1, B2)                             │
│  ✅ Thông báo & Trạng thái (C1, C2)                        │
│  ✅ Lịch sử + Đánh giá (D1, E1)                           │
│                                                           │
│  📱 Phía Admin / Thu mua (App)                            │
│  ✅ Danh sách đơn hàng (F1a)                              │
│  ✅ Chi tiết đơn hàng (F1b)                               │
│  ✅ Xác nhận / Từ chối / Chỉnh giờ (F1c)                  │
│  ✅ Cập nhật trạng thái đơn (F1d)                         │
│  ✅ Quản lý bảng giá (F2)                                 │
└──────────────────────────────────────────────────────────┘
         ↓ Validate product-market fit
┌──────────────────────────────────────────────────────────┐
│  GIAI ĐOẠN 2 — Growth (Tháng 4-6)                        │
│  🔵 Chat với đơn vị thu mua (E2)                          │
│  🔵 Thanh toán điện tử (D2)                               │
│  🟡 Sổ địa chỉ (B3)                                       │
│  🟡 Nhắc nhở trước giờ (C3)                               │
└──────────────────────────────────────────────────────────┘
         ↓ Scale & Retain
┌──────────────────────────────────────────────────────────┐
│  GIAI ĐOẠN 3 — Scale (Tháng 7-12)                        │
│  🔵 Tích điểm thưởng (D3)                                 │
│  🔵 Thông báo biến động giá (C4)                          │
│  🔴 Quản lý vùng phục vụ (F3)                             │
│  🔴 Tin tức tái chế (E3)                                  │
└──────────────────────────────────────────────────────────┘
```



Flappy-Devs — Hệ Thống Thu Gom Phế Liệu*
