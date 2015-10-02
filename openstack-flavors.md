# OpenStack Flavors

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