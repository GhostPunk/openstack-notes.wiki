* What happens to the instance in the database when a [keystoneclient ConnectionRefused](https://github.com/openstack/python-keystoneclient/blob/8e9a810ebc3466ca7eb8505f74323b740de3d295/keystoneclient/session.py#L449) exception is raised [here](https://github.com/openstack/nova/blob/1906aa421433713c2719dcd1ce57c541fb46fbd2/nova/compute/manager.py#L2355)?
  - compute manager, do_terminate_instance, delete_instance, shutdown_instance, volume_api.detach
  - The instance in the database will indeed be stuck in the deleting task state
  - Perhaps the terminate_connection contract in cinderclient changed (cinder bug)?
  - Perhaps it's inheriting the keystone error by mistake?
  - Where does ClientException appear? https://github.com/openstack/python-cinderclient/search?utf8=%E2%9C%93&q=ClientException
  - Where is ClientException raised? https://github.com/openstack/python-cinderclient/blob/635b14b058505e8e17ad8dbcfbf8c2a245b2dc5f/cinderclient/client.py#L306
  - Related? "Use adapter from keystoneclient" (Aug 25, 2014) https://github.com/openstack/python-cinderclient/commit/84af49ce97f481731939344c9c45752ea62db5af
  - Related? "Allow cinderclient to handle exception response" (April 6, 2015) https://review.openstack.org/#/c/166351/
  - Fixed in master? Bug was reported in Juno which was released around October 16, 2014.