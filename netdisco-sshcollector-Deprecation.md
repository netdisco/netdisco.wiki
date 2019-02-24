# Deprecation Notice

The standalone `bin/netdisco-sshcollector` utility will be removed from Netdisco in a future release. It has become obsolete since the regular Arpnip backend worker can now also execute SSH-based jobs. This removes the need of having a separate cronjob outside of the schedule in deployment.yml, thus streamlining the whole experience.

# Migration steps

To start using the Arpnip backend worker to collect information, you need to convert your `sshcollector:` entries in `deployment.yml` to `device_auth` entries:

     sshcollector:
       - ip: '192.0.2.1'
         user: oliver
         password: letmein
         platform: IOS

becomes

    device_auth:
      - tag: sshcollector
        driver: cli
        platform: IOS
        only:
            - '192.0.2.1'
        username: oliver
        password: letmein

And that's it! Now executing `netdisco-do arpnip -D -d 192.0.2.1` should log a successful SSH connection to your device, and fully replace `netdisco-sshcollector`.

# Incompatible Changes

`netdisco-sshcollector` had strict host key checking disabled. This is not a best practice and should be avoided. However if you relied on it, the above block should be 

    device_auth:
      - tag: sshcollector
        driver: cli
        platform: IOS
        only:
            - '192.0.2.1'
        username: oliver
        password: letmein 
        ssh_master_opts:
          - "-o"
          - "StrictHostKeyChecking=no" 

instead. 

# Further Reading 

See the full documentation for the [device_auth stanza](https://github.com/netdisco/netdisco/wiki/Configuration#code-device_auth-code)

