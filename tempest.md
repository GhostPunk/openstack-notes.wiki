* Running tempest locally for the first time
```
$ cd envs/
$ virtualenv tempest
$ source tempest/bin/activate
$ cd workspace/
$ git clone http://git.openstack.org/openstack/tempest
$ pip install tempest/
$ tempest init cloud-01
$ cd cloud-01/
$ ostestr --regex '(?!.*\[.*\bslow\b.*\])(^tempest\.(api|scenario))'

======
Totals
======
Ran: 326 tests in 6.0000 sec.
 - Passed: 0
 - Skipped: 90
 - Expected Fail: 0
 - Unexpected Success: 0
 - Failed: 236
Sum of execute time for each test: 0.0000 sec.
```