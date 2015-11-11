* Learning to Debug the Gate:
    * Participate: http://lists.openstack.org/pipermail/openstack-dev/2015-November/078173.html
    * Watched: https://www.youtube.com/watch?v=fowBDdLGBlU
    * https://etherpad.openstack.org/p/obh-debugging-openstack-gate
    * http://status.openstack.org/elastic-recheck/
    * http://status.openstack.org/zuul/
    * http://logstash.openstack.org/index.html
    * Watched: https://www.elastic.co/blog/openstack-elastic-recheck-powered-elk-stack
    * http://git.openstack.org/cgit/openstack-infra/elastic-recheck/tree/queries
    * Watched: https://www.openstack.org/summit/vancouver-2015/summit-videos/presentation/tales-from-the-gate-how-debugging-the-gate-helps-your-enterprise
    * http://status.openstack.org/elastic-recheck/data/uncategorized.html
    * http://docs.openstack.org/infra/elastic-recheck/readme.html
    * http://www.princessleia.com/presentations/2015/elastic-recheck-elasticon-sf-2015.pdf
    * Merged examples: https://review.openstack.org/#/q/status:merged+project:openstack-infra/elastic-recheck,n,z
    * https://git.openstack.org/cgit/openstack-infra/elastic-recheck
    * Definition of "gate" pipeline: http://git.openstack.org/cgit/openstack-infra/project-config/tree/zuul/layout.yaml#n34
    * Definition of "uncategorized"? https://github.com/openstack-infra/elastic-recheck/blob/master/elastic_recheck/cmd/uncategorized_fails.py#L79

* How did this review get onto the uncategorized page (it's from the "check" pipeline, not the "gate" pipeline)?
  * http://logs.openstack.org/82/243182/2/check/gate-oslo.config-python34/63d20ea/console.html#_2015-11-10_10_23_06_839