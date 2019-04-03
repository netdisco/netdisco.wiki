# Database tips
Netdisco's database uses PostgreSQL.
It has multiple tables but they are not connected with each other via foreign
key constraints. Therefore there is duplicated information.

## Connection
```bash
# change to database user
netdisco$ sudo su - postgres

# launch postgres client
postgres$ psql

# connect to netdisco DB
\c netdisco
```
## Some useful queries

```sql
# Show all tables for the netdisco user
SELECT * FROM pg_catalog.pg_tables where tableowner = 'netdisco';

# Get topology with no redundancy 
select distinct least(n.switch, p.ip) AS ip_src, d1.dns, greatest(n.switch, p.ip) AS ip_dst, d2.dns from node n
join device_port p on (n.mac = p.mac)
join device d1 on (d1.ip = least(n.switch, p.ip) )
join device d2 on (d2.ip = greatest(n.switch, p.ip));

# Get all nodes from a device, i.e: port_mac_table
select * from node
where switch = '192.168.0.1';
```

## Reinitialize database
### Deleting all tables and indexes
```sql
drop owned by netdisco;
```

### Deleting data from one or more tables
```sql
truncate device;
truncate device_ip;
truncate device_module;
```
https://www.postgresql.org/docs/current/sql-truncate.html

### Delete data via the web interface 
You can delete one device at a time using the web interface.
To do so, you will need the click on "inventory", then click
any of the options available. Now click any of the available
devices. At the bottom of the page you should find a "delete"
button to delete this device.

![](https://github.com/netdisco/upstream-sources/blob/master/screenshots/nd2_wiki_delete.png)

### Complete reinitialization
```bash
# First stop netdisco
netdisco$ ~/bin/netdisco-web stop
netdisco$ ~/bin/netdisco-backend stop

# Connect as postgres
netdisco$ sudo su - postgres

# Delete DB
postgres$ dropdb netdisco
# Create DB
postgres$ createdb -O netdisco netdisco

# Return to netdisco user
postgres$ exit

# Init DB
netdisco$ ~/bin/netdisco-deploy
```
