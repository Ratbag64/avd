# dc1-leaf2b

## Table of Contents

- [Management](#management)
  - [Management Interfaces](#management-interfaces)
  - [IP Name Servers](#ip-name-servers)
  - [Domain Lookup](#domain-lookup)
  - [NTP](#ntp)
  - [Management API HTTP](#management-api-http)
- [Authentication](#authentication)
  - [Local Users](#local-users)
  - [Enable Password](#enable-password)
- [Spanning Tree](#spanning-tree)
  - [Spanning Tree Summary](#spanning-tree-summary)
  - [Spanning Tree Device Configuration](#spanning-tree-device-configuration)
- [Internal VLAN Allocation Policy](#internal-vlan-allocation-policy)
  - [Internal VLAN Allocation Policy Summary](#internal-vlan-allocation-policy-summary)
  - [Internal VLAN Allocation Policy Device Configuration](#internal-vlan-allocation-policy-device-configuration)
- [VLANs](#vlans)
  - [VLANs Summary](#vlans-summary)
  - [VLANs Device Configuration](#vlans-device-configuration)
- [Interfaces](#interfaces)
  - [Ethernet Interfaces](#ethernet-interfaces)
  - [Loopback Interfaces](#loopback-interfaces)
  - [VLAN Interfaces](#vlan-interfaces)
  - [VXLAN Interface](#vxlan-interface)
- [Routing](#routing)
  - [Service Routing Protocols Model](#service-routing-protocols-model)
  - [Virtual Router MAC Address](#virtual-router-mac-address)
  - [IP Routing](#ip-routing)
  - [IPv6 Routing](#ipv6-routing)
  - [Static Routes](#static-routes)
  - [Router BGP](#router-bgp)
- [BFD](#bfd)
  - [Router BFD](#router-bfd)
- [Multicast](#multicast)
  - [IP IGMP Snooping](#ip-igmp-snooping)
- [Filters](#filters)
  - [Prefix-lists](#prefix-lists)
  - [Route-maps](#route-maps)
- [VRF Instances](#vrf-instances)
  - [VRF Instances Summary](#vrf-instances-summary)
  - [VRF Instances Device Configuration](#vrf-instances-device-configuration)
- [Virtual Source NAT](#virtual-source-nat)
  - [Virtual Source NAT Summary](#virtual-source-nat-summary)
  - [Virtual Source NAT Configuration](#virtual-source-nat-configuration)

## Management

### Management Interfaces

#### Management Interfaces Summary

##### IPv4

| Management Interface | Description | Type | VRF | IP Address | Gateway |
| -------------------- | ----------- | ---- | --- | ---------- | ------- |
| Management1 | OOB_MANAGEMENT | oob | MGMT | 192.168.100.10/24 | 192.168.100.1 |

##### IPv6

| Management Interface | Description | Type | VRF | IPv6 Address | IPv6 Gateway |
| -------------------- | ----------- | ---- | --- | ------------ | ------------ |
| Management1 | OOB_MANAGEMENT | oob | MGMT | - | - |

#### Management Interfaces Device Configuration

```eos
!
interface Management1
   description OOB_MANAGEMENT
   no shutdown
   vrf MGMT
   ip address 192.168.100.10/24
```

### IP Name Servers

#### IP Name Servers Summary

| Name Server | VRF | Priority |
| ----------- | --- | -------- |
| 192.168.100.1 | MGMT | - |

#### IP Name Servers Device Configuration

```eos
ip name-server vrf MGMT 192.168.100.1
```

### Domain Lookup

#### DNS Domain Lookup Summary

| Source interface | vrf |
| ---------------- | --- |
| Management1 | MGMT |

#### DNS Domain Lookup Device Configuration

```eos
ip domain lookup vrf MGMT source-interface Management1
```

### NTP

#### NTP Summary

##### NTP Local Interface

| Interface | VRF |
| --------- | --- |
| Management1 | MGMT |

##### NTP Servers

NTP servers VRF: MGMT

| Server | Preferred | Burst | iBurst | Version | Min Poll | Max Poll | Local-interface | Key |
| ------ | --------- | ----- | ------ | ------- | -------- | -------- | --------------- | --- |
| 0.pool.ntp.org | True | - | - | - | - | - | - | - |

#### NTP Device Configuration

```eos
!
ntp local-interface vrf MGMT Management1
ntp server vrf MGMT 0.pool.ntp.org prefer
```

### Management API HTTP

#### Management API HTTP Summary

| HTTP | HTTPS | UNIX-Socket | Default Services |
| ---- | ----- | ----------- | ---------------- |
| False | True | - | - |

#### Management API VRF Access

| VRF Name | IPv4 ACL | IPv6 ACL |
| -------- | -------- | -------- |
| MGMT | - | - |

#### Management API HTTP Device Configuration

```eos
!
management api http-commands
   protocol https
   no shutdown
   !
   vrf MGMT
      no shutdown
```

## Authentication

### Local Users

#### Local Users Summary

| User | Privilege | Role | Disabled | Shell |
| ---- | --------- | ---- | -------- | ----- |
| arista | 15 | network-admin | False | - |

#### Local Users Device Configuration

```eos
!
username arista privilege 15 role network-admin secret sha512 <removed>
```

### Enable Password

Enable password has been disabled

## Spanning Tree

### Spanning Tree Summary

STP mode: **mstp**

#### MSTP Instance and Priority

| Instance(s) | Priority |
| -------- | -------- |
| 0 | 4096 |

### Spanning Tree Device Configuration

```eos
!
spanning-tree mode mstp
spanning-tree mst 0 priority 4096
```

## Internal VLAN Allocation Policy

### Internal VLAN Allocation Policy Summary

| Policy Allocation | Range Beginning | Range Ending |
| ----------------- | --------------- | ------------ |
| ascending | 1006 | 1199 |

### Internal VLAN Allocation Policy Device Configuration

```eos
!
vlan internal order ascending range 1006 1199
```

## VLANs

### VLANs Summary

| VLAN ID | Name | Trunk Groups |
| ------- | ---- | ------------ |
| 18 | Moter | - |
| 20 | Nimbra | - |
| 21 | Bitfire | - |
| 22 | Matrox | - |
| 28 | Dolphin | - |
| 30 | QC_Station | - |
| 31 | NOC_Station | - |
| 32 | TOC_Station | - |
| 33 | MCR_Station | - |
| 50 | Services | - |
| 51 | OTT_MNT_NET | - |
| 52 | OTT_SPEC_NET | - |
| 53 | OTT_TATA_NET | - |
| 54 | OTT_AWSDX_NET | - |
| 55 | OTT_KVM_NET | - |
| 66 | DMZ | - |
| 90 | Transit | - |
| 94 | Controls | - |
| 95 | Time_Servers | - |
| 96 | Power | - |
| 97 | Environmental | - |
| 98 | iDRAC | - |
| 99 | inband_mgmt | - |
| 192 | OOB_MGMT | - |
| 226 | KVM | - |
| 227 | Dante | - |
| 234 | GRG_Router | - |
| 261 | Imagine | - |
| 262 | Imagine_Secondary | - |
| 666 | Blackhole | - |
| 3009 | Lumen-DIA | - |
| 3010 | Tata-DIA | - |
| 3011 | Spectrum-DIA | - |

### VLANs Device Configuration

```eos
!
vlan 18
   name Moter
!
vlan 20
   name Nimbra
!
vlan 21
   name Bitfire
!
vlan 22
   name Matrox
!
vlan 28
   name Dolphin
!
vlan 30
   name QC_Station
!
vlan 31
   name NOC_Station
!
vlan 32
   name TOC_Station
!
vlan 33
   name MCR_Station
!
vlan 50
   name Services
!
vlan 51
   name OTT_MNT_NET
!
vlan 52
   name OTT_SPEC_NET
!
vlan 53
   name OTT_TATA_NET
!
vlan 54
   name OTT_AWSDX_NET
!
vlan 55
   name OTT_KVM_NET
!
vlan 66
   name DMZ
!
vlan 90
   name Transit
!
vlan 94
   name Controls
!
vlan 95
   name Time_Servers
!
vlan 96
   name Power
!
vlan 97
   name Environmental
!
vlan 98
   name iDRAC
!
vlan 99
   name inband_mgmt
!
vlan 192
   name OOB_MGMT
!
vlan 226
   name KVM
!
vlan 227
   name Dante
!
vlan 234
   name GRG_Router
!
vlan 261
   name Imagine
!
vlan 262
   name Imagine_Secondary
!
vlan 666
   name Blackhole
!
vlan 3009
   name Lumen-DIA
!
vlan 3010
   name Tata-DIA
!
vlan 3011
   name Spectrum-DIA
```

## Interfaces

### Ethernet Interfaces

#### Ethernet Interfaces Summary

##### L2

| Interface | Description | Mode | VLANs | Native VLAN | Trunk Group | Channel-Group |
| --------- | ----------- | ---- | ----- | ----------- | ----------- | ------------- |

*Inherited from Port-Channel Interface

##### IPv4

| Interface | Description | Channel Group | IP Address | VRF | MTU | Shutdown | ACL In | ACL Out |
| --------- | ----------- | ------------- | ---------- | --- | --- | -------- | ------ | ------- |
| Ethernet1 | P2P_dc1-spine1_Ethernet7 | - | 10.255.255.49/31 | default | 1500 | False | - | - |
| Ethernet2 | P2P_dc1-spine1_Ethernet8 | - | 10.255.255.51/31 | default | 1500 | False | - | - |
| Ethernet3 | P2P_dc1-spine2_Ethernet7 | - | 10.255.255.53/31 | default | 1500 | False | - | - |
| Ethernet4 | P2P_dc1-spine2_Ethernet8 | - | 10.255.255.55/31 | default | 1500 | False | - | - |

#### Ethernet Interfaces Device Configuration

```eos
!
interface Ethernet1
   description P2P_dc1-spine1_Ethernet7
   no shutdown
   mtu 1500
   no switchport
   ip address 10.255.255.49/31
!
interface Ethernet2
   description P2P_dc1-spine1_Ethernet8
   no shutdown
   mtu 1500
   no switchport
   ip address 10.255.255.51/31
!
interface Ethernet3
   description P2P_dc1-spine2_Ethernet7
   no shutdown
   mtu 1500
   no switchport
   ip address 10.255.255.53/31
!
interface Ethernet4
   description P2P_dc1-spine2_Ethernet8
   no shutdown
   mtu 1500
   no switchport
   ip address 10.255.255.55/31
```

### Loopback Interfaces

#### Loopback Interfaces Summary

##### IPv4

| Interface | Description | VRF | IP Address |
| --------- | ----------- | --- | ---------- |
| Loopback0 | ROUTER_ID | default | 10.255.0.6/32 |
| Loopback1 | VXLAN_TUNNEL_SOURCE | default | 10.255.1.6/32 |
| Loopback18 | DIAG_VRF_VRF18 | VRF18 | 10.255.18.6/32 |
| Loopback20 | DIAG_VRF_VRF20 | VRF20 | 10.255.20.6/32 |
| Loopback21 | DIAG_VRF_VRF21 | VRF21 | 10.255.21.6/32 |
| Loopback22 | DIAG_VRF_VRF22 | VRF22 | 10.255.22.6/32 |
| Loopback28 | DIAG_VRF_VRF28 | VRF28 | 10.255.28.6/32 |
| Loopback30 | DIAG_VRF_VRF30 | VRF30 | 10.255.30.6/32 |
| Loopback31 | DIAG_VRF_VRF31 | VRF31 | 10.255.31.6/32 |
| Loopback32 | DIAG_VRF_VRF32 | VRF32 | 10.255.32.6/32 |
| Loopback33 | DIAG_VRF_VRF33 | VRF33 | 10.255.33.6/32 |
| Loopback50 | DIAG_VRF_VRF50 | VRF50 | 10.255.50.6/32 |
| Loopback51 | DIAG_VRF_VRF51 | VRF51 | 10.255.51.6/32 |
| Loopback52 | DIAG_VRF_VRF52 | VRF52 | 10.255.52.6/32 |
| Loopback53 | DIAG_VRF_VRF53 | VRF53 | 10.255.53.6/32 |
| Loopback54 | DIAG_VRF_VRF54 | VRF54 | 10.255.54.6/32 |
| Loopback55 | DIAG_VRF_VRF55 | VRF55 | 10.255.55.6/32 |
| Loopback66 | DIAG_VRF_VRF66 | VRF66 | 10.255.66.6/32 |
| Loopback90 | DIAG_VRF_VRF90 | VRF90 | 10.255.90.6/32 |
| Loopback94 | DIAG_VRF_VRF94 | VRF94 | 10.255.94.6/32 |
| Loopback95 | DIAG_VRF_VRF95 | VRF95 | 10.255.95.6/32 |
| Loopback96 | DIAG_VRF_VRF96 | VRF96 | 10.255.96.6/32 |
| Loopback97 | DIAG_VRF_VRF97 | VRF97 | 10.255.97.6/32 |
| Loopback98 | DIAG_VRF_VRF98 | VRF98 | 10.255.98.6/32 |
| Loopback99 | DIAG_VRF_VRF99 | VRF99 | 10.255.99.6/32 |
| Loopback226 | DIAG_VRF_VRF226 | VRF226 | 10.255.226.6/32 |
| Loopback227 | DIAG_VRF_VRF227 | VRF227 | 10.255.227.6/32 |
| Loopback234 | DIAG_VRF_VRF234 | VRF234 | 10.255.234.6/32 |
| Loopback261 | DIAG_VRF_VRF261 | VRF261 | 10.255.239.6/32 |

##### IPv6

| Interface | Description | VRF | IPv6 Address |
| --------- | ----------- | --- | ------------ |
| Loopback0 | ROUTER_ID | default | - |
| Loopback1 | VXLAN_TUNNEL_SOURCE | default | - |
| Loopback18 | DIAG_VRF_VRF18 | VRF18 | - |
| Loopback20 | DIAG_VRF_VRF20 | VRF20 | - |
| Loopback21 | DIAG_VRF_VRF21 | VRF21 | - |
| Loopback22 | DIAG_VRF_VRF22 | VRF22 | - |
| Loopback28 | DIAG_VRF_VRF28 | VRF28 | - |
| Loopback30 | DIAG_VRF_VRF30 | VRF30 | - |
| Loopback31 | DIAG_VRF_VRF31 | VRF31 | - |
| Loopback32 | DIAG_VRF_VRF32 | VRF32 | - |
| Loopback33 | DIAG_VRF_VRF33 | VRF33 | - |
| Loopback50 | DIAG_VRF_VRF50 | VRF50 | - |
| Loopback51 | DIAG_VRF_VRF51 | VRF51 | - |
| Loopback52 | DIAG_VRF_VRF52 | VRF52 | - |
| Loopback53 | DIAG_VRF_VRF53 | VRF53 | - |
| Loopback54 | DIAG_VRF_VRF54 | VRF54 | - |
| Loopback55 | DIAG_VRF_VRF55 | VRF55 | - |
| Loopback66 | DIAG_VRF_VRF66 | VRF66 | - |
| Loopback90 | DIAG_VRF_VRF90 | VRF90 | - |
| Loopback94 | DIAG_VRF_VRF94 | VRF94 | - |
| Loopback95 | DIAG_VRF_VRF95 | VRF95 | - |
| Loopback96 | DIAG_VRF_VRF96 | VRF96 | - |
| Loopback97 | DIAG_VRF_VRF97 | VRF97 | - |
| Loopback98 | DIAG_VRF_VRF98 | VRF98 | - |
| Loopback99 | DIAG_VRF_VRF99 | VRF99 | - |
| Loopback226 | DIAG_VRF_VRF226 | VRF226 | - |
| Loopback227 | DIAG_VRF_VRF227 | VRF227 | - |
| Loopback234 | DIAG_VRF_VRF234 | VRF234 | - |
| Loopback261 | DIAG_VRF_VRF261 | VRF261 | - |

#### Loopback Interfaces Device Configuration

```eos
!
interface Loopback0
   description ROUTER_ID
   no shutdown
   ip address 10.255.0.6/32
!
interface Loopback1
   description VXLAN_TUNNEL_SOURCE
   no shutdown
   ip address 10.255.1.6/32
!
interface Loopback18
   description DIAG_VRF_VRF18
   no shutdown
   vrf VRF18
   ip address 10.255.18.6/32
!
interface Loopback20
   description DIAG_VRF_VRF20
   no shutdown
   vrf VRF20
   ip address 10.255.20.6/32
!
interface Loopback21
   description DIAG_VRF_VRF21
   no shutdown
   vrf VRF21
   ip address 10.255.21.6/32
!
interface Loopback22
   description DIAG_VRF_VRF22
   no shutdown
   vrf VRF22
   ip address 10.255.22.6/32
!
interface Loopback28
   description DIAG_VRF_VRF28
   no shutdown
   vrf VRF28
   ip address 10.255.28.6/32
!
interface Loopback30
   description DIAG_VRF_VRF30
   no shutdown
   vrf VRF30
   ip address 10.255.30.6/32
!
interface Loopback31
   description DIAG_VRF_VRF31
   no shutdown
   vrf VRF31
   ip address 10.255.31.6/32
!
interface Loopback32
   description DIAG_VRF_VRF32
   no shutdown
   vrf VRF32
   ip address 10.255.32.6/32
!
interface Loopback33
   description DIAG_VRF_VRF33
   no shutdown
   vrf VRF33
   ip address 10.255.33.6/32
!
interface Loopback50
   description DIAG_VRF_VRF50
   no shutdown
   vrf VRF50
   ip address 10.255.50.6/32
!
interface Loopback51
   description DIAG_VRF_VRF51
   no shutdown
   vrf VRF51
   ip address 10.255.51.6/32
!
interface Loopback52
   description DIAG_VRF_VRF52
   no shutdown
   vrf VRF52
   ip address 10.255.52.6/32
!
interface Loopback53
   description DIAG_VRF_VRF53
   no shutdown
   vrf VRF53
   ip address 10.255.53.6/32
!
interface Loopback54
   description DIAG_VRF_VRF54
   no shutdown
   vrf VRF54
   ip address 10.255.54.6/32
!
interface Loopback55
   description DIAG_VRF_VRF55
   no shutdown
   vrf VRF55
   ip address 10.255.55.6/32
!
interface Loopback66
   description DIAG_VRF_VRF66
   no shutdown
   vrf VRF66
   ip address 10.255.66.6/32
!
interface Loopback90
   description DIAG_VRF_VRF90
   no shutdown
   vrf VRF90
   ip address 10.255.90.6/32
!
interface Loopback94
   description DIAG_VRF_VRF94
   no shutdown
   vrf VRF94
   ip address 10.255.94.6/32
!
interface Loopback95
   description DIAG_VRF_VRF95
   no shutdown
   vrf VRF95
   ip address 10.255.95.6/32
!
interface Loopback96
   description DIAG_VRF_VRF96
   no shutdown
   vrf VRF96
   ip address 10.255.96.6/32
!
interface Loopback97
   description DIAG_VRF_VRF97
   no shutdown
   vrf VRF97
   ip address 10.255.97.6/32
!
interface Loopback98
   description DIAG_VRF_VRF98
   no shutdown
   vrf VRF98
   ip address 10.255.98.6/32
!
interface Loopback99
   description DIAG_VRF_VRF99
   no shutdown
   vrf VRF99
   ip address 10.255.99.6/32
!
interface Loopback226
   description DIAG_VRF_VRF226
   no shutdown
   vrf VRF226
   ip address 10.255.226.6/32
!
interface Loopback227
   description DIAG_VRF_VRF227
   no shutdown
   vrf VRF227
   ip address 10.255.227.6/32
!
interface Loopback234
   description DIAG_VRF_VRF234
   no shutdown
   vrf VRF234
   ip address 10.255.234.6/32
!
interface Loopback261
   description DIAG_VRF_VRF261
   no shutdown
   vrf VRF261
   ip address 10.255.239.6/32
```

### VLAN Interfaces

#### VLAN Interfaces Summary

| Interface | Description | VRF | MTU | Shutdown |
| --------- | ----------- | --- | --- | -------- |
| Vlan18 | Moter | VRF18 | - | False |
| Vlan20 | Nimbra | VRF20 | - | False |
| Vlan21 | Bitfire | VRF21 | - | False |
| Vlan22 | Matrox | VRF22 | - | False |
| Vlan28 | Dolphin | VRF28 | - | False |
| Vlan30 | QC_Station | VRF30 | - | False |
| Vlan31 | NOC_Station | VRF31 | - | False |
| Vlan32 | TOC_Station | VRF32 | - | False |
| Vlan33 | MCR_Station | VRF33 | - | False |
| Vlan50 | Services | VRF50 | - | False |
| Vlan51 | OTT_MNT_NET | VRF51 | - | False |
| Vlan52 | OTT_SPEC_NET | VRF52 | - | False |
| Vlan53 | OTT_TATA_NET | VRF53 | - | False |
| Vlan54 | OTT_AWSDX_NET | VRF54 | - | False |
| Vlan55 | OTT_KVM_NET | VRF55 | - | False |
| Vlan66 | DMZ | VRF66 | - | False |
| Vlan90 | Transit | VRF90 | - | False |
| Vlan94 | Controls | VRF94 | - | False |
| Vlan95 | Time_Servers | VRF95 | - | False |
| Vlan96 | Power | VRF96 | - | False |
| Vlan97 | Environmental | VRF97 | - | False |
| Vlan98 | iDRAC | VRF98 | - | False |
| Vlan99 | inband_mgmt | VRF99 | - | False |
| Vlan226 | KVM | VRF226 | - | False |
| Vlan227 | Dante | VRF227 | - | False |
| Vlan234 | GRG_Router | VRF234 | - | False |
| Vlan261 | Imagine | VRF261 | - | False |
| Vlan262 | Imagine_Secondary | VRF261 | - | False |

##### IPv4

| Interface | VRF | IP Address | IP Address Virtual | IP Router Virtual Address | ACL In | ACL Out |
| --------- | --- | ---------- | ------------------ | ------------------------- | ------ | ------- |
| Vlan18 | VRF18 | - | 10.175.18.1/24 | - | - | - |
| Vlan20 | VRF20 | - | 10.175.20.1/24 | - | - | - |
| Vlan21 | VRF21 | - | 10.175.21.1/24 | - | - | - |
| Vlan22 | VRF22 | - | 10.175.22.1/24 | - | - | - |
| Vlan28 | VRF28 | - | 10.175.28.1/24 | - | - | - |
| Vlan30 | VRF30 | - | 10.175.30.1/24 | - | - | - |
| Vlan31 | VRF31 | - | 10.175.31.1/24 | - | - | - |
| Vlan32 | VRF32 | - | 10.175.32.1/24 | - | - | - |
| Vlan33 | VRF33 | - | 10.175.33.1/24 | - | - | - |
| Vlan50 | VRF50 | - | 10.175.50.1/24 | - | - | - |
| Vlan51 | VRF51 | - | 10.175.51.1/24 | - | - | - |
| Vlan52 | VRF52 | - | 10.175.52.1/24 | - | - | - |
| Vlan53 | VRF53 | - | 10.175.53.1/24 | - | - | - |
| Vlan54 | VRF54 | - | 10.175.54.1/24 | - | - | - |
| Vlan55 | VRF55 | - | 10.175.55.1/24 | - | - | - |
| Vlan66 | VRF66 | - | 10.175.66.1/24 | - | - | - |
| Vlan90 | VRF90 | - | 10.175.90.1/24 | - | - | - |
| Vlan94 | VRF94 | - | 10.175.94.1/24 | - | - | - |
| Vlan95 | VRF95 | - | 10.175.95.1/24 | - | - | - |
| Vlan96 | VRF96 | - | 10.175.96.1/24 | - | - | - |
| Vlan97 | VRF97 | - | 10.175.97.1/24 | - | - | - |
| Vlan98 | VRF98 | - | 10.175.98.1/24 | - | - | - |
| Vlan99 | VRF99 | - | 10.175.99.1/24 | - | - | - |
| Vlan226 | VRF226 | - | 10.175.226.1/24 | - | - | - |
| Vlan227 | VRF227 | - | 10.175.227.1/24 | - | - | - |
| Vlan234 | VRF234 | - | 10.175.234.1/24 | - | - | - |
| Vlan261 | VRF261 | - | 10.175.239.1/24 | - | - | - |
| Vlan262 | VRF261 | - | 10.176.240.1/20 | - | - | - |

#### VLAN Interfaces Device Configuration

```eos
!
interface Vlan18
   description Moter
   no shutdown
   vrf VRF18
   ip address virtual 10.175.18.1/24
!
interface Vlan20
   description Nimbra
   no shutdown
   vrf VRF20
   ip address virtual 10.175.20.1/24
!
interface Vlan21
   description Bitfire
   no shutdown
   vrf VRF21
   ip address virtual 10.175.21.1/24
!
interface Vlan22
   description Matrox
   no shutdown
   vrf VRF22
   ip address virtual 10.175.22.1/24
!
interface Vlan28
   description Dolphin
   no shutdown
   vrf VRF28
   ip address virtual 10.175.28.1/24
!
interface Vlan30
   description QC_Station
   no shutdown
   vrf VRF30
   ip address virtual 10.175.30.1/24
!
interface Vlan31
   description NOC_Station
   no shutdown
   vrf VRF31
   ip address virtual 10.175.31.1/24
!
interface Vlan32
   description TOC_Station
   no shutdown
   vrf VRF32
   ip address virtual 10.175.32.1/24
!
interface Vlan33
   description MCR_Station
   no shutdown
   vrf VRF33
   ip address virtual 10.175.33.1/24
!
interface Vlan50
   description Services
   no shutdown
   vrf VRF50
   ip address virtual 10.175.50.1/24
!
interface Vlan51
   description OTT_MNT_NET
   no shutdown
   vrf VRF51
   ip address virtual 10.175.51.1/24
!
interface Vlan52
   description OTT_SPEC_NET
   no shutdown
   vrf VRF52
   ip address virtual 10.175.52.1/24
!
interface Vlan53
   description OTT_TATA_NET
   no shutdown
   vrf VRF53
   ip address virtual 10.175.53.1/24
!
interface Vlan54
   description OTT_AWSDX_NET
   no shutdown
   vrf VRF54
   ip address virtual 10.175.54.1/24
!
interface Vlan55
   description OTT_KVM_NET
   no shutdown
   vrf VRF55
   ip address virtual 10.175.55.1/24
!
interface Vlan66
   description DMZ
   no shutdown
   vrf VRF66
   ip address virtual 10.175.66.1/24
!
interface Vlan90
   description Transit
   no shutdown
   vrf VRF90
   ip address virtual 10.175.90.1/24
!
interface Vlan94
   description Controls
   no shutdown
   vrf VRF94
   ip address virtual 10.175.94.1/24
!
interface Vlan95
   description Time_Servers
   no shutdown
   vrf VRF95
   ip address virtual 10.175.95.1/24
!
interface Vlan96
   description Power
   no shutdown
   vrf VRF96
   ip address virtual 10.175.96.1/24
!
interface Vlan97
   description Environmental
   no shutdown
   vrf VRF97
   ip address virtual 10.175.97.1/24
!
interface Vlan98
   description iDRAC
   no shutdown
   vrf VRF98
   ip address virtual 10.175.98.1/24
!
interface Vlan99
   description inband_mgmt
   no shutdown
   vrf VRF99
   ip address virtual 10.175.99.1/24
!
interface Vlan226
   description KVM
   no shutdown
   vrf VRF226
   ip address virtual 10.175.226.1/24
!
interface Vlan227
   description Dante
   no shutdown
   vrf VRF227
   ip address virtual 10.175.227.1/24
!
interface Vlan234
   description GRG_Router
   no shutdown
   vrf VRF234
   ip address virtual 10.175.234.1/24
!
interface Vlan261
   description Imagine
   no shutdown
   vrf VRF261
   ip address virtual 10.175.239.1/24
!
interface Vlan262
   description Imagine_Secondary
   no shutdown
   vrf VRF261
   ip address virtual 10.176.240.1/20
```

### VXLAN Interface

#### VXLAN Interface Summary

| Setting | Value |
| ------- | ----- |
| Source Interface | Loopback1 |
| UDP port | 4789 |

##### VLAN to VNI, Flood List and Multicast Group Mappings

| VLAN | VNI | Flood List | Multicast Group |
| ---- | --- | ---------- | --------------- |
| 18 | 10018 | - | - |
| 20 | 10020 | - | - |
| 21 | 10021 | - | - |
| 22 | 10022 | - | - |
| 28 | 10028 | - | - |
| 30 | 10030 | - | - |
| 31 | 10031 | - | - |
| 32 | 10032 | - | - |
| 33 | 10033 | - | - |
| 50 | 10050 | - | - |
| 51 | 10051 | - | - |
| 52 | 10052 | - | - |
| 53 | 10053 | - | - |
| 54 | 10054 | - | - |
| 55 | 10055 | - | - |
| 66 | 10066 | - | - |
| 90 | 10090 | - | - |
| 94 | 10094 | - | - |
| 95 | 10095 | - | - |
| 96 | 10096 | - | - |
| 97 | 10097 | - | - |
| 98 | 10098 | - | - |
| 99 | 10099 | - | - |
| 192 | 10192 | - | - |
| 226 | 10226 | - | - |
| 227 | 10227 | - | - |
| 234 | 10234 | - | - |
| 261 | 10261 | - | - |
| 262 | 10262 | - | - |
| 666 | 10666 | - | - |
| 3009 | 13009 | - | - |
| 3010 | 13010 | - | - |
| 3011 | 13011 | - | - |

##### VRF to VNI and Multicast Group Mappings

| VRF | VNI | Overlay Multicast Group to Encap Mappings |
| --- | --- | ----------------------------------------- |
| VRF18 | 18 | - |
| VRF20 | 20 | - |
| VRF21 | 21 | - |
| VRF22 | 22 | - |
| VRF28 | 28 | - |
| VRF30 | 30 | - |
| VRF31 | 31 | - |
| VRF32 | 32 | - |
| VRF33 | 33 | - |
| VRF50 | 50 | - |
| VRF51 | 51 | - |
| VRF52 | 52 | - |
| VRF53 | 53 | - |
| VRF54 | 54 | - |
| VRF55 | 55 | - |
| VRF66 | 66 | - |
| VRF90 | 90 | - |
| VRF94 | 94 | - |
| VRF95 | 95 | - |
| VRF96 | 96 | - |
| VRF97 | 97 | - |
| VRF98 | 98 | - |
| VRF99 | 99 | - |
| VRF226 | 226 | - |
| VRF227 | 227 | - |
| VRF234 | 234 | - |
| VRF261 | 261 | - |

#### VXLAN Interface Device Configuration

```eos
!
interface Vxlan1
   description dc1-leaf2b_VTEP
   vxlan source-interface Loopback1
   vxlan udp-port 4789
   vxlan vlan 18 vni 10018
   vxlan vlan 20 vni 10020
   vxlan vlan 21 vni 10021
   vxlan vlan 22 vni 10022
   vxlan vlan 28 vni 10028
   vxlan vlan 30 vni 10030
   vxlan vlan 31 vni 10031
   vxlan vlan 32 vni 10032
   vxlan vlan 33 vni 10033
   vxlan vlan 50 vni 10050
   vxlan vlan 51 vni 10051
   vxlan vlan 52 vni 10052
   vxlan vlan 53 vni 10053
   vxlan vlan 54 vni 10054
   vxlan vlan 55 vni 10055
   vxlan vlan 66 vni 10066
   vxlan vlan 90 vni 10090
   vxlan vlan 94 vni 10094
   vxlan vlan 95 vni 10095
   vxlan vlan 96 vni 10096
   vxlan vlan 97 vni 10097
   vxlan vlan 98 vni 10098
   vxlan vlan 99 vni 10099
   vxlan vlan 192 vni 10192
   vxlan vlan 226 vni 10226
   vxlan vlan 227 vni 10227
   vxlan vlan 234 vni 10234
   vxlan vlan 261 vni 10261
   vxlan vlan 262 vni 10262
   vxlan vlan 666 vni 10666
   vxlan vlan 3009 vni 13009
   vxlan vlan 3010 vni 13010
   vxlan vlan 3011 vni 13011
   vxlan vrf VRF18 vni 18
   vxlan vrf VRF20 vni 20
   vxlan vrf VRF21 vni 21
   vxlan vrf VRF22 vni 22
   vxlan vrf VRF28 vni 28
   vxlan vrf VRF30 vni 30
   vxlan vrf VRF31 vni 31
   vxlan vrf VRF32 vni 32
   vxlan vrf VRF33 vni 33
   vxlan vrf VRF50 vni 50
   vxlan vrf VRF51 vni 51
   vxlan vrf VRF52 vni 52
   vxlan vrf VRF53 vni 53
   vxlan vrf VRF54 vni 54
   vxlan vrf VRF55 vni 55
   vxlan vrf VRF66 vni 66
   vxlan vrf VRF90 vni 90
   vxlan vrf VRF94 vni 94
   vxlan vrf VRF95 vni 95
   vxlan vrf VRF96 vni 96
   vxlan vrf VRF97 vni 97
   vxlan vrf VRF98 vni 98
   vxlan vrf VRF99 vni 99
   vxlan vrf VRF226 vni 226
   vxlan vrf VRF227 vni 227
   vxlan vrf VRF234 vni 234
   vxlan vrf VRF261 vni 261
```

## Routing

### Service Routing Protocols Model

Multi agent routing protocol model enabled

```eos
!
service routing protocols model multi-agent
```

### Virtual Router MAC Address

#### Virtual Router MAC Address Summary

Virtual Router MAC Address: 00:1c:73:00:00:99

#### Virtual Router MAC Address Device Configuration

```eos
!
ip virtual-router mac-address 00:1c:73:00:00:99
```

### IP Routing

#### IP Routing Summary

| VRF | Routing Enabled |
| --- | --------------- |
| default | True |
| MGMT | False |
| VRF18 | True |
| VRF20 | True |
| VRF21 | True |
| VRF22 | True |
| VRF28 | True |
| VRF30 | True |
| VRF31 | True |
| VRF32 | True |
| VRF33 | True |
| VRF50 | True |
| VRF51 | True |
| VRF52 | True |
| VRF53 | True |
| VRF54 | True |
| VRF55 | True |
| VRF66 | True |
| VRF90 | True |
| VRF94 | True |
| VRF95 | True |
| VRF96 | True |
| VRF97 | True |
| VRF98 | True |
| VRF99 | True |
| VRF226 | True |
| VRF227 | True |
| VRF234 | True |
| VRF261 | True |

#### IP Routing Device Configuration

```eos
!
ip routing
no ip routing vrf MGMT
ip routing vrf VRF18
ip routing vrf VRF20
ip routing vrf VRF21
ip routing vrf VRF22
ip routing vrf VRF28
ip routing vrf VRF30
ip routing vrf VRF31
ip routing vrf VRF32
ip routing vrf VRF33
ip routing vrf VRF50
ip routing vrf VRF51
ip routing vrf VRF52
ip routing vrf VRF53
ip routing vrf VRF54
ip routing vrf VRF55
ip routing vrf VRF66
ip routing vrf VRF90
ip routing vrf VRF94
ip routing vrf VRF95
ip routing vrf VRF96
ip routing vrf VRF97
ip routing vrf VRF98
ip routing vrf VRF99
ip routing vrf VRF226
ip routing vrf VRF227
ip routing vrf VRF234
ip routing vrf VRF261
```

### IPv6 Routing

#### IPv6 Routing Summary

| VRF | Routing Enabled |
| --- | --------------- |
| default | False |
| MGMT | false |
| VRF18 | false |
| VRF20 | false |
| VRF21 | false |
| VRF22 | false |
| VRF28 | false |
| VRF30 | false |
| VRF31 | false |
| VRF32 | false |
| VRF33 | false |
| VRF50 | false |
| VRF51 | false |
| VRF52 | false |
| VRF53 | false |
| VRF54 | false |
| VRF55 | false |
| VRF66 | false |
| VRF90 | false |
| VRF94 | false |
| VRF95 | false |
| VRF96 | false |
| VRF97 | false |
| VRF98 | false |
| VRF99 | false |
| VRF226 | false |
| VRF227 | false |
| VRF234 | false |
| VRF261 | false |

### Static Routes

#### Static Routes Summary

| VRF | Destination Prefix | Next Hop IP | Exit interface | Administrative Distance | Tag | Route Name | Metric |
| --- | ------------------ | ----------- | -------------- | ----------------------- | --- | ---------- | ------ |
| MGMT | 0.0.0.0/0 | 192.168.100.1 | - | 1 | - | - | - |

#### Static Routes Device Configuration

```eos
!
ip route vrf MGMT 0.0.0.0/0 192.168.100.1
```

### Router BGP

ASN Notation: asplain

#### Router BGP Summary

| BGP AS | Router ID |
| ------ | --------- |
| 65104 | 10.255.0.6 |

| BGP Tuning |
| ---------- |
| no bgp default ipv4-unicast |
| maximum-paths 4 |

#### Router BGP Peer Groups

##### EVPN-OVERLAY-PEERS

| Settings | Value |
| -------- | ----- |
| Address Family | evpn |
| Source | Loopback0 |
| BFD | True |
| Ebgp multihop | 3 |
| Send community | all |
| Maximum routes | 0 (no limit) |

##### IPv4-UNDERLAY-PEERS

| Settings | Value |
| -------- | ----- |
| Address Family | ipv4 |
| Send community | all |
| Maximum routes | 256000 |

#### BGP Neighbors

| Neighbor | Remote AS | VRF | Shutdown | Send-community | Maximum-routes | Allowas-in | BFD | RIB Pre-Policy Retain | Route-Reflector Client | Passive | TTL Max Hops |
| -------- | --------- | --- | -------- | -------------- | -------------- | ---------- | --- | --------------------- | ---------------------- | ------- | ------------ |
| 10.255.0.1 | 65100 | default | - | Inherited from peer group EVPN-OVERLAY-PEERS | Inherited from peer group EVPN-OVERLAY-PEERS | - | Inherited from peer group EVPN-OVERLAY-PEERS | - | - | - | - |
| 10.255.0.2 | 65100 | default | - | Inherited from peer group EVPN-OVERLAY-PEERS | Inherited from peer group EVPN-OVERLAY-PEERS | - | Inherited from peer group EVPN-OVERLAY-PEERS | - | - | - | - |
| 10.255.255.48 | 65100 | default | - | Inherited from peer group IPv4-UNDERLAY-PEERS | Inherited from peer group IPv4-UNDERLAY-PEERS | - | - | - | - | - | - |
| 10.255.255.50 | 65100 | default | - | Inherited from peer group IPv4-UNDERLAY-PEERS | Inherited from peer group IPv4-UNDERLAY-PEERS | - | - | - | - | - | - |
| 10.255.255.52 | 65100 | default | - | Inherited from peer group IPv4-UNDERLAY-PEERS | Inherited from peer group IPv4-UNDERLAY-PEERS | - | - | - | - | - | - |
| 10.255.255.54 | 65100 | default | - | Inherited from peer group IPv4-UNDERLAY-PEERS | Inherited from peer group IPv4-UNDERLAY-PEERS | - | - | - | - | - | - |

#### Router BGP EVPN Address Family

##### EVPN Peer Groups

| Peer Group | Activate | Route-map In | Route-map Out | Peer-tag In | Peer-tag Out | Encapsulation | Next-hop-self Source Interface |
| ---------- | -------- | ------------ | ------------- | ----------- | ------------ | ------------- | ------------------------------ |
| EVPN-OVERLAY-PEERS | True | - | - | - | - | default | - |

#### Router BGP VLANs

| VLAN | Route-Distinguisher | Both Route-Target | Import Route Target | Export Route-Target | Redistribute |
| ---- | ------------------- | ----------------- | ------------------- | ------------------- | ------------ |
| 18 | 10.255.0.6:10018 | 10018:10018 | - | - | learned |
| 20 | 10.255.0.6:10020 | 10020:10020 | - | - | learned |
| 21 | 10.255.0.6:10021 | 10021:10021 | - | - | learned |
| 22 | 10.255.0.6:10022 | 10022:10022 | - | - | learned |
| 28 | 10.255.0.6:10028 | 10028:10028 | - | - | learned |
| 30 | 10.255.0.6:10030 | 10030:10030 | - | - | learned |
| 31 | 10.255.0.6:10031 | 10031:10031 | - | - | learned |
| 32 | 10.255.0.6:10032 | 10032:10032 | - | - | learned |
| 33 | 10.255.0.6:10033 | 10033:10033 | - | - | learned |
| 50 | 10.255.0.6:10050 | 10050:10050 | - | - | learned |
| 51 | 10.255.0.6:10051 | 10051:10051 | - | - | learned |
| 52 | 10.255.0.6:10052 | 10052:10052 | - | - | learned |
| 53 | 10.255.0.6:10053 | 10053:10053 | - | - | learned |
| 54 | 10.255.0.6:10054 | 10054:10054 | - | - | learned |
| 55 | 10.255.0.6:10055 | 10055:10055 | - | - | learned |
| 66 | 10.255.0.6:10066 | 10066:10066 | - | - | learned |
| 90 | 10.255.0.6:10090 | 10090:10090 | - | - | learned |
| 94 | 10.255.0.6:10094 | 10094:10094 | - | - | learned |
| 95 | 10.255.0.6:10095 | 10095:10095 | - | - | learned |
| 96 | 10.255.0.6:10096 | 10096:10096 | - | - | learned |
| 97 | 10.255.0.6:10097 | 10097:10097 | - | - | learned |
| 98 | 10.255.0.6:10098 | 10098:10098 | - | - | learned |
| 99 | 10.255.0.6:10099 | 10099:10099 | - | - | learned |
| 192 | 10.255.0.6:10192 | 10192:10192 | - | - | learned |
| 226 | 10.255.0.6:10226 | 10226:10226 | - | - | learned |
| 227 | 10.255.0.6:10227 | 10227:10227 | - | - | learned |
| 234 | 10.255.0.6:10234 | 10234:10234 | - | - | learned |
| 261 | 10.255.0.6:10261 | 10261:10261 | - | - | learned |
| 262 | 10.255.0.6:10262 | 10262:10262 | - | - | learned |
| 666 | 10.255.0.6:10666 | 10666:10666 | - | - | learned |
| 3009 | 10.255.0.6:13009 | 13009:13009 | - | - | learned |
| 3010 | 10.255.0.6:13010 | 13010:13010 | - | - | learned |
| 3011 | 10.255.0.6:13011 | 13011:13011 | - | - | learned |

#### Router BGP VRFs

| VRF | Route-Distinguisher | Redistribute | Graceful Restart |
| --- | ------------------- | ------------ | ---------------- |
| VRF18 | 10.255.0.6:18 | connected | - |
| VRF20 | 10.255.0.6:20 | connected | - |
| VRF21 | 10.255.0.6:21 | connected | - |
| VRF22 | 10.255.0.6:22 | connected | - |
| VRF28 | 10.255.0.6:28 | connected | - |
| VRF30 | 10.255.0.6:30 | connected | - |
| VRF31 | 10.255.0.6:31 | connected | - |
| VRF32 | 10.255.0.6:32 | connected | - |
| VRF33 | 10.255.0.6:33 | connected | - |
| VRF50 | 10.255.0.6:50 | connected | - |
| VRF51 | 10.255.0.6:51 | connected | - |
| VRF52 | 10.255.0.6:52 | connected | - |
| VRF53 | 10.255.0.6:53 | connected | - |
| VRF54 | 10.255.0.6:54 | connected | - |
| VRF55 | 10.255.0.6:55 | connected | - |
| VRF66 | 10.255.0.6:66 | connected | - |
| VRF90 | 10.255.0.6:90 | connected | - |
| VRF94 | 10.255.0.6:94 | connected | - |
| VRF95 | 10.255.0.6:95 | connected | - |
| VRF96 | 10.255.0.6:96 | connected | - |
| VRF97 | 10.255.0.6:97 | connected | - |
| VRF98 | 10.255.0.6:98 | connected | - |
| VRF99 | 10.255.0.6:99 | connected | - |
| VRF226 | 10.255.0.6:226 | connected | - |
| VRF227 | 10.255.0.6:227 | connected | - |
| VRF234 | 10.255.0.6:234 | connected | - |
| VRF261 | 10.255.0.6:261 | connected | - |

#### Router BGP Device Configuration

```eos
!
router bgp 65104
   router-id 10.255.0.6
   no bgp default ipv4-unicast
   maximum-paths 4
   neighbor EVPN-OVERLAY-PEERS peer group
   neighbor EVPN-OVERLAY-PEERS update-source Loopback0
   neighbor EVPN-OVERLAY-PEERS bfd
   neighbor EVPN-OVERLAY-PEERS ebgp-multihop 3
   neighbor EVPN-OVERLAY-PEERS password 7 <removed>
   neighbor EVPN-OVERLAY-PEERS send-community
   neighbor EVPN-OVERLAY-PEERS maximum-routes 0
   neighbor IPv4-UNDERLAY-PEERS peer group
   neighbor IPv4-UNDERLAY-PEERS password 7 <removed>
   neighbor IPv4-UNDERLAY-PEERS send-community
   neighbor IPv4-UNDERLAY-PEERS maximum-routes 256000
   neighbor 10.255.0.1 peer group EVPN-OVERLAY-PEERS
   neighbor 10.255.0.1 remote-as 65100
   neighbor 10.255.0.1 description dc1-spine1_Loopback0
   neighbor 10.255.0.2 peer group EVPN-OVERLAY-PEERS
   neighbor 10.255.0.2 remote-as 65100
   neighbor 10.255.0.2 description dc1-spine2_Loopback0
   neighbor 10.255.255.48 peer group IPv4-UNDERLAY-PEERS
   neighbor 10.255.255.48 remote-as 65100
   neighbor 10.255.255.48 description dc1-spine1_Ethernet7
   neighbor 10.255.255.50 peer group IPv4-UNDERLAY-PEERS
   neighbor 10.255.255.50 remote-as 65100
   neighbor 10.255.255.50 description dc1-spine1_Ethernet8
   neighbor 10.255.255.52 peer group IPv4-UNDERLAY-PEERS
   neighbor 10.255.255.52 remote-as 65100
   neighbor 10.255.255.52 description dc1-spine2_Ethernet7
   neighbor 10.255.255.54 peer group IPv4-UNDERLAY-PEERS
   neighbor 10.255.255.54 remote-as 65100
   neighbor 10.255.255.54 description dc1-spine2_Ethernet8
   redistribute connected route-map RM-CONN-2-BGP
   !
   vlan 18
      rd 10.255.0.6:10018
      route-target both 10018:10018
      redistribute learned
   !
   vlan 20
      rd 10.255.0.6:10020
      route-target both 10020:10020
      redistribute learned
   !
   vlan 21
      rd 10.255.0.6:10021
      route-target both 10021:10021
      redistribute learned
   !
   vlan 22
      rd 10.255.0.6:10022
      route-target both 10022:10022
      redistribute learned
   !
   vlan 28
      rd 10.255.0.6:10028
      route-target both 10028:10028
      redistribute learned
   !
   vlan 30
      rd 10.255.0.6:10030
      route-target both 10030:10030
      redistribute learned
   !
   vlan 31
      rd 10.255.0.6:10031
      route-target both 10031:10031
      redistribute learned
   !
   vlan 32
      rd 10.255.0.6:10032
      route-target both 10032:10032
      redistribute learned
   !
   vlan 33
      rd 10.255.0.6:10033
      route-target both 10033:10033
      redistribute learned
   !
   vlan 50
      rd 10.255.0.6:10050
      route-target both 10050:10050
      redistribute learned
   !
   vlan 51
      rd 10.255.0.6:10051
      route-target both 10051:10051
      redistribute learned
   !
   vlan 52
      rd 10.255.0.6:10052
      route-target both 10052:10052
      redistribute learned
   !
   vlan 53
      rd 10.255.0.6:10053
      route-target both 10053:10053
      redistribute learned
   !
   vlan 54
      rd 10.255.0.6:10054
      route-target both 10054:10054
      redistribute learned
   !
   vlan 55
      rd 10.255.0.6:10055
      route-target both 10055:10055
      redistribute learned
   !
   vlan 66
      rd 10.255.0.6:10066
      route-target both 10066:10066
      redistribute learned
   !
   vlan 90
      rd 10.255.0.6:10090
      route-target both 10090:10090
      redistribute learned
   !
   vlan 94
      rd 10.255.0.6:10094
      route-target both 10094:10094
      redistribute learned
   !
   vlan 95
      rd 10.255.0.6:10095
      route-target both 10095:10095
      redistribute learned
   !
   vlan 96
      rd 10.255.0.6:10096
      route-target both 10096:10096
      redistribute learned
   !
   vlan 97
      rd 10.255.0.6:10097
      route-target both 10097:10097
      redistribute learned
   !
   vlan 98
      rd 10.255.0.6:10098
      route-target both 10098:10098
      redistribute learned
   !
   vlan 99
      rd 10.255.0.6:10099
      route-target both 10099:10099
      redistribute learned
   !
   vlan 192
      rd 10.255.0.6:10192
      route-target both 10192:10192
      redistribute learned
   !
   vlan 226
      rd 10.255.0.6:10226
      route-target both 10226:10226
      redistribute learned
   !
   vlan 227
      rd 10.255.0.6:10227
      route-target both 10227:10227
      redistribute learned
   !
   vlan 234
      rd 10.255.0.6:10234
      route-target both 10234:10234
      redistribute learned
   !
   vlan 261
      rd 10.255.0.6:10261
      route-target both 10261:10261
      redistribute learned
   !
   vlan 262
      rd 10.255.0.6:10262
      route-target both 10262:10262
      redistribute learned
   !
   vlan 666
      rd 10.255.0.6:10666
      route-target both 10666:10666
      redistribute learned
   !
   vlan 3009
      rd 10.255.0.6:13009
      route-target both 13009:13009
      redistribute learned
   !
   vlan 3010
      rd 10.255.0.6:13010
      route-target both 13010:13010
      redistribute learned
   !
   vlan 3011
      rd 10.255.0.6:13011
      route-target both 13011:13011
      redistribute learned
   !
   address-family evpn
      neighbor EVPN-OVERLAY-PEERS activate
   !
   address-family ipv4
      no neighbor EVPN-OVERLAY-PEERS activate
      neighbor IPv4-UNDERLAY-PEERS activate
   !
   vrf VRF18
      rd 10.255.0.6:18
      route-target import evpn 18:18
      route-target export evpn 18:18
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF20
      rd 10.255.0.6:20
      route-target import evpn 20:20
      route-target export evpn 20:20
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF21
      rd 10.255.0.6:21
      route-target import evpn 21:21
      route-target export evpn 21:21
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF22
      rd 10.255.0.6:22
      route-target import evpn 22:22
      route-target export evpn 22:22
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF28
      rd 10.255.0.6:28
      route-target import evpn 28:28
      route-target export evpn 28:28
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF30
      rd 10.255.0.6:30
      route-target import evpn 30:30
      route-target export evpn 30:30
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF31
      rd 10.255.0.6:31
      route-target import evpn 31:31
      route-target export evpn 31:31
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF32
      rd 10.255.0.6:32
      route-target import evpn 32:32
      route-target export evpn 32:32
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF33
      rd 10.255.0.6:33
      route-target import evpn 33:33
      route-target export evpn 33:33
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF50
      rd 10.255.0.6:50
      route-target import evpn 50:50
      route-target export evpn 50:50
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF51
      rd 10.255.0.6:51
      route-target import evpn 51:51
      route-target export evpn 51:51
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF52
      rd 10.255.0.6:52
      route-target import evpn 52:52
      route-target export evpn 52:52
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF53
      rd 10.255.0.6:53
      route-target import evpn 53:53
      route-target export evpn 53:53
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF54
      rd 10.255.0.6:54
      route-target import evpn 54:54
      route-target export evpn 54:54
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF55
      rd 10.255.0.6:55
      route-target import evpn 55:55
      route-target export evpn 55:55
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF66
      rd 10.255.0.6:66
      route-target import evpn 66:66
      route-target export evpn 66:66
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF90
      rd 10.255.0.6:90
      route-target import evpn 90:90
      route-target export evpn 90:90
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF94
      rd 10.255.0.6:94
      route-target import evpn 94:94
      route-target export evpn 94:94
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF95
      rd 10.255.0.6:95
      route-target import evpn 95:95
      route-target export evpn 95:95
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF96
      rd 10.255.0.6:96
      route-target import evpn 96:96
      route-target export evpn 96:96
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF97
      rd 10.255.0.6:97
      route-target import evpn 97:97
      route-target export evpn 97:97
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF98
      rd 10.255.0.6:98
      route-target import evpn 98:98
      route-target export evpn 98:98
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF99
      rd 10.255.0.6:99
      route-target import evpn 99:99
      route-target export evpn 99:99
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF226
      rd 10.255.0.6:226
      route-target import evpn 226:226
      route-target export evpn 226:226
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF227
      rd 10.255.0.6:227
      route-target import evpn 227:227
      route-target export evpn 227:227
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF234
      rd 10.255.0.6:234
      route-target import evpn 234:234
      route-target export evpn 234:234
      router-id 10.255.0.6
      redistribute connected
   !
   vrf VRF261
      rd 10.255.0.6:261
      route-target import evpn 261:261
      route-target export evpn 261:261
      router-id 10.255.0.6
      redistribute connected
```

## BFD

### Router BFD

#### Router BFD Multihop Summary

| Interval | Minimum RX | Multiplier |
| -------- | ---------- | ---------- |
| 300 | 300 | 3 |

#### Router BFD Device Configuration

```eos
!
router bfd
   multihop interval 300 min-rx 300 multiplier 3
```

## Multicast

### IP IGMP Snooping

#### IP IGMP Snooping Summary

| IGMP Snooping | Fast Leave | Interface Restart Query | Proxy | Restart Query Interval | Robustness Variable |
| ------------- | ---------- | ----------------------- | ----- | ---------------------- | ------------------- |
| Enabled | - | - | - | - | - |

#### IP IGMP Snooping Device Configuration

```eos
```

## Filters

### Prefix-lists

#### Prefix-lists Summary

##### PL-LOOPBACKS-EVPN-OVERLAY

| Sequence | Action |
| -------- | ------ |
| 10 | permit 10.255.0.0/27 eq 32 |
| 20 | permit 10.255.1.0/27 eq 32 |

#### Prefix-lists Device Configuration

```eos
!
ip prefix-list PL-LOOPBACKS-EVPN-OVERLAY
   seq 10 permit 10.255.0.0/27 eq 32
   seq 20 permit 10.255.1.0/27 eq 32
```

### Route-maps

#### Route-maps Summary

##### RM-CONN-2-BGP

| Sequence | Type | Match | Set | Sub-Route-Map | Continue |
| -------- | ---- | ----- | --- | ------------- | -------- |
| 10 | permit | ip address prefix-list PL-LOOPBACKS-EVPN-OVERLAY | - | - | - |

#### Route-maps Device Configuration

```eos
!
route-map RM-CONN-2-BGP permit 10
   match ip address prefix-list PL-LOOPBACKS-EVPN-OVERLAY
```

## VRF Instances

### VRF Instances Summary

| VRF Name | IP Routing |
| -------- | ---------- |
| MGMT | disabled |
| VRF18 | enabled |
| VRF20 | enabled |
| VRF21 | enabled |
| VRF22 | enabled |
| VRF28 | enabled |
| VRF30 | enabled |
| VRF31 | enabled |
| VRF32 | enabled |
| VRF33 | enabled |
| VRF50 | enabled |
| VRF51 | enabled |
| VRF52 | enabled |
| VRF53 | enabled |
| VRF54 | enabled |
| VRF55 | enabled |
| VRF66 | enabled |
| VRF90 | enabled |
| VRF94 | enabled |
| VRF95 | enabled |
| VRF96 | enabled |
| VRF97 | enabled |
| VRF98 | enabled |
| VRF99 | enabled |
| VRF226 | enabled |
| VRF227 | enabled |
| VRF234 | enabled |
| VRF261 | enabled |

### VRF Instances Device Configuration

```eos
!
vrf instance MGMT
!
vrf instance VRF18
!
vrf instance VRF20
!
vrf instance VRF21
!
vrf instance VRF22
!
vrf instance VRF28
!
vrf instance VRF30
!
vrf instance VRF31
!
vrf instance VRF32
!
vrf instance VRF33
!
vrf instance VRF50
!
vrf instance VRF51
!
vrf instance VRF52
!
vrf instance VRF53
!
vrf instance VRF54
!
vrf instance VRF55
!
vrf instance VRF66
!
vrf instance VRF90
!
vrf instance VRF94
!
vrf instance VRF95
!
vrf instance VRF96
!
vrf instance VRF97
!
vrf instance VRF98
!
vrf instance VRF99
!
vrf instance VRF226
!
vrf instance VRF227
!
vrf instance VRF234
!
vrf instance VRF261
```

## Virtual Source NAT

### Virtual Source NAT Summary

| Source NAT VRF | Source NAT IPv4 Address | Source NAT IPv6 Address |
| -------------- | ----------------------- | ----------------------- |
| VRF18 | 10.255.18.6 | - |
| VRF20 | 10.255.20.6 | - |
| VRF21 | 10.255.21.6 | - |
| VRF22 | 10.255.22.6 | - |
| VRF28 | 10.255.28.6 | - |
| VRF30 | 10.255.30.6 | - |
| VRF31 | 10.255.31.6 | - |
| VRF32 | 10.255.32.6 | - |
| VRF33 | 10.255.33.6 | - |
| VRF50 | 10.255.50.6 | - |
| VRF51 | 10.255.51.6 | - |
| VRF52 | 10.255.52.6 | - |
| VRF53 | 10.255.53.6 | - |
| VRF54 | 10.255.54.6 | - |
| VRF55 | 10.255.55.6 | - |
| VRF66 | 10.255.66.6 | - |
| VRF90 | 10.255.90.6 | - |
| VRF94 | 10.255.94.6 | - |
| VRF95 | 10.255.95.6 | - |
| VRF96 | 10.255.96.6 | - |
| VRF97 | 10.255.97.6 | - |
| VRF98 | 10.255.98.6 | - |
| VRF99 | 10.255.99.6 | - |
| VRF226 | 10.255.226.6 | - |
| VRF227 | 10.255.227.6 | - |
| VRF234 | 10.255.234.6 | - |
| VRF261 | 10.255.239.6 | - |

### Virtual Source NAT Configuration

```eos
!
ip address virtual source-nat vrf VRF18 address 10.255.18.6
ip address virtual source-nat vrf VRF20 address 10.255.20.6
ip address virtual source-nat vrf VRF21 address 10.255.21.6
ip address virtual source-nat vrf VRF22 address 10.255.22.6
ip address virtual source-nat vrf VRF28 address 10.255.28.6
ip address virtual source-nat vrf VRF30 address 10.255.30.6
ip address virtual source-nat vrf VRF31 address 10.255.31.6
ip address virtual source-nat vrf VRF32 address 10.255.32.6
ip address virtual source-nat vrf VRF33 address 10.255.33.6
ip address virtual source-nat vrf VRF50 address 10.255.50.6
ip address virtual source-nat vrf VRF51 address 10.255.51.6
ip address virtual source-nat vrf VRF52 address 10.255.52.6
ip address virtual source-nat vrf VRF53 address 10.255.53.6
ip address virtual source-nat vrf VRF54 address 10.255.54.6
ip address virtual source-nat vrf VRF55 address 10.255.55.6
ip address virtual source-nat vrf VRF66 address 10.255.66.6
ip address virtual source-nat vrf VRF90 address 10.255.90.6
ip address virtual source-nat vrf VRF94 address 10.255.94.6
ip address virtual source-nat vrf VRF95 address 10.255.95.6
ip address virtual source-nat vrf VRF96 address 10.255.96.6
ip address virtual source-nat vrf VRF97 address 10.255.97.6
ip address virtual source-nat vrf VRF98 address 10.255.98.6
ip address virtual source-nat vrf VRF99 address 10.255.99.6
ip address virtual source-nat vrf VRF226 address 10.255.226.6
ip address virtual source-nat vrf VRF227 address 10.255.227.6
ip address virtual source-nat vrf VRF234 address 10.255.234.6
ip address virtual source-nat vrf VRF261 address 10.255.239.6
```
