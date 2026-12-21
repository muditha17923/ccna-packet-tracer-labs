### 🎯 Objectives

*   Use CDP and LLDP to discover and document network topology
    
*   Implement security best practices by disabling discovery on edge interfaces
    
*   Integrate DHCP, NAT, NTP, and DNS services in an enterprise scenario
    
*   Configure DNS name resolution on network devices
    

### 🖧 Topology

ISP (203.0.113.2) -- R1-Edge (G0/0: 203.0.113.1/30 outside, G0/1: 10.0.0.1/24) -- SW-Core (VLAN1: 10.0.0.2) -- SW-Access1, SW-Access2; DNS-Server: 10.0.0.53; NTP via R1; Internal LAN: 10.0.0.0/24

### 📝 Tasks

1.  Configure R1 interfaces: G0/0=203.0.113.1/30 (ISP), G0/1=10.0.0.1/24 (internal)
    
2.  Enable CDP globally on R1 and all switches; disable CDP on R1's G0/0 (external-facing)
    
3.  Enable LLDP globally on all switches for multi-vendor support
    
4.  Configure R1 as NTP master stratum 3; configure switches as NTP clients to R1
    
5.  Configure DNS lookup on R1 with name-server 10.0.0.53 and domain ccna-lab.com
    
6.  Configure R1 as DHCP server for 10.0.0.0/24 excluding .1-.20, including DNS option
    
7.  Configure PAT on R1 for internal network using G0/0 for overload
    
8.  Document the topology using CDP neighbor discovery commands
