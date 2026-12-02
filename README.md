# Network-traffic-capture-and-analysis-with-Wireshark
## AIM:
To capture and analyze network traffic using Wireshark in order to observe protocols, packets, and potential anomalies.
## Requirements:
- **Hardware:**
    - Computer with internet access
    - Network adapter (Ethernet/Wi-Fi)
- **Software:**
    - Wireshark (latest stable version)
    - Sample PCAP files (optional for offline analysis)
## Architecture:
```mermaid
flowchart TD
    A[Network Interface Card] --> B[Wireshark Packet Capture Engine]
    B --> C[Packet Decoder & Protocol Analyzer]
    C --> D[Packet Display & Filtering Interface]
    D --> E[Investigator Analyzes Network Data]
    E --> F[Findings: IPs, Ports, Protocols, Anomalies]
```
## DESIGN STEPS:
### Step 1:
Install Wireshark on the system.

### Step 2:
Launch Wireshark and select the network interface (Ethernet/Wi-Fi).

### Step 3:
Start the capture, apply filters (like http, tcp, ip.addr == x.x.x.x) to analyze specific traffic, and stop the capture after observing relevant data.
### Step 4:
**Analyze traffic to identify:**
  - Source & Destination IP addresses
  - Protocols (HTTP, DNS, TCP, UDP, etc.)
  - Suspicious activities (e.g., unusual ports, repeated requests).
## PROGRAM:
Wireshark Packet Capture and Filter Usage

## OUTPUT:
Captured Packets with Protocol Analysis and Detailed Packet Info
<img width="1909" height="1021" alt="image" src="https://github.com/user-attachments/assets/15b0d0ef-447f-48fc-82fe-1600c7f0af6a" />
<img width="954" height="1020" alt="image" src="https://github.com/user-attachments/assets/ce25779c-01ad-4618-89d8-0184ad1ae012" />
<img width="954" height="1020" alt="image" src="https://github.com/user-attachments/assets/fa5bb8cf-6d9a-4950-8210-18d74322d968" />
<img width="954" height="1020" alt="image" src="https://github.com/user-attachments/assets/d34204ec-c7d4-453b-a8f1-24ad0b31baec" />
<img width="954" height="1020" alt="image" src="https://github.com/user-attachments/assets/98460ba7-2cd4-4469-9fc2-401925fa0d77" />
<img width="1919" height="744" alt="image" src="https://github.com/user-attachments/assets/f016ac62-8470-42c9-953f-c427294f64df" />
<img width="973" height="473" alt="image" src="https://github.com/user-attachments/assets/962c692c-4084-4747-9b97-f5664149588c" />
<img width="1919" height="708" alt="image" src="https://github.com/user-attachments/assets/1b040ae0-7e0a-4b02-b5ec-b33250612f1f" />
<img width="1919" height="696" alt="image" src="https://github.com/user-attachments/assets/ab616689-1632-47df-9648-82bd51deea02" />
<img width="1919" height="782" alt="image" src="https://github.com/user-attachments/assets/2dfa9005-ad62-447d-a72b-dd9023cb0a66" />
<img width="1919" height="1022" alt="image" src="https://github.com/user-attachments/assets/8f871ad4-d7f3-422f-bce1-b50f8d402987" />

## RESULT:
Network traffic was successfully captured and analyzed using Wireshark.
