## Extension of PDF.js worker has been changed to `.mjs`

All occurrences of:
- `pdf.worker.js` need to be changed to `pdf.worker.mjs`
- `pdf.worker.min.js` need to be changed to `pdf.worker.min.mjs`

Depending on your configuration, you may need to apply additional changes to your configuration (e.g. Webpack, Jest) to make your application work again.

## Removed deprecated `svg` `renderMode`

`svg` `renderMode` has been deprecated a long time ago and we actively discouraged it from being used. Unfortunately, there's no alternative at this time.

## Dropped support for older browsers

No action is required on coding side, but you should be aware that older browsers may not work correctly or even at all.

- Raised minimum version of Safari to 16.4
- Dropped support for browsers not supporting `structuredClone` (e.g. Chrome <98) unless polyfilled
- Dropped support for browsers not supporting `Promise.withResolvers` (e.g. Chrome <119) unless polyfilled

## Node.js-based tests may be harder to run

Because the way PDF.js imports additional packages has changed, you may encounter a cryptic error:

```
TypeError: Cannot read properties of undefined (reading 'createCanvas')
```

While we work with Mozilla to establish a definite solution, the following patch for `pdfjs-dist` may help:

```diff
diff --git a/build/pdf.mjs b/build/pdf.mjs
index 003035596c3797888692cafd43f9466f96607d55..e69bc909492626f188ccff66b24a8d586fd96a30 100644
--- a/build/pdf.mjs
+++ b/build/pdf.mjs
@@ -5303,8 +5303,9 @@ if (isNodeJS) {
     const fs = await import( /*webpackIgnore: true*/"fs"),
       http = await import( /*webpackIgnore: true*/"http"),
       https = await import( /*webpackIgnore: true*/"https"),
-      url = await import( /*webpackIgnore: true*/"url");
-    let canvas, path2d;
+      url = await import( /*webpackIgnore: true*/"url"),
+      canvas = await import( /*webpackIgnore: true*/"canvas");
+    let path2d;
     return new Map(Object.entries({
       fs,
       http,
```