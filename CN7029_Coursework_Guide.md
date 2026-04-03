# CN7029 Computer Architecture and Networks - Coursework Part A Guide

## Assignment Overview
**Title:** Design and Simulation of Network using Cisco Packet Tracer
**Module Code:** CN7029
**Weighting:** 25%
**Submission Deadline:** 12th December 2025

---

## Step-by-Step Tasks

### STEP 1: Calculate Your Block IP Address

Use your student number (uXXXXXXX) to generate your unique IP address block.

#### Algorithm:

**First Section (Octet 1):**
- Take digits 1-3 of your student number
- If value < 223: use as-is
- If value > 223: use 191 instead

**Second Section (Octet 2):**
- Take digits 4-5 of your student number
- If both are 00: replace with 11
- If only digit 4 is 0: ignore it (use only digit 5)

**Third Section (Octet 3):**
- Take digits 6-7 of your student number
- If both are 00: replace with 11
- If only digit 6 is 0: ignore it (use only digit 7)

**Fourth Section (Octet 4):**
- Always use 0

**Mask:**
- Always /25

**Result Format:** `XXX.XX.XX.0/25`

> **IMPORTANT:** Verify your IP block is NOT private or reserved!
> - Private ranges: 10.x.x.x, 172.16-31.x.x, 192.168.x.x
> - Reserved: 127.x.x.x, 224-255.x.x.x

---

### STEP 2: Design the Network Topology

#### Required Devices:
| Device Type | Quantity/Details |
|-------------|------------------|
| Cisco Routers | At least one wireless-capable (e.g., 1941 with HWIC-AP) |
| Cisco Switches | As needed for connectivity |
| Computers (Hosts) | See subnet requirements |
| Servers | 2 total (one per wired subnet) |
| Wireless Access Point | 1 (if not integrated in router) |
| Wireless Devices | 3 Laptops |

#### Subnet Requirements (Table 1):

| Subnet | Type | Devices Required |
|--------|------|------------------|
| **Subnet A** | Wireless | 1 Access Point + 3 Wireless Devices (Laptops) |
| **Subnet B** | Wired | 1 Server + 3 Computers |
| **Subnet C** | Wired | 1 Server + 4 Computers |

---

### STEP 3: IP Address Calculation & Subnetting (Task 3.1.1 & 3.1.2)

Using your /25 block, perform classless IP calculations:

#### Calculate for each subnet:
1. Number of addresses in the network
2. Network Address
3. First Host Address
4. Last Host Address
5. Broadcast Address
6. Subnet Mask (bit mask)

#### Complete Table 2:

| Subnet | Network Address | Mask | First Host Address | Last Host Address | Broadcast | Bit Mask |
|--------|-----------------|------|-------------------|-------------------|-----------|----------|
| A (Wireless) | | | | | | |
| B (Wired) | | | | | | |
| C (Wired) | | | | | | |

**Requirements:**
- Show step-by-step calculation procedure
- Use binary or AND/OR approach (or any method from textbook)
- Explain your methodology clearly

---

### STEP 4: Configure Physical Topology (Task 4)

#### 4a. Build Network in Packet Tracer
- Create the network topology using all required devices
- Save file as: `Network_uXXXXXXX.pkt` (replace with your student number)

#### 4b. Document Cable Types (Table 3)

| Connection Point | Type of Cable / Medium Used |
|-----------------|----------------------------|
| 1. Between Routers and Switches | |
| 2. Between Routers | |
| 3. Between Switches and Wireless Access Points | |
| 4. Between Switches and Computers | |
| 5. Between Switches and Servers | |
| 6. Between Wireless Devices and Access Point | |

**Common Cable Types:**
- Straight-through (Copper): Switch-to-Router, Switch-to-PC, Switch-to-Server
- Crossover (Copper): Router-to-Router, Switch-to-Switch, PC-to-PC
- Serial (DCE/DTE): Router-to-Router (WAN)
- Wireless: Access Point to Laptops

---

### STEP 5: Configure Logical Topology (Task 5)

#### 5.1 Complete IP Configuration Tables

**Table 4(a): Network B (Wired Subnet)**

| Device | IP Address | IP Mask | Gateway Address |
|--------|------------|---------|-----------------|
| Host 1 | | | |
| Host 2 | | | |
| Host 3 | | | |
| Server | | | |

**Table 4(b): Network A (Wireless Subnet)**

| Device | IP Address | IP Mask | Gateway Address | SSID | Security/Passkey |
|--------|------------|---------|-----------------|------|------------------|
| Wireless Access Point | | | | | N/A |
| Laptop 1 | | | | | |
| Laptop 2 | | | | | |
| Laptop 3 | | | | | |

**Create similar table for Network C (Wired Subnet)** - 1 Server + 4 Computers

#### Wireless Configuration Requirements:
- Configure SSID on the wireless router/access point
- Implement WPA2-PSK security
- Choose either:
  - Static IP addressing (based on Table 2), OR
  - DHCP pool on router for wireless subnet

---

### STEP 6: Configure Routing

**CRITICAL:** Implement RIP routing between routers
- Configure RIP protocol on all routers
- Advertise all connected networks
- Verify routing tables

---

### STEP 7: Connectivity Verification (Task 6)

#### Methods:
1. **Ping Command** - Use command prompt on devices
2. **PDU (Simple/Complex)** - Use Packet Tracer simulation mode

#### Complete Table 5:

| From | To | IP Address | Results (S/F) |
|------|-----|------------|---------------|
| Host 1 (B) | Host 2 (B) | | |
| Laptop 1 (A) | Gateway (Router) | | |
| Laptop 1 (A) | Server (Subnet B) | | |
| Laptop 1 (A) | Host 1 (Subnet C) | | |
| Host 2 (B) | Laptop 2 (A) | | |
| ... | ... | ... | ... |

**S = Successful, F = Failed**

#### Screenshot Requirements:
1. Maximize command prompt window
2. Verify two connectivities at a time
3. Press PrtScr and paste into report
4. Label each screenshot with host name (HOST1, HOST2, etc.)
5. Screenshots must be large enough to show commands and results
6. Include PDU List Window screenshot (double-click to enlarge)

> **WARNING:** NO MARKS will be given without screenshot evidence!

---

## Submission Requirements

### Files to Submit:
1. **Packet Tracer File:** `Network_uXXXXXXX.pkt`
   - Upload to "Packet Tracer File" tab on Moodle

2. **Report:** `Report_uXXXXXXX.doc`
   - Upload to "Report" tab on Moodle

### Report Structure (Max 2500 words, excluding diagrams):

1. **Title Page**
2. **Introduction**
   - Relevant wired and wireless networking concepts
   - Explain SSID, WPA2
3. **Objectives**
   - Overview of coursework tasks
4. **Design and Build**
   - Justify hybrid topology
   - Explain wireless security choices
   - Include all completed tables
5. **Simulation**
   - Describe simulation process
6. **Results & Analysis**
   - All required screenshots
   - Interpret simulation results
7. **Evaluation**
   - Reflect on challenges and successes
   - Integrating wired and wireless connectivity
8. **Conclusion**
9. **References**
10. **Appendices**

---

## Rules & Requirements

### Mandatory Rules:

1. **Word Limit:** Max 2500 words (diagrams excluded from count)

2. **Originality:** All materials must be your own work

3. **References Required:**
   - Minimum 8 primary resources
   - At least 3 publications from the last 3 years
   - Use Harvard referencing system

4. **Language:** Appropriate English language and grammar required

5. **Citation:** All sources must be declared - plagiarism penalties apply

6. **Reference List:** Full reference list at end of report

### Technical Requirements:

1. **IP Address:** Must NOT be private or reserved
2. **RIP Routing:** Must be correctly configured between routers
3. **Wireless Security:** WPA2 must be implemented on access point
4. **Screenshots:** Required for ALL connectivity tests
5. **Task Numbers:** Bold and indicate task numbers in report
6. **Host Names:** Must match between report tables and Packet Tracer file
7. **Save File:** Ensure Packet Tracer file is saved after all configurations

---

## Marking Criteria (100 marks total)

| Section | Max Marks | Description |
|---------|-----------|-------------|
| Introduction | 5 | Theoretical concepts of wired & wireless networks |
| Objectives | 5 | Tasks needed to meet coursework aims |
| Design | 25 | Topology, IP allocation, subnetting, device/cabling selection, wireless integration & security |
| Simulation | 15 | Simulating network in Packet Tracer |
| Results & Analysis | 20 | Capturing and interpreting simulation results |
| Evaluation | 15 | Reflecting on successes and required changes |
| Conclusion | 10 | Achievement of aims and key design features |
| Presentation | 5 | Title page, TOC, figure labels, Harvard references |

---

## Quick Checklist

- [ ] Calculate unique IP address from student number
- [ ] Verify IP is not private/reserved
- [ ] Perform subnetting calculations (show work)
- [ ] Complete Table 2 (IP addressing scheme)
- [ ] Build topology in Packet Tracer
- [ ] Complete Table 3 (cable types)
- [ ] Configure all device IP addresses
- [ ] Complete Tables 4a, 4b, and 4c (for Network C)
- [ ] Configure wireless with SSID and WPA2
- [ ] Configure RIP routing
- [ ] Test all connectivity paths
- [ ] Complete Table 5 (connectivity results)
- [ ] Take screenshots of ping tests
- [ ] Take screenshots of PDU tests
- [ ] Save Packet Tracer file as `Network_uXXXXXXX.pkt`
- [ ] Write report following structure
- [ ] Include minimum 8 references (3 within last 3 years)
- [ ] Check word count (max 2500)
- [ ] Submit both files to correct Moodle tabs by 12th December 2025
