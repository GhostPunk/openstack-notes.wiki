* Problem description:
> Currently the metadata service retrieves data unneccessarily from the conductor in at least two separate cases:
>
> 1. where the same data was already retrieved and cached by another metadata service worker running on the same node
> 
> 2. when a retrieval for that same data is already in flight
> 
> This unneccessary load on the conductor could be reduced by using a shared cache across all workers running on the same node, and recording when a retrieval for some URL is already in progress so that if that same data is requested again before the initial fetch has completed, then the subsequent request can simply await it's arrival in the shared cached as opposed to independently re-fetching it in parallel.

* Initial context:
  * Red Hat Bug #1302413 - [optimize metadata service caching logic to avoid unnecessary data retrieval from conductor](https://bugzilla.redhat.com/1302413)
  * Red Hat Bug #1244852 - [openstack-nova-api metadata service is surprisingly slow with memcached](https://bugzilla.redhat.com/show_bug.cgi?id=1244852)
  * Bug #1549814 - [Metadata caching is fundamentally broken](https://bugs.launchpad.net/nova/+bug/1549814)
  * Patch - [Don't use memcached for caching metadata for now](https://review.openstack.org/285530)
  * Patch - [Avoid parallel DB queries of identical metadata](https://review.openstack.org/#/c/285562/)
  * Commit - [Avoid lazy-loads in metadata requests](https://github.com/openstack/nova/commit/3a761270581d1ac61a3b4669c130d211f1ad5a17#diff-969229657f01b56c336e01497df732d7R1226)
  * Commit - [Replace conductor get_ec2_ids() with new Instance.ec2_ids attribute](https://github.com/openstack/nova/commit/cc41015d463e11ac11bbaaac0b5c441329dc5f0b#diff-567f52edc17aff6c473d69c341a4cb0cR513)
  * "I think that not stashing the whole instance in the cache is probably a reasonable change to make, although I wouldn't prioritize it unless there's something compelling" --irc

* What is the metadata service?
> Compute uses a metadata service for virtual machine instances to retrieve instance-specific data. The metadata service supports two sets of APIs: an OpenStack metadata API and an EC2-compatible API. http://docs.openstack.org/admin-guide-cloud/compute-networking-nova.html#metadata-service

* What is config-drive?
  > You can configure OpenStack to write metadata to a special configuration drive that attaches to the instance when it boots. The instance can mount this drive and read files from it to get information that is normally available through the metadata service. http://docs.openstack.org/user-guide/cli_config_drive.html

* What is the metadata test coverage like at the moment?
    ```
Coverage for nova/api/metadata/__init__.py : 100%
Coverage for nova/api/metadata/base.py : 90%
Coverage for nova/api/metadata/handler.py : 88%
Coverage for nova/api/metadata/password.py : 90%
Coverage for nova/api/metadata/vendordata_json.py : 58%
Coverage for nova/api/openstack/compute/image_metadata.py : 92%
    ```
* Misc Links:
  - http://blog.oddbit.com/2014/01/14/direct-access-to-nova-metadata/

* Play with the metadata service on devstack for the first time:
  - No need to do anything to devstack, the metadata API is enabled by default
  - Create an instance:

    ```
[diana@localhost devstack]$ nova list
+--------------------------------------+------------+--------+------------+-------------+------------------+
| ID                                   | Name       | Status | Task State | Power State | Networks         |
+--------------------------------------+------------+--------+------------+-------------+------------------+
| 5a7ad0e0-c43c-4973-9d45-db7d734b31ee | instance-1 | ACTIVE | -          | Running     | private=10.0.0.2 |
+--------------------------------------+------------+--------+------------+-------------+------------------+
[diana@localhost devstack]$ nova show 5a7ad0e0-c43c-4973-9d45-db7d734b31ee
+--------------------------------------+----------------------------------------------------------------+
| Property                             | Value                                                          |
+--------------------------------------+----------------------------------------------------------------+
| OS-DCF:diskConfig                    | AUTO                                                           |
| OS-EXT-AZ:availability_zone          | nova                                                           |
| OS-EXT-SRV-ATTR:host                 | localhost.localdomain                                          |
| OS-EXT-SRV-ATTR:hostname             | instance-1                                                     |
| OS-EXT-SRV-ATTR:hypervisor_hostname  | localhost.localdomain                                          |
| OS-EXT-SRV-ATTR:instance_name        | instance-00000001                                              |
| OS-EXT-SRV-ATTR:kernel_id            | 2d00f4e0-7d63-4ef5-b8bc-b53309c57168                           |
| OS-EXT-SRV-ATTR:launch_index         | 0                                                              |
| OS-EXT-SRV-ATTR:ramdisk_id           | 833d02c4-257f-4bcc-93ef-f1253ea9248a                           |
| OS-EXT-SRV-ATTR:reservation_id       | r-if7nrs04                                                     |
| OS-EXT-SRV-ATTR:root_device_name     | /dev/vda                                                       |
| OS-EXT-SRV-ATTR:user_data            | -                                                              |
| OS-EXT-STS:power_state               | 1                                                              |
| OS-EXT-STS:task_state                | -                                                              |
| OS-EXT-STS:vm_state                  | active                                                         |
| OS-SRV-USG:launched_at               | 2016-03-17T15:56:59.000000                                     |
| OS-SRV-USG:terminated_at             | -                                                              |
| accessIPv4                           |                                                                |
| accessIPv6                           |                                                                |
| config_drive                         | True                                                           |
| created                              | 2016-03-17T15:56:26Z                                           |
| description                          | instance-1                                                     |
| flavor                               | m1.nano (42)                                                   |
| hostId                               | 9413437868d0fceb8830a22725926417b3e0a9f8136ecabbd0a463ad       |
| host_status                          | UP                                                             |
| id                                   | 5a7ad0e0-c43c-4973-9d45-db7d734b31ee                           |
| image                                | cirros-0.3.4-x86_64-uec (3e6394eb-05a8-49f8-b97b-98431af17425) |
| key_name                             | -                                                              |
| locked                               | False                                                          |
| metadata                             | {}                                                             |
| name                                 | instance-1                                                     |
| os-extended-volumes:volumes_attached | []                                                             |
| private network                      | 10.0.0.2                                                       |
| progress                             | 0                                                              |
| security_groups                      | default                                                        |
| status                               | ACTIVE                                                         |
| tenant_id                            | 3331f97515194082ab1b17a106a14846                               |
| updated                              | 2016-03-17T15:56:59Z                                           |
| user_id                              | 9fc7088873c24cb3befb20aaf95e7b53                               |
+--------------------------------------+----------------------------------------------------------------+
    ```
  - ssh to instance and query the metadata:

    ```
[diana@localhost devstack]$ ssh cirros@10.0.0.2
cirros@10.0.0.2's password: 
$ curl http://169.254.169.254/openstack/2012-08-10/meta_data.json
{
  "random_seed": "pilKA8+oQBELT8E/bGz0JZgd8TXcirypbSURplefnVPr8wm2mA4uB0VxCike9/XS8GNkUgnxOV6XafBq4Gauqep7tVVkyC+H1Mv52j0PuzML4TJlA5ZAcv7HHvmv/LEE8/9z2miza8g4TN9uFcv1Db47efQefzj2DGrnCA8y+WXSMj3TM0edwPXezP1kgB2wcY6FwLrHZT55+geCKiTjepvy810J5hWy0b9MOZrIu0T31ZtdGHK3/mqmpwVDkbfu8YBJcq0uJhF4KFGjo61PpKY1rIqB0CISXiPC56aApq6WDenM2OPrvVLIgCz0chIxjTIEpIUpLX+yid7MI4I2a021ztoA9QkpMMQOhU3kM5fyomdc4vBTrD1LKoLz9viCRSsdEdqsyv2UqtJwCrGSO60pOv8iVa0qWGvOwY65CD2ifOGHSISsvJkAfZtA6JszGKnlrU+1sWI3TLB3ecg84Qbc/Jc1XGwvLVXZR+wWjUQKxhb3sHTvIeObGWEWOS5M83CrxFK54c4pHGmh5OpMVNgTBozENkHBKoG0SzPRbpC+Z6acqemhyhW0+WlLrFRXjfki9LTE+L/KRZzQLIhCJvYrT0BdtIeKa653ctUShjJr9rPxLyex2SdM5l0Aar8hFE6X1KyaXRn9wTeq+mL7IqMdM/s+2S5Qcnyj8oBO4Mw=", 
  "uuid": "5a7ad0e0-c43c-4973-9d45-db7d734b31ee", 
  "availability_zone": "nova", 
  "hostname": "instance-1.novalocal",   
  "launch_index": 0, 
  "project_id": "3331f97515194082ab1b17a106a14846", 
  "name": "instance-1"
}
    ```