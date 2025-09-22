Bagus — saya buatkan konfigurasi lengkap (paste-ready) untuk tiap device sesuai topologi:
RTR-GCP-Production (AS 16550) — eBGP ke SW-BORDER-DC
RTR-GCP-NonProduction (AS 64533) — eBGP ke SW-BORDER-DRC
SW-BORDER-DC (Cisco IOS, AS 64531) — eBGP ke GCP + iBGP ke FW & SW-DRC
SW-BORDER-DRC (Cisco IOS, AS 64531) — eBGP ke GCP + iBGP ke FW & SW-DC
FW-DC (FortiGate VM, AS 64531) — iBGP neighbor ke SW-BORDER-DC
FW-DRC (FortiGate VM, AS 64531) — iBGP neighbor ke SW-BORDER-DRC
Saya pakai alamat IP konsisten berdasarkan gambar/topologi — kalau mau ubah IP cukup replace di seluruh file. Di bawah tiap file saya sertakan catatan singkat verifikasi.

Penamaan & IP (dipakai di config)
eBGP links (GCP ↔ Border)
VLAN 4019 (Production-A): 169.254.173.120/29 → GCP: 169.254.173.121, SW-DC: 169.254.173.122
VLAN 4036 (Production-B): 169.254.233.248/29 → GCP: 169.254.233.249, SW-DC: 169.254.233.250
VLAN 4017 (NonProd-A): 169.254.6.32/29 → GCP: 169.254.6.33, SW-DRC: 169.254.6.34
VLAN 4034 (NonProd-B): 169.254.137.8/29 → GCP: 169.254.137.9, SW-DRC: 169.254.137.10
PTP between border switches (no provider switch IP needed except these):
192.168.100.0/29 → SW-DC: 192.168.100.1, SW-DRC: 192.168.100.2
SW <-> FW links:
SW-BORDER-DC ↔ FW-DC: 172.16.253.0/29 → SW: 172.16.253.1, FW: 172.16.253.2
SW-BORDER-DRC ↔ FW-DRC: 172.16.254.0/29 → SW: 172.16.254.1, FW: 172.16.254.2
On-prem networks (to be advertised by FW):
FW-DC Production: 172.16.250.0/29, 172.16.249.0/24
FW-DC NonProd: 172.16.250.8/29, 172.16.248.0/24
FW-DRC Production: 172.17.250.0/29, 172.17.249.0/24
FW-DRC NonProd: 172.17.251.8/29, 172.17.248.0/24
Cloud networks to be advertised from GCP routers:
Production clouds: 10.130.0.0/16, 10.132.0.0/16, 10.134.0.0/16
Non-Production clouds: 10.131.0.0/16, 10.133.0.0/16, 10.135.0.0/16

1) RTR-GCP-Production (AS 16550) — Cisco-style sample
! RTR-GCP-Production - AS 16550
hostname RTR-GCP-Production
interface GigabitEthernet0/0.4019
 encapsulation dot1Q 4019
 ip address 169.254.173.121 255.255.255.248
!
interface GigabitEthernet0/0.4036
 encapsulation dot1Q 4036
 ip address 169.254.233.249 255.255.255.248
!
router bgp 16550
 bgp log-neighbor-changes

 ! neighbors toward SW-BORDER-DC (eBGP)
 neighbor 169.254.173.122 remote-as 64531
 neighbor 169.254.233.250 remote-as 64531

 address-family ipv4
  ! advertise production cloud networks
  network 10.130.0.0 mask 255.255.0.0
  network 10.132.0.0 mask 255.255.0.0
  network 10.134.0.0 mask 255.255.0.0

  neighbor 169.254.173.122 activate
  neighbor 169.254.233.250 activate
 exit-address-family


Verifikasi: show ip bgp summary, show ip bgp untuk memastikan prefix diterima.

2) RTR-GCP-NonProduction (AS 64533)
! RTR-GCP-NonProduction - AS 64533
hostname RTR-GCP-NonProd
interface GigabitEthernet0/0.4017
 encapsulation dot1Q 4017
 ip address 169.254.6.33 255.255.255.248
!
interface GigabitEthernet0/0.4034
 encapsulation dot1Q 4034
 ip address 169.254.137.9 255.255.255.248
!
router bgp 64533
 bgp log-neighbor-changes

 neighbor 169.254.6.34 remote-as 64531
 neighbor 169.254.137.10 remote-as 64531

 address-family ipv4
  ! advertise non-production cloud networks
  network 10.131.0.0 mask 255.255.0.0
  network 10.133.0.0 mask 255.255.0.0
  network 10.135.0.0 mask 255.255.0.0

  neighbor 169.254.6.34 activate
  neighbor 169.254.137.10 activate
 exit-address-family


Verifikasi: show ip bgp neighbors dan show ip bgp.

3) SW-BORDER-DC (Cisco IOS) — AS 64531
Konsep: eBGP peering ke RTR-GCP-Production (dua VLAN), iBGP ke FW-DC dan SW-DRC. Kontrol export ke GCP dengan prefix-list/route-map sehingga hanya prefix yang sesuai di-advertise.

hostname SW-BORDER-DC
interface Ethernet0/1
 description to-SW-PROVIDER-e0/1
! (trunks for VLANs from RTR-GCP may be on different port; adapt per platform)
interface Ethernet0/0
 description to-SW-BORDER-DRC-ptp
 ip address 192.168.100.1 255.255.255.248
!
interface Ethernet0/2
 description to-RTR-GCP-Production-4019
 no ip address
!
interface Ethernet0/2.4019
 encapsulation dot1Q 4019
 ip address 169.254.173.122 255.255.255.248
!
interface Ethernet0/2.4036
 encapsulation dot1Q 4036
 ip address 169.254.233.250 255.255.255.248
!
interface Ethernet0/3
 description to-FW-DC
 ip address 172.16.253.1 255.255.255.248
!

router bgp 64531
 bgp router-id 192.168.100.1
 bgp log-neighbor-changes

 ! eBGP neighbors (GCP Production)
 neighbor 169.254.173.121 remote-as 16550
 neighbor 169.254.233.249 remote-as 16550

 ! iBGP neighbors (within AS 64531)
 neighbor 172.16.253.2 remote-as 64531    ! FW-DC
 neighbor 192.168.100.2 remote-as 64531   ! SW-BORDER-DRC
 neighbor 172.16.254.2 remote-as 64531    ! FW-DRC (optional if direct)

 address-family ipv4
  neighbor 169.254.173.121 activate
  neighbor 169.254.233.249 activate
  neighbor 172.16.253.2 activate
  neighbor 192.168.100.2 activate
  neighbor 172.16.254.2 activate
 exit-address-family

! Prefix lists and route-maps to control what we advertise to GCP
ip prefix-list PL-FW-EXPORT seq 5 permit 172.16.249.0/24
ip prefix-list PL-FW-EXPORT seq 10 permit 172.16.250.0/29
ip prefix-list PL-FW-EXPORT seq 15 permit 172.16.248.0/24
ip prefix-list PL-FW-EXPORT seq 20 permit 172.16.250.8/29

route-map RM-EXPORT-TO-GCP permit 10
 match ip address prefix-list PL-FW-EXPORT
!
route-map RM-EXPORT-TO-GCP deny 20
! (deny everything else)

! Apply route-map on eBGP neighbors outbound
router bgp 64531
 address-family ipv4
  neighbor 169.254.173.121 route-map RM-EXPORT-TO-GCP out
  neighbor 169.254.233.249 route-map RM-EXPORT-TO-GCP out
 exit-address-family


Catatan:
iBGP full-mesh di contoh saya definisikan secara eksplisit. Jika scale besar, gunakan route-reflector.
PL-FW-EXPORT hanya mengizinkan prefix on-prem DC yang seharusnya di-advertise ke GCP Production. Untuk non-prod atau lain, buat prefix-list/route-map terpisah pada SW-DRC.
Verifikasi: show ip bgp neighbors, show ip bgp dan show ip bgp summary.

4) SW-BORDER-DRC (Cisco IOS) — AS 64531
Mirror dari SW-BORDER-DC, tapi eBGP ke RTR-GCP-NonProd dan iBGP ke FW-DRC + SW-DC.

hostname SW-BORDER-DRC
interface Ethernet0/0
 description to-SW-BORDER-DC-ptp
 ip address 192.168.100.2 255.255.255.248
!
interface Ethernet0/2
 description to-RTR-GCP-NonProd
 no ip address
!
interface Ethernet0/2.4017
 encapsulation dot1Q 4017
 ip address 169.254.6.34 255.255.255.248
!
interface Ethernet0/2.4034
 encapsulation dot1Q 4034
 ip address 169.254.137.10 255.255.255.248
!
interface Ethernet0/3
 description to-FW-DRC
 ip address 172.16.254.1 255.255.255.248
!

router bgp 64531
 bgp router-id 192.168.100.2
 bgp log-neighbor-changes

 neighbor 169.254.6.33 remote-as 64533
 neighbor 169.254.137.9 remote-as 64533

 neighbor 172.16.254.2 remote-as 64531   ! FW-DRC
 neighbor 192.168.100.1 remote-as 64531   ! SW-BORDER-DC
 neighbor 172.16.253.2 remote-as 64531   ! FW-DC (optional)

 address-family ipv4
  neighbor 169.254.6.33 activate
  neighbor 169.254.137.9 activate
  neighbor 172.16.254.2 activate
  neighbor 192.168.100.1 activate
  neighbor 172.16.253.2 activate
 exit-address-family

! Prefix-lists for DRC on-prem prefixes (to be advertised to non-prod GCP)
ip prefix-list PL-FWDRC-EXPORT seq 5 permit 172.17.249.0/24
ip prefix-list PL-FWDRC-EXPORT seq 10 permit 172.17.250.0/29
ip prefix-list PL-FWDRC-EXPORT seq 15 permit 172.17.248.0/24
ip prefix-list PL-FWDRC-EXPORT seq 20 permit 172.17.251.8/29

route-map RM-EXPORT-TO-GCP-NONPROD permit 10
 match ip address prefix-list PL-FWDRC-EXPORT
!
route-map RM-EXPORT-TO-GCP-NONPROD deny 20

router bgp 64531
 address-family ipv4
  neighbor 169.254.6.33 route-map RM-EXPORT-TO-GCP-NONPROD out
  neighbor 169.254.137.9 route-map RM-EXPORT-TO-GCP-NONPROD out
 exit-address-family


Verifikasi sama: show ip bgp, show ip bgp neighbors.

5) FW-DC (FortiGate VM) — iBGP AS 64531
FortiGate CLI contoh (kompatibel FortiOS 6/7 style). Pastikan antarmuka IP sesuai (port1 / portX pada VM).

config system interface
 edit "port1"
  set ip 172.16.253.2/29
  set allowaccess ping ssh http
 next
end

config router bgp
 set as 64531
 set router-id 172.16.253.2

 config neighbor
  edit "172.16.253.1"       # SW-BORDER-DC
   set remote-as 64531
  next
  edit "192.168.100.1"      # SW-BORDER-DC ptp (optional)
   set remote-as 64531
  next
 end

 config network
  edit 1
   set prefix 172.16.249.0/24
  next
  edit 2
   set prefix 172.16.250.0/29
  next
  edit 3
   set prefix 172.16.248.0/24
  next
  edit 4
   set prefix 172.16.250.8/29
  next
 end

! Optional: filter what we send to SW-BORDER-DC (prefix-list)
config router prefix-list
 edit "PL-FW-DC"
  config rule
   edit 1
    set prefix 172.16.249.0/24
    set action permit
   next
   edit 2
    set prefix 172.16.250.0/29
    set action permit
   next
   edit 3
    set prefix 172.16.248.0/24
    set action permit
   next
   edit 4
    set prefix 172.16.250.8/29
    set action permit
   next
  end
 next
end

! Apply export policy to neighbor
config router route-map
 edit "RM-EXPORT-TO-SW"
  config rule
   edit 1
    set match-ip-address "PL-FW-DC"
    set action permit
   next
  end
 next
end

config router bgp
 config neighbor
  edit "172.16.253.1"
   set route-map-out "RM-EXPORT-TO-SW"
  next
 end
end


Verifikasi FortiGate: get router info bgp summary, get router info bgp neighbors, diagnose sys session (untuk traffic flow), get router info bgp routes.

6) FW-DRC (FortiGate VM) — iBGP AS 64531
Mirror FW-DC dengan IP DRC:

config system interface
 edit "port1"
  set ip 172.16.254.2/29
  set allowaccess ping ssh http
 next
end

config router bgp
 set as 64531
 set router-id 172.16.254.2

 config neighbor
  edit "172.16.254.1"
   set remote-as 64531
  next
  edit "192.168.100.2"
   set remote-as 64531
  next
 end

 config network
  edit 1
   set prefix 172.17.249.0/24
  next
  edit 2
   set prefix 172.17.250.0/29
  next
  edit 3
   set prefix 172.17.248.0/24
  next
  edit 4
   set prefix 172.17.251.8/29
  next
 end

! Prefix list and route-map similar to FW-DC but for DRC prefixes
config router prefix-list
 edit "PL-FW-DRC"
  config rule
   edit 1
    set prefix 172.17.249.0/24
    set action permit
   next
   edit 2
    set prefix 172.17.250.0/29
    set action permit
   next
   edit 3
    set prefix 172.17.248.0/24
    set action permit
   next
   edit 4
    set prefix 172.17.251.8/29
    set action permit
   next
  end
 next
end

config router route-map
 edit "RM-EXPORT-TO-SW-DRC"
  config rule
   edit 1
    set match-ip-address "PL-FW-DRC"
    set action permit
   next
  end
 next
end

config router bgp
 config neighbor
  edit "172.16.254.1"
   set route-map-out "RM-EXPORT-TO-SW-DRC"
  next
 end
end


Verifikasi: get router info bgp summary, get router info bgp routes.

7) Catatan desain & behavior Active-Active
Active-Active: DC & DRC masing-masing mengiklankan prefix yang sama (mis. beberapa prefix mungkin di-advertise dari kedua sisi jika diinginkan). GCP akan memilih best path sesuai BGP attributes (AS-PATH, LOCAL_PREF, MED). Jika mau prefer DC over DRC (atau sebaliknya), atur local-preference di iBGP atau gunakan route-maps di SW border.
Loopbacks / route reflectors: Jika bertambah node, pertimbangkan RR. Saat ini 4 node masih ok full-mesh.
Failover: jika satu border down, lain tetap advertise — pastikan healthcheck & DPD configured di BGP.
Redistribute: FortiGate mengiklankan only local networks yang kita definisikan. Jika ada connected/static routes yang mau di-redistribute dari firewall, gunakan config router bgp redistribute dengan hati-hati dan filter.
Security: pada eBGP production, disarankan set maximum-prefix, ebgp-multihop kalau perlu, TTL security, dan BGP password (neighbor x.x.x.x password ...) jika supported.

8) Quick verification checklist (per device)
GCP RTRs: show ip bgp summary, show ip bgp — pastikan neighbor Established; pastikan cloud networks appear in BGP table.
SW-BORDER-DC / DRC: show ip bgp summary, show ip route bgp, show ip bgp neighbors <peer> received-routes (atau soft-reconfiguration jika perlu).
FWs: get router info bgp summary, get router info bgp routes — verify that networks you configured are advertised and neighbors are established.
End-to-end: From a host behind FW-DC, ping an IP in cloud network (or traceroute) to confirm path.