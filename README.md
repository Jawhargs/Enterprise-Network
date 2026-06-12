# Enterprise Network - Cisco Packet Tracer

## Overview

This project simulates a small enterprise network using Cisco Packet Tracer.

The goal of this lab is to demonstrate practical networking skills including VLAN configuration, inter-VLAN routing, DHCP, IPv6 addressing, and network security.

## Features

-Segmentation par VLAN
-Routage inter-VLAN
-Haute disponibilité avec HSRP
-Agrégation de liens (EtherChannel LACP)
-Zone DMZ
-Services réseau centralisés
-Réseau Wi-Fi
-Téléphonie IP
-Contrôle d'accès et administration
## Network Topology
<img width="1083" height="687" alt="image" src="https://github.com/user-attachments/assets/911ca03c-6496-4322-bf40-5b3674d30b4c" />


## VLAN Design

| VLAN    | Description               | Réseau         |
| ------- | ------------------------- | -------------  |
| VLAN 10 | LAN                       | 192.168.0.0/25 |
| VLAN 20 | WLAN                      | 10.10.0.0/24   |
| VLAN 30 | VoIP                      | 172.16.0.0/26  |
## Technologies Used
-Switching :
VLAN
Trunk 802.1Q
EtherChannel (LACP)
Spanning Tree Protocol (STP)
-Routing :
OSPF
-Haute Disponibilité :
HSRP (Hot Standby Router Protocol)
-Services Réseau :
DHCP
-Sécurité :
Pare-feu ASA
DMZ
Segmentation réeau
-Communication :
VoIP
Wi-Fi
Réseau IoT
## Learning Objectives

This lab was created to practice:

- Network segmentation
- Address management
- Routing 
- Addresses deployment
- Basic network security

## Files Included

- enterprise_network_lab.pkt
- topology.png
- README.md

## Author

Jawhar Gasmi

## License

See LICENSE file for details.
