### 🎯 Objectives

*   Configure multi-area OSPF with backbone Area 0 and standard areas
    
*   Understand the role of Area Border Routers (ABRs)
    
*   Verify inter-area routes (O IA) in the routing table
    

### 🖧 Topology

R1 in Area 1 connects to R2 (ABR) via S0/0/0-S0/0/0 (10.0.12.0/30); R2 connects to R3 (ABR) via G0/0-G0/0 in Area 0 (10.0.23.0/24); R3 connects to R4 in Area 2 via S0/0/0-S0/0/0 (10.0.34.0/30); R1 LAN: 172.16.1.0/24 on G0/0; R4 LAN: 172.16.4.0/24 on G0/0

### 📝 Tasks

1.  Configure IP addressing on all interfaces including serial links (clock rate 128000 on DCE)
    
2.  Configure R1 with OSPF: advertise 172.16.1.0/24 and 10.0.12.0/30 into Area 1
    
3.  Configure R2 as ABR: 10.0.12.0/30 in Area 1, 10.0.23.0/24 in Area 0
    
4.  Configure R3 as ABR: 10.0.23.0/24 in Area 0, 10.0.34.0/30 in Area 2
    
5.  Configure R4 with OSPF: advertise 172.16.4.0/24 and 10.0.34.0/30 into Area 2
    
6.  Set appropriate router-IDs on all routers
    
7.  Verify ABR status and inter-area route propagation
