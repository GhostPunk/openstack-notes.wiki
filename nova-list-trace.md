# Deep dive: What does `nova list` do under the hood?

- Setup a simple DevStack standbox
- Create an instance called `instance-1` using the Dashboard
- List the instance using `nova list`
```
$ nova list
+--------------------------------------+------------+--------+------------+-------------+------------------+
| ID                                   | Name       | Status | Task State | Power State | Networks         |
+--------------------------------------+------------+--------+------------+-------------+------------------+
| 114ee114-cb45-4871-bab5-c877b301e4f5 | instance-1 | ACTIVE | -          | Running     | private=10.0.0.2 |
+--------------------------------------+------------+--------+------------+-------------+------------------+
```
- Attach the debugger to the nova command line client by adding a `import pdb; pdb.set_trace()` [right before line 830](https://github.com/openstack/python-novaclient/blob/f1ea28349bb8e3a79457137e4d06bb599b30b6c6/novaclient/shell.py#L830) in `/usr/lib/python2.7/site-packages/novaclient/shell.py`.

```
    ...
    import pdb; pdb.set_trace()
    args.func(self.cs, args)
    ...
```
- Call `nova list` again, and step into the call. Note that you now know that `nova list` will call [`do_list()`](https://github.com/openstack/python-novaclient/blob/f1ea28349bb8e3a79457137e4d06bb599b30b6c6/novaclient/v2/shell.py#L1359).
```
$ nova list
> /usr/lib/python2.7/site-packages/novaclient/shell.py(832)main()
-> args.func(self.cs, args)
(Pdb) s
--Call--
> /usr/lib/python2.7/site-packages/novaclient/v2/shell.py(1227)do_list()
-> @cliutils.arg(
```
- `do_list()` calls [`servers.ServerManager.list()`](https://github.com/openstack/python-novaclient/blob/f1ea28349bb8e3a79457137e4d06bb599b30b6c6/novaclient/v2/servers.py#L551)
```
def do_list(cs, args):
    """List active servers."""

    ...

    servers = cs.servers.list(detailed=detailed,
                              search_opts=search_opts,
                              sort_keys=sort_keys,
                              sort_dirs=sort_dirs,
                              marker=args.marker,
                              limit=args.limit)
    
    ...
```
- `servers.ServerManager.list()` calls [`base.Manager._list()'](https://github.com/openstack/python-novaclient/blob/f1ea28349bb8e3a79457137e4d06bb599b30b6c6/novaclient/base.py#L68)
```
    def list(self, detailed=True, search_opts=None, marker=None, limit=None,
             sort_keys=None, sort_dirs=None):
           
        ...
   
            servers = self._list("/servers%s%s" % (detail, query_string),
                                 "servers")
        ...
```