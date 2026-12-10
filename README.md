# TechCorp Studio — Enterprise Network Infrastructure (Cisco Packet Tracer)

A complete multi-VLAN enterprise network simulation built in **Cisco Packet Tracer**, integrating Layer 2 segmentation, Inter-VLAN routing, secured IEEE 802.11 Wi-Fi, dynamic IP allocation, NAT/PAT internet access with traffic filtering, and DNS/HTTP application services.

![Network Topology](topology.png)

---

## Architecture & Technologies Implemented

* **Layer 2 Switching & VLAN Segmentation:** 3 isolated broadcast domains (`VLAN 10 Admin`, `VLAN 20 Dev`, `VLAN 30 WiFi`) configured on a Cisco 2960 switch with IEEE 802.1Q trunking.
* **Router-on-a-Stick (Inter-VLAN Routing):** Cisco 4331 router subinterfaces (`Gig0/0/0.10`, `.20`, `.30`) acting as default gateways, extended with a **GLC-T** copper SFP module (`Gig0/0/2`) for the internal server LAN.
* **Wireless LAN (IEEE 802.11):** Infrastructure mode Access Point broadcasting `TechCorp-WiFi` secured with **WPA2-PSK (AES-CCMP)** for wireless laptops and smartphones.
* **DHCP Server:** Automated IPv4 addressing, default gateway, and DNS server assignment across all client VLANs with static address exclusions (`.1`–`.10`).
* **WAN Routing & NAT/PAT Security:** Default static route to the ISP router (`203.0.113.1`) paired with **PAT (`overload`)** and a standard **ACL** allowing `Dev`, `WiFi`, and `Servers` to access the Internet while isolating `VLAN 10 (Admin)` to internal resources only.
* **Application Layer Services:** Internal web hosting (`HTTP`) and domain name resolution (`DNS` A-Record for `www.techcorp.com`).
* **Device Hardening:** Encrypted privileged EXEC passwords (`enable secret`), console line authentication, `service password-encryption`, and login MOTD banners.

---

## Addressing Table (`/24` — `255.255.255.0`)

| Device / Interface | VLAN | IPv4 Address | Default Gateway | Role / Notes |
| :--- | :--- | :--- | :--- | :--- |
| **R1** `Gig0/0/0.10` | 10 (Admin) | `192.168.10.1` | - | Subinterface Gateway |
| **R1** `Gig0/0/0.20` | 20 (Dev) | `192.168.20.1` | - | Subinterface Gateway |
| **R1** `Gig0/0/0.30` | 30 (WiFi) | `192.168.30.1` | - | Subinterface Gateway |
| **R1** `Gig0/0/2` *(GLC-T)* | - | `192.168.40.1` | - | Internal Servers Gateway |
| **R1** `Gig0/0/1` | - | `203.0.113.2` | - | WAN Interface (`ip nat outside`) |
| **PC-Admin** | 10 | `192.168.10.11` *(DHCP)* | `192.168.10.1` | Internal access only (No NAT) |
| **PC-Dev** | 20 | `192.168.20.11` *(DHCP)* | `192.168.20.1` | Full LAN & Internet access |
| **Laptop-Wifi** | 30 | `192.168.30.11` *(DHCP)* | `192.168.30.1` | Wireless client (`WPC300N`) |
| **Phone-Wifi** | 30 | `192.168.30.12` *(DHCP)* | `192.168.30.1` | Wireless client |
| **Srv-Interne** | - | `192.168.40.10` *(Static)* | `192.168.40.1` | Internal Application Server |
| **ISP** `Gig0/0/0` / `Gig0/0/1` | - | `203.0.113.1` / `8.8.8.1` | - | Service Provider Edge Router |
| **DNS-Server** | - | `8.8.8.8` *(Static)* | `8.8.8.1` | Resolves `www.techcorp.com` |
| **Web-Server** | - | `8.8.8.10` *(Static)* | `8.8.8.1` | Hosts `http://www.techcorp.com` |

---

## Verification & Testing

* **Inter-VLAN & Wireless Connectivity:** Verified end-to-end ICMP reachability between wireless clients (`VLAN 30`), wired workstations (`VLAN 10`/`20`), and `Srv-Interne` (`192.168.40.10`).
* **DHCP Leases:** Confirmed dynamic IP assignment and MAC bindings via `show ip dhcp binding` on `R1`.
* **NAT/PAT & ACL Policy:** Verified `show ip nat translations` on `R1` showing private IPs translated to `203.0.113.2`, while confirming `PC-Admin` (`192.168.10.11`) can reach `192.168.40.10` but is blocked from reaching `8.8.8.10`.
* **DNS & Web Access:** Verified domain resolution (`nslookup www.techcorp.com`) and HTTP page rendering from `PC-Dev` and `Laptop-Wifi`.

## Credentials (Lab Access)
* **Console Password:** `cisco`
* **Privileged EXEC (`enable`):** `class`
* **Wi-Fi SSID / WPA2-PSK:** `TechCorp-WiFi` / `techcorp2026`
