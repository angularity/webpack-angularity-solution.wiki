Do **not** follow the Angularity [installation instructions](http://angularity.github.io/start/installation/).

Where you see Node `4.4.0` mentioned below you may substitute the latest Node `4.x.x` version.

## Node

Continue to use a Node **version manager** such as [nvm](https://github.com/creationix/nvm) for Mac, or [nvm-windows](https://github.com/coreybutler/nvm-windows) for Windows.

Ensure **NodeJS 4.x.x**, meaning:

```
nvm install 4.4.0
nvm use 4.4.0
```

Additionally **on MacOS** you may wish to set your default Node version. Otherwise the next terminal window you will open will have reverted.

```
nvm alias default 4.4.0
```

Double check you have the correct version. The following should report `4.4.0`:
```
node -v
```

Also check you have **npm `3.x.x`**. This is less critical but we recommend npm 3 over npm 2 because that is what we have tested.
```
npm -v
```

## Dependencies

All packages should be installed as **local dev-dependencies**.

You do **not** need any global installs if you only use [npm scripts](https://docs.npmjs.com/misc/scripts).

```
npm install --save-dev webpack-angularity-solution
```

Install [karma-angularity-solution](https://github.com/angularity/karma-angularity-solution) **only if** you expect to be running Unit Tests.

```
npm install --save-dev karma-angularity-solution
```

Install [BabelJS](https://babeljs.io/) dependencies **only if** you will be using future javascript as described below. Due to the churn in Babel it is recommended you [save exact](http://blog.ricca509.me/save-exact-version-of-module-npm/) or at least pin to tilde `~` range.

```
npm install --save-dev --save-exact babel-preset-es2015 babel-plugin-add-module-exports
```

