# FABRIC

## Table of Contents

- [Fabric Switches and Management IP](#fabric-switches-and-management-ip)
  - [Fabric Switches with inband Management IP](#fabric-switches-with-inband-management-ip)
- [Fabric Topology](#fabric-topology)
- [Fabric IP Allocation](#fabric-ip-allocation)
  - [Fabric Point-To-Point Links](#fabric-point-to-point-links)
  - [Point-To-Point Links Node Allocation](#point-to-point-links-node-allocation)
  - [Loopback Interfaces (BGP EVPN Peering)](#loopback-interfaces-bgp-evpn-peering)
  - [Loopback0 Interfaces Node Allocation](#loopback0-interfaces-node-allocation)
  - [VTEP Loopback VXLAN Tunnel Source Interfaces (VTEPs Only)](#vtep-loopback-vxlan-tunnel-source-interfaces-vteps-only)
  - [VTEP Loopback Node allocation](#vtep-loopback-node-allocation)

## Fabric Switches and Management IP

| POD | Type | Node | Management IP | Platform | Provisioned in CloudVision | Serial Number |
| --- | ---- | ---- | ------------- | -------- | -------------------------- | ------------- |
| FABRIC | l3leaf | dc1-leaf1a | 192.168.100.7/24 | vEOS-lab | Provisioned | - |
| FABRIC | l3leaf | dc1-leaf1b | 192.168.100.8/24 | vEOS-lab | Provisioned | - |
| FABRIC | l3leaf | dc1-leaf2a | 192.168.100.9/24 | vEOS-lab | Provisioned | - |
| FABRIC | l3leaf | dc1-leaf2b | 192.168.100.10/24 | vEOS-lab | Provisioned | - |
| FABRIC | spine | dc1-spine1 | 192.168.100.5/24 | vEOS | Provisioned | - |
| FABRIC | spine | dc1-spine2 | 192.168.100.6/24 | vEOS | Provisioned | - |

> Provision status is based on Ansible inventory declaration and do not represent real status from CloudVision.

### Fabric Switches with inband Management IP

| POD | Type | Node | Management IP | Inband Interface |
| --- | ---- | ---- | ------------- | ---------------- |

## Fabric Topology

| Type | Node | Node Interface | Peer Type | Peer Node | Peer Interface |
| ---- | ---- | -------------- | --------- | --------- | -------------- |
| l3leaf | dc1-leaf1a | Ethernet1 | spine | dc1-spine1 | Ethernet1 |
| l3leaf | dc1-leaf1a | Ethernet2 | spine | dc1-spine1 | Ethernet2 |
| l3leaf | dc1-leaf1a | Ethernet3 | spine | dc1-spine2 | Ethernet1 |
| l3leaf | dc1-leaf1a | Ethernet4 | spine | dc1-spine2 | Ethernet2 |
| l3leaf | dc1-leaf1b | Ethernet1 | spine | dc1-spine1 | Ethernet3 |
| l3leaf | dc1-leaf1b | Ethernet2 | spine | dc1-spine1 | Ethernet4 |
| l3leaf | dc1-leaf1b | Ethernet3 | spine | dc1-spine2 | Ethernet3 |
| l3leaf | dc1-leaf1b | Ethernet4 | spine | dc1-spine2 | Ethernet4 |
| l3leaf | dc1-leaf2a | Ethernet1 | spine | dc1-spine1 | Ethernet5 |
| l3leaf | dc1-leaf2a | Ethernet2 | spine | dc1-spine1 | Ethernet6 |
| l3leaf | dc1-leaf2a | Ethernet3 | spine | dc1-spine2 | Ethernet5 |
| l3leaf | dc1-leaf2a | Ethernet4 | spine | dc1-spine2 | Ethernet6 |
| l3leaf | dc1-leaf2b | Ethernet1 | spine | dc1-spine1 | Ethernet7 |
| l3leaf | dc1-leaf2b | Ethernet2 | spine | dc1-spine1 | Ethernet8 |
| l3leaf | dc1-leaf2b | Ethernet3 | spine | dc1-spine2 | Ethernet7 |
| l3leaf | dc1-leaf2b | Ethernet4 | spine | dc1-spine2 | Ethernet8 |

## Fabric IP Allocation

### Fabric Point-To-Point Links

| Uplink IPv4 Pool | Available Addresses | Assigned addresses | Assigned Address % |
| ---------------- | ------------------- | ------------------ | ------------------ |
| 10.255.255.0/26 | 64 | 32 | 50.0 % |

### Point-To-Point Links Node Allocation

| Node | Node Interface | Node IP Address | Peer Node | Peer Interface | Peer IP Address |
| ---- | -------------- | --------------- | --------- | -------------- | --------------- |
| dc1-leaf1a | Ethernet1 | 10.255.255.1/31 | dc1-spine1 | Ethernet1 | 10.255.255.0/31 |
| dc1-leaf1a | Ethernet2 | 10.255.255.3/31 | dc1-spine1 | Ethernet2 | 10.255.255.2/31 |
| dc1-leaf1a | Ethernet3 | 10.255.255.5/31 | dc1-spine2 | Ethernet1 | 10.255.255.4/31 |
| dc1-leaf1a | Ethernet4 | 10.255.255.7/31 | dc1-spine2 | Ethernet2 | 10.255.255.6/31 |
| dc1-leaf1b | Ethernet1 | 10.255.255.17/31 | dc1-spine1 | Ethernet3 | 10.255.255.16/31 |
| dc1-leaf1b | Ethernet2 | 10.255.255.19/31 | dc1-spine1 | Ethernet4 | 10.255.255.18/31 |
| dc1-leaf1b | Ethernet3 | 10.255.255.21/31 | dc1-spine2 | Ethernet3 | 10.255.255.20/31 |
| dc1-leaf1b | Ethernet4 | 10.255.255.23/31 | dc1-spine2 | Ethernet4 | 10.255.255.22/31 |
| dc1-leaf2a | Ethernet1 | 10.255.255.33/31 | dc1-spine1 | Ethernet5 | 10.255.255.32/31 |
| dc1-leaf2a | Ethernet2 | 10.255.255.35/31 | dc1-spine1 | Ethernet6 | 10.255.255.34/31 |
| dc1-leaf2a | Ethernet3 | 10.255.255.37/31 | dc1-spine2 | Ethernet5 | 10.255.255.36/31 |
| dc1-leaf2a | Ethernet4 | 10.255.255.39/31 | dc1-spine2 | Ethernet6 | 10.255.255.38/31 |
| dc1-leaf2b | Ethernet1 | 10.255.255.49/31 | dc1-spine1 | Ethernet7 | 10.255.255.48/31 |
| dc1-leaf2b | Ethernet2 | 10.255.255.51/31 | dc1-spine1 | Ethernet8 | 10.255.255.50/31 |
| dc1-leaf2b | Ethernet3 | 10.255.255.53/31 | dc1-spine2 | Ethernet7 | 10.255.255.52/31 |
| dc1-leaf2b | Ethernet4 | 10.255.255.55/31 | dc1-spine2 | Ethernet8 | 10.255.255.54/31 |

### Loopback Interfaces (BGP EVPN Peering)

| Loopback Pool | Available Addresses | Assigned addresses | Assigned Address % |
| ------------- | ------------------- | ------------------ | ------------------ |
| 10.255.0.0/27 | 32 | 6 | 18.75 % |

### Loopback0 Interfaces Node Allocation

| POD | Node | Loopback0 |
| --- | ---- | --------- |
| FABRIC | dc1-leaf1a | 10.255.0.3/32 |
| FABRIC | dc1-leaf1b | 10.255.0.4/32 |
| FABRIC | dc1-leaf2a | 10.255.0.5/32 |
| FABRIC | dc1-leaf2b | 10.255.0.6/32 |
| FABRIC | dc1-spine1 | 10.255.0.1/32 |
| FABRIC | dc1-spine2 | 10.255.0.2/32 |

### VTEP Loopback VXLAN Tunnel Source Interfaces (VTEPs Only)

| VTEP Loopback Pool | Available Addresses | Assigned addresses | Assigned Address % |
| ------------------ | ------------------- | ------------------ | ------------------ |
| 10.255.1.0/27 | 32 | 4 | 12.5 % |

### VTEP Loopback Node allocation

| POD | Node | Loopback1 |
| --- | ---- | --------- |
| FABRIC | dc1-leaf1a | 10.255.1.3/32 |
| FABRIC | dc1-leaf1b | 10.255.1.4/32 |
| FABRIC | dc1-leaf2a | 10.255.1.5/32 |
| FABRIC | dc1-leaf2b | 10.255.1.6/32 |
