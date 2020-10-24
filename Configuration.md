### Configuration-as-Code

#### Basic Configuration

This is the minimal ym required to create a basic repository configuration using [default](https://github.com/jenkinsci/repository-connector-plugin/blob/7d8dabf86580bdb9b4c24db91138a574d9b74929/src/main/java/org/jvnet/hudson/plugins/repositoryconnector/aether/AetherConstants.java#L7)
resolution policies.

```yml
unclassified:
  repository-connector:
    repositories:
    - id: maven
      url: https://domain.com/content/public
```

#### Advanced Configuration

```yml
# this does not represent a 'valid' configuration, just one that can contains all values
unclassified:
  repository-connector:
    localRepository: /tmp # optional
    repositories:
    - credentialsId: user-pass # optional
      enableSnapshotRepository: true # optional
      enableReleaseRepository: true # optional
      id: central
      releaseRepository: # optional
        checksum: fail
        credentialsId: release-write # optional
        update: daily
        url: https://domain.com/content/repositories/releases # optional
      snapshotRepository: # optional 
        checksum: warn
        credentialsId: snapshot-write # optional
        update: always
        urls: https://domain.com/content/repositories/snapshots # optional
      url: https://domain.com/content/public
```

### Jenkins UI

![Repository Configuration](/images/RepositoryConfiguration.png)