# Deep dive: What does `nova list` do under the hood?

- Setup a simple DevStack standbox
- Create an instance called `instance-1` using the Dashboard
- Configure the credentials you're going to use for the nova command line client
```
$ . openrc admin demo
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
- Call `nova list` again, and this time step into the call. Note that you now know that `nova list` will call [`do_list()`](https://github.com/openstack/python-novaclient/blob/f1ea28349bb8e3a79457137e4d06bb599b30b6c6/novaclient/v2/shell.py#L1359).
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
- Finally! It's database query time in [`db.sqlalchemy.api.instance_get_all_by_filters_sort()`](https://github.com/openstack/nova/blob/7b0d0fe0c11340fe13dffebe0e049f951011402b/nova/db/sqlalchemy/api.py#L1879) (my goal of this exercise).
```
@require_context
def instance_get_all_by_filters_sort(context, filters, limit=None, marker=None,
                                     columns_to_join=None, use_slave=False,
                                     sort_keys=None, sort_dirs=None):
    """Return instances that match all filters sorted the the given keys.
    Deleted instances will be returned by default, unless there's a filter that
    says otherwise.

    Depending on the name of a filter, matching for that filter is
    performed using either exact matching or as regular expression
    matching. Exact matching is applied for the following filters::

    |   ['project_id', 'user_id', 'image_ref',
    |    'vm_state', 'instance_type_id', 'uuid',
    |    'metadata', 'host', 'system_metadata']


    A third type of filter (also using exact matching), filters
    based on instance metadata tags when supplied under a special
    key named 'filter'::

    |   filters = {
    |       'filter': [
    |           {'name': 'tag-key', 'value': '<metakey>'},
    |           {'name': 'tag-value', 'value': '<metaval>'},
    |           {'name': 'tag:<metakey>', 'value': '<metaval>'}
    |       ]
    |   }

    Special keys are used to tweek the query further::

    |   'changes-since' - only return instances updated after
    |   'deleted' - only return (or exclude) deleted instances
    |   'soft_deleted' - modify behavior of 'deleted' to either
    |                    include or exclude instances whose
    |                    vm_state is SOFT_DELETED.

    A fourth type of filter (also using exact matching), filters
    based on instance tags (not metadata tags). There are two types
    of these tags:

    `tag` -- One or more strings that will be used to filter results
            in an AND expression.

    `tag-any` -- One or more strings that will be used to filter results in
            an OR expression.

    Tags should be represented as list::

    |    filters = {
    |        'tag': [some-tag, some-another-tag],
    |        'tag-any: [some-any-tag, some-another-any-tag]
    |    }

    """
    # NOTE(mriedem): If the limit is 0 there is no point in even going
    # to the database since nothing is going to be returned anyway.
    if limit == 0:
        return []

    sort_keys, sort_dirs = process_sort_params(sort_keys,
                                               sort_dirs,
                                               default_dir='desc')

    if CONF.database.slave_connection == '':
        use_slave = False

    session = get_session(use_slave=use_slave)

    if columns_to_join is None:
        columns_to_join_new = ['info_cache', 'security_groups']
        manual_joins = ['metadata', 'system_metadata']
    else:
        manual_joins, columns_to_join_new = (
            _manual_join_columns(columns_to_join))

    query_prefix = session.query(models.Instance)
    for column in columns_to_join_new:
        if 'extra.' in column:
            query_prefix = query_prefix.options(undefer(column))
        else:
            query_prefix = query_prefix.options(joinedload(column))

    # Note: order_by is done in the sqlalchemy.utils.py paginate_query(),
    # no need to do it here as well

    # Make a copy of the filters dictionary to use going forward, as we'll
    # be modifying it and we shouldn't affect the caller's use of it.
    filters = filters.copy()

    if 'changes-since' in filters:
        changes_since = timeutils.normalize_time(filters['changes-since'])
        query_prefix = query_prefix.\
                            filter(models.Instance.updated_at >= changes_since)

    deleted = False
    if 'deleted' in filters:
        # Instances can be soft or hard deleted and the query needs to
        # include or exclude both
        deleted = filters.pop('deleted')
        if deleted:
            if filters.pop('soft_deleted', True):
                delete = or_(
                    models.Instance.deleted == models.Instance.id,
                    models.Instance.vm_state == vm_states.SOFT_DELETED
                    )
                query_prefix = query_prefix.\
                    filter(delete)
            else:
                query_prefix = query_prefix.\
                    filter(models.Instance.deleted == models.Instance.id)
        else:
            query_prefix = query_prefix.\
                    filter_by(deleted=0)
            if not filters.pop('soft_deleted', False):
                # It would be better to have vm_state not be nullable
                # but until then we test it explicitly as a workaround.
                not_soft_deleted = or_(
                    models.Instance.vm_state != vm_states.SOFT_DELETED,
                    models.Instance.vm_state == null()
                    )
                query_prefix = query_prefix.filter(not_soft_deleted)

    if 'cleaned' in filters:
        if filters.pop('cleaned'):
            query_prefix = query_prefix.filter(models.Instance.cleaned == 1)
        else:
            query_prefix = query_prefix.filter(models.Instance.cleaned == 0)

    if 'tag' in filters:
        tags = filters.pop('tag')
        # We build a JOIN ladder expression for each tag, JOIN'ing
        # the first tag to the instances table, and each subsequent
        # tag to the last JOIN'd tags table
        first_tag = tags.pop(0)
        query_prefix = query_prefix.join(models.Instance.tags)
        query_prefix = query_prefix.filter(models.Tag.tag == first_tag)

        for tag in tags:
            tag_alias = aliased(models.Tag)
            query_prefix = query_prefix.join(tag_alias,
                                             models.Instance.tags)
            query_prefix = query_prefix.filter(tag_alias.tag == tag)

    if 'tag-any' in filters:
        tags = filters.pop('tag-any')
        tag_alias = aliased(models.Tag)
        query_prefix = query_prefix.join(tag_alias, models.Instance.tags)
        query_prefix = query_prefix.filter(tag_alias.tag.in_(tags))

    if not context.is_admin:
        # If we're not admin context, add appropriate filter..
        if context.project_id:
            filters['project_id'] = context.project_id
        else:
            filters['user_id'] = context.user_id

    # Filters for exact matches that we can do along with the SQL query...
    # For other filters that don't match this, we will do regexp matching
    exact_match_filter_names = ['project_id', 'user_id', 'image_ref',
                                'vm_state', 'instance_type_id', 'uuid',
                                'metadata', 'host', 'task_state',
                                'system_metadata']

    # Filter the query
    query_prefix = _exact_instance_filter(query_prefix,
                                filters, exact_match_filter_names)
    query_prefix = _regex_instance_filter(query_prefix, filters)
    query_prefix = _tag_instance_filter(context, query_prefix, filters)

    # paginate query
    if marker is not None:
        try:
            marker = _instance_get_by_uuid(
                    context.elevated(read_deleted='yes'), marker,
                    session=session)
        except exception.InstanceNotFound:
            raise exception.MarkerNotFound(marker)
    try:
        query_prefix = sqlalchemyutils.paginate_query(query_prefix,
                               models.Instance, limit,
                               sort_keys,
                               marker=marker,
                               sort_dirs=sort_dirs)
    except db_exc.InvalidSortKey:
        raise exception.InvalidSortKey()

    return _instances_fill_metadata(context, query_prefix.all(), manual_joins)
```
- So where are the N `block_device_mapping` queries coming from? Where N = number of instances. As seen here: https://github.com/dianaclarke/openstack-notes/wiki/nova-list-queries

- The `block_device_mapping` queries from the logs, including the query from immediately before them:
```
SELECT instance_faults.created_at AS instance_faults_created_at, instance_faults.updated_at AS instance_faults_updated_at, instance_faults.deleted_at AS instance_faults_deleted_at, instance_faults.deleted AS instance_faults_deleted, instance_faults.id AS instance_faults_id, instance_faults.instance_uuid AS instance_faults_instance_uuid, instance_faults.code AS instance_faults_code, instance_faults.message AS instance_faults_message, instance_faults.details AS instance_faults_details, instance_faults.host AS instance_faults_host 
FROM instance_faults 
WHERE instance_faults.deleted = 0 AND instance_faults.instance_uuid IN ('e0f41dae-9579-47b5-94a1-d6b5f15cc263', '44f3f532-e773-4add-8f45-980988899471', '53ce3de4-bd65-4e04-a7d7-f220c895ed92', '6aec54ab-f069-4159-ba67-fc8376c164c7', 'e9512e80-e25b-4ff1-9e29-a2cc617ee71b') ORDER BY instance_faults.created_at DESC, instance_faults.id DESC;
SELECT block_device_mapping.created_at AS block_device_mapping_created_at, block_device_mapping.updated_at AS block_device_mapping_updated_at, block_device_mapping.deleted_at AS block_device_mapping_deleted_at, block_device_mapping.deleted AS block_device_mapping_deleted, block_device_mapping.id AS block_device_mapping_id, block_device_mapping.instance_uuid AS block_device_mapping_instance_uuid, block_device_mapping.source_type AS block_device_mapping_source_type, block_device_mapping.destination_type AS block_device_mapping_destination_type, block_device_mapping.guest_format AS block_device_mapping_guest_format, block_device_mapping.device_type AS block_device_mapping_device_type, block_device_mapping.disk_bus AS block_device_mapping_disk_bus, block_device_mapping.boot_index AS block_device_mapping_boot_index, block_device_mapping.device_name AS block_device_mapping_device_name, block_device_mapping.delete_on_termination AS block_device_mapping_delete_on_termination, block_device_mapping.snapshot_id AS block_device_mapping_snapshot_id, block_device_mapping.volume_id AS block_device_mapping_volume_id, block_device_mapping.volume_size AS block_device_mapping_volume_size, block_device_mapping.image_id AS block_device_mapping_image_id, block_device_mapping.no_device AS block_device_mapping_no_device, block_device_mapping.connection_info AS block_device_mapping_connection_info 
FROM block_device_mapping 
WHERE block_device_mapping.deleted = 0 AND block_device_mapping.instance_uuid = 'e0f41dae-9579-47b5-94a1-d6b5f15cc263';
SELECT block_device_mapping.created_at AS block_device_mapping_created_at, block_device_mapping.updated_at AS block_device_mapping_updated_at, block_device_mapping.deleted_at AS block_device_mapping_deleted_at, block_device_mapping.deleted AS block_device_mapping_deleted, block_device_mapping.id AS block_device_mapping_id, block_device_mapping.instance_uuid AS block_device_mapping_instance_uuid, block_device_mapping.source_type AS block_device_mapping_source_type, block_device_mapping.destination_type AS block_device_mapping_destination_type, block_device_mapping.guest_format AS block_device_mapping_guest_format, block_device_mapping.device_type AS block_device_mapping_device_type, block_device_mapping.disk_bus AS block_device_mapping_disk_bus, block_device_mapping.boot_index AS block_device_mapping_boot_index, block_device_mapping.device_name AS block_device_mapping_device_name, block_device_mapping.delete_on_termination AS block_device_mapping_delete_on_termination, block_device_mapping.snapshot_id AS block_device_mapping_snapshot_id, block_device_mapping.volume_id AS block_device_mapping_volume_id, block_device_mapping.volume_size AS block_device_mapping_volume_size, block_device_mapping.image_id AS block_device_mapping_image_id, block_device_mapping.no_device AS block_device_mapping_no_device, block_device_mapping.connection_info AS block_device_mapping_connection_info 
FROM block_device_mapping 
WHERE block_device_mapping.deleted = 0 AND block_device_mapping.instance_uuid = '44f3f532-e773-4add-8f45-980988899471';
SELECT block_device_mapping.created_at AS block_device_mapping_created_at, block_device_mapping.updated_at AS block_device_mapping_updated_at, block_device_mapping.deleted_at AS block_device_mapping_deleted_at, block_device_mapping.deleted AS block_device_mapping_deleted, block_device_mapping.id AS block_device_mapping_id, block_device_mapping.instance_uuid AS block_device_mapping_instance_uuid, block_device_mapping.source_type AS block_device_mapping_source_type, block_device_mapping.destination_type AS block_device_mapping_destination_type, block_device_mapping.guest_format AS block_device_mapping_guest_format, block_device_mapping.device_type AS block_device_mapping_device_type, block_device_mapping.disk_bus AS block_device_mapping_disk_bus, block_device_mapping.boot_index AS block_device_mapping_boot_index, block_device_mapping.device_name AS block_device_mapping_device_name, block_device_mapping.delete_on_termination AS block_device_mapping_delete_on_termination, block_device_mapping.snapshot_id AS block_device_mapping_snapshot_id, block_device_mapping.volume_id AS block_device_mapping_volume_id, block_device_mapping.volume_size AS block_device_mapping_volume_size, block_device_mapping.image_id AS block_device_mapping_image_id, block_device_mapping.no_device AS block_device_mapping_no_device, block_device_mapping.connection_info AS block_device_mapping_connection_info 
FROM block_device_mapping 
WHERE block_device_mapping.deleted = 0 AND block_device_mapping.instance_uuid = '53ce3de4-bd65-4e04-a7d7-f220c895ed92';
SELECT block_device_mapping.created_at AS block_device_mapping_created_at, block_device_mapping.updated_at AS block_device_mapping_updated_at, block_device_mapping.deleted_at AS block_device_mapping_deleted_at, block_device_mapping.deleted AS block_device_mapping_deleted, block_device_mapping.id AS block_device_mapping_id, block_device_mapping.instance_uuid AS block_device_mapping_instance_uuid, block_device_mapping.source_type AS block_device_mapping_source_type, block_device_mapping.destination_type AS block_device_mapping_destination_type, block_device_mapping.guest_format AS block_device_mapping_guest_format, block_device_mapping.device_type AS block_device_mapping_device_type, block_device_mapping.disk_bus AS block_device_mapping_disk_bus, block_device_mapping.boot_index AS block_device_mapping_boot_index, block_device_mapping.device_name AS block_device_mapping_device_name, block_device_mapping.delete_on_termination AS block_device_mapping_delete_on_termination, block_device_mapping.snapshot_id AS block_device_mapping_snapshot_id, block_device_mapping.volume_id AS block_device_mapping_volume_id, block_device_mapping.volume_size AS block_device_mapping_volume_size, block_device_mapping.image_id AS block_device_mapping_image_id, block_device_mapping.no_device AS block_device_mapping_no_device, block_device_mapping.connection_info AS block_device_mapping_connection_info 
FROM block_device_mapping 
WHERE block_device_mapping.deleted = 0 AND block_device_mapping.instance_uuid = '6aec54ab-f069-4159-ba67-fc8376c164c7';
SELECT block_device_mapping.created_at AS block_device_mapping_created_at, block_device_mapping.updated_at AS block_device_mapping_updated_at, block_device_mapping.deleted_at AS block_device_mapping_deleted_at, block_device_mapping.deleted AS block_device_mapping_deleted, block_device_mapping.id AS block_device_mapping_id, block_device_mapping.instance_uuid AS block_device_mapping_instance_uuid, block_device_mapping.source_type AS block_device_mapping_source_type, block_device_mapping.destination_type AS block_device_mapping_destination_type, block_device_mapping.guest_format AS block_device_mapping_guest_format, block_device_mapping.device_type AS block_device_mapping_device_type, block_device_mapping.disk_bus AS block_device_mapping_disk_bus, block_device_mapping.boot_index AS block_device_mapping_boot_index, block_device_mapping.device_name AS block_device_mapping_device_name, block_device_mapping.delete_on_termination AS block_device_mapping_delete_on_termination, block_device_mapping.snapshot_id AS block_device_mapping_snapshot_id, block_device_mapping.volume_id AS block_device_mapping_volume_id, block_device_mapping.volume_size AS block_device_mapping_volume_size, block_device_mapping.image_id AS block_device_mapping_image_id, block_device_mapping.no_device AS block_device_mapping_no_device, block_device_mapping.connection_info AS block_device_mapping_connection_info 
FROM block_device_mapping 
WHERE block_device_mapping.deleted = 0 AND block_device_mapping.instance_uuid = 'e9512e80-e25b-4ff1-9e29-a2cc617ee71b';
```
- Perhaps it's from the relationship declared in the following mapping, but I doubt it given the clause order differs (and I think SQLAlchemy preserves the order):
```
class BlockDeviceMapping(BASE, NovaBase):
    """Represents block device mapping that is defined by EC2."""
    __tablename__ = "block_device_mapping"
    __table_args__ = (
        Index('snapshot_id', 'snapshot_id'),
        Index('volume_id', 'volume_id'),
        Index('block_device_mapping_instance_uuid_device_name_idx',
              'instance_uuid', 'device_name'),
        Index('block_device_mapping_instance_uuid_volume_id_idx',
              'instance_uuid', 'volume_id'),
        Index('block_device_mapping_instance_uuid_idx', 'instance_uuid'),
    )
    id = Column(Integer, primary_key=True, autoincrement=True)

    instance_uuid = Column(String(36), ForeignKey('instances.uuid'))
    instance = orm.relationship(Instance,
                            backref=orm.backref('block_device_mapping'),
                            foreign_keys=instance_uuid,
                            primaryjoin='and_(BlockDeviceMapping.'
                                              'instance_uuid=='
                                              'Instance.uuid,'
                                              'BlockDeviceMapping.deleted=='
                                              '0)')
    ...
```


