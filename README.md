<div align="center">

# Thiết kế và Đánh giá Hiệu năng Mạng cho Trường Đại học

**Thiết kế hạ tầng mạng cho trường đại học 4 tòa nhà (~1000 sinh viên) và đánh giá hiệu năng bằng EVE-NG + PRTG Network Monitor**

![Cisco](https://img.shields.io/badge/Cisco-IOS%20%7C%20ASA-1BA0D7?logo=cisco&logoColor=white)
![Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-049fd9)
![EVE-NG](https://img.shields.io/badge/EVE--NG-Lab-orange)
![PRTG](https://img.shields.io/badge/PRTG-Network%20Monitor-f4b400)
![VLAN](https://img.shields.io/badge/VLAN%20%C2%B7%20HSRP%20%C2%B7%20OSPF-network-blue)
![SNMP](https://img.shields.io/badge/SNMP%20%C2%B7%20ICMP-monitoring-green)

</div>

## Thông tin đồ án

| | |
|---|---|
| **Học phần** | Thiết kế và hiệu năng mạng (báo cáo môn học) |
| **Trường / Khoa** | Học viện Công nghệ Bưu chính Viễn thông (PTIT) – Khoa Viễn thông |
| **Giảng viên hướng dẫn** | PGS.TS Nguyễn Tiến Ban |
| **Sinh viên thực hiện** | Lương Hải Khoa – B22DCVT293 – lớp D22VTMD03 |
| **Nhóm môn học** | 05-11 |
| **Năm** | 2026 |

📄 **Báo cáo đầy đủ (60 trang):** [`docs/bao-cao-TKVHNM.pdf`](docs/bao-cao-TKVHNM.pdf)

## Tóm tắt

Đồ án đi qua đủ vòng đời của một dự án mạng: khảo sát yêu cầu → thiết kế mạng logic → thiết kế mạng vật lý → dự toán chi phí → dựng mô hình giám sát và đo đạc hiệu năng. Phần logic được dựng và cấu hình trên **Cisco Packet Tracer**, phần giám sát và kiểm thử hiệu năng được thực hiện trên **EVE-NG** kết hợp **PRTG Network Monitor**.

| Hạng mục | Nội dung |
|---|---|
| **Quy mô** | 4 tòa nhà (A1–A4), khoảng 1000 sinh viên, 180 máy trạm |
| **Kiến trúc** | Phân cấp 3 lớp: Core – Distribution – Access |
| **Phân đoạn mạng** | 8 VLAN /24 (VLAN 10–80), DHCP tập trung trên Core Switch |
| **Dự phòng** | Cặp Core Switch Layer 3 chạy HSRP (gateway ảo `.254`), định tuyến OSPF area 0 |
| **Biên mạng & bảo mật** | Router Cisco 2811 + Firewall Cisco ASA 5506-X (vùng OUTSIDE / VungSERVER / INSIDE), NAT tĩnh cho web server |
| **Không dây** | Wireless LAN Controller quản lý tập trung các Access Point, định hướng Wi-Fi 6 |
| **Đường truyền** | Cáp quang đơn mode 10 Gbps giữa các tòa, UTP Cat6A trong từng tầng, hai ISP độc lập |
| **Giám sát** | EVE-NG + PRTG qua SNMPv2c và ICMP, 3 kịch bản kiểm thử (bình thường, quá tải, đứt kết nối) |
| **Dự toán** | ≈ 1,74 tỷ VNĐ (chưa gồm thi công, bản quyền phần mềm, đào tạo) |

## Mục lục

1. [Bối cảnh và yêu cầu](#1-bối-cảnh-và-yêu-cầu)
2. [Thiết kế mạng logic](#2-thiết-kế-mạng-logic)
3. [Thiết kế mạng vật lý](#3-thiết-kế-mạng-vật-lý)
4. [Giám sát và đánh giá hiệu năng](#4-giám-sát-và-đánh-giá-hiệu-năng)
5. [Phạm vi, hạn chế và hướng phát triển](#5-phạm-vi-hạn-chế-và-hướng-phát-triển)
6. [Cấu trúc thư mục](#6-cấu-trúc-thư-mục)

---

## 1. Bối cảnh và yêu cầu

| Tòa | Chức năng | Quy mô |
|---|---|---|
| **A1** | Kỹ thuật và thực hành: Tầng 1 phòng Server, Tầng 2 phòng Kỹ thuật (trung tâm điều hành mạng), Tầng 3–4 phòng máy | 4 tầng, ~250 m²/tầng |
| **A2, A3** | Giảng đường | 3 tầng mỗi tòa, ~350 m²/tầng |
| **A4** | Hành chính: tuyển sinh và văn phòng Đoàn, hành chính, phòng họp, phòng chờ giảng viên | 4 tầng, ~250 m²/tầng |

**Mục tiêu thiết kế**

- **Chịu tải mật độ cao:** hàng trăm sinh viên ở giảng đường A2, A3 truy cập đồng thời; phòng máy A1 phục vụ thi trực tuyến.
- **Sẵn sàng cao:** mục tiêu uptime 99,99% cho cụm máy chủ tại A1, không có điểm lỗi đơn.
- **Bảo mật theo chiều sâu:** cô lập khối hành chính (A4) khỏi sinh viên và khách; chống giả mạo IP/MAC từ phòng thực hành.
- **Quản trị tập trung** từ phòng Kỹ thuật (A1, tầng 2).

**Nhu cầu băng thông và Internet**

| Khu vực | Tải đỉnh | Băng thông yêu cầu |
|---|---|---|
| Wi-Fi giảng đường | ~500 thiết bị × 2 Mbps | ≈ 1 Gbps |
| Phòng máy (thi trực tuyến) | 160 máy × 10 Mbps | ≈ 1,6 Gbps |
| Khối hành chính | 18 thiết bị văn phòng | 100 Mbps cam kết, độ trễ thấp |

Hai đường truyền độc lập: **Leased Line** (500 Mbps–1 Gbps CIR) cho Server và khối hành chính, **FTTH** (1–2 Gbps) cho Wi-Fi sinh viên và phòng máy. Router biên dùng Policy-Based Routing theo VLAN, IP SLA tracking để tự chuyển kênh khi một ISP gặp sự cố.

## 2. Thiết kế mạng logic

Mô hình được dựng trên Cisco Packet Tracer: [`lab/topotruonghoc.pkt`](lab/topotruonghoc.pkt).

<p align="center">
  <img src="diagrams/so-do-logic.png" alt="Sơ đồ mạng logic trên Packet Tracer" width="100%">
  <br><em>Sơ đồ mạng logic (Packet Tracer): 4 tòa nhà, 2 Core Switch L3, ASA Firewall, WLC/AP và camera IoT</em>
</p>

```mermaid
flowchart TB
    NET(["Internet"]) --- RT["Router biên<br/>Cisco 2811"]
    RT ---|"209.165.200.224/29"| FW["Firewall Cisco ASA 5506-X"]
    FW ---|"VungSERVER<br/>192.168.2.0/24"| SRV["Cụm Server<br/>(Tòa A1 – Tầng 1)"]
    FW ---|"INSIDE1<br/>1.1.1.0/24"| C1["Core Switch 01 (L3)<br/>HSRP Active"]
    FW ---|"INSIDE2<br/>2.2.2.0/24"| C2["Core Switch 02 (L3)<br/>HSRP Standby"]
    C1 --- ACC["Switch truy cập L2 theo tầng<br/>Tòa A1 · A2 · A3 · A4"]
    C2 --- ACC
    ACC --- DEV["PC · Laptop · Máy in<br/>Access Point · Camera IoT"]
```

### Phân đoạn VLAN

| VLAN | Phòng ban / khu vực | Mạng | Gateway (HSRP) |
|---|---|---|---|
| 10 | Phòng tuyển sinh và văn phòng Đoàn | 192.168.10.0/24 | 192.168.10.254 |
| 20 | Hành chính | 192.168.20.0/24 | 192.168.20.254 |
| 30 | Phòng họp | 192.168.30.0/24 | 192.168.30.254 |
| 40 | Phòng máy 1, phòng máy 2 | 192.168.40.0/24 | 192.168.40.254 |
| 50 | Giảng đường 1 | 192.168.50.0/24 | 192.168.50.254 |
| 60 | Phòng kỹ thuật | 192.168.60.0/24 | 192.168.60.254 |
| 70 | Phòng chờ giảng viên | 192.168.70.0/24 | 192.168.70.254 |
| 80 | Giảng đường 2 | 192.168.80.0/24 | 192.168.80.254 |

Ngoài ra: vùng Server `192.168.2.0/24` (web server `192.168.2.3`, NAT tĩnh ra `209.165.200.227`), mạng biên `209.165.200.224/29`, hai liên kết ASA–Core `1.1.1.0/24` và `2.2.2.0/24`.

### Cấu hình trong mô hình

| Thiết bị | Nội dung đã cấu hình | File |
|---|---|---|
| Core Switch 01 | SVI cho 8 VLAN, HSRP (priority 200, preempt), DHCP pool theo VLAN, OSPF area 0, trunk 802.1Q xuống switch truy cập | [`configs/core-switch-01.txt`](configs/core-switch-01.txt) |
| ASA 5506-X | Đặt tên vùng và security level, NAT tĩnh cho web server, route về 8 VLAN qua hai Core, ACL, OSPF | [`configs/asa-firewall.txt`](configs/asa-firewall.txt) |
| Switch | Trạng thái VTP | [`configs/switch-vtp-status.txt`](configs/switch-vtp-status.txt) |
| WLC và AP | Địa chỉ quản trị, VLAN, LAP nhận địa chỉ qua DHCP, Wi-Fi cho camera IoT | xem Hình 2.6–2.10 trong báo cáo |

<details>
<summary><b>Trích đoạn: HSRP trên Core Switch 01</b></summary>

```text
interface Vlan10
 ip address 192.168.10.1 255.255.255.0
 standby 1 ip 192.168.10.254
 standby 1 priority 200
 standby 1 preempt
!
router ospf 1
 router-id 1.1.1.1
 network 1.1.1.0 0.0.0.255 area 0
 network 192.168.10.0 0.0.0.255 area 0
 ...
```

</details>

<details>
<summary><b>Trích đoạn: vùng bảo mật và NAT trên ASA</b></summary>

```text
interface GigabitEthernet1/1
 nameif OUTSIDE
 security-level 0
 ip address 209.165.200.226 255.255.255.248
interface GigabitEthernet1/3
 nameif VungSERVER
 security-level 70
 ip address 192.168.2.1 255.255.255.0
!
object network Webserver
 host 192.168.2.3
 nat (VungSERVER,OUTSIDE) static 209.165.200.227
!
access-list OUTSIDE-VungSERVER extended permit tcp any host 192.168.2.3 eq www
```

</details>

> Mật khẩu trong các file cấu hình đã được thay bằng `<MAT_KHAU>`.

## 3. Thiết kế mạng vật lý

<table>
  <tr>
    <td align="center" width="33%"><img src="diagrams/so-do-vat-ly-toa-a1.jpg" alt="Sơ đồ vật lý tòa A1"><br><sub><b>Tòa A1</b> – kỹ thuật và thực hành</sub></td>
    <td align="center" width="33%"><img src="diagrams/so-do-vat-ly-toa-a4.jpg" alt="Sơ đồ vật lý tòa A4"><br><sub><b>Tòa A4</b> – hành chính</sub></td>
    <td align="center" width="33%"><img src="diagrams/so-do-vat-ly-giang-duong.jpg" alt="Sơ đồ vật lý giảng đường"><br><sub><b>Tòa A2, A3</b> – giảng đường</sub></td>
  </tr>
</table>

Tòa A1 là trung tâm kỹ thuật (Core Switch, Firewall, WLC, cụm Server). Các tòa A2, A3, A4 nối về A1 bằng cáp quang đơn mode 10 Gbps theo cấu trúc phân tán, có tuyến dự phòng.

**Hệ thống cáp**

| Vị trí | Loại cáp | Tiêu chuẩn | Tốc độ | Ghi chú |
|---|---|---|---|---|
| Trục giữa các tòa | Quang đơn mode (SMF) | OS2 | 10 / 40 Gbps | Chôn ngầm trong ống HDPE |
| Dọc trong tòa nhà | Quang đa mode OM4 | 50/125 µm | 10 Gbps | Kết nối IDF – MDF |
| Ngang trong tầng | UTP Cat6A | TIA-568-C.2 | 10 Gbps / 100 m | Đấu nối máy trạm |
| Patch cord kỹ thuật | UTP Cat6 / quang LC-LC | ANSI/TIA-568-C.2 | 1–10 Gbps | Trong tủ rack |

**Công nghệ mạng**

- **Có dây:** Gigabit Ethernet ở lớp truy cập, 10 GbE ở lớp phân phối và lõi; LACP gom 2 × 10 GbE thành kênh logic 20 Gbps.
- **Không dây:** thiết kế theo hướng Wi-Fi 6 (OFDMA, MU-MIMO, BSS Coloring, Target Wake Time), quản lý tập trung qua WLC với Fast Roaming; khách đi qua cổng chào điện tử vào vùng Guest riêng.
- **Dự phòng:** HSRP Active/Standby cho gateway, Rapid PVST+ chống vòng lặp, PoE+ (đến 30 W/cổng) cấp nguồn cho AP và camera.

**Thiết bị lựa chọn và dự toán**

| Vai trò | Thiết bị |
|---|---|
| Core Switch L3 | Cisco Catalyst 3560-24PS (HSRP, Rapid PVST+, 802.1Q, PoE) |
| Switch phân phối / truy cập | Cisco Catalyst 2960-48TT |
| Firewall | Cisco ASA 5506-X |
| Wireless | Cisco AIR-AP1815W (lộ trình nâng cấp: Catalyst 9100) + WLC Ruijie RG-WS6008 |
| Máy chủ | Dell PowerEdge R440 × 3 (ảo hóa chính, ảo hóa phụ, RADIUS) |
| Lưu trữ | RAID 1 (hệ điều hành) + RAID 10 (dữ liệu), sao lưu hằng ngày mã hóa AES-256, RPO ≤ 24 giờ, RTO < 4 giờ |

<details>
<summary><b>Bảng dự toán chi tiết – tổng 1.739.500.000 VNĐ</b></summary>

| Loại thiết bị | Tên thiết bị | SL | Đơn giá (VNĐ) | Thành tiền (VNĐ) |
|---|---|---:|---:|---:|
| Firewall | Cisco ASA 5506-X | 01 | 19.000.000 | 19.000.000 |
| Core Switch L3 | Cisco Catalyst 3560-24PS | 02 | 15.000.000 | 30.000.000 |
| Switch phân phối/truy cập | Cisco Catalyst 2960-48TT | 09 | 6.000.000 | 54.000.000 |
| Access Point | Cisco AIR-AP1815W | 16 | 2.500.000 | 40.000.000 |
| Wireless LAN Controller | Ruijie RG-WS6008 | 01 | 55.000.000 | 55.000.000 |
| Máy tính | PC/Laptop thông dụng | 180 | 6.000.000 | 1.080.000.000 |
| Hệ thống Server | Dell PowerEdge R440 | 03 | 94.000.000 | 282.000.000 |
| Camera an ninh | Hikvision DS-2CD2121G0-I | 19 | 1.500.000 | 28.500.000 |
| Máy in | HP LaserJet Pro M404dn | 03 | 7.000.000 | 21.000.000 |
| UPS phòng Server | APC Smart-UPS 3000VA | 01 | 25.000.000 | 25.000.000 |
| Cáp quang SMF + ống HDPE | Trục khuôn viên | 1 hệ | 45.000.000 | 45.000.000 |
| Cáp UTP Cat6A + đầu nối | Ngang trong tầng | 1 hệ | 30.000.000 | 30.000.000 |
| Tủ rack 42U + phụ kiện | Tủ mạng chuẩn 19" | 06 | 5.000.000 | 30.000.000 |
| | | | **Tổng** | **1.739.500.000** |

Chi phí thi công, nhân công lắp đặt, bản quyền phần mềm và đào tạo chưa nằm trong bảng.

</details>

## 4. Giám sát và đánh giá hiệu năng

### Kiến trúc thử nghiệm

Toàn bộ chạy trên **một máy chủ vật lý** (mô hình All-in-One): EVE-NG trong VMware Workstation mô phỏng Router/Switch bằng image hệ điều hành gốc, PRTG chạy trên máy ảo Windows riêng. Hai bên thông nhau qua node **Cloud0 ↔ `pnet0`** ở chế độ NAT, nên PRTG gửi được ICMP và SNMP vào các thiết bị mô phỏng.

```mermaid
flowchart LR
    subgraph HOST["Máy chủ vật lý – mô hình All-in-One"]
        direction LR
        subgraph EVE["EVE-NG (VMware Workstation)"]
            RT["Router R1 R2 R3<br/>Switch S1…S7<br/>VPCS"]
        end
        subgraph PRTG["VM Windows – PRTG Network Monitor"]
            COL["Bộ thu thập<br/>SNMP · ICMP"]
        end
        RT <-->|"Cloud0 ↔ pnet0 (NAT)<br/>SNMP Get / Trap · Ping"| COL
    end
```

**Mô hình mô phỏng trên EVE-NG** (rút gọn từ thiết kế, mỗi phòng một máy VPCS):

```mermaid
flowchart TB
    NET(["Net (Cloud)"])
    ASA["ASAv"]
    R1(("R1"))
    R2(("R2"))
    R3(("R3"))
    NET ---|"e2/1"| R1
    ASA ---|"Gi0/0 ↔ e2/2"| R1
    R1 ---|"e2/0 ↔ e2/1"| R2
    R1 ---|"e2/3 ↔ e2/0"| R3
    R2 ---|"e2/3 ↔ e2/1"| R3

    subgraph A1["Tòa A1"]
        S7["S7"] --- PC26["VPC26 · Hành chính"]
        S7 --- PC12["VPC12 · Phòng họp"]
        S7 --- PC27["VPC27 · Phòng chờ GV"]
    end
    subgraph A2["Tòa A2 – Giảng đường"]
        S6["S6"] --- PC13["VPC13 · Tầng 1"]
        S6 --- PC28["VPC28 · Tầng 2"]
        S6 --- PC14["VPC14 · Tầng 3"]
    end
    subgraph A3["Tòa A3"]
        S5["S5"] --- PC29["VPC29 · Thư viện"]
        S4["S4"] --- PC30["VPC30 · Phòng máy"]
    end
    subgraph A4["Tòa A4"]
        S1["S1"] --- PC15["VPC15 · Server"]
        S2["S2"] --- PC16["VPC16 · Kỹ thuật"]
        S3["S3"] --- PC21["VPC21 · Tuyển sinh"]
        S3 --- PC35["VPC35 · Văn phòng đoàn"]
    end

    R2 ---|"e2/0"| S7
    R2 ---|"e2/2"| S6
    R3 ---|"fa0/0"| S5
    R3 ---|"e2/2"| S4
    R1 ---|"fa0/0"| S1
    R3 ---|"e2/3"| S2
    R3 ---|"fa1/0"| S3
```

### Cấu hình giám sát

SNMPv2c và ICMP được bật trên thiết bị ([`configs/snmp-prtg.txt`](configs/snmp-prtg.txt)). PRTG vừa **truy vấn chủ động** (SNMP GetRequest theo chu kỳ) vừa **nhận cảnh báo thụ động** (SNMP Trap). Cảm biến triển khai cho từng thiết bị (ví dụ R1):

| Cảm biến | Đo gì |
|---|---|
| **Ping** | Độ sẵn sàng, độ trễ (mục tiêu < 50 ms trong mạng nội bộ), tỷ lệ mất gói (mục tiêu 0%) |
| **SNMP Cisco System Health** (CPU, Memory) | Tải CPU và bộ nhớ của thiết bị dưới các kịch bản tải khác nhau |
| **SNMP Traffic** (mỗi interface) | Băng thông thực tế (Mbps), gói lỗi In/Out, gói bị loại bỏ |

**Tiêu chí đánh giá:** độ khả dụng > 99,9%; độ trễ trung bình ≤ 20 ms cho lưu lượng nội bộ; CPU thiết bị bình thường < 40%, tải đỉnh không quá 80%.

### Kịch bản 1 – Hoạt động bình thường

Hệ thống chạy ổn định 15–30 phút, không thao tác đặc biệt, để lấy thông số nền của R1.

| Chỉ số (R1) | Kết quả đo trên PRTG |
|---|---|
| Ping | trung bình **4 ms** (nhỏ nhất 1 ms, lớn nhất 8 ms), mất gói **0%**, coverage 100% |
| CPU | trung bình **0,21%**, đỉnh khoảng 2% |
| Bộ nhớ | khoảng 61% bộ nhớ processor còn khả dụng |

![Ping R1 trên PRTG](screenshots/prtg-ping-r1.png)
*Độ trễ và mất gói khi ping R1*

![CPU R1 trên PRTG](screenshots/prtg-cpu-r1.png)
*Tải CPU của R1*

![Bộ nhớ R1 trên PRTG](screenshots/prtg-memory-r1.png)
*Bộ nhớ của R1*

### Kịch bản 2 – Nghẽn cổ chai / quá tải

Router R2 gửi liên tục các gói ping kích thước lớn tới R1 để ép tải lên liên kết. Traffic Sensor của cổng Ethernet2/0 trên R1 tăng vọt từ mức trung bình **0,30 Mbit/s** lên đỉnh **21,6 Mbit/s**, CPU Sensor chuyển sang màu vàng (Warning).

![Lưu lượng Ethernet2/0 trên R1 khi nghẽn](screenshots/prtg-traffic-r1-nghen.png)
*Lưu lượng cổng Ethernet2/0 của R1 tăng đột biến trong kịch bản quá tải*

### Kịch bản 3 – Sự cố đứt kết nối

Trên R1, tắt cổng `e2/3` (cổng nối tới R3). Toàn bộ cảm biến của R3 chuyển sang đỏ (Down); ping báo *Request timed out*, mất gói 100%.

![Các sensor của R3 chuyển trạng thái Down](screenshots/prtg-r3-mat-ket-noi.png)
*PRTG cảnh báo toàn bộ sensor của R3 khi liên kết bị ngắt*

### Tổng hợp kết quả (mục 4.6.3 của báo cáo)

| Kịch bản | Độ trễ | Mất gói | CPU / RAM | Băng thông | Trạng thái PRTG | Đánh giá |
|---|---|---|---|---|---|---|
| 1. Hoạt động bình thường | < 5 ms | 0% | < 20% | Mức thấp | 🟢 Xanh | Đạt tiêu chuẩn KPI thiết kế |
| 2. Nghẽn cổ chai / quá tải | > 50 ms | 1% – 5% | > 80% | Chạm ngưỡng tối đa của cổng | 🟡 Vàng | Nhận diện đúng điểm nghẽn băng thông |
| 3. Đứt kết nối | Request Timeout | 100% | Giảm hoặc ở mức thấp | 0 Mbps | 🔴 Đỏ | Phát hiện và cảnh báo sự cố tức thời |

## 5. Phạm vi, hạn chế và hướng phát triển

**Phạm vi.** Cấu hình trong repo gồm các phần lõi của mô hình Packet Tracer (VLAN/SVI, HSRP, DHCP, OSPF, ASA, WLC/AP). Các tính năng như Port Security, DHCP Snooping, Dynamic ARP Inspection, Rapid PVST+, LACP, QoS, Policy-Based Routing, xác thực RADIUS và WAF/VPN được đề xuất ở **mức thiết kế** trong chương 1 và 3 của báo cáo.

**Hạn chế đã nêu trong báo cáo**

- SNMPv2c truyền dữ liệu đo không mã hóa; môi trường thực tế nên dùng SNMPv3.
- EVE-NG và PRTG chạy chung một máy chủ vật lý nên CPU của máy chủ có thể làm nhiễu số đo độ trễ (sai số nhỏ so với mạng phân tán thật).
- Kết quả đo từ mô hình giả lập, chưa phải thiết bị thật.

**Hướng phát triển**

- **Mạng xanh:** IEEE 802.3az trên cổng truy cập; lập lịch tắt PoE ban đêm (22h–6h) cho AP và điện thoại IP, tiết kiệm khoảng 30% điện năng dư thừa.
- **SDN:** tích hợp Controller trung tâm để tự động hóa định tuyến và tạo mạng ảo cô lập cho sinh viên thực hành.
- **NAC cho BYOD:** kiểm tra tình trạng thiết bị (diệt virus, lỗ hổng) trước khi cấp quyền, thiết bị không an toàn bị đưa vào VLAN cách ly.
- **Chính sách và diễn tập:** quy định sử dụng mạng, kế hoạch ứng phó sự cố và diễn tập định kỳ.

Chương 5 của báo cáo cũng phân tích **đạo đức nghề nghiệp** (quyền riêng tư khi giám sát mạng, trung thực số liệu, bản quyền phần mềm, công bằng số) và **tác động môi trường** (điện năng, rác thải điện tử, bức xạ RF).

## 6. Cấu trúc thư mục

```text
.
├── README.md
├── docs/
│   └── bao-cao-TKVHNM.pdf             # Báo cáo môn học đầy đủ (60 trang)
├── diagrams/
│   ├── so-do-logic.png                # Sơ đồ mạng logic (Packet Tracer)
│   ├── so-do-vat-ly-toa-a1.jpg        # Sơ đồ vật lý tòa A1
│   ├── so-do-vat-ly-toa-a4.jpg        # Sơ đồ vật lý tòa A4
│   └── so-do-vat-ly-giang-duong.jpg   # Sơ đồ vật lý giảng đường A2, A3
├── configs/
│   ├── core-switch-01.txt             # Core Switch 01 – HSRP, DHCP, OSPF
│   ├── asa-firewall.txt               # Cisco ASA 5506-X
│   ├── switch-vtp-status.txt          # Trạng thái VTP
│   └── snmp-prtg.txt                  # SNMP cho PRTG
├── screenshots/                       # Ảnh chụp PRTG của 3 kịch bản
└── lab/
    └── topotruonghoc.pkt              # Mô hình Cisco Packet Tracer
```

**Cách xem mô hình:** mở `lab/topotruonghoc.pkt` bằng Cisco Packet Tracer (khuyến nghị bản 8.2 trở lên).

## Tác giả

**Lương Hải Khoa** – sinh viên Khoa Viễn thông, PTIT · GitHub: [@lhk1702](https://github.com/lhk1702)
