## Domain Specific Languages

### Turing‑Incomplete Build DSLs (Interpreted Language Contexts)

| Build DSL   | Host Context | Why Turing‑Incomplete | GitHub URL | Example | Author URL | Spec |
|-------------|--------------|------------------------|------------|---------|------------|------|
| Starlark    | Python‑like DSL used in Bazel | No unbounded loops or recursion; deterministic evaluation for dependency graphs. | https://github.com/bazelbuild/starlark | `load("//tools:defs.bzl", "my_rule")` | https://bazel.build/about | https://bazel.build/docs/skylark |
| Pants BUILD | Python ecosystem | Declarative targets; avoids arbitrary computation even though Pants itself runs in Python. | https://github.com/pantsbuild/pants | `python_library(name="core", sources=["core.py"])` | https://www.pantsbuild.org | https://www.pantsbuild.org/docs |
| Buck rules  | Python‑like DSL | Restricted evaluation; rules are declarative, not general scripts. | https://github.com/facebook/buck | `java_library(name="util", srcs=["Util.java"])` | https://buck.build | https://buck.build/rule |
| Nix exprs   | Functional DSL interpreted by Nix | Pure, terminating evaluation; no side effects or arbitrary looping. | https://github.com/NixOS/nix | `{ pkgs }: pkgs.stdenv.mkDerivation { name = "hello"; }` | https://nixos.org | https://nixos.org/manual/nix/stable/ |
| Rakefiles   | Ruby DSL | Task definitions are declarative; while Ruby is Turing‑complete, the DSL subset for build orchestration is intentionally limited. | https://github.com/ruby/rake | `task :build => [:compile, :test]` | https://ruby-lang.org | https://ruby.github.io/rake/doc/rakefile_rdoc.html |

## Monitoring
| Datadog Item | Qty | Datadog Cost (2026 est.) | Salesforce Equivalent & Cost | Heroku Equivalent & Cost | GitHub Equivalent & Cost | cPanel Equivalent & Cost |
|--------------|-----|---------------------------|------------------------------|--------------------------|--------------------------|--------------------------|
| Infra Host | 0 | $18/host/mo (Pro tier) | Org infra (bundled, no per-host cost) | Dyno $7/mo (Basic) | Repo infra (included) | Shared hosting server $29.99+/mo |
| APM Enterprise Hosts | 2 | $36/host/mo → $72/mo | Event Monitoring via Shield (~10% of net license fees) | 2 Dynos + New Relic add-on (~$7 + $25+/mo each) | 2 repos monitored via Actions (~$0.002/min usage) | 2 hosted apps monitored via cPanel metrics (bundled) |
| RUM Session Replay Sessions | 0 | Add-on pricing varies | Lightning Usage App (included) | Analytics add-ons (LogDNA ~$10+/mo) | Pages analytics (free/basic) | AWStats/Webalizer (included) |
| Synthetic API Test Runs | 0 | $5/test/mo | Apex test classes (included) | Worker dyno scheduled tasks ($7/mo) | CI tests via Actions minutes ($0.002/min) | Cron jobs (included) |
| Indexed Logs (15 day retention) | 20 | $0.10/GB/day → ~$60/mo | Debug/Event Monitoring logs (Shield add-on) | Log drains (Papertrail ~$7–$99/mo tiers) | Actions logs (14-day retention, included) | Error/access logs (bundled, short retention) |
| Serverless Invocations | 5 | $5 per 1M invocations → negligible | Apex trigger executions (included) | Worker dyno invocations ($7/mo) | Actions job runs ($0.002/min) | PHP script executions (included) |
| Network Host | 1 | $18/host/mo | My Domain endpoint (included) | Heroku app domain (included) | Repo endpoint/Pages domain (included) | Shared hosting IP/domain (included) |
| Ingested Logs | 50GB | $0.10/GB/day → ~$150/mo | Event Monitoring ingestion (Shield add-on) | Log drain storage (~$25–$100/mo tiers) | Actions logs storage (quota included) | Web server logs capped by storage quota |
| Indexed Spans | 1M | $1.59 per million events → ~$1.59 | Transaction Events (Shield add-on) | New Relic/OpenTelemetry add-on (~$25+/mo) | Workflow spans (included in Actions minutes) | None (unsupported) |
| Fargate Task | 1 | ~$0.04/hr → ~$30/mo | Scheduled Apex job (included) | Worker dyno scheduled task ($7/mo) | Scheduled workflow (cron, included) | Cron job (included) |

## Siteground
### Setting Up a Staging Site on SiteGround

#### Step-by-Step Guide to Setting Up a Staging Site on SiteGround

1. **Log in to Your SiteGround Dashboard**:
   - Go to your SiteGround hosting dashboard.
   - Click on "My Account" and then "Go to CPanel".

2. **Access the Staging Tool**:
   - In the CPanel, scroll down and look for "WordPress Tools" or "Joomla Tools" (depending on the platform you're using).
   - Click on the "Staging" button.

3. **Create a Staging Copy**:
   - You will see a list of domain names hosted on your SiteGround account.
   - Click on the "Create Staging Copy" button.
   - Select the files and directories that are essential for your staging site.
   - Click "Continue" and set up password protection for the staging site.

4. **Manage Your Staging Site**:
   - You can now make changes to your staging site without affecting your live site.
   - Test all new features and updates thoroughly.
   - Once you're satisfied with the changes, you can deploy the staging site to your live site.

5. **Deploy the Staging Site**:
   - Use the "Deploy" option in the Staging Tool to push changes from the staging site to your live site.
   - Ensure you have backups in case you need to revert any changes.

Using the SiteGround Staging Tool, you can safely test and refine your updates before making them live, minimizing the risk of errors on your production site.

Would you like more detailed instructions or have any specific questions about the process?

## Multi-tenant FAAS+BASS+PASS
* https://global-uploads.webflow.com/5f683649f57c927210b6707e/5f8c2cbe4e5fce6e69b4b15f_TriggerMesh_CIO_Guide_to_Serverless.pdf
* https://ceur-ws.org/Vol-2978/saerocon-paper3.pdf
* https://go.trustradius.com/rs/827-FOI-687/images/The-Buyer%27s-Guide-to-Platform-as-a-Service-TrustRadius.pdf
* https://dl.acm.org/doi/pdf/10.1145/3406011
* https://www2.seas.gwu.edu/~gparmer/publications/srds19awsm.pdf
* https://onlinelibrary.wiley.com/doi/pdf/10.1002/spe.2966
* https://aslom.net/presentations/Rise%20of%20Containers%20and%20Serverless_%20Past,%20Present,%20Future.pdf

## AWS | sns | codecommit | codepipeline | ses
* https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_QuerySyntax-examples.html
* https://docs.aws.amazon.com/sns/latest/api/CommonErrors.html
* https://docs.aws.amazon.com/general/latest/gr/sns.html
* https://aws.amazon.com/sns/faqs/
* https://aws.amazon.com/ses/faqs/
* https://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started_create-delegated-user.html
* https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html
* https://docs.aws.amazon.com/lambda/latest/dg/python-tracing.html
* https://docs.aws.amazon.com/lambda/latest/dg/API_Invoke.html#API_Invoke_Errors
* https://aws.amazon.com/getting-started/projects/setup-jenkins-build-server/faq/
* https://aws.amazon.com/quickstart/architecture/couchbase/
* https://speakerdeck.com/romaricdrigon/deploy-a-symfony-application-on-aws-elastic-beanstalk-with-docker?slide=10
* https://docs.couchbase.com/server/current/cloud/couchbase-aws-best-practices.html
* https://confluence.atlassian.com/enterprise/deploying-enterprise-scale-confluence-on-aws-a-step-by-step-guide-974374349.html
* https://teratech.com/cio-guide-coldfusion-aws-cloud
* https://docs.aws.amazon.com/general/latest/gr/glos-chap.html
* https://aws.amazon.com/sns/faqs/
* https://aws.amazon.com/ses/faqs/
* https://aws.amazon.com/codebuild/faqs/
* https://aws.amazon.com/codecommit/faqs/
* https://aws.amazon.com/codedeploy/faqs/
* https://aws.amazon.com/codepipeline/faqs/
* https://aws.amazon.com/powershell/
* https://docs.aws.amazon.com/powershell/latest/userguide/pstools-sqs-queue-sns-topic.html
* https://www.owasp.org/images/3/33/Aws_security_joel_leino.pdf
* https://docs.aws.amazon.com/AmazonS3/latest/dev/S3Torrent.html
* https://docs.aws.amazon.com/AWSECommerceService/latest/DG/CHAP_RequestResponseExamples.html
* https://webinista.com/updates/enable-https-cloudfront-certificate-manager-s3/
* https://wsvincent.com/static-site-hosting-with-s3-and-cloudflare/
* https://martinfowler.com/articles/serverless.html
* https://brianklaas.net/aws/coldfusion/2018/06/18/Using-Simple-Notification-Service-In-CFML-Part-3.html
* https://slacker.ro/2018/10/02/what-i-learned-from-aws-lambda
* https://www.logicworks.com/blog/2019/09/convert-jenkins-to-aws-lambda/

## GCP | Google Cloud Storage | Google Cloud Pub/Sub | BigQuery | Cloud Launcher

https://about.gitlab.com/blog/2020/02/12/plundering-gcp-escalating-privileges-in-google-cloud-platform/

https://www.cloudbooklet.com/centos-7-server-setup-on-google-cloud-platform/

## Azure | App Service | Container Service | Functions | Search | Bing Speech API | Data Factory | Batch

https://docs.microsoft.com/en-us/azure/virtual-machines/linux/quick-create-portal

https://www.cardinalsolutions.com/blog/2017/10/an_amazing_list_of_free_azure_services


## Heroku | Postgres | PHP | Node.js

Develop on Heroku, store on Google, control on AWS, share on Azure

## OpenShift | Perl | Redis

* https://developers.redhat.com/blog/2020/10/20/get-started-with-node-js-14-on-red-hat-openshift/
* https://hub.openshift.com/quickstarts/100-perl-5-10
* https://access.redhat.com/documentation/en-us/reference_architectures/2017/html-single/build_and_deployment_of_java_applications_on_openshift_container_platform_3/index
* https://tech.mybuilder.com/virtual-hosts-with-docker/
* https://www.nearform.com/blog/develop-in-minishift-deploy-to-openshift/
 
## Electric Flow
* [ElectricCommander](http://docs.electric-cloud.com/commander_doc/CommanderIndex.html)
* [Welcome to ElectricCommander](http://docs.electric-cloud.com/commander_doc/5_3/Mobile/Help/Advanced/Content/Welcome.htm)
* http://electric-cloud.com/plugins/directory/p/jenkins/

## Selenium
* https://medium.com/hepsiburadatech/dockerize-your-ruby-cucumber-project-2a2475b0fc2a
* https://www.peterkappus.com/blog/get-started-with-bdd-and-test-automation-in-5-minutes-using-docker-and-selenium/

## Jenkins
* jenkins +cloudbees +512m -1gb +jvm
* https://www.cloudbees.com/sites/default/files/2016-jenkins-world-soyouwanttobuildtheworldslargestjenkinscluster_final.pdf
* https://jenkins.io/doc/pipeline/steps/workflow-cps/
* https://stackoverflow.com/questions/46974251/deploying-docker-image-with-jenkins-on-heroku-container-registry
* https://wilsonmar.github.io/jenkins-setup/
* https://alexbilbie.com/2015/04/setting-up-jenkins/
* https://go.cloudbees.com/docs/cloudbees-documentation/upgrade/cjt/system-requirements/
* https://lankydanblog.com/2017/06/11/setting-up-jenkins-to-deploy-to-heroku/
* https://news.ycombinator.com/item?id=16634787
* https://www.cloudbees.com/blog/probing-limits-jenkins
* https://go.cloudbees.com/docs/cloudbees-documentation/admin-cje/troubleshooting/
* https://support.cloudbees.com/hc/en-us/articles/204264000-Why-do-I-receive-java-lang-OutOfMemoryError-PermGen-space
* https://support.cloudbees.com/hc/en-us/articles/209715698-How-to-add-Java-arguments-to-Jenkins-
* https://stackoverflow.com/questions/50067372/where-to-set-dorg-jenkinsci-plugins-durabletask-bourneshellscript-heartbeat-che/50100551

### Build Pipelines
* https://jenkins.io/doc/book/pipeline/syntax/
* https://fishi.devtail.io/weblog/2019/01/06/jenkins-as-code-part-1/
* https://news.ycombinator.com/item?id=19781251
* https://www.agiletestingframework.com/ultimate-devops-toolchain/
* https://www.slideshare.net/perforce/perforce-on-tour-2015-optimising-the-developer-pipeline-deliver-faster-better
* https://helpcenter.electric-cloud.com/hc/en-us/articles/205270293-ElectricFlow-Concepts-1-Deploy-Object-Model
* https://www.experoinc.com/post/multi-tenant-applications-reduce-the-complexity
* https://wiki.jenkins.io/display/JENKINS/ElectricFlow+Plugin
* http://downloads.electric-cloud.com/plugins/EC-Jenkins/latest/EC-Jenkins_help.xhtml

## SDLC/Release Management
* https://dzone.com/articles/pipeline-as-a-code-cleaning-mule-resources-a-devop
* https://medium.com/@doh_88292/automate-user-acceptance-testing-with-your-devops-pipeline-5278c94a78d8
* https://www.atlassian.com/blog/continuous-delivery/practical-continuous-deployment
* https://dltj.org/article/software-development-practice/
* https://www.gratasoftware.com/what-is-each-server-for-dev-test-uat-or-staging-demo-and-production/
* https://www.hyscale.io/blog/is-your-ci-cd-pipeline-ready-for-containers/
* https://blogs.vmware.com/opensource/2018/03/27/maintaining-large-open-source-project/

## HyperVisors
* https://developer.apple.com/documentation/hypervisor
* http://www.gnu.org/software/pexec/pexec.1.html
* https://www.gnu.org/software/hurd/microkernel/mach/gnumach/ports/xen.html

## Localhost
* https://docker-curriculum.com/
* http://containertutorials.com/docker-apps/apache-server-static-site.html
* https://docs.aws.amazon.com/cloud9/latest/user-guide/sample-docker.html
* https://symfony.com/doc/current/setup/symfony_server.html#docker-integration
* http://www.snee.com/bobdc.blog/2018/06/running-and-querying-my-own-wi.html
* https://docs.couchdb.org/en/stable/install/docker.html
* http://kimh.github.io/blog/en/docker/using-docker-to-run-cucumber-tests-in-parallel/
* https://databoss.starschema.net/tableau-server-linux-docker-container/
* https://www.blazemeter.com/blog/make-use-of-docker-with-jmeter-learn-how/
* https://dev.to/manikmagar/how-to-run-mule-4-in-docker-container-403k
* https://www.hamrodev.com/en/app-development/joomla-docker-tutorial
* https://www.digitalocean.com/community/tutorials/how-to-set-up-laravel-nginx-and-mysql-with-docker-compose
* https://hveem.no/using-docker-as-lua-nginx-appserver
* https://www.moesif.com/blog/technical/kong/Load-Balancing-using-Kong-API-Gateway-with-Docker/
* https://awesomeopensource.com/project/tulik/symfony-docker
* https://michaelsoolee.com/compile-jekyll-site-docker/
* https://jtreminio.com/blog/setting-up-a-static-site-with-hugo-and-push-to-deploy/
* https://www.terriblecode.com/blog/deploying-static-sites-with-docker-and-ssl/
* https://api-platform.com/docs/deployment/docker-compose/

## Clusters
* https://apple.github.io/foundationdb/cap-theorem.html
* https://testdriven.io/blog/distributed-testing-with-selenium-grid/
* https://www.softwaretestinghelp.com/docker-selenium-tutorial/
* https://medium.com/faun/deploying-a-couchdb-cluster-on-kubernetes-d4eb50a08b34
* https://medium.com/@shayn_71079/workloads-pods-vms-placement-on-distributed-kubernetes-and-non-kubernetes-clusters-utilizing-4da82be4b39b
* https://www.oreilly.com/library/view/programming-kubernetes/9781492047094/ch01.html
* https://developer.ibm.com/code/2017/04/25/wordpress-and-kubernetes-a-natural-pairing/
* https://developer.ibm.com/patterns/run-drupal-website-on-kubernetes/
* https://github.com/moby/moby/issues/31671
* https://dzone.com/articles/jmeter-distributed-testing-with-docker
* https://community.toadworld.com/platforms/oracle/w/wiki/11683.creating-a-hello-world-kubernetes-application
* https://blogs.oracle.com/weblogicserver/security-best-practices-for-weblogic-server-running-in-docker-and-kubernetes
* https://cloud.google.com/files/whitepaper-running-your-modern-dotnet-app-on-kubernetes.pdf
* https://www.contentful.com/blog/2018/04/10/sailing-into-infinity-seamlessly-managed-serverless-containers-using-kubernetes-and-aws-fargate/
* http://blogs.enterprisemanagement.com/torstenvolk/2017/12/01/aws-reinvent-2017-serverless-containers-managed-kubernetes-bare-metal-machine-learning-iot/
* https://www.serverwatch.com/server-news/amazon-web-services-embraces-kubernetes-debuts-fargate-serverless-containers-service.html
* https://www.ibm.com/cloud/blog/new-builders/database-deep-dives-couchdb

**GNU**
* https://www.gnu.org/software/guix/guix-libreplanet-solving-the-deployment-crisis-20160319.pdf
* https://www.gnu.org/software/guix/guix-libreplanet-practical-freedom-20180325.pdf
* https://www.gnu.org/software/guix/guix-blu-20160120.pdf

**Government**
* https://cdt.ca.gov/services/wp-content/uploads/sites/2/sites/2/2017/06/CPI-Setup-on-Azure-Government.pdf
* https://cdt.ca.gov/services/wp-content/uploads/sites/2/sites/2/2017/12/Cloud-Terminology-Handout.pdf
* https://cdt.ca.gov/wp-content/uploads/2017/08/17-08-Off-Premises-Cloud-Services-Final.pdf
* https://cdt.ca.gov/services/wp-content/uploads/sites/2/sites/2/2017/07/IaaS-PaaS-Contract-1-17-70-50A-JHC-Technology.pdf

**Troubleshooting**
* https://docs.docker.com/engine/reference/builder/
* https://runnable.com/docker/advanced-docker-compose-configuration
* https://docs.docker.com/compose/environment-variables/
* https://aws.amazon.com/blogs/architecture/best-practices-for-developing-on-aws-lambda/
* https://medium.com/redbubble/running-a-docker-container-as-a-non-root-user-7d2e00f8ee15
* https://blog.gruntwork.io/why-we-use-terraform-and-not-chef-puppet-ansible-saltstack-or-cloudformation-7989dad2865c
* https://github.com/ansible/proposals/issues/67

**Containers**
* https://sqlsailor.com/
* https://www.shiphp.com/blog/2018/php-sqlite-docker
* https://devopsheaven.com/sqlite/backup/restore/dump/databases/docker/2017/10/10/sqlite-backup-restore-docker.html
* https://docs.docker.com/samples/library/httpd/
* https://docs.docker.com/docker-for-windows/
* http://modius.io/2016/01/02/docker-for-lucee-devs-p1/
* https://labs.daemon.com.au/t/lucee-docker-file-breakdown-lucee-lucee51-nginx/291
* https://medium.com/@elle.florio/the-svn-dockerization-84032e11d88d
* https://blog.ispirata.com/clustering-elixir-erlang-applications-in-kubernetes-part-1-the-theory-ca658acbf101
* https://www.infoworld.com/article/3234531/application-testing/testing-with-the-inmemory-provider-in-entity-framework-core.html
* https://hub.docker.com/_/httpd
* https://dzone.com/articles/creating-a-docker-container-host-on-windows-nano-s
* https://mscloudinfo.files.wordpress.com/2017/07/windows_server_containers_101_poster.pdf
* https://pedronsite.files.wordpress.com/2016/06/docker-documentationtechnique.pdf
* https://itjumpstart.files.wordpress.com/2015/03/15-06-15_dockercheatsheet_a2.pdf
* https://medium.com/@matthew.rosendin/dockerizing-a-full-stack-application-89a7d69e11e9
* https://www.codementor.io/artemgolovin/how-to-deploy-vue-js-app-in-one-line-with-docker-amp-digital-ocean-9sz8x46w3
* https://medium.com/@lojorider/docker-with-cgi-perl-a4558ab6a329
* https://medium.com/@n1_/docker-sqlite-3-33e84feb239a
* https://www.infoq.com/articles/docker-containers
* https://docs.docker.com/compose/compose-file/#compose-documentation
* https://stackoverflow.com/questions/40099339/dockerize-asp-classic-on-iis
* https://github.com/IcaliaLabs/guides/wiki/Creating-a-new-Rails-application-project-with-Docker
* https://github.com/SouthGreenPlatform/tutorials/wiki/Docker-practical
* https://insights.sei.cmu.edu/devops/2015/07/fabric-ansible-docker-and-chaos-monkey-the-devops-mid-year-review.html
* https://community.oracle.com/docs/DOC-1017486
* https://www.gnu.org/software/guix/blog/2017/creating-bundles-with-guix-pack/
* https://blog.mozilla.org/webqa/2016/06/28/dockerized-owasp-zap-security-scanning-in-jenkins-part-two/
* https://www.mediawiki.org/wiki/Manual:Running_MediaWiki_on_Red_Hat_Linux
* https://www.cyberciti.biz/faq/install-use-setup-docker-on-rhel7-centos7-linux/
* https://docs.docker.com/install/linux/docker-ee/centos/#upgrade-docker-ee-1
* https://linuxconfig.org/how-to-check-centos-version
* https://www.suse.com/c/news/suse-and-microsoft-collaborate-to-deliver-first-enterprise-linux-kernel-optimized-for-azure/
* https://community.kde.org/Android/Environment_via_Container
* http://blogs.cornell.edu/cloudification/category/docker/
* http://devops.sys-con.com/node/4046609/print
* http://www.oracle.com/technetwork/middleware/weblogic/overview/weblogic-server-docker-containers-2491959.pdf
* https://www.oracle.com/technetwork/middleware/tuxedo/overview/tuxedo-docker-containers-v1-2966620.pdf

## IDE Plugins
* https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker
* http://wiki.eclipse.org/Linux_Tools_Project/Docker_Tooling/User_Guide
* https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack

**Free CI/CD**
* https://about.gitlab.com/product/continuous-integration/
* https://devcenter.heroku.com/articles/troubleshooting-node-deploys
* https://hackernoon.com/ci-cd-continuous-integration-tools-delivery-react-web-travis-github-example-tutorial-javascript-vue-db8afe9f9a81?gi=145f00f44599
* https://www.rookout.com/why-on-earth-did-we-choose-jenkins-for-2019/
* https://runnable.com/blog/how-to-use-lets-encrypt-on-kubernetes
* https://news.ycombinator.com/item?id=18495697

**Functions as a Service**
* https://medium.com/adobetech/2017-will-be-the-year-of-the-cgi-bin-err-serverless-f5d99671bc99
* https://www.darkreading.com/cloud/appsec-in-the-world-of-serverless/a/d-id/1332078
* https://www.jeremydaly.com/event-injection-a-new-serverless-attack-vector/
* https://blog.waylay.io/cloud-function-orchestration-made-easy/
* https://www.intwixt.com/blog/2018/1/18/why-serverless-doesnt-always-mean-stateless
* http://www.doria.fi/bitstream/handle/10024/147672/Developing%20Web%20Services%20With%20Serverless%20Architecture.pdf?sequence=1
* https://dzone.com/articles/serverless-and-api-gateways-1
* https://dzone.com/articles/serverless-and-api-gateways-1
* https://github.com/poga/spacer

**Backend as a Service**
* https://loige.co/from-bare-metal-to-serverless/
* https://toys.lerdorf.com/archives/61-Testing-VPS-solutions.html
* https://www.oreilly.com/content/implement-oauth0-in-15-minutes-with-firebase/
* https://www.codeproject.com/Articles/1256245/Integrate-Firebase-Phone-Authentication-With-Larav
* https://codeburst.io/building-a-serverless-api-using-firebase-cloud-functions-e5a6be42144c
* https://firebase.google.com/docs/firestore/manage-data/enable-offline
* https://developer.telerik.com/products/nativescript/going-off-the-grid-with-nativescript/
* https://developers.google.com/web/fundamentals/instant-and-offline/web-storage/offline-for-pwa
* https://docs.microsoft.com/en-us/azure/app-service-mobile/app-service-mobile-offline-data-sync
* https://github.com/firebase/firebase-js-sdk/issues/17
* https://www.joshmorony.com/offline-syncing-in-ionic-2-with-pouchdb-couchdb/
* https://docs.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker
* https://www.elastic.co/guide/en/elasticsearch/reference/current/circuit-breaker.html

## OpenStack
* https://access.redhat.com/documentation/en-us/reference_architectures/2019/html-single/deploying_red_hat_openshift_container_platform_3.11_on_red_hat_openstack_platform_13/index
* https://blog.openshift.com/openshift-openstack-1-2-3-bringing-iaas-paas-together/
* https://www.ibm.com/blogs/cloud-archive/2016/11/the-future-of-patterns-ibm-openstack-heat-patterns/

## OpenWhisk
* https://medium.com/ibm-garage/openwhisk-polyglot-application-with-ibm-cloud-functions-1209186ee1df
* https://www.ibm.com/blogs/cloud-archive/tag/openwhisk/

**References**

* [The Relationship between devops and continuous delivery](https://go.forrester.com/blogs/11-09-09-the_relationship_between_dev_ops_and_continuous_delivery_a_conversation_with_jez_humble_of_thought/)
* [Dockerizing a Node.js web app | Node.js](https://nodejs.org/en/docs/guides/nodejs-docker-webapp/)
* [DNS | Node.js Documentation](https://nodejs.org/api/dns.html)
* [PKL-Lang](https://pkl-lang.org/blog/introducing-pkl.html)
* [TLS (SSL) | Node.js Documentation](https://nodejs.org/api/tls.html)
* https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5335972/
* https://cloud.oracle.com/networking/vcn/faq
* http://www.methodsandtools.com/archive/archive.php?id=121
* http://docs.ansible.com/ansible/latest/guide_rolling_upgrade.html
* https://blog.remibergsma.com/2016/03/02/how-tomcat-war-drops-drive-continuous-deployments-of-cloudstack-to-production/
* https://aws.amazon.com/blogs/devops/building-continuous-deployment-on-aws-with-aws-codepipeline-jenkins-and-aws-elastic-beanstalk/
* http://docplayer.net/12506405-Developing-applications-using-continuous-integration-12c-12-2-1.html
* https://www.3pillarglobal.com/insights/testing-challenges-for-implementing-continuous-delivery
* https://azure.microsoft.com/en-us/blog/using-app-service-web-apps-continuous-deployment-with-github-organizations/
* https://azure.microsoft.com/mediahandler/files/resourcefiles/4626e9a1-ecd9-4ffb-ba61-169dd7dd7594/Enterprise_Cloud_Strategy_2nd_Edition_ebook.pdf
* https://cloud.google.com/docs/platform-launch-checklist
* https://docs.aws.amazon.com/codepipeline/latest/userguide/tutorials-four-stage-pipeline.html
* https://d0.awsstatic.com/whitepapers/DevOps/practicing-continuous-integration-continuous-delivery-on-AWS.pdf
* https://devcenter.heroku.com/articles/heroku-ci
* https://devcenter.heroku.com/articles/pipelines
* https://devcenter.heroku.com/articles/container-registry-and-runtime
* https://blog.heroku.com/exploration-of-security-when-building-docker-containers
* https://devcenter.heroku.com/articles/local-development-with-docker-compose
* https://devcenter.heroku.com/categories/deploying-with-docker
* https://blog.heroku.com/container-registry-and-runtime
* https://blog.openshift.com/multiple-deployment-methods-openshift/
* https://blog.openshift.com/cicd-with-openshift/
* https://blog.openshift.com/openshift-3-3-pipelines-deep-dive/
* https://blog.openshift.com/improving-build-time-java-builds-openshift/
* https://docs.docker.com/engine/security/certificates/#understanding-the-configuration
* https://docs.docker.com/engine/security/https/
* http://tech.paulcz.net/2016/01/secure-docker-with-tls/
* https://blog.dahanne.net/2015/08/17/easily-generate-ssl-certificates-and-htpasswd-files-with-docker/
* https://docs.microsoft.com/en-us/dotnet/csharp/tutorials/microservices
* http://www.tjmaher.com/2016/07/setting-up-docker-easy-way-on-mac-or.html
* https://www.codeproject.com/Articles/1136496/Getting-started-on-Docker-with-Windows-and-hosting
* http://blog.carl.pro/2016/06/building-an-ethereum-environment-with-docker/
* http://www.fabiangwilliams.com/2017/06/05/building-a-docker-backend-for-xamarin-mobile-development-series/
* http://geekyplatypus.com/packaging-and-serving-your-java-application-with-docker/
* https://dantehranian.wordpress.com/2015/03/25/how-should-i-get-application-configuration-into-my-docker-containers/
* https://www.slideshare.net/quentinadam/the-end-of-server-management-hosting-have-to-become-a-commodity-keynote-devoxx-fr-2015
* https://blog.semicolonsoftware.de/building-minimal-docker-containers-for-rust-applications/
* https://stackoverflow.com/questions/40555215/using-docker-to-build-rust-executable-for-a-separate-environment
* https://users.rust-lang.org/t/psa-rust-documentation-is-now-optional-and-opt-in-when-installing-via-rustup/8072/24
* https://news.ycombinator.com/item?id=13628714
* http://code.rawlinson.us/2014/08/create-a-coldfusion-docker-container.html
* http://getawesomeness.herokuapp.com/get/docker
* http://collabnix.com/a-comparative-study-of-docker-engine-on-windows-server-vs-linux-platform/
* https://stackoverflow.com/questions/39034864/i-cant-run-swift-in-docker-using-ubuntu14-04
* https://devstreaming-cdn.apple.com/videos/wwdc/2016/415kvwo632dbu5csn3g/415/415_going_serverside_with_swift_open_source.pdf?dl=1
* https://stackoverflow.com/questions/34517439/building-a-compiled-application-with-docker
* https://stackoverflow.com/questions/45169212/create-qt-builds-with-jenkins-on-docker
* https://stackoverflow.com/questions/42569303/docker-does-not-follow-symlinks-within-build-directory
* http://blogs.perl.org/users/martin_barth/2017/08/bailador-tests-and-docker.html
* http://blogs.perl.org/users/ivan_bessarabov/2015/02/using-perl-dancer-and-docker-to-create-simple-monitoring-system.html
* https://hub.docker.com/_/mediawiki/
* https://support.sonatype.com/hc/en-us/articles/213464518-Troubleshooting-Artifact-Download-Failures
* https://github.com/sonatype/nexus-ant-tasks/blob/master/nexus-staging-ant-tasks/build.xml
* https://it.toolbox.com/blogs/jackhiston/running-your-java-application-with-docker-032318
* https://runnable.com/docker/java/advantages-of-docker-for-java-apps
* http://forum.spring.io/forum/spring-projects/container/23617-how-to-enable-verbose-logging-in-a-web-app-with-log4j
* http://forum.spring.io/forum/spring-projects/container/94210-how-to-verbose-log-spring-problems-like-unable-to-build-entitymanagerfactory
* https://www.safaribooksonline.com/library/view/java-servlet/0596005725/ch04s05.html
* https://www.usenix.org/system/files/conference/atc17/atc17-tak.pdf
* https://www.denimgroup.com/resources/blog/2016/12/effective-application-security-testing-in-devops-pipelines/
* https://erikschwartz.net/blog/
* http://khmarbaise.github.io/maven-site/fluido/guides/mini/guide-m1-m2.html
* http://books.sonatype.com/mvnref-book/reference/writing-plugins-sect-plugins-lifecycle.html
* http://takari.io/2015/03/19/polyglot-maven.html
* https://www.ibm.com/support/knowledgecenter/en/SSHR6W/com.ibm.websphere.wdt.doc/topics/key_concepts.htm
* https://carlosmchica.github.io/maven-demystified/
* http://maven.apache.org/ref/3.0.4/maven-model-builder/super-pom.html
* https://help.sonatype.com/display/NXRM3/Repository+Manager+2+to+3+Feature+Equivalency
* http://commandlinefanatic.com/cgi-bin/showarticle.cgi?article=art005
* http://javasampleapproach.com/tool/maven/maven-introduction-part-4-maven-build-lifecycle
* https://www.ibm.com/developerworks/java/tutorials/j-mavenv2/
* https://cloud.google.com/appengine/docs/standard/java/tools/maven
* http://archive.apachecon.com/eu2012/presentations/08-Thursday/L1L-Apache_Daily/aceu-2012-unit-and-integration-testing-with-maven.pdf
* http://blog.ciplogic.com/index.php/blog/117-maven-for-noobs-beginners
* https://www.slideshare.net/javaonkar/maven-41088192
* http://www.vogella.com/tutorials/ApacheMaven/article.html
* https://www.adobe.com/devnet/flex/articles/flex-maven-flexmojos-pt1.html
* http://www.bogotobogo.com/Java/tutorials/Maven/Apache_Maven3_compile_build_install.php
* https://dzone.com/refcardz/getting-started-repository?chapter=1
* https://maxrohde.com/2010/05/29/setting-up-a-maven-repository-using-nexus-and-artifactory/
* http://maven.apache.org/ref/3.5.0/maven-core/lifecycles.html
* http://commandlinefanatic.com/cgi-bin/showarticle.cgi?article=art064
* https://dzone.com/articles/reverse-engineering-of-production-web-application
* https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html
* https://www.ibm.com/support/knowledgecenter/was_beta/com.ibm.websphere.wdt.doc/topics/cwebprojects.htm
* http://saml.xml.org/wiki/sp-initiated-single-sign-on-postartifact-bindings
* https://labs.signalsciences.com/paas-heroku-ibm-bluemix-pivotal-get-started
* http://xku6.com/2016/07/18/5-minute-rest-api-docker/
* https://www.trustradius.com/compare-products/heroku-vs-ibm-cloud-paas
* https://dzone.com/articles/paas-buildpacks
* https://www.digitalocean.com/community/tutorials/docker-explained-how-to-containerize-python-web-applications
* https://getalternative.net/software/flatpak
* https://naildrivin5.com/blog/2008/09/17/getting-rakes-packagetask-to-depend-on-generated-files.html
* http://hyperpolyglot.org/build
* https://www.engineyard.com/blog/rake-and-ant-together-a-pick-it-n-stick-it-approach
* https://webpack.js.org/api/cli/
* https://books.sonatype.com/mvnref-book/reference/running-sect-options.html
* http://maven.apache.org/plugins/maven-help-plugin/examples/describe-configuration.html
* https://docs.gradle.org/current/userguide/command_line_interface.html
* http://www.stuartellis.name/articles/rake/
* https://github.com/ruby/rake/blob/master/doc/rakefile.rdoc
* http://blog.qt.io/blog/2012/02/15/introducing-qbs/
* http://www.jacn.net/vol3/188-IS002.pdf
* https://news.ycombinator.com/item?id=13556914

## Linux

https://www.debian.org/doc/manuals/refcard/refcard

https://pdfs.loadbalancer.org/loadbalanceradministrationv8.pdf

https://doc.lagout.org/operating%20system%20/linux/Teach%20Yourself%20Unix%20in%2024%20Hours.pdf

https://tldp.org/LDP/Bash-Beginners-Guide/Bash-Beginners-Guide.pdf

https://people.computing.clemson.edu/~jmarty/courses/commonCourseContent/AdvancedModule-BashScripting/BashTutorial.pdf

https://access.redhat.com/sites/default/files/attachments/12052018_systemd_6.pdf

https://inst.eecs.berkeley.edu/~cs162/fa16/static/sections/section12.pdf

https://www.cs.cornell.edu/courses/cs4410/2020fa/schedule/slides/LFS.pdf

https://www.ibm.com/docs/en/linuxonibm/liaag/journalingfilesystem/pubjournal.pdf

https://kernel.org/doc/ols/2002/ols2002-pages-117-129.pdf

https://www.usenix.org/system/files/login/articles/06_lang-online.pdf

https://nsrc.org/workshops/2014/btnog/raw-attachment/wiki/Track2Agenda/lvm.pdf

https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/pdf/configuring_and_managing_logical_volumes/red_hat_enterprise_linux-9-configuring_and_managing_logical_volumes-en-us.pdf

https://www-40.ibm.com/servers/resourcelink/svc00100.nsf/pages/zOSV2R3SA232280/$file/bpxa500_v2r3.pdf

http://haifux.org/lectures/92-sil/shell.pdf