# Project brainstorming space

This page is a place for the team to gather ideas for project improvements, whether they are technical debt, new feature ideas, or anything else that's in a too early stage to become an actionable issue.

### ~~Remove geotools 9.2 submodule~~
Resolution: fixed by PR [#2676](https://github.com/georchestra/georchestra/pull/2676)

I _think_ the only thing precluding us from removing the geotools 9.2 submodule used by extractorapp is that it uses the `MIFDataStore` that's gone in newer versions. Yet having the whole gt codebase as a submodule for such an old version of the library (2013-05-15) resonates as a maintenance nightmare. 

### Check Java 11 compatibility

See also https://github.com/georchestra/georchestra/issues/2489

### Well defined and versioned REST APIs

It is hard to realize what the APIs are on each webapp project. A newcomer to the project finds it hard to see the whole picture and often looking for usages of `@Controller` and related annotations to figure out what each thing does.
There's also a variety of approaches on implementation, some parse arguments directly from `HttpRequest` and write responses to `HttpResponse`, some return Spring MVC's `ModelAndView`, and so on. Most of the time JSON request and response bodies are parsed/encoded "by hand".
It'd be so much easier if each project's had a well defined API, say in OpenAPI format, that would provide for
- Big picture and API documentation (e.g. using [Swagger UI](https://petstore.swagger.io/))
- Request Validation
- A common approach to API definition
- Code generation of server stubs and fully functional client libraries in any required programming language.
- The ability to consciously evolve and version APIs

We should also remove those JSPs ...

### GeoServer clustering/(auto)scaling

Current alternatives to GeoServer scaling out exist that are much better than the traditional approach of having a single master-multiple slaves behind a load balancer, sharing a data directory, and having to reload the full configuration on the slaves upon configuration changes.

For instance, the current JMS Clustering extension plus docker uses ActiveMQ as MOM and JMS for IPC has proven prefect for HA deployments, supporting scaling out/down with no downtime.

### Muti-stage docker builds

When developing it's often needed to run several build-test cycles that include building docker images, and some of them take time.
Multistage builds can:
- reduce image sizes
- split the build into different stages that are re-used when they didn't change, reducing build time
- reduce attack surface

https://github.com/georchestra/georchestra/issues/2623

### Deprecate OGC server statistics

There are flows with OGC server statistics :

* First, timestamp are stored without timestamps;
* We use `varchar` instead of text which is slower;
* SQL query are not optimized, we make heavy use of `OFFSET` which is a performance killer;
* Storing millions of unstructured text into PostgreSQL is maybe not the best idea;
* Using table inheritance is slow and we should use actual mechanism introduced in postgresql 9.6, 10 and 11 to deals with partitions;
 
We should refactor OGC server statistics:

* make efficient sql query
* parse the data and store stuff in json
* allow to store the logs in a proper timeserie database (or cassandra, or elasticsearch)

### Automatically cascade merge branches / keep submodules in sync

I did not find any suitable app on [github marketplace](https://github.com/marketplace) so I propose we develop a custom bot using eg [probot](https://probot.github.io/) (or use [github actions](https://github.com/features/actions)) to:
 * automatically merge [georchestra/datadir](https://github.com/georchestra/datadir/) branches when there's no conflict, eg: `18.06` into `19.04` into `master` + `18.06` into `docker-18.06` + `19.04` into `docker-19.04` + `master` into `docker-master` + `docker-18.06` into `docker-19.04` into `docker-master`.
 * automatically merge [georchestra/geonetwork](https://github.com/georchestra/geonetwork) branches, eg `georchestra-gn3.4-18.06` into `georchestra-gn3.4-19.04` into `georchestra-gn3.4-master`
 * automatically keep geonetwork submodule in sync with upstream on [georchestra/georchestra](https://github.com/georchestra/georchestra)
 * automatically merge [georchestra/georchestra](https://github.com/georchestra/georchestra) branches, eg `18.06` into `19.04` into `master`
 * make [georchestra/docker](https://github.com/georchestra/docker) configuration submodule always in sync with upstream branches.

### OpenID Connect

What can be done with OAuth / OpenIDC / FranceConnect wrt to CAS/SP/LDAP ?

## Tests
### Integration Tests

I think we should generalize integration tests, as was done for the console webapp with [#2403](https://github.com/georchestra/georchestra/issues/2403), so we are more confident when merging stuff like dependabot-generated PRs (see also [#2211](https://github.com/georchestra/georchestra/issues/2211)). 

### BDD

We should have [Cucumber and gherkins](https://cucumber.io/) test. Scenario could easily be reviewed by non tech person that pay for a feature or simply contribute to the project. It also help psc member to get the big picture of a feature just by reading the gherkins files.