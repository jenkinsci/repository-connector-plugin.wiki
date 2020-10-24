# Version History

Starting with version `2.0.0`, version history is available [here](https://github.com/jenkinsci/repository-connector-plugin/releases).

### 1.3.1 (24, Sept 2020)
-   fix
    [JENKINS-60861](https://issues.jenkins-ci.org/browse/JENKINS-60861)
    Default configuration to Maven Central without HTTPS no longer work

### 1.2.6 (05. June 2019)
-   fix
    [JENKINS-52669](https://issues.jenkins-ci.org/browse/JENKINS-52669):
    IndexOutOfBoundsException after upgrade to 1.2.3

### 1.2.5 (05. Mar 2019)
-   don't store repository credentials in plain text

### 1.2.4 (18. May 2018)
-   fix
    [JENKINS-50293](https://issues.jenkins-ci.org/browse/JENKINS-50293):
    Repository Connector Plugin does not use Jenkins configured proxy
    correctly
-   fix
    [JENKINS-50963](https://issues.jenkins-ci.org/browse/JENKINS-50963):
    UpdatePolicy reset to default on edit 

### 1.2.3 (31. Jan 2018)
-   partial fix for
    [JENKINS-33796](https://issues.jenkins-ci.org/browse/JENKINS-33796),
    adds pipeline support for artifact resolution
-   fix
    [JENKINS-36149](https://issues.jenkins-ci.org/browse/JENKINS-36149)
    ([SECURITY-170](https://wiki.jenkins-ci.org/display/JENKINS/Plugins+affected+by+fix+for+SECURITY-170 "Follow link"))
-   NOTE: 1.2.0/1.2.1/1.2.2 were released versions that failed to upload
    to nexus

### 1.1.3 (29. March 2016)
-   integrate [JENKINS-30671](https://issues.jenkins-ci.org/browse/JENKINS-30671)
    expand tokens in file for artifact deploy

### 1.1.2 (10. Sep 2015)
-   Implemented
    [JENKINS-28323](https://issues.jenkins-ci.org/browse/JENKINS-28323):
    Add RELEASE and LATEST to version selection dropdown list
-   fix
    [JENKINS-27678](https://issues.jenkins-ci.org/browse/JENKINS-27678):
    NullPointerException when non proxy hosts is not set
-   Implemented
    [JENKINS-27641](https://issues.jenkins-ci.org/browse/JENKINS-27641):
    Name of version selection build parameter should be customized
-   fix [JENKINS-17541](https://issues.jenkins-ci.org/browse/JENKINS-17541)
    target directory does not expand token macro parameters
-   fix [JENKINS-29166](https://issues.jenkins-ci.org/browse/JENKINS-29166)
    list of artifacts stored on maven repository not refreshed
-   fix [JENKINS-20263](https://issues.jenkins-ci.org/browse/JENKINS-20263)
    Artifact Resolver does not retrieve the latest version from central
    Maven Repository

### 1.1.1 (28. Feb 2015)
-   fix [JENKINS-24243](https://issues.jenkins-ci.org/browse/JENKINS-24243)
    respect nonProxySettings

### 1.1.0 (2. Feb 2015)
-   fix
    [JENKINS-25620](https://issues.jenkins-ci.org/browse/JENKINS-25620)
    and
    [JENKINS-24781](https://issues.jenkins-ci.org/browse/JENKINS-24781)
    Repository Connector Plugin failed to resolve dependency after
    upgrade (0.8.2 -\> 1.0.1)

### 1.0.1 (16. Aug. 2014)
-   fix
    [JENKINS-23946](https://issues.jenkins-ci.org/browse/JENKINS-23946)
    Artifact Resolver failed to expand tokens

### 1.0.0 (18. July 2014)
-   fix
    [JENKINS-17541](https://issues.jenkins-ci.org/browse/JENKINS-17541)
    target directory does not expand token macro parameters
-   integrate [PR
    \#3](https://github.com/jenkinsci/repository-connector-plugin/pull/3)
    (thanks to mrumpf!)
    -   Sort the list of Maven repositories in the global configuration
        page
    -   Added I18N and translated all help files and texts to german
    -   Extracted the global configuration from the ArtifactResolver and
        moved it into the central class GlobalConfiguration
    -   Added the version selection build parameter
    -   When your ArtifactResolver build step and the build parameter is
        used in one job, the version, selected by the builld parameter
        overrides the version of the ArtifactResolver build step.
    -   Added proxy support which makes the plugin usable in corporate
        environments

### 0.8.2 (18. Feb. 2012)
-   use [Token Macro
    Plugin](https://wiki.jenkins.io/display/JENKINS/Token+Macro+Plugin)
    to resolve variables in version, group, packaging ...

### 0.8.0 (18. Sep. 2011)
-   add support for variable resolving in configuration

### 0.7.0
-   update to aether 1.12 and fix a classloader issue

### 0.6.1
-   update to aether 1.11 and fix update policy issue

### 0.6
-   now supports to configure the repository update policy (for each
    builder individually)

### 0.5
-   Inital
