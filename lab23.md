### 🎯 Objectives

*   Configure static NAT to expose an internal server with a public IP
    
*   Implement PAT (overload) for internal hosts to share a single public IP
    
*   Correctly designate NAT inside and outside interfaces
    
*   Verify and troubleshoot NAT translations
    

### 🖧 Topology

ISP-Cloud (209.165.200.226) -- R1 (G0/0: 209.165.200.225/30 outside, G0/1: 192.168.1.1/24 inside) -- SW1 -- Web-Server (192.168.1.100), PC1 (DHCP), PC2 (DHCP)

### 📝 Tasks

1.  Configure R1 G0/0 with public IP 209.165.200.225/30 and mark as NAT outside
    
2.  Configure R1 G0/1 with private IP 192.168.1.1/24 and mark as NAT inside
    
3.  Configure static NAT mapping internal Web-Server 192.168.1.100 to public 209.165.200.230
    
4.  Create standard ACL 1 permitting the 192.168.1.0/24 network
    
5.  Configure PAT using ACL 1 overloading on interface G0/0
    
6.  Add a default route pointing to ISP next-hop 209.165.200.226
    
7.  From PC1 and PC2, generate traffic to external destinations
    
8.  Verify both static and dynamic NAT translations are created
