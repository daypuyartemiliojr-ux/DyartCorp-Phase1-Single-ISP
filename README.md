# DyartCorp - Phase 1: Single ISP Enterprise Network

**Role:** Network Engineer (Designer & Implementer)  
**Tools Used:** PacketSwit.ch (Simulation), AI-Assisted Diagramming (Gemini), Markdown

## Project Overview
Designed and simulated a highly available, multi-vendor enterprise network for a fictional 1,000-user company (DyartCorp). The infrastructure follows the Cisco three-tier architecture (Core, Distribution, Access) with a dedicated Server Farm and Wireless LAN Controller.

## Key Technologies Implemented
*   **Routing:** OSPF (Open Shortest Path First) for dynamic internal routing.
*   **Layer 2:** VLANs, 802.1Q Trunking, Spanning Tree Protocol (STP).
*   **Layer 3:** Inter-VLAN Routing via SVIs (Switched Virtual Interfaces).
*   **Redundancy:** Dual Core routers, Dual Distribution switches, Redundant Server Farm links.
*   **Wireless:** Cisco WLC-1815 and AP-2702 (VLAN 30).
*   **Hybrid Environment:** Cisco (Core/Distribution/Edge) and Huawei (Access Layer) integration.

## Testing & Verification
*   **Wired Connectivity:** PC1 and PC4 successfully pinged the Enterprise Server (0% packet loss).
*   **IoT Connectivity:** IP Camera 1 and IP Camera 2 successfully pinged the Enterprise Server.
*   **Routing:** OSPF is fully converged, sharing routes between the Core and Distribution layers.
*   **Trunking:** All trunks are verified as forwarding VLANs 10, 20, 30, 40, 50, and 99.

## Troubleshooting Notes (Simulator Limitations)
*   **STP/EtherChannel Bug:** The web-based simulator (PacketSwit.ch) blocked the EtherChannel (`Po1`) due to a visual Spanning Tree bug. This was resolved by configuring a single-cable workaround (`Gi1/0/7`) with `spanning-tree portfast trunk`.
*   **Wireless CAPWAP Bug:** The AP-2702 sends CAPWAP Discovery Requests to the WLC-1815, but the simulator's engine fails to establish the tunnel. The configuration follows enterprise standards.
*   **IP Phones/CCTV:** Static IPs were manually assigned as the simulator does not support a full DHCP server or Call Manager.
*   *   **Wireless Bug Visual Proof:** The screenshot `WLC_AP_Bug_Proof.png` shows the AP-2702 sending CAPWAP Discovery Requests (yellow envelopes) to the WLC-1815. The trunk configuration (VLAN 30) is confirmed correct, but the simulator's engine fails to establish the tunnel, preventing wireless clients from associating.

## Project Files
*   **[Topology Diagram](01_Topology_Diagram/DyartCorp_Phase1_Final_Simulation.png)**
*   **[IP Addressing Spreadsheet](02_IP_Addressing/DyartCorp_IP_Subnetting_Final.xlsx)**
*   **[Device Configurations](03_Configurations)**
*   **[Testing Screenshots](04_Testing_Screenshots)**
*   **[View Simulator Live on PacketSwitch.me](https://www.packetswitch.me)** (Download the `1_ISP_FINAL.sgm` file from the `05_Simulator_File` folder, then upload it to the website to view the live lab).
