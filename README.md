# Oracle-virtual-helpdesk-labs
Enterprise Windows Server 2016 Directory &amp; Departmental Isolation Lab
# Customized VirtualBox Lab README
## Enterprise Windows Server 2016 Directory & Departmental Isolation Lab
A professional virtual infrastructure project built entirely within Oracle VirtualBox to simulate an isolated corporate network environment. This lab demonstrates hands-on proficiency in network engineering, systems administration, and manual TCP/IP configuration using host-only networking layers. [1, 2, 3] 
------------------------------
## 🚀 Skills & Technologies Demonstrated

* Virtualization Architecture: Oracle VirtualBox infrastructure provisioning.
* Operating Systems: Windows Server 2016, Windows Client Environments.
* Networking Infrastructure: VirtualBox Host-Only Ethernet Adapters, Manual Subnet Allocation, Static IP Routing.
* Systems Administration: Departmental Segmentation (IT Helpdesk vs. HR), Core Network Configuration.

------------------------------
## 🗺️ Network Topology & IP Configuration Matrix
To ensure absolute security and isolate testing from the local physical network, all virtual machines are configured to communicate exclusively through a dedicated VirtualBox Host-Only Ethernet Adapter.
Core assets within the corporate directory are assigned static IP addresses to guarantee predictable routing, name resolution, and infrastructure stability.
## Technical IP Address Assignment

| Workstation / Server Role | Operating System | IP Address | Network Adapter Type |
|---|---|---|---|
| Core Directory Infrastructure | Windows Server 2016 | 10.1.10.2 | VirtualBox Host-Only Adapter |
| IT Helpdesk Workstation | Windows Desktop | 10.1.10.3 | VirtualBox Host-Only Adapter |
| HR Department Workstation | Windows Desktop | 10.1.10.4 | VirtualBox Host-Only Adapter |
| General Client Desktops | Windows Desktop | Dynamic (DHCP) | VirtualBox Host-Only Adapter |

                    [ VirtualBox Host-Only Network ]
                                   │
         ┌─────────────────────────┼─────────────────────────┐
         ▼                         ▼                         ▼
┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
│ Windows Server  │       │   IT Helpdesk   │       │   HR Desktop    │
│      2016       │       │   Workstation   │       │   Workstation   │
├─────────────────┤       ├─────────────────┤       ├─────────────────┤
│ IP: 10.1.10.2   │       │ IP: 10.1.10.3   │       │ IP: 10.1.10.4   │
└─────────────────┘       └─────────────────┘       └─────────────────┘

------------------------------
## 🛠️ Step-by-Step Lab Implementation## Phase 1: Virtualized Network Provisioning

   1. Initialized the Oracle VirtualBox Network Manager interface and verified the operational readiness of the VirtualBox Host-Only Ethernet Adapter.
   2. Confirmed that the adapter parameters permitted secure internal inter-VM communication without bridging traffic to the external physical router.
   3. Attached the designated Host-Only interface driver to each guest machine profile within the hardware settings panel.

## Phase 2: Operating System Deployments & Machine Roles

   1. Provisioned Windows Server 2016 to act as the central infrastructure hub for the simulated enterprise environment.
   2. Built two specialized client desktops configured specifically for distinct corporate business divisions:
   * IT Helpdesk Workstation: Equipped to handle administration tools and internal support tickets.
      * HR Department Workstation: Dedicated to simulating environments where sensitive employee lifecycle records are handled under strict policy guidelines.
   3. Deployed additional base client endpoints to realistically simulate broader user grid operations.

## Phase 3: Manual Network Interface Customization

   1. Interacted with the Windows Server 2016 environment to disable automatic dynamic properties and assigned a manual IPv4 static address of 10.1.10.2 with an enterprise-standard subnet mask (255.255.255.0).
   2. Configured the IT Helpdesk local area connection layer by applying a static network address of 10.1.10.3.
   3. Accessed the HR Department desktop interface and manually set the local static routing target configuration to 10.1.10.4.
   4. Kept the remaining general pool client machines mapped under standard runtime configuration rules via the Host-Only architecture framework.

------------------------------
## 🔍 Verification & Connectivity Validation
To verify the underlying link layers and confirm communication paths across the segmented local nodes, structural routing audits were completed.
## ICMP Path Routing Verification
From the IT Helpdesk endpoint (10.1.10.3), manual command-line execution verifies successful point-to-point packet delivery to both the administrative directory and the human resources workspace:

:: Testing network path to the Windows Server 2016 Domain Controller
ping 10.1.10.2

:: Testing network path to the HR Department Workstation
ping 10.1.10.4

(Note: Depending on individual Windows Defender operational profiles, native firewall rules may need to be adjusted to systematically allow inbound ICMP Echo Request traffic inside the virtualized environment.)
------------------------------
## 📦 How to Replicate This Infrastructure Setup

   1. Verify Adapters: Open VirtualBox and confirm a Host-Only Ethernet Adapter is active inside your global infrastructure preferences.
   2. Deploy Base Nodes: Install one instance of Windows Server 2016 alongside multiple client Windows machine nodes.
   3. Map Network Hardware: Adjust each virtual machine's settings to bind their primary network interface cards exclusively to the shared Host-Only network layer.
   4. Input Static Metrics: Log into each respective guest OS layer and type the exact TCP/IP network addresses documented in the network scheme matrix above.


[1] [https://www.facebook.com](https://www.facebook.com/netwithisrar/videos/ccna-200-301-lab-guide-complete-packet-tracer-labs-if-youre-preparing-for-ccna-t/1982400999361710/)
[2] [https://www.serveracademy.com](https://www.serveracademy.com/courses/building-your-it-lab/how-to-install-windows-server-2016-on-your-virtual-machine)
[3] [https://community.spiceworks.com](https://community.spiceworks.com/t/dhcp-and-nic-teaming-in-virtual-box/831418)
