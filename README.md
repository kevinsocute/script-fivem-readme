# Showroom Mua Bán Xe Cũ (`kevin_muabanxe`)

Script Showroom mua bán xe cũ chất lượng cao, tối ưu hóa hiệu suất cực hạn (**0.00ms khi idle**) sử dụng **QBox / QB-Core**, **ox_lib**, **ox_target**, **brutal_notify**, **Renewed-Banking**, và **okokContract**.

---

## 🚀 Các Tính Năng Nổi Bật

1. **Hiệu Suất Cực Hạn (0.00ms):**
   - Xe trưng bày được spawn dưới dạng **Client-Side Entity (Local Vehicle)** và chỉ hiển thị khi người chơi tiến vào khu vực Showroom (sử dụng `ox_lib` Zones).
   - Khi người chơi rời đi, toàn bộ xe trưng bày sẽ tự động được giải phóng khỏi bộ nhớ, đảm bảo không gây giật lag hoặc chiếm tài nguyên server.
2. **Hợp Đồng Mua Bán Trực Quan (okokContract):**
   - Hợp đồng mua bán được thực hiện thông qua giao diện trực quan của `okokContract`.
   - Bỏ qua kiểm tra quyền sở hữu đối với xe showroom (bất kỳ nhân viên Showroom nào cũng có thể lập hợp đồng bán xe trưng bày).
3. **Quản Lý Tiền Tệ Tự Động (Renewed-Banking):**
   - Tiền mua xe của khách hàng sẽ được tự động trừ từ tài khoản ngân hàng và chuyển trực tiếp vào **Quỹ doanh nghiệp (`muabanxe`)** kèm theo lịch sử giao dịch (transaction logs) chi tiết.
4. **Lái Thử Xe An Toàn (Test Drive):**
   - Xe lái thử được đưa vào **Routing Bucket** riêng biệt của người chơi (`source + 1000`), tránh hoàn toàn việc va chạm hoặc nhìn thấy người chơi khác.
   - Giới hạn khoảng cách lái thử (tự động thu hồi nếu chạy quá xa) và thời gian đếm ngược trực quan kèm âm thanh cảnh báo.
   - Đưa người chơi trở lại sofa chờ của Showroom sau khi kết thúc lái thử.
5. **Chìa Khóa Tự Động (Renewed-Vehiclekeys):**
   - Tự động cấp chìa khóa xe lái thử / xe đã mua và thu hồi chìa khóa lái thử sau khi hết giờ.
6. **Bảng Quản Trị Admin chuyên nghiệp:**
   - Xem toàn bộ xe trong kho / đang trưng bày.
   - Thu hồi khẩn cấp xe đang trưng bày.
   - Xóa xe khỏi showroom và hoàn trả trực tiếp về garage của chủ cũ.

---

## 🛠️ Hướng Dẫn Cài Đặt

### 1. Database (MySQL SQL)
Import đoạn code SQL sau vào database của bạn (HeidiSQL, phpMyAdmin, v.v.):
```sql
CREATE TABLE IF NOT EXISTS `muabanxe_showroom` (
    `plate` VARCHAR(15) NOT NULL,
    `model` VARCHAR(50) NOT NULL,
    `props` LONGTEXT NOT NULL,
    `price` INT NOT NULL DEFAULT 0,
    `description` TEXT DEFAULT NULL,
    `display_slot` INT DEFAULT NULL, -- NULL nghĩa là trong kho showroom, 1-6 là đang trưng bày
    `original_owner` VARCHAR(50) DEFAULT NULL, -- CitizenId của chủ xe cũ để hoàn trả khi cần
    PRIMARY KEY (`plate`)
);
```

### 2. Thêm Job "muabanxe"
Thêm job sau vào file cấu hình framework của bạn (Ví dụ: `qb-core/shared/jobs.lua` hoặc file cấu hình Job của Qbox):
```lua
['muabanxe'] = {
    label = 'Showroom Mua Bán Xe',
    defaultDuty = true,
    offDutyChar = false,
    grades = {
        ['0'] = { name = 'Thực Tập', payment = 50 },
        ['1'] = { name = 'Nhân Viên', payment = 75 },
        ['2'] = { name = 'Đại Lý', payment = 100 },
        ['3'] = { name = 'Quản Lý', payment = 125 }, -- Cấp độ tối thiểu sửa giá/mô tả trong config
        ['4'] = { name = 'Chủ Showroom', payment = 150 },
    }
}
```

### 3. Cấu hình Tài Khoản Doanh Nghiệp (Renewed-Banking)
Đảm bảo rằng job `muabanxe` đã được đăng ký tài khoản doanh nghiệp trong `Renewed-Banking` để tiền bán xe được chuyển thẳng vào quỹ showroom.

### 4. Cấu hình Blip & Webhook
Mở file `config.lua` của `kevin_muabanxe` để tùy chỉnh:
- **`Config.Framework`**: Thiết lập `'qb-core'` hoặc `'qbox'`.
- **`Config.VehicleKeys`**: Thiết lập hệ thống khóa bạn sử dụng (`'Renewed-Vehiclekeys'`, `'qbx_vehiclekeys'`, hoặc `'qb-vehiclekeys'`).
- **`Config.Webhooks`**: Thay đổi các link Discord Webhooks để nhận thông báo nhật ký khi Trưng bày, Sửa giá, Ký hợp đồng, Lái thử, hoặc Admin can thiệp.

---

## 📖 Hướng Dẫn Sử Dụng Trong Game

### 1. Quy Trình Trưng Bày Xe (Dành cho Nhân Viên)
1. Nhân viên lái chiếc xe cần bán (đã được mua từ người dân hoặc xe ký gửi) đến trước Showroom.
2. Đến gặp **NPC Quản lý Showroom** ở trong PDM, chọn **"Quản Lý Showroom"** -> **"Trưng Bày Xe Đang Lái"**.
3. Chọn vị trí trưng bày mong muốn (Slot từ 1 đến 6). Xe bạn đang lái sẽ biến mất và hiển thị đẹp đẽ tại vị trí showroom đã chọn.

### 2. Quy Trình Lái Thử Xe (Dành cho Khách Hàng)
1. Khách hàng đến gần xe trưng bày bất kỳ, sử dụng `ox_target` -> chọn **"Xem Thông Tin Xe"**.
2. Menu chi tiết hiện ra (Dòng xe, Biển số, Giá bán, Lịch sử mô tả xe).
3. Chọn **"Lái Thử Xe"**. Khách hàng sẽ lập tức được dịch chuyển vào trong xe lái thử ngoài bãi đỗ trong Routing Bucket riêng biệt.
4. Hết thời gian (mặc định 60 giây) hoặc đi quá xa showroom, xe tự động biến mất và đưa người chơi về ghế Sofa chờ ở showroom.

### 3. Quy Trình Mua Xe Trực Quan & Ký Hợp Đồng
1. Khách hàng xem thông tin xe trưng bày -> Chọn **"Mua Phương Tiện"**.
2. Toàn bộ Nhân viên Showroom đang online sẽ nhận được thông báo: *"Khách hàng [Tên] (ID) muốn mua xe [Model] (Biển số) giá $..."*
3. Nhân viên showroom đi đến gặp khách hàng, đứng cạnh xe trưng bày và sử dụng vật phẩm **Hợp đồng (`contract`)** từ túi đồ.
4. Nhân viên điền thông tin:
   - **ID người mua** (Server ID của khách hàng).
   - **Giá xe** (Thống nhất với khách).
   - **Mô tả xe** (Thông tin bổ sung).
5. Nhân viên ký tên trước -> Hợp đồng chuyển sang cho Khách hàng ký.
6. Khách hàng ký hợp đồng thành công:
   - Tiền tự động trừ từ tài khoản ngân hàng của khách hàng và chuyển vào **Quỹ doanh nghiệp (`muabanxe`)**.
   - Chủ sở hữu xe trong `player_vehicles` được cập nhật sang cho khách hàng.
   - Xe trưng bày biến mất khỏi Showroom.
   - Xe thật được spawn tại điểm bàn giao xe ngoài cửa, tự động cập nhật biển số và trao chìa khóa xe cho khách hàng tự lái về.

### 4. Admin Menu (Lệnh `/muabanxe_admin`)
Admin sở hữu group `admin` hoặc `god` có thể gõ lệnh `/muabanxe_admin` hoặc bấm vào NPC Showroom để mở menu quản trị:
- **Thu hồi khẩn cấp:** Chuyển xe trưng bày từ showroom quay trở lại kho bãi ảo (Display Slot = NULL) để bảo quản hoặc sửa lỗi.
- **Hoàn trả cho chủ cũ:** Xóa hoàn toàn xe khỏi dữ liệu showroom và chuyển thẳng xe về garage riêng của người bán cũ (sử dụng CitizenID lưu trữ ban đầu).
