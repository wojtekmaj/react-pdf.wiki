This guide covers the upcoming React-PDF 11.x release. The PDF.js 6 upgrade is tracked in [#2142](https://github.com/wojtekmaj/react-pdf/pull/2142).

## Dropped support for older browsers and Node.js versions

React-PDF continues to support the latest versions of all major modern browsers. PDF.js 6 requires Chrome 125 or newer and Safari 18 or newer, including iOS 18. These minimums also apply to the legacy PDF.js build; switching to the legacy worker will not restore support for Safari 16 or 17.

If you use PDF.js in Node.js, use Node.js 22.13.0 or newer in the 22.x series, or Node.js 24 or newer.

See the [browser compatibility changes](https://github.com/mozilla/pdf.js/pull/21152) and [PDF.js package requirements](https://github.com/mozilla/pdf.js/blob/v6.3.289/gulpfile.mjs#L3351-L3353).

## Update copied PDF.js files

If you copy the PDF.js worker, cMaps, standard fonts, or wasm files into your application, copy them again from the updated `pdfjs-dist` package. The worker version must match the PDF.js version used by React-PDF.

If you configure a worker through a CDN, use `pdfjs.version` instead of a hardcoded version:

```js
import { pdfjs } from 'react-pdf';

pdfjs.GlobalWorkerOptions.workerSrc = `//unpkg.com/pdfjs-dist@${pdfjs.version}/build/pdf.worker.min.mjs`;
```

Set this in the same module where you use `<Document>` and `<Page>`. If you also depend on `pdfjs-dist` directly, keep its version aligned with React-PDF's dependency.

## Direct calls to `pdfjs.getDocument` require an options object

If you call `pdfjs.getDocument` yourself, wrap URLs in `{ url }` and binary data in `{ data }`:

```diff
- const loadingTask = pdfjs.getDocument('/example.pdf');
+ const loadingTask = pdfjs.getDocument({ url: '/example.pdf' });
```

```diff
- const loadingTask = pdfjs.getDocument(arrayBuffer);
+ const loadingTask = pdfjs.getDocument({ data: arrayBuffer });
```

No action is required for React-PDF's `file` prop. For example, `<Document file="/example.pdf" />` still works.

## `PDFDocumentProxy.destroy()` was removed

If you load and manage PDF.js documents yourself, destroy the loading task instead:

```diff
- await pdf.destroy();
+ await pdf.loadingTask.destroy();
```

You can also retain the task returned by `pdfjs.getDocument` and call `loadingTask.destroy()` directly. React-PDF handles cleanup for documents it loads, so you do not need to add this to `onLoadSuccess` or your component's cleanup.

See the [PDF.js API removal](https://github.com/mozilla/pdf.js/pull/21245).

## Several PDF.js APIs now return `Map` or `Set`

If you use document or page proxies received through React-PDF callbacks, update any code that reads these results:

| API | New result |
| --- | --- |
| `pdf.getDestinations()` | `Map` |
| `pdf.getAttachments()` | `Map` or `null` |
| `pdf.getViewerPreferences()` | `Map` or `null` |
| `pdf.getOpenAction()` | `Map` or `null` |
| `pdf.getJSActions()` / `page.getJSActions()` | `Map` or `null` |
| `pdf.getFieldObjects()` | `Map` or `null` |
| `pdf.getMarkInfo()` | `Map` or `null` |
| `pdf.getPermissions()` | `Set` or `null` |

Use `.get()` for map lookups and `.has()` to check permissions:

```diff
  const destinations = await pdf.getDestinations();
- const destination = destinations['Chapter1'];
+ const destination = destinations.get('Chapter1');
```

```diff
  const permissions = await pdf.getPermissions();
- const canPrint = permissions?.includes(pdfjs.PermissionFlag.PRINT);
+ const canPrint = permissions?.has(pdfjs.PermissionFlag.PRINT);
```

For iteration, replace `Object.entries(result)` with `result.entries()`. Custom document information returned as `info.Custom` by `pdf.getMetadata()` is also a `Map` when present; the outer `info` object is unchanged.

See the [6.1](https://github.com/mozilla/pdf.js/releases/tag/v6.1.200), [6.2](https://github.com/mozilla/pdf.js/releases/tag/v6.2.108), and [6.3](https://github.com/mozilla/pdf.js/releases/tag/v6.3.289) release notes for these API changes.

## Custom PDF.js data factories were consolidated

If you pass `CMapReaderFactory`, `StandardFontDataFactory`, or `WasmFactory` through `<Document options={...}>` or directly to `pdfjs.getDocument`, replace those custom implementations with a single `BinaryDataFactory`. Its `fetch({ kind, filename })` method handles the different resource types. This requires adapting your factory implementation, not just renaming an option.

The `cMapUrl`, `standardFontDataUrl`, and `wasmUrl` options remain available. No factory migration is needed if you only configure these URLs. As before, custom main-thread fetching requires `useWorkerFetch: false`.

The `length` option was also removed from `pdfjs.getDocument` options; remove it if you supplied it there. The `length` constructor argument of `PDFDataRangeTransport` is separate and remains supported.

See the [factory changes](https://github.com/mozilla/pdf.js/pull/20949) and [removal of the loading option](https://github.com/mozilla/pdf.js/pull/20840).

## Annotation rendering callbacks wait for rendering to finish

`onRenderAnnotationLayerSuccess` now runs after PDF.js's asynchronous annotation rendering completes. Rendering failures are reported through `onRenderAnnotationLayerError`. If you access rendered annotation elements, do so in the success callback instead of assuming they are available immediately after rendering `<Page>`.
