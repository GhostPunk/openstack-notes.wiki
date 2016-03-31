- Context: Red Hat Bug #1318883 - ["nova flavor-show" and "nova flavor-delete" can't find the right flavor](https://bugzilla.redhat.com/show_bug.cgi?id=1291564)
- Previous [flavor notes](openstack-flavors)
- Help text:
```
$ nova help flavor-delete
usage: nova flavor-delete <flavor>

Delete a specific flavor

Positional arguments:
  <flavor>  Name or ID of the flavor to delete.
```
```
$ nova help flavor-show  
usage: nova flavor-show <flavor>

Show details about the given flavor.

Positional arguments:
  <flavor>  Name or ID of flavor.
```

- do_flavor_delete: https://github.com/openstack/python-novaclient/blob/5f6d731f9300a7373763e7fa09bb45915aae58f4/novaclient/v2/shell.py#L781
- _find_flavor: https://github.com/openstack/python-novaclient/blob/5f6d731f9300a7373763e7fa09bb45915aae58f4/novaclient/v2/shell.py#L2165
- find_resource: https://github.com/openstack/python-novaclient/blob/8c204ac1a27f7b645e151d67ee38a4c18dd2201b/novaclient/utils.py#L276
- Create a flavor using devstack master (currently newton):
```
$ nova flavor-create some-name some-id 1 2 3
+---------+-----------+-----------+------+-----------+------+-------+-------------+-----------+
| ID      | Name      | Memory_MB | Disk | Ephemeral | Swap | VCPUs | RXTX_Factor | Is_Public |
+---------+-----------+-----------+------+-----------+------+-------+-------------+-----------+
| some-id | some-name | 1         | 2    | 0         |      | 3     | 1.0         | True      |
+---------+-----------+-----------+------+-----------+------+-------+-------------+-----------+

$ nova flavor-show some-id
+----------------------------+-----------+
| Property                   | Value     |
+----------------------------+-----------+
| OS-FLV-DISABLED:disabled   | False     |
| OS-FLV-EXT-DATA:ephemeral  | 0         |
| disk                       | 2         |
| extra_specs                | {}        |
| id                         | some-id   |
| name                       | some-name |
| os-flavor-access:is_public | True      |
| ram                        | 1         |
| rxtx_factor                | 1.0       |
| swap                       |           |
| vcpus                      | 3         |
+----------------------------+-----------+

$ nova flavor-show some-name
+----------------------------+-----------+
| Property                   | Value     |
+----------------------------+-----------+
| OS-FLV-DISABLED:disabled   | False     |
| OS-FLV-EXT-DATA:ephemeral  | 0         |
| disk                       | 2         |
| extra_specs                | {}        |
| id                         | some-id   |
| name                       | some-name |
| os-flavor-access:is_public | True      |
| ram                        | 1         |
| rxtx_factor                | 1.0       |
| swap                       |           |
| vcpus                      | 3         |
+----------------------------+-----------+
```
- API logs when you query by name rather than Id
```
2016-03-30 13:29:46.578 DEBUG nova.osapi_compute.wsgi.server [req-e9b170ba-5d51-43dd-9f19-32c6b0fd0327 None None] (24234) accepted ('192.168.122.8', 46690) from (pid=24234) server /usr/lib/python2.7/site-packages/eventlet/wsgi.py:867

2016-03-30 13:29:46.624 INFO nova.osapi_compute.wsgi.server [req-27601425-8ac8-44d6-b14e-ca4b524e4b17 admin alt_demo] 192.168.122.8 "GET /v2.1/4d7ab515a49b47d98f6a72ea3d4c0ed8 HTTP/1.1" status: 404 len: 264 time: 0.0451870

2016-03-30 13:29:46.629 DEBUG nova.api.openstack.wsgi [req-776abe31-e1ef-40e9-a3a0-0778b6711b82 admin alt_demo] Calling method '<bound method VersionsController.show of <nova.api.openstack.compute.versionsV21.VersionsController object at 0x7fc589f4ef50>>' from (pid=24234) _process_stack /opt/stack/nova/nova/api/openstack/wsgi.py:699

2016-03-30 13:29:46.637 INFO nova.osapi_compute.wsgi.server [req-776abe31-e1ef-40e9-a3a0-0778b6711b82 admin alt_demo] 192.168.122.8 "GET /v2.1/ HTTP/1.1" status: 200 len: 655 time: 0.0120058

2016-03-30 13:29:46.800 DEBUG nova.api.openstack.wsgi [req-2830f8b4-90bd-4384-afe9-fa956fce4f56 admin alt_demo] Calling method '<bound method FlavorsController.show of <nova.api.openstack.compute.flavors.FlavorsController object at 0x7fc58a2c3810>>' from (pid=24234) _process_stack /opt/stack/nova/nova/api/openstack/wsgi.py:699

2016-03-30 13:29:46.838 INFO nova.api.openstack.wsgi [req-2830f8b4-90bd-4384-afe9-fa956fce4f56 admin alt_demo] HTTP exception thrown: Flavor some-name could not be found.

2016-03-30 13:29:46.841 DEBUG nova.api.openstack.wsgi [req-2830f8b4-90bd-4384-afe9-fa956fce4f56 admin alt_demo] Returning 404 to user: Flavor some-name could not be found. from (pid=24234) __call__ /opt/stack/nova/nova/api/openstack/wsgi.py:1070

2016-03-30 13:29:46.849 INFO nova.osapi_compute.wsgi.server [req-2830f8b4-90bd-4384-afe9-fa956fce4f56 admin alt_demo] 192.168.122.8 "GET /v2.1/4d7ab515a49b47d98f6a72ea3d4c0ed8/flavors/some-name HTTP/1.1" status: 404 len: 372 time: 0.0527270

2016-03-30 13:29:46.856 DEBUG nova.api.openstack.wsgi [req-e8644345-2bcf-4028-b1cd-804622631bc6 admin alt_demo] Calling method '<bound method FlavorsController.index of <nova.api.openstack.compute.flavors.FlavorsController object at 0x7fc58a2c3810>>' from (pid=24234) _process_stack /opt/stack/nova/nova/api/openstack/wsgi.py:699

2016-03-30 13:29:46.902 INFO nova.osapi_compute.wsgi.server [req-e8644345-2bcf-4028-b1cd-804622631bc6 admin alt_demo] 192.168.122.8 "GET /v2.1/4d7ab515a49b47d98f6a72ea3d4c0ed8/flavors?is_public=None HTTP/1.1" status: 200 len: 2284 time: 0.0515521

2016-03-30 13:29:46.907 DEBUG nova.api.openstack.wsgi [req-e7451464-765f-4b3d-8efb-23dfcc98b88a admin alt_demo] Calling method '<bound method FlavorsController.show of <nova.api.openstack.compute.flavors.FlavorsController object at 0x7fc58a2c3810>>' from (pid=24234) _process_stack /opt/stack/nova/nova/api/openstack/wsgi.py:699

2016-03-30 13:29:46.955 INFO nova.osapi_compute.wsgi.server [req-e7451464-765f-4b3d-8efb-23dfcc98b88a admin alt_demo] 192.168.122.8 "GET /v2.1/4d7ab515a49b47d98f6a72ea3d4c0ed8/flavors/some-id HTTP/1.1" status: 200 len: 713 time: 0.0517120

2016-03-30 13:29:46.968 DEBUG nova.api.openstack.wsgi [req-5994fba9-3852-4dee-bfec-d752b53602f2 admin alt_demo] Calling method '<bound method FlavorExtraSpecsController.index of <nova.api.openstack.compute.flavors_extraspecs.FlavorExtraSpecsController object at 0x7fc58a07c210>>' from (pid=24234) _process_stack /opt/stack/nova/nova/api/openstack/wsgi.py:699

2016-03-30 13:29:47.043 INFO nova.osapi_compute.wsgi.server [req-5994fba9-3852-4dee-bfec-d752b53602f2 admin alt_demo] 192.168.122.8 "GET /v2.1/4d7ab515a49b47d98f6a72ea3d4c0ed8/flavors/some-id/os-extra_specs HTTP/1.1" status: 200 len: 287 time: 0.0851581
```
- Note the initial 404 on `GET /v2.1/4d7ab515a49b47d98f6a72ea3d4c0ed8/flavors/some-name`, followed by 200s on `/flavors?is_public=None` and `flavors/some-id`.
- The successful get by name happens here: https://github.com/openstack/python-novaclient/blob/91a70840674c05103db516151234ead6b4a84e01/novaclient/utils.py#L305
- The `some-id` path uses the `manager.get` path and the `some-name` path uses the `manager.find` path.
    - find: https://github.com/openstack/python-novaclient/blob/8c204ac1a27f7b645e151d67ee38a4c18dd2201b/novaclient/base.py#L394
- python-novaclient has zero concept of deleted flavors
- "Flavors are being moved to a different database for CellsV2 and there is no concept of soft-delete there. Once it's gone it's gone." -- comment from alaski, https://review.openstack.org/#/c/211809