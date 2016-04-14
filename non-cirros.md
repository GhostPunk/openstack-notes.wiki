* Use non-cirros image with devstack for the first time:

  - https://www.mirantis.com/blog/openstack-user-tip-add-new-image-openstack/
  - https://developer.rackspace.com/blog/spinning-up-your-first-instance-on-rackspace-private-cloud/
  - http://docs.openstack.org/user-guide/dashboard_launch_instances.html
  - http://docs.openstack.org/admin-guide/compute-admin-password-injection.html
  - https://isurues.wordpress.com/tag/devstack/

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

Old Notes
=========

```
$ nova image-show ubuntu
+----------------------+--------------------------------------+
| Property             | Value                                |
+----------------------+--------------------------------------+
| OS-EXT-IMG-SIZE:size | 259392000                            |
| created              | 2016-03-29T15:04:58Z                 |
| id                   | 13b2ec30-4714-4e08-9455-023f04535a7d |
| minDisk              | 0                                    |
| minRam               | 0                                    |
| name                 | ubuntu                               |
| progress             | 100                                  |
| status               | ACTIVE                               |
| updated              | 2016-03-29T15:05:05Z                 |
+----------------------+--------------------------------------+
```

```
$ nova keypair-list
+----------+------+-------------------------------------------------+
| Name     | Type | Fingerprint                                     |
+----------+------+-------------------------------------------------+
| devstack | ssh  | 9c:b7:81:13:4a:71:9f:4d:10:cf:8d:f4:6f:5d:f5:84 |
+----------+------+-------------------------------------------------+
```

```
$ nova show instance-5
+--------------------------------------+----------------------------------------------------------+
| Property                             | Value                                                    |
+--------------------------------------+----------------------------------------------------------+
| OS-DCF:diskConfig                    | AUTO                                                     |
| OS-EXT-AZ:availability_zone          | nova                                                     |
| OS-EXT-SRV-ATTR:host                 | localhost.localdomain                                    |
| OS-EXT-SRV-ATTR:hostname             | instance-5                                               |
| OS-EXT-SRV-ATTR:hypervisor_hostname  | localhost.localdomain                                    |
| OS-EXT-SRV-ATTR:instance_name        | instance-00000005                                        |
| OS-EXT-SRV-ATTR:kernel_id            |                                                          |
| OS-EXT-SRV-ATTR:launch_index         | 0                                                        |
| OS-EXT-SRV-ATTR:ramdisk_id           |                                                          |
| OS-EXT-SRV-ATTR:reservation_id       | r-f924li0j                                               |
| OS-EXT-SRV-ATTR:root_device_name     | /dev/vda                                                 |
| OS-EXT-SRV-ATTR:user_data            | -                                                        |
| OS-EXT-STS:power_state               | 1                                                        |
| OS-EXT-STS:task_state                | -                                                        |
| OS-EXT-STS:vm_state                  | active                                                   |
| OS-SRV-USG:launched_at               | 2016-03-29T19:47:00.000000                               |
| OS-SRV-USG:terminated_at             | -                                                        |
| accessIPv4                           |                                                          |
| accessIPv6                           |                                                          |
| config_drive                         | True                                                     |
| created                              | 2016-03-29T19:46:50Z                                     |
| description                          | instance-5                                               |
| flavor                               | m1.nano (42)                                             |
| hostId                               | 2ca76a1133d5b9ede8bc79e38596b1c6dadd150d1d2bbf2e770bf612 |
| host_status                          | UP                                                       |
| id                                   | 94cd7ce5-c54d-4f12-8492-678d8d0ac116                     |
| image                                | ubuntu (13b2ec30-4714-4e08-9455-023f04535a7d)            |
| key_name                             | devstack                                                 |
| locked                               | False                                                    |
| metadata                             | {}                                                       |
| name                                 | instance-5                                               |
| os-extended-volumes:volumes_attached | []                                                       |
| private network                      | 10.0.0.3                                                 |
| progress                             | 0                                                        |
| security_groups                      | default                                                  |
| status                               | ACTIVE                                                   |
| tenant_id                            | 1dafdc28eced46bea0b4ef3fd1a19954                         |
| updated                              | 2016-03-29T19:47:00Z                                     |
| user_id                              | e2b98906b1a0432bb892ae37ca89b2fe                         |
+--------------------------------------+----------------------------------------------------------+
```

```
$ ssh -i devstack.pub ubuntu@10.0.0.3
ssh: connect to host 10.0.0.3 port 22: Connection refused
```

- Hmmmm... try injecting a password (actually, that's probably not going to work - see note about Ubuntu Cloud Images)

```
[[local|localrc]]
DEST=/opt/stack/
LOGDIR=$DEST/logs
LOGFILE=$LOGDIR/stack.sh.log
RABBIT_PASSWORD=123456
MYSQL_PASSWORD=123456
SERVICE_TOKEN=123456
SERVICE_PASSWORD=123456
ADMIN_PASSWORD=123456
DATABASE_QUERY_LOGGING=True

[[post-config|$NOVA_CONF]]
[libvirt]
inject_password=true
```