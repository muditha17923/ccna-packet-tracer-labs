### 🎯 Objectives

*   Configure a centralized DHCP server serving multiple remote subnets
    
*   Implement DHCP relay using ip helper-address on router subinterfaces
    
*   Understand how DHCP relay converts broadcasts to unicasts
    
*   Verify proper address assignment across VLANs
    

### 🖧 Topology

DHCP-Server (10.0.0.10/24) -- R1 (G0/0: 10.0.0.1/24) -- (G0/1 trunk) -- SW1; VLAN10 subnet: 192.168.10.0/24; VLAN20 subnet: 192.168.20.0/24; PC1 in VLAN10, PC2 in VLAN20

### 📝 Tasks

1.  Configure R1 G0/0 with IP 10.0.0.1/24 connecting to the DHCP server network
    
2.  Configure R1 G0/1 as a trunk with subinterfaces for VLAN10 and VLAN20
    
3.  Configure G0/1.10 with IP 192.168.10.1/24 (VLAN 10) and G0/1.20 with IP 192.168.20.1/24 (VLAN 20)
    
4.  On the DHCP server router, create pools for both 192.168.10.0/24 and 192.168.20.0/24
    
5.  Configure ip helper-address 10.0.0.10 on both subinterfaces of R1
    
6.  Configure SW1 with VLANs 10 and 20, trunk to R1, and access ports for PCs
    
7.  Test DHCP by requesting addresses from PC1 and PC2
