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