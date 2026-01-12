## React-PDF is now shipped as ESM-only.

No action should be required, but there is an error that's likely to pop up if you still run your tests using Jest:

```
SyntaxError: Unexpected token 'export'
```

While it is possible to work around this issue by adjusting `transformIgnorePatterns` and/or [enabling experimental ECMAScript modules support](https://jestjs.io/docs/ecmascript-modules), I wholeheartedly recommend you [migrating to Vitest](https://vitest.dev/guide/migration.html#migrating-from-jest). You'll see this error popping up more and more often as the industry migrates towards ESM future. Save yourself the trouble.

## Import paths were updated

As we don't have separate CJS and ESM builds, `/dist/cjs` and `/dist/esm` paths are replaced with simply `/dist`. Update your import paths like so:

```diff
- import 'react-pdf/dist/esm/Page/AnnotationLayer.css';
- import 'react-pdf/dist/esm/Page/TextLayer.css';
+ import 'react-pdf/dist/Page/AnnotationLayer.css';
+ import 'react-pdf/dist/Page/TextLayer.css';
```

## In Next.js, you may change the way you load the module that imports `react-pdf`

When using Next.js Pages Router, we always recommended to [skip SSR](https://nextjs.org/docs/pages/building-your-application/optimizing/lazy-loading#with-no-ssr) when importing the module you're using this code in.

Now, the same practice is recommended for App Router as well.

## Dropped support for older browsers and Node.js versions

No action is required, but you should be aware that older browsers may not work correctly or even at all.

Please note that following PDF.js's lead, React-PDF will now guarantee to support only the latest versions of all major modern browsers.

