## My bundling process slowed down significantly with React-PDF. What can I do?

Some performance decrease after React-PDF is added to your bundle is inevitable. React-PDF uses Mozilla's PDF.js which weighs around 1800 kb before compression.

Here are several things you can do to improve this. We're using [React-PDF sample page](https://github.com/wojtekmaj/react-pdf/tree/master/sample) as a benchmark.

|Average bundling time (ms)|Bundle size (bytes)|
|--|--|
|35 341|2 994 042|

### Make use of multi-process minifying in UglifyJsPlugin

With `parallel` option in UglifyJsPlugin, you can use multiple processor cores to do the minifying. This speeds up bundling process by quite a bit.

```diff
new webpack.optimize.UglifyJsPlugin({
+  parallel: true,
}),
```

### Enable cache in UglifyJsPlugin

PDF.js files remain unchanged between builds, so it won't hurt to use caching to prevent UglifyJsPlugin from doing the same job over and over again. This speeds the second and all the next builds.

```diff
new webpack.optimize.UglifyJsPlugin({
+  cache: true,
}),
```
