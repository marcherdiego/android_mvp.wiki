## ✅  Conventions
Conventions are needed in order to ensure consistency not only within the a single project but also when having multiple libraries/applications. As the organization grows the needs for a more-standard way to work grows as well.

### 🔤  Version naming 
[SemVer](https://semver.org/) is one of the most common and accepted versioning systems out there. It's very clear and easy to read.

The schema follows this form: `<major>.<minor>.<patch>` eg. `1.0.0` or `2.13.1`

#### Major changes 

For applications the `major` number will be increased every time we make a _major_ UI change (color palette changes, change menus from drawer to bottom navigation, etc)

For libraries the `major` number will be increased every time we introduce a breaking change (API signature change, externally-used method/resource deletion, breaking-change dependency upgrade, etc)

#### Minor changes

A minor change is the **set of all user stories, bug fixes and features we introduce during the sprint**. This number should be increased only once per sprint and ideally before it begins.

#### Patch changes

Patch changes are hot-fixes for a specific version, we only increase this number if we are deploying a fix for an existing production version, if the fix is done while running regression tests or smoke tests, we should not increase this number since the build is not in production yet.

This number is typically 0 🙏

### 🌳  Branching model 
Using [this branching model](https://nvie.com/posts/a-successful-git-branching-model/) model ensures you that your projects are fully traceable and well organized.

The naming conventions we are going to use are:

`master` - Production code

`develop` - Development code, Alpha releases, QA-ready code

`rc-x.y.z` - Release candidate for version x.y.z

`hotfix-*` - Hotfix code, branched-out from `rc-*` and merged to both `develop` and `master` after testing

### 🔍  Changelog file 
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

### 🔢  Version file 
#### Using Kotlin DSL
If you are using Kotlin DSL in your project, then there must be a file named `Versions.kt` which should contain a line with the version number as `const val libraryVersion = X.Y.Z`
#### Using build.gradle
If you are not using Kotlin DSL in your project (standard groovy files), then in your root `build.gradle` file there should be a line with the version number as `ext.libraryVersion="X.Y.Z"`

**This way there is an automatic way to fetch/bump the library version.**

## 📦  Release process steps 
The release process consists in three major stages: Development, branch-out and version bump.

### 💻  Development stage 
Every new feature/bug-fix should be done from a branch taken from the latest develop commit. This ensures that every other feature/bug-fix is present in the current working environment.

Once the feature/bug-fix is completed, then a new pull request must be created with the working branch pointing to develop, this way, and once merged, other developers will be able to see and use our changes.

The developer should ask others to review their code so that code quality, standards and conventions are met and also, this could prevent bugs to be introduced.

Once approved, the author should merge their changes to the `develop` branch and delete the working branch.

### 🚀  Release candidate branch-out
Once the sprint is over, a branch called `rc-x.y.z` corresponding to the version `x.y.z` should be cut right from the latest `develop` commit. This ensures that all sprint features and bug fixes are present in the release candidate build.

A pull request from `rc-x.y.z` to `master` should be created in order to keep `master` up-to-date with the latest production code.

Once merged, a new pull request should be created from `master` to `develop` to keep the development environment consistent and ready for the next sprint.

### 🔁  Version bump
Once the release process is completed, the lib/app version in the `develop` branch should be updated to match the next release version.

To do this, create a new pull request from branch called `version-bump` which includes 2 changes, the `CHANGELOG.MD` change and the `Versions.kt` change as follows and merge it into `develop`

![image](https://user-images.githubusercontent.com/4492972/105041106-5af03d80-5a41-11eb-8c92-7213cea3287a.png)

### 🔥 Hot-fixes
If a production critical issue is found, a branch called `rc-x.y.z+1` should be cut-out right from `rc-x.y.z` in order to fix the issue based on the release codebase without any non-tested feature.

A pull request from `rc-x.y.z+1` to `master` should be created in order to keep `master` up-to-date with the latest production code.

Once merged, a new pull request should be created from `master` to `develop` to keep the development environment consistent and with the latest fixes.