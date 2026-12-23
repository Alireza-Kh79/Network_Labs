# IPsec Site-to-Site VPN Lab (Cisco Packet Tracer)



This document describes an IPsec site-to-site VPN scenario built in Cisco Packet Tracer. Two Cisco 2911 routers connect a branch PC to a server in a remote private network across a simulated ISP, using fiber links and an IKEv1 crypto map.



**Environment:**

- Platform: Cisco Packet Tracer

- Routers: 3 x Cisco 2911 (Router-A, ISP, Router-B)

- Fiber modules: `HWIC-1GE-SFP` with `GLC-LH-SMD`

- End devices: PC (branch side), Server (remote side)

- Observer: Packet Tracer Sniffer on the link between Router-A and the ISP



---



## 1. Goal



- Protect traffic between two private networks over an untrusted network with IPsec.

- Configure IKE phase 1, IPsec phase 2, interesting traffic (ACL) and a crypto map on Cisco IOS.

- Use fiber links between the routers.

- Observe which traffic is protected and which is not.



---



## 2. Topology and Addressing



![Topology](pics/01-topology.png)



| Device | LAN interface | WAN interface(s) |

|---|---|---|

| Router-A | G0/0: 192.168.10.1/24 | G0/3/0: 10.0.1.1/30 |

| ISP | - | G0/2/0: 10.0.1.2/30, G0/3/0: 10.0.2.1/30 |

| Router-B | G0/0: 192.168.20.1/24 | G0/3/0: 10.0.2.2/30 |

| PC | 192.168.10.10/24 | Gateway: 192.168.10.1 |

| Server | 192.168.20.20/24 | Gateway: 192.168.20.1 |



The WAN links use `/30` subnets, so each link has only two usable addresses. The ISP router has no routes to the private networks and no IPsec configuration.



---



## 3. Implementation



### 3.1 Interfaces and Routing



Addresses were assigned to all router interfaces, and Router-A and Router-B use a default route towards the ISP.



![Router-A interfaces](pics/02-router-a-interfaces.png)

![Router-B interfaces](pics/03-router-b-interfaces.png)

![ISP interfaces](pics/04-isp-interfaces.png)



### 3.2 IPsec Configuration



The `securityk9` technology package was activated on both edge routers to enable the crypto features.



| Item | Value |

|---|---|

| Phase 1 (ISAKMP) | AES-256, SHA-1, pre-shared key, DH group 5 |

| Phase 2 (transform set) | ESP AES-256, ESP SHA-HMAC, tunnel mode |

| Interesting traffic | ACL 100: `192.168.10.0/24` <-> `192.168.20.0/24` |

| Crypto map | Applied on the WAN interface of each edge router |



![Router-A config](pics/05-router-a-config.png)

![Router-B config](pics/06-router-b-config.png)



### 3.3 Tunnel Verification



The ISAKMP SA is in `QM_IDLE` state and the IPsec SA counters increase with traffic.



![ISAKMP SA](pics/07-isakmp-sa.png)

![IPsec SA](pics/08-ipsec-sa.png)



### 3.4 Connectivity and Traffic Observation



The PC reaches the server through the tunnel.



![PC to server ping](pics/09-pc-to-server-ping.png)



A ping from Router-A to Router-B's WAN address does not match ACL 100, so it is sent as plain ICMP.



![Unprotected ICMP](pics/10-sniffer-icmp.png)



Traffic from the PC to the server matches ACL 100 and is carried as ESP (IP protocol `0x32`).



![ESP packet](pics/11-sniffer-ipsec.png)



**Note:** Packet Tracer is a simulator and may still display the inner IP header. On a real network, an observer cannot read the inner packet.



---



## 4. Key Learnings and Security Notes



- IPsec only protects traffic selected by the ACL. Other traffic leaves the router unprotected.

- The ACLs on both peers must mirror each other.

- The ISP only needs to route between the public-facing addresses.

- The pre-shared key in this lab is deliberately simple. In a real environment use a long random key or certificates.

- SHA-1 and DH group 5 were used within the limits of the lab. In production use SHA-256 or higher and DH group 14 or higher, preferably with IKEv2.

- CDP was visible on the WAN link. Disable it on interfaces facing untrusted networks (`no cdp enable`).
