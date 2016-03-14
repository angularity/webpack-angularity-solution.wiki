
## General settings

```javascript
port      : 55555,       // port to serve during watch
unminified: false,       // switch to unminified
publicPath: undefined,   // CDN path for release builds
globals   : {},          // A hash of packages keyed by their global variable
stats     : {            // console output
  hash        : true,
  version     : true,
  timings     : true,
  assets      : true,
  chunks      : true,
  modules     : true,
  reasons     : true,
  children    : true,
  source      : true,
  errors      : true,
  errorDetails: true,
  warnings    : true,
  publicPath  : true
}
```

## Full customisation

These additional settings may be used to deviate from Angularity's optinionated project structure.

```javascript
appDir    : './app',           // your composition roots
buildDir  : './app-build',     // output of the app build
testDir   : './app-test',      // output of the test build
releaseDir: './app-release',   // output of the release build
testGlob  : '**/*.spec.js'     // identify your test files
```

## Environment variables

All options may be parsed from uppercase keys. This allows you to pass in environment variables without any additional parsing.

Use an underscrore to delimit camel-case, meaning `buildDir` is written as environment variable `BUILD_DIR`.

Use a double underscore to delimit a nested field, meaning `stats.warnings` is written as environment variable `STATS__WARNINGS`.

For example, to **suppress warnings** during the build:

```json
{
  "scripts": {
    "silent": "cross-env STATS__WARNINGS=false webpack -d --progress"
  }
}
```