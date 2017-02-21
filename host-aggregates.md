* Create an instance before adding availability zones and host aggregates

```
$ nova list
+--------------------------------------+------------+--------+------------+-------------+---------------------------------------------------------+
| ID                                   | Name       | Status | Task State | Power State | Networks                                                |
+--------------------------------------+------------+--------+------------+-------------+---------------------------------------------------------+
| ff7f9ebb-f762-444a-b231-3f1ae88c0ea6 | instance-1 | ACTIVE | -          | Running     | private=fd07:a142:70e9:0:f816:3eff:fe96:d3bb, 10.0.0.11 |
+--------------------------------------+------------+--------+------------+-------------+---------------------------------------------------------+
```

```
[diana@fedora-25 devstack]$ nova show instance-1
+--------------------------------------+----------------------------------------------------------------------------------+
| Property                             | Value                                                                            |
+--------------------------------------+----------------------------------------------------------------------------------+
| OS-DCF:diskConfig                    | AUTO                                                                             |
| OS-EXT-AZ:availability_zone          | nova                                                                             |
| OS-EXT-SRV-ATTR:host                 | fedora-25                                                                        |
| OS-EXT-SRV-ATTR:hostname             | instance-1                                                                       |
| OS-EXT-SRV-ATTR:hypervisor_hostname  | fedora-25                                                                        |
| OS-EXT-SRV-ATTR:instance_name        | instance-00000001                                                                |
| OS-EXT-SRV-ATTR:kernel_id            | ae7913fc-c282-49de-a971-6d36172ad256                                             |
| OS-EXT-SRV-ATTR:launch_index         | 0                                                                                |
| OS-EXT-SRV-ATTR:ramdisk_id           | 302c4475-83ff-4b71-bb0e-7b5d190e1479                                             |
| OS-EXT-SRV-ATTR:reservation_id       | r-ju6ust84                                                                       |
| OS-EXT-SRV-ATTR:root_device_name     | /dev/vda                                                                         |
| OS-EXT-SRV-ATTR:user_data            | -                                                                                |
| OS-EXT-STS:power_state               | 1                                                                                |
| OS-EXT-STS:task_state                | -                                                                                |
| OS-EXT-STS:vm_state                  | active                                                                           |
| OS-SRV-USG:launched_at               | 2017-02-09T18:30:41.000000                                                       |
| OS-SRV-USG:terminated_at             | -                                                                                |
| accessIPv4                           |                                                                                  |
| accessIPv6                           |                                                                                  |
| config_drive                         |                                                                                  |
| created                              | 2017-02-09T18:28:32Z                                                             |
| description                          | instance-1                                                                       |
| flavor                               | m1.nano (42)                                                                     |
| hostId                               | bf473d3d46233bed84d96178c5716b5e2e1e97101eca76ce10ebfa52                         |
| host_status                          | UP                                                                               |
| id                                   | ff7f9ebb-f762-444a-b231-3f1ae88c0ea6                                             |
| image                                | Attempt to boot from volume - no image supplied                                  |
| key_name                             | -                                                                                |
| locked                               | False                                                                            |
| metadata                             | {}                                                                               |
| name                                 | instance-1                                                                       |
| os-extended-volumes:volumes_attached | [{"id": "ffcab23d-3c4c-4ffa-963a-90e8e3d74a20", "delete_on_termination": false}] |
| private network                      | fd07:a142:70e9:0:f816:3eff:fe96:d3bb, 10.0.0.11                                  |
| progress                             | 0                                                                                |
| security_groups                      | default                                                                          |
| status                               | ACTIVE                                                                           |
| tags                                 | []                                                                               |
| tenant_id                            | 19c8df47f3c24565b834b7d19ef53a60                                                 |
| updated                              | 2017-02-09T18:30:41Z                                                             |
| user_id                              | fa911e3f4b894c3d94dcacd62bdb68e6                                                 |
+--------------------------------------+----------------------------------------------------------------------------------+

```