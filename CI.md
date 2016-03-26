# Notes on the Jenkins CI setup

The Jenkins CI for geOrchestra is used for several purposes:

- Running every testsuites (geOrchestra ones, as well as upstream - e.g. geonetwork & geoserver ones)
- building the artifacts
  * debian packages
  * RPM packages
  * docker images
- Publishing the previous materials (onto own repositories, or docker hub)
- Generating site (documentation, javavdoc, code coverage, tests reports ...)
- Building a ready-to-use VM

## Prerequisites

The following packages are necessary:

```
# Used for regular distributions packages generation 
$ apt-get install reprepro fakeroot rpm createrepo

# Used for the build process
$ apt-get install  ant ant-optional python-virtualenv

```

You can also install the jdk from the distribution, but since Jenkins allows to get and install it for you, it is not necessary.

Install docker by following the official documentation:
https://docs.docker.com/engine/installation/linux/debian/

## Jenkins needed plugin

The following jenkins plugin have been installed by hand:

```
config-file-provider
git
```

