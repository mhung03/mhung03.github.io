---
title: "Hướng dẫn Update Firmware tường lửa Fortigate."
date: 2026-11-29
draft: false
description: "Up Firm Fortigate"
tags: ["Fortigate", "Firmware"]
---

## Mục đích
Hướng dẫn quá trình nâng cấp Firmware (FortiOS) cho thiết bị Fortigate nhằm:
- Cập nhật phiên bản Firmware mới để khắc phục lỗi và lỗ hổng bảo mật.
- Cải thiện hiệu năng và độ ổn định của hệ thống.
- Đảm bảo khả năng tương thích với các tính năng bảo mật mới.
- Duy trì hoạt động ổn định của hệ thống mạng sau khi nâng cấp.

## Chuẩn bị
**Kiểm tra thông tin thiết bị**
- Đăng nhập vào giao diện quản trị FortiGate (GUI), kiểm tra các thông tin:
- Model thiết bị FortiGate.
- Phiên bản FortiOS hiện tại.
- Serial Number.
- Trạng thái hoạt động của thiết bị.
- Trạng thái HA (nếu có).
- Dung lượng bộ nhớ và tài nguyên hệ thống.

Có thể dùng câu lệnh CLI
```
get system status
```
> Lưu ý: Nên mở IP Wan để test ping -t trong suốt quá trình nâng cấp để biết được bao giờ Firewall online.

**Sao lưu cấu hình thiết bị**

Trước khi nâng cấp, bắt buộc sao lưu cấu hình hiện tại.

Thực hiện trên GUI:
- Đăng nhập FortiGate.
- Truy cập Dashboard → System Information.
- Tìm mục Configuration.
- Chọn Backup.
- Lưu file cấu hình về máy tính quản trị.
- Đặt tên file theo Model, phiên bản Firmware và ngày sao lưu.

![alt text](images/image.png)![alt text](images/image-1.png)
Đặt tên cho file backup cấu hình và lưu xuống máy.
![alt text](images/image-2.png)
## Update Firmware cho Fortinet
Ở đây chúng ta sẽ update firmware qua tính năng Fabric Upgrade có sẵn trên Fortinet.

Đầu tiên truy cập Fabric Upgrade qua tùy chọn System => Firmware & Registration => Fabric Upgrade
![alt text](images/image-3.png)

Tích chọn vào Firmware đang được đề xuất và bấm next
![alt text](images/image-5.png)

Nếu update luôn chúng ta chọn Immediate, nếu cần set lịch tự động chọn custom, ở đây ta sẽ chọn update ngay lập tức, lưu ý khi update Firmware, Fortinet sẽ reboot lại. Chính vì vậy update ngay thường sử dụng trong thời gian bảo trì cho phép downtime hệ thống.

Tiếp theo chọn Confirm and Backup Config để bắt đầu quá trình update firmware.
![alt text](images/image-6.png)

Đợi một lúc sau khi Firewall online chọn System => Firmware Registration để kiểm tra phiên bản Firmware mới
![alt text](images/image-7.png)ê

Quá trình update Firmware lên phiên bản mới hoàn tất.