# IoT ESP32 đo nhiệt độ và độ ẩm

Một ESP32 đọc DHT22 mỗi 2 giây, hiển thị lên ILI9341 và mở trang web theo dõi trực tiếp. Trang web có nút tải lịch sử CSV, có thể mở bằng Microsoft Excel.

## Đấu nối

| Thiết bị | Chân | ESP32 |
|---|---|---|
| DHT22 | VCC | 3V3 |
| DHT22 | DATA | GPIO27 |
| DHT22 | GND | GND |
| ILI9341 | VCC | 3V3 (xem đúng thông số module) |
| ILI9341 | GND | GND |
| ILI9341 | SCK/CLK | GPIO18 |
| ILI9341 | MOSI/SDI | GPIO23 |
| ILI9341 | MISO/SDO | GPIO19 |
| ILI9341 | CS | GPIO5 |
| ILI9341 | DC/RS | GPIO2 |
| ILI9341 | RST | GPIO4 |
| ILI9341 | LED/BL | 3V3 (hoặc theo board màn hình) |

Cảm biến DHT22 dạng rời cần điện trở kéo lên 4.7–10 kΩ giữa DATA và 3V3. Một số module DHT22 đã tích hợp điện trở này.

## Nạp chương trình

1. Cài Arduino IDE và hỗ trợ board ESP32.
2. Cài thư viện `Adafruit GFX Library`, `Adafruit ILI9341` và `DHTesp` qua Library Manager.
3. Mở `esp32_dht22_web/esp32_dht22_web.ino`.
4. Sửa `WIFI_SSID` và `WIFI_PASSWORD` thành thông tin Wi-Fi 2.4 GHz của bạn.
5. Chọn đúng board/COM port và nạp sketch.
6. Mở Serial Monitor ở **115200 baud**, nhấn EN/RESET trên ESP32 nếu không thấy thông báo. Chờ dòng `Mo web: http://192.168...`.
7. Trên máy tính hoặc điện thoại đang kết nối cùng Wi-Fi với ESP32, nhập nguyên địa chỉ đó vào thanh địa chỉ trình duyệt, ví dụ `http://192.168.1.45/`. Dùng `http://`, không dùng `https://`.
8. Dashboard hiện nhiệt độ và độ ẩm, tự cập nhật mỗi 2 giây. Bấm **Tải lịch sử CSV** để tải file và mở bằng Excel.

### Kết nối trình duyệt với ESP32

1. Trong sketch, sửa hai dòng đầu thành tên và mật khẩu Wi-Fi thật (mạng 2.4 GHz):

   ```cpp
   const char* WIFI_SSID="TEN_WIFI_CUA_BAN";
   const char* WIFI_PASSWORD="MAT_KHAU_WIFI";
   ```

2. Nạp chương trình, mở Serial Monitor ở 115200 baud và chờ địa chỉ IP. Màn hình ILI9341 cũng hiện `IP web`.
3. Kết nối máy tính/điện thoại vào cùng router Wi-Fi. Nếu dùng mạng khách (Guest Wi-Fi), router có thể chặn các thiết bị truy cập lẫn nhau; hãy chuyển cả hai sang mạng Wi-Fi chính.
4. Nhập địa chỉ IP vào trình duyệt với tiền tố `http://`, ví dụ `http://192.168.1.45/`. Trang được phục vụ trực tiếp bởi ESP32 trên cổng 80.
5. Nếu không mở được, kiểm tra IP hiện tại (có thể đã đổi sau khi khởi động lại), tắt VPN tạm thời, kiểm tra thiết bị có cùng mạng/subnet và cho phép trình duyệt truy cập mạng nội bộ. Thử tải lại trang sau khi xác nhận IP.

Không cần internet/cloud cho ESP32 thật; chỉ cần kết nối Wi-Fi nội bộ. Có thể tạo DHCP reservation trên router để ESP32 luôn nhận cùng một IP.

### Hướng dẫn từng bước trong Arduino IDE

#### A. Chuẩn bị Wi-Fi và ESP32

1. Điện thoại/máy tính và ESP32 cần cùng một mạng Wi-Fi. Dùng Wi-Fi chính trong nhà/xưởng, tránh Wi-Fi Guest. Nhiều ESP32 chỉ hỗ trợ Wi-Fi 2.4 GHz; nếu router gộp 2.4/5 GHz cùng tên, bật 2.4 GHz hoặc tạo SSID 2.4 GHz riêng.
2. Kết nối DHT22 và ILI9341 theo bảng chân ở trên. Dùng cáp USB truyền dữ liệu để nối ESP32 với máy tính.
3. Trong Arduino IDE, cài board ESP32 nếu chưa có: mở **File → Preferences**, thêm URL Boards Manager của Espressif `https://espressif.github.io/arduino-esp32/package_esp32_index.json`; sau đó vào **Tools → Board → Boards Manager**, tìm `esp32` và cài gói của Espressif.
4. Mở thư mục sketch và mở file `esp32_dht22_web.ino`. Cài ba thư viện trong **Sketch → Include Library → Manage Libraries**: tìm và cài `Adafruit GFX Library`, `Adafruit ILI9341`, `DHTesp`.
5. Ở đầu file, sửa đúng tên/mật khẩu mạng Wi-Fi. Giữ dấu ngoặc kép; mật khẩu rỗng chỉ dùng cho mạng mở:

   ```cpp
   const char* WIFI_SSID="TenWiFi2G";
   const char* WIFI_PASSWORD="MatKhauWiFi";
   ```

6. Chọn **Tools → Board → ESP32 Arduino → ESP32 Dev Module** (hoặc đúng loại board của bạn), rồi **Tools → Port** chọn COM vừa xuất hiện khi cắm ESP32. Chọn **Upload**.
7. Nếu IDE báo `Connecting...` lâu, nhấn giữ nút **BOOT** của board trong lúc IDE bắt đầu nạp; thả nút khi thấy quá trình nạp chạy.

#### B. Lấy địa chỉ IP của ESP32

1. Sau khi nạp xong, mở **Tools → Serial Monitor**.
2. Chọn baud **115200** ở góc dưới cửa sổ Serial Monitor.
3. Nhấn nút **EN/RESET** trên board một lần.
4. ESP sẽ kết nối Wi-Fi. Chờ đến khi thấy nội dung tương tự:

   ```text
   WiFi....
   Mo web: http://192.168.1.45
   ```

   Số IP của bạn sẽ khác ví dụ. Nếu Serial Monitor hiện ký tự lạ, chọn lại đúng 115200 baud. Địa chỉ IP cũng được in trên màn hình ILI9341.

#### C. Mở dashboard

1. Giữ ESP32 đang cấp nguồn và kết nối Wi-Fi.
2. Trên điện thoại/máy tính, kiểm tra Wi-Fi đang kết nối cùng tên mạng với ESP32.
3. Mở Chrome, Edge, Safari hoặc trình duyệt khác. Chạm vào thanh địa chỉ ở trên cùng và nhập cả tiền tố `http://` cùng IP vừa thấy, ví dụ:

   ```text
   http://192.168.1.45/
   ```

4. Nhấn Enter/Go. Không gõ địa chỉ vào ô tìm kiếm nếu trình duyệt không tự nhận URL. Không dùng `https://` vì sketch hiện mở máy chủ HTTP thường trên cổng 80.
5. Trang “Giám sát nhiệt độ và độ ẩm” sẽ hiện hai giá trị. Trang gọi `/api/current` mỗi 2 giây để cập nhật. Nút **Tải lịch sử CSV** gọi `/export.csv`; file chứa các mẫu trong RAM của ESP32.

#### D. Cách phân biệt các địa chỉ

- `http://192.168.x.x/` hoặc `http://10.x.x.x/`: địa chỉ LAN của ESP32 thật, mở từ điện thoại/máy tính cùng mạng.
- `http://localhost:9080/`: cổng chuyển tiếp vào ESP32 mô phỏng Wokwi khi Private IoT Gateway đang hoạt động trên máy tính.
- `http://localhost/` trên điện thoại: trỏ về chính điện thoại, không trỏ về ESP32.
- `Wokwi-GUEST`: tên Wi-Fi ảo cho ESP mô phỏng; không phải Wi-Fi để điện thoại kết nối vào.

#### E. Xử lý nếu chưa vào được

1. **Serial cứ hiện dấu chấm, không thấy IP:** kiểm tra SSID/mật khẩu viết đúng chữ hoa/thường; dùng Wi-Fi 2.4 GHz; thử phát hotspot 2.4 GHz từ điện thoại; kiểm tra router không chặn thiết bị mới.
2. **Có IP nhưng trình duyệt báo không kết nối:** so sánh IP mới nhất trong Serial với IP đang nhập; nhập `http://` thay vì `https://`; xác nhận điện thoại và ESP cùng Wi-Fi; tắt VPN/proxy; thử mở từ máy tính khác cùng mạng.
3. **Điện thoại vào Wi-Fi Guest:** nhiều router bật “AP/client isolation” trên mạng Guest. Chuyển điện thoại và ESP sang mạng chính hoặc tắt cách ly thiết bị trong router.
4. **Trang mở nhưng báo lỗi cảm biến:** kiểm tra DHT22 VCC/GND/DATA, DATA phải vào GPIO27; nếu cảm biến rời, mắc điện trở 4.7–10 kΩ từ DATA lên 3V3. Chờ vài giây rồi tải lại.
5. **Mở được trang nhưng IP thay đổi sau reset:** xem IP mới ở Serial/màn hình rồi dùng IP mới; hoặc đặt DHCP reservation cho ESP trong trang quản trị router.
6. **Mô phỏng Wokwi:** đặt code Wi-Fi thành `Wokwi-GUEST` và mật khẩu rỗng để mô phỏng kết nối. Tuy vậy, từ trình duyệt trên máy không thể mở IP ảo bằng Public Gateway. Muốn xem dashboard mô phỏng cần Private IoT Gateway; Wokwi web ghi gateway riêng là tính năng trả phí. Khi dùng board thật, không dùng `Wokwi-GUEST`; đổi lại SSID/mật khẩu Wi-Fi thật.

Lịch sử lưu tạm trong RAM, tối đa 1800 mẫu (khoảng một giờ ở chu kỳ 2 giây). Mất nguồn hoặc reset sẽ xóa lịch sử. Muốn lưu dài hạn qua khởi động lại cần thêm thẻ SD, bộ nhớ flash hoặc máy chủ/database.

## Mô phỏng Wokwi

Trong Wokwi, dùng `WiFi.begin("Wokwi-GUEST", "", 6)` thay cho Wi-Fi nhà. Đây là Wi-Fi ảo. IP mô phỏng không phải IP LAN của máy tính. Public Gateway không cho trình duyệt kết nối ngược tới web server ESP; muốn mở dashboard mô phỏng từ máy cần Private IoT Gateway và truy cập `http://localhost:9080/`. Trên ESP32 thật, dùng Wi-Fi nhà và địa chỉ IP LAN như hướng dẫn trên.

## Điều khiển quạt bằng tay và tự động

Sketch hiện dùng các chân bổ sung:

| Thiết bị | Kết nối ESP32 |
|---|---|
| Nút nhấn nhả (momentary) | Một chân GPIO25, chân còn lại GND |
| Ngõ IN module relay | GPIO26 |
| Nguồn relay/quạt | Theo đúng điện áp định mức và sơ đồ nhà sản xuất |

Nút dùng `INPUT_PULLUP`, vì vậy không cần điện trở ngoài. Mỗi lần nhấn nút sẽ đổi trạng thái quạt khi đang ở chế độ **Thủ công**; ở chế độ **Tự động**, ESP32 bật quạt khi nhiệt độ đạt ngưỡng cài đặt (mặc định 30 °C). Dashboard chạy trực tiếp trên ESP32 có điều khiển chế độ, ngưỡng và quạt. Nếu module relay kích mức thấp, đổi `RELAY_ACTIVE_HIGH` thành `false`.

**An toàn điện:** không nối quạt trực tiếp vào chân ESP32. Dùng module relay/driver phù hợp với điện áp và dòng của quạt. Nếu quạt dùng điện lưới, nhờ người có chuyên môn đấu nối và cách điện.

## Đưa mã nguồn lên GitHub

1. Tạo repository mới trên GitHub, ví dụ `esp32-dht22-fan`.
2. Tải thư mục `iot_esp32_single` lên repository, giữ nguyên các thư mục `esp32_dht22_web` và `web`.
3. Trong file sketch, để `USE_WOKWI_WIFI` là `1` khi mô phỏng Wokwi. Khi dùng phần cứng thật, đổi thành `0`, rồi điền SSID và mật khẩu Wi-Fi 2.4 GHz của bạn. Không commit thông tin Wi-Fi thật lên repository công khai.
4. Nạp sketch lên ESP32. Điện thoại/máy tính cùng Wi-Fi mở địa chỉ `http://IP-cua-ESP32/` được in ở Serial Monitor. Trang này xem số đo và điều khiển quạt trực tiếp.
5. Có thể bật GitHub Pages để công khai trang xem trước tĩnh trong thư mục `web`, nhưng trang GitHub Pages không thể điều khiển ESP32 trong mạng nội bộ qua HTTP thông thường: trình duyệt chặn kết nối HTTP từ trang HTTPS. Muốn điều khiển từ ngoài mạng LAN cần bổ sung dịch vụ trung gian có xác thực (ví dụ MQTT/cloud API); không đưa mật khẩu cloud vào mã nguồn công khai.

Dữ liệu lịch sử hiện giữ trong RAM ESP32 (tối đa khoảng một giờ) và tải CSV từ dashboard. GitHub repository lưu mã nguồn, không tự nhận dữ liệu cảm biến. Muốn lưu số đo lên GitHub hoặc xem từ xa cần thêm backend/cloud có xác thực; GitHub Pages chỉ là nơi host file tĩnh.
