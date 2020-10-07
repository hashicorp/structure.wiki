## Prerequisites

### Yarn v2
This project is configured to make use of Yarn v2 functionality.  Any `yarn` command run within the project directory will automatically use v2 (included in the repo), so there's no need to install it globally (unless you really want to).


### NPM User Account
An NPM account is necessary to be able to publish packages to the public NPM registry.

1. Create an [NPM account](https://www.npmjs.com/signup)
    * You may use an existing account, if you wish.
2. Create a new Issue to request membership to the [`@hashicorp` org](https://www.npmjs.com/org/hashicorp).
    * Please provide your NPM account username.

_\***NOTE:** You may continue with remaining prerequisites, but you won't be able to publish anything in the `@hashicorp/*` scope until you've been added as a member to the `@hashicorp` org._


### NPM Authentication
You will need to login to NPM via yarn in order to publish packages to the public NPM registry.

1. In a terminal: `cd` to the root of the project directory
2. Run `yarn npm login` and follow the prompts

Once authenticated, `yarn npm whoami` should return your NPM account username and you should have a `.yarnrc.yml` file in your home directory (`~/.yarnrc.yml`) with configuration similar to the following:

```yaml
npmRegistries:
  "https://registry.yarnpkg.com":
    npmAuthToken: <TOKEN>
```


## Releasing to NPM

**WARNING:** If `yarn npm whoami` does not run successfully, **STOP** and contact a core developer for help!

### 0: Stop all local processes
Stop all `yarn` commands.  This will ensure that we don't accidentally update assets as we're trying to publish them.


### 1. Create Release Branch
Given that the release process will automatically update certain files in the working directory, we want to make sure those changes are isolated to a feature branch, so that the updates can be merged into `master` via the PR process.

The name of this branch doesn't matter, but it does need to be based off the latest `master`.

A good naming convention to follow is `release/{VERSION}` (e.g., `release/v0.1.0`)

```
git checkout master
git pull
git checkout -t -b {BRANCH_NAME}
```


### 2: Check Package Versions
Given that the Yarn 2 "version" plugin allows for deferred versioning, we'll need to check that all package version update strategies have been accounted for.

Run the following command and follow the prompts, to set versioning strategies for each package:

```
yarn version check --interactive
```


### 3. Apply Version Changes
The Yarn 2 "version" plugin automatically keeps dependency versions up-to-date for monorepo packages that rely on other packages within the monorepo.  To do so, run the following command to update versions of all monorepo packages that require a version bump:

```
yarn version apply
```
\*I'm not sure if this can be run in the _project_ root or if you have to run it in the _package_ root.


### 4. Publish Packages
Navigate to each package directory that you wish to publish and run the following command:

```
yarn npm publish
```

If successful, you should be able to view the latest information on [npmjs.com](https://www.npmjs.com/) or via the `npm view <package>` command.



# Resources
* [Yarn 2 Release Workflow](https://yarnpkg.com/features/release-workflow)