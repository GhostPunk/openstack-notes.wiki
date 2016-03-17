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
  - http://www.saltycrane.com/blog/2008/01/how-to-scroll-in-gnu-screen/

* Play with the metadata service on devstack (master) for the first time:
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
  - ssh to the instance and query the metadata:

    ```
[diana@localhost devstack]$ ssh cirros@10.0.0.2
cirros@10.0.0.2's password: 
$ curl http://169.254.169.254/openstack/latest/meta_data.json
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

  - Queries:

    ```
2016-03-17 13:41:38.419 DEBUG nova.metadata.wsgi.server [req-f6772642-278f-4a32-9776-6f74fd5011f7 None None] (4796) accepted ('10.0.0.2', 49210) from (pid=4796) server /usr/lib/python2.7/site-packages/eventlet/wsgi.py:867
2016-03-17 13:41:38.450 INFO sqlalchemy.engine.base.Engine [req-c57a9037-23f4-418c-ab4b-ef387419b432 None None] SELECT 1
2016-03-17 13:41:38.451 INFO sqlalchemy.engine.base.Engine [req-c57a9037-23f4-418c-ab4b-ef387419b432 None None] {}
2016-03-17 13:41:38.452 INFO sqlalchemy.engine.base.Engine [req-c57a9037-23f4-418c-ab4b-ef387419b432 None None] BEGIN (implicit)
2016-03-17 13:41:38.453 INFO sqlalchemy.engine.base.Engine [req-c57a9037-23f4-418c-ab4b-ef387419b432 None None] SELECT fixed_ips.created_at AS fixed_ips_created_at, fixed_ips.updated_at AS fixed_ips_updated_at, fixed_ips.deleted_at AS fixed_ips_deleted_at, fixed_ips.deleted AS fixed_ips_deleted, fixed_ips.id AS fixed_ips_id, fixed_ips.address AS fixed_ips_address, fixed_ips.network_id AS fixed_ips_network_id, fixed_ips.virtual_interface_id AS fixed_ips_virtual_interface_id, fixed_ips.instance_uuid AS fixed_ips_instance_uuid, fixed_ips.allocated AS fixed_ips_allocated, fixed_ips.leased AS fixed_ips_leased, fixed_ips.reserved AS fixed_ips_reserved, fixed_ips.host AS fixed_ips_host
FROM fixed_ips
WHERE fixed_ips.deleted = %(deleted_1)s AND fixed_ips.address = %(address_1)s
 LIMIT %(param_1)s
2016-03-17 13:41:38.454 INFO sqlalchemy.engine.base.Engine [req-c57a9037-23f4-418c-ab4b-ef387419b432 None None] {u'param_1': 1, u'address_1': '10.0.0.2', u'deleted_1': 0}
2016-03-17 13:41:38.457 INFO sqlalchemy.engine.base.Engine [req-c57a9037-23f4-418c-ab4b-ef387419b432 None None] ROLLBACK
2016-03-17 13:41:38.481 INFO sqlalchemy.engine.base.Engine [req-c57a9037-23f4-418c-ab4b-ef387419b432 None None] SELECT 1
2016-03-17 13:41:38.481 INFO sqlalchemy.engine.base.Engine [req-c57a9037-23f4-418c-ab4b-ef387419b432 None None] {}
2016-03-17 13:41:38.483 INFO sqlalchemy.engine.base.Engine [req-c57a9037-23f4-418c-ab4b-ef387419b432 None None] BEGIN (implicit)
2016-03-17 13:41:38.489 INFO sqlalchemy.engine.base.Engine [req-c57a9037-23f4-418c-ab4b-ef387419b432 None None] SELECT anon_1.instances_created_at AS anon_1_instances_created_at, anon_1.instances_updated_at AS anon_1_instances_updated_at, anon_1.instances_deleted_at AS anon_1_instances_deleted_at, anon_1.instances_deleted AS anon_1_instances_deleted, anon_1.instances_id AS anon_1_instances_id, anon_1.instances_user_id AS anon_1_instances_user_id, anon_1.instances_project_id AS anon_1_instances_project_id, anon_1.instances_image_ref AS anon_1_instances_image_ref, anon_1.instances_kernel_id AS anon_1_instances_kernel_id, anon_1.instances_ramdisk_id AS anon_1_instances_ramdisk_id, anon_1.instances_hostname AS anon_1_instances_hostname, anon_1.instances_launch_index AS anon_1_instances_launch_index, anon_1.instances_key_name AS anon_1_instances_key_name, anon_1.instances_key_data AS anon_1_instances_key_data, anon_1.instances_power_state AS anon_1_instances_power_state, anon_1.instances_vm_state AS anon_1_instances_vm_state, anon_1.instances_task_state AS anon_1_instances_task_state, anon_1.instances_memory_mb AS anon_1_instances_memory_mb, anon_1.instances_vcpus AS anon_1_instances_vcpus, anon_1.instances_root_gb AS anon_1_instances_root_gb, anon_1.instances_ephemeral_gb AS anon_1_instances_ephemeral_gb, anon_1.instances_ephemeral_key_uuid AS anon_1_instances_ephemeral_key_uuid, anon_1.instances_host AS anon_1_instances_host, anon_1.instances_node AS anon_1_instances_node, anon_1.instances_instance_type_id AS anon_1_instances_instance_type_id, anon_1.instances_user_data AS anon_1_instances_user_data, anon_1.instances_reservation_id AS anon_1_instances_reservation_id, anon_1.instances_launched_at AS anon_1_instances_launched_at, anon_1.instances_terminated_at AS anon_1_instances_terminated_at, anon_1.instances_availability_zone AS anon_1_instances_availability_zone, anon_1.instances_display_name AS anon_1_instances_display_name, anon_1.instances_display_description AS anon_1_instances_display_description, anon_1.instances_launched_on AS anon_1_instances_launched_on, anon_1.instances_locked AS anon_1_instances_locked, anon_1.instances_locked_by AS anon_1_instances_locked_by, anon_1.instances_os_type AS anon_1_instances_os_type, anon_1.instances_architecture AS anon_1_instances_architecture, anon_1.instances_vm_mode AS anon_1_instances_vm_mode, anon_1.instances_uuid AS anon_1_instances_uuid, anon_1.instances_root_device_name AS anon_1_instances_root_device_name, anon_1.instances_default_ephemeral_device AS anon_1_instances_default_ephemeral_device, anon_1.instances_default_swap_device AS anon_1_instances_default_swap_device, anon_1.instances_config_drive AS anon_1_instances_config_drive, anon_1.instances_access_ip_v4 AS anon_1_instances_access_ip_v4, anon_1.instances_access_ip_v6 AS anon_1_instances_access_ip_v6, anon_1.instances_auto_disk_config AS anon_1_instances_auto_disk_config, anon_1.instances_progress AS anon_1_instances_progress, anon_1.instances_shutdown_terminate AS anon_1_instances_shutdown_terminate, anon_1.instances_disable_terminate AS anon_1_instances_disable_terminate, anon_1.instances_cell_name AS anon_1_instances_cell_name, anon_1.instances_internal_id AS anon_1_instances_internal_id, anon_1.instances_cleaned AS anon_1_instances_cleaned, instance_info_caches_1.created_at AS instance_info_caches_1_created_at, instance_info_caches_1.updated_at AS instance_info_caches_1_updated_at, instance_info_caches_1.deleted_at AS instance_info_caches_1_deleted_at, instance_info_caches_1.deleted AS instance_info_caches_1_deleted, instance_info_caches_1.id AS instance_info_caches_1_id, instance_info_caches_1.network_info AS instance_info_caches_1_network_info, instance_info_caches_1.instance_uuid AS instance_info_caches_1_instance_uuid, instance_metadata_1.created_at AS instance_metadata_1_created_at, instance_metadata_1.updated_at AS instance_metadata_1_updated_at, instance_metadata_1.deleted_at AS instance_metadata_1_deleted_at, instance_metadata_1.deleted AS instance_metadata_1_deleted, instance_metadata_1.id AS instance_metadata_1_id, instance_metadata_1.`key` AS instance_metadata_1_key, instance_metadata_1.value AS instance_metadata_1_value, instance_metadata_1.instance_uuid AS instance_metadata_1_instance_uuid, security_groups_1.created_at AS security_groups_1_created_at, security_groups_1.updated_at AS security_groups_1_updated_at, security_groups_1.deleted_at AS security_groups_1_deleted_at, security_groups_1.deleted AS security_groups_1_deleted, security_groups_1.id AS security_groups_1_id, security_groups_1.name AS security_groups_1_name, security_groups_1.description AS security_groups_1_description, security_groups_1.user_id AS security_groups_1_user_id, security_groups_1.project_id AS security_groups_1_project_id, security_group_rules_1.created_at AS security_group_rules_1_created_at, security_group_rules_1.updated_at AS security_group_rules_1_updated_at, security_group_rules_1.deleted_at AS security_group_rules_1_deleted_at, security_group_rules_1.deleted AS security_group_rules_1_deleted, security_group_rules_1.id AS security_group_rules_1_id, security_group_rules_1.parent_group_id AS security_group_rules_1_parent_group_id, security_group_rules_1.protocol AS security_group_rules_1_protocol, security_group_rules_1.from_port AS security_group_rules_1_from_port, security_group_rules_1.to_port AS security_group_rules_1_to_port, security_group_rules_1.cidr AS security_group_rules_1_cidr, security_group_rules_1.group_id AS security_group_rules_1_group_id, instance_extra_1.flavor AS instance_extra_1_flavor, instance_extra_1.created_at AS instance_extra_1_created_at, instance_extra_1.updated_at AS instance_extra_1_updated_at, instance_extra_1.deleted_at AS instance_extra_1_deleted_at, instance_extra_1.deleted AS instance_extra_1_deleted, instance_extra_1.id AS instance_extra_1_id, instance_extra_1.instance_uuid AS instance_extra_1_instance_uuid, instance_system_metadata_1.created_at AS instance_system_metadata_1_created_at, instance_system_metadata_1.updated_at AS instance_system_metadata_1_updated_at, instance_system_metadata_1.deleted_at AS instance_system_metadata_1_deleted_at, instance_system_metadata_1.deleted AS instance_system_metadata_1_deleted, instance_system_metadata_1.id AS instance_system_metadata_1_id, instance_system_metadata_1.`key` AS instance_system_metadata_1_key, instance_system_metadata_1.value AS instance_system_metadata_1_value, instance_system_metadata_1.instance_uuid AS instance_system_metadata_1_instance_uuid
FROM (SELECT instances.created_at AS instances_created_at, instances.updated_at AS instances_updated_at, instances.deleted_at AS instances_deleted_at, instances.deleted AS instances_deleted, instances.id AS instances_id, instances.user_id AS instances_user_id, instances.project_id AS instances_project_id, instances.image_ref AS instances_image_ref, instances.kernel_id AS instances_kernel_id, instances.ramdisk_id AS instances_ramdisk_id, instances.hostname AS instances_hostname, instances.launch_index AS instances_launch_index, instances.key_name AS instances_key_name, instances.key_data AS instances_key_data, instances.power_state AS instances_power_state, instances.vm_state AS instances_vm_state, instances.task_state AS instances_task_state, instances.memory_mb AS instances_memory_mb, instances.vcpus AS instances_vcpus, instances.root_gb AS instances_root_gb, instances.ephemeral_gb AS instances_ephemeral_gb, instances.ephemeral_key_uuid AS instances_ephemeral_key_uuid, instances.host AS instances_host, instances.node AS instances_node, instances.instance_type_id AS instances_instance_type_id, instances.user_data AS instances_user_data, instances.reservation_id AS instances_reservation_id, instances.launched_at AS instances_launched_at, instances.terminated_at AS instances_terminated_at, instances.availability_zone AS instances_availability_zone, instances.display_name AS instances_display_name, instances.display_description AS instances_display_description, instances.launched_on AS instances_launched_on, instances.locked AS instances_locked, instances.locked_by AS instances_locked_by, instances.os_type AS instances_os_type, instances.architecture AS instances_architecture, instances.vm_mode AS instances_vm_mode, instances.uuid AS instances_uuid, instances.root_device_name AS instances_root_device_name, instances.default_ephemeral_device AS instances_default_ephemeral_device, instances.default_swap_device AS instances_default_swap_device, instances.config_drive AS instances_config_drive, instances.access_ip_v4 AS instances_access_ip_v4, instances.access_ip_v6 AS instances_access_ip_v6, instances.auto_disk_config AS instances_auto_disk_config, instances.progress AS instances_progress, instances.shutdown_terminate AS instances_shutdown_terminate, instances.disable_terminate AS instances_disable_terminate, instances.cell_name AS instances_cell_name, instances.internal_id AS instances_internal_id, instances.cleaned AS instances_cleaned
FROM instances
WHERE instances.deleted = %(deleted_1)s AND instances.uuid = %(uuid_1)s
 LIMIT %(param_1)s) AS anon_1 LEFT OUTER JOIN instance_info_caches AS instance_info_caches_1 ON instance_info_caches_1.instance_uuid = anon_1.instances_uuid LEFT OUTER JOIN instance_metadata AS instance_metadata_1 ON instance_metadata_1.instance_uuid = anon_1.instances_uuid AND instance_metadata_1.deleted = %(deleted_2)s LEFT OUTER JOIN (security_group_instance_association AS security_group_instance_association_1 INNER JOIN security_groups AS security_groups_1 ON security_groups_1.id = security_group_instance_association_1.security_group_id AND security_group_instance_association_1.deleted = %(deleted_3)s AND security_groups_1.deleted = %(deleted_4)s) ON security_group_instance_association_1.instance_uuid = anon_1.instances_uuid AND anon_1.instances_deleted = %(deleted_5)s LEFT OUTER JOIN security_group_rules AS security_group_rules_1 ON security_group_rules_1.parent_group_id = security_groups_1.id AND security_group_rules_1.deleted = %(deleted_6)s LEFT OUTER JOIN instance_extra AS instance_extra_1 ON instance_extra_1.instance_uuid = anon_1.instances_uuid LEFT OUTER JOIN instance_system_metadata AS instance_system_metadata_1 ON anon_1.instances_uuid = instance_system_metadata_1.instance_uuid
2016-03-17 13:41:38.491 INFO sqlalchemy.engine.base.Engine [req-c57a9037-23f4-418c-ab4b-ef387419b432 None None] {u'uuid_1': '5a7ad0e0-c43c-4973-9d45-db7d734b31ee', u'deleted_6': 0, u'deleted_5': 0, u'deleted_4': 0, u'param_1': 1, u'deleted_3': 0, u'deleted_1': 0, u'deleted_2': 0}
2016-03-17 13:41:38.509 INFO sqlalchemy.engine.base.Engine [req-c57a9037-23f4-418c-ab4b-ef387419b432 None None] ROLLBACK
2016-03-17 13:41:38.514 INFO sqlalchemy.engine.base.Engine [req-c57a9037-23f4-418c-ab4b-ef387419b432 None None] SELECT 1
2016-03-17 13:41:38.514 INFO sqlalchemy.engine.base.Engine [req-c57a9037-23f4-418c-ab4b-ef387419b432 None None] {}
2016-03-17 13:41:38.515 INFO sqlalchemy.engine.base.Engine [req-c57a9037-23f4-418c-ab4b-ef387419b432 None None] BEGIN (implicit)
2016-03-17 13:41:38.516 INFO sqlalchemy.engine.base.Engine [req-c57a9037-23f4-418c-ab4b-ef387419b432 None None] SELECT block_device_mapping.created_at AS block_device_mapping_created_at, block_device_mapping.updated_at AS block_device_mapping_updated_at, block_device_mapping.deleted_at AS block_device_mapping_deleted_at, block_device_mapping.deleted AS block_device_mapping_deleted, block_device_mapping.id AS block_device_mapping_id, block_device_mapping.instance_uuid AS block_device_mapping_instance_uuid, block_device_mapping.source_type AS block_device_mapping_source_type, block_device_mapping.destination_type AS block_device_mapping_destination_type, block_device_mapping.guest_format AS block_device_mapping_guest_format, block_device_mapping.device_type AS block_device_mapping_device_type, block_device_mapping.disk_bus AS block_device_mapping_disk_bus, block_device_mapping.boot_index AS block_device_mapping_boot_index, block_device_mapping.device_name AS block_device_mapping_device_name, block_device_mapping.delete_on_termination AS block_device_mapping_delete_on_termination, block_device_mapping.snapshot_id AS block_device_mapping_snapshot_id, block_device_mapping.volume_id AS block_device_mapping_volume_id, block_device_mapping.volume_size AS block_device_mapping_volume_size, block_device_mapping.image_id AS block_device_mapping_image_id, block_device_mapping.no_device AS block_device_mapping_no_device, block_device_mapping.connection_info AS block_device_mapping_connection_info
FROM block_device_mapping
WHERE block_device_mapping.deleted = %(deleted_1)s AND block_device_mapping.instance_uuid = %(instance_uuid_1)s
2016-03-17 13:41:38.516 INFO sqlalchemy.engine.base.Engine [req-c57a9037-23f4-418c-ab4b-ef387419b432 None None] {u'deleted_1': 0, u'instance_uuid_1': '5a7ad0e0-c43c-4973-9d45-db7d734b31ee'}
2016-03-17 13:41:38.518 INFO sqlalchemy.engine.base.Engine [req-c57a9037-23f4-418c-ab4b-ef387419b432 None None] ROLLBACK
2016-03-17 13:41:38.525 INFO nova.metadata.wsgi.server [req-c57a9037-23f4-418c-ab4b-ef387419b432 None None] 10.0.0.2 "GET /openstack/latest/meta_data.json HTTP/1.1" status: 200 len: 1031 time: 0.0830131
   ```
  - It does use the cache if you query it again before it expires. No additional database queries are executed for cache hits.

    ```
    2016-03-17 14:00:27.887 DEBUG nova.api.metadata.handler [-]
Using cached metadata for 10.0.0.2 from (pid=4797) get_metadata_by_remote_address
/opt/stack/nova/nova/api/metadata/handler.py:85
    ```
      - https://github.com/openstack/nova/blob/3ad46e3c7888f533745d4ba71fd3d4095d24e242/nova/api/metadata/handler.py#L85

  - A metadata call takes between 0.04s and 0.08s, for cache hits and misses

* Now play with the metadata service on devstack (liberty).

  - Create an instance:

    ```
[diana@localhost devstack]$ nova list
+--------------------------------------+------------+--------+------------+-------------+------------------+
| ID                                   | Name       | Status | Task State | Power State | Networks         |
+--------------------------------------+------------+--------+------------+-------------+------------------+
| d1542f40-9b9a-41a1-ac5d-3ec277f9d984 | instance-2 | ACTIVE | -          | Running     | private=10.0.0.2 |
+--------------------------------------+------------+--------+------------+-------------+------------------+
[diana@localhost devstack]$ nova show d1542f40-9b9a-41a1-ac5d-3ec277f9d984
+--------------------------------------+----------------------------------------------------------------+
| Property                             | Value                                                          |
+--------------------------------------+----------------------------------------------------------------+
| OS-DCF:diskConfig                    | AUTO                                                           |
| OS-EXT-AZ:availability_zone          | nova                                                           |
| OS-EXT-SRV-ATTR:host                 | localhost.localdomain                                          |
| OS-EXT-SRV-ATTR:hostname             | instance-2                                                     |
| OS-EXT-SRV-ATTR:hypervisor_hostname  | localhost.localdomain                                          |
| OS-EXT-SRV-ATTR:instance_name        | instance-00000001                                              |
| OS-EXT-SRV-ATTR:kernel_id            | dd252ba8-3242-4728-9c47-3429fb430bd1                           |
| OS-EXT-SRV-ATTR:launch_index         | 0                                                              |
| OS-EXT-SRV-ATTR:ramdisk_id           | 8f4bca54-3fd4-4994-9aea-9286cbc1ec61                           |
| OS-EXT-SRV-ATTR:reservation_id       | r-i419t9nu                                                     |
| OS-EXT-SRV-ATTR:root_device_name     | /dev/vda                                                       |
| OS-EXT-SRV-ATTR:user_data            | -                                                              |
| OS-EXT-STS:power_state               | 1                                                              |
| OS-EXT-STS:task_state                | -                                                              |
| OS-EXT-STS:vm_state                  | active                                                         |
| OS-SRV-USG:launched_at               | 2016-03-17T19:20:35.000000                                     |
| OS-SRV-USG:terminated_at             | -                                                              |
| accessIPv4                           |                                                                |
| accessIPv6                           |                                                                |
| config_drive                         | True                                                           |
| created                              | 2016-03-17T19:20:04Z                                           |
| flavor                               | m1.nano (42)                                                   |
| hostId                               | c9e6f8ee8ae28cc69cf0d1ee4d37a59fcec7d12e79cfad513c955ab6       |
| id                                   | d1542f40-9b9a-41a1-ac5d-3ec277f9d984                           |
| image                                | cirros-0.3.4-x86_64-uec (7dd2249f-52f2-44c6-af02-196d683dd8a6) |
| key_name                             | -                                                              |
| metadata                             | {}                                                             |
| name                                 | instance-2                                                     |
| os-extended-volumes:volumes_attached | []                                                             |
| private network                      | 10.0.0.2                                                       |
| progress                             | 0                                                              |
| security_groups                      | default                                                        |
| status                               | ACTIVE                                                         |
| tenant_id                            | a379783483154bc3b93932b70f04b07f                               |
| updated                              | 2016-03-17T19:20:35Z                                           |
| user_id                              | 7fd9a53ef9034b68ae7745c47f8edc0b                               |
+--------------------------------------+----------------------------------------------------------------+
    ```

  - ssh to the instance and query the metadata:
    ```
[diana@localhost devstack]$ ssh cirros@10.0.0.2 
The authenticity of host '10.0.0.2 (10.0.0.2)' can't be established.
RSA key fingerprint is SHA256:sikFfTbcPx9hjeuY1yPy9tndee5nzVCUUjvcz36sutY.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '10.0.0.2' (RSA) to the list of known hosts.
cirros@10.0.0.2's password: 
$ curl http://169.254.169.254/openstack/latest/meta_data.json
{
  "random_seed": "ZOeXV4wSNym9/udq8l7wk2FAg1MZnX9Yafa43OsbsCdz6UyGY8pVtp0mjnco7ThzI7ACeZ1yD58bmL/KCKCI/GKrzxxHuRnGFQ268xdDTnZ5P/J/+oTOMPEXQQ0WPzy95YHLm7YPQuMIhM2kvKvwy5JyEUxcDzb/Az6+7/W7vLfUond2lVU6+RHKUJAm7PO674DGm2HgGONlqOruKjfIPlXeNH/p8iD6jnzkFGj2BysqHKMgdpsNoAlhi99wwUy7IsGie6YRMrYI0WT1Nf2xSSa4D0huRJbirCtXh3CmUXxBm2Qy8JqiGVlN38pmiw4pbnA3AW/i5/7T4nCwlpb8Fnc08JPUYdj4h4vS+8Bd4Fi26cW+fZPUcuPEhduWGyoyx1wFhLRY9vn5iNpw35nWb+MQShT/PUBmsudQrkiFOhirXJxbf02m2wiNxjcIdjVuegrz/Zjj7I/IhdMcqF+P8bcqHz2uvWVF91PYFsPUw0gXqykDpHsK7qBR3kCawvdnngDIOE44Pipw8L7qsIyvNBlQUllcxTS4v1UcssIRc8ivG2DpfSrVgEyZuU1KUOhyZzx/v0jiw0OEFxIGslW4vEM9Jk0kiRhEfoUNNPu/AYZaDLPOACZQSIE7juusuCsA0ihiiZKdrYUnx1CoyOnIan4kKxa41+I1Ugpbtu2Pt/w=", 
  "uuid": "d1542f40-9b9a-41a1-ac5d-3ec277f9d984", 
  "availability_zone": "nova", 
  "hostname": "instance-2.novalocal",
  "launch_index": 0,
  "project_id": "a379783483154bc3b93932b70f04b07f",
  "name": "instance-2"
}
    ```