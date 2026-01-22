
# The overview
** This mock‑up was created with the expectation that the reader is familiar with trunking, VLANs, and general computer networking concepts. Its purpose is to demonstrate my IAM knowledge in a job‑related context. It’s simply a quick example I assembled to showcase my understanding.

## 1. Lab overview and base infrastructure

![alt text](<PICS/1 picture for project.png>)

    Plan the environment

        Domain: vbunny.local

        Server VMs:

            DC01 – Windows Server (AD DS + DNS, Azure AD Connect)

            FS01 – File server (optional but nice)

            OPNsense – Firewall/router

        Client VMs:

            WIN10-VBUNNY, WIN10-JAKE, WIN10-CHARLES

    Create the virtual network

        In your hypervisor (Proxmox, ESXi, VirtualBox, etc.), we will use proxmox, create:

            One WAN network for OPNsense to reach the internet.

            One LAN trunk network that carries all VLANs between OPNsense and your virtual switch/host.

    Deploy OPNsense

        Install OPNsense and:

            Assign WAN to your external/host‑only internet network.

            Assign LAN to your internal trunk network.

        Confirm you can reach the OPNsense web UI from a temporary LAN client.

## 2. Active Directory setup

 ![alt text](<PICS/2 picture for project.png>)

2.1 Promote DC01 to a domain controller

    Install Windows Server on DC01 and set a static IP (e.g., 192.168.25.10 on the IT VLAN later).

    Add roles:

        Open Server Manager → Add Roles and Features.

        Install Active Directory Domain Services and DNS Server.

    Promote to domain controller:

        In Server Manager, click the AD DS notification → Promote this server to a domain controller.

        Choose Add a new forest → domain name: vbunny.local.

        Accept defaults for DNS and SYSVOL paths.

        Complete the wizard and reboot.

2.2 Create OUs, users, and groups

    Open AD Users and Computers on DC01.

    Create OUs:

        Right‑click the domain → New → Organizational Unit:

            Admins

            Users

            Computers

    Create users:

        In OU=Admins:

            Create vbunnyadmin → set strong password → add to Domain Admins.

        In OU=Users:

            Create vbunny, Jake, Charles as standard users.

    Create security groups:

        In OU=Users (or a separate Groups OU if you prefer):

            GG-IT-Helpdesk → add vbunny.

            GG-Sales → add Jake.

            GG-Engineering → add Charles.

2.3 Join client machines to the domain

    On each client VM (WIN10-VBUNNY, etc.):

        Set IP and DNS to point to DC01 (DNS = DC01’s IP).

    Join to domain:

        Settings → System → About → Rename this PC (advanced) or
        Control Panel → System → Change settings → Change.

        Domain: vbunny.local.

        Use vbunnyadmin credentials.

    Reboot and log in as the appropriate user (vbunny, Jake, Charles).

##  3. Connect AD to Microsoft Entra ID

 ![alt text](<PICS/3 picture for project.png>)

    Sign up for a Microsoft 365 / Entra trial tenant.

    Verify your domain (optional for the lab) or just use the default onmicrosoft.com domain.

    Create a cloud Global Admin account for initial setup.

3.2 Install and configure Azure AD Connect

    On DC01 (or a separate server), download Azure AD Connect from Microsoft.

    Run the installer:

        Choose Express settings for a simple lab.

        Sign in with your Entra Global Admin account.

        Provide on‑prem AD credentials (e.g., vbunnyadmin).

    Select which OUs to sync:

        Include OUs containing vbunnyadmin, vbunny, Jake, Charles and their groups.

    Complete the wizard and start synchronization.

3.3 Verify synced users in Entra

    In the Microsoft Entra admin center:

        Go to Users → All users.

        Confirm vbunnyadmin, vbunny, Jake, Charles appear as Synced from Active Directory.

    In Groups, confirm GG-IT-Helpdesk, GG-Sales, GG-Engineering are present.

## 4. Intune / MDM enrollment

 ![alt text](<PICS/4 picture for project.png>)

    In the Microsoft 365 admin portal:

        Assign Intune‑capable licenses (e.g., Business Premium) to:

            vbunnyadmin, vbunny, Jake, Charles.

    In the Intune admin center:

        Go to Devices → Enroll devices → Windows enrollment.

        Ensure MDM user scope is set to All or at least the users above.

4.2 Create device groups (optional)

    In Entra or Intune:

        Create device groups:

            DG-IT-Devices, DG-Sales-Devices, DG-Eng-Devices.

        Use dynamic rules or manually assign devices later.

4.3 Enroll Windows devices

    On each domain‑joined client:

        Sign in as the user (vbunny, Jake, Charles) with their synced Entra credentials.

    For Hybrid Azure AD Join:

        Ensure Azure AD Connect is configured for hybrid join.

        Devices will automatically register in Entra; Intune enrollment can be automatic if configured.

    For manual enrollment (simple lab):

        Install Company Portal or go to Settings → Accounts → Access work or school → Connect.

        Sign in with the user’s Entra account.

        Complete the enrollment wizard.

4.4 Apply compliance and configuration policies

    In Intune:

        Devices → Compliance policies → Create policy (Windows):

            Require BitLocker, antivirus, minimum OS version, etc.

        Devices → Configuration profiles → Create profile (Windows):

            Apply security baselines, local settings, or simple restrictions.

    Assign policies to:

        DG-IT-Devices, DG-Sales-Devices, DG-Eng-Devices or directly to users.

## 5. VLANs and OPNsense firewall configuration

 ![alt text](<PICS/5 picture for project.png>)

    Menu paths may vary slightly by version, but the flow is consistent.

    Plan VLAN IDs and subnets

        VLAN 1 – Trunk/core (no user devices)

        VLAN 10 – Sales (192.168.10.0/24)

        VLAN 15 – HR (192.168.15.0/24)

        VLAN 20 – Engineering (192.168.20.0/24)

        VLAN 25 – IT (192.168.25.0/24)

    Create VLAN interfaces

        In OPNsense web UI:

            Go to Interfaces → Other Types → VLAN.

            Click + to add:

                Parent interface: your LAN NIC (e.g., igb0).

                VLAN tag: 10, 15, 20, 25 (one entry per VLAN).

                Description: VLAN10_Sales, VLAN20_Eng, etc.

        Save and apply.

    Assign VLAN interfaces

        Go to Interfaces → Assignments.

        Add new interfaces for each VLAN (e.g., OPT1, OPT2).

        Click each new interface:

            Enable it.

            Set Static IPv4:

                VLAN 10: 192.168.10.1/24

                VLAN 20: 192.168.20.1/24

                VLAN 25: 192.168.25.1/24

            Save and apply.

    Configure DHCP for each VLAN

        Go to Services → DHCPv4 → [VLAN interface].

        Enable DHCP and set a range:

            VLAN 10: 192.168.10.50–192.168.10.200

            VLAN 20: 192.168.20.50–192.168.20.200

            VLAN 25: 192.168.25.50–192.168.25.200

5.2 Configure switch/host VLANs

    On your virtual switch or physical switch:

        Mark the port connected to OPNsense LAN as a trunk carrying VLANs 10, 15, 20, 25.

    For each client VM:

        Attach its NIC to a port/port group tagged with the correct VLAN:

            WIN10-JAKE → VLAN 10.

            WIN10-CHARLES → VLAN 20.

            WIN10-VBUNNY and DC01 → VLAN 25.

    Confirm each VM gets an IP in the correct subnet from OPNsense DHCP.

5.3 Create firewall rules in OPNsense

    OPNsense uses interface‑based, stateful firewall rules. You define rules per VLAN interface.

    Default stance

        On each VLAN interface (e.g., VLAN10_Sales, VLAN20_Eng, VLAN25_IT):

            Go to Firewall → Rules → [Interface].

            Ensure there is a default block rule at the bottom (or rely on the implicit block).

    Allow essential internal services

        Add a rule on each VLAN:

            Action: Pass

            Source: This network

            Destination: DC01 (or “LAN net” if DC is there)

            Protocol: TCP/UDP

            Destination port: 53 (DNS), 88/389/445 as needed for AD (optional detail).

    Allow HTTP/HTTPS to the internet

        Add a rule on each VLAN:

            Action: Pass

            Interface: VLAN10_Sales (repeat for others)

            Source: This network

            Destination: Any

            Protocol: TCP

            Destination port: 80, 443

            Description: “Allow web (HTTP/HTTPS)”.

    Explicitly block FTP/SSH

        Add a rule above the web rule:

            Action: Block

            Source: This network

            Destination: Any

            Protocol: TCP

            Destination port: 21, 22

            Description: “Block FTP/SSH”.

    Block everything else

        Ensure there is no broad “allow any” rule.

        The implicit block (or an explicit Block all rule at the bottom) will deny all other outbound traffic.

    Test behavior

        From WIN10-JAKE (VLAN 10):

            Confirm you can browse websites (80/443).

            Confirm SSH/FTP connections fail.

        From WIN10-CHARLES (VLAN 20):

            Same behavior, plus access to engineering resources if you define them.

        From WIN10-VBUNNY (VLAN 25):

            Confirm access to OPNsense, DC01, and management tools as intended.

## 6. IAM and per‑user policies

You can reuse (use pic 3) or (use pic 4) here to show IAM and access.
6.1 Map roles to permissions

    vbunnyadmin

        On‑prem: member of Domain Admins.

        Entra: assign Global Administrator (lab only; note this is high‑risk in real life).

    vbunny

        Member of GG-IT-Helpdesk.

        In Intune:

            Go to Tenant administration → Roles → Help Desk Operator (or similar).

            Assign vbunny to that role.

    Jake

        Member of GG-Sales.

        Assign Sales apps (e.g., a dummy web app) to GG-Sales in Entra/Intune.

    Charles

        Member of GG-Engineering.

        Assign Engineering tools (e.g., Git server URL, DevOps app) to GG-Engineering.

6.2 File share permissions (optional but strong)

    On FS01:

        Create folders:

            D:\Shares\Sales, D:\Shares\Engineering, D:\Shares\IT.

    Share each folder:

        Sales:

            Share permissions: GG-Sales – Full Control.

        Engineering:

            Share permissions: GG-Engineering – Full Control.

        IT:

            Share permissions: GG-IT-Helpdesk – Full Control.

    NTFS permissions:

        Mirror the share permissions for least privilege.

    Test:

        Log in as Jake → can access \\FS01\Sales, cannot access Engineering or IT.

        Log in as Charles → can access Engineering, not Sales.

        Log in as vbunny → can access IT share.


# project walkthough:

1. Proxmox Virtualization Setup

1.1 Create the base virtual networks

    In Proxmox, go to Datacenter → Network.

    Create:

        vmbr0 → WAN (connected to your host’s internet)

        vmbr1 → LAN trunk (no VLAN tag; will carry VLANs)

    Ensure vmbr1 is set to:

        Bridge ports: your physical NIC

        VLAN aware: Yes

        2. Deploy OPNsense Firewall


![alt text](PICS/a.png)


2.1 Create OPNsense VM

    Upload the OPNsense ISO to Proxmox.

    Create VM:

        2 vCPU, 4GB RAM, 20GB disk

        NIC 1 → vmbr0 (WAN)

        NIC 2 → vmbr1 (LAN trunk)

![alt text](PICS/b.png)


2.2 Install OPNsense

    Boot the VM → choose Install OPNsense.

    Set root password.

    Assign interfaces:

        WAN → NIC 1

        LAN → NIC 2

![alt text](PICS/c.png)  

3. Active Directory Domain Setup

 ![alt text](PICS/6.png)

3.1 Create Windows Server VM

    In Proxmox:

        Create VM DC01

        2 vCPU, 4GB RAM, 60GB disk

        NIC → vmbr1 (tagged VLAN 25 later)

3.2 Install AD DS Role

    Log in as Administrator.

    Open Server Manager → Add Roles and Features.

    Select:

        Active Directory Domain Services

        DNS Server

    Install.

3.3 Promote to Domain Controller

    In Server Manager, click Promote this server to a domain controller.

    Choose:

        Add a new forest

        Domain name: vbunny.local

    Set DSRM password.

    Reboot.

4. Create OUs, Users, and Groups

 ![alt text](PICS/7.png)


4.1 Create OUs

In AD Users and Computers:

    Admins

    Users

    Computers

4.2 Create Users

    vbunnyadmin → add to Domain Admins

    vbunny

    Jake

    Charles

4.3 Create Groups

    GG-IT-Helpdesk → add vbunny

    GG-Sales → add Jake

    GG-Engineering → add Charles

5. Join Windows Clients to Domain

![alt text](PICS/8.jpg)
![alt text](PICS/8.png)
 
5.1 Create client VMs

    WIN10-VBUNNY → VLAN 25

    WIN10-JAKE → VLAN 10

    WIN10-CHARLES → VLAN 20

5.2 Join domain

    Set DNS to DC01’s IP.

    Go to:

        System → About → Rename this PC (advanced)

    Enter domain: vbunny.local

    Use vbunnyadmin credentials.

6. Connect AD to Microsoft Entra ID

 ![alt text](PICS/9.jpg)

6.1 Prepare Entra tenant

    Create Microsoft 365 tenant.

    Create Global Admin account.

6.2 Install Azure AD Connect

    Download on DC01.

    Choose Express Setup.

    Sign in with Entra Global Admin.

    Select OUs containing:

        Users

        Groups

6.3 Verify sync

In Entra admin center:

    Users → should show Synced from Active Directory

7. Intune / MDM Enrollment

  ![alt text](PICS/10a.jpg)
  ![alt text](PICS/10b.jpg)
  ![alt text](PICS/10c.png) 
  ![alt text](PICS/10d.jpg)
  ![alt text](PICS/10e.png)
  ![alt text](PICS/10f.png)


7.1 Assign licenses

Assign Microsoft 365 Business Premium to:

    vbunnyadmin

    vbunny

    Jake

    Charles

7.2 Enable MDM enrollment

Intune admin center:

    Devices → Enroll devices → Windows enrollment

    Set MDM user scope = All

7.3 Enroll devices

On each client:

    Settings → Accounts → Access work or school → Connect

    Sign in with Entra credentials

8. VLAN Configuration (Proxmox + OPNsense)

 ![alt text](PICS/11.png)


8.1 Create VLANs in Proxmox

    Edit each VM’s NIC:

        WIN10-JAKE → VLAN tag 10

        WIN10-CHARLES → VLAN tag 20

        WIN10-VBUNNY & DC01 → VLAN tag 25

8.2 Create VLANs in OPNsense

![alt text](PICS/12.png)

    Go to:

        Interfaces → Other Types → VLAN

    Add:

        VLAN 10 → Sales

        VLAN 20 → Engineering

        VLAN 25 → IT

8.3 Assign interfaces

    Interfaces → Assignments

    Add each VLAN as a new interface.

    Enable each interface and assign:

        VLAN 10 → 192.168.10.1/24

        VLAN 20 → 192.168.20.1/24

        VLAN 25 → 192.168.25.1/24

8.4 Enable DHCP

Services → DHCPv4 → [VLAN]


9. Firewall Rules (OPNsense)

 ![alt text](PICS/13.png)

    Source: VLAN network

    Destination: DC01

    Ports: 53 TCP/UDP

9.2 Allow HTTP/HTTPS

    Source: VLAN network

    Destination: any

    Ports: 80, 443

9.3 Block FTP/SSH

    Source: VLAN network

    Destination: any

    Ports: 21, 22

    Action: Block

9.4 Default deny

Ensure no “allow any” rule exists.

10. IAM & User Access Policies


![alt text](PICS/14.png)

10.1 Assign roles

    vbunnyadmin → Global Admin

    vbunny → Helpdesk Operator

    Jake → Sales group

    Charles → Engineering group

10.2 File share permissions

    Sales share → GG-Sales

    Engineering share → GG-Engineering

    IT share → GG-IT-Helpdesk

11. Final Architecture Summary

 ![alt text](PICS/15.png)