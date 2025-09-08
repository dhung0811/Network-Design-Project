# Network Design – Final Project

## MỤC LỤC

- [Giới thiệu tổng quan](#giới-thiệu-tổng-quan)
- [Các thông tin cơ bản về đề tài](#các-thông-tin-cơ-bản-về-đề-tài)
- [Thiết kế hệ thống mạng](#thiết-kế-hệ-thống-mạng)
- [Mô hình mạng logic](#mô-hình-mạng-logic)
- [Đặt địa chỉ IP cho hệ thống mạng và thiết bị](#đặt-địa-chỉ-ip-cho-hệ-thống-mạng-và-thiết-bị)
- [Chi phí hoạt động cho toàn hệ thống](#chi-phí-hoạt-động-cho-toàn-hệ-thống)
- [Chi phí cho thiết bị](#chi-phí-cho-thiết-bị)
- [Chi phí dịch vụ](#chi-phí-dịch-vụ)
- [Các nguồn tài liệu tham khảo](#các-nguồn-tài-liệu-tham-khảo)

## HÌNH

- Hình 1: Mô hình mạng logic
- Hình 2: Chi nhánh Quận 3
- Hình 3: Chi tiết các tầng ở chi nhánh Quận 3
- Hình 4: Trụ sở Thủ Đức
- Hình 5: Tầng 1 và 2 ở chi nhánh Thủ Đức
- Hình 6: Tầng 3, 4 và 5 ở chi nhánh Thủ Đức

## BẢNG

- Bảng 1: Địa chỉ IP cho chi nhánh Quận 3
- Bảng 2: Địa chỉ IP cho trụ sở Thủ Đức
- Bảng 3: VPN GRE tunnel
- Bảng 4: HSRP
- Bảng 5: Thiết bị và địa chỉ IP
- Bảng 6: Chi phí cho thiết bị
- Bảng 7: Chi phí dịch vụ

## Giới thiệu tổng quan

Đề tài tập trung vào việc triển khai thiết kế và quản lý một hệ thống mạng cho công ty Outsource O-UIT với các yêu cầu cụ thể cho trụ sở chính tại Thủ Đức và một chi nhánh tại Quận 3.

- **Trụ sở chính Thủ Đức**: Bao gồm các bộ phận quản lý như CEO, HR, Project Manager, Technical Manager, Business Analyst, IT Manager cùng các nhóm Developer và Tester. Đây là nơi tập trung các hoạt động quản lý và phát triển dự án cho thị trường nước ngoài, gồm Data Center và các văn phòng làm việc.
- **Chi nhánh Quận 3**: Là nơi làm việc chính của các nhóm Developer và Tester cho các dự án thuộc thị trường trong nước.

## Các thông tin cơ bản về đề tài

### Yêu cầu của Công ty

#### Trụ sở chính Thủ Đức
- Developer và Tester chỉ được sử dụng máy bàn tại công ty, không sử dụng laptop riêng để truy cập vào mạng công ty.
- CEO, HR, Project Manager, Technical Manager, Business Analyst, IT Manager được sử dụng laptop, truy cập vào hệ thống wifi nội bộ sử dụng tài khoản xác thực.
- Một hệ thống wifi public với đường kết nối Internet riêng.
- Hệ thống phần cứng để triển khai hệ thống server ảo phục vụ cho việc deploy các ứng dụng trong giai đoạn test.
- Sử dụng dịch vụ Cloud cho môi trường staging để khách có trải nghiệm trước khi đưa ra thực tế.

#### Chi nhánh Quận 3
- Developer và Tester chỉ được sử dụng máy bàn tại công ty, không sử dụng laptop riêng để truy cập vào mạng công ty.
- Sử dụng kết nối VPN site-to-site để deploy ứng dụng lên hệ thống tại Data Center.
- Một hệ thống wifi với đường kết nối Internet riêng.

## Thiết kế hệ thống mạng

## Mô hình mạng logic

![Mô hình mạng logic](./media/image1.png)

**Hình 1. Mô hình mạng logic**

### Chi nhánh Quận 3

![Chi nhánh Quận 3](./media/image2.png)

**Hình 2. Chi nhánh Quận 3**

#### Chi tiết các tầng

![Chi tiết các tầng ở chi nhánh Quận 3](./media/image3.png)

**Hình 3. Chi tiết các tầng ở chi nhánh Quận 3**

### Trụ sở Thủ Đức

![Trụ sở Thủ Đức](./media/image4.png)

**Hình 4. Trụ sở Thủ Đức**

#### Chi tiết các tầng

![Tầng 1 và 2 ở chi nhánh Thủ Đức](./media/image5.png)

**Hình 5. Tầng 1 và 2 ở chi nhánh Thủ Đức**

![Tầng 3, 4 và 5 ở chi nhánh Thủ Đức](./media/image6.png)

**Hình 6. Tầng 3, 4 và 5 ở chi nhánh Thủ Đức**

## Đặt địa chỉ IP cho hệ thống mạng và thiết bị

### Chi nhánh Quận 3

| Số lượng thiết bị cần gán địa chỉ | Địa chỉ mạng (Network Address) | Subnet Mask       | Số lượng địa chỉ tối đa có thể dùng tại phân mạng này | Tên mạng             |
|----------------------------------|-------------------------------|-------------------|-------------------------------------------------------|---------------------|
| 2                                | 10.10.20.0                    | 255.255.255.252   | 4                                                     | ISP - R1            |
| 2                                | 20.20.30.0                    | 255.255.255.252   | 4                                                     | ISP - R2            |
| 40                               | 192.168.100.0                 | 255.255.255.192   | 62                                                    | VLAN 100 - Developer |
| 40                               | 192.168.200.0                 | 255.255.255.192   | 62                                                    | VLAN 200 - Tester    |
| Không cố định                    | 172.168.1.0                   | 255.255.255.0     | 254                                                   | Wireless Router      |
| 2                                | 192.168.15.0                  | 255.255.255.252   | 4                                                     | R1 - MLS1           |
| 2                                | 192.168.15.4                  | 255.255.255.252   | 4                                                     | R1 - MLS2           |
| 2                                | 192.168.15.8                  | 255.255.255.252   | 4                                                     | R2 - MLS1           |
| 2                                | 192.168.15.12                 | 255.255.255.252   | 4                                                     | R2 - MLS2           |

### Trụ sở Thủ Đức

| Số lượng thiết bị cần gán địa chỉ | Địa chỉ mạng (Network Address) | Subnet Mask       | Số lượng địa chỉ tối đa có thể dùng tại phân mạng này | Tên mạng                   |
|----------------------------------|-------------------------------|-------------------|-------------------------------------------------------|---------------------------|
| 2                                | 30.30.40.0                    | 255.255.255.252   | 4                                                     | ISP - R3                  |
| 2                                | 40.40.50.0                    | 255.255.255.252   | 4                                                     | ISP - R4                  |
| 40                               | 192.168.10.0                  | 255.255.255.192   | 62                                                    | VLAN 10 - Developer       |
| 40                               | 192.168.20.0                  | 255.255.255.192   | 62                                                    | VLAN 20 - Tester          |
| 40                               | 192.168.30.0                  | 255.255.255.192   | 62                                                    | VLAN 30 - IT Manager      |
| 40                               | 192.168.40.0                  | 255.255.255.192   | 62                                                    | VLAN 40 - Technical Manager |
| 40                               | 192.168.50.0                  | 255.255.255.192   | 62                                                    | VLAN 50 - Business Analyst |
| 40                               | 192.168.60.0                  | 255.255.255.192   | 62                                                    | VLAN 60 - Project Manager  |
| 40                               | 192.168.70.0                  | 255.255.255.192   | 62                                                    | VLAN 70 - HR              |
| 40                               | 192.168.80.0                  | 255.255.255.192   | 62                                                    | VLAN 80 - CEO             |
| 208                              | 192.168.90.0                  | 255.255.255.0     | 254                                                   | VLAN 90 - Private Wifi    |
| Không cố định                    | 172.16.2.0                    | 255.255.255.0     | 254                                                   | Public Wifi               |
| 2                                | 192.168.16.0                  | 255.255.255.252   | 4                                                     | R3 - MLS3                 |
| 2                                | 192.168.16.4                  | 255.255.255.252   | 4                                                     | R3 - MLS4                 |
| 2                                | 192.168.16.8                  | 255.255.255.252   | 4                                                     | R4 - MLS3                 |
| 2                                | 192.168.16.12                 | 255.255.255.252   | 4                                                     | R4 - MLS4                 |
| 4                                | 192.168.17.0                  | 255.255.255.248   | 6                                                     | Data Center to R3 and R4  |

### VPN GRE tunnel

| Số lượng thiết bị cần gán địa chỉ | Địa chỉ mạng (Network Address) | Subnet Mask       | Số lượng địa chỉ tối đa có thể dùng tại phân mạng này | Tên mạng |
|----------------------------------|-------------------------------|-------------------|-------------------------------------------------------|---------|
| 2                                | 10.0.0.0                      | 255.255.255.252   | 2                                                     | R1 - R3 |
| 2                                | 10.0.1.0                      | 255.255.255.252   | 2                                                     | R1 - R4 |
| 2                                | 10.0.2.0                      | 255.255.255.252   | 2                                                     | R2 - R3 |
| 2                                | 10.0.3.0                      | 255.255.255.252   | 2                                                     | R2 - R4 |

### HSRP

| Thiết bị  | HSRP Group và Virtual IP                                                                                       | Vai trò |
|-----------|---------------------------------------------------------------------------------------------------------------|---------|
| Q3-MLS1   | HSRP Group 100 - 192.168.100.3<br>HSRP Group 200 - 192.168.200.3                                              | Active  |
| Q3-MLS2   |                                                                                                               | Standby |
| TD-MLS3   | HSRP Group 10 - 192.168.10.3<br>HSRP Group 20 - 192.168.20.3<br>HSRP Group 30 - 192.168.30.3<br>HSRP Group 40 - 192.168.40.3<br>HSRP Group 50 - 192.168.50.3<br>HSRP Group 60 - 192.168.60.3<br>HSRP Group 70 - 192.168.70.3<br>HSRP Group 80 - 192.168.80.3<br>HSRP Group 90 - 192.168.90.3 | Active  |
| TD-MLS4   |                                                                                                               | Standby |

### Bảng thiết bị và địa chỉ IP

| Tên thiết bị             | Cổng giao tiếp | Địa chỉ         | Subnet mask       | Cổng xuất thông tin mặc định (Default gateway) |
|--------------------------|----------------|-----------------|-------------------|-----------------------------------------------|
| ISP                      | S0/1/0         | 10.10.20.1      | 255.255.255.252   |                                               |
|                          | S0/1/1         | 20.20.30.1      | 255.255.255.252   |                                               |
|                          | S0/2/0         | 30.30.40.1      | 255.255.255.252   |                                               |
|                          | S0/2/1         | 40.40.50.1      | 255.255.255.252   |                                               |
|                          | G0/0/0         | 50.50.60.1      | 255.255.255.248   |                                               |
|                          | G0/0/1         | 60.60.70.1      | 255.255.255.248   |                                               |
| R1                       | G0/0/0         | 192.168.15.5    | 255.255.255.252   |                                               |
|                          | G0/0/1         | 192.168.15.1    | 255.255.255.252   |                                               |
|                          | S0/1/0         | 10.10.20.2      | 255.255.255.252   |                                               |
|                          | Tunnel0        | 10.0.0.1        | 255.255.255.252   |                                               |
|                          | Tunnel1        | 10.0.1.1        | 255.255.255.252   |                                               |
| R2                       | G0/0/0         | 192.168.15.9    | 255.255.255.252   |                                               |
|                          | G0/0/1         | 192.168.15.13   | 255.255.255.252   |                                               |
|                          | S0/1/0         | 20.20.30.2      | 255.255.255.252   |                                               |
|                          | Tunnel0        | 10.0.2.1        | 255.255.255.252   |                                               |
|                          | Tunnel1        | 10.0.3.1        | 255.255.255.252   |                                               |
| Q3-MLS1                  | F0/1           | 192.168.15.2    | 255.255.255.252   |                                               |
|                          | F0/2           | 192.168.15.10   | 255.255.255.252   |                                               |
|                          | VLAN100        | 192.168.100.1   | 255.255.255.192   |                                               |
|                          | VLAN200        | 192.168.200.1   | 255.255.255.192   |                                               |
| Q3-MLS2                  | F0/1           | 192.168.15.14   | 255.255.255.252   |                                               |
|                          | F0/2           | 192.168.15.6    | 255.255.255.252   |                                               |
|                          | VLAN100        | 192.168.100.2   | 255.255.255.192   |                                               |
|                          | VLAN200        | 192.168.200.2   | 255.255.255.192   |                                               |
| Q3’s Wifi Public Floor 1 | LAN            | 172.168.1.1     | 255.255.255.0     |                                               |
| Q3’s Wifi Public Floor 2 | LAN            | 172.168.1.2     | 255.255.255.0     |                                               |
| R3                       | G0/0/0         | 192.168.16.1    | 255.255.255.252   |                                               |
|                          | G0/0/1         | 192.168.16.5    | 255.255.255.252   |                                               |
|                          | G0/0/2         | 192.168.17.1    | 255.255.255.248   |                                               |
|                          | S0/2/0         | 30.30.40.2      | 255.255.255.252   |                                               |
|                          | Tunnel0        | 10.0.0.2        | 255.255.255.252   |                                               |
|                          | Tunnel1        | 10.0.2.2        | 255.255.255.252   |                                               |
| R4                       | G0/0/0         | 192.168.16.13   | 255.255.255.252   |                                               |
|                          | G0/0/1         | 192.168.16.9    | 255.255.255.252   |                                               |
|                          | G0/0/2         | 192.168.17.2    | 255.255.255.248   |                                               |
|                          | S0/2/0         | 30.30.40.2      | 255.255.255.252   |                                               |
|                          | Tunnel0        | 10.0.1.2        | 255.255.255.252   |                                               |
|                          | Tunnel1        | 10.0.3.2        | 255.255.255.252   |                                               |
| TD-MLS3                  | F0/8           | 192.168.16.10   | 255.255.255.252   |                                               |
|                          | F0/20          | 192.168.16.2    | 255.255.255.252   |                                               |
|                          | VLAN10         | 192.168.10.1    | 255.255.255.192   |                                               |
|                          | VLAN20         | 192.168.20.1    | 255.255.255.192   |                                               |
|                          | VLAN30         | 192.168.30.1    | 255.255.255.192   |                                               |
|                          | VLAN40         | 192.168.40.1    | 255.255.255.192   |                                               |
|                          | VLAN50         | 192.168.50.1    | 255.255.255.192   |                                               |
|                          | VLAN60         | 192.168.60.1    | 255.255.255.192   |                                               |
|                          | VLAN70         | 192.168.70.1    | 255.255.255.192   |                                               |
|                          | VLAN80         | 192.168.80.1    | 255.255.255.192   |                                               |
|                          | VLAN90         | 192.168.90.1    | 255.255.255.0     |                                               |
| TD-MLS4                  | F0/8           | 192.168.16.6    | 255.255.255.252   |                                               |
|                          | F0/20          | 192.168.16.14   | 255.255.255.252   |                                               |
|                          | VLAN10         | 192.168.10.2    | 255.255.255.192   |                                               |
|                          | VLAN20         | 192.168.20.2    | 255.255.255.192   |                                               |
|                          | VLAN30         | 192.168.30.2    | 255.255.255.192   |                                               |
|                          | VLAN40         | 192.168.40.2    | 255.255.255.192   |                                               |
|                          | VLAN50         | 192.168.50.2    | 255.255.255.192   |                                               |
|                          | VLAN60         | 192.168.60.2    | 255.255.255.192   |                                               |
|                          | VLAN70         | 192.168.70.2    | 255.255.255.192   |                                               |
|                          | VLAN80         | 192.168.80.2    | 255.255.255.192   |                                               |
|                          | VLAN90         | 192.168.90.2    | 255.255.255.0     |                                               |
| TD’s Wifi Public Floor 2 | LAN            | 172.168.2.1     | 255.255.255.0     |                                               |
|                          | Internet       | 60.60.70.2      | 255.255.255.248   |                                               |
| TD’s Wifi Public Floor 3 | LAN            | 172.168.2.2     | 255.255.255.0     |                                               |
|                          | Internet       | 60.60.70.3      | 255.255.255.248   |                                               |
| TD’s Wifi Public Floor 4 | LAN            | 172.168.2.3     | 255.255.255.0     |                                               |
|                          | Internet       | 60.60.70.4      | 255.255.255.248   |                                               |

## Chi phí hoạt động cho toàn hệ thống

- **Tổng chi phí theo năm**: 1,074,669,760 VNĐ
- **Tổng chi phí theo tháng**: 813,401,040 VNĐ
- Tổng chi phí đã bao gồm dịch vụ mạng.

## Chi phí cho thiết bị

| Loại thiết bị      | Mẫu nhóm sản phẩm (Model number) | Số lượng thiết bị | Số lượng và loại cổng giao tiếp trên thiết bị                                                                 | Mô tả/Chức năng                                                                                                                                                                                                                                                                                                                                                              | Đơn giá ước tính |
|--------------------|----------------------------------|-------------------|-------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|
| Router             | ISR4331/K9                       | 10                | - 3 cổng WAN/LAN<br>- 2 cổng hỗ trợ RJ-45<br>- 2 cổng hỗ trợ SFP<br>- 1 cổng quản lý USB Console<br>- 1 cổng Serial RJ-45 Console<br>- 1 cổng RJ-45 Serial Auxiliary | - Dịch vụ tích hợp: Hỗ trợ âm thanh, video, an ninh và dữ liệu.<br>- Tốc độ cao: Triển khai hiệu quả trong môi trường WAN.<br>- Hiệu suất đám mây: Tốc độ nhanh cho dịch vụ đám mây.<br>- Quản lý ứng dụng: Giám sát và tối ưu hóa ứng dụng từ xa.<br>- FlexVPN: Cấu hình thống nhất và bảo mật mạnh mẽ với tường lửa và phòng chống xâm nhập.<br>- Hỗ trợ Cisco IOS XE: Dễ dàng cập nhật và bảo vệ đầu tư. | 49,500,000 VNĐ   |
| Switch Layer 3     | WS-C3560V2-24TS-S                | 4                 | - 24 cổng Fast Ethernet (10/100 Mbps)<br>- 2 cổng Gigabit Ethernet (SFP)<br>- 1 cổng Console (RJ-45)<br>- 1 cổng AUX (RJ-45) | - Hiệu suất cao: Phù hợp cho mạng LAN doanh nghiệp nhỏ đến vừa.<br>- Chuyển mạch Layer 3: Hỗ trợ định tuyến IP cơ bản.<br>- QoS tiên tiến: Tăng cường hiệu suất mạng và tối ưu hóa lưu lượng truy cập.<br>- Hỗ trợ bảo mật: Cung cấp VLAN, ACL và xác thực truy cập.<br>- Tích hợp quản lý từ xa: Qua giao diện CLI và SNMP. | 46,813,000 VNĐ   |
| Switch Layer 2     | WS-C2960-24TT-L                  | 11                | - 24 cổng Ethernet 10/100 Mbps<br>- 2 cổng 10/100/1000 Mbps uplink (RJ-45)<br>- 1 cổng Console (RJ-45)       | - Thiết bị chuyển mạch Layer 2: Đảm bảo kết nối ổn định cho các thiết bị trong mạng LAN.<br>- Hỗ trợ VLAN: Tăng cường bảo mật và phân chia mạng.<br>- Cấu hình dễ dàng: Quản lý qua CLI hoặc giao diện web.<br>- Tiết kiệm năng lượng: Công nghệ tiết kiệm năng lượng tiên tiến. | 13,650,000 VNĐ   |
| Router Wi-Fi       | WRT300N                          | 5                 | - 4 cổng LAN (10/100 Mbps)<br>- 1 cổng WAN (10/100 Mbps)<br>- Hỗ trợ chuẩn Wi-Fi N (802.11n)                | - Tích hợp Wi-Fi tốc độ cao chuẩn N: Hỗ trợ băng thông lớn hơn so với chuẩn G.<br>- Cài đặt dễ dàng: Qua giao diện web.<br>- Tính năng bảo mật: WPA/WPA2 và tường lửa tích hợp.<br>- Phù hợp sử dụng tại gia đình hoặc văn phòng nhỏ.                                                                            | 1,150,000 VNĐ    |
| Server             | Dell PowerEdge R630 NVMe 1U Server | 1                 | - 4 cổng LAN (1Gbps)<br>- 2 cổng LAN (10Gbps)<br>- 3 khe mở rộng PCIe 3.0<br>- Hỗ trợ quản lý từ xa iDRAC8 | - Lưu trữ linh hoạt, xử lý mật độ cao.<br>- Cấu hình dễ dàng, đáng tin cậy cho ứng dụng kinh doanh quan trọng.<br>- Quản lý tự động, triển khai nhanh, giao diện trực quan.<br>- Dễ dàng mở rộng.                                              | 12,700,000 VNĐ   |
| Access Point       | UniFi AC Lite                    | 5                 | - 1 cổng LAN 10/100/1000Mbps                                                                               | - Thiết bị thu phát sóng WiFi tốc độ cao, phủ sóng ổn định cho văn phòng hoặc gia đình.                                                                                                                                                                                                                      | 13,050,000 VNĐ   |
| **Tổng**           |                                  |                   |                                                                                                             |                                                                                                                                                                                                                                             | **789,652,000 VNĐ** |

## Chi phí dịch vụ

| Dịch vụ                | Mô tả                                                               | Đơn giá                | Thành tiền                                |
|------------------------|--------------------------------------------------------------------|------------------------|------------------------------------------|
| Thuê mạng nội bộ       | F500 PLUS: Gói đường truyền mạng doanh nghiệp của Viettel          | 17,600,000 VNĐ/tháng   | 17,600,000 VNĐ/tháng<br>211,200,000 VNĐ/năm |
| Thuê mạng công cộng    | VIP600: Gói đường truyền mạng doanh nghiệp của Viettel             | 6,600,000 VNĐ/tháng    | 6,600,000 VNĐ/tháng<br>79,200,000 VNĐ/năm |
| Cloud AWS              | Amazon Elastic Compute Cloud (EC2) gói On-Demand Instances          | 630,720 VNĐ/tháng      | 179,760 VNĐ/tháng<br>2,186,400 VNĐ/năm   |
| **Tổng**               |                                                                    | **24,379,760 VNĐ/tháng** | **292,586,400 VNĐ/năm**                  |

## Các nguồn tài liệu tham khảo

1. [Cisco 1941 Series Integrated Services Routers Data sheet - Cisco](https://www.cisco.com/c/en/us/products/collateral/routers/1900-series-integrated-services-routers-isr/data_sheet_c78_556319.html)
2. [Cisco Catalyst 9200 Series Switches Data Sheet - Cisco](https://www.cisco.com/c/en/us/products/collateral/switches/catalyst-9200-series-switches/nb-06-cat9200-ser-data-sheet-cte-en.html)
3. [Cisco Catalyst 1000 Series Switches Data Sheet - Cisco](https://www.cisco.com/c/en/us/products/collateral/switches/catalyst-1000-series-switches/nb-06-cat1k-ser-switch-ds-cte-en.html?oid=otren019232)
4. [Cisco Catalyst 2960-S Series Switches Data Sheet - Cisco](https://www.cisco.com/c/en/us/products/collateral/switches/catalyst-2960-s-series-switches/data_sheet_c78-726680.html)
5. [Gói cước F500 PLUS Internet Viettel mới nhất năm 2023](https://internetviettel.vn/goi-cuoc-f500-plus-internet-viettel.html)
6. [Access Point UniFi AC Lite (UAP-AC-Lite)](https://viettuans.vn/bo-phat-wifi-unifi-uap-ac-lite?gad_source=1&gclid=CjwKCAiA6t-6BhA3EiwAltRFGH0kZuwfzufSfDtZXC_NrCxoRoLKXBiz7MBeBy5inMcIkYWG7xDDxRoCYrgQAvD_BwE)
7. [Dell PowerEdge R630 NVMe 1U Server](https://www.theserverstore.com/dell-poweredge-r630-nvme-1u-server.html)
8. [Router Wifi Linksys WRT300N](https://fptcomputer.com/bo-phat-wifi-xuyen-tuong-linksys-wrt300n-i136129234-s138302371-nl-15975350.html)
9. [Switch layer 2 CISCO Catalyst 2960 WS-C2960-24TT-L](https://smcom.vn/san-pham/switch-cisco-catalyst-2960-ws-c2960-24tt-l/)
10. [Switch layer 3 CISCO Catalyst 3560 WS-C3560V2-24TS-S](https://smcom.vn/san-pham/switch-cisco-catalyst-3560-ws-c3560v2-24ts-s/)
11. Amazon EC2 instance t3.micro