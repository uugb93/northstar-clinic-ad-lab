# Northstar Clinic — Active Directory Help Desk Lab

A Windows infrastructure and help desk lab for a fictional outpatient clinic.

| Lab | Status |
|---|---|
| [Lab 1: Active Directory Infrastructure and Network Configuration](#lab-1-active-directory-infrastructure-and-network-configuration) | Complete |
| [Lab 2: Active Directory Administration and Help Desk Operations](#ticket-index) | In progress |

## Video Walkthrough

*OBS Studio video walkthrough coming soon.*

The walkthrough will cover the working infrastructure, the configuration decisions, and two troubleshooting cases.

## Lab 1 — Active Directory Infrastructure and Network Configuration

### Project Overview

Northstar Clinic is a fictional outpatient healthcare organization created to simulate a real-world enterprise IT environment.

This project demonstrates my ability to deploy, configure, manage, and troubleshoot Windows Server infrastructure while developing practical IT support and networking skills.

I rebuilt my original 2023 Active Directory lab to strengthen my technical fundamentals while studying for CompTIA A+ and preparing for a career in cloud and network engineering.

### Project Objectives

- Build an isolated virtual enterprise network.
- Deploy a Windows Server domain controller.
- Configure centralized identity management.
- Implement automatic Internet Protocol (IP) address assignment.
- Configure and verify Domain Name System (DNS) resolution.
- Join a Windows workstation to an Active Directory domain.
- Create and authenticate a domain employee account.
- Diagnose and resolve network configuration issues.
- Document technical configurations and verification results.

### Technologies Used

- Oracle VirtualBox
- Windows Server 2025 Standard Evaluation
- Windows 11 Enterprise Evaluation
- Active Directory Domain Services (AD DS)
- Domain Name System (DNS)
- Dynamic Host Configuration Protocol (DHCP)
- Internet Protocol version 4 (IPv4)
- Windows Command Prompt
- VirtualBox Guest Additions
- OBS Studio (planned documentation)

### Network Architecture

The environment consists of two virtual machines connected through an isolated VirtualBox internal network.

| Configuration | Value |
|---|---|
| Internal network | hq-ad-lab |
| Network address | 192.168.77.0/24 |
| Subnet mask | 255.255.255.0 |
| Active Directory domain | northstar-clinic.test |
| Short domain name | NORTHSTAR |
| Domain controller | DC1 |
| Domain controller IP | 192.168.77.10 |
| Workstation | Client1 |
| Workstation IP | 192.168.77.100 (observed DHCP lease) |
| DHCP address range | 192.168.77.100–192.168.77.150 |
| DNS server | 192.168.77.10 |
| Default gateway | None |

The network is intentionally isolated from the internet. Both virtual machines communicate directly within the same subnet without requiring a router.

```mermaid
flowchart TB
    subgraph VBox["Oracle VirtualBox"]
        direction TB
        subgraph LAN["Isolated internal network: hq-ad-lab"]
            direction TB
            NET["192.168.77.0/24 | 255.255.255.0<br/>No default gateway"]
            DC["DC1 | Windows Server 2025<br/>192.168.77.10 static<br/>Domain controller and DNS server<br/>DHCP pool: 192.168.77.100 to 192.168.77.150"]
            PC["Client1 | Windows 11 Enterprise<br/>192.168.77.100 observed lease<br/>DNS server: 192.168.77.10"]
            DC --- NET
            PC --- NET
        end
    end
    NET -.- DOMAIN["Active Directory domain: northstar-clinic.test<br/>Short domain name: NORTHSTAR"]
    classDef network fill:#183854,color:#fff,stroke:#183854
    classDef endpoint fill:#e9f4ff,color:#132c40,stroke:#5d8bab
    classDef domain fill:#e4f4ed,color:#153a2d,stroke:#4b8b76
    class NET network
    class DC,PC endpoint
    class DOMAIN domain
```

### Phase 1 — Virtual Environment Setup

Created two virtual machines using Oracle VirtualBox.

#### DC1 — Domain Controller

- Windows Server 2025 Standard Evaluation with Desktop Experience
- 6 gigabytes (GB) of random access memory (RAM)
- 2 virtual central processing units (CPUs)
- 50 GB dynamically allocated virtual disk

#### Client1 — Employee Workstation

- Windows 11 Enterprise Evaluation
- 6 GB RAM
- 2 virtual CPUs
- 64 GB dynamically allocated virtual disk

Network Address Translation (NAT) was temporarily used on DC1 for Windows activation and updates before transitioning to the isolated internal network.

Both virtual machines were connected to the internal network named `hq-ad-lab`.

![VirtualBox Adapter 1 on the hq-ad-lab internal network](evidence/lab-1/dc1-internal-network.png)

### Phase 2 — Static IP Configuration

Renamed the Windows Server computer to `DC1` and manually configured its IPv4 network settings.

- IP address: 192.168.77.10
- Subnet mask: 255.255.255.0
- Default gateway: None
- Preferred DNS server during initial configuration: 192.168.77.10

A static IP address ensures that the domain controller maintains a consistent network address for clients accessing essential network services.

Verified the configuration using:

```cmd
ipconfig /all
```

Verified that the DC1 network adapter uses a static address. The DHCP Server role installed later hands out addresses to workstations.

![DC1 static address, subnet mask, preferred DNS and blank gateway](evidence/lab-1/dc1-static-ipv4.png)

### Phase 3 — Active Directory Deployment

Installed Active Directory Domain Services through Windows Server Manager.

Created a new Active Directory forest and promoted DC1 as its first domain controller.

- Forest and domain: northstar-clinic.test
- Short domain name: NORTHSTAR

Configured a Directory Services Restore Mode (DSRM) password for recovery purposes.

Restarted the server and verified its domain configuration through Server Manager.

Active Directory provides centralized management of user identities, computer accounts, authentication, and access policies.

![Active Directory Domain Services role installation succeeded](evidence/lab-1/ad-ds-installation.png)

![Promotion review showing the new forest and DNS configuration](evidence/lab-1/domain-controller-promotion.png)

![Server Manager shows DC1 in the new domain after restart](evidence/lab-1/dc1-domain-verification.png)

### Phase 4 — DHCP Configuration

Installed and authorized the DHCP server role on DC1.

Created and activated a scope named **Northstar Clinic Workstations**.

| Setting | Configuration |
|---|---|
| Starting IP address | 192.168.77.100 |
| Ending IP address | 192.168.77.150 |
| Subnet mask | 255.255.255.0 |
| Lease duration | 8 days |
| Exclusions | None |
| Delay | None |

Configured and verified the following DHCP scope options:

| Option | Configuration |
|---|---|
| 003 — Router | No router assigned |
| 006 — DNS Servers | 192.168.77.10 |
| 015 — DNS Domain Name | northstar-clinic.test |

DHCP automatically supplies workstations with their network configuration, reducing the need for manual IP address assignment.

![DHCP post-install summary confirms server authorization](evidence/lab-1/dhcp-authorization.png)

### Phase 5 — Forward DNS Configuration

Verified the Active Directory DNS zones using DNS Manager.

DNS allows workstations to resolve domain names and locate essential Active Directory services. A Service (SRV) record tells the client which host provides a service.

Tested domain controller discovery from Client1 using:

```cmd
nslookup -type=SRV _ldap._tcp.dc._msdcs.northstar-clinic.test
```

The Service (SRV) record successfully identified:

- Domain controller: dc1.northstar-clinic.test
- IP address: 192.168.77.10

This confirmed that Client1 could discover the domain controller through DNS, despite an initial DNS timeout and unknown-server warning.

![Client1 receives the domain controller service record from DC1](evidence/lab-1/client1-dns-discovery.png)

### Phase 6 — Workstation Domain Join

Configured Client1 to join the Northstar Clinic Active Directory domain.

Entered the domain name:

`northstar-clinic.test`

Used authorized domain administrator credentials to complete the domain join and restarted Client1.

The workstation became part of the centralized Active Directory environment, allowing domain users to authenticate using their organizational accounts.

![Windows welcomes Client1 to the Northstar Clinic domain](evidence/lab-1/client1-domain-join.png)

### Phase 7 — Employee Account Creation and Authentication

Created a fictional Northstar Clinic employee account.

- Employee: Tommy Lee
- Username: t.lee
- Domain sign-in: NORTHSTAR\t.lee

Successfully signed into Client1 using the employee's domain credentials.

This demonstrated that the workstation could authenticate a domain user through the Active Directory infrastructure.

![Active Directory employee account setup for fictional user Tommy Lee](evidence/lab-1/employee-account.png)

![Client1 whoami output confirms the employee domain session](evidence/lab-1/employee-sign-in.png)

### Phase 8 — VirtualBox Guest Additions

Installed VirtualBox Guest Additions on Client1 and restarted the workstation.

Enabled host-to-guest clipboard sharing to simplify command entry and lab documentation.

Verified that commands could be copied from the physical host computer into Client1.

### Troubleshooting Exercise 1 — Incorrect Default Gateway

#### Problem

Client1 initially received 192.168.77.10 as its default gateway.

DC1 was not configured as a router, and the isolated network did not require a default gateway.

![Initial client lease showing DC1 incorrectly assigned as the gateway](evidence/lab-1/client1-gateway-before.png)

#### Investigation

Used `ipconfig /all` to inspect Client1's network configuration.

I checked the DHCP scope options on DC1 and found its address listed under option 003 (Router). That was why Client1 received it as the default gateway.

#### Resolution

Removed the incorrect router assignment and renewed Client1's DHCP lease.

#### Verification

Confirmed that:

- Client1 retained a valid DHCP address.
- The default gateway was blank.
- DC1 remained the DHCP server.
- DC1 remained the DNS server.
- Both virtual machines could communicate within the same subnet.

![Renewed client lease showing a blank gateway and DC1 as DHCP and DNS server](evidence/lab-1/client1-gateway-after.png)

### Troubleshooting Exercise 2 — Reverse DNS Resolution Failure

#### Problem

While signed into Client1 as a domain employee, I tested DNS resolution using:

```cmd
nslookup northstar-clinic.test
```

The domain resolved to 192.168.77.10, but the command displayed a DNS timeout and identified the DNS server as Unknown.

A reverse lookup using:

```cmd
nslookup 192.168.77.10
```

also timed out.

#### Investigation

Opened DNS Manager on DC1 and inspected the Reverse Lookup Zones folder.

Identified that no reverse lookup zone had been configured for the lab subnet.

![DNS Manager on DC1 showing no reverse lookup zone before the fix](evidence/lab-1/reverse-lookup-before.png)

Forward DNS resolution was functioning, but reverse DNS resolution was not.

#### Resolution

On DC1, I opened Server Manager, selected Tools > DNS, then right-clicked Reverse Lookup Zones and chose New Zone. I created an Active Directory-integrated IPv4 primary reverse lookup zone for the lab subnet.

- Network ID: 192.168.77
- Zone name: 77.168.192.in-addr.arpa
- Dynamic updates: Secure only

Created a Pointer (PTR) record with the following configuration:

| Setting | Value |
|---|---|
| Host IP address | 192.168.77.10 |
| Hostname | dc1.northstar-clinic.test |
| Reverse record name | 10.77.168.192.in-addr.arpa |

A PTR record maps an IP address back to its hostname, allowing administrators to identify devices during network troubleshooting.

![DNS Manager shows the Active Directory-integrated reverse lookup zone is running](evidence/lab-1/reverse-lookup-zone.png)

#### Verification

Returned to Client1 and repeated the reverse DNS lookup.

Command:

```cmd
nslookup 192.168.77.10
```

Successful output recorded in the lab notes:

```
Server:  dc1.northstar-clinic.test
Address: 192.168.77.10

Name:    dc1.northstar-clinic.test
Address: 192.168.77.10
```

The reverse lookup succeeded without the previous timeout or Unknown Server warning.

Repeated the forward DNS lookup to verify continued functionality. The client-side retest is documented in the lab notes.

### Technical Skills Demonstrated

- Windows Server installation and configuration
- Virtual machine deployment
- Network isolation
- IPv4 addressing and subnetting
- Static and dynamic IP configuration
- Active Directory forest and domain deployment
- Domain controller administration
- DHCP scope configuration
- DNS forward and reverse lookup
- DNS service and pointer records
- Windows workstation domain joining
- Domain user authentication
- Command-line network troubleshooting
- Technical documentation
- Problem identification and resolution verification

### Key Lessons Learned

- Domain controllers require consistent network addressing.
- DHCP simplifies centralized workstation network configuration.
- Active Directory relies on DNS for locating domain services.
- Devices on the same subnet can communicate without a default gateway.
- Forward DNS maps hostnames to IP addresses.
- Reverse DNS maps IP addresses to hostnames.
- Authentication verifies identity, while authorization determines access.
- Troubleshooting requires identifying the problem, investigating its cause, implementing a solution, and verifying the result.

### Project Status

**Lab 1 — Infrastructure and Network Configuration: Technical implementation completed.**

Portfolio documentation and video recording are in progress.

## Lab 2 — Active Directory Administration and Help Desk Operations

Lab 2 uses the existing infrastructure to practice Active Directory administration and help desk operations.

### Planned and completed exercises

- Organizational units
- Employee account administration
- Password resets
- Account unlocking
- Security groups
- Shared folder permissions
- Group Policy
- Employee onboarding
- Help desk ticket documentation

### Ticket index

I keep the help desk tickets together in this README so readers can scan the scenarios, see their status, and jump straight to the one they want.

[Open the standalone ticket index](TICKET-INDEX.md).

| Ticket | Status |
|---|---|
| [Ticket #1: Account lockout and password reset](#ticket-1-account-lockout-and-password-reset) | Complete |
| [Ticket #2: Shared folder access and permissions](#ticket-2-shared-folder-access-and-permissions) | Complete |
| [Ticket #3: Domain join failure caused by DNS](#ticket-3-domain-join-failure-caused-by-dns) | Planned |
| [Ticket #4: DHCP server outage](#ticket-4-dhcp-server-outage) | Planned |
| [Ticket #5: DHCP scope exhaustion](#ticket-5-dhcp-scope-exhaustion) | Planned |
| [Ticket #6: DNS Mismatch](#ticket-6-dns-mismatch) | Complete |
| [Ticket #7: VPN split tunneling](#ticket-7-vpn-split-tunneling) | Planned |
| [Ticket #8: VLAN misconfiguration](#ticket-8-vlan-misconfiguration) | Planned |
| [Ticket #9: New employee onboarding](#ticket-9-new-employee-onboarding) | Planned |
| [Ticket #10: Group Policy setting not applying](#ticket-10-group-policy-setting-not-applying) | Planned |

### Ticket 1: Account lockout and password reset

**Status:** Complete. **Root cause:** Repeated incorrect passwords reached the lab domain's account lockout threshold.

#### Reported issue

A fictional employee, Tommy Lee (`t.lee`), could not sign in to Client1 after several unsuccessful attempts. The lab used Oracle VirtualBox, DC1 (Windows Server 2025, `192.168.77.10`), and Client1 (Windows 11 Enterprise, `192.168.77.100`) on the isolated `northstar-clinic.test` domain.

#### 1. Prepare the lab

I ran `net accounts /domain` on DC1 and found that the lockout threshold was set to **Never**. In Group Policy Management, I edited **Default Domain Policy → Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Account Lockout Policy**. I set the threshold to three invalid attempts, the duration to 10 minutes, and the counter reset window to 10 minutes. The policy also displayed administrator account lockout as enabled. These values were chosen for the isolated lab.

![Lab domain policy showing the three-attempt threshold and 10-minute settings](evidence/lab-2/ticket-01/01-account-lockout-policy.png)

#### 2. Reproduce and diagnose the lockout

I signed out on Client1 and entered an incorrect password three times. Windows reported that the account was locked. In a real support ticket, I would capture that exact error and verify the requester's identity according to policy before changing their account.

![Client1 displays the account lockout error](evidence/lab-2/ticket-01/02-client-account-locked.png)

On DC1, I opened the user's **Account** tab in Active Directory Users and Computers. The domain controller confirmed the lockout, which matched the workstation error and the configured threshold.

![Active Directory confirms the test account is locked](evidence/lab-2/ticket-01/03-active-directory-lockout-confirmed.png)

#### 3. Unlock the account and verify access

I selected **Unlock account**, applied the change, and verified that the employee could sign in on Client1 with the existing password.

#### 4. Practice a password reset

As a separate recovery exercise, I used **Reset Password** in Active Directory Users and Computers. I set a temporary password and selected **User must change password at next logon**. The reset dialog also showed the account was unlocked.

![Reset dialog showing unlocked status and the next-logon change requirement](evidence/lab-2/ticket-01/04-account-unlocked-reset-dialog.png)

![Active Directory confirms the administrative password reset](evidence/lab-2/ticket-01/05-admin-password-reset-confirmed.png)

At the next sign-in, Client1 required a password change. During testing, a proposed password was rejected by policy and the account locked again. I repeated the recovery and completed the change with a password that met the lab policy.

![Client1 requires a password change before sign-in](evidence/lab-2/ticket-01/06-password-change-required.png)

![Client1 confirms the password change](evidence/lab-2/ticket-01/07-client-password-change-confirmed.png)

#### 5. Verify and close

After signing in, I ran `whoami` and `hostname` in PowerShell. The outputs confirmed the `northstar\t.lee` session on `Client1`. The ticket evidence records the outcome without exposing passwords.

![PowerShell confirms the domain account and Client1 hostname after sign-in](evidence/lab-2/ticket-01/08-successful-domain-login.png)

If the account locked again after a successful retest, I would check for stale saved credentials and escalate with the timestamps, affected account, and verification results if the source remained unclear.

### Ticket 2: Shared folder access and permissions

**Status:** Complete.

#### Access-hardening objective

In the simulated Northstar Clinic help desk lab, the Human Resources (HR) folder inherited two broad `Users` permission entries. I removed those entries and used `HR_Shared` to control employee access. The goal was to preserve Tommy Lee’s write access and verify that a domain user outside the group could not open the folder.

#### Environment

| Component | Lab configuration |
| --- | --- |
| Domain controller | DC1, Windows Server |
| Workstation | Client1, Windows 11 |
| Active Directory domain | `northstar-clinic.test` |
| Security group | `HR_Shared` |
| Server Message Block (SMB) share | `\\DC1\HR_Shared` |
| Local folder on DC1 | `C:\HR_Shared` |
| Test accounts | Tommy Lee (`t.lee`), authorized group member; Wendy Ortiz (`w.ortiz`), non-member |

#### 1. Configure group-based access

I created the `HR_Shared` security group in Active Directory Users and Computers and added Tommy Lee to it. On DC1, I granted the group New Technology File System (NTFS) **Modify** permission on the folder and configured the SMB share. The captured share permissions show **Read** and **Change** for `Everyone`. The NTFS permissions determine which users can actually open or modify files within that share.

![HR_Shared Members tab lists Tommy Lee](evidence/lab-2/ticket-02/01-hr-group-membership.png)

*The Members tab confirms that Tommy Lee belongs to the HR security group.*

![NTFS security dialog shows Modify allowed for HR_Shared](evidence/lab-2/ticket-02/02-ntfs-modify-permission.png)

*The folder grants Modify to the HR_Shared group.*

![SMB share dialog shows Read and Change allowed for Everyone](evidence/lab-2/ticket-02/03-smb-share-permissions.png)

*The SMB share allows Read and Change. Folder-level restrictions are enforced through NTFS.*

#### 2. Confirm Tommy’s access before hardening

I signed out and signed back in as Tommy to refresh his Windows security token with the new group membership. I opened the share and created the first test file.

![Client1 File Explorer shows Tommy.Test inside HR_Shared](evidence/lab-2/ticket-02/04-initial-file-creation.png)

*The first test file demonstrates write access before the NTFS cleanup.*

#### 3. Harden NTFS permissions and retest Tommy’s access

Advanced Security Settings showed two inherited `Users` entries. I disabled inheritance, converted inherited entries to explicit permissions, and removed both `Users` entries. The resulting list retained the required Administrators, SYSTEM, and CREATOR OWNER entries alongside the HR group’s Modify grant. I reopened the share as Tommy and created a second test file.

![Advanced Security Settings shows two Users entries inherited from C drive](evidence/lab-2/ticket-02/05-ntfs-before-cleanup.png)

*Before cleanup, two broad Users entries were inherited from the parent.*

![Advanced Security Settings shows explicit entries and no Users entries](evidence/lab-2/ticket-02/06-ntfs-after-cleanup.png)

*After cleanup, inheritance is disabled and HR_Shared retains Modify.*

![Client1 File Explorer shows Tommy.Test and Tommy.Test2 inside HR_Shared](evidence/lab-2/ticket-02/07-file-creation-after-cleanup.png)

*The second test file verifies that Tommy retained write access after cleanup.*

#### 4. Verify access is denied for a non-member

I created Wendy Ortiz as a separate domain user outside `HR_Shared`. On Client1, I signed in as Wendy and used `whoami` to confirm the domain session. I browsed DC1 in File Explorer, then attempted to open the share. Windows reported that the account lacked permission.

![Client1 whoami returns northstar backslash w.ortiz](evidence/lab-2/ticket-02/08-wendy-domain-session.png)

*The command output identifies the account used for the negative test.*

![File Explorer on Client1 shows a permissions error for the HR_Shared network path](evidence/lab-2/ticket-02/09-unauthorized-access-denied.png)

*Wendy could browse DC1 but received a permission error when opening the share.*

![Wendy Ortiz Member Of tab lists Domain Users only](evidence/lab-2/ticket-02/10-wendy-group-membership.png)

*The follow-up check on DC1 shows Domain Users as Wendy's only listed membership. HR_Shared is absent.*

#### Verification

| Test | Result |
| --- | --- |
| Tommy opened the share and created a file before cleanup | Passed |
| Tommy opened the share and created a second file after cleanup | Passed |
| Wendy reached DC1 but was denied access to the share | Passed |

Tommy could open the share and create files before and after hardening. Wendy could browse DC1, but Windows denied her access to the HR folder.

#### Escalation criteria

Escalate if the requested access scope or approval is unclear, access still fails after checking group membership and permissions, or the fix requires changes beyond help desk authority.

#### Skills demonstrated

- Active Directory user and security group management
- SMB sharing and NTFS permissions, including inheritance and explicit entries
- Group-based access control and least privilege
- Positive and negative access testing and help desk documentation

### Ticket 3: Domain join failure caused by DNS

**Planned.** Investigate a workstation domain join failure caused by incorrect Domain Name System (DNS) resolution.

### Ticket 4: DHCP server outage

**Planned.** Investigate why a workstation assigns itself a 169.254.x.x Automatic Private IP Addressing (APIPA) address when the Dynamic Host Configuration Protocol (DHCP) server is unavailable.

### Ticket 5: DHCP scope exhaustion

**Planned.** Investigate why a workstation assigns itself a 169.254.x.x APIPA address when the DHCP scope has no available leases.

### Ticket 6: DNS Mismatch

**Status:** Complete. **Root cause:** A manual client-side Domain Name System (DNS) override.

#### Reported issue

In this simulated help desk ticket, one employee could not reach an internal resource by hostname while coworkers could. I reproduced the symptom on Client1 in my personal Active Directory home lab. The command-line test used the internal domain name, northstar-clinic.test.

#### Environment

| Component | Configuration |
|---|---|
| Virtualization | Oracle VirtualBox internal network hq-ad-lab |
| Domain controller | DC1 at 192.168.77.10 |
| Workstation | Client1 at 192.168.77.100 |
| Domain | northstar-clinic.test |
| Subnet mask | 255.255.255.0 |
| Network services | DNS and Dynamic Host Configuration Protocol (DHCP) on DC1 |
| Default gateway | None |

#### 1. Establish a baseline

On Client1, I ran `ipconfig /all` and confirmed that DC1 supplied the workstation lease and DNS server setting. `ping 192.168.77.10` received four replies, and `nslookup northstar-clinic.test` returned 192.168.77.10.

I also ran `nslookup 192.168.77.10` to check reverse resolution, inspected cached entries and their time to live (TTL) with `ipconfig /displaydns`, and cleared the local cache with `ipconfig /flushdns`. These baseline steps are recorded in my lab notes. The available baseline screenshots show the lease, ping, and forward lookup.

![Client1 baseline showing DC1 as the DNS server, successful ping replies, and forward lookup results](evidence/lab-2/ticket-06/01-baseline.png)

#### 2. Simulate the incident

I opened **Network Connections** with `ncpa.cpl` and opened **Ethernet Properties**, then **Internet Protocol version 4 (IPv4) Properties**. I set **Preferred DNS server** to 192.168.77.250 while leaving **Obtain an IP address automatically** enabled. This changed the resolver while keeping the client on the same subnet with its existing lease.

![Client1 retains automatic IP addressing with a manual DNS override of 192.168.77.250](evidence/lab-2/ticket-06/02-manual-dns-override.png)

#### 3. Diagnose the failure

| Check on Client1 | Observed result |
|---|---|
| `ipconfig /all` | The client retained 192.168.77.100 and listed 192.168.77.250 for DNS. |
| `ping 192.168.77.10` | DC1 replied to four of four packets with zero packet loss. |
| `nslookup northstar-clinic.test` | Queries to 192.168.77.250 timed out. |

The ping used DC1's Internet Protocol (IP) address directly, so it bypassed DNS. The replies showed that Client1 could reach DC1 over the isolated network. The failed lookup went to a different address, which matched the manual setting in the adapter. Together, those observations isolated the fault to Client1's DNS configuration.

![DC1 replies by IP while the DNS query sent to 192.168.77.250 times out](evidence/lab-2/ticket-06/03-ping-success-dns-timeout.png)

#### 4. Restore the DHCP-provided DNS settings

I returned to **Ethernet IPv4 Properties**, selected **Obtain DNS server address automatically**, and applied the change. I ran `ipconfig /flushdns` to clear the Windows resolver cache before retesting.

![Client1 IPv4 properties with automatic DNS selected](evidence/lab-2/ticket-06/04-automatic-dns-restored.png)

#### 5. Verify the resolution

Repeating `nslookup northstar-clinic.test` showed that Client1 queried DC1 at 192.168.77.10 and got 192.168.77.10 back for the domain name. This verified that internal name resolution worked again. The captured retest verifies DNS at the command line. The supplied evidence does not show a separate application or file-share test.

![Successful DNS retest on Client1 through DC1 after clearing the resolver cache](evidence/lab-2/ticket-06/05-successful-dns-retest.png)

#### Escalation criteria

Escalate to the DNS administrator if name resolution still fails after restoring the correct DNS settings and retesting, or if multiple workstations report the same failure.

#### Lessons learned

- Successful IP connectivity narrows the investigation. Check the configured DNS server when hostname resolution still fails.
- A manual DNS setting can override DHCP-provided DNS even while the workstation continues to receive an IP address automatically.
- A DNS address record (A) maps a name to an IPv4 address. A Pointer (PTR) record supports the reverse lookup. The TTL limits how long a cached answer can be reused.
- Clearing the resolver cache removes cached answers. Restoring the correct DNS server fixed the configuration.

### Ticket 7: VPN split tunneling

**Planned.** Investigate why a remote employee loses access to local printers after connecting to a virtual private network (VPN).

### Ticket 8: VLAN misconfiguration

**Planned.** Investigate why a new device lands on the wrong subnet and cannot access the internet after a virtual local area network (VLAN) configuration error.

### Ticket 9: New employee onboarding

**Planned.** Create an Active Directory account for a new employee, assign the required group memberships, and verify workstation sign-in and access to shared resources.

### Ticket 10: Group Policy setting not applying

**Planned.** Investigate why an expected Group Policy setting is missing on a workstation, correct the issue, and verify that the setting applies.
