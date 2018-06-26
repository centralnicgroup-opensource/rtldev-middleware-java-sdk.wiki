Please read our [Contributing guide lines](https://github.com/hexonet/java-sdk/blob/master/CONTRIBUTING.md) first.

## Requirements

Installed [Maven](https://maven.apache.org/) on OS-side.

We suggest to use [Visual Studio Code](https://code.visualstudio.com/) with installed plugins for Java Development described [here](https://code.visualstudio.com/docs/languages/java). But if you prefer any other IDE / Editor, it is fine.

## Pull Request (PR) Procedure
* fork our project and create a new branch. Alternative: create a new branch in our project directly.
* clone it and check this branch out
* apply your desired changes / extensions
* commit and push it to remote
* open a pull request (PR)

**We care then about the rest** - no need to worry about things like building current realease and versioning. 

**You can stop here.**

The below sections are just for our reference.
TIA for your PR and thus for your support of this project. As we have further SDKs in other languages, it might take a bit of time to check if we can role out that PR as we want to keep all our SDKs aligned.

## Build current release

Build the JAR package of the current version by `mvn package`. To only build the sources, use `mvn compile`.
You'll find anything you need in subfolder "target". Read [Maven - Getting started](https://maven.apache.org/guides/getting-started/index.html) for more details.

## Versioning

We use [SemVer](http://semver.org/) for versioning. For the versions available, see the [tags on this repository](https://gihub.com/hexonet/java-sdk/tags).

## Releasing

Please read [this article](https://central.sonatype.org/pages/apache-maven.html) on how to release a new snapshot/stable release to the OSSRH (maven central repository).
This covers the below more detailed.

### Perform a Release Deployment

In case your development has reached a status that can be released under a new version (-> PR), merge the changes and then run the following steps:
```bash
mvn release:prepare
mvn release:perform
```

Packages are uploaded to the maven central registry. Ask your repository manager to close and release that upload to make it public available. This takes about 40 minutes because files will be signed before they are uploaded.

### Perform a Snapshot Release Deployment

Nothing special. Use `mvn clean deploy` to get a snapshot version build and uploaded to the OSSRH.
Packages are uploaded to the maven central registry. Ask your repository manager to close and release that upload to make it public available. This takes about 40 minutes because files will be signed before they are uploaded.

### OSSRH paths
* Download snapshot and release artifacts from [group](https://oss.sonatype.org/content/groups/public/net/hexonet/apiconnector/java-sdk/)
* Download snapshot, release and staged artifacts from [staging group](https://oss.sonatype.org/content/groups/staging/net/hexonet/apiconnector/java-sdk/)