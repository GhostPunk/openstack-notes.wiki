* Use non-cirros image with devstack for the first time:

  - https://www.mirantis.com/blog/openstack-user-tip-add-new-image-openstack/
  - https://developer.rackspace.com/blog/spinning-up-your-first-instance-on-rackspace-private-cloud/
  - http://docs.openstack.org/user-guide/dashboard_launch_instances.html
  - http://docs.openstack.org/admin-guide/compute-admin-password-injection.html
  - https://isurues.wordpress.com/tag/devstack/
  - http://docs.openstack.org/openstack-ops/content/security_groups.html

* Add an image via the dashboard
```
$ nova image-show ubuntu
+----------------------+--------------------------------------+
| Property             | Value                                |
+----------------------+--------------------------------------+
| OS-EXT-IMG-SIZE:size | 259392000                            |
| created              | 2016-03-29T15:24:31Z                 |
| id                   | bc27cbf6-14c5-4a40-a73b-d6ced96488da |
| minDisk              | 0                                    |
| minRam               | 0                                    |
| name                 | ubuntu                               |
| progress             | 100                                  |
| status               | ACTIVE                               |
| updated              | 2016-03-29T15:24:37Z                 |
+----------------------+--------------------------------------+
```

* Add a keypair via the dashboard

```
$ ssh-keygen -t rsa -f devstack.key

(add public key to dashboard)

$ nova keypair-list
+----------+------+-------------------------------------------------+
| Name     | Type | Fingerprint                                     |
+----------+------+-------------------------------------------------+
| devstack | ssh  | 37:14:e2:4c:b4:42:82:1e:ea:04:0f:88:31:88:2d:ae |
+----------+------+-------------------------------------------------+
```

* Add a security group rule via the dashboard
```
$ nova secgroup-list
+----+---------+-------------+
| Id | Name    | Description |
+----+---------+-------------+
| 1  | default | default     |
+----+---------+-------------+

$ nova secgroup-list-rules default
+-------------+-----------+---------+-----------+--------------+
| IP Protocol | From Port | To Port | IP Range  | Source Group |
+-------------+-----------+---------+-----------+--------------+
| tcp         | 22        | 22      | 0.0.0.0/0 |              |
+-------------+-----------+---------+-----------+--------------+
```

* Launch instance via the dashboard
```
$ nova show instance-abc
+--------------------------------------+----------------------------------------------------------+
| Property                             | Value                                                    |
+--------------------------------------+----------------------------------------------------------+
| OS-DCF:diskConfig                    | AUTO                                                     |
| OS-EXT-AZ:availability_zone          | nova                                                     |
| OS-EXT-SRV-ATTR:host                 | localhost.localdomain                                    |
| OS-EXT-SRV-ATTR:hostname             | instance-abc                                             |
| OS-EXT-SRV-ATTR:hypervisor_hostname  | localhost.localdomain                                    |
| OS-EXT-SRV-ATTR:instance_name        | instance-00000001                                        |
| OS-EXT-SRV-ATTR:kernel_id            |                                                          |
| OS-EXT-SRV-ATTR:launch_index         | 0                                                        |
| OS-EXT-SRV-ATTR:ramdisk_id           |                                                          |
| OS-EXT-SRV-ATTR:reservation_id       | r-6cz96tt5                                               |
| OS-EXT-SRV-ATTR:root_device_name     | /dev/vda                                                 |
| OS-EXT-SRV-ATTR:user_data            | -                                                        |
| OS-EXT-STS:power_state               | 1                                                        |
| OS-EXT-STS:task_state                | -                                                        |
| OS-EXT-STS:vm_state                  | active                                                   |
| OS-SRV-USG:launched_at               | 2016-03-29T15:53:35.000000                               |
| OS-SRV-USG:terminated_at             | -                                                        |
| accessIPv4                           |                                                          |
| accessIPv6                           |                                                          |
| config_drive                         | True                                                     |
| created                              | 2016-03-29T15:52:41Z                                     |
| description                          | instance-abc                                             |
| flavor                               | m1.nano (42)                                             |
| hostId                               | 2ca76a1133d5b9ede8bc79e38596b1c6dadd150d1d2bbf2e770bf612 |
| host_status                          | UP                                                       |
| id                                   | 0f294687-bd82-453a-b0cd-c16495ab5020                     |
| image                                | ubuntu (bc27cbf6-14c5-4a40-a73b-d6ced96488da)            |
| key_name                             | devstack                                                 |
| locked                               | False                                                    |
| metadata                             | {}                                                       |
| name                                 | instance-abc                                             |
| os-extended-volumes:volumes_attached | []                                                       |
| private network                      | 10.0.0.2                                                 |
| progress                             | 0                                                        |
| security_groups                      | default                                                  |
| status                               | ACTIVE                                                   |
| tenant_id                            | 1dafdc28eced46bea0b4ef3fd1a19954                         |
| updated                              | 2016-03-29T15:53:35Z                                     |
| user_id                              | e2b98906b1a0432bb892ae37ca89b2fe                         |
+--------------------------------------+----------------------------------------------------------+
```

* SSH to the instance:
```
$ ssh -i devstack.key ubuntu@10.0.0.2
ssh_dispatch_run_fatal: Connection reset by peer
```

* Hmmm... this warning appears in the instance logs
```
ubuntu login: Cloud-init v. 0.7.5 running 'modules:final' at Thu, 14 Apr 2016 15:43:38 +0000. Up 748.52 seconds.
2016-04-14 15:43:43,647 - util.py[WARNING]: Running ssh-authkey-fingerprints (<module 'cloudinit.config.cc_ssh_authkey_fingerprints' from '/usr/lib/python2.7/dist-packages/cloudinit/config/cc_ssh_authkey_fingerprints.pyc'>) failed
```