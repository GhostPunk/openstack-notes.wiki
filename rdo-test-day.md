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

```
$ sudo dnf update -y
OpenStack Mitaka Repository                     2.6 MB/s | 1.8 MB     00:00    
Last metadata expiration check: 0:00:01 ago on Wed Sep 28 16:18:35 2016.
Dependencies resolved.
================================================================================
 Package             Arch   Version                      Repository        Size
================================================================================
Upgrading:
 ipxe-roms-qemu      noarch 20160127-1.git6366fa7a.el7   openstack-mitaka 681 k
 iwl100-firmware     noarch 39.31.5.1-68.fc24            updates          155 k
 iwl1000-firmware    noarch 1:39.31.5.1-68.fc24          updates          218 k
 iwl105-firmware     noarch 18.168.6.1-68.fc24           updates          239 k
 iwl135-firmware     noarch 18.168.6.1-68.fc24           updates          248 k
 iwl2000-firmware    noarch 18.168.6.1-68.fc24           updates          242 k
 iwl2030-firmware    noarch 18.168.6.1-68.fc24           updates          251 k
 iwl3160-firmware    noarch 1:25.30.13.0-68.fc24         updates          1.4 M
 iwl3945-firmware    noarch 15.32.2.9-68.fc24            updates           93 k
 iwl4965-firmware    noarch 228.61.2.24-68.fc24          updates          106 k
 iwl5000-firmware    noarch 8.83.5.1_1-68.fc24           updates          299 k
 iwl5150-firmware    noarch 8.24.2.2-68.fc24             updates          152 k
 iwl6000-firmware    noarch 9.221.4.1-68.fc24            updates          172 k
 iwl6000g2a-firmware noarch 18.168.6.1-68.fc24           updates          315 k
 iwl6000g2b-firmware noarch 18.168.6.1-68.fc24           updates          315 k
 iwl6050-firmware    noarch 41.28.5.1-68.fc24            updates          248 k
 iwl7260-firmware    noarch 1:25.30.13.0-68.fc24         updates          3.9 M
 libertas-usb8388-firmware
                     noarch 2:20160923-68.git42ad5367.fc24
                                                         updates          118 k
 linux-firmware      noarch 20160923-68.git42ad5367.fc24 updates           37 M
 poppler             x86_64 0.41.0-3.fc24                updates          799 k
 poppler-glib        x86_64 0.41.0-3.fc24                updates          141 k
 poppler-utils       x86_64 0.41.0-3.fc24                updates          180 k

Transaction Summary
================================================================================
Upgrade  22 Packages

Total download size: 47 M
Downloading Packages:
(1/22): iwl100-firmware-39.31.5.1-67.fc24_39.31  73 kB/s |  17 kB     00:00    
(2/22): iwl1000-firmware-39.31.5.1-67.fc24_39.3  71 kB/s |  17 kB     00:00    
(3/22): iwl105-firmware-18.168.6.1-67.fc24_18.1  68 kB/s |  17 kB     00:00    
(4/22): iwl135-firmware-18.168.6.1-67.fc24_18.1 392 kB/s |  17 kB     00:00    
(5/22): iwl2000-firmware-18.168.6.1-67.fc24_18. 372 kB/s |  17 kB     00:00    
(6/22): iwl2030-firmware-18.168.6.1-67.fc24_18. 399 kB/s |  17 kB     00:00    
(7/22): iwl3160-firmware-25.30.13.0-67.fc24_25. 429 kB/s |  18 kB     00:00    
(8/22): iwl3945-firmware-15.32.2.9-67.fc24_15.3 407 kB/s |  17 kB     00:00    
(9/22): iwl4965-firmware-228.61.2.24-67.fc24_22 226 kB/s |  17 kB     00:00    
(10/22): iwl5000-firmware-8.83.5.1_1-67.fc24_8. 384 kB/s |  17 kB     00:00    
(11/22): iwl5150-firmware-8.24.2.2-67.fc24_8.24 369 kB/s |  17 kB     00:00    
(12/22): iwl6000-firmware-9.221.4.1-67.fc24_9.2 341 kB/s |  17 kB     00:00    
(13/22): iwl6000g2a-firmware-18.168.6.1-67.fc24 378 kB/s |  17 kB     00:00    
(14/22): iwl6000g2b-firmware-18.168.6.1-67.fc24 367 kB/s |  17 kB     00:00    
[DRPM] iwl100-firmware-39.31.5.1-67.fc24_39.31.5.1-68.fc24.noarch.drpm: done   
(15/22): iwl7260-firmware-25.30.13.0-67.fc24_25 499 kB/s |  20 kB     00:00    
(16/22): iwl6050-firmware-41.28.5.1-67.fc24_41. 379 kB/s |  17 kB     00:00    
(17/22): libertas-usb8388-firmware-20160816-67. 236 kB/s |  17 kB     00:00    
[DRPM] iwl105-firmware-18.168.6.1-67.fc24_18.168.6.1-68.fc24.noarch.drpm: done 
(18/22): poppler-0.41.0-2.fc24_0.41.0-3.fc24.x8 446 kB/s |  42 kB     00:00    
(19/22): poppler-glib-0.41.0-2.fc24_0.41.0-3.fc 343 kB/s |  26 kB     00:00    
(20/22): poppler-utils-0.41.0-3.fc24.x86_64.rpm 1.5 MB/s | 180 kB     00:00    
(21/22): ipxe-roms-qemu-20160127-1.git6366fa7a. 1.2 MB/s | 681 kB     00:00    
(22/22): linux-firmware-20160816-67.git7c3dfc0b 3.8 MB/s | 2.6 MB     00:00    
[DRPM] iwl1000-firmware-39.31.5.1-67.fc24_39.31.5.1-68.fc24.noarch.drpm: done  
[DRPM] iwl135-firmware-18.168.6.1-67.fc24_18.168.6.1-68.fc24.noarch.drpm: done 
[DRPM] iwl2000-firmware-18.168.6.1-67.fc24_18.168.6.1-68.fc24.noarch.drpm: done
[DRPM] iwl2030-firmware-18.168.6.1-67.fc24_18.168.6.1-68.fc24.noarch.drpm: done
[DRPM] iwl4965-firmware-228.61.2.24-67.fc24_228.61.2.24-68.fc24.noarch.drpm: done
[DRPM] iwl3945-firmware-15.32.2.9-67.fc24_15.32.2.9-68.fc24.noarch.drpm: done  
[DRPM] iwl5150-firmware-8.24.2.2-67.fc24_8.24.2.2-68.fc24.noarch.drpm: done    
[DRPM] iwl6000-firmware-9.221.4.1-67.fc24_9.221.4.1-68.fc24.noarch.drpm: done  
[DRPM] iwl5000-firmware-8.83.5.1_1-67.fc24_8.83.5.1_1-68.fc24.noarch.drpm: done
[DRPM] iwl6000g2a-firmware-18.168.6.1-67.fc24_18.168.6.1-68.fc24.noarch.drpm: done
[DRPM] iwl6000g2b-firmware-18.168.6.1-67.fc24_18.168.6.1-68.fc24.noarch.drpm: done
[DRPM] libertas-usb8388-firmware-20160816-67.git7c3dfc0b.fc24_20160923-68.git42ad5367.fc24.noarch.drpm: done                     
[DRPM] iwl6050-firmware-41.28.5.1-67.fc24_41.28.5.1-68.fc24.noarch.drpm: done  
[DRPM] poppler-glib-0.41.0-2.fc24_0.41.0-3.fc24.x86_64.drpm: done              
[DRPM] poppler-0.41.0-2.fc24_0.41.0-3.fc24.x86_64.drpm: done                   
[DRPM] iwl3160-firmware-25.30.13.0-67.fc24_25.30.13.0-68.fc24.noarch.drpm: done
[DRPM] iwl7260-firmware-25.30.13.0-67.fc24_25.30.13.0-68.fc24.noarch.drpm: done
[DRPM] linux-firmware-20160816-67.git7c3dfc0b.fc24_20160923-68.git42ad5367.fc24.noarch.drpm: done          
--------------------------------------------------------------------------------
Total                                           114 kB/s | 3.8 MB     00:34     
Delta RPMs reduced 47.3 MB of updates to 3.8 MB (91.1% saved)
warning: /var/cache/dnf/openstack-mitaka-f501cd7e97882365/packages/ipxe-roms-qemu-20160127-1.git6366fa7a.el7.noarch.rpm: Header V4 RSA/SHA1 Signature, key ID 764429e6: NOKEY
Importing GPG key 0x764429E6:
 Userid     : "CentOS Cloud SIG (http://wiki.centos.org/SpecialInterestGroup/Cloud) <security@centos.org>"
 Fingerprint: 736A F511 6D9C 40E2 AF6B 074B F9B9 FEE7 7644 29E6
 From       : /etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-SIG-Cloud
Key imported successfully
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Upgrading   : poppler-0.41.0-3.fc24.x86_64                               1/44 
  Upgrading   : poppler-utils-0.41.0-3.fc24.x86_64                         2/44 
  Upgrading   : poppler-glib-0.41.0-3.fc24.x86_64                          3/44 
  Upgrading   : linux-firmware-20160923-68.git42ad5367.fc24.noarch         4/44 
  Upgrading   : libertas-usb8388-firmware-2:20160923-68.git42ad5367.fc2    5/44 
  Upgrading   : iwl7260-firmware-1:25.30.13.0-68.fc24.noarch               6/44 
  Upgrading   : iwl6050-firmware-41.28.5.1-68.fc24.noarch                  7/44 
  Upgrading   : iwl6000g2b-firmware-18.168.6.1-68.fc24.noarch              8/44 
  Upgrading   : iwl6000g2a-firmware-18.168.6.1-68.fc24.noarch              9/44 
  Upgrading   : iwl6000-firmware-9.221.4.1-68.fc24.noarch                 10/44 
  Upgrading   : iwl5150-firmware-8.24.2.2-68.fc24.noarch                  11/44 
  Upgrading   : iwl5000-firmware-8.83.5.1_1-68.fc24.noarch                12/44 
  Upgrading   : iwl4965-firmware-228.61.2.24-68.fc24.noarch               13/44 
  Upgrading   : iwl3945-firmware-15.32.2.9-68.fc24.noarch                 14/44 
  Upgrading   : iwl3160-firmware-1:25.30.13.0-68.fc24.noarch              15/44 
  Upgrading   : iwl2030-firmware-18.168.6.1-68.fc24.noarch                16/44 
  Upgrading   : iwl2000-firmware-18.168.6.1-68.fc24.noarch                17/44 
  Upgrading   : iwl135-firmware-18.168.6.1-68.fc24.noarch                 18/44 
  Upgrading   : iwl105-firmware-18.168.6.1-68.fc24.noarch                 19/44 
  Upgrading   : iwl1000-firmware-1:39.31.5.1-68.fc24.noarch               20/44 
  Upgrading   : iwl100-firmware-39.31.5.1-68.fc24.noarch                  21/44 
  Upgrading   : ipxe-roms-qemu-20160127-1.git6366fa7a.el7.noarch          22/44 
  Cleanup     : linux-firmware-20160816-67.git7c3dfc0b.fc24.noarch        23/44 
  Cleanup     : libertas-usb8388-firmware-2:20160816-67.git7c3dfc0b.fc2   24/44 
  Cleanup     : iwl7260-firmware-1:25.30.13.0-67.fc24.noarch              25/44 
  Cleanup     : iwl6050-firmware-41.28.5.1-67.fc24.noarch                 26/44 
  Cleanup     : iwl6000g2b-firmware-18.168.6.1-67.fc24.noarch             27/44 
  Cleanup     : iwl6000g2a-firmware-18.168.6.1-67.fc24.noarch             28/44 
  Cleanup     : iwl6000-firmware-9.221.4.1-67.fc24.noarch                 29/44 
  Cleanup     : iwl5150-firmware-8.24.2.2-67.fc24.noarch                  30/44 
  Cleanup     : iwl5000-firmware-8.83.5.1_1-67.fc24.noarch                31/44 
  Cleanup     : iwl4965-firmware-228.61.2.24-67.fc24.noarch               32/44 
  Cleanup     : iwl3945-firmware-15.32.2.9-67.fc24.noarch                 33/44 
  Cleanup     : iwl3160-firmware-1:25.30.13.0-67.fc24.noarch              34/44 
  Cleanup     : iwl2030-firmware-18.168.6.1-67.fc24.noarch                35/44 
  Cleanup     : iwl2000-firmware-18.168.6.1-67.fc24.noarch                36/44 
  Cleanup     : iwl135-firmware-18.168.6.1-67.fc24.noarch                 37/44 
  Cleanup     : iwl105-firmware-18.168.6.1-67.fc24.noarch                 38/44 
  Cleanup     : iwl1000-firmware-1:39.31.5.1-67.fc24.noarch               39/44 
  Cleanup     : iwl100-firmware-39.31.5.1-67.fc24.noarch                  40/44 
  Cleanup     : ipxe-roms-qemu-20150821-3.git4e03af8.fc24.noarch          41/44 
  Cleanup     : poppler-glib-0.41.0-2.fc24.x86_64                         42/44 
  Cleanup     : poppler-utils-0.41.0-2.fc24.x86_64                        43/44 
  Cleanup     : poppler-0.41.0-2.fc24.x86_64                              44/44 
  Verifying   : ipxe-roms-qemu-20160127-1.git6366fa7a.el7.noarch           1/44 
  Verifying   : iwl100-firmware-39.31.5.1-68.fc24.noarch                   2/44 
  Verifying   : iwl1000-firmware-1:39.31.5.1-68.fc24.noarch                3/44 
  Verifying   : iwl105-firmware-18.168.6.1-68.fc24.noarch                  4/44 
  Verifying   : iwl135-firmware-18.168.6.1-68.fc24.noarch                  5/44 
  Verifying   : iwl2000-firmware-18.168.6.1-68.fc24.noarch                 6/44 
  Verifying   : iwl2030-firmware-18.168.6.1-68.fc24.noarch                 7/44 
  Verifying   : iwl3160-firmware-1:25.30.13.0-68.fc24.noarch               8/44 
  Verifying   : iwl3945-firmware-15.32.2.9-68.fc24.noarch                  9/44 
  Verifying   : iwl4965-firmware-228.61.2.24-68.fc24.noarch               10/44 
  Verifying   : iwl5000-firmware-8.83.5.1_1-68.fc24.noarch                11/44 
  Verifying   : iwl5150-firmware-8.24.2.2-68.fc24.noarch                  12/44 
  Verifying   : iwl6000-firmware-9.221.4.1-68.fc24.noarch                 13/44 
  Verifying   : iwl6000g2a-firmware-18.168.6.1-68.fc24.noarch             14/44 
  Verifying   : iwl6000g2b-firmware-18.168.6.1-68.fc24.noarch             15/44 
  Verifying   : iwl6050-firmware-41.28.5.1-68.fc24.noarch                 16/44 
  Verifying   : iwl7260-firmware-1:25.30.13.0-68.fc24.noarch              17/44 
  Verifying   : libertas-usb8388-firmware-2:20160923-68.git42ad5367.fc2   18/44 
  Verifying   : linux-firmware-20160923-68.git42ad5367.fc24.noarch        19/44 
  Verifying   : poppler-0.41.0-3.fc24.x86_64                              20/44 
  Verifying   : poppler-utils-0.41.0-3.fc24.x86_64                        21/44 
  Verifying   : poppler-glib-0.41.0-3.fc24.x86_64                         22/44 
  Verifying   : ipxe-roms-qemu-20150821-3.git4e03af8.fc24.noarch          23/44 
  Verifying   : iwl100-firmware-39.31.5.1-67.fc24.noarch                  24/44 
  Verifying   : iwl1000-firmware-1:39.31.5.1-67.fc24.noarch               25/44 
  Verifying   : iwl105-firmware-18.168.6.1-67.fc24.noarch                 26/44 
  Verifying   : iwl135-firmware-18.168.6.1-67.fc24.noarch                 27/44 
  Verifying   : iwl2000-firmware-18.168.6.1-67.fc24.noarch                28/44 
  Verifying   : iwl2030-firmware-18.168.6.1-67.fc24.noarch                29/44 
  Verifying   : iwl3160-firmware-1:25.30.13.0-67.fc24.noarch              30/44 
  Verifying   : iwl3945-firmware-15.32.2.9-67.fc24.noarch                 31/44 
  Verifying   : iwl4965-firmware-228.61.2.24-67.fc24.noarch               32/44 
  Verifying   : iwl5000-firmware-8.83.5.1_1-67.fc24.noarch                33/44 
  Verifying   : iwl5150-firmware-8.24.2.2-67.fc24.noarch                  34/44 
  Verifying   : iwl6000-firmware-9.221.4.1-67.fc24.noarch                 35/44 
  Verifying   : iwl6000g2a-firmware-18.168.6.1-67.fc24.noarch             36/44 
  Verifying   : iwl6000g2b-firmware-18.168.6.1-67.fc24.noarch             37/44 
  Verifying   : iwl6050-firmware-41.28.5.1-67.fc24.noarch                 38/44 
  Verifying   : iwl7260-firmware-1:25.30.13.0-67.fc24.noarch              39/44 
  Verifying   : libertas-usb8388-firmware-2:20160816-67.git7c3dfc0b.fc2   40/44 
  Verifying   : linux-firmware-20160816-67.git7c3dfc0b.fc24.noarch        41/44 
  Verifying   : poppler-0.41.0-2.fc24.x86_64                              42/44 
  Verifying   : poppler-glib-0.41.0-2.fc24.x86_64                         43/44 
  Verifying   : poppler-utils-0.41.0-2.fc24.x86_64                        44/44 

Upgraded:
  ipxe-roms-qemu.noarch 20160127-1.git6366fa7a.el7                              
  iwl100-firmware.noarch 39.31.5.1-68.fc24                                      
  iwl1000-firmware.noarch 1:39.31.5.1-68.fc24                                   
  iwl105-firmware.noarch 18.168.6.1-68.fc24                                     
  iwl135-firmware.noarch 18.168.6.1-68.fc24                                     
  iwl2000-firmware.noarch 18.168.6.1-68.fc24                                    
  iwl2030-firmware.noarch 18.168.6.1-68.fc24                                    
  iwl3160-firmware.noarch 1:25.30.13.0-68.fc24                                  
  iwl3945-firmware.noarch 15.32.2.9-68.fc24                                     
  iwl4965-firmware.noarch 228.61.2.24-68.fc24                                   
  iwl5000-firmware.noarch 8.83.5.1_1-68.fc24                                    
  iwl5150-firmware.noarch 8.24.2.2-68.fc24                                      
  iwl6000-firmware.noarch 9.221.4.1-68.fc24                                     
  iwl6000g2a-firmware.noarch 18.168.6.1-68.fc24                                 
  iwl6000g2b-firmware.noarch 18.168.6.1-68.fc24                                 
  iwl6050-firmware.noarch 41.28.5.1-68.fc24                                     
  iwl7260-firmware.noarch 1:25.30.13.0-68.fc24                                  
  libertas-usb8388-firmware.noarch 2:20160923-68.git42ad5367.fc24               
  linux-firmware.noarch 20160923-68.git42ad5367.fc24                            
  poppler.x86_64 0.41.0-3.fc24                                                  
  poppler-glib.x86_64 0.41.0-3.fc24                                             
  poppler-utils.x86_64 0.41.0-3.fc24                                            

Complete!
```

```
$ sudo dnf install -y openstack-packstack
```
