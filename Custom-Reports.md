Here is a page of community-contributed custom reports.

### Ports that are down, Admin Up, for 2 months
Contributed by Miha Kralj on the mailing list.

This means that ports are not used for at least 2 months and for security reasons should be shut down.
The time range is configurable inside the query.
````
reports:
  - tag: portsdownall
    label: 'Port down, Admin Up - 2 months'
    category: Port
    columns:
    - { host: Device_name}
    - { ip: ip}
    - { port: Port}
    - { name: Description}
    - { status: Status}
    - { status_admin: 'Status Admin'}
    - { last_change: 'Last change'}
    query: |
      SELECT device.name AS host, device_port.ip, device_port.port, device_port.name, device_port.up AS status, device_port.up_admin AS status_admin,
        to_char((device.last_discover - (device.uptime - device_port.lastchange) / 100 * interval '1 second'), 'YYYY-MM-DD HH24:MI:SS') as last_change from device_port
      LEFT JOIN device ON device_port.ip = device.ip
      WHERE device_port.up = 'down'
        AND device_port.up_admin = 'up'
        AND device_port.port NOT LIKE '%Vlan%'
        AND (device.last_discover - (device.uptime - device_port.lastchange) /
        100 * interval '1 second') < (now() - interval '2 month') 
````