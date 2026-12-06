# UK Branch Office Network — VLANs, Inter-VLAN Routing & DHCP

## Overview
A segmented small-office branch network built in Cisco Packet Tracer using a Cisco 2911 router (`R1`) and a Cisco 2960-24TT Layer 2 switch (`SW1`). The design isolates Staff, Admin, Guest, and Management traffic across four VLANs with Router-on-a-Stick routing, automated DHCP addressing, and hardened SSHv2 administration.

## Topology
![UK Branch Network Topology](topology.png)

 ## Addressing Table

| VLAN ID | Name | Subnet | Gateway (`R1`) | DHCP Excluded | Assigned Port (`SW1`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **10** | `STAFF` | `10.10.10.0/24` | `10.10.10.1` | `.1` – `.10` | `Fa0/1` |
| **20** | `ADMIN` | `10.10.20.0/24` | `10.10.20.1` | `.1` – `.10` | `Fa0/2` |
| **30** | `GUEST` | `10.10.30.0/24` | `10.10.30.1` | `.1` – `.10` | `Fa0/3` |
| **99** | `MGMT-NAT` | `10.10.99.0/24` | `10.10.99.1` | Static only (`SW1`: `.2`) | `G0/1` (802.1Q Native) |

## Key Configurations Implemented
* **Device Hardening:** Encrypted `enable secret`, `service password-encryption`, MOTD banners, disabled DNS lookup, and SSHv2-only remote access across all VTY lines (`0 4` on `R1`; `0 15` on `SW1`).
* **Layer 2 Switching (`SW1`):** Access ports secured with `spanning-tree portfast` and `bpduguard`; unused ports (`Fa0/4–24`, `G0/2`) administratively shut down; `G0/1` configured as an 802.1Q trunk with DTP disabled (`nonegotiate`), Native VLAN `99`, and allowed VLAN pruning (`10,20,30,99`).
* **Layer 3 Routing & DHCP (`R1`):** Router-on-a-Stick subinterfaces (`G0/0.10`, `.20`, `.30`, `.99 native`) and three DHCP pools reserving `.1–.10` per user subnet for gateways and static infrastructure.

## Verification Outputs

### Switch VLANs & Trunk (`SW1`)
```
SW1#show vlan brief 

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/4, Fa0/5, Fa0/6, Fa0/7
                                                Fa0/8, Fa0/9, Fa0/10, Fa0/11
                                                Fa0/12, Fa0/13, Fa0/14, Fa0/15
                                                Fa0/16, Fa0/17, Fa0/18, Fa0/19
                                                Fa0/20, Fa0/21, Fa0/22, Fa0/23
                                                Fa0/24, Gig0/2
10   STAFF                            active    Fa0/1
20   ADMIN                            active    Fa0/2
30   GUEST                            active    Fa0/3
99   MGMT-NAT                         active    
1002 fddi-default                     active    
1003 token-ring-default               active    
1004 fddinet-default                  active    
1005 trnet-default                    active
----------------------------------------------------------------------------
SW1#show interfaces trunk 
Port        Mode         Encapsulation  Status        Native vlan
Gig0/1      on           802.1q         trunking      99

Port        Vlans allowed on trunk
Gig0/1      10,20,30,99

Port        Vlans allowed and active in management domain
Gig0/1      10,20,30,99

Port        Vlans in spanning tree forwarding state and not pruned
Gig0/1      10,20,30,99
```

### Router Interfaces, Routing Table & DHCP Leases (`R1`)
```

R1#show ip interface b
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     unassigned      YES unset  up                    up 
GigabitEthernet0/0.10  10.10.10.1      YES manual up                    up 
GigabitEthernet0/0.20  10.10.20.1      YES manual up                    up 
GigabitEthernet0/0.30  10.10.30.1      YES manual up                    up 
GigabitEthernet0/0.99  10.10.99.1      YES manual up                    up 
GigabitEthernet0/1     unassigned      YES unset  administratively down down 
GigabitEthernet0/2     unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
----------------------------------------------------------------------------
R1#show ip dhcp binding 
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
10.10.10.11      0090.2173.0EE7           --                     Automatic
10.10.20.11      0060.3E1C.18B6           --                     Automatic
10.10.30.11      0001.4249.2CD4           --                     Automatic
----------------------------------------------------------------------------
R1#show ip route 
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 8 subnets, 2 masks
C       10.10.10.0/24 is directly connected, GigabitEthernet0/0.10
L       10.10.10.1/32 is directly connected, GigabitEthernet0/0.10
C       10.10.20.0/24 is directly connected, GigabitEthernet0/0.20
L       10.10.20.1/32 is directly connected, GigabitEthernet0/0.20
C       10.10.30.0/24 is directly connected, GigabitEthernet0/0.30
L       10.10.30.1/32 is directly connected, GigabitEthernet0/0.30
C       10.10.99.0/24 is directly connected, GigabitEthernet0/0.99
L       10.10.99.1/32 is directly connected, GigabitEthernet0/0.99
```

### End-to-End Connectivity & SSH (`PC-Admin`)
```
C:\>ping 10.10.10.11

Pinging 10.10.10.11 with 32 bytes of data:

Request timed out.
Reply from 10.10.10.11: bytes=32 time<1ms TTL=127
Reply from 10.10.10.11: bytes=32 time<1ms TTL=127
Reply from 10.10.10.11: bytes=32 time<1ms TTL=127

Ping statistics for 10.10.10.11:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
-----------------------------------------------------------
C:\>ping 10.10.30.11

Pinging 10.10.30.11 with 32 bytes of data:

Request timed out.
Reply from 10.10.30.11: bytes=32 time=1ms TTL=127
Reply from 10.10.30.11: bytes=32 time<1ms TTL=127
Reply from 10.10.30.11: bytes=32 time<1ms TTL=127

Ping statistics for 10.10.30.11:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 1ms, Average = 0ms
-----------------------------------------------------------
C:\>ssh -l Moh 10.10.99.2

Password: 
% Login invalid


Password:Moh!21

unauthorised access
```

## Repository Structure
* `branch-network.pkt` — Cisco Packet Tracer lab file
* `topology.png` — Logical network diagram
* `configs/R1-running-config.txt` — Full `R1` running configuration
* `configs/SW1-running-config.txt` — Full `SW1` running configuration
