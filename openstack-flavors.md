# OpenStack Flavors

- Context: looking into Red Hat Bug #1255359 - [Flavor cannot be deleted](https://bugzilla.redhat.com/show_bug.cgi?id=1255359)
- [All upstream nova flavor bugs](https://bugs.launchpad.net/nova/+bugs?field.searchtext=Flavor&search=Search&field.status%3Alist=NEW&field.status%3Alist=INCOMPLETE_WITH_RESPONSE&field.status%3Alist=INCOMPLETE_WITHOUT_RESPONSE&field.status%3Alist=CONFIRMED&field.status%3Alist=TRIAGED&field.status%3Alist=INPROGRESS&field.status%3Alist=FIXCOMMITTED&field.assignee=&field.bug_reporter=&field.omit_dupes=on&field.has_patch=&field.has_no_package=)
- Related upstream bugs?
  - Bug #1426806 - [
flavor created successfully when flavorid neither integer nor UUID](https://bugs.launchpad.net/nova/+bug/1426806)
- Create Flavor API docs: http://developer.openstack.org/api-ref-compute-v2.1.html#createflavor
- Example request & response from those docs:
```
{
    "flavor": {
        "name": "flavortest",
        "ram": 1024,
        "vcpus": 2,
        "disk": 10,
        "id": "100",
        "rxtx_factor": 2.0
    }
}

{
    "flavor": {
        "OS-FLV-DISABLED:disabled": false,
        "disk": 10,
        "OS-FLV-EXT-DATA:ephemeral": 0,
        "os-flavor-access:is_public": true,
        "id": "100",
        "links": [
            {
                "href": "http://openstack.example.com/v2.1/flavors/100",
                "rel": "self"
            },
            {
                "href": "http://openstack.example.com/flavors/100",
                "rel": "bookmark"
            }
        ],
        "name": "flavortest",
        "ram": 1024,
        "rxtx_factor": 2.0,
        "swap": "",
        "vcpus": 2
    }
}
```
- Default flavours:
```
$ nova flavor-list
+----+-----------+-----------+------+-----------+------+-------+-------------+-----------+
| ID | Name      | Memory_MB | Disk | Ephemeral | Swap | VCPUs | RXTX_Factor | Is_Public |
+----+-----------+-----------+------+-----------+------+-------+-------------+-----------+
| 1  | m1.tiny   | 512       | 1    | 0         |      | 1     | 1.0         | True      |
| 2  | m1.small  | 2048      | 20   | 0         |      | 1     | 1.0         | True      |
| 3  | m1.medium | 4096      | 40   | 0         |      | 2     | 1.0         | True      |
| 4  | m1.large  | 8192      | 80   | 0         |      | 4     | 1.0         | True      |
| 42 | m1.nano   | 64        | 0    | 0         |      | 1     | 1.0         | True      |
| 5  | m1.xlarge | 16384     | 160  | 0         |      | 8     | 1.0         | True      |
| 84 | m1.micro  | 128       | 0    | 0         |      | 1     | 1.0         | True      |
+----+-----------+-----------+------+-----------+------+-------+-------------+-----------+

MariaDB [nova]> describe instance_types;
+--------------+--------------+------+-----+---------+----------------+
| Field        | Type         | Null | Key | Default | Extra          |
+--------------+--------------+------+-----+---------+----------------+
| created_at   | datetime     | YES  |     | NULL    |                |
| updated_at   | datetime     | YES  |     | NULL    |                |
| deleted_at   | datetime     | YES  |     | NULL    |                |
| name         | varchar(255) | YES  | MUL | NULL    |                |
| id           | int(11)      | NO   | PRI | NULL    | auto_increment |
| memory_mb    | int(11)      | NO   |     | NULL    |                |
| vcpus        | int(11)      | NO   |     | NULL    |                |
| swap         | int(11)      | NO   |     | NULL    |                |
| vcpu_weight  | int(11)      | YES  |     | NULL    |                |
| flavorid     | varchar(255) | YES  | MUL | NULL    |                |
| rxtx_factor  | float        | YES  |     | NULL    |                |
| root_gb      | int(11)      | YES  |     | NULL    |                |
| ephemeral_gb | int(11)      | YES  |     | NULL    |                |
| disabled     | tinyint(1)   | YES  |     | NULL    |                |
| is_public    | tinyint(1)   | YES  |     | NULL    |                |
| deleted      | int(11)      | YES  |     | NULL    |                |
+--------------+--------------+------+-----+---------+----------------+

MariaDB [nova]> select * from instance_types order by id desc limit 1 \G
*************************** 1. row ***************************
  created_at: 2015-09-29 19:49:02
  updated_at: NULL
  deleted_at: NULL
        name: m1.micro
          id: 7
   memory_mb: 128
       vcpus: 1
        swap: 0
 vcpu_weight: NULL
    flavorid: 84
 rxtx_factor: 1
     root_gb: 0
ephemeral_gb: 0
    disabled: 0
   is_public: 1
     deleted: 0
```
- Nova client help for `flavor-create`:
```
$ nova help flavor-create
usage: nova flavor-create [--ephemeral <ephemeral>] [--swap <swap>]
                          [--rxtx-factor <factor>] [--is-public <is-public>]
                          <name> <id> <ram> <disk> <vcpus>

Create a new flavor

Positional arguments:
  <name>                   Name of the new flavor
  <id>                     Unique ID (integer or UUID) for the new flavor. If
                           specifying 'auto', a UUID will be generated as id
  <ram>                    Memory size in MB
  <disk>                   Disk size in GB
  <vcpus>                  Number of vcpus

Optional arguments:
  --ephemeral <ephemeral>  Ephemeral space size in GB (default 0)
  --swap <swap>            Swap space size in MB (default 0)
  --rxtx-factor <factor>   RX/TX factor (default 1)
  --is-public <is-public>  Make flavor accessible to the public (default true)
```
- Flavor create schema:
https://github.com/openstack/nova/blob/02b7e64b29dd707c637ea7026d337e5cb196f337/nova/api/openstack/compute/schemas/flavor_manage.py#L19
- What does the database look like when the id is a string like "jack"?
```
$ nova flavor-create Jack jack 1024 10 2
+------+------+-----------+------+-----------+------+-------+-------------+-----------+
| ID   | Name | Memory_MB | Disk | Ephemeral | Swap | VCPUs | RXTX_Factor | Is_Public |
+------+------+-----------+------+-----------+------+-------+-------------+-----------+
| jack | Jack | 1024      | 10   | 0         |      | 2     | 1.0         | True      |
+------+------+-----------+------+-----------+------+-------+-------------+-----------+

MariaDB [nova]> select * from instance_types order by id desc limit 1\G
*************************** 1. row ***************************
  created_at: 2015-10-02 17:20:57
  updated_at: NULL
  deleted_at: NULL
        name: Jack
          id: 8
   memory_mb: 1024
       vcpus: 2
        swap: 0
 vcpu_weight: NULL
    flavorid: jack
 rxtx_factor: 1
     root_gb: 10
ephemeral_gb: 0
    disabled: 0
   is_public: 1
     deleted: 0
```
- Can you delete a named flavor like "jack"?
```
$ nova help flavor-delete
usage: nova flavor-delete <flavor>

Delete a specific flavor

Positional arguments:
  <flavor>  Name or ID of the flavor to delete

$ nova flavor-delete jack
+------+------+-----------+------+-----------+------+-------+-------------+-----------+
| ID   | Name | Memory_MB | Disk | Ephemeral | Swap | VCPUs | RXTX_Factor | Is_Public |
+------+------+-----------+------+-----------+------+-------+-------------+-----------+
| jack | Jack | 1024      | 10   | 0         |      | 2     | 1.0         | True      |
+------+------+-----------+------+-----------+------+-------+-------------+-----------+
```
- And what does the database look like now?
```
MariaDB [nova]> select * from instance_types where name = 'Jack'\G
*************************** 1. row ***************************
  created_at: 2015-10-02 17:20:57
  updated_at: 2015-10-02 17:36:20
  deleted_at: 2015-10-02 17:36:20
        name: Jack
          id: 8
   memory_mb: 1024
       vcpus: 2
        swap: 0
 vcpu_weight: NULL
    flavorid: jack
 rxtx_factor: 1
     root_gb: 10
ephemeral_gb: 0
    disabled: 0
   is_public: 1
     deleted: 8          <===== changed from 0 to 8 (same as the id)
```
- Doing the same for a numbered flavor:
```
$ nova flavor-create Numbered 999 1024 10 2
+-----+----------+-----------+------+-----------+------+-------+-------------+-----------+
| ID  | Name     | Memory_MB | Disk | Ephemeral | Swap | VCPUs | RXTX_Factor | Is_Public |
+-----+----------+-----------+------+-----------+------+-------+-------------+-----------+
| 999 | Numbered | 1024      | 10   | 0         |      | 2     | 1.0         | True      |
+-----+----------+-----------+------+-----------+------+-------+-------------+-----------+

$ nova flavor-delete 999 
+-----+----------+-----------+------+-----------+------+-------+-------------+-----------+
| ID  | Name     | Memory_MB | Disk | Ephemeral | Swap | VCPUs | RXTX_Factor | Is_Public |
+-----+----------+-----------+------+-----------+------+-------+-------------+-----------+
| 999 | Numbered | 1024      | 10   | 0         |      | 2     | 1.0         | True      |
+-----+----------+-----------+------+-----------+------+-------+-------------+-----------+

MariaDB [nova]> select * from instance_types where name = 'Numbered'\G
*************************** 1. row ***************************
  created_at: 2015-10-02 17:37:02
  updated_at: 2015-10-02 17:37:09
  deleted_at: 2015-10-02 17:37:09
        name: Numbered
          id: 9
   memory_mb: 1024
       vcpus: 2
        swap: 0
 vcpu_weight: NULL
    flavorid: 999
 rxtx_factor: 1
     root_gb: 10
ephemeral_gb: 0
    disabled: 0
   is_public: 1
     deleted: 9          <==== changed from 0 to 9 (same as the id)
```
- Try deleting an already deleted flavor:
```
]$ nova flavor-delete Bob
ERROR (NotFound): Flavor Bob could not be found. (HTTP 404) (Request-ID: req-e9f29eb5-93e3-4c81-95ba-f4016cac9583)
```
- Hmmm... Create another "jack" flavour even though we already have a soft-deleted one.
```
[diana@reserved devstack]$ nova flavor-create Jack jack 1024 10 2
+------+------+-----------+------+-----------+------+-------+-------------+-----------+
| ID   | Name | Memory_MB | Disk | Ephemeral | Swap | VCPUs | RXTX_Factor | Is_Public |
+------+------+-----------+------+-----------+------+-------+-------------+-----------+
| jack | Jack | 1024      | 10   | 0         |      | 2     | 1.0         | True      |
+------+------+-----------+------+-----------+------+-------+-------------+-----------+

MariaDB [nova]> select * from instance_types where flavorid = 'jack'\G
*************************** 1. row ***************************
  created_at: 2015-10-02 17:51:51
  updated_at: NULL
  deleted_at: NULL
        name: Jack
          id: 11
   memory_mb: 1024
       vcpus: 2
        swap: 0
 vcpu_weight: NULL
    flavorid: jack
 rxtx_factor: 1
     root_gb: 10
ephemeral_gb: 0
    disabled: 0
   is_public: 1
     deleted: 0
*************************** 2. row ***************************
  created_at: 2015-10-02 17:20:57
  updated_at: 2015-10-02 17:36:20
  deleted_at: 2015-10-02 17:36:20
        name: Jack
          id: 8
   memory_mb: 1024
       vcpus: 2
        swap: 0
 vcpu_weight: NULL
    flavorid: jack
 rxtx_factor: 1
     root_gb: 10
ephemeral_gb: 0
    disabled: 0
   is_public: 1
     deleted: 8
```
- Then try to delete it. Nope, still no error.
```
$ nova flavor-delete jack
+------+------+-----------+------+-----------+------+-------+-------------+-----------+
| ID   | Name | Memory_MB | Disk | Ephemeral | Swap | VCPUs | RXTX_Factor | Is_Public |
+------+------+-----------+------+-----------+------+-------+-------------+-----------+
| jack | Jack | 1024      | 10   | 0         |      | 2     | 1.0         | True      |
+------+------+-----------+------+-----------+------+-------+-------------+-----------+

MariaDB [nova]> select * from instance_types where flavorid = 'jack'\G
*************************** 1. row ***************************
  created_at: 2015-10-02 17:20:57
  updated_at: 2015-10-02 17:36:20
  deleted_at: 2015-10-02 17:36:20
        name: Jack
          id: 8
   memory_mb: 1024
       vcpus: 2
        swap: 0
 vcpu_weight: NULL
    flavorid: jack
 rxtx_factor: 1
     root_gb: 10
ephemeral_gb: 0
    disabled: 0
   is_public: 1
     deleted: 8
*************************** 2. row ***************************
  created_at: 2015-10-02 17:51:51
  updated_at: 2015-10-02 17:55:14
  deleted_at: 2015-10-02 17:55:14
        name: Jack
          id: 11
   memory_mb: 1024
       vcpus: 2
        swap: 0
 vcpu_weight: NULL
    flavorid: jack
 rxtx_factor: 1
     root_gb: 10
ephemeral_gb: 0
    disabled: 0
   is_public: 1
     deleted: 11
```
- There can only be one active flavor at a time:
```
$ nova flavor-create Jack jack 1024 10 2
+------+------+-----------+------+-----------+------+-------+-------------+-----------+
| ID   | Name | Memory_MB | Disk | Ephemeral | Swap | VCPUs | RXTX_Factor | Is_Public |
+------+------+-----------+------+-----------+------+-------+-------------+-----------+
| jack | Jack | 1024      | 10   | 0         |      | 2     | 1.0         | True      |
+------+------+-----------+------+-----------+------+-------+-------------+-----------+

$ nova flavor-create Jack jack 1024 10 2
ERROR (Conflict): Flavor with name Jack already exists. (HTTP 409) (Request-ID: req-3631fed3-e093-4559-a886-af84328990f2)
```
- What if you make the active flavor private?
```
MariaDB [nova]> select * from instance_types where id = 12\G       
*************************** 1. row ***************************
  created_at: 2015-10-02 18:00:43
  updated_at: NULL
  deleted_at: NULL
        name: Jack
          id: 12
   memory_mb: 1024
       vcpus: 2
        swap: 0
 vcpu_weight: NULL
    flavorid: jack
 rxtx_factor: 1
     root_gb: 10
ephemeral_gb: 0
    disabled: 0
   is_public: 1
     deleted: 0

MariaDB [nova]> update instance_types set is_public = 0 where id = 12;

MariaDB [nova]> select * from instance_types where id = 12\G       
*************************** 1. row ***************************
  created_at: 2015-10-02 18:00:43
  updated_at: NULL
  deleted_at: NULL
        name: Jack
          id: 12
   memory_mb: 1024
       vcpus: 2
        swap: 0
 vcpu_weight: NULL
    flavorid: jack
 rxtx_factor: 1
     root_gb: 10
ephemeral_gb: 0
    disabled: 0
   is_public: 0
     deleted: 0

$ nova flavor-list
+----+-----------+-----------+------+-----------+------+-------+-------------+-----------+
| ID | Name      | Memory_MB | Disk | Ephemeral | Swap | VCPUs | RXTX_Factor | Is_Public |
+----+-----------+-----------+------+-----------+------+-------+-------------+-----------+
| 1  | m1.tiny   | 512       | 1    | 0         |      | 1     | 1.0         | True      |
| 2  | m1.small  | 2048      | 20   | 0         |      | 1     | 1.0         | True      |
| 3  | m1.medium | 4096      | 40   | 0         |      | 2     | 1.0         | True      |
| 4  | m1.large  | 8192      | 80   | 0         |      | 4     | 1.0         | True      |
| 42 | m1.nano   | 64        | 0    | 0         |      | 1     | 1.0         | True      |
| 5  | m1.xlarge | 16384     | 160  | 0         |      | 8     | 1.0         | True      |
| 84 | m1.micro  | 128       | 0    | 0         |      | 1     | 1.0         | True      |
+----+-----------+-----------+------+-----------+------+-------+-------------+-----------+

$ nova flavor-list --all
+------+-----------+-----------+------+-----------+------+-------+-------------+-----------+
| ID   | Name      | Memory_MB | Disk | Ephemeral | Swap | VCPUs | RXTX_Factor | Is_Public |
+------+-----------+-----------+------+-----------+------+-------+-------------+-----------+
| 1    | m1.tiny   | 512       | 1    | 0         |      | 1     | 1.0         | True      |
| 2    | m1.small  | 2048      | 20   | 0         |      | 1     | 1.0         | True      |
| 3    | m1.medium | 4096      | 40   | 0         |      | 2     | 1.0         | True      |
| 4    | m1.large  | 8192      | 80   | 0         |      | 4     | 1.0         | True      |
| 42   | m1.nano   | 64        | 0    | 0         |      | 1     | 1.0         | True      |
| 5    | m1.xlarge | 16384     | 160  | 0         |      | 8     | 1.0         | True      |
| 84   | m1.micro  | 128       | 0    | 0         |      | 1     | 1.0         | True      |
| jack | Jack      | 1024      | 10   | 0         |      | 2     | 1.0         | False     |
+------+-----------+-----------+------+-----------+------+-------+-------------+-----------+

Still no error... 

$ nova flavor-delete jack
+------+------+-----------+------+-----------+------+-------+-------------+-----------+
| ID   | Name | Memory_MB | Disk | Ephemeral | Swap | VCPUs | RXTX_Factor | Is_Public |
+------+------+-----------+------+-----------+------+-------+-------------+-----------+
| jack | Jack | 1024      | 10   | 0         |      | 2     | 1.0         | False     |
+------+------+-----------+------+-----------+------+-------+-------------+-----------+

$ nova flavor-list --all
+----+-----------+-----------+------+-----------+------+-------+-------------+-----------+
| ID | Name      | Memory_MB | Disk | Ephemeral | Swap | VCPUs | RXTX_Factor | Is_Public |
+----+-----------+-----------+------+-----------+------+-------+-------------+-----------+
| 1  | m1.tiny   | 512       | 1    | 0         |      | 1     | 1.0         | True      |
| 2  | m1.small  | 2048      | 20   | 0         |      | 1     | 1.0         | True      |
| 3  | m1.medium | 4096      | 40   | 0         |      | 2     | 1.0         | True      |
| 4  | m1.large  | 8192      | 80   | 0         |      | 4     | 1.0         | True      |
| 42 | m1.nano   | 64        | 0    | 0         |      | 1     | 1.0         | True      |
| 5  | m1.xlarge | 16384     | 160  | 0         |      | 8     | 1.0         | True      |
| 84 | m1.micro  | 128       | 0    | 0         |      | 1     | 1.0         | True      |
+----+-----------+-----------+------+-----------+------+-------+-------------+-----------+
```
- Is there anything interesting in the delete/destroy code paths?
```
nova/compute/flavors.py

def destroy(name):
    """Marks flavor as deleted."""
    try:
        if not name:
            raise ValueError()
        flavor = objects.Flavor(context=context.get_admin_context(), name=name)
        flavor.destroy()
    except (ValueError, exception.NotFound):
        LOG.exception(_LE('Instance type %s not found for deletion'), name)
        raise exception.FlavorNotFoundByName(flavor_name=name)

nova/objects/flavor.py

    @base.remotable
    def destroy(self):
        db.flavor_destroy(self._context, self.name)

nova/db/api.py

def flavor_destroy(context, name):
    """Delete an instance type."""
    return IMPL.flavor_destroy(context, name)

nova/db/sqlalchemy/api.py

def flavor_destroy(context, name):
    """Marks specific flavor as deleted."""
    session = get_session()
    with session.begin():
        ref = model_query(context, models.InstanceTypes, session=session,
                          read_deleted="no").\
                    filter_by(name=name).\
                    first()
        if not ref:
            raise exception.FlavorNotFoundByName(flavor_name=name)

        ref.soft_delete(session=session)
        model_query(context, models.InstanceTypeExtraSpecs,
                    session=session, read_deleted="no").\
                filter_by(instance_type_id=ref['id']).\
                soft_delete()
        model_query(context, models.InstanceTypeProjects,
                    session=session, read_deleted="no").\
                filter_by(instance_type_id=ref['id']).\
                soft_delete()
```
- Default users, roles, etc in DevStack:
```
[diana@localhost devstack]$ openstack user list 
+----------------------------------+----------+
| ID                               | Name     |
+----------------------------------+----------+
| 6596128ca7b34cebb2658a53c34c0c6b | demo     |
| 768d454fad4e40e2b7069019e1b59461 | admin    |
| 9a1edb5e1ba740568a84e54328689eb2 | cinder   |
| aa214e44004342f4b27f63f0f7058ad3 | nova     |
| b4775cb242a5455083cab98db7292f2a | alt_demo |
| e9a0603f19514c43a7d219901908df8a | glance   |
+----------------------------------+----------+
[diana@localhost devstack]$ openstack role list
+----------------------------------+---------------+
| ID                               | Name          |
+----------------------------------+---------------+
| 51bdc9aaa52b447098aaea7a88301d17 | admin         |
| 7195c04edb4f41749aa36cd885ab783d | ResellerAdmin |
| 7e7c52fa906a4294bbcba5d7ddafcdd6 | service       |
| 8039635182c043ad91a068eea860d488 | Member        |
| 9fe2ff9ee4384b1894a90878d3e92bab | _member_      |
| a477cfd2c26448058393079f27d4477d | anotherrole   |
+----------------------------------+---------------+
[diana@localhost devstack]$ openstack project list
+----------------------------------+--------------------+
| ID                               | Name               |
+----------------------------------+--------------------+
| 3787a6e299fb4f28b4b8047e9f1cfe6a | admin              |
| 69d1aff1fc3d43b8bc18eb3c05042091 | demo               |
| bdac73c690444c6d89ab4e0b41f2aa7c | invisible_to_admin |
| c8a36f487cb34dc4aae06fb074607dd5 | alt_demo           |
| dc55c0e31fb24638909570408a4baa6c | service            |
+----------------------------------+--------------------+
[diana@localhost devstack]$ openstack role list --user demo

[diana@localhost devstack]$ openstack role list --user demo --project demo
+----------------------------------+-------------+---------+------+
| ID                               | Name        | Project | User |
+----------------------------------+-------------+---------+------+
| a477cfd2c26448058393079f27d4477d | anotherrole | demo    | demo |
| 8039635182c043ad91a068eea860d488 | Member      | demo    | demo |
+----------------------------------+-------------+---------+------+
[diana@localhost devstack]$ openstack role list --user admin --project demo
+----------------------------------+-------+---------+-------+
| ID                               | Name  | Project | User  |
+----------------------------------+-------+---------+-------+
| 51bdc9aaa52b447098aaea7a88301d17 | admin | demo    | admin |
+----------------------------------+-------+---------+-------+
```
- Note that the `demo/demo` user cannot create flavors:
```
{
  "forbidden": {
    "code": 403,
    "message": "Policy doesn't allow os_compute_api:os-flavor-manage to be performed."
  }
}
```
- Now add the `admin` role to the `demo/demo` user, and note that the `demo/demo` user can now create flavors.
```
[diana@localhost devstack]$ openstack role add --user demo --project demo admin
+-------+----------------------------------+
| Field | Value                            |
+-------+----------------------------------+
| id    | 51bdc9aaa52b447098aaea7a88301d17 |
| name  | admin                            |
+-------+----------------------------------+
[diana@localhost devstack]$ openstack role list --user demo --project demo
+----------------------------------+-------------+---------+------+
| ID                               | Name        | Project | User |
+----------------------------------+-------------+---------+------+
| 8039635182c043ad91a068eea860d488 | Member      | demo    | demo |
| a477cfd2c26448058393079f27d4477d | anotherrole | demo    | demo |
| 51bdc9aaa52b447098aaea7a88301d17 | admin       | demo    | demo |
+----------------------------------+-------------+---------+------+
```
- Remove the `admin` role from the `demo/demo` user.
```
[diana@localhost devstack]$ openstack role remove --user demo --project demo admin
[diana@localhost devstack]$ openstack role list --user demo --project demo
+----------------------------------+-------------+---------+------+
| ID                               | Name        | Project | User |
+----------------------------------+-------------+---------+------+
| a477cfd2c26448058393079f27d4477d | anotherrole | demo    | demo |
| 8039635182c043ad91a068eea860d488 | Member      | demo    | demo |
+----------------------------------+-------------+---------+------+
```
- Edit `policy.json` like the user did.
```
[diana@localhost nova]$ pwd
/etc/nova
[diana@localhost nova]$ diff policy.json policy.json.bak 
150c150
<     "compute_extension:flavormanage": "admin_or_owner",
---
>     "compute_extension:flavormanage": "rule:admin_api",
```
- What do the various `policy.json` permissions mean?
  - http://docs.openstack.org/admin-guide-cloud/networking_auth.html
- Revert the user's suggested policy change, and try this instead:
```
[diana@localhost nova]$ diff policy.json policy.json.bak 
356c356
<     "os_compute_api:os-flavor-manage": "rule:admin_or_owner",
---
>     "os_compute_api:os-flavor-manage": "rule:admin_api",
```
- So... based on these results, I suspect the bug is that only admin users (not owners) can delete private flavors. Note the 404 response in that case (demo_100_delete.txt).
```

[diana@localhost devstack]$ cat admin_100_delete.txt 
GET - http://192.168.122.218:8774/v2.1/69d1aff1fc3d43b8bc18eb3c05042091/flavors
Flavor: m1.tiny
Flavor: m1.small
POST - http://192.168.122.218:8774/v2.1/69d1aff1fc3d43b8bc18eb3c05042091/flavors
{
  "flavor": {
    "OS-FLV-DISABLED:disabled": false, 
    "OS-FLV-EXT-DATA:ephemeral": 0, 
    "disk": 10, 
    "id": "Admin100", 
    "links": [
      {
        "href": "http://192.168.122.218:8774/v2.1/69d1aff1fc3d43b8bc18eb3c05042091/flavors/Admin100", 
        "rel": "self"
      }, 
      {
        "href": "http://192.168.122.218:8774/69d1aff1fc3d43b8bc18eb3c05042091/flavors/Admin100", 
        "rel": "bookmark"
      }
    ], 
    "name": "Admin100", 
    "os-flavor-access:is_public": false, 
    "ram": 1024, 
    "rxtx_factor": 1.0, 
    "swap": "", 
    "vcpus": 1
  }
}
DELETE - http://192.168.122.218:8774/v2.1/69d1aff1fc3d43b8bc18eb3c05042091/flavors/Admin100
<Response [202]>
GET - http://192.168.122.218:8774/v2.1/69d1aff1fc3d43b8bc18eb3c05042091/flavors
Flavor: m1.tiny
Flavor: m1.small
```
```
[diana@localhost devstack]$ cat demo_100_delete.txt 
GET - http://192.168.122.218:8774/v2.1/69d1aff1fc3d43b8bc18eb3c05042091/flavors
Flavor: m1.tiny
Flavor: m1.small
POST - http://192.168.122.218:8774/v2.1/69d1aff1fc3d43b8bc18eb3c05042091/flavors
{
  "flavor": {
    "OS-FLV-DISABLED:disabled": false, 
    "OS-FLV-EXT-DATA:ephemeral": 0, 
    "disk": 10, 
    "id": "Demo100", 
    "links": [
      {
        "href": "http://192.168.122.218:8774/v2.1/69d1aff1fc3d43b8bc18eb3c05042091/flavors/Demo100", 
        "rel": "self"
      }, 
      {
        "href": "http://192.168.122.218:8774/69d1aff1fc3d43b8bc18eb3c05042091/flavors/Demo100", 
        "rel": "bookmark"
      }
    ], 
    "name": "Demo100", 
    "os-flavor-access:is_public": false, 
    "ram": 1024, 
    "rxtx_factor": 1.0, 
    "swap": "", 
    "vcpus": 1
  }
}
DELETE - http://192.168.122.218:8774/v2.1/69d1aff1fc3d43b8bc18eb3c05042091/flavors/Demo100
<Response [404]>
GET - http://192.168.122.218:8774/v2.1/69d1aff1fc3d43b8bc18eb3c05042091/flavors
Flavor: m1.tiny
Flavor: m1.small
```
```
[diana@localhost devstack]$ cat demo_101_delete.txt 
GET - http://192.168.122.218:8774/v2.1/69d1aff1fc3d43b8bc18eb3c05042091/flavors
Flavor: m1.tiny
Flavor: m1.small
POST - http://192.168.122.218:8774/v2.1/69d1aff1fc3d43b8bc18eb3c05042091/flavors
{
  "flavor": {
    "OS-FLV-DISABLED:disabled": false, 
    "OS-FLV-EXT-DATA:ephemeral": 0, 
    "disk": 10, 
    "id": "Demo101", 
    "links": [
      {
        "href": "http://192.168.122.218:8774/v2.1/69d1aff1fc3d43b8bc18eb3c05042091/flavors/Demo101", 
        "rel": "self"
      }, 
      {
        "href": "http://192.168.122.218:8774/69d1aff1fc3d43b8bc18eb3c05042091/flavors/Demo101", 
        "rel": "bookmark"
      }
    ], 
    "name": "Demo101", 
    "os-flavor-access:is_public": true, 
    "ram": 1024, 
    "rxtx_factor": 1.0, 
    "swap": "", 
    "vcpus": 1
  }
}
DELETE - http://192.168.122.218:8774/v2.1/69d1aff1fc3d43b8bc18eb3c05042091/flavors/Demo101
<Response [202]>
GET - http://192.168.122.218:8774/v2.1/69d1aff1fc3d43b8bc18eb3c05042091/flavors
Flavor: m1.tiny
Flavor: m1.small
```