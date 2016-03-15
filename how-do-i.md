## usage

### ...limit the build to a certain composition ?

The default value of the [`names` option](options#names) will cause all the compositions to be built, and only the root composition to be released. You need to set an explicit value.

You will probably want to set it from an environment variable, so that certain npm scripts can build different compositions.

### ...stop tests being built by default ?

The default behaviour is determined by the [`otherwise()` statement](configuration#otherwise).

Simply remove `test` from `otherwise()`.

### ...fix a Bower package with a broken `main` ?

Refer to [bower usage](https://github.com/angularity/webpack-angularity-solution/wiki/usage#bower).

Change your `vendor.js` file where the package is imported. Instead of importing the package wholesale, select specific files:

```javascript
require('broken-package');
```

becomes:

```javascript
// require('broken-package');
require('broken-package/dist/index.js');
```

## extensibility