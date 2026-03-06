# 🔄 User Flow – Quy Trình Đặt Lịch Thu Gom Phế Liệu

> Phần này mô tả **luồng tương tác của người dùng (User Flow)** khi sử dụng ứng dụng để tạo yêu cầu thu gom phế liệu.
> User Flow giúp xác định **các bước chính mà người dùng thực hiện**, cũng như cách hệ thống phản hồi trong từng giai đoạn.

---

# 1. Tổng Quan User Flow

User Flow của hệ thống tập trung vào **quy trình đặt lịch thu gom phế liệu**, cho phép người bán:

1. Cung cấp thông tin về phế liệu
2. Xem giá thu mua hiện tại
3. Chọn địa điểm và thời gian thu gom
4. Tạo yêu cầu thu gom cho đơn vị thu mua

Quy trình này được thiết kế để:

* **Đơn giản hóa thao tác cho người dùng**
* **Minh bạch thông tin giá cả**
* **Giảm thời gian xác nhận giữa người bán và đơn vị thu mua**

---

# 2. Sơ Đồ User Flow Tổng Thể

```mermaid
flowchart TD
    A[User mở ứng dụng] --> B[Đăng nhập / Đăng ký]
    
    B --> C[Tạo yêu cầu thu gom]

    C --> D[Chụp hoặc tải ảnh phế liệu]

    D --> E[Chọn loại phế liệu]

    E --> F[Xem giá thu mua hiện tại]

    F --> G[Chọn địa chỉ thu gom]

    G --> H[Chọn thời gian thu gom]

    H --> I[Xác nhận yêu cầu]

    I --> J[Hệ thống tạo đơn thu gom]

    J --> K[Thông báo xác nhận]
```

---

# 3. Các Bước Trong User Flow

## 3.1 Mở Ứng Dụng Và Đăng Nhập

Người dùng mở ứng dụng và thực hiện:

* Đăng nhập vào hệ thống
* Hoặc đăng ký tài khoản mới

Sau khi đăng nhập thành công, người dùng có thể truy cập chức năng **tạo yêu cầu thu gom phế liệu**.

---

## 3.2 Tạo Yêu Cầu Thu Gom

Người dùng chọn chức năng:

**“Đặt lịch thu gom phế liệu”**

Ứng dụng mở giao diện tạo yêu cầu mới.

---

## 3.3 Chụp Hoặc Tải Ảnh Phế Liệu

Người dùng cung cấp hình ảnh phế liệu bằng cách:

* Chụp ảnh trực tiếp từ camera
* Hoặc tải ảnh từ thư viện điện thoại

Ảnh này giúp hệ thống và đơn vị thu mua:

* Nhận diện loại phế liệu
* Đánh giá sơ bộ khối lượng và tình trạng.

---

## 3.4 Chọn Loại Phế Liệu

Người dùng chọn loại phế liệu từ danh sách có sẵn, ví dụ:

* Sắt
* Nhôm
* Đồng
* Giấy
* Nhựa
* Thiết bị điện tử

Thông tin này giúp hệ thống **xác định giá thu mua tương ứng**.

---

## 3.5 Xem Giá Thu Mua Hiện Tại

Sau khi chọn loại phế liệu, hệ thống hiển thị:

* Giá thu mua cập nhật theo thời điểm
* Bảng giá tương ứng với từng loại phế liệu

Thông tin giá được quản lý bởi **Admin Dashboard** và cập nhật theo thị trường.

Điều này giúp người bán:

* Biết trước giá tham khảo
* Quyết định có tiếp tục đặt lịch hay không.

---

## 3.6 Chọn Địa Chỉ Thu Gom

Người dùng cung cấp địa chỉ nơi phế liệu được thu gom bằng một trong hai cách:

* Sử dụng **GPS để lấy vị trí hiện tại**
* Nhập **địa chỉ thủ công**

Địa chỉ này sẽ được lưu trong yêu cầu thu gom để đơn vị thu mua có thể đến đúng vị trí.

---

## 3.7 Chọn Thời Gian Thu Gom

Người dùng chọn:

* Ngày thu gom
* Khung giờ mong muốn

Ví dụ:

* 09:00 – 11:00
* 14:00 – 16:00

Hệ thống chỉ hiển thị các khung giờ **còn khả dụng** để tránh trùng lịch thu gom.

---

## 3.8 Xác Nhận Yêu Cầu

Ứng dụng hiển thị **tóm tắt yêu cầu thu gom**, bao gồm:

* Ảnh phế liệu
* Loại phế liệu
* Giá tham khảo
* Địa chỉ thu gom
* Thời gian hẹn

Người dùng kiểm tra lại thông tin và nhấn **“Xác nhận đặt lịch”**.

---

## 3.9 Hệ Thống Tạo Đơn Thu Gom

Sau khi người dùng xác nhận:

Hệ thống sẽ:

1. Lưu thông tin vào cơ sở dữ liệu
2. Tạo một **Pickup Order**
3. Gửi yêu cầu đến **Admin Dashboard**

Trạng thái ban đầu của đơn:

```
Pending Confirmation
```

---

## 3.10 Thông Báo Xác Nhận

Sau khi đơn được tạo thành công:

* Người dùng nhận **thông báo trong ứng dụng**
* Hoặc **push notification**

Thông báo xác nhận rằng yêu cầu thu gom đã được gửi đến hệ thống.

---

# 4. Mục Tiêu Thiết Kế User Flow

User Flow được thiết kế với các mục tiêu sau:

* **Đơn giản hóa trải nghiệm người dùng**
* **Giảm số bước cần thiết để đặt lịch**
* **Tăng tính minh bạch về giá phế liệu**
* **Tối ưu hóa quá trình thu gom cho đơn vị thu mua**

Nhờ đó, hệ thống có thể **kết nối người bán và đơn vị thu mua một cách nhanh chóng và hiệu quả**.

# 5. Chi tiết các User Flow
## A1 — User Flow: Chụp Ảnh Phế Liệu

```mermaid
flowchart TD
    A[User mở chức năng tạo đơn thu gom] --> B[Màn hình chụp ảnh phế liệu]
    
    B --> C{User chọn cách cung cấp ảnh}
    
    C -->|Chụp ảnh bằng camera| D[Camera mở]
    C -->|Tải từ thư viện| E[Chọn ảnh từ gallery]

    D --> F[Preview ảnh]
    E --> F

    F --> G{Ảnh rõ và đúng phế liệu?}

    G -->|Không| B
    G -->|Có| H[Lưu ảnh vào đơn thu gom]

    H --> I[Chuyển sang bước chọn loại phế liệu]
```

### Mô tả

Tính năng **Chụp ảnh phế liệu** cho phép người dùng cung cấp hình ảnh của phế liệu trước khi đặt lịch thu gom.

Quy trình hoạt động:

1. Người dùng mở chức năng **tạo yêu cầu thu gom**.
2. Ứng dụng hiển thị màn hình chụp ảnh.
3. Người dùng có thể:

   * Chụp ảnh trực tiếp bằng camera
   * Hoặc chọn ảnh từ thư viện.
4. Ảnh được hiển thị preview để người dùng kiểm tra.
5. Nếu ảnh không rõ hoặc sai → chụp lại.
6. Nếu ảnh hợp lệ → hệ thống lưu ảnh vào **pickup request**.
7. Hệ thống chuyển sang bước tiếp theo là **chọn loại phế liệu**.

Mục đích chính:

* Giúp đơn vị thu mua **xác định loại phế liệu trước khi đến lấy**
* Giảm tranh chấp khi cân đo thực tế.

---

## A2 — User Flow: Chọn Loại Phế Liệu

```mermaid
flowchart TD
    A[User đã upload ảnh phế liệu] --> B[Màn hình chọn loại phế liệu]

    B --> C[Hiển thị danh sách loại phế liệu]

    C --> D{User chọn loại}

    D -->|Sắt| E[Lưu loại: Sắt]
    D -->|Nhôm| F[Lưu loại: Nhôm]
    D -->|Đồng| G[Lưu loại: Đồng]
    D -->|Giấy| H[Lưu loại: Giấy]
    D -->|Nhựa| I[Lưu loại: Nhựa]
    D -->|Điện tử| J[Lưu loại: Điện tử]

    E --> K[Chuyển sang bước xem giá]
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
```

### Mô tả

Sau khi cung cấp ảnh phế liệu, người dùng cần **phân loại phế liệu**.

Quy trình:

1. Ứng dụng hiển thị danh sách các loại phế liệu.
2. Người dùng chọn loại phù hợp, ví dụ:

   * Sắt
   * Nhôm
   * Đồng
   * Giấy
   * Nhựa
   * Điện tử.
3. Khi người dùng chọn loại, hệ thống:

   * Lưu loại phế liệu vào đơn.
4. Hệ thống chuyển sang bước **xem giá thu mua hiện tại**.

Mục đích:

* Hỗ trợ hệ thống **xác định giá thu mua**
* Giúp admin chuẩn bị phương tiện thu gom phù hợp.

---

## A3 — User Flow: Xem Giá Phế Liệu Real-Time

```mermaid
flowchart TD
    A[User đã chọn loại phế liệu] --> B[App gửi request lấy bảng giá]

    B --> C[Server truy vấn bảng giá]

    C --> D[Trả về giá thu mua hiện tại]

    D --> E[Hiển thị bảng giá]

    E --> F{User tiếp tục?}

    F -->|Tiếp tục đặt lịch| G[Chuyển sang bước chọn địa chỉ]

    F -->|Hủy| H[Kết thúc quy trình]
```

### Mô tả

Tính năng này cung cấp **giá thu mua phế liệu theo thời điểm hiện tại**.

Quy trình:

1. Sau khi người dùng chọn loại phế liệu, ứng dụng gửi request tới server.
2. Server truy vấn **bảng giá phế liệu** do admin quản lý.
3. Hệ thống trả về giá thu mua.
4. Ứng dụng hiển thị bảng giá cho người dùng.
5. Người dùng có thể:

   * Tiếp tục đặt lịch
   * Hoặc hủy nếu giá không phù hợp.

Mục tiêu:

* Tạo **sự minh bạch giá cả**
* Tăng niềm tin của người dùng.

---

## A4 — User Flow: Hẹn Giờ Thu Mua

```mermaid
flowchart TD
    A[User tiếp tục đặt lịch] --> B[Màn hình chọn ngày]

    B --> C[User chọn ngày thu gom]

    C --> D[Hiển thị các khung giờ khả dụng]

    D --> E{Chọn khung giờ}

    E -->|Sáng| F[Lưu thời gian]
    E -->|Chiều| F
    E -->|Tối| F

    F --> G[Xác nhận thời gian]

    G --> H[Chuyển sang bước chọn địa chỉ]
```

### Mô tả

Tính năng **Hẹn giờ thu mua** cho phép người dùng chọn thời gian thu gom phù hợp.

Quy trình:

1. Người dùng chọn ngày thu gom.
2. Hệ thống hiển thị các **khung giờ khả dụng**.
3. Người dùng chọn khung giờ mong muốn.
4. Hệ thống lưu thông tin thời gian vào đơn hàng.
5. Sau đó chuyển sang bước **chọn địa chỉ thu gom**.

Lợi ích:

* Người bán **chủ động sắp xếp thời gian**
* Đơn vị thu mua **tối ưu lịch trình thu gom**.

---

## A5 — User Flow: Chọn Địa Chỉ Thu Gom

```mermaid
flowchart TD
    A[User cần chọn địa điểm thu gom] --> B{Chọn cách nhập địa chỉ}

    B -->|Dùng GPS| C[Lấy vị trí hiện tại]

    B -->|Nhập thủ công| D[Nhập địa chỉ]

    C --> E[Hiển thị bản đồ]
    D --> E

    E --> F{Địa chỉ chính xác?}

    F -->|Không| B
    F -->|Có| G[Lưu địa chỉ vào đơn]

    G --> H[Chuyển sang màn hình xác nhận đơn]
```

### Mô tả

Tính năng **Chọn địa chỉ thu gom** giúp xác định vị trí nơi xe thu mua đến lấy phế liệu.

Quy trình:

1. Người dùng có thể:

   * Sử dụng GPS để lấy vị trí hiện tại
   * Hoặc nhập địa chỉ thủ công.
2. Hệ thống hiển thị vị trí trên bản đồ.
3. Người dùng xác nhận địa chỉ.
4. Nếu địa chỉ sai → chỉnh sửa lại.
5. Nếu đúng → hệ thống lưu địa chỉ vào đơn thu gom.
6. Hệ thống chuyển sang bước **xác nhận đặt lịch**.

Mục tiêu:

* Đảm bảo **đơn vị thu mua đến đúng địa điểm**
* Giảm sai sót trong quá trình vận hành.

# 6. Kết Luận

Phần **User Flow** đã mô tả chi tiết toàn bộ quy trình mà người dùng thực hiện khi tạo một yêu cầu thu gom phế liệu trên hệ thống. Từ bước mở ứng dụng, cung cấp thông tin về phế liệu, xem giá thu mua, cho đến việc chọn địa điểm và thời gian thu gom, tất cả các bước được thiết kế theo một luồng tương tác rõ ràng và logic.

Thông qua các sơ đồ và mô tả chi tiết cho từng chức năng (A1–A5), tài liệu đã giúp làm rõ cách mà người dùng tương tác với hệ thống, cũng như cách hệ thống xử lý và phản hồi trong từng bước của quy trình. Việc chia nhỏ quy trình thành các **User Flow cụ thể cho từng tính năng** giúp nhóm phát triển dễ dàng:

* Hiểu rõ hành vi và nhu cầu của người dùng
* Xác định các điểm tương tác chính giữa người dùng và hệ thống
* Thiết kế giao diện và chức năng phù hợp với trải nghiệm người dùng

Bên cạnh đó, User Flow cũng đóng vai trò quan trọng trong việc **định hướng phát triển hệ thống MVP**, đảm bảo rằng các tính năng cốt lõi được triển khai theo một quy trình đơn giản, trực quan và hiệu quả.

Nhờ vào thiết kế User Flow này, hệ thống có thể cung cấp một trải nghiệm đặt lịch thu gom phế liệu **nhanh chóng, minh bạch và thuận tiện**, góp phần kết nối hiệu quả giữa người bán phế liệu và đơn vị thu mua trong nền tảng.
