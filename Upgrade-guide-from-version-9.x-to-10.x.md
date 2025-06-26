## React-PDF is now shipped as ESM-only.

No action should be required, but there is an error that's likely to pop up if you still run your tests using Jest:

```
SyntaxError: Unexpected token 'export'
```

While it is possible to work around this issue by adjusting `transformIgnorePatterns` and/or [enabling experimental ECMAScript modules support](https://jestjs.io/docs/ecmascript-modules), I wholeheartedly recommend you [migrating to Vitest](https://vitest.dev/guide/migration.html#migrating-from-jest). You'll see this error popping up more and more often as the industry migrates towards ESM future. Save yourself the trouble.

## Dropped support for older browsers and Node.js versions

No action is required, but you should be aware that older browsers may not work correctly or even at all.

Please note that following PDF.js's lead, React-PDF will now guarantee to support only the latest versions of all major modern browsers.

