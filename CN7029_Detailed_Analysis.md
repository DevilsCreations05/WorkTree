# CN7029 Coursework Part A - Detailed Analysis Guide

## Assignment Information
| Field | Details |
|-------|---------|
| Module Code | CN7029 |
| Module Title | Computer Architecture and Networks |
| Assignment Title | Design and Simulation of Network using Cisco Packet Tracer |
| Weighting | 25% of module grade |
| Handout Date | 24th October 2025 |
| **Submission Deadline** | **12th December 2025** |
| Submission Method | Turnitin via Moodle (2 separate uploads) |

---

## Learning Outcomes Assessed

| LO# | Category | Description |
|-----|----------|-------------|
| 2 | Knowledge | Explain main features of Internet protocols and significance of network models (TCP/IP) |
| 4 | Thinking Skills | Critically distinguish between switching, multiple access, and transmission techniques |
| 5 | Practical Skills | Write scripts for network configuration |
| 6 | General Skills | Conduct critical review of current research in networks |

---

# PHASE 1: IP ADDRESS CALCULATION

## Step 1.1: Understanding the Algorithm

Your student number format: **uXXXXXXX** (where X are digits)

### Detailed Algorithm Breakdown:

```
Student Number: u [1][2][3] [4][5] [6][7]
                  ─────── ───── ─────
                  Octet 1  Oct2  Oct3
```

### First Octet (Positions 1-2-3):
```
Rule 1: IF digits[1-3] < 223 → Use digits[1-3] as first octet
Rule 2: IF digits[1-3] ≥ 223 → Use 191 as first octet

Example A: Student u1234567 → First 3 digits = 123 < 223 → Octet 1 = 123
Example B: Student u2561234 → First 3 digits = 256 > 223 → Octet 1 = 191
Example C: Student u2231234 → First 3 digits = 223 = 223 → Octet 1 = 191
```

### Second Octet (Positions 4-5):
```
Rule 1: Take digits 4 and 5
Rule 2: IF both are "00" → Replace with "11"
Rule 3: IF only digit 4 is "0" → Ignore digit 4, use only digit 5

Example A: Student u123 45 67 → Digits 4-5 = "45" → Octet 2 = 45
Example B: Student u123 00 67 → Digits 4-5 = "00" → Octet 2 = 11
Example C: Student u123 05 67 → Digit 4 = "0" → Ignore it → Octet 2 = 5
Example D: Student u123 50 67 → Digits 4-5 = "50" → Octet 2 = 50
```

### Third Octet (Positions 6-7):
```
Rule 1: Take digits 6 and 7
Rule 2: IF both are "00" → Replace with "11"
Rule 3: IF only digit 6 is "0" → Ignore digit 6, use only digit 7

Example A: Student u12345 67 → Digits 6-7 = "67" → Octet 3 = 67
Example B: Student u12345 00 → Digits 6-7 = "00" → Octet 3 = 11
Example C: Student u12345 08 → Digit 6 = "0" → Ignore it → Octet 3 = 8
```

### Fourth Octet:
```
Always = 0
```

### Subnet Mask:
```
Always = /25
/25 in dotted decimal = 255.255.255.128
```

## Step 1.2: Complete IP Calculation Examples

### Example 1: Student u1234567
```
Position:        1  2  3  4  5  6  7
Digits:          1  2  3  4  5  6  7

Octet 1: 123 (123 < 223, use as-is)
Octet 2: 45 (neither is 0, use as-is)
Octet 3: 67 (neither is 0, use as-is)
Octet 4: 0

Result: 123.45.67.0/25
```

### Example 2: Student u2560089
```
Position:        1  2  3  4  5  6  7
Digits:          2  5  6  0  0  8  9

Octet 1: 256 > 223 → Use 191
Octet 2: 00 → Replace with 11
Octet 3: 89 (use as-is)
Octet 4: 0

Result: 191.11.89.0/25
```

### Example 3: Student u1890501
```
Position:        1  2  3  4  5  6  7
Digits:          1  8  9  0  5  0  1

Octet 1: 189 < 223 → Use 189
Octet 2: 05 → Digit 4 is 0, ignore it → Use 5
Octet 3: 01 → Digit 6 is 0, ignore it → Use 1
Octet 4: 0

Result: 189.5.1.0/25
```

## Step 1.3: Verify IP is NOT Private or Reserved

### Private IP Ranges (CANNOT USE):
| Class | Range | CIDR |
|-------|-------|------|
| A | 10.0.0.0 - 10.255.255.255 | 10.0.0.0/8 |
| B | 172.16.0.0 - 172.31.255.255 | 172.16.0.0/12 |
| C | 192.168.0.0 - 192.168.255.255 | 192.168.0.0/16 |

### Reserved Ranges (CANNOT USE):
| Range | Purpose |
|-------|---------|
| 0.0.0.0/8 | Current network |
| 127.0.0.0/8 | Loopback |
| 169.254.0.0/16 | Link-local |
| 224.0.0.0/4 | Multicast |
| 240.0.0.0/4 | Reserved for future use |
| 255.255.255.255 | Broadcast |

### Validation Check:
```
Your IP: XXX.XX.XX.0/25

Check 1: First octet NOT 10? ✓/✗
Check 2: First octet NOT 127? ✓/✗
Check 3: NOT in range 172.16-31.X.X? ✓/✗
Check 4: NOT 192.168.X.X? ✓/✗
Check 5: First octet NOT 224-255? ✓/✗

If all checks pass → IP is valid for use
```

---

# PHASE 2: SUBNETTING CALCULATIONS

## Step 2.1: Understanding /25 Network

### /25 Network Properties:
```
CIDR Notation: /25
Subnet Mask (Binary):  11111111.11111111.11111111.10000000
Subnet Mask (Decimal): 255.255.255.128

Total bits for network: 25
Total bits for hosts: 32 - 25 = 7

Total addresses: 2^7 = 128 addresses
Usable hosts: 128 - 2 = 126 hosts (minus network & broadcast)
```

## Step 2.2: Dividing /25 into Three Subnets

You need 3 subnets for:
- Subnet A (Wireless): 1 AP + 3 Laptops = 4 devices minimum
- Subnet B (Wired): 1 Server + 3 Computers = 4 devices minimum
- Subnet C (Wired): 1 Server + 4 Computers = 5 devices minimum

### Subnet Division Strategy:

**Option 1: Equal Division (Recommended for simplicity)**
Divide /25 into smaller equal subnets:
- /25 → 2 x /26 (64 addresses each)
- /26 → 2 x /27 (32 addresses each)

**Resulting in:**
- Subnet A: /27 (32 addresses, 30 usable)
- Subnet B: /27 (32 addresses, 30 usable)
- Subnet C: /27 (32 addresses, 30 usable)
- Remaining: /27 (for router interconnections)

**Option 2: Variable Length Subnet Masking (VLSM)**
Allocate based on actual need:
- Subnet C needs 5+ hosts → /29 minimum (6 usable) but use /27 for growth
- Subnet B needs 4+ hosts → /29 minimum (6 usable) but use /27 for growth
- Subnet A needs 4+ hosts → /29 minimum (6 usable) but use /27 for growth

## Step 2.3: Detailed Subnet Calculation Example

**Assume Base IP: 123.45.67.0/25**

### Binary Breakdown:
```
Network: 123.45.67.0
Binary:  01111011.00101101.01000011.00000000

/25 means first 25 bits are network portion:
01111011.00101101.01000011.0|0000000
                            ↑
                     Network|Host boundary

Range: 123.45.67.0 to 123.45.67.127 (128 addresses)
```

### Dividing into /27 Subnets:

**/27 Subnet Properties:**
```
Mask: 255.255.255.224
Host bits: 5
Addresses per subnet: 2^5 = 32
Usable hosts: 30
```

### Subnet A (Wireless) - First /27:
```
Network Address:    123.45.67.0
Subnet Mask:        255.255.255.224 (/27)
First Host:         123.45.67.1
Last Host:          123.45.67.30
Broadcast:          123.45.67.31
Usable Range:       123.45.67.1 - 123.45.67.30
```

### Subnet B (Wired) - Second /27:
```
Network Address:    123.45.67.32
Subnet Mask:        255.255.255.224 (/27)
First Host:         123.45.67.33
Last Host:          123.45.67.62
Broadcast:          123.45.67.63
Usable Range:       123.45.67.33 - 123.45.67.62
```

### Subnet C (Wired) - Third /27:
```
Network Address:    123.45.67.64
Subnet Mask:        255.255.255.224 (/27)
First Host:         123.45.67.65
Last Host:          123.45.67.94
Broadcast:          123.45.67.95
Usable Range:       123.45.67.65 - 123.45.67.94
```

### Router Interconnection - Fourth /27 (or further subdivide):
```
Network Address:    123.45.67.96
Subnet Mask:        255.255.255.224 (/27)
First Host:         123.45.67.97
Last Host:          123.45.67.126
Broadcast:          123.45.67.127
```

## Step 2.4: Complete Table 2

| Subnet | Network Address | Mask | First Host | Last Host | Broadcast | Bit Mask |
|--------|-----------------|------|------------|-----------|-----------|----------|
| A (Wireless) | 123.45.67.0 | /27 | 123.45.67.1 | 123.45.67.30 | 123.45.67.31 | 255.255.255.224 |
| B (Wired) | 123.45.67.32 | /27 | 123.45.67.33 | 123.45.67.62 | 123.45.67.63 | 255.255.255.224 |
| C (Wired) | 123.45.67.64 | /27 | 123.45.67.65 | 123.45.67.94 | 123.45.67.95 | 255.255.255.224 |

---

# PHASE 3: NETWORK TOPOLOGY DESIGN

## Step 3.1: Required Network Devices

### Complete Device List:

| Device Type | Model Suggestion | Quantity | Purpose |
|-------------|------------------|----------|---------|
| Router | Cisco 1941 or 2911 | 2-3 | Inter-subnet routing, RIP |
| Switch | Cisco 2960 | 2-3 | Layer 2 connectivity |
| Wireless Access Point | Cisco AP or Linksys | 1 | Wireless connectivity |
| Server | Generic Server | 2 | Subnet B and C |
| Desktop PC | Generic PC | 7 | 3 in Subnet B, 4 in Subnet C |
| Laptop | Generic Laptop | 3 | Wireless devices in Subnet A |

### Alternative: Wireless Router
- Use Cisco 1941 with HWIC-AP-AG-B module
- Or use dedicated Linksys WRT300N

## Step 3.2: Network Topology Diagram

```
                            INTERNET/WAN (optional)
                                   │
                                   │
                         ┌─────────┴─────────┐
                         │   Main Router     │
                         │   (Router0)       │
                         │   RIP Enabled     │
                         └────┬────────┬─────┘
                              │        │
           ┌──────────────────┘        └──────────────────┐
           │                                              │
    ┌──────┴──────┐                              ┌───────┴──────┐
    │  Router1    │                              │   Router2    │
    │  (Wireless) │                              │   (Wired)    │
    └──────┬──────┘                              └───────┬──────┘
           │                                             │
    ┌──────┴──────┐                              ┌───────┴───────┐
    │   Switch1   │                              │    Switch2    │
    └──────┬──────┘                              └───────┬───────┘
           │                                             │
    ┌──────┴──────┐                          ┌───────────┼───────────┐
    │     AP      │                          │           │           │
    └──────┬──────┘                     ┌────┴────┐ ┌────┴────┐ ┌────┴────┐
           │                           │ Server1 │ │  PC1    │ │  PC2    │
    ┌──────┴──────┐                    │(Subnet B)│ │(Subnet B)│ │(Subnet B)│
    │   WIRELESS  │                    └─────────┘ └─────────┘ └─────────┘
    │  (Subnet A) │                                      │
    └─────────────┘                              ┌───────┴───────┐
      │    │    │                                │    Switch3    │
   Lap1  Lap2  Lap3                              └───────┬───────┘
                                                         │
                                          ┌──────────────┼──────────────┐
                                          │              │              │
                                    ┌─────┴─────┐ ┌──────┴─────┐ ┌──────┴─────┐
                                    │  Server2  │ │   PC3-6    │ │            │
                                    │(Subnet C) │ │ (Subnet C) │ │            │
                                    └───────────┘ └────────────┘ └────────────┘
```

## Step 3.3: Cable Types (Table 3)

| # | Connection Point | Cable Type | Reason |
|---|-----------------|------------|--------|
| 1 | Router ↔ Switch | **Straight-through (Copper)** | Different device types |
| 2 | Router ↔ Router | **Crossover (Copper)** or **Serial DCE/DTE** | Same device types; Serial for WAN simulation |
| 3 | Switch ↔ Access Point | **Straight-through (Copper)** | Different device types |
| 4 | Switch ↔ Computer | **Straight-through (Copper)** | Different device types |
| 5 | Switch ↔ Server | **Straight-through (Copper)** | Different device types |
| 6 | Wireless Device ↔ AP | **Wireless (Radio/WiFi)** | Wireless medium (802.11) |

### Cable Color Coding in Packet Tracer:
- **Black solid line** = Console cable
- **Black dotted line** = Serial connection
- **Blue solid line** = Straight-through Ethernet
- **Orange solid line** = Crossover Ethernet
- **Lightning bolt** = Wireless connection

---

# PHASE 4: DEVICE CONFIGURATION

## Step 4.1: Router Configuration

### Basic Router Setup:
```cisco
Router> enable
Router# configure terminal
Router(config)# hostname Router1
Router(config)# enable secret [password]
```

### Interface Configuration (Example for Router connecting to Subnet B):
```cisco
Router(config)# interface GigabitEthernet0/0
Router(config-if)# ip address 123.45.67.33 255.255.255.224
Router(config-if)# description Connection to Subnet B
Router(config-if)# no shutdown
Router(config-if)# exit
```

### RIP Configuration (CRITICAL - Required for marks):
```cisco
Router(config)# router rip
Router(config-router)# version 2
Router(config-router)# network 123.45.67.0
Router(config-router)# no auto-summary
Router(config-router)# exit
```

### Verify RIP:
```cisco
Router# show ip route
Router# show ip rip database
Router# show ip protocols
```

## Step 4.2: Switch Configuration (Basic)

```cisco
Switch> enable
Switch# configure terminal
Switch(config)# hostname Switch1
Switch(config)# enable secret [password]
```

Note: For basic Layer 2 switching, no IP configuration needed on access ports.

## Step 4.3: Wireless Access Point Configuration

### Access Point Settings:
| Setting | Value |
|---------|-------|
| SSID | YourStudentNumber_Network (e.g., u1234567_Network) |
| Security Mode | WPA2-PSK |
| Encryption | AES |
| Passphrase | Minimum 8 characters (e.g., SecurePass123!) |
| Channel | Auto or 1, 6, or 11 |

### In Packet Tracer:
1. Click on Access Point
2. Go to Config tab
3. Select Port 1 (Wireless)
4. Set SSID
5. Set Authentication to WPA2-PSK
6. Enter PSK Pass Phrase
7. Set Encryption Type to AES

## Step 4.4: Wireless Device (Laptop) Configuration

### Physical Setup:
1. Click on Laptop
2. Go to Physical tab
3. Power off laptop (click power button)
4. Remove Ethernet module (drag out)
5. Add Wireless module (WPC300N) - drag from left panel
6. Power on laptop

### Wireless Connection:
1. Go to Desktop tab
2. Click PC Wireless
3. Click Connect tab
4. Select your SSID
5. Enter WPA2-PSK passphrase
6. Click Connect

### IP Configuration (Static or DHCP):
**Static:**
1. Go to Desktop tab
2. Click IP Configuration
3. Select Static
4. Enter IP, Subnet Mask, Default Gateway

**DHCP (if configured on router):**
1. Go to Desktop tab
2. Click IP Configuration
3. Select DHCP
4. Wait for IP assignment

## Step 4.5: PC/Server Configuration

### Desktop > IP Configuration:
| Field | Example Value (Subnet B, Host 1) |
|-------|----------------------------------|
| IP Address | 123.45.67.34 |
| Subnet Mask | 255.255.255.224 |
| Default Gateway | 123.45.67.33 |
| DNS Server | (optional) |

---

# PHASE 5: COMPLETE IP ALLOCATION TABLES

## Table 4(a): Network B (Wired Subnet) - Example

| Device | IP Address | Subnet Mask | Gateway Address |
|--------|------------|-------------|-----------------|
| **Host 1** | 123.45.67.34 | 255.255.255.224 | 123.45.67.33 |
| **Host 2** | 123.45.67.35 | 255.255.255.224 | 123.45.67.33 |
| **Host 3** | 123.45.67.36 | 255.255.255.224 | 123.45.67.33 |
| **Server** | 123.45.67.37 | 255.255.255.224 | 123.45.67.33 |

*Gateway is router interface IP in that subnet*

## Table 4(b): Network A (Wireless Subnet) - Example

| Device | IP Address | Subnet Mask | Gateway | SSID | Security/Passkey |
|--------|------------|-------------|---------|------|------------------|
| **AP** | 123.45.67.2 | 255.255.255.224 | 123.45.67.1 | u1234567_Net | N/A |
| **Laptop 1** | 123.45.67.3 | 255.255.255.224 | 123.45.67.1 | u1234567_Net | SecurePass123! |
| **Laptop 2** | 123.45.67.4 | 255.255.255.224 | 123.45.67.1 | u1234567_Net | SecurePass123! |
| **Laptop 3** | 123.45.67.5 | 255.255.255.224 | 123.45.67.1 | u1234567_Net | SecurePass123! |

## Table 4(c): Network C (Wired Subnet) - Example

| Device | IP Address | Subnet Mask | Gateway Address |
|--------|------------|-------------|-----------------|
| **Host 1** | 123.45.67.66 | 255.255.255.224 | 123.45.67.65 |
| **Host 2** | 123.45.67.67 | 255.255.255.224 | 123.45.67.65 |
| **Host 3** | 123.45.67.68 | 255.255.255.224 | 123.45.67.65 |
| **Host 4** | 123.45.67.69 | 255.255.255.224 | 123.45.67.65 |
| **Server** | 123.45.67.70 | 255.255.255.224 | 123.45.67.65 |

---

# PHASE 6: CONNECTIVITY TESTING

## Step 6.1: Using Ping Command

### From PC Command Prompt:
```
C:\> ping 123.45.67.35

Pinging 123.45.67.35 with 32 bytes of data:

Reply from 123.45.67.35: bytes=32 time<1ms TTL=128
Reply from 123.45.67.35: bytes=32 time<1ms TTL=128
Reply from 123.45.67.35: bytes=32 time<1ms TTL=128
Reply from 123.45.67.35: bytes=32 time<1ms TTL=128

Ping statistics for 123.45.67.35:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

### Successful vs Failed:
- **Success (S):** "Reply from..." messages, 0% loss
- **Failed (F):** "Request timed out" or "Destination host unreachable"

## Step 6.2: Using PDU in Packet Tracer

### Simple PDU (Ping):
1. Click the envelope icon with "+" (Add Simple PDU)
2. Click source device (e.g., PC1)
3. Click destination device (e.g., Server1)
4. Check result in PDU List Window
   - Green checkmark = Successful
   - Red X = Failed

### Viewing PDU Results:
1. Double-click on PDU List Window to enlarge
2. View all PDU test results
3. Screenshot this window for report

## Step 6.3: Complete Connectivity Test Table (Table 5)

| From | To | Target IP Address | Result |
|------|-----|-------------------|--------|
| Host 1 (B) | Host 2 (B) | 123.45.67.35 | S |
| Host 1 (B) | Host 3 (B) | 123.45.67.36 | S |
| Host 1 (B) | Server (B) | 123.45.67.37 | S |
| Host 1 (B) | Gateway (Router) | 123.45.67.33 | S |
| Laptop 1 (A) | Gateway (Router) | 123.45.67.1 | S |
| Laptop 1 (A) | Laptop 2 (A) | 123.45.67.4 | S |
| Laptop 1 (A) | Server (B) | 123.45.67.37 | S |
| Laptop 1 (A) | Host 1 (C) | 123.45.67.66 | S |
| Host 2 (B) | Laptop 2 (A) | 123.45.67.4 | S |
| Host 1 (C) | Server (C) | 123.45.67.70 | S |
| Host 1 (C) | Host 1 (B) | 123.45.67.34 | S |
| Host 1 (C) | Laptop 3 (A) | 123.45.67.5 | S |
| Server (B) | Server (C) | 123.45.67.70 | S |
| ... | ... | ... | ... |

**Test all critical paths across all subnets!**

---

# PHASE 7: SCREENSHOT REQUIREMENTS

## Required Screenshots:

### 1. Network Topology Screenshot
- Full view of Packet Tracer workspace
- All devices visible with labels
- PDU List Window visible (if applicable)

### 2. Ping Test Screenshots (Multiple)
- Maximize Command Prompt window
- Show 2 ping tests per screenshot
- Label each with device name (HOST1, HOST2, etc.)
- Must show full command and results

### 3. PDU List Window Screenshot
- Double-click PDU List Window to enlarge
- Show all PDU tests with results
- Green checkmarks for successful
- Red X for failed (investigate and fix)

### Screenshot Instructions:
1. Maximize the window being captured
2. Press **PrtScr** (Print Screen) key
3. Paste into Word document (Ctrl+V)
4. Add caption/label identifying the test
5. Ensure text is readable (resize if needed)

---

# PHASE 8: REPORT WRITING GUIDE

## Report Structure (2500 words max)

### 1. Title Page
- Assignment title
- Module code and name
- Your student number
- Submission date
- Tutor name

### 2. Table of Contents
- Auto-generated from headings
- Include page numbers

### 3. Introduction (approx. 300 words) [5 marks]
Cover these concepts:
- Computer networks overview
- Wired vs wireless networking
- TCP/IP model significance
- SSID (Service Set Identifier) explanation
- WPA2 security protocol
- Why hybrid networks are important

### 4. Objectives (approx. 150 words) [5 marks]
- State the aims of the coursework
- List specific tasks to be completed
- Expected outcomes

### 5. Design Section (approx. 600 words) [25 marks]
Include:
- **Task 1:** IP address calculation (show working)
- IP verification (not private/reserved)
- **Task 3.1.1 & 3.1.2:** Subnetting calculations
- Complete Table 2
- **Task 4:** Physical topology explanation
- Complete Table 3 (cable types)
- **Task 5:** IP allocation
- Complete Tables 4a, 4b, 4c
- Justify hybrid topology choice
- Explain wireless security (WPA2) choice
- Router configuration approach
- RIP routing explanation

### 6. Simulation (approx. 300 words) [15 marks]
- Step-by-step implementation process
- Device placement in Packet Tracer
- Configuration procedures
- Challenges encountered
- How wireless was configured

### 7. Results & Analysis (approx. 500 words) [20 marks]
- **Task 6:** Complete Table 5
- All connectivity test screenshots
- PDU test results
- Analysis of results
- Explanation of successful connections
- Troubleshooting steps for any failures

### 8. Evaluation (approx. 400 words) [15 marks]
- Reflect on the design process
- Challenges faced
- Successes achieved
- Integration of wired and wireless
- What would you do differently?
- Limitations of the design
- Potential improvements

### 9. Conclusion (approx. 250 words) [10 marks]
- Summary of achievements
- Extent to which aims were met
- Key features of the network design
- Learning outcomes achieved

### 10. References [Part of 5 marks]
- Minimum 8 sources
- At least 3 from last 3 years (2022-2025)
- Harvard referencing format
- Example:
  ```
  Kurose, J.F. and Ross, K.W. (2021) Computer Networking:
  A Top-Down Approach. 8th edn. Pearson.
  ```

### 11. Appendices
- Additional screenshots
- Full configuration scripts
- Extended tables if needed

---

# MARKING CRITERIA BREAKDOWN

| Section | Marks | What Markers Look For |
|---------|-------|----------------------|
| **Introduction** | 5 | Clear explanation of wired/wireless concepts, SSID, WPA2 |
| **Objectives** | 5 | Clear task statements, measurable outcomes |
| **Design** | 25 | Correct IP calculation, proper subnetting, appropriate topology, correct cables, wireless security |
| **Simulation** | 15 | Working Packet Tracer file, correct device configuration |
| **Results & Analysis** | 20 | Complete Table 5, screenshots, analysis of results |
| **Evaluation** | 15 | Critical reflection, challenges/successes discussed |
| **Conclusion** | 10 | Summary of achievements, key design features |
| **Presentation** | 5 | Title page, TOC, figure labels, Harvard references |
| **TOTAL** | **100** | |

---

# RULES & REQUIREMENTS CHECKLIST

## Mandatory Requirements:

| # | Requirement | Check |
|---|-------------|-------|
| 1 | Report max 2500 words (excluding diagrams) | ☐ |
| 2 | All work is original | ☐ |
| 3 | Minimum 8 references | ☐ |
| 4 | At least 3 references from 2022-2025 | ☐ |
| 5 | Proper English grammar | ☐ |
| 6 | All sources cited | ☐ |
| 7 | Full reference list at end | ☐ |
| 8 | Harvard referencing format | ☐ |
| 9 | IP address not private/reserved | ☐ |
| 10 | RIP routing configured | ☐ |
| 11 | WPA2 security on wireless | ☐ |
| 12 | All screenshots included | ☐ |
| 13 | Task numbers bolded in report | ☐ |
| 14 | Host names match between report and .pkt file | ☐ |

## Submission Checklist:

| File | Format | Upload Location |
|------|--------|-----------------|
| Network_uXXXXXXX.pkt | Packet Tracer | "Packet Tracer File" tab |
| Report_uXXXXXXX.doc | Word Document | "Report" tab |

---

# COMMON MISTAKES TO AVOID

1. **Wrong IP calculation** - Double-check the algorithm
2. **Using private IP range** - Verify against reserved ranges
3. **Missing screenshots** - NO MARKS without evidence
4. **Incorrect cable types** - Straight-through vs Crossover
5. **No RIP configuration** - Required for inter-subnet communication
6. **No WPA2 security** - Required on wireless access point
7. **Host names don't match** - Report tables must match Packet Tracer
8. **Exceeding word limit** - Stay under 2500 words
9. **Insufficient references** - Need 8+, with 3+ recent
10. **Not saving .pkt file** - Save after all configurations
11. **Wrong file naming** - Must include your student number
12. **Missing task numbers** - Bold task numbers in report

---

# FINAL SUBMISSION REMINDER

**Deadline: 12th December 2025**

Upload to Moodle Turnitin:
1. ✅ Packet Tracer file → "Packet Tracer File" tab
2. ✅ Word report → "Report" tab

Both files must be submitted before the deadline!
