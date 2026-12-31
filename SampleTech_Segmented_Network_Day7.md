# SampleTech Segmented Office Network
## LogicFast Cybersecurity Internship — Day 7

**Design exercise:** 25-person SampleTech office
**Scope:** Proposed network zones and access policy; not a claim about deployed equipment or controls.

### 1. Current-State Flat Network and Trust Problem

![Current flat network: office devices share one broadcast domain; remote staff access email only without VPN.](diagrams/current-flat-network.svg)

The brief describes 25 laptops, a file server, printer, guest phones, and the meeting-room smart TV on one shared network. Home-based staff have no VPN and can access email only.

**Trust problem:** Every office device—including guest phones and the meeting-room TV—shares one trust zone and can directly reach the client file server.

### 2. Target Segmented Network and Zone Traffic Rules

![Target network: four office zones separated by a policy enforcement point, plus remote access through a VPN gateway.](diagrams/target-segmented-network.svg)

Use four separately routed zones: **Staff Devices** (25 laptops), **Servers** (file server), **Guests** (guest phones), and **IoT / Office Peripherals** (printer and meeting-room TV). A stateful firewall or equivalent Layer 3 policy enforcement point controls inter-zone traffic. Deny new inter-zone connections unless a rule below explicitly permits them; allow only stateful replies to permitted connections. Zone labels are logical; IP ranges and VLAN IDs are to be assigned after inventory and equipment review.

| Zone pair / direction | Traffic decision |
| --- | --- |
| Staff → Servers | Allow file access only over SMB (TCP 445) using MFA-backed accounts; restrict the VPN pool to this same file-service path. |
| Servers → Staff | Block new connections; allow stateful replies to permitted staff file sessions only. |
| Staff → IoT / Office Peripherals | Allow printing to the printer only over IPP (TCP 631); do not permit staff-initiated access to the TV by default. |
| IoT / Office Peripherals → Staff | Block initiation; printer may return stateful replies to staff print jobs only. |
| Staff → Guests | Block; no staff workflow requires reaching guest devices. |
| Guests → Servers | Block. |
| Servers → Guests | Block. |
| Guests → IoT / Office Peripherals | Block. |
| IoT / Office Peripherals → Guests | Block. |
| IoT / Office Peripherals → Servers | Block new connections. |
| Servers → IoT / Office Peripherals | Block new connections; allow only stateful replies to a separately permitted initiating connection, if one is later approved. |
| Guests → Internet | Allow DNS plus HTTP/HTTPS only; deny other outbound services and all unsolicited inbound traffic. |
| Staff → Internet | Allow normal business internet access; deny unsolicited inbound connections. |
| Servers → Internet | Restrict outbound access to verified operating-system and security-update destinations when updates are required; otherwise deny. |
| IoT / Office Peripherals → Internet | Deny by default; allow only verified update destinations if required, after review. |
| Internet → any office zone | Block unsolicited inbound connections. |
| Remote Staff → Servers | Allow only through the business VPN with MFA, from authorized staff devices, and only to the named SMB file service. |
| Remote Staff → Staff / Guests / IoT | Block; no broad access to office zones. |

### 3. Access Rules Table

Rules are directional. “Stateful replies” means response packets for a connection permitted by the corresponding initiating rule, not a new connection. Deny unlisted paths. Confirm that the chosen server and clients support the stated SMB configuration; do not expose SMB directly to the internet.

| Source Zone | Destination Zone | Allowed? | Business Reason |
| --- | --- | --- | --- |
| Staff Devices | Servers | Allowed — SMB (TCP 445) only; MFA-backed accounts | Staff need the file server for work; limiting the service and requiring MFA-backed identity narrows access. |
| Servers | Staff Devices | Blocked for new sessions; stateful replies only | The server must answer permitted file requests, not initiate workstation connections. |
| Staff Devices | IoT / Office Peripherals | Allowed — IPP (TCP 631) to printer only | Staff need to submit print jobs; no general access to the printer or TV is required. |
| IoT / Office Peripherals | Staff Devices | Blocked for initiation; printer replies to print sessions only | The printer must return job/status responses but must not start connections to laptops. |
| Guests | Staff Devices | Blocked | Guests have no business need to access staff laptops. |
| Guests | Servers | Blocked | Guests have no business need to access the file server. |
| Guests | Internet | Allowed — DNS, HTTP, HTTPS only | Guest connectivity is for basic name resolution and web access, not office resources or other outbound services. |
| Staff Devices | Guests | Blocked | Staff have no business need to initiate connections to guest phones. |
| Guests | IoT / Office Peripherals | Blocked | Guest phones do not need printer or TV access. |
| IoT / Office Peripherals | Guests | Blocked | Office peripherals have no business need to initiate connections to guest phones. |
| IoT / Office Peripherals | Servers | Blocked | The printer and TV do not need to initiate sessions to the file server. |
| Servers | IoT / Office Peripherals | Blocked; no initiating connection is permitted | The file server has no need to initiate connections to the printer or TV. |
| Staff Devices | Internet | Allowed | Staff need internet access for ordinary business work; inbound-initiated access remains blocked. |
| Servers | Internet | Restricted — verified OS/security updates only, if needed | Updates support maintenance; unrestricted server egress is not required. |
| IoT / Office Peripherals | Internet | Blocked by default; verified update destinations only if required | The printer/TV have no general internet need; narrowly allow updates only after validation. |
| Internet | Office zones | Blocked for unsolicited inbound traffic | No public inbound connection is required by this design. |
| Remote Staff (VPN) | Servers | Allowed — SMB (TCP 445) only, after VPN authentication and MFA | Authorized staff need internal-file access; VPN and MFA provide the sole remote path, restricted to the file service. |
| Remote Staff (VPN) | Staff Devices / Guests / IoT | Blocked | Remote file access does not require lateral access to other office devices. |

The office firewall permits only established return traffic for allowed sessions. The VPN gateway is the only internet-facing remote-access entry point in this design; do not publish the file server itself.

### 4. Remote-Access Decision for Internal Files

**Primary recommendation: deploy a business VPN with MFA for authorized remote staff and limit VPN access to the file server's SMB service.** Require an authorized staff account and managed/authorized staff device, enforce MFA at the VPN sign-in, and log VPN access. Do not route VPN users into the entire office network. Use split tunneling only if the selected VPN can enforce the same narrow file-server policy while sending ordinary internet traffic directly; otherwise use full tunneling and account for its bandwidth and support impact. Validate VPN client, server, and MFA compatibility before selecting a product.

This preserves the existing file-server workflow rather than requiring an immediate file move, which keeps the initial change focused for a 25-person office. It does require VPN provisioning, account/device administration, updates, and support. The alternative—moving active files to Microsoft 365/SharePoint with Conditional Access and MFA—could reduce dependence on an office file server, but it introduces a content migration, permission review, service/licensing decisions, and user change management. For this design's immediate goal of controlled access to the existing internal file server, that transition is the less suitable first step. Reassess it after inventorying current file use and licensing; this is a design recommendation, not a claim that SampleTech owns either service.

### 5. Phased Implementation Plan

Each phase is staged, communicated in advance, tested with representative users, and reversible. Keep a dated backup of the current router/firewall and Wi-Fi configuration before changes; define a change window and owner for each rollback.

#### Phase 1 — Isolate guest Wi-Fi (first, highest-value separation)

- **Change:** Put guest phones on a guest-only network with client isolation and internet-only routing. Permit DNS and HTTP/HTTPS; block paths to all office zones. Change and distribute the guest credential separately from staff Wi-Fi. If the current equipment cannot enforce this policy, identify the minimum supported configuration before enabling it.
- **What could break:** A guest may lose access to a service that was reachable only because the current network is flat. Staff who have been using the guest SSID may need to reconnect to staff Wi-Fi.
- **Warn and roll back:** IT announces the time, expected Wi-Fi changes, and staff SSID instructions before the window; verifies guest web/DNS and staff access after the change. If staff work or required access is disrupted, restore the saved network configuration, notify staff, and troubleshoot before retrying.

#### Phase 2 — Isolate printer and meeting-room TV

- **Change:** Move printer and TV into the IoT / Office Peripherals zone. Permit staff-to-printer IPP (TCP 631) only; block new connections from IoT to staff and servers. Test print status/replies as stateful traffic. Keep device internet blocked except verified update destinations if needed.
- **What could break:** Printing, printer discovery/status, or meeting-room TV connectivity/casting may stop if it relied on same-network discovery or unrestricted access.
- **Warn and roll back:** IT tells staff which printer and TV functions will be tested and when; provides a temporary print/workaround contact. Test a representative print job and meeting-room use. If a necessary workflow fails, restore the saved prior port/zone configuration for the affected device, notify staff, and resolve discovery or rule needs before reapplying isolation.

#### Phase 3 — Separate staff and server; add controlled remote file access

- **Change:** Place the 25 staff laptops and file server in separate zones. Permit staff-to-server SMB only with MFA-backed accounts; block other new cross-zone paths. Deploy the business VPN with MFA and remote access limited to that same server/service. Validate local file access, permissions, backup/operations workflows, and VPN access before enforcing the final deny rules.
- **What could break:** File shares, name resolution, mapped drives, backup/administration jobs, or remote user workflows may depend on currently implicit network access. MFA enrollment or VPN client compatibility can delay remote access.
- **Warn and roll back:** IT gives staff advance notice of the maintenance window, any VPN/MFA enrollment steps, and the expected reconnect procedure. Pilot with representative staff, verify file access and operational jobs, and keep the old rules/configuration ready. If critical access fails, restore the previous policy for the affected path, communicate the rollback, and refine/test explicit rules before rescheduling.

### 6. Owner Explanation: A Building with Separate Rooms

Think of the network as a small office building. Guest Wi-Fi is the **reception**: visitors can get out to the public internet but cannot walk into staff work areas or the records room. The staff laptops are the **offices**. The file server is a **locked records room**; staff can request the file service they need, while remote staff must use the approved, MFA-protected VPN entrance. The printer and meeting-room TV are **utility/break-room equipment**: staff can send a print job to the printer, but those devices cannot start conversations with staff laptops or the file server.

These doors and permissions limit casual or accidental reachability and can reduce how far some incidents spread. They do not make phishing, stolen accounts, unsafe files, or human mistakes impossible; staff identity, device updates, backups, and monitoring still matter.
