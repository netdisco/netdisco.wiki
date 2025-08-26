# Overview

These are the available modules for the "CLI" driver to collect arp-, and in rare cases mac entries, via SSH. See [device_auth](https://github.com/netdisco/netdisco/wiki/Configuration#device_auth) on how to configure SSH features.

| Package name | Target System | Comments |
|--------------|---------------|----------|
| [SSHCollector::Platform::ACE](https://github.com/netdisco/netdisco/blob/master/lib/App/Netdisco/SSHCollector/Platform/ACE.pm) | Cisco ACE Load Balancers | Enumerate ACE contexts, uses Expect |
| [SSHCollector::Platform::Aruba](https://github.com/netdisco/netdisco/blob/master/lib/App/Netdisco/SSHCollector/Platform/Aruba.pm) | Aruba Switches | Simple ARP collection from Aruba switches |
| [SSHCollector::Platform::ArubaCont](https://github.com/netdisco/netdisco/blob/master/lib/App/Netdisco/SSHCollector/Platform/ArubaCont.pm) | Aruba Controllers | Collects ARP from Aruba wireless controllers |
| [SSHCollector::Platform::ASA](https://github.com/netdisco/netdisco/blob/master/lib/App/Netdisco/SSHCollector/Platform/ASA.pm) | Cisco ASA Firewalls | IPv4 ARP and IPv6 neighbor collection, supports enable password |
| [SSHCollector::Platform::ASAContext](https://github.com/netdisco/netdisco/blob/master/lib/App/Netdisco/SSHCollector/Platform/ASAContext.pm) | Cisco ASA Firewalls (Multi-context) | Context-aware version of ASA, enumerates all contexts |
| [SSHCollector::Platform::BigIP](https://github.com/netdisco/netdisco/blob/master/lib/App/Netdisco/SSHCollector/Platform/BigIP.pm) | F5 BigIP Load Balancers | Uses proprietary CLI, falls back to tmsh if needed |
| [SSHCollector::Platform::Clavister](https://github.com/netdisco/netdisco/blob/master/lib/App/Netdisco/SSHCollector/Platform/Clavister.pm) | Clavister Firewalls | Uses neighborcache command, no SNMP support |
| [SSHCollector::Platform::CPVSX](https://github.com/netdisco/netdisco/blob/master/lib/App/Netdisco/SSHCollector/Platform/CPVSX.pm) | Check Point VSX | Enumerates virtual systems, uses expert mode |
| [SSHCollector::Platform::FTD](https://github.com/netdisco/netdisco/blob/master/lib/App/Netdisco/SSHCollector/Platform/FTD.pm) | Cisco Firepower Threat Defense | IPv4 ARP and IPv6 neighbor collection |
| [SSHCollector::Platform::FortiOS](https://github.com/netdisco/netdisco/blob/master/lib/App/Netdisco/SSHCollector/Platform/FortiOS.pm) | Fortinet FortiGate | Multi-VDOM support, IPv4 ARP and IPv6 neighbor cache |
| [SSHCollector::Platform::FreeBSD](https://github.com/netdisco/netdisco/blob/master/lib/App/Netdisco/SSHCollector/Platform/FreeBSD.pm) | FreeBSD Routers | Uses arp command, configurable arp_command path |
| [SSHCollector::Platform::GAIAEmbedded](https://github.com/netdisco/netdisco/blob/master/lib/App/Netdisco/SSHCollector/Platform/GAIAEmbedded.pm) | Check Point GAIA Embedded | Requires Network admin rights, configurable arp_command |
| [SSHCollector::Platform::IOS](https://github.com/netdisco/netdisco/blob/master/lib/App/Netdisco/SSHCollector/Platform/IOS.pm) | Cisco IOS | Standard ARP collection, includes macsuck functionality |
| [SSHCollector::Platform::IOSXR](https://github.com/netdisco/netdisco/blob/master/lib/App/Netdisco/SSHCollector/Platform/IOSXR.pm) | Cisco IOS-XR | Uses Expect, supports both 32-bit and 64-bit |
| [SSHCollector::Platform::Linux](https://github.com/netdisco/netdisco/blob/master/lib/App/Netdisco/SSHCollector/Platform/Linux.pm) | Linux Routers | Uses arp command, configurable arp_command path |
| [SSHCollector::Platform::NXOS](https://github.com/netdisco/netdisco/blob/master/lib/App/Netdisco/SSHCollector/Platform/NXOS.pm) | Cisco NX-OS | Multi-VRF support, IPv4 ARP and IPv6 neighbor collection |
| [SSHCollector::Platform::OS10](https://github.com/netdisco/netdisco/blob/master/lib/App/Netdisco/SSHCollector/Platform/OS10.pm) | Dell OS10 | Multi-VRF support, includes macsuck functionality |
| [SSHCollector::Platform::PaloAlto](https://github.com/netdisco/netdisco/blob/master/lib/App/Netdisco/SSHCollector/Platform/PaloAlto.pm) | Palo Alto Firewalls | IPv4 ARP and IPv6 neighbor collection, scripting mode |
| [SSHCollector::Platform::VOSS](https://github.com/netdisco/netdisco/blob/master/lib/App/Netdisco/SSHCollector/Platform/VOSS.pm) | Extreme VSP (VOSS) | Multi-VRF support, configurable VRF range (0-512) |
