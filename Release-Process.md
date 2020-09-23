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
Stop all `yarn start` and `yarn storybook` commands.

### 1: ...
TODO: figure out the release process and document it here.  See https://yarnpkg.com/features/release-workflow for inspiration/guidance.