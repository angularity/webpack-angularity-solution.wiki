## usage

### ...limit the build to a certain composition

The default value of the [`names` option](options#names) will cause all the compositions to be built, and only the root composition to be released. You need to set an explicit value.

You will probably want to set it from an environment variable, so that certain npm scripts can build different compositions.

### ...stop tests being built by default

The default behaviour is determined by the [`otherwise()` statement](configuration#otherwise).

Simply remove `test` from `otherwise()`.

### ...fix a Bower package with a broken `main`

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

You should first be aware of the [structure](structure) and refer as needed to [extensibility](extensibilty#amending-the-definitions).

Append an operation to the `common` definition. This operation should use the methods available on the `webpack-configurator` instance.

### ...change a loader

For example, to add [post-css](https://www.npmjs.com/package/postcss-loader) to css loader (per their [usage example](https://www.npmjs.com/package/postcss-loader#usage)), you would write a `webpack.config.js` file:

```javascript
var autoprefixer = require('autoprefixer');
var precss       = require('precss');
...
module.exports = angularity(...)
  .define('common')
    .append(amendCssLoader)
  .include(...)
  .otherwise(...)
  .resolve();
  
function amendCssLoader(configurator, options) {
  return configurator
    .removeLoader('css')
    .loader('css', {
      test  : /\.css$/i,
      loader: ExtractTextPlugin.extract('css?minimize&sourceMap!postcss!resolve-url?sourceMap')
    }).
    .merge({
      postcss: function () {
        return [autoprefixer, precss];
      }
    });
}
```

### ...add a plugin

For example, to add [webpack-notifier](https://www.npmjs.com/package/webpack-notifier) plugin (per their [usage example](https://www.npmjs.com/package/webpack-notifier#title)), you would write a `webpack.config.js` file:

```javascript
var WebpackNotifierPlugin = require('webpack-notifier');
...
module.exports = angularity(...)
  .define('common')
    .append(addPlugin)
  .include(...)
  .otherwise(...)
  .resolve();
  
function addPlugin(configurator, options) {
  return configurator
    .plugin('notifier', WebpackNotifierPlugin, [{title: 'Webpack'}]);
}
```