### Newton RC Test Day

- https://www.rdoproject.org/testday/newton/rc/

* Fedora 24

```
$ sudo dnf -y install https://rdoproject.org/repos/openstack-newton/rdo-release-newton.rpm

Fedora 24 - x86_64 - Updates                     15 MB/s |  16 MB     00:01    
Last metadata expiration check: 0:00:09 ago on Wed Sep 28 16:04:29 2016.
Dependencies resolved.
================================================================================
 Package             Arch           Version          Repository            Size
================================================================================
Installing:
 rdo-release         noarch         newton-2         @commandline         4.9 k

Transaction Summary
================================================================================
Install  1 Package

Total size: 4.9 k
Installed size: 3.0 k
Downloading Packages:
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Installing  : rdo-release-newton-2.noarch                                 1/1 
  Verifying   : rdo-release-newton-2.noarch                                 1/1 

Installed:
  rdo-release.noarch newton-2                                                   

Complete!
```

- https://www.rdoproject.org/install/quickstart/#Step_2:_Install_Packstack_Installer

```
$ cat /etc/environment 
LANG=en_US.utf-8
LC_ALL=en_US.utf-8
```

```
$ sudo systemctl disable firewalld
Removed symlink /etc/systemd/system/basic.target.wants/firewalld.service.
Removed symlink /etc/systemd/system/dbus-org.fedoraproject.FirewallD1.service.

$ sudo systemctl disable firewalld

$ sudo systemctl disable NetworkManager
Removed symlink /etc/systemd/system/multi-user.target.wants/NetworkManager.service.
Removed symlink /etc/systemd/system/dbus-org.freedesktop.nm-dispatcher.service.
Removed symlink /etc/systemd/system/dbus-org.freedesktop.NetworkManager.service.

$ sudo systemctl stop NetworkManager

$ sudo systemctl enable network
network.service is not a native service, redirecting to systemd-sysv-install
Executing /usr/lib/systemd/systemd-sysv-install enable network

$ sudo systemctl start network
Job for network.service failed because the control process exited with error code. See "systemctl status network.service" and "journalctl -xe" for details.
```

```
$ sudo dnf install -y https://www.rdoproject.org/repos/rdo-release.rpm' (see 'man yum2dnf')

Last metadata expiration check: 0:04:48 ago on Wed Sep 28 16:12:13 2016.
Dependencies resolved.
================================================================================
 Package             Arch           Version          Repository            Size
================================================================================
Downgrading:
 rdo-release         noarch         mitaka-5         @commandline         3.7 k

Transaction Summary
================================================================================
Downgrade  1 Package

Total size: 3.7 k
Downloading Packages:
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Downgrading : rdo-release-mitaka-5.noarch                                 1/2 
  Erasing     : rdo-release-newton-2.noarch                                 2/2 
  Verifying   : rdo-release-mitaka-5.noarch                                 1/2 
  Verifying   : rdo-release-newton-2.noarch                                 2/2 

Downgraded:
  rdo-release.noarch mitaka-5                                                   

Complete!
```