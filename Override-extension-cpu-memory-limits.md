* If you intend to override resource limits of the extension, it's recommended to make change modification with in the `/etc/systemd/system` directory. Unit files situated in this specific directory take precedence over those in other locations.

* Each extension will have a unit file created with the extension name if they are running with limits. The unit file will be under Systemd unit location where systems copy of unit files are generally kept. This path varies from distro to distro. Guest Agent service also located in same place. One can check from agent service status- highlighted below for ubuntu distro.
<pre>
$ systemctl status walinuxagent
● walinuxagent.service - Azure Linux Agent
   Loaded: loaded (<b>/lib/systemd/system</b>/walinuxagent.service; enabled; vendor preset: enabled)
</pre>

* Extension unit file created like /lib/systemd/system/azure-vmextensions-{{extension-name}}.slice

* The publisher limits configured in above unit but to override that setting, you need to create a directory named after the unit file with `.d` appended on the end in the `/etc/systemd/system` path. So far a unit called  `azure-vmextensions-{{extension-name}}.slice`, you need to create a directory as `azure-vmextensions-{{extension-name}}.slice.d` Within this directory a file ending with `.conf` can be used to override or extend the attributes of the system's unit file. 

* For instance, to override the CPU limit, you need to set the new limit with `CPUQuota` property like below in `.conf` file
```
[Slice]
CPUQuota={percentage}
```

* Run the reload to take new configuration

`# systemctl daemon-reload`

* Reference https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/system_administrators_guide/chap-managing_services_with_systemd