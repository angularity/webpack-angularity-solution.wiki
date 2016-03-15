## usage

### ...limit the build to a certain composition?

The default value of the [`names` option](options#names) will cause all the compositions to be built, and only the root composition to be released. You need to set an explicit value.

You will probably want to set it from an environment variable, so that certain npm scripts can build different compositions.

### ...stop tests being built by default?

The default behaviour is determined by the [`otherwise()` statement](configuration#otherwise).

Simply remove `test` from `otherwise()`.

## extensibility