---
title: "Lab 04: Cấu hình Dos Policy trên Fortigate."
date: 2026-12-06
draft: false
description: "DOS Policy"
tags: ["Fortigate", "DOS"]
---

>**Lưu ý.** Thiết bị sử trong bài lab là Image Fortigate 7.0.3, các phiên bản image khác thao tác tương tự.

## Mục tiêu
Cấu hình Dos Policy trên tường lửa Fortigate để chống lại các cuộc tấn công DDos cơ bản.

## Mô hình LAB
![](images/image-20261206T205152.webp)
## Set up ban đầu.
Đặt IP tĩnh cho máy Server
![](images/image-20261206T222442.webp)
Khởi tạo giả lập web server ở cổng 80
```
sudo python3 -m http.server 80
```
Trên Firewall Fortinet, NAT cổng 80 ra ngoài Internet để mô phỏng 1 website public, chọn Policy Object => Virtual Policy
![](images/image-20261206T222829.webp)
Tạo Rule cho phép NAT Port 80, chọn Policy => Firewall Policy
![](images/image-20261206T222952.webp)

Test từ máy Kali truy cập được web public
![](images/image-20261206T223227.webp)
## Cấu hình Dos Policy trên Fortinet
Truy cập Policy => Dos Policy => Create New và tích bật các tính năng bảo mật
![](images/image-20261206T224122.webp)
Trong thực tế không nên bật Block ngay mà nên dùng Monitor để theo dõi từ 5-7 ngày sau đó tùy vào từng doanh nghiệp sẽ có cách set ngưỡng khác nhau cho phù hợp. Tuy nhiên ở đây là Lab nên ta bật Block ngay để dùng Kali kiểm thử dịch vụ.

## Kiểm thử trên Kali
 Trên Kali, dùng Hping3 để mô phỏng cuộc tấn công TCP Syn Flood
 ```
 sudo hping3 -S -p 80 -i u1000 --rand-source 100.0.0.2
 ```
 Trên Firewall truy cập vào Anomaly để xem log
![](images/image-20261206T225243.webp)

Tiếp theo là demo cuộc tấn công ICMP Flood
```
sudo hping3 -1 -i u1000 100.0.0.2
```
Cảnh báo ICMP Flood đã xuất hiện
![](images/image-20261206T225522.webp)

Đối với UDP Flood, chúng ta có thể dùng lệnh sau để kiểm thử
```
sudo hping3 --udp -p 53 100.0.0.2
```
![](images/image-20261206T225815.webp)
Như vậy là Dos Policy mà ta cấu hình đã hoạt động, ngoài ra còn có nhiều kịch bản tấn công Dos và Scan khác, ta có thể dùng Kali để kiểm thử sau đó tinh chỉnh rule cho phù hợp với nhu cầu doanh nghiệp.