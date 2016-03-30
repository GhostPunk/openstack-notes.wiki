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