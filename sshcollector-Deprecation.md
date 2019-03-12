# Deprecation Notice

The standalone `bin/netdisco-sshcollector` script is deprecated from release
2.041000.

Its functionality has been incorporated into the core of Netdisco, being run
from the `arpnip` scheduled job. The cron job for `netdisco-sshcollector` is
no longer required and can be removed.

Netdisco will continue to work with the existing `sshcollector` configuration
in `deployment.yml`, and the `netdisco-sshcollector` script will exit silently
with a success status.

However you can optionally migrate configuration, as below:

# Optional Migration
Convert your `sshcollector` configuration to `device_auth` stanza:

     sshcollector:
       - ip: '192.0.2.1'
         user: oliver
         password: letmein
         platform: IOS

becomes

    device_auth:
      - driver: cli
        platform: IOS
        only: '192.0.2.1'
        username: oliver
        password: letmein

Note especially the `driver: cli` line which is essential.

Now running `netdisco-do arpnip -d 192.0.2.1` will execute a successful SSH
connection to your device, and fully replace `netdisco-sshcollector`.

# Incompatible Changes

`netdisco-sshcollector` had strict host key checking disabled. This is not a
best practice and should be avoided. However if you relied on it, the above
block should instead be:

    device_auth:
      - driver: cli
        platform: IOS
        only: '192.0.2.1'
        username: oliver
        password: letmein 
        ssh_master_opts:
          - "-o"
          - "StrictHostKeyChecking=no" 

# New Configuration

The `use_legacy_sshcollector` setting in `deployment.yml` will (if set to
`true`) force the `netdisco-sshcollector` script to continue to run, instead
of silenty exiting.

# Further Reading 

See the full documentation for the [device_auth
configuration](https://github.com/netdisco/netdisco/wiki/Configuration#code-device_auth-code)
