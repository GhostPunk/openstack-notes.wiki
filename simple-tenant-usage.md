```
$ curl -s -X POST http://192.168.122.32:5000/v2.0/tokens \
>     -H "Content-Type: application/json" \
>     -d '{"auth": {"tenantName": "'"$OS_TENANT_NAME"'", "passwordCredentials":
>     {"username": "'"$OS_USERNAME"'", "password": "'"$OS_PASSWORD"'"}}}' \
>     | python -m json.tool
{
    "access": {
        "metadata": {
            "is_admin": 0,
            "roles": [
                "dd1533c2eca645269aac92d0e3f4ca50"
            ]
        },
        "serviceCatalog": [
            {
                "endpoints": [
                    {
                        "adminURL": "http://192.168.122.32:8774/v2.1/050ad8214ccb4c5e88185c9cdb415bbe",
                        "id": "06c57ebc2234461f981dae1bcea8e3bb",
                        "internalURL": "http://192.168.122.32:8774/v2.1/050ad8214ccb4c5e88185c9cdb415bbe",
                        "publicURL": "http://192.168.122.32:8774/v2.1/050ad8214ccb4c5e88185c9cdb415bbe",
                        "region": "RegionOne"
                    }
                ],
                "endpoints_links": [],
                "name": "nova",
                "type": "compute"
            },
            {
                "endpoints": [
                    {
                        "adminURL": "http://192.168.122.32:8776/v2/050ad8214ccb4c5e88185c9cdb415bbe",
                        "id": "7aa29b381a0d4d4d9ccf3ad255dcfd88",
                        "internalURL": "http://192.168.122.32:8776/v2/050ad8214ccb4c5e88185c9cdb415bbe",
                        "publicURL": "http://192.168.122.32:8776/v2/050ad8214ccb4c5e88185c9cdb415bbe",
                        "region": "RegionOne"
                    }
                ],
                "endpoints_links": [],
                "name": "cinderv2",
                "type": "volumev2"
            },
            {
                "endpoints": [
                    {
                        "adminURL": "http://192.168.122.32:9292",
                        "id": "098ce8aff9204832ac425c7fd1ade411",
                        "internalURL": "http://192.168.122.32:9292",
                        "publicURL": "http://192.168.122.32:9292",
                        "region": "RegionOne"
                    }
                ],
                "endpoints_links": [],
                "name": "glance",
                "type": "image"
            },
            {
                "endpoints": [
                    {
                        "adminURL": "http://192.168.122.32:8774/v2/050ad8214ccb4c5e88185c9cdb415bbe",
                        "id": "49d454b97b55464b802ed9fe9a74ca87",
                        "internalURL": "http://192.168.122.32:8774/v2/050ad8214ccb4c5e88185c9cdb415bbe",
                        "publicURL": "http://192.168.122.32:8774/v2/050ad8214ccb4c5e88185c9cdb415bbe",
                        "region": "RegionOne"
                    }
                ],
                "endpoints_links": [],
                "name": "nova_legacy",
                "type": "compute_legacy"
            },
            {
                "endpoints": [
                    {
                        "adminURL": "http://192.168.122.32:8776/v1/050ad8214ccb4c5e88185c9cdb415bbe",
                        "id": "0657717548794cd5a21afbaa08ac58da",
                        "internalURL": "http://192.168.122.32:8776/v1/050ad8214ccb4c5e88185c9cdb415bbe",
                        "publicURL": "http://192.168.122.32:8776/v1/050ad8214ccb4c5e88185c9cdb415bbe",
                        "region": "RegionOne"
                    }
                ],
                "endpoints_links": [],
                "name": "cinder",
                "type": "volume"
            },
            {
                "endpoints": [
                    {
                        "adminURL": "http://192.168.122.32:35357/v2.0",
                        "id": "091aeb9f13f741728ae79f471c9c116d",
                        "internalURL": "http://192.168.122.32:5000/v2.0",
                        "publicURL": "http://192.168.122.32:5000/v2.0",
                        "region": "RegionOne"
                    }
                ],
                "endpoints_links": [],
                "name": "keystone",
                "type": "identity"
            }
        ],
        "token": {
            "audit_ids": [
                "xpcJkfwaSbGoCu3amaJOzA"
            ],
            "expires": "2016-09-28T22:02:38Z",
            "id": "e9483ae42262438bba4c4fc34e443210",
            "issued_at": "2016-09-28T21:02:38.941894Z",
            "tenant": {
                "description": "",
                "enabled": true,
                "id": "050ad8214ccb4c5e88185c9cdb415bbe",
                "name": "alt_demo"
            }
        },
        "user": {
            "id": "278b6d11179449fab0586aec94556f8a",
            "name": "admin",
            "roles": [
                {
                    "name": "admin"
                }
            ],
            "roles_links": [],
            "username": "admin"
        }
    }
}
```

```
$ curl -s -H "X-Auth-Token:e9483ae42262438bba4c4fc34e443210" http://192.168.122.32:8774/v2.1/050ad8214ccb4c5e88185c9cdb415bbe/servers/detail | python -m json.tool
{
    "servers": [
        {
            "OS-DCF:diskConfig": "AUTO",
            "OS-EXT-AZ:availability_zone": "nova",
            "OS-EXT-SRV-ATTR:host": "localhost.localdomain",
            "OS-EXT-SRV-ATTR:hypervisor_hostname": "localhost.localdomain",
            "OS-EXT-SRV-ATTR:instance_name": "instance-00000001",
            "OS-EXT-STS:power_state": 1,
            "OS-EXT-STS:task_state": null,
            "OS-EXT-STS:vm_state": "active",
            "OS-SRV-USG:launched_at": "2016-09-28T20:58:38.000000",
            "OS-SRV-USG:terminated_at": null,
            "accessIPv4": "",
            "accessIPv6": "",
            "addresses": {
                "private": [
                    {
                        "OS-EXT-IPS-MAC:mac_addr": "fa:16:3e:06:3c:fc",
                        "OS-EXT-IPS:type": "fixed",
                        "addr": "10.0.0.2",
                        "version": 4
                    }
                ]
            },
            "config_drive": "True",
            "created": "2016-09-28T20:58:03Z",
            "flavor": {
                "id": "42",
                "links": [
                    {
                        "href": "http://192.168.122.32:8774/050ad8214ccb4c5e88185c9cdb415bbe/flavors/42",
                        "rel": "bookmark"
                    }
                ]
            },
            "hostId": "8abaeeccf64377fd45d1e777fac69b60fd5c967ee98a1186d6e6803d",
            "id": "d8fb59f9-e212-4a23-a92d-2d6fd824f4ad",
            "image": {
                "id": "0edff2d0-3a47-4c0b-b0c2-2423c622f086",
                "links": [
                    {
                        "href": "http://192.168.122.32:8774/050ad8214ccb4c5e88185c9cdb415bbe/images/0edff2d0-3a47-4c0b-b0c2-2423c622f086",
                        "rel": "bookmark"
                    }
                ]
            },
            "key_name": null,
            "links": [
                {
                    "href": "http://192.168.122.32:8774/v2.1/050ad8214ccb4c5e88185c9cdb415bbe/servers/d8fb59f9-e212-4a23-a92d-2d6fd824f4ad",
                    "rel": "self"
                },
                {
                    "href": "http://192.168.122.32:8774/050ad8214ccb4c5e88185c9cdb415bbe/servers/d8fb59f9-e212-4a23-a92d-2d6fd824f4ad",
                    "rel": "bookmark"
                }
            ],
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
            "tenant_id": "050ad8214ccb4c5e88185c9cdb415bbe",
            "updated": "2016-09-28T20:58:38Z",
            "user_id": "278b6d11179449fab0586aec94556f8a"
        }
    ]
}
```

```
$ curl -s -H "X-Auth-Token:e9483ae42262438bba4c4fc34e443210" http://192.168.122.32:8774/v2.1/050ad8214ccb4c5e88185c9cdb415bbe/os-simple-tenant-usage | python -m json.tool
{
    "tenant_usages": [
        {
            "start": "2016-09-28T21:14:06.750467",
            "stop": "2016-09-28T21:14:06.750489",
            "tenant_id": "050ad8214ccb4c5e88185c9cdb415bbe",
            "total_hours": 6.111111111111111e-09,
            "total_local_gb_usage": 0.0,
            "total_memory_mb_usage": 3.911111111111111e-07,
            "total_vcpus_usage": 6.111111111111111e-09
        }
    ]
}
```

Examples to work off of:
  - See: rest_api_version_history.rst
  - Microversion: 2.33
    - https://github.com/openstack/nova/commit/ec53c6c0ec283a4c179bd2845cf0356c27fa5301
    - https://review.openstack.org/#/c/326940/
    - "Support pagination for hypervisor by accepting limit and marker from the GET API request"
    - `GET /v2.1/{tenant_id}/os-hypervisors?marker={hypervisor_id}&limit={limit}`
  - Microversion 2.35
    - https://github.com/openstack/nova/commit/47358449d359a287d21426b4e1f18479a4d1fd36
    - https://review.openstack.org/#/c/284868/
    - `GET /os-keypairs?limit={limit}&marker={kp_name}`
  - See: ["Do we require the 'next' link for paging, always?"](http://lists.openstack.org/pipermail/openstack-dev/2016-June/098263.html)
  - See: https://github.com/openstack/nova/search?utf8=%E2%9C%93&q=get_limit_and_marker
