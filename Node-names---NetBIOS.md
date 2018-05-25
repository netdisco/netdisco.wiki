# Node names and NetBIOS

Netdisco will allow you to locate a node using its FQDN (node123.foo.org) or its NetBIOS name (NODE123).

This functionality requires that Netdisco is able to obtain the MAC address <> IP address data from your network. Normally this is obtained by polling your router for arp cache information.

If you do not have your router monitored by netdisco, the NetBIOS inventory (_Reports > Node > NetBIOS_ inventory) and hostname search results will be limited to a very reduced set -- the machines that the netbios server has entries for in its local arp cache.

If monitoring your router is not possible in your deployment, it is possible to configure the Netdisco server to obtain this information itself.

These instructions were written for a CentOS system, but there is nothing distribution-specific about the process.

**It should be stressed that this is not an optimal configuration - if possible, you should aim to pull this data from your router.**

## Set up SSH collector

The Netdisco SSH collector allows Netdisco to collect ARP data from devices without full SNMP support. 

[netdisco-sshcollector documentation](https://metacpan.org/pod/distribution/App-Netdisco/bin/netdisco-sshcollector)

Any Linux device could be used to collect the ARP data, but using the Netdisco server seemed like the easiest option. SSH public key authentication was used to avoid storing passwords in plaintext config files.

**Configuring SSH public key authentication for netdisco user**
```
[netdisco@server ~/.ssh]$ ssh-keygen
[netdisco@server ~/.ssh]$ cat id_rsa.pub >> ~/.ssh/authorized_keys
[netdisco@server ~/.ssh]$ chmod og-wx ~/.ssh/authorized_keys
# If the authorized keys has write permissions, OpenSSH won't allow it to be used
[netdisco@server ~/.ssh]$ sudo systemctl restart sshd.service
[netdisco@server ~/.ssh]$ ssh netdisco@localhost
# If it establishes an SSH connection without asking for a password, you're in business!
```

**Configuring SSH collector**
```
# install dependencies:
~netdisco/bin/localenv cpanm --notest Net::OpenSSH Expect

# edit netdisco configuration file ~/environments/deployment.yml
sshcollector:
  - hostname: localhost
    user: netdisco
    password:
    platform: Linux
# Make sure to leave password field blank for public key authentication


# Restart server processes to pick up config change
[netdisco@server ~]$ ~/bin/netdisco-web restart
[netdisco@server ~]$ ~/bin/netdisco-backend restart

# Test SSH collector functionality
[netdisco@server ~]$ ~/bin/netdisco-sshcollector -D
```

This should return a limited number of mac <> IP address pairings.

## Make the server aware of all the addresses on your network.

By default the machine's arp cache will only contain entries for systems that it's communicated with, so we need to make it attempt to communicate with all your systems. An easy way to do this is to use nmap to do a ping scan of your entire subnet. [Note that the --send-ip option is required](http://wp.subnetzero.org/?p=612).

```
[netdisco@server ~]$ sudo yum install nmap
[netdisco@server ~]$ nmap -sP 192.168.0.1/24 -n --send-ip 

# Now check that the arp cache has the expected number of entries
[netdisco@server ~]$ arp -a | wc -l

# It probably doesn't, because there's a default limit to the cache size, so you need to increase that...
```

## Increase the system's arp cache size

[Linux: Neighbour Table Overflow Error and Solution](https://www.cyberciti.biz/faq/centos-redhat-debian-linux-neighbor-table-overflow/)

For a CentOS system, append the following to `/etc/sysctl.conf` (note that these values may need to be adjusted depending on the size of your network.)

```
## works best with <= 500 client computers ##
# Force gc to clean-up quickly
net.ipv4.neigh.default.gc_interval = 3600
 
# Set ARP cache entry timeout
net.ipv4.neigh.default.gc_stale_time = 3600
 
# Setup DNS threshold for arp 
net.ipv4.neigh.default.gc_thresh3 = 4096
net.ipv4.neigh.default.gc_thresh2 = 2048
net.ipv4.neigh.default.gc_thresh1 = 1024
```

Load the changes with `sudo sysctl -p`

## Verify

```
[netdisco@server ~]$ nmap -sP 192.168.0.1/24 -n --send-ip
[netdisco@server ~]$ arp -a | wc -l
# Should be the number of active nodes on your network
[netdisco@server ~]$ ~/bin/netdisco-sshcollector -D
```

The _Reports > Node > NetBIOS_ inventory should now be properly populated, and hostname search should work as expected. 

## Schedule

The SSH collector is not yet part of the automatic Netdisco schedule processes, so you need to set up a cron schedule to run

* The nmap scan
* the Netdisco SSH collector

on a schedule that suits you.


