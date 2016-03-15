> For extensibility examples of jump to the [how do I ...?](how-do-i#extensibility) documentation.

## Under the hood

The `webpack-angularity-solution` is based on [webpack-multi-configurator](https://www.npmjs.com/package/webpack-multi-configurator). As such it has a number of defined builds that we will call **modes**.

Looking at [index.js](https://github.com/angularity/webpack-angularity-solution/blob/master/index.js) we can see how the multi configurator is prepared.

```javascript
...
  .define('common')
    .append(require('./config/common'))
  .define('app')
    .generate(require('./config/app'))
    .append('common')
  .define('release')
    .generate(require('./config/release'))
    .append('common')
  .define('test')
    .append(require('./config/test'))
    .append('common')
  .create;
```

This gives the following structure:

![](extensibility.png)

### configurator factory

By default, the `webpack-configurator` instance is created by a factory function.

The factory function can be customised as discussed [below](#custom-configurator).

### generators

For `test` there is no generator, the factory function simply creates the configurator.

In the case of `app` and `release` a custom `generator()` returns a configurator instance for each composition in the `/app` directory. The generator is passed the factory function so there is no direct dependency `webpack-configurator`.

For more information refer to the `webpack-multi-configurator` documentation on [generators](https://www.npmjs.com/package/webpack-multi-configurator#generator).

### operations

Operations are `append()`ed following the optional `generator()`.

When there are multiple compositions generated in `app`, each one of them is applied to the operations seperately. For `app` and `release` the only additional operations are those defined in `common`.

For `test` there is a single operation to which we add those defined in `common`.

For more information refer to the `webpack-multi-configurator` documentation on [operations](https://www.npmjs.com/package/webpack-multi-configurator#operations).

### resolve

Finally all configurators are resolved to yield an Array of plain objects, suitable for Webpack.

If you include several definitions then they will all contribute configurations to this Array.

### create

The `create()` method will construct a new instance that inherits all the preceding definitions.

This method is passed by reference to the user so that the user may amend options, and possibly amend the factory function.

## Making amendments

You do not need to edit this package to make amendments. You may call the `define()` method and adjust the above definitions at any time.

If you want to adjust the configuration for **all modes**, you would `append()` an operation to the **`common`** definition. This may be done at any time before `resolve()` is called.

```javascript
module.exports = angularity(...)
  .define('common')
    .append(additional)
  ...
  .resolve();

function additional(configurator, options) {
  return configurator
    .merge(...);
}
```

If you want to adjust the configuration for a specific **mode**, you would `append()` and operation to the definition of that same mode. This may be done at any time before `resolve()` is called.

```javascript
module.exports = angularity(...)
  .define('test')
    .append(additional)
  ...
  .resolve();

function additional(configurator, options) {
  return configurator
    .merge(...);
}
```

Each operation is passed the existing `configurator`, and the final (merged) `options` . It should return a configurator, usually the same instance as that provided.

For more details refer to the `webpack-multi-configurator` documentation on [definition](https://www.npmjs.com/package/webpack-multi-configurator#definition).

For specific examples refer to the [how do I ...?](how-do-i#extensibility) documentation.

## Custom configurator

By changing the factory function you can add custom methods to the `webpack-configurator` instance.

You may do so by calling the `create()` method. This method normally is used to refine options, but it may also be passed a new factory function.

Interestingly the export from this package is actually the `create()` function. So you can use the initial invocation or call `create()` at any time following.

If you specify a new factory function it will be passed the previous `factory`, and the final (merged) `options`. In this way you can redefine the `webpack-configurator` instance to your liking.

In the following example we first extend the configurator with `foo()` and then extend it with `bar()`.

```javascript
module.exports = angularity({...}, newFactory)
  ...
  .create({...}, newerFactory)
  ...
  .resolve();

function newFactory(internalFactory, options) {
  var configurator = internalFactory();
  configurator.foo = function foo(){};
  return configurator;
}

function newerFactory(newFactory, options) {
  var configurator = newFactory();
  configurator.bar = function bar(){};
  return configurator;
}

```

For more information refer to the `webpack-multi-configurator` documentation on [create](https://www.npmjs.com/package/webpack-multi-configurator#create).