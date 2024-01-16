### how auto-update works for Extension Handler?

The Daemon is tasked with ensuring the continuous operation of the Extension Handler, and Extension Handler initiation depends on the value of AutoUpdate.Enabled.

_AutoUpdate.Enabled=y_</br>
1. Daemon picks up the highest version downloaded in the VM and starts that version of the Extension Handler.
2. The Extension Handler periodically checks for updates. Upon detection, it downloads the latest version and exits the process.

_AutoUpdate.Enabled=n_</br>
1. The Daemon picks up the version shipped with the image and starts that version of the Extension Handler.
2. The Extension Handler does not check for updates to download the latest version.

*New VMs*: New VMs initially start with the shipped version. Upon startup, if a higher version is available, the Extension Handler will promptly download and Daemon will install it.

*Existing VMs*: Existing VMs also periodically check for Extension Handler updates. Upon detection of an update, it will be downloaded and installed.

*NOTE*:
The version shipped with the image is managed by distro owners, and we do not have control over it.

### AutoUpdate.Enabled vs AutoUpdate.UpdateToLatestVersion

Both flags are intended to control the auto-update for the Extension Handler, but there is a crucial difference in behavior:

_AutoUpdate.Enabled:_
If set to 'n', it will roll back to the version shipped with the image.
Historically implemented in this way, and changing it may disrupt users accustomed to this behavior.

_AutoUpdate.UpdateToLatestVersion:_
If set to 'n', it will not update to the latest version but will not roll back to the version shipped with the image.
Introduced to address the need for users who want to control updates and stay on their current version until they choose to update.

Example, `waagent --version`
```shell
WALinuxAgent-2.2.53 running on ubuntu 18.04
Python: 3.8.2
Goal state agent: 2.9.1.1
```

Suppose the current version is 2.9.1.1, and the version shipped with the image is 2.2.53. A new version, 2.10.0.0, has been published.

`AutoUpdate.Enabled=y and AutoUpdate.UpdateToLatestVersion=y`<br/>
Update to the latest version (2.10.0.0)

`AutoUpdate.Enabled=y and AutoUpdate.UpdateToLatestVersion=n`<br/>
Stay on the current version (2.9.1.1)

`AutoUpdate.Enabled=n and AutoUpdate.UpdateToLatestVersion=y|n`<br/>
Roll back to the version (2.2.53)

This distinction allows users to have more control over updates, facilitating choices based on their preferences.
