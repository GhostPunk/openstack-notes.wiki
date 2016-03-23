* What happens to the instance in the DB when a ConnectionRefused exception is raised here?

    - github: [compute manager, shutdown_instance, delete_instance](https://github.com/openstack/nova/blob/1906aa421433713c2719dcd1ce57c541fb46fbd2/nova/compute/manager.py#L2355)
    - github: [keystone client session](https://github.com/openstack/python-keystoneclient/blob/8e9a810ebc3466ca7eb8505f74323b740de3d295/keystoneclient/session.py#L449)