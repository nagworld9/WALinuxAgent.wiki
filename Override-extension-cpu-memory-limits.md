* If you intend to override the resource limits of the extension, it's recommended to make modifications within the `/etc/systemd/system directory`. Unit files situated in this specific directory take precedence over those in other locations.

* Each extension will have a unit file created with the extension name if it is running with limits. The unit file will be under the Systemd unit location where system copies of unit files are generally kept. This path varies from distro to distro. The Guest Agent service is also located in the same place. One can check the agent service status, highlighted below for the Ubuntu distro.
<pre>
$ systemctl status walinuxagent
● walinuxagent.service - Azure Linux Agent
   Loaded: loaded (<b>/lib/systemd/system</b>/walinuxagent.service; enabled; vendor preset: enabled)
</pre>

* Extension unit file created like /lib/systemd/system/azure-vmextensions-{{extension-name}}.slice

* The publisher limits configured in above unit but to override that setting, you need to create a directory named after the unit file with `.d` appended on the end in the `/etc/systemd/system` path. So, for a unit called  `azure-vmextensions-{{extension-name}}.slice`, you need to create a directory as `azure-vmextensions-{{extension-name}}.slice.d` Within this directory a file ending with `.conf` can be used to override or extend the attributes of the system's unit file. 

* For instance, to override the CPU limit, you need to set the new limit with `CPUQuota` property like below in `.conf` file
```
[Slice]
CPUQuota={percentage}
```

* Run the reload to take new configuration

`# systemctl daemon-reload`

* Reference https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/system_administrators_guide/chap-managing_services_with_systemd