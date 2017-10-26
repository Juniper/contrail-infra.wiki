Starting Oct 27th, 2017, a new "zuulv3" user account is adding comments on changes at the OpenContrail Gerrit site.
This new account is reporting jobs executed on a new CI stack that is going to replace the current Zuul v2 + Jenkins setup. Some of the benefits of the upcoming infra refresh are:
* automated fetching of dependent changes into the build sandbox (required changes need to be specified in the commit message)
* improved scalability
* publicly available job definitions
* jobs are split into timed phases, with separate logs and reports

Currently the v3 jobs are in testing stage and are non-voting, so failures will not affect the development workflow. However, you are welcome to test out the links to job reports to get a glimpse of how it will look in the future. The CI team will gradually move CI jobs to the new v3 services, starting with master branches and the Ubuntu Xenial variants. All important changes in the review system will be announced on the mailing lists and Slack channels.

To learn more about the new v3 version of the Zuul CI stack, see:
- https://docs.openstack.org/infra/zuul/feature/zuulv3/
- http://inaugust.com/posts/whats-coming-zuulv3.html