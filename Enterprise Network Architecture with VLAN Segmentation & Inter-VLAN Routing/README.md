# Enterprise Multi-Department Network with VLSM, Inter-VLAN Routing & DHCP

Implementasi desain jaringan perusahaan multi-departemen menggunakan Cisco Packet Tracer dengan pembagian alamat IP metode **VLSM**, segmentasi **VLAN**, **Inter-VLAN Routing** berbasis Switch Virtual Interface (SVI) pada Layer 3 Switch, layanan **DHCP Server**, konektivitas kabel maupun nirkabel (*wireless*), serta **Security Baseline** pada perangkat core[cite: 14].

---

## Diagram Topologi

![Diagram Topologi](Images/topology.png)[cite: 14, 18]

### Gambaran Arsitektur Jaringan
- **Core / Distribution (`SW-Layer3-Core`):** Multilayer Switch (`3650-24PS`, label `Multilayer Switch0` pada topologi) yang menangani *inter-VLAN routing* via SVI, layanan *DHCP server* untuk seluruh segmen, *security baseline* (enkripsi *password*, `enable secret`, SSH, pengamanan *console*/VTY, dan *shutdown* port tidak terpakai), serta akses manajemen aman[cite: 14, 18, 20].
- **Ruang Admin (`VLAN 10`):** Dilayani oleh `Switch1` (`2960-24TT`) dan `Access Point1` untuk konektivitas PC dan laptop divisi administrasi[cite: 14, 18].
- **Ruang Staff (`VLAN 20`):** Dilayani oleh `Switch2` (`2960-24TT`) dan `Access Point2` untuk perangkat kerja staf operasional[cite: 14, 18].
- **Lobby / Guest (`VLAN 30`):** Dilayani oleh `Switch0` (`2960-24TT`) dan `Access Point0` untuk perangkat desktop, laptop, dan *smartphone* di area lobi[cite: 14, 18].
- **Server (`Server0`):** Terhubung langsung ke `SW-Layer3-Core` pada segmen `VLAN 10` menggunakan IP statis sebagai target pengujian layanan lokal (Web/DNS)[cite: 14, 18].

---

## Tabel Perencanaan IP & Subnetting (VLSM)

| Segmen / Area | VLAN ID | Prefix | Network Address | Subnet Mask | Usable IP Range | Gateway (SVI) | Broadcast | DHCP Excluded Range |
| :--- | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **Ruang Admin** | `10` | `/26` | `192.168.10.0` | `255.255.255.192` | `192.168.10.1 – 192.168.10.62` | `192.168.10.1` | `192.168.10.63` | `.1 – .10` (termasuk `Server0`: `.2`) |
| **Ruang Staff** | `20` | `/27` | `192.168.10.64` | `255.255.255.224` | `192.168.10.65 – 192.168.10.94` | `192.168.10.65` | `192.168.10.95` | `.65 – .70` |
| **Lobby (Guest)** | `30` | `/28` | `192.168.10.96` | `255.255.255.240` | `192.168.10.97 – 192.168.10.110` | `192.168.10.97` | `192.168.10.111` | `.97 – .100` |[cite: 14]

---

## Tabel Perangkat & Pemetaan Interface

| Perangkat | Model | Peran | Interface Utama | Mode / Konfigurasi |
| :--- | :--- | :--- | :--- | :--- |
| `SW-Layer3-Core` | `3650-24PS` | Core Switch, Inter-VLAN Router & DHCP Server | `Gig1/0/1`, `Gig1/0/2 – Gig1/0/4` | `Gig1/0/1` Access VLAN 10 (`Server0`); `Gig1/0/2–4` Trunk |
| `Switch0` | `2960-24TT` | Access Switch Area Lobby | Uplink ke Core, Port ke AP0 & PC7 | Trunk / Access VLAN 30 |
| `Switch1` | `2960-24TT` | Access Switch Ruang Admin | Uplink ke Core, Port ke AP1 & PC0–PC3 | Trunk / Access VLAN 10 |
| `Switch2` | `2960-24TT` | Access Switch Ruang Staff | Uplink ke Core, Port ke AP2 & PC4–PC6 | Trunk / Access VLAN 20 |
| `Access Point0–2` | `AccessPoint-PT` | Wireless Access Point per Ruangan | Port 0 ke Switch masing-masing | Bridge ke jaringan VLAN tiap ruangan |
| `Server0` | `Server-PT` | Server Internal (Web/DNS) | `FastEthernet0` | Static IP `192.168.10.2/26` (GW `192.168.10.1`) |[cite: 14]

---

## Perintah Konfigurasi CLI Utama (`SW-Layer3-Core`)

```cisco
enable secret <ENABLE_SECRET>
service password-encryption

hostname SW-Layer3-Core
ip domain-name kantor.local
crypto key generate rsa
! Modulus: 2048
username admin privilege 15 secret <SSH_PASSWORD>

ip routing

interface Vlan1
 no ip address
 shutdown
!
interface Vlan10
 ip address 192.168.10.1 255.255.255.192
!
interface Vlan20
 ip address 192.168.10.65 255.255.255.224
!
interface Vlan30
 ip address 192.168.10.97 255.255.255.240

ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.10.65 192.168.10.70
ip dhcp excluded-address 192.168.10.97 192.168.10.100

ip dhcp pool POOL-ADMIN
 network 192.168.10.0 255.255.255.192
 default-router 192.168.10.1
 dns-server 8.8.8.8

ip dhcp pool POOL-STAFF
 network 192.168.10.64 255.255.255.224
 default-router 192.168.10.65
 dns-server 8.8.8.8

ip dhcp pool POOL-GUEST
 network 192.168.10.96 255.255.255.240
 default-router 192.168.10.97
 dns-server 8.8.8.8

interface GigabitEthernet1/0/1
 switchport mode access
 switchport access vlan 10
!
interface GigabitEthernet1/0/2
 switchport mode trunk
!
interface GigabitEthernet1/0/3
 switchport mode trunk
!
interface GigabitEthernet1/0/4
 switchport mode trunk

interface range gigabitethernet 1/0/5 - 24
 shutdown
 exit

line con 0
 password <CONSOLE_PASSWORD>
 login
 exit

line vty 0 4
 login local
 transport input ssh
 exit
```[cite: 14, 20]

---

## Verifikasi & Pengujian

* **Status Interface & SVI (`show ip int brief`):** Memastikan `Vlan10` (`192.168.10.1`), `Vlan20` (`192.168.10.65`), dan `Vlan30` (`192.168.10.97`) berstatus `up/up`, port aktif `Gig1/0/1–4` berstatus `up/up`, dan port tidak terpakai `Gig1/0/5–24` berstatus `administratively down`[cite: 16].

![Show IP Interface Brief](Images/ip-interface-brief.png)[cite: 16]

* **Status VLAN (`show vlan brief`):** Memastikan `VLAN 10` (`ADMIN`), `VLAN 20` (`STAFF`), dan `VLAN 30` (`GUEST`) aktif dengan `Gig1/0/1` teralokasi pada `VLAN 10`[cite: 19].

![Show VLAN Brief](Images/vlan-brief.png)[cite: 19]

* **DHCP Lease (`ipconfig /release` & `ipconfig /renew`):** Klien mendapatkan IP dinamis sesuai *pool* VLSM, *subnet mask*, *default gateway* SVI, dan *DNS server* (`8.8.8.8`)[cite: 15].

![DHCP Check](Images/dhcp-check.png)[cite: 15]

* **Konektivitas Antar-Segmen (`ping`):** Pengujian *ping* lintas subnet berhasil setelah proses ARP awal selesai (0% *packet loss* pada pengujian berikutnya)[cite: 17].

![Ping Test](Images/ping-test.png)[cite: 17, 21]

---

## Struktur Direktori

```text
├── Configs/
│   └── SW-Layer3-Core.txt
├── Images/
│   ├── dhcp-check.png
│   ├── ip-interface-brief.png
│   ├── ping-test.png
│   ├── topology.png
│   └── vlan-brief.png
├── README.md
└── topology.pkt
```[cite: 14, 15, 16, 17, 18, 19, 20, 21]
