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