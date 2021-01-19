## Version naming conventions
[SemVer](https://semver.org/) is one of the most common and accepter versioning systems out there. It's very clear and easy to read.

## Branching model
Using [this branching model](https://nvie.com/posts/a-successful-git-branching-model/) model ensures you that your projects are fully traceable and well organized.

The naming conventions we are going to use are:

`master` - Production code

`develop` - Development code, Alpha releases, QA-ready code

`rc-x.y.z` - Release candidate for version x.y.z

`hotfix-*` - Hotfix code, branched-out from `rc-*` and merged to both `develop` and `master` after testing

## Changelog file
Changelog should be added in order to keep track of which features or fixes are present on each release.
The file should be named `CHANGELOG.MD` and its content should follow the pattern

```markdown
# vX.Y.Z
## New
- Feature 1
- Feature 2
## Fixed
- Bugfix 1
- Bugfix 2
```

Where 

`X.Y.Z` is the version number with the formar described before ([SemVer](https://semver.org/))

The `## New` block contains the newly added features

The `## Fixed` block contains the bugs fixed

## Version file
### Using Kotlin DSL
If you are using Kotlin DSL in your project, then there must be a file named `Versions.kt` which should contain a line with the version number as `const val libraryVersion = X.Y.Z`
### Using build.gradle
If you are not using Kotlin DSL in your project (standard groovy files), then in your root `build.gradle` file there should be a line with the version number as `ext.libraryVersion="X.Y.Z"`

**This way there is an automatic way to fetch/bump the library version.**
