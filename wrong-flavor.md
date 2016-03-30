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