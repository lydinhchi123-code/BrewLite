
# MA TRẬN TRUY VẾT YÊU CẦU (TRACEABILITY MATRIX)

## 1. Mục đích

Ma trận truy vết yêu cầu được xây dựng nhằm liên kết các yêu cầu chức năng (Functional Requirements - FR) và yêu cầu phi chức năng (Non-Functional Requirements - NFR) với các Use Case, thiết kế hệ thống, mã nguồn triển khai và kiểm thử tương ứng.

Ma trận giúp đảm bảo các yêu cầu trong tài liệu đặc tả được xem xét trong quá trình thiết kế, phát triển và kiểm thử hệ thống BrewLite.

## 2. Ma trận truy vết yêu cầu chức năng (FR)

| Mã yêu cầu | Use-case/User Story | Thiết kế/Sơ đồ Code/API | Test |
|---|---|---|---|
| FR-01 | UC1 - Xem menu | **Use Case:** Xem menu. **Activity Diagram:** Xem menu. **Sequence Diagram:** Xem menu. **Frontend:** `src/app/(customer)/2TrangMenu/`. **Backend:** `src/2TrangMenu/`. | Kiểm thử hiển thị danh sách sản phẩm trên menu; kiểm tra dữ liệu sản phẩm được lấy và hiển thị chính xác. |
| FR-02 | UC2 - Tìm kiếm / lọc sản phẩm | **Frontend:** `src/app/(customer)/2TrangMenu/`. **Backend:** `src/2TrangMenu/`. | Kiểm thử tìm kiếm sản phẩm theo từ khóa; kiểm tra chức năng lọc sản phẩm và kết quả trả về. |
| FR-03 | UC3 - Xem chi tiết và tùy chỉnh món | **Frontend:** `src/app/(customer)/2TrangMenu/`, `src/components/ProductCard.tsx`. **Backend:** `src/2TrangMenu/`. | Kiểm thử xem thông tin chi tiết sản phẩm; kiểm tra các tùy chọn của món và dữ liệu được chọn. |
| FR-04 | UC4 - Quản lý giỏ hàng | **Frontend:** `src/app/(customer)/3TrangGioHang/`, `src/store/useCartStore.ts`. **Test hiện có:** `src/store/cartStore.test.ts`. | Kiểm thử thêm sản phẩm vào giỏ hàng; kiểm tra trường hợp thêm sản phẩm mới và gộp sản phẩm có cùng ID và kích cỡ. |
| FR-05 | UC4 - Quản lý giỏ hàng | **Frontend:** `src/app/(customer)/3TrangGioHang/`, `src/store/useCartStore.ts`. **Test hiện có:** `src/store/cartStore.test.ts`. | Kiểm thử cập nhật số lượng, xóa sản phẩm và xóa giỏ hàng. Lưu ý: các test hiện có chủ yếu kiểm thử những hàm giỏ hàng cũ (`addItem`, `removeItem`, `updateQuantity`, `clearCart`), chưa bao phủ đầy đủ các hàm giỏ hàng BrewLite mới. |
| FR-06 | UC6 - Đặt và thanh toán đơn hàng | **Use Case:** Đặt và thanh toán đơn hàng. **Activity Diagram:** Đặt và thanh toán đơn hàng. **Sequence Diagram:** Đặt và thanh toán đơn hàng. **Frontend:** `src/app/(customer)/4TrangThanhToan/`. **Backend:** Khu vực xử lý đơn hàng và thanh toán (`orders/`, `payments/`). | Kiểm thử tính tổng tiền đơn hàng; kiểm tra tổng tiền khi có nhiều sản phẩm và các trường hợp áp dụng giảm giá hoặc phí liên quan. |
| FR-07 | UC5 - Đăng ký / đăng nhập | **Frontend:** Các màn hình đăng ký, đăng nhập liên quan. **Backend:** `src/tai-khoan/`. **API:** `POST /tai-khoan/dang-ky`, `POST /tai-khoan/dang-nhap`. | Kiểm thử đăng ký tài khoản hợp lệ; kiểm tra thông tin đăng ký trùng lặp; kiểm thử đăng nhập đúng và sai thông tin; kiểm tra tài khoản bị khóa. |
| FR-08 | Yêu cầu xuyên suốt - Xác thực phiên đăng nhập và kiểm tra quyền truy cập đối với các chức năng cần xác thực. Không có Use Case riêng trong sơ đồ tổng quát. | **Backend:** `src/auth/` - chứa `JwtAuthGuard` để xác thực JWT. **API liên quan:** Các API yêu cầu xác thực cần được đối chiếu với việc sử dụng Guard và kiểm tra quyền truy cập tài nguyên. | Kiểm thử token hợp lệ, token không hợp lệ hoặc hết hạn; kiểm tra quyền truy cập tài nguyên của tài khoản. Cần đối chiếu thêm việc áp dụng Guard và kiểm tra quyền sở hữu dữ liệu tại từng API. |
| FR-09 | UC6 - Đặt và thanh toán đơn hàng | **Use Case:** Đặt và thanh toán đơn hàng. **Activity Diagram:** Đặt và thanh toán đơn hàng. **Sequence Diagram:** Đặt và thanh toán đơn hàng. **Frontend:** `src/app/(customer)/4TrangThanhToan/`. **Backend:** Khu vực `orders/` cần đối chiếu Controller và Service triển khai tạo đơn hàng. | Kiểm thử tạo đơn hàng với thông tin hợp lệ; kiểm tra trường hợp tạo đơn hàng thất bại và dữ liệu đơn hàng được lưu. |
| FR-10 | UC6 - Đặt và thanh toán đơn hàng | **Use Case:** Đặt và thanh toán đơn hàng. **Activity Diagram:** Đặt và thanh toán đơn hàng. **Sequence Diagram:** Đặt và thanh toán đơn hàng. **Backend:** Khu vực xử lý đơn hàng `orders/`. | Kiểm thử kiểm tra thông tin sản phẩm, giá bán và số lượng ở phía Backend; kiểm tra trường hợp dữ liệu gửi lên không hợp lệ hoặc giá sản phẩm không còn phù hợp. |
| FR-11 | UC6 - Đặt và thanh toán đơn hàng | **Use Case:** Đặt và thanh toán đơn hàng. **Activity Diagram:** Đặt và thanh toán đơn hàng. **Sequence Diagram:** Đặt và thanh toán đơn hàng. **Frontend:** `src/app/(customer)/4TrangThanhToan/`. **Backend:** `src/payments/`. **Cổng thanh toán:** VNPay Sandbox. | Kiểm thử tạo yêu cầu thanh toán; kiểm tra chuyển hướng sang VNPay Sandbox và các trường hợp giao dịch thanh toán thành công hoặc thất bại. |
| FR-12 | UC14 - Xử lý kết quả thanh toán; được UC6 - Đặt và thanh toán đơn hàng sử dụng thông qua quan hệ `<<include>>`. | **Use Case tổng quát:** Xử lý kết quả thanh toán. **Use Case chi tiết:** Ghi nhận kết quả thanh toán; xử lý thanh toán thành công/thất bại; cập nhật trạng thái đơn hàng. **Backend:** `src/payments/`. | Kiểm thử ghi nhận kết quả thanh toán thành công và thất bại; kiểm tra trạng thái thanh toán và trạng thái đơn hàng sau khi nhận kết quả. |
| FR-13 | UC7 - Xem xác nhận đơn | **Frontend:** `src/app/(customer)/5TrangXacNhanDonHang/`. **Quan hệ Use Case:** UC7 `<<extend>>` UC6 khi tạo đơn hàng thành công. | Kiểm thử hiển thị thông tin xác nhận khi đơn hàng được tạo thành công; kiểm tra thông tin đơn hàng được hiển thị chính xác. |
| FR-14 | UC8 - Xem lịch sử đơn | **Frontend:** `src/app/(customer)/6TrangLichSuDonHang/`. **Backend:** `src/don_hang/`. **Service:** `DonHangService.getLichSuDonHang(makh)`. | Kiểm thử lấy lịch sử đơn hàng theo mã khách hàng; kiểm tra danh sách đơn hàng, chi tiết đơn hàng và thứ tự hiển thị. |
| FR-15 | UC9 - Theo dõi trạng thái đơn | **Frontend:** Các màn hình hiển thị thông tin và trạng thái đơn hàng thuộc khu vực khách hàng. **Backend:** `src/don_hang/` đối với chức năng lấy lịch sử đơn hàng; cần đối chiếu thêm phần xử lý trạng thái đơn hàng. | Kiểm thử hiển thị trạng thái đơn hàng; kiểm tra thông tin đơn hàng và trạng thái được trả về chính xác. |
| FR-16 | UC10 - Quản lý đơn hàng | **Frontend:** `src/app/admin/don-hang/`. **Backend:** Khu vực `orders/` cần đối chiếu các chức năng quản lý đơn hàng cụ thể. | Kiểm thử hiển thị danh sách đơn hàng; kiểm tra các thao tác quản lý và cập nhật trạng thái đơn hàng. |
| FR-17 | Không có Use Case riêng - Yêu cầu kỹ thuật về trạng thái tải dữ liệu, dữ liệu rỗng và xử lý lỗi giao diện. | **Frontend:** Các màn hình trong `src/app/` và các component liên quan. | Kiểm thử giao diện khi đang tải dữ liệu, không có dữ liệu và khi xảy ra lỗi; kiểm tra thông báo hiển thị cho người dùng. |
| FR-18 | Không có Use Case riêng - Yêu cầu kỹ thuật về tình trạng hoạt động của Backend. | **Backend:** `src/main.ts`, `src/app.module.ts`, `src/app.controller.ts`, `src/app.service.ts`. | Kiểm thử khả năng khởi động Backend và kiểm tra tình trạng hoạt động của hệ thống theo chức năng được triển khai. |
| FR-19 | Không có Use Case riêng - Yêu cầu kỹ thuật về khởi tạo cơ sở dữ liệu, Migration và Seed dữ liệu. | **Backend:** `src/database/`. | Kiểm thử khởi tạo cơ sở dữ liệu; kiểm tra Migration và dữ liệu Seed theo cấu hình triển khai. |
| FR-20 | Không có Use Case riêng - Yêu cầu kỹ thuật về ghi log hệ thống. | **Backend:** Các thành phần xử lý trong `src/`; cần đối chiếu vị trí triển khai ghi log thực tế. | Kiểm thử ghi nhận log khi hệ thống phát sinh lỗi hoặc các sự kiện cần theo dõi. |
| FR-21 | UC6 - Đặt và thanh toán đơn hàng | **Use Case:** Đặt và thanh toán đơn hàng, bao gồm áp dụng mã giảm giá/Freeship và kiểm tra mã giảm giá. **Frontend:** `src/app/(customer)/4TrangThanhToan/`. **Backend:** `src/discounts/`. | Kiểm thử áp dụng mã giảm giá hợp lệ; kiểm tra mã không hợp lệ, hết hạn hoặc không đáp ứng điều kiện sử dụng; kiểm tra tổng tiền sau giảm giá. |
| FR-22 | Không có Use Case trong phạm vi MVP - Chức năng gửi thông báo qua Email/SMS chưa thuộc phạm vi triển khai hiện tại. | Chưa triển khai trong phạm vi MVP. | Không áp dụng kiểm thử chức năng trong phạm vi MVP. |
| FR-23 | UC15 - Xem tổng quan cửa hàng | **Frontend:** `src/app/admin/page.tsx`. **Backend API:** `GET /orders/admin/dashboard-stats`. | Kiểm thử hiển thị tổng số đơn hàng, số đơn đang xử lý, tổng số sản phẩm và cảnh báo tồn kho; kiểm tra trường hợp API lỗi hoặc không tải được dữ liệu. || FR-24 | UC11 - Quản lý tồn kho | **Frontend:** `src/app/admin/ton-kho/`. **Backend:** Chức năng quản lý tồn kho nằm trong khu vực `src/orders/`. | Kiểm thử hiển thị thông tin tồn kho; kiểm tra các thao tác cập nhật tồn kho và tính chính xác của dữ liệu sau cập nhật. |
| FR-25 | UC12 - Công thức pha chế | **Frontend:** `src/app/admin/cong-thuc-pha-che/`. **Backend:** `src/recipes/`. | Kiểm thử hiển thị danh sách công thức; kiểm tra thông tin công thức và các thao tác quản lý công thức pha chế. |
| FR-26 | UC13 - Quản lý mã giảm giá | **Frontend:** `src/app/admin/ma-giam-gia/`. **Backend:** `src/discounts/`. | Kiểm thử hiển thị danh sách mã giảm giá; kiểm tra các thao tác thêm, sửa, xóa và quản lý mã giảm giá theo chức năng thực tế. |

## 3. Ma trận truy vết yêu cầu phi chức năng (NFR)

| Mã yêu cầu | Use-case/User Story | Thiết kế/Sơ đồ Code/API | Test |
|---|---|---|---|
| NFR-01 | UC1 - Xem menu. | **Frontend:** `src/app/(customer)/2TrangMenu/`. **Backend:** `src/2TrangMenu/`. | Kiểm thử thời gian tải menu và khả năng phản hồi khi lấy danh sách sản phẩm. |
| NFR-02 | UC6 - Đặt và thanh toán đơn hàng. | **Frontend:** `src/app/(customer)/4TrangThanhToan/`. **Backend:** Các khu vực xử lý đơn hàng và thanh toán (`orders/`, `payments/`). | Kiểm thử thời gian xử lý khi tạo đơn hàng; đánh giá thời gian phản hồi của các thao tác liên quan đến đặt hàng. |
| NFR-03 | UC5 - Đăng ký / đăng nhập. | **Backend:** `src/tai-khoan/`. Sử dụng `bcrypt` để băm mật khẩu trước khi lưu trữ. | Kiểm tra mật khẩu được băm trước khi lưu vào cơ sở dữ liệu; kiểm tra xác thực mật khẩu khi đăng nhập. |
| NFR-04 | Yêu cầu xuyên suốt - Bảo mật API và dữ liệu cá nhân tại các chức năng có yêu cầu xác thực. | **Backend:** `src/auth/` - `JwtAuthGuard`; `src/tai-khoan/` - xử lý tài khoản. Cần đối chiếu việc bảo vệ các API và kiểm tra quyền truy cập dữ liệu. | Kiểm thử truy cập API không có token, token không hợp lệ và truy cập dữ liệu không thuộc quyền của tài khoản. |
| NFR-05 | Không có Use Case riêng - Yêu cầu kỹ thuật về bảo mật thông tin bí mật và cấu hình hệ thống. | **Backend:** Cấu hình môi trường và các thành phần sử dụng thông tin bí mật; cần đối chiếu cấu hình triển khai thực tế. | Kiểm tra thông tin bí mật không bị ghi trực tiếp trong mã nguồn hoặc công khai trong môi trường không phù hợp. |
| NFR-06 | Không có Use Case riêng - Yêu cầu kỹ thuật về khả năng xử lý lỗi và duy trì hoạt động của giao diện. | **Frontend:** Các màn hình trong `src/app/` và các component liên quan. | Kiểm thử giao diện khi API lỗi, mất kết nối hoặc dữ liệu không hợp lệ; kiểm tra khả năng hiển thị thông báo phù hợp. |
| NFR-07 | Các Use Case có giao diện người dùng: UC1 đến UC13, tùy theo chức năng được triển khai trên giao diện. | **Frontend:** `src/app/`, `src/components/`, `src/store/`; các màn hình khách hàng và quản trị. | Kiểm thử khả năng sử dụng giao diện; kiểm tra bố cục và khả năng hiển thị trên các kích thước màn hình khác nhau. |
| NFR-08 | Không có Use Case riêng - Yêu cầu kỹ thuật về khả năng bảo trì và mở rộng hệ thống. | **Frontend:** `src/app/`, `src/components/`, `src/store/`. **Backend:** `src/` và các module chức năng. | Kiểm tra cấu trúc mã nguồn, mức độ phân chia module và khả năng chỉnh sửa, mở rộng chức năng. |
| NFR-09 | Không có Use Case riêng - Yêu cầu kỹ thuật về khả năng triển khai và tái lập môi trường hệ thống. | **Frontend:** Cấu hình ứng dụng Next.js. **Backend:** Cấu hình NestJS và `src/database/`. | Kiểm thử khởi chạy hệ thống theo hướng dẫn triển khai; kiểm tra khả năng kết nối cơ sở dữ liệu và hoạt động của các thành phần. |
| NFR-10 | Không có Use Case riêng - Yêu cầu kỹ thuật về khả năng kiểm thử hệ thống. | **Frontend:** `src/store/cartStore.test.ts`. **Backend:** `src/app.controller.spec.ts`. Các chức năng khác cần đối chiếu với bộ kiểm thử thực tế. | Chạy các bài kiểm thử hiện có; kiểm tra kết quả và bổ sung kiểm thử cho những chức năng chưa được bao phủ. |
| NFR-11 | UC6 - Đặt và thanh toán đơn hàng. | **Use Case:** Đặt và thanh toán đơn hàng. **Backend:** Các khu vực xử lý đơn hàng và thanh toán (`orders/`, `payments/`); cần đối chiếu cơ chế lưu trữ và cập nhật dữ liệu thực tế. | Kiểm thử tính nhất quán dữ liệu đơn hàng và thanh toán; kiểm tra trạng thái đơn hàng sau khi nhận kết quả thanh toán. |
| NFR-12 | Các Use Case có giao diện người dùng: UC1 đến UC13, tùy theo chức năng được triển khai trên giao diện. | **Frontend:** `src/app/`, `src/components/`, `src/globals.css`. | Kiểm thử giao diện trên các trình duyệt được hỗ trợ; kiểm tra bố cục, hiển thị và các thao tác chính. |

## 4. Ghi chú về truy vết

### 4.1. Quy ước mã Use Case

Các mã Use Case trong ma trận được lấy theo alias trong sơ đồ Use Case tổng quát của hệ thống BrewLite:

| Mã Use Case | Tên Use Case |
|---|---|
| UC1 | Xem menu |
| UC2 | Tìm kiếm / lọc sản phẩm |
| UC3 | Xem chi tiết và tùy chỉnh món |
| UC4 | Quản lý giỏ hàng |
| UC5 | Đăng ký / đăng nhập |
| UC6 | Đặt và thanh toán đơn hàng |
| UC7 | Xem xác nhận đơn |
| UC8 | Xem lịch sử đơn |
| UC9 | Theo dõi trạng thái đơn |
| UC10 | Quản lý đơn hàng |
| UC11 | Quản lý tồn kho |
| UC12 | Công thức pha chế |
| UC13 | Quản lý mã giảm giá |
| UC14 | Xử lý kết quả thanh toán |
| UC15 | Xem tổng quan cửa hàng |

### 4.2. Quy ước về sơ đồ thiết kế

Trong phạm vi tài liệu hiện tại, các chức năng có đầy đủ Use Case Diagram, Activity Diagram và Sequence Diagram riêng gồm:

- UC1 - Xem menu.
- UC6 - Đặt và thanh toán đơn hàng.

Các chức năng còn lại được truy vết đến Use Case tổng quát và các thành phần mã nguồn liên quan. Không ghi nhận các sơ đồ chi tiết chưa được xây dựng.

### 4.3. Các yêu cầu chưa có Use Case riêng

Một số yêu cầu mang tính kỹ thuật hoặc hỗ trợ vận hành hệ thống không đại diện cho một chức năng nghiệp vụ độc lập nên không có Use Case riêng, bao gồm:

- FR-17: Trạng thái tải dữ liệu, dữ liệu rỗng và xử lý lỗi giao diện.
- FR-18: Kiểm tra tình trạng hoạt động của Backend.
- FR-19: Khởi tạo cơ sở dữ liệu, Migration và Seed dữ liệu.
- FR-20: Ghi log hệ thống.
- NFR-05, NFR-06, NFR-08, NFR-09 và NFR-10.

### 4.4. Quy ước về kiểm thử

Tên test và phạm vi kiểm thử trong ma trận thể hiện nội dung cần kiểm chứng cho từng yêu cầu. Những test đã xác định được trong mã nguồn hiện tại gồm:

- `src/store/cartStore.test.ts`: Kiểm thử một số thao tác giỏ hàng.
- `src/app.controller.spec.ts`: File kiểm thử thuộc Backend.

Không xem các nội dung kiểm thử được liệt kê trong ma trận là các test case đã được triển khai đầy đủ. Cần đối chiếu với mã nguồn kiểm thử thực tế để xác nhận mức độ bao phủ của từng yêu cầu.
