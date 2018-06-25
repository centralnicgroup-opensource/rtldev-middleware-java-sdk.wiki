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

## Release a new Version and Deploy

Please read [this article](https://central.sonatype.org/pages/apache-maven.html) on how to release a new snapshot/stable release to the OSSRH (maven central repository).

This covers, what follows below.

In case your development has reached a status that can be released under a new version (-> PR), merge the changes and then run the following steps:
`mvn release:prepare`
`mvn release:perform`

NOTE:
Run goal `release:perform` only in case goal `release:prepare` succeeds. If not you need to fix the issue(s) and restart the process by `mvn release:prepare -Dresume=false` or `mvn release:clean release:prepare` instead.
In some cases this won't help and you need first to trigger goal `release:rollback`, then to fix the issue and then to start from scratch with the above goals.
If this runs still in an error, well rollback and set a new version manually by e.g. `mvn versions:set -DnewVersion=1.2.0-SNAPSHOT` and then merge the changes before restarting the above goals.

Packages can be found in the appropriate version subfolder in "/tmp/net/hexonet/apiconnector/" or in project's subfolder "target". This includes JAR and md5/sha1 files for compiled files, source files, javadoc in the tmp folder.

### Snapshot Release

Nothing special. Use `mvn deploy` to get a development / snapshot version build.
Packages can be found in the appropriate version subfolder in "/tmp/net/hexonet/apiconnector/" or in project's subfolder "target". This includes JAR and md5/sha1 files for compiled files, source files, javadoc in the tmp folder.
