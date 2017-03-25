## Designate Project Overview

* openstack-dev thread - [[designate] Status of the project](http://lists.openstack.org/pipermail/openstack-dev/2017-February/111894.html)
* IRC channel: `#openstack-dns`
  - currently 81 people
* http://eavesdrop.openstack.org/meetings/designate/
  - `#openstack-meeting-alt` on Wednesdays at 17:00 UTC
  - [most recent meeting](http://eavesdrop.openstack.org/meetings/designate/2017/designate.2017-03-22-17.00.log.html)
* https://bugs.launchpad.net/designate
  - currently 47 open bugs
* https://github.com/openstack/designate
  - currently 3374 commits, 137 contributors
* https://github.com/openstack/python-designateclient
  - currently 468 commits, 53 contributors
* https://review.openstack.org/#/q/project:openstack/designate+status:open
  - currently 24 open reviews
  - http://stackalytics.com/report/contribution/designate/180
* https://review.openstack.org/#/q/project:openstack/python-designateclient+status:open
  - currently 5 open reviews
  - http://stackalytics.com/report/contribution/python-designateclient/180
* Overall designate reviews
  - [Designate review dashboard](https://review.openstack.org/#/dashboard/?foreach=%28project%3Aopenstack%2Fdesignate+OR+project%3Aopenstack%2Fpython%2Ddesignateclient+OR+project%3Aopenstack%2Fdesignate%2Dspecs+OR+project%3Aopenstack%2Fdesignate%2Ddashboard+OR+project%3Aopenstack%2Fdesignate%2Dtempest%2Dplugin%29+status%3Aopen&title=Designate+Review+Inbox&Backports+%2D+stable%2Fnewton=branch%3Astable%2Fnewton+NOT+label%3ACode%2DReview%3E%3D%2D2%2Cself&Backports+%2D+stable%2Fmitaka=branch%3Astable%2Fmitaka+NOT+label%3ACode%2DReview%3E%3D%2D2%2Cself&Backports+%2D+stable%2Fliberty=branch%3Astable%2Fliberty+NOT+label%3ACode%2DReview%3E%3D%2D2%2Cself&You+are+a+reviewer%2C+but+haven%27t+voted+in+the+current+revision=reviewer%3Aself+label%3AVerified%3E%3D1%2Cjenkins+NOT+label%3ACode%2DReview%3E%3D%2D2%2Cself+NOT+owner%3Aself&Needs+final+%2B2=label%3ACode%2DReview%3E%3D2+label%3AVerified%3E%3D1%2Cjenkins+limit%3A50+NOT+label%3AWorkflow%3C%3D%2D1+NOT+label%3AWorkflow%3E%3D1+NOT+label%3ACode%2DReview%3E%3D2%2Cself+NOT+owner%3Aself&%2B1%27d+and+passed+Jenkins=label%3AVerified%3E%3D1%2Cjenkins+label%3ACode%2DReview%3E%3D1+NOT+label%3ACode%2DReview%3C%3D%2D1+limit%3A50+NOT+label%3AWorkflow%3C%3D%2D1+NOT+owner%3Aself+NOT+label%3ACode%2DReview%3E%3D%2D2%2Cself&Passed+Jenkins%2C+Need%27s+Review=label%3AVerified%3E%3D1%2Cjenkins+NOT+label%3ACode%2DReview%3C%3D2+limit%3A50+NOT+label%3AWorkflow%3C%3D%2D1+NOT+owner%3Aself&My+Open+Reviews=owner%3Aself)
  - http://stackalytics.com/report/contribution/designate-group/180
```
Review Summary
Total reviews: 750 (4.2 per day)
Total reviewers: 52 (0.1 per reviewer per day)
Total reviews by core team: 581 (3.2 per day)
Core team size: 3 (1.1 per core per day)

Contribution Summary
On review: 258 (1.4 per day)
Patch sets: 495 (2.8 per day)
Commits: 148 (0.8 per day)
Emails: 41 (0.2 per day)
```

```
1   Graham Hayes (SUSE) ✻	168
2   Kiall Mac Innes (HPE) ✻	96
3   Tim Simmons (Rackspace) ✻	74
4   sonu (NEC)	                53
5   venkatamahesh (Infinite)	12
```
* Designate core team: https://review.openstack.org/#/admin/groups/101,members
  - Eric Larson
  - Graham Hayes
  - Kiall Mac Innes
  - Tim Simmons (PTL)
* What other designate-related projects are defined by infra?
  - openstack/charm-designate
  - openstack/charm-designate-bind
  - openstack/designate-dashboard
  - openstack/designate-msdnsagent
  - openstack/designate-specs
  - openstack/designate-tempest-plugin
  - openstack/fuel-ccp-designate
  - openstack/fuel-plugin-designate
  - openstack/openstack-ansible-os_designate
  - openstack/puppet-designate
* Clone the `designate` repo & run the unit tests (usual song & dance worked fine)
  - `Ran: 1500 tests in 163.0000 sec.`
* What's the code coverage like?
  - `Coverage report: 75%`
  - http://logs.openstack.org/82/436582/3/check/designate-coverage-ubuntu-xenial-nv/ec74f8b/cover/
* https://docs.openstack.org/developer/designate/

## Contribution Ideas

* Good first bug? - [openstack recordset create does not throw any error when Zero TTL Values are specified](https://bugs.launchpad.net/designate/+bug/1674565)
  - What is the valid range for a DNS TTL? Answer: https://tools.ietf.org/html/rfc2181
```
   It is hereby specified that a TTL value is an unsigned number, with a
   minimum value of 0, and a maximum value of 2147483647.  That is, a
   maximum of 2^31 - 1.
```
* Another candidate - [Erroneous 'not found' logs in mdns on NOTIFYs](https://bugs.launchpad.net/designate/+bug/1671636)
* Python 3 stuff
  - https://wiki.openstack.org/wiki/Python3#Before_you_begin
  - https://github.com/openstack/designate/blob/master/tests-py3.txt
* Frequent warning in the unit test logs:
  - [see this similar fix in nova](https://github.com/openstack/nova/commit/bb1977718d697565d79322f305a401caf82d5553)
```
designate.tests.test_agent.test_backends.test_bind9.Bind9AgentBackendTestCase.test_update_zone [3.814508s] ... ok

Captured stderr:
~~~~~~~~~~~~~~~~
    /Users/diana/workspace/designate/.tox/py27/lib/python2.7/site-packages/sqlalchemy/dialects/sqlite/base.py:1365: SAWarning: WARNING: SQL-parsed foreign key constraint '(u'domain_id', u'domains', u'id')' could not be located in PRAGMA foreign_keys for table records
      table_name
    /Users/diana/workspace/designate/.tox/py27/lib/python2.7/site-packages/sqlalchemy/dialects/sqlite/base.py:1365: SAWarning: WARNING: SQL-parsed foreign key constraint '(u'recordset_id', u'recordsets', u'id')' could not be located in PRAGMA foreign_keys for table records
      table_name
```

## Python 3 Porting

* TODO: My dev env has different failing tests than CI. Perhaps it's because I'm using a mac. Try on fedora.
* TODO: Something is wonky with py35 and tox for designate (can't run specific tests). Perhaps something like this:
```
$ git diff
diff --git a/tox.ini b/tox.ini
index 1662d88..41a9296 100644
--- a/tox.ini
+++ b/tox.ini
@@ -15,7 +15,6 @@ whitelist_externals = sh
                       rm
 commands =
   find . -type f -name "*.py[c|o]" -delete
-  sh tools/pretty_tox.sh '{posargs}'
 passenv = http_proxy
           HTTP_PROXY
           https_proxy
@@ -27,9 +26,15 @@ passenv = http_proxy
           OS_STDERR_CAPTURE
           OS_STDOUT_CAPTURE
 
+[testenv:py27]
+commands =
+  {[testenv]commands}
+  sh tools/pretty_tox.sh '{posargs}'
+
 [testenv:py35]
 commands =
-  ostestr --blacklist_file=tests-py3.txt
+  {[testenv]commands}
+  ostestr --blacklist_file=tests-py3.txt '{posargs}'
 
 [testenv:docs]
 commands = rm -rf doc/build
(designate) diana:designate diana$ 
```
* Why aren't these tests being run when I remove `designate.tests.test_utils` from `tests-py3.txt`?
```
(designate) diana:designate diana$ tox -e py35 designate.tests.test_utils.TestUtils
The test run didn't actually run any tests
```

* Ah! See [What do I do when I see "The test run didn't actually run any tests" in the output?](https://wiki.openstack.org/wiki/Testr#What_do_I_do_when_I_see_.22The_test_run_didn.27t_actually_run_any_tests.22_in_the_output.3F)
  - "This can happen when an error is encountered during test listing, such as an import error."
```
(designate) diana:designate diana$ source .tox/py35/bin/activate
(py35) diana:designate diana$ testr list-tests
running=OS_STDOUT_CAPTURE=${OS_STDOUT_CAPTURE:-1} \
OS_STDERR_CAPTURE=${OS_STDERR_CAPTURE:-1} \
OS_LOG_CAPTURE=${OS_LOG_CAPTURE:-1} \
OS_DEBUG=${OS_DEBUG:-1} \
OS_TEST_TIMEOUT=${OS_TEST_TIMEOUT:-160} \
${PYTHON:-python} -m subunit.run discover -t ./ ${OS_TEST_PATH:-./designate/tests} --list 
--- import errors ---
Failed to import test module: designate.tests.unit.test_agent.test_backends.test_msdns
Traceback (most recent call last):
  File "/Users/diana/workspace/designate/.tox/py35/lib/python3.5/site-packages/unittest2/loader.py", line 456, in _find_test_path
    module = self._get_module_from_name(name)
  File "/Users/diana/workspace/designate/.tox/py35/lib/python3.5/site-packages/unittest2/loader.py", line 395, in _get_module_from_name
    __import__(name)
  File "/Users/diana/workspace/designate/designate/tests/unit/test_agent/test_backends/test_msdns.py", line 112
    print "%r" % zone
             ^
SyntaxError: Missing parentheses in call to 'print'
Non-zero exit code (2) from test listing.
```