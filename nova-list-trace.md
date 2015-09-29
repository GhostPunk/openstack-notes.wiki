# Deep dive: What does `nova list` do under the hood?

- Setup a simple DevStack standbox
- Create an instance called `instance-1` using the Dashboard
- Configure the credentials you're going to use for the nova command line client
```
$ . openrc admin admin
```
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
- `servers.ServerManager.list()` calls [`base.Manager._list()`](https://github.com/openstack/python-novaclient/blob/f1ea28349bb8e3a79457137e4d06bb599b30b6c6/novaclient/base.py#L68)
```
    def list(self, detailed=True, search_opts=None, marker=None, limit=None,
             sort_keys=None, sort_dirs=None):
           
        ...
   
            servers = self._list("/servers%s%s" % (detail, query_string),
                                 "servers")
        ...
```
- `base.Manager._list()` is going to do a `HTTP GET` to `/servers/detail`, resulting in a status `200 OK` and a json response body. API docs: [http://developer.openstack.org/api-ref-compute-v2.1.html](http://developer.openstack.org/api-ref-compute-v2.1.html)
```
    def _list(self, url, response_key, obj_class=None, body=None):

        ...
            _resp, body = self.api.client.get(url)
        ...
```

```
{
  "servers": [
    {
      "OS-DCF:diskConfig": "AUTO", 
      "OS-EXT-AZ:availability_zone": "nova", 
      "OS-EXT-SRV-ATTR:host": "localhost.localdomain", 
      "OS-EXT-SRV-ATTR:hostname": "instance-1", 
      "OS-EXT-SRV-ATTR:hypervisor_hostname": "localhost.localdomain", 
      "OS-EXT-SRV-ATTR:instance_name": "instance-00000001", 
      "OS-EXT-SRV-ATTR:kernel_id": "b9a04ceb-36e0-4056-8b17-d293562311c7", 
      "OS-EXT-SRV-ATTR:launch_index": 0, 
      "OS-EXT-SRV-ATTR:ramdisk_id": "d970dcc9-47e3-4955-b05b-e57fa7945cae", 
      "OS-EXT-SRV-ATTR:reservation_id": "r-joc3mzr4", 
      "OS-EXT-SRV-ATTR:root_device_name": "/dev/vda", 
      "OS-EXT-SRV-ATTR:user_data": null, 
      "OS-EXT-STS:power_state": 1, 
      "OS-EXT-STS:task_state": null, 
      "OS-EXT-STS:vm_state": "active", 
      "OS-SRV-USG:launched_at": "2015-09-28T17:45:34.000000", 
      "OS-SRV-USG:terminated_at": null, 
      "accessIPv4": "", 
      "accessIPv6": "", 
      "addresses": {
        "private": [
          {
            "OS-EXT-IPS-MAC:mac_addr": "fa:16:3e:07:de:2d", 
            "OS-EXT-IPS:type": "fixed", 
            "addr": "10.0.0.2", 
            "version": 4
          }
        ]
      }, 
      "config_drive": "True", 
      "created": "2015-09-28T17:45:06Z", 
      "flavor": {
        "id": "42", 
        "links": [
          {
            "href": "http://192.168.122.55:8774/76ec4597d1df4910bdd98f185e925065/flavors/42", 
            "rel": "bookmark"
          }
        ]
      }, 
      "hostId": "68810647eeee49257031df253fd2a8da0258a9e906293bfd5b5768df", 
      "id": "114ee114-cb45-4871-bab5-c877b301e4f5", 
      "image": {
        "id": "95cfe253-bb56-4776-8908-cd204ea64c9d", 
        "links": [
          {
            "href": "http://192.168.122.55:8774/76ec4597d1df4910bdd98f185e925065/images/95cfe253-bb56-4776-8908-cd204ea64c9d", 
            "rel": "bookmark"
          }
        ]
      }, 
      "key_name": null, 
      "links": [
        {
          "href": "http://192.168.122.55:8774/v2.1/76ec4597d1df4910bdd98f185e925065/servers/114ee114-cb45-4871-bab5-c877b301e4f5", 
          "rel": "self"
        }, 
        {
          "href": "http://192.168.122.55:8774/76ec4597d1df4910bdd98f185e925065/servers/114ee114-cb45-4871-bab5-c877b301e4f5", 
          "rel": "bookmark"
        }
      ], 
      "locked": false, 
      "metadata": {}, 
      "name": "instance-1", 
      "os-extended-volumes:volumes_attached": [], 
      "progress": 0, 
      "security_groups": [
        {
          "name": "default"
        }
      ], 
      "status": "ACTIVE", 
      "tenant_id": "76ec4597d1df4910bdd98f185e925065", 
      "updated": "2015-09-28T17:45:34Z", 
      "user_id": "0761a535feca411184d6cd0af20a99f8"
    }
  ]
}
```
- That was all in the nova client, now let's look what happened in nova during the `/servers/detail` HTTP call. The `/servers/detail` URL dispatches to the `ServersController` in nova. In particular, it calls [`servers.ServersController.details()`](https://github.com/openstack/nova/blob/7b0d0fe0c11340fe13dffebe0e049f951011402b/nova/api/openstack/compute/servers.py#L275).
```
    @extensions.expected_errors((400, 403))
    def detail(self, req):
        """Returns a list of server details for a given user."""
        context = req.environ['nova.context']
        authorize(context, action="detail")
        try:
            servers = self._get_servers(req, is_detail=True)
        except exception.Invalid as err:
            raise exc.HTTPBadRequest(explanation=err.format_message())
        return servers
```
- `detail()` eventually calls [`api.API.get_all()`](https://github.com/openstack/nova/blob/7b0d0fe0c11340fe13dffebe0e049f951011402b/nova/compute/api.py#L2045)
```
            instance_list = self.compute_api.get_all(elevated or context,
                    search_opts=search_opts, limit=limit, marker=marker,
                    want_objects=True, expected_attrs=expected_attrs,
                    sort_keys=sort_keys, sort_dirs=sort_dirs)
```
- `get_all()` calls [`api.API._get_instances_by_filters()`](https://github.com/openstack/nova/blob/7b0d0fe0c11340fe13dffebe0e049f951011402b/nova/compute/api.py#L2180)
```
    def get_all(self, context, search_opts=None, limit=None, marker=None,
                want_objects=False, expected_attrs=None, sort_keys=None,
                sort_dirs=None):
        """Get all instances filtered by one of the given parameters.
        If there is no filter and the context is an admin, it will retrieve
        all instances in the system.

        Deleted instances will be returned by default, unless there is a
        search option that says otherwise.

        The results will be sorted based on the list of sort keys in the
        'sort_keys' parameter (first value is primary sort key, second value is
        secondary sort ket, etc.). For each sort key, the associated sort
        direction is based on the list of sort directions in the 'sort_dirs'
        parameter.
        """
        ...
        inst_models = self._get_instances_by_filters(context, filters,
                limit=limit, marker=marker, expected_attrs=expected_attrs,
                sort_keys=sort_keys, sort_dirs=sort_dirs)
        ...

```
- `_get_instances_by_filters()` calls [`objects.InstanceList.get_by_filters`](https://github.com/openstack/nova/blob/7b0d0fe0c11340fe13dffebe0e049f951011402b/nova/objects/instance.py#L1104)
```
    def _get_instances_by_filters(self, context, filters,
                                  limit=None, marker=None, expected_attrs=None,
                                  sort_keys=None, sort_dirs=None):
        fields = ['metadata', 'system_metadata', 'info_cache',
                  'security_groups']
        if expected_attrs:
            fields.extend(expected_attrs)
        return objects.InstanceList.get_by_filters(
            context, filters=filters, limit=limit, marker=marker,
            expected_attrs=fields, sort_keys=sort_keys, sort_dirs=sort_dirs)
```
- `get_by_filters` eventually calls [`db.api.instance_get_all_by_filters_sort()`](https://github.com/openstack/nova/blob/7b0d0fe0c11340fe13dffebe0e049f951011402b/nova/db/api.py#L674)
```
def instance_get_all_by_filters_sort(context, filters, limit=None,
                                     marker=None, columns_to_join=None,
                                     use_slave=False, sort_keys=None,
                                     sort_dirs=None):
    """Get all instances that match all filters sorted by multiple keys.

    sort_keys and sort_dirs must be a list of strings.
    """
    return IMPL.instance_get_all_by_filters_sort(
        context, filters, limit=limit, marker=marker,
        columns_to_join=columns_to_join, use_slave=use_slave,
        sort_keys=sort_keys, sort_dirs=sort_dirs)
```

