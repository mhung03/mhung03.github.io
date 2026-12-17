---
title: "Lab05: Cấu hình VPN Site to Site trên PAN"
date: 2026-11-18
draft: false
tags: ["palo-alto"]
categories: ["Firewall, PAN, VPN, Site To Site"]
---

> **Lưu ý.** Bài lab này sử dụng image PAN 10.0, các phiên bản PAN khác làm tương tự.

## Mục tiêu
Cấu hình VPN Site To Site để hai LAN kết nối được với nhau.
## Sơ đồ bài lab
![](images/image-20261209T221108.webp)

## Tạo object cho các dải mạng
Tạo object định nghĩa cho các subnet LAN của hai site để tiện cấu hình. Truy cập object, chọn Address, bấm Add ở góc dưới.
![](images/image-20261208T225555.webp)
Nếu mỗi LAN có nhiều subnet khác nhau thì tạo lần lượt object address rồi add vào 1 address group, mỗi site sẽ có 1 group address lan.
## Tạo Zone cho VPN
Thông thường sẽ có 2 zone Inside và Outside, tiến hành tạo thêm zone VPN để tách biệt lưu lượng. Vào mục Network => Zones => Add.
![](images/image-20261208T225952.webp)
## Tạo Tunnel VPN
Trong mục Network, chọn Interface => Tunnel để tạo thêm giao diện. Interface Tunnel này là 1 kênh truyền ảo Foward lưu lượng VPN của 2 site. Cần gán vào 1 Virtual Router cụ thể, security zones chọn zone VPN vừa tạo.
![](images/image-20261208T230412.webp)

## Tạo Static Route
Bước này sẽ định tuyến để FW biết đường đến được LAN của mỗi site. Trong mục Network chọn Virtual Router, sau đó click vào Virtual Router tương ứng, ở lab này là default. Chọn Static route => Add.
![](images/image-20261208T231933.webp)
Nhấn OK để lưu cấu hình.
## Tạo IKE Gateway
Bước này thiết lập phase 1 giữa 2 Firewall. Trong mục Network chọn IKE Gateways => Add
![](images/image-20261208T232310.webp)
> Lưu ý: Preshared-Key 2 site phải giống nhau.
## Tạo Ipsec Tunnels
Tiếp theo chúng ta sẽ cần thiết lập phase 2 để mã hóa dữ liệu traffic VPN. Chọn Menu Ipsec Tunnels => Add.
![](images/image-20261208T232608.webp)
Sau đó chuyển qua Proxy IDs
![](images/image-20261208T232721.webp)
## Tạo Policy cho phép các LAN ở 2 site thông nhau
Vào Policies, chọn Security => Add
![](images/image-20261208T232954.webp) ![](images/image-20261208T233003.webp) ![](images/image-20261208T233055.webp) 
Nhấn OK để lưu cấu hình.
Tiếp theo cần tạo thêm 1 Policy cho chiều ngược lại với Source là Zone VPN, Object LAN của site peer và destination là local LAN.
![](images/image-20261208T233408.webp)
Đây là toàn bộ các bước cấu hình ở đầu HCM, sau đó ở FW HN thì cũng cấu hình tương tự.
## Kiểm tra dịch vụ
Vào Network => Ipsec tunnels trên FW hai đầu phải thấy xanh như này
![](images/image-20261210T221428.webp) ![](images/image-20261210T221446.webp)
Từ HN ping sang HCM
![](images/image-20261210T221503.webp)
Từ HCM sang HN
![](images/image-20261210T221517.webp)