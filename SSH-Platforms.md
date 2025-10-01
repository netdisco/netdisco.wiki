
These are the available modules for the `cli` driver to collect data (ARP tables, MAC-Port mappings, Subnets, etc) via SSH.

See [device_auth](https://github.com/netdisco/netdisco/wiki/Configuration#device_auth) on how to configure SSH features.

Use the value in the "Platform" column for the `platform` configuration setting in `device_auth`.

| Platform | Target System | Comments |
|--------------|---------------|----------|
| [ACE](https://metacpan.org/pod/App::Netdisco::SSHCollector::Platform::ACE) | Cisco ACE Load Balancers | Enumerate ACE contexts, uses Expect |
| [Aruba](https://metacpan.org/pod/App::Netdisco::SSHCollector::Platform::Aruba) | Aruba Switches | Simple ARP collection from Aruba routers |
| [ArubaOS-CX](https://metacpan.org/pod/App::Netdisco::SSHCollector::Platform::ArubaCX) | ArubaOS-CX modules | Simple ARP collection from ArubaOS-CX modules |
| [ArubaCont](https://metacpan.org/pod/App::Netdisco::SSHCollector::Platform::ArubaCont) | Aruba Controllers | Collects ARP from Aruba wireless controllers |
| [ASA](https://metacpan.org/pod/App::Netdisco::SSHCollector::Platform::ASA) | Cisco ASA Firewalls | IPv4 ARP and IPv6 neighbor collection, supports enable password |
| [ASAContext](https://metacpan.org/pod/App::Netdisco::SSHCollector::Platform::ASAContext) | Cisco ASA Firewalls (Multi-context) | Context-aware version of ASA, enumerates all contexts |
| [BigIP](https://metacpan.org/pod/App::Netdisco::SSHCollector::Platform::BigIP) | F5 BigIP Load Balancers | Uses proprietary CLI, falls back to tmsh if needed |
| [Clavister](https://metacpan.org/pod/App::Netdisco::SSHCollector::Platform::Clavister) | Clavister Firewalls | Uses neighborcache command, no SNMP support |
| [CPVSX](https://metacpan.org/pod/App::Netdisco::SSHCollector::Platform::CPVSX) | Check Point VSX | Enumerates virtual systems, uses expert mode |
| [EOS](https://metacpan.org/pod/App::Netdisco::SSHCollector::Platform::EOS) | Arista Routers | ARP collection from Arista EOS routers |
| [FTD](https://metacpan.org/pod/App::Netdisco::SSHCollector::Platform::FTD) | Cisco Firepower Threat Defense | IPv4 ARP and IPv6 neighbor collection |
| [FortiOS](https://metacpan.org/pod/App::Netdisco::SSHCollector::Platform::FortiOS) | Fortinet FortiGate | Multi-VDOM support, IPv4 ARP and IPv6 neighbor cache |
| [FreeBSD](https://metacpan.org/pod/App::Netdisco::SSHCollector::Platform::FreeBSD) | FreeBSD Routers | Uses arp command, configurable arp_command path |
| [GAIAEmbedded](https://metacpan.org/pod/App::Netdisco::SSHCollector::Platform::GAIAEmbedded) | Check Point GAIA Embedded | Requires Network admin rights, configurable arp_command |
| [IOS](https://metacpan.org/pod/App::Netdisco::SSHCollector::Platform::IOS) | Cisco IOS | Standard ARP collection, includes macsuck functionality |
| [IOSXEMac](https://metacpan.org/pod/App::Netdisco::SSHCollector::Platform::IOSXEMac) | Cisco IOS-XE | Simple MAC address collection from SD-WAN devices |
| [IOSXR](https://metacpan.org/pod/App::Netdisco::SSHCollector::Platform::IOSXR) | Cisco IOS-XR | Uses Expect, supports both 32-bit and 64-bit |
| [Linux](https://metacpan.org/pod/App::Netdisco::SSHCollector::Platform::Linux) | Linux Routers | Uses arp command, configurable arp_command path |
| [NXOS](https://metacpan.org/pod/App::Netdisco::SSHCollector::Platform::NXOS) | Cisco NX-OS | Multi-VRF support, IPv4 ARP and IPv6 neighbor collection |
| [OS10](https://metacpan.org/pod/App::Netdisco::SSHCollector::Platform::OS10) | Dell OS10 | Multi-VRF support, includes macsuck functionality |
| [PaloAlto](https://metacpan.org/pod/App::Netdisco::SSHCollector::Platform::PaloAlto) | Palo Alto Firewalls | IPv4 ARP and IPv6 neighbor collection, scripting mode |
| [VOSS](https://metacpan.org/pod/App::Netdisco::SSHCollector::Platform::VOSS) | Extreme VSP (VOSS) | Multi-VRF support, configurable VRF range (0-512) |
