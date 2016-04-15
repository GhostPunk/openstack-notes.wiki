* Use non-cirros image with devstack for the first time:

  - https://www.mirantis.com/blog/openstack-user-tip-add-new-image-openstack/
  - https://developer.rackspace.com/blog/spinning-up-your-first-instance-on-rackspace-private-cloud/
  - http://docs.openstack.org/user-guide/dashboard_launch_instances.html
  - http://docs.openstack.org/admin-guide/compute-admin-password-injection.html
  - https://isurues.wordpress.com/tag/devstack/
  - http://docs.openstack.org/openstack-ops/content/security_groups.html
  - http://blog.yarwood.me.uk/2014/07/10/devstack-getting-started-with-devstack-on-fedora-20/
  - https://getfedora.org/cloud/download/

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

* Try again with a different ubuntu image
```
$ ssh -i devstack.key ubuntu@10.0.0.3
ssh: connect to host 10.0.0.3 port 22: No route to host
```

* Try again with a fedora image...
```
]$ nova image-list
+--------------------------------------+---------------------------------+--------+--------+
| ID                                   | Name                            | Status | Server |
+--------------------------------------+---------------------------------+--------+--------+
| 728ab5f3-223f-4163-80df-a63100e70af3 | cirros-0.3.4-x86_64-uec         | ACTIVE |        |
| 0044745f-a6d7-43fe-8980-f85e6ed21557 | cirros-0.3.4-x86_64-uec-kernel  | ACTIVE |        |
| 7129f483-42fe-4612-b16b-37bbba67a40b | cirros-0.3.4-x86_64-uec-ramdisk | ACTIVE |        |
| 2b783b13-44ea-490a-b5e6-af67e3e6faa8 | fedora                          | ACTIVE |        |
| bc27cbf6-14c5-4a40-a73b-d6ced96488da | ubuntu                          | ACTIVE |        |
| 31d20334-bf35-40c7-8555-638ec3860922 | ubuntu-2                        | ACTIVE |        |
+--------------------------------------+---------------------------------+--------+--------+
```

```
$ nova show instance-friday
+--------------------------------------+----------------------------------------------------------+
| Property                             | Value                                                    |
+--------------------------------------+----------------------------------------------------------+
| OS-DCF:diskConfig                    | AUTO                                                     |
| OS-EXT-AZ:availability_zone          | nova                                                     |
| OS-EXT-SRV-ATTR:host                 | localhost.localdomain                                    |
| OS-EXT-SRV-ATTR:hostname             | instance-friday                                          |
| OS-EXT-SRV-ATTR:hypervisor_hostname  | localhost.localdomain                                    |
| OS-EXT-SRV-ATTR:instance_name        | instance-00000003                                        |
| OS-EXT-SRV-ATTR:kernel_id            |                                                          |
| OS-EXT-SRV-ATTR:launch_index         | 0                                                        |
| OS-EXT-SRV-ATTR:ramdisk_id           |                                                          |
| OS-EXT-SRV-ATTR:reservation_id       | r-ds73ptvd                                               |
| OS-EXT-SRV-ATTR:root_device_name     | /dev/vda                                                 |
| OS-EXT-SRV-ATTR:user_data            | -                                                        |
| OS-EXT-STS:power_state               | 1                                                        |
| OS-EXT-STS:task_state                | -                                                        |
| OS-EXT-STS:vm_state                  | active                                                   |
| OS-SRV-USG:launched_at               | 2016-03-29T17:28:44.000000                               |
| OS-SRV-USG:terminated_at             | -                                                        |
| accessIPv4                           |                                                          |
| accessIPv6                           |                                                          |
| config_drive                         | True                                                     |
| created                              | 2016-03-29T17:28:15Z                                     |
| description                          | instance-friday                                          |
| flavor                               | m1.nano (42)                                             |
| hostId                               | 2ca76a1133d5b9ede8bc79e38596b1c6dadd150d1d2bbf2e770bf612 |
| host_status                          | UP                                                       |
| id                                   | 2a78f483-7105-4e59-9e29-5c536878d8c2                     |
| image                                | fedora (2b783b13-44ea-490a-b5e6-af67e3e6faa8)            |
| key_name                             | devstack                                                 |
| locked                               | False                                                    |
| metadata                             | {}                                                       |
| name                                 | instance-friday                                          |
| os-extended-volumes:volumes_attached | []                                                       |
| private network                      | 10.0.0.4                                                 |
| progress                             | 0                                                        |
| security_groups                      | default                                                  |
| status                               | ACTIVE                                                   |
| tenant_id                            | 1dafdc28eced46bea0b4ef3fd1a19954                         |
| updated                              | 2016-03-29T17:28:44Z                                     |
| user_id                              | e2b98906b1a0432bb892ae37ca89b2fe                         |
+--------------------------------------+----------------------------------------------------------+
```

```
$ ssh -i devstack.key fedora@10.0.0.4
ssh: connect to host 10.0.0.4 port 22: No route to host
```

* Does cirros still work for me? Yup.

```
$ ssh cirros@10.0.0.5
The authenticity of host '10.0.0.5 (10.0.0.5)' can't be established.
RSA key fingerprint is SHA256:3Q9U9XCjPaGl6n60X22YU6qez1fCxvRNwrDnb3rtbg0.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '10.0.0.5' (RSA) to the list of known hosts.
cirros@10.0.0.5's password: 
$
```

* How about a new keypair, and a new instance?

```
$ nova list
+--------------------------------------+----------------------+--------+------------+-------------+------------------+
| ID                                   | Name                 | Status | Task State | Power State | Networks         |
+--------------------------------------+----------------------+--------+------------+-------------+------------------+
| 60cbdbd6-44e8-494c-8a10-f03728e444c3 | instance-new-keypair | ACTIVE | -          | Running     | private=10.0.0.6 |
+--------------------------------------+----------------------+--------+------------+-------------+------------------+

$ ssh -i keypair2.pem fedora@10.0.0.6
ssh: connect to host 10.0.0.6 port 22: No route to host
```

No dice...

diana is a dum-dum :(

* Wrong flavor?
  - nano (1, 64 MB, 0 GB): kernel panic (OOM)
  - tiny (1, 512 MB, 1 GB): disk too small error
  - small (1, 2 GB, 20 GB): No valid host was found

```
    No valid host was found. There are not enough hosts available.
File "/opt/stack/nova/nova/conductor/manager.py", line 419, in build_instances context, request_spec, filter_properties) 
File "/opt/stack/nova/nova/conductor/manager.py", line 465, in _schedule_instances hosts = self.scheduler_client.select_destinations(context, spec_obj) 
File "/opt/stack/nova/nova/scheduler/utils.py", line 372, in wrapped return func(*args, **kwargs)
File "/opt/stack/nova/nova/scheduler/client/__init__.py", line 51, in select_destinations return self.queryclient.select_destinations(context, spec_obj) 
File "/opt/stack/nova/nova/scheduler/client/__init__.py", line 37, in __run_method return getattr(self.instance, __name)(*args, **kwargs) 
File "/opt/stack/nova/nova/scheduler/client/query.py", line 32, in select_destinations return self.scheduler_rpcapi.select_destinations(context, spec_obj) 
File "/opt/stack/nova/nova/scheduler/rpcapi.py", line 126, in select_destinations return cctxt.call(ctxt, 'select_destinations', **msg_args) 
File "/usr/lib/python2.7/site-packages/oslo_messaging/rpc/client.py", line 158, in call retry=self.retry)
File "/usr/lib/python2.7/site-packages/oslo_messaging/transport.py", line 90, in _send timeout=timeout, retry=retry) File "/usr/lib/python2.7/site-packages/oslo_messaging/_drivers/amqpdriver.py", line 470, in send retry=retry)
File "/usr/lib/python2.7/site-packages/oslo_messaging/_drivers/amqpdriver.py", line 461, in _send raise result 
```

* Create custom flavor via the dashboard
```
$ nova flavor-list
+--------------------------------------+-----------+-----------+------+-----------+------+-------+-------------+-----------+
| ID                                   | Name      | Memory_MB | Disk | Ephemeral | Swap | VCPUs | RXTX_Factor | Is_Public |
+--------------------------------------+-----------+-----------+------+-----------+------+-------+-------------+-----------+
| 1                                    | m1.tiny   | 512       | 1    | 0         |      | 1     | 1.0         | True      |
| 2                                    | m1.small  | 2048      | 20   | 0         |      | 1     | 1.0         | True      |
| 3                                    | m1.medium | 4096      | 40   | 0         |      | 2     | 1.0         | True      |
| 4                                    | m1.large  | 8192      | 80   | 0         |      | 4     | 1.0         | True      |
| 42                                   | m1.nano   | 64        | 0    | 0         |      | 1     | 1.0         | True      |
| 5                                    | m1.xlarge | 16384     | 160  | 0         |      | 8     | 1.0         | True      |
| 84                                   | m1.micro  | 128       | 0    | 0         |      | 1     | 1.0         | True      |
| d8f7d586-6f60-4be3-9e42-ce9830883f24 | flavor-99 | 1024      | 5    | 0         |      | 1     | 1.0         | True      |
+--------------------------------------+-----------+-----------+------+-----------+------+-------+-------------+-----------+

$ nova flavor-show flavor-99 
+----------------------------+--------------------------------------+
| Property                   | Value                                |
+----------------------------+--------------------------------------+
| OS-FLV-DISABLED:disabled   | False                                |
| OS-FLV-EXT-DATA:ephemeral  | 0                                    |
| disk                       | 5                                    |
| extra_specs                | {}                                   |
| id                         | d8f7d586-6f60-4be3-9e42-ce9830883f24 |
| name                       | flavor-99                            |
| os-flavor-access:is_public | True                                 |
| ram                        | 1024                                 |
| rxtx_factor                | 1.0                                  |
| swap                       |                                      |
| vcpus                      | 1                                    |
+----------------------------+--------------------------------------+
```

Nope: http://paste.openstack.org/show/494271/

```
$ nova show instance-99    
+--------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| Property                             | Value                                                                                                                                                                                     |
+--------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| OS-DCF:diskConfig                    | AUTO                                                                                                                                                                                      |
| OS-EXT-AZ:availability_zone          | nova                                                                                                                                                                                      |
| OS-EXT-SRV-ATTR:host                 | -                                                                                                                                                                                         |
| OS-EXT-SRV-ATTR:hostname             | instance-99                                                                                                                                                                               |
| OS-EXT-SRV-ATTR:hypervisor_hostname  | -                                                                                                                                                                                         |
| OS-EXT-SRV-ATTR:instance_name        | instance-0000000b                                                                                                                                                                         |
| OS-EXT-SRV-ATTR:kernel_id            |                                                                                                                                                                                           |
| OS-EXT-SRV-ATTR:launch_index         | 0                                                                                                                                                                                         |
| OS-EXT-SRV-ATTR:ramdisk_id           |                                                                                                                                                                                           |
| OS-EXT-SRV-ATTR:reservation_id       | r-kujurl4d                                                                                                                                                                                |
| OS-EXT-SRV-ATTR:root_device_name     | -                                                                                                                                                                                         |
| OS-EXT-SRV-ATTR:user_data            | -                                                                                                                                                                                         |
| OS-EXT-STS:power_state               | 0                                                                                                                                                                                         |
| OS-EXT-STS:task_state                | -                                                                                                                                                                                         |
| OS-EXT-STS:vm_state                  | error                                                                                                                                                                                     |
| OS-SRV-USG:launched_at               | -                                                                                                                                                                                         |
| OS-SRV-USG:terminated_at             | -                                                                                                                                                                                         |
| accessIPv4                           |                                                                                                                                                                                           |
| accessIPv6                           |                                                                                                                                                                                           |
| config_drive                         |                                                                                                                                                                                           |
| created                              | 2016-03-29T22:26:03Z                                                                                                                                                                      |
| description                          | instance-99                                                                                                                                                                               |
| fault                                | {"message": "No valid host was found. There are not enough hosts available.", "code": 500, "details": "  File \"/opt/stack/nova/nova/conductor/manager.py\", line 419, in build_instances |
|                                      |     context, request_spec, filter_properties)                                                                                                                                             |
|                                      |   File \"/opt/stack/nova/nova/conductor/manager.py\", line 465, in _schedule_instances                                                                                                    |
|                                      |     hosts = self.scheduler_client.select_destinations(context, spec_obj)                                                                                                                  |
|                                      |   File \"/opt/stack/nova/nova/scheduler/utils.py\", line 372, in wrapped                                                                                                                  |
|                                      |     return func(*args, **kwargs)                                                                                                                                                          |
|                                      |   File \"/opt/stack/nova/nova/scheduler/client/__init__.py\", line 51, in select_destinations                                                                                             |
|                                      |     return self.queryclient.select_destinations(context, spec_obj)                                                                                                                        |
|                                      |   File \"/opt/stack/nova/nova/scheduler/client/__init__.py\", line 37, in __run_method                                                                                                    |
|                                      |     return getattr(self.instance, __name)(*args, **kwargs)                                                                                                                                |
|                                      |   File \"/opt/stack/nova/nova/scheduler/client/query.py\", line 32, in select_destinations                                                                                                |
|                                      |     return self.scheduler_rpcapi.select_destinations(context, spec_obj)                                                                                                                   |
|                                      |   File \"/opt/stack/nova/nova/scheduler/rpcapi.py\", line 126, in select_destinations                                                                                                     |
|                                      |     return cctxt.call(ctxt, 'select_destinations', **msg_args)                                                                                                                            |
|                                      |   File \"/usr/lib/python2.7/site-packages/oslo_messaging/rpc/client.py\", line 158, in call                                                                                               |
|                                      |     retry=self.retry)                                                                                                                                                                     |
|                                      |   File \"/usr/lib/python2.7/site-packages/oslo_messaging/transport.py\", line 90, in _send                                                                                                |
|                                      |     timeout=timeout, retry=retry)                                                                                                                                                         |
|                                      |   File \"/usr/lib/python2.7/site-packages/oslo_messaging/_drivers/amqpdriver.py\", line 470, in send                                                                                      |
|                                      |     retry=retry)                                                                                                                                                                          |
|                                      |   File \"/usr/lib/python2.7/site-packages/oslo_messaging/_drivers/amqpdriver.py\", line 461, in _send                                                                                     |
|                                      |     raise result                                                                                                                                                                          |
|                                      | ", "created": "2016-03-29T22:26:03Z"}                                                                                                                                                     |
| flavor                               | flavor-99 (d8f7d586-6f60-4be3-9e42-ce9830883f24)                                                                                                                                          |
| hostId                               |                                                                                                                                                                                           |
| host_status                          |                                                                                                                                                                                           |
| id                                   | 1fff51b7-c03c-4f03-b865-e92759bc5b0b                                                                                                                                                      |
| image                                | fedora (2b783b13-44ea-490a-b5e6-af67e3e6faa8)                                                                                                                                             |
| key_name                             | devstack                                                                                                                                                                                  |
| locked                               | False                                                                                                                                                                                     |
| metadata                             | {}                                                                                                                                                                                        |
| name                                 | instance-99                                                                                                                                                                               |
| os-extended-volumes:volumes_attached | []                                                                                                                                                                                        |
| security_groups                      | default                                                                                                                                                                                   |
| status                               | ERROR                                                                                                                                                                                     |
| tenant_id                            | 1dafdc28eced46bea0b4ef3fd1a19954                                                                                                                                                          |
| updated                              | 2016-03-29T22:26:04Z                                                                                                                                                                      |
| user_id                              | e2b98906b1a0432bb892ae37ca89b2fe                                                                                                                                                          |
+--------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
```

* Logs?

```
2016-03-29 19:16:52.425 WARNING nova.scheduler.utils [req-aa5bd9b2-eaff-4c2a-983
5-a5aec2d5b735 admin demo] Failed to compute_task_build_instances: No valid host was found. There are not enough hosts available.
Traceback (most recent call last):

  File "/usr/lib/python2.7/site-packages/oslo_messaging/rpc/server.py", line 150, in inner
    return func(*args, **kwargs)

  File "/opt/stack/nova/nova/scheduler/manager.py", line 104, in select_destinations
    dests = self.driver.select_destinations(ctxt, spec_obj)

  File "/opt/stack/nova/nova/scheduler/filter_scheduler.py", line 74, in select_destinations
    raise exception.NoValidHost(reason=reason)

NoValidHost: No valid host was found. There are not enough hosts available.

2016-03-29 19:16:52.429 WARNING nova.scheduler.utils [req-aa5bd9b2-eaff-4c2a-9835-a5aec2d5b735 admin demo] [instance: c84b1fab-b441-4664-b188-3bc586f04db5] Setting instance to ERROR state.
```

```
2016-03-29 19:19:00.665 WARNING nova.servicegroup.drivers.db [-] Lost connection to nova-conductor for reporting service status.
2016-03-29 19:19:00.665 WARNING oslo.service.loopingcall [-] Function 'nova.servicegroup.drivers.db.DbDriver._report_state' run outlasted interval by 50.00 sec
2016-03-29 19:19:00.666 DEBUG oslo_messaging._drivers.amqpdriver [-] CALL msg_id: 90844a5bdd3c4709980fa97a2573a955 exchange 'nova' topic 'conductor' from (pid=26531) _send /usr/lib/python2.7/site-packages/oslo_messaging/_drivers/amqpdriver.py:454
2016-03-29 19:19:46.114 ERROR oslo_service.periodic_task [req-a067aa60-31a9-42e3-bce4-80e12b16d40b None None] Error during FlatDHCPManager._disassociate_stale_fixed_ips
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task Traceback (most recent call last):
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task   File "/usr/lib/python2.7/site-packages/oslo_service/periodic_task.py", line 220, in run_periodic_tasks
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task     task(self, context)
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task   File "/opt/stack/nova/nova/network/manager.py", line 271, in _disassociate_stale_fixed_ips
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task     time)
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task   File "/opt/stack/nova/nova/objects/fixed_ip.py", line 175, in disassociate_all_by_timeout
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task     utils.isotime(time))
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task   File "/usr/lib/python2.7/site-packages/oslo_versionedobjects/base.py", line 174, in wrapper
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task     args, kwargs)
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task   File "/opt/stack/nova/nova/conductor/rpcapi.py", line 241, in object_class_action_versions
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task     args=args, kwargs=kwargs)
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task   File "/usr/lib/python2.7/site-packages/oslo_messaging/rpc/client.py", line 158, in call
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task     retry=self.retry)
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task   File "/usr/lib/python2.7/site-packages/oslo_messaging/transport.py", line 90, in _send
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task     timeout=timeout, retry=retry)
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task   File "/usr/lib/python2.7/site-packages/oslo_messaging/_drivers/amqpdriver.py", line 470, in send
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task     retry=retry)
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task   File "/usr/lib/python2.7/site-packages/oslo_messaging/_drivers/amqpdriver.py", line 459, in _send
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task     result = self._waiter.wait(msg_id, timeout)
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task   File "/usr/lib/python2.7/site-packages/oslo_messaging/_drivers/amqpdriver.py", line 342, in wait
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task     message = self.waiters.get(msg_id, timeout=timeout)
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task   File "/usr/lib/python2.7/site-packages/oslo_messaging/_drivers/amqpdriver.py", line 244, in get
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task     'to message ID %s' % msg_id)
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task MessagingTimeout: Timed out waiting for a reply to message ID 7b1ee88879df40a4aa76fa4e6f8718aa
2016-03-29 19:19:46.114 TRACE oslo_service.periodic_task
2016-03-29 19:20:00.669 WARNING oslo.service.loopingcall [-] Function 'nova.servicegroup.drivers.db.DbDriver._report_state' run outlasted interval by 50.00 sec
```
* I dunno, man. Start again with a fresh VM, fresh DevStack etc.

```
$ nova list
+--------------------------------------+--------------+--------+------------+-------------+------------------+
| ID                                   | Name         | Status | Task State | Power State | Networks         |
+--------------------------------------+--------------+--------+------------+-------------+------------------+
| 7070c90c-7df0-4419-b27f-d46e76868353 | instance-abc | ACTIVE | -          | Running     | private=10.0.0.2 |
+--------------------------------------+--------------+--------+------------+-------------+------------------+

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
| OS-EXT-SRV-ATTR:reservation_id       | r-0e0gnanq                                               |
| OS-EXT-SRV-ATTR:root_device_name     | /dev/vda                                                 |
| OS-EXT-SRV-ATTR:user_data            | -                                                        |
| OS-EXT-STS:power_state               | 1                                                        |
| OS-EXT-STS:task_state                | -                                                        |
| OS-EXT-STS:vm_state                  | active                                                   |
| OS-SRV-USG:launched_at               | 2016-04-15T21:10:54.000000                               |
| OS-SRV-USG:terminated_at             | -                                                        |
| accessIPv4                           |                                                          |
| accessIPv6                           |                                                          |
| config_drive                         | True                                                     |
| created                              | 2016-04-15T21:09:59Z                                     |
| description                          | instance-abc                                             |
| flavor                               | ds1G (d2)                                                |
| hostId                               | 11f262edbfd66aeac438df805e1c53edfb32d0dc451c05eb767c9dbd |
| host_status                          | UP                                                       |
| id                                   | 7070c90c-7df0-4419-b27f-d46e76868353                     |
| image                                | fedora (7c0cb52b-dd52-48aa-b37a-ee1c224fd561)            |
| key_name                             | devstack                                                 |
| locked                               | False                                                    |
| metadata                             | {}                                                       |
| name                                 | instance-abc                                             |
| os-extended-volumes:volumes_attached | []                                                       |
| private network                      | 10.0.0.2                                                 |
| progress                             | 0                                                        |
| security_groups                      | default                                                  |
| status                               | ACTIVE                                                   |
| tenant_id                            | 162df2e9319041029c8886f07911e9c7                         |
| updated                              | 2016-04-15T21:10:54Z                                     |
| user_id                              | d83e39dacfc549449c58987c3c99d379                         |
+--------------------------------------+----------------------------------------------------------+

$ ssh -i devstack.key fedora@10.0.0.2
The authenticity of host '10.0.0.2 (10.0.0.2)' can't be established.
ECDSA key fingerprint is SHA256:W2YPvugw9E9x1537r7lJ1bfm2IjMICcj5eQWbQ3DktA.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '10.0.0.2' (ECDSA) to the list of known hosts.
[fedora@instance-abc ~]$ 
```