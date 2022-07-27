## React <16.8 is not supported

React-PDF 6.x will receive updates that will break compatibility with React <16.8. For this reason, we're already dropping support for React versions older than 16.8 to give the team some breathing room.

## Legacy build is no longer used

React-PDF supports all modern browsers. It is tested with the latest versions of Chrome, Edge, Safari, Firefox, and Opera.

The following browsers are supported in React-PDF v6:

* Chrome ≥73
* Edge (Chromium-based)
* Safari ≥12.1
* Firefox ≥45(?)

If you need to support older browsers, you will need to use React-PDF v5. If you need to support Internet Explorer 11, you will need to use React-PDF v4.

## TextLayer CSS must now be imported

If you want to use text layer in PDFs rendered by React-PDF, then you would need to include stylesheet necessary for text layer to be correctly displayed like so:

```js
import 'react-pdf/dist/esm/Page/TextLayer.css';
```

## `onGetTextSuccess` is now called with an object containing `items` and `styles`

Previously, `onGetTextSuccess` only got `items`. To fix your callback, all you need to do is:

```diff
-function onGetTextSuccess(items) {
+function onGetTextSuccess({ items }) {
  // …
```

## `file-loader` must be manually installed when React-PDF is used with Webpack 4

To resolve peer dependency warnings on bundlers other than Webpack, `file-loader` was changed from being a direct dependency to being an optional peer dependency. React-PDF 6.x will continue to work with Webpack 4. However, if you want to use it with Webpack 4, you'll need to manually install `file-loader` package.

## `preact-render-to-string` must be installed when React-PDF is used with Preact

Preact was not officially supported in React-PDF 5.x, but it appeared to work without any issues. React-PDF 6.x will continue to work with Preact. However, if you want to use text layer in PDFs rendered by React-PDF, you'll need to also install `preact-render-to-string` package.