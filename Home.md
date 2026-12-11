[![CPAN version](https://badge.fury.io/pl/App-Netdisco.svg)](https://metacpan.org/pod/App::Netdisco)
[![Release date](https://img.shields.io/github/release-date/netdisco/netdisco.svg?label=released)](https://metacpan.org/pod/App::Netdisco)
[![Tests Status](https://github.com/netdisco/netdisco/actions/workflows/test_and_publish.yml/badge.svg?event=push)](https://github.com/netdisco/netdisco/actions/workflows/test_and_publish.yml)
[![Docker Image](https://img.shields.io/badge/docker%20images-ready-blue.svg)](https://store.docker.com/community/images/netdisco/netdisco)

**Netdisco** is a web-based network management tool suitable for small to very large networks. IP, MAC and wireless address data is collected into a PostgreSQL database using SNMP or CLI (SSH). Some of the things you can do with Netdisco:

* Locate a machine on the network by MAC, IP or SSID and show the switch port it lives at
* Turn off a switch port, or change the VLAN or PoE status of a port
* Inventory your network hardware by model, vendor, software and operating system
* Keep historic data of system IPs and locations
* Search and retrieve data via the [API](https://netdisco-demo-jyxhs.ondigitalocean.app/swagger-ui/)
* View pretty pictures of your network

[[[https://raw.githubusercontent.com/netdisco/upstream-sources/master/screenshots/nd2-shot-2.png|alt="Device Search"|width=200px]]](https://raw.githubusercontent.com/netdisco/upstream-sources/master/screenshots/nd2-shot-2.png)
[[[https://raw.githubusercontent.com/netdisco/upstream-sources/master/screenshots/nd2-shot-1.png|alt="Device Ports and Nodes"|width=200px]]](https://raw.githubusercontent.com/netdisco/upstream-sources/master/screenshots/nd2-shot-1.png)
[[[https://raw.githubusercontent.com/netdisco/upstream-sources/master/screenshots/nd2-shot-3.png|alt="Device Details"|width=200px]]](https://raw.githubusercontent.com/netdisco/upstream-sources/master/screenshots/nd2-shot-3.png)

See the demo at: [https://netdisco-demo-jyxhs.ondigitalocean.app/](https://netdisco-demo-jyxhs.ondigitalocean.app/)

##  Installation

Netdisco is written in Perl and Python and self-contained apart from the PostgreSQL database, so is very easy to install and runs well on any linux or unix system. Please check out the [installation instructions](https://metacpan.org/pod/App::Netdisco) on CPAN.

We also have [docker images](https://github.com/netdisco/netdisco-docker) if you prefer.

It includes a lightweight web server for the interface, a backend daemon to gather data from your network, and a command line interface for troubleshooting and automation. There is a simple configuration file in YAML format.

You can also speak to someone in the [`#netdisco@libera`](https://kiwiirc.com/nextclient/irc.libera.chat/netdisco) IRC channel, or on the [community email list](https://lists.sourceforge.net/lists/listinfo/netdisco-users). Do be patient since replies can sometimes take a while. If this is not an option for you a github
issue can also be created.

