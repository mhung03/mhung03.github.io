---
title: "Lab 03: Cấu hình SD-WAN trên tường lửa Fortigate"
date: 2026-12-05
draft: false
description: "SDWAN Fortigate"
tags: ["Fortigate", "SDWAN"]
---

>**Lưu ý.** Thiết bị sử trong bài lab là Image Fortigate 7.0.3, các phiên bản image khác thao tác tương tự.

## Mục tiêu
Cấu hình SDWAN trên Firewall Fortinet để load-balancing, failover giữa các đường truyền tự động: 

- **Tăng tính sẵn sàng**: Tự động chuyển sang đường truyền dự phòng khi đường chính bị chậm, mất gói tin hoặc latency cao.
- **Load Balancing & Tối ưu băng thông**: Sử dụng nhiều đường WAN song song (Maximize Bandwidth), tăng tổng throughput.
- **Application-aware routing**: Ưu tiên đường truyền tốt nhất cho từng loại ứng dụng (VoIP, Video, Web, ERP, Cloud…).
- **Giảm chi phí**: Sử dụng đường truyền rẻ (fiber + 4G) một cách thông minh, chỉ dùng đường đắt tiền khi cần thiết.
- **Giám sát chất lượng thực tế**: Đo latency, jitter, packet loss, MOS score (cho voice/video).
- **Dễ quản lý**: Giao diện GUI trực quan, hỗ trợ CLI mạnh mẽ, tích hợp tốt với FortiManager.

## Sơ đồ đấu nối
![](images/image-20261206T103318.webp)

## Setup ban đầu cho Fortigate
Mở Terminal Fortigate và cấu hình như sau.
![](images/image-20261206T095727.webp)
Trên PC set tĩnh dải 192.168.1.x/24 và truy cập vào Firewall qua http://192.168.1.1.
![](images/image-20261206T100146.webp)

Tiếp theo set IP tĩnh hai đường WAN1 và WAN2 theo 2 nhà mạng VNPT và FPT như TOPO mẫu. Truy cập Network => Interface => Chọn port WAN tương ứng.
![](images/image-20261206T100716.webp) ![](images/image-20261206T101110.webp)

## Cấu hình SDWAN Member
Vào Network => SD-WAN => SD-WAN Zones => Chọn Create New => SDWAN Member và add 2 cổng WAN vào
![](images/image-20261206T102106.webp) ![](images/image-20261206T102121.webp) ![](images/image-20261206T102136.webp)

Tiếp theo cần cấu hình Default Route cho SDWAN, vào mục Network => Static Route => Create New
![](images/image-20261206T102313.webp)

Để kiểm tra xem SD-WAN được cấu hình thành công chưa, vào CLI và gõ lệnh sau để kiểm tra
![](images/image-20261206T102520.webp)

Nếu thấy dòng S* 0.0.0.0/0 trỏ qua cả hai WAN như trong hình là thành công.

## Cấu hình SD-WAN Performance SLA và Rule
Trong Network > SD-WAN → Tab Performance SLA → Create New.
![](images/image-20261206T110420.webp)
Kiểm tra SLA sau khi cấu hình
![](images/image-20261206T110843.webp)
## Cấu hình Rule cho SDWAN 
| Chiến lược (Strategy) | Cần SLA Target? | Cách chọn cổng WAN | Kịch bản sử dụng điển hình |
| :--- | :---: | :--- | :--- |
| **Manual** | Không | Đi cố định theo thứ tự cổng khai báo | Ép lưu lượng đi 1 đường cố định (chỉ đổi khi đứt hẳn) |
| **Best Quality** | Không | Chọn 1 đường có chỉ số đo tốt nhất (Latency, Jitter, Loss...) | VoIP, họp trực tuyến (Zoom, Teams), dịch vụ nhạy cảm độ trễ |
| **Lowest Cost (SLA)** | **Có** | Lọc các đường đạt SLA Target, chọn đường có Cost thấp nhất | Chạy chính – phụ (Active/Backup) chuyển mạch theo chất lượng |
| **Maximize Bandwidth (SLA)** | **Có** | Cân bằng tải đồng thời trên tất cả các đường đạt SLA Target | Truy cập web, tải dữ liệu, tận dụng băng thông cả 2 nhà mạng |

Trong bài Lab này chúng ta sẽ cấu hình Lowest Cost
![](images/image-20261206T111234.webp) ![](images/image-20261206T111253.webp)
> **Lưu ý:** chọn port1 trước, port2 sau (nếu chưa chỉnh Cost trên SD-WAN Member thì cả hai đều bằng 0, FortiGate sẽ ưu tiên theo thứ tự bạn xếp ở đây; hoặc bạn vào sửa Cost của port2 lên 10 cho rõ nghĩa).
## Đặt IP trên hai router giả lập hai ISP và Router Internet
Router VNPT
![](images/image-20261206T104132.webp)
Router FPT
 ![](images/image-20261206T104427.webp)
 Router Internet
 ![](images/image-20261206T104647.webp)

 ## Cấu hình OSPF để các tuyến đường học được nhau
 Trong môi trường LAB, ta có thể dùng OSPF để các Router học tuyến đường của nhau tự động giúp tiết kiệm thời gian, tuy nhiên ở ngoài thực tế giũa các ISP với nhau sẽ dùng BGP chứ không thể dùng OSPF được.

Trên cả 3 router, cấu hình OSPF như sau: 

 ```
Router(config)#router ospf 1
Router(config-router)#
Router(config-router)#net
Router(config-router)#network 0.0.0.0 255.255.255.255 area 0

 ```

 Test ping từ Fortigate tới lo0 8.8.8.8
 ![](images/image-20261206T105552.webp)

## Test dịch vụ
Từ PC trong LAN ping -t tới 8.8.8.8 và shutdown WAN FPT xem có tự failover qua VNPT không 
![](images/image-20261206T140136.webp)
Khi shutdown đường WAN FPT thì dịch vụ tự chuyển sang VNPT, ping chỉ time out mất 2 gói, như vậy cấu hình SDWAN đã hoạt động.
