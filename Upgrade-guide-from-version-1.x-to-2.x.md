## Components

### ReactPDF component is gone

Instead of a single `ReactPDF` component, there are now two: `Document` and `Page`. Thanks to this change, you can render multiple pages while still loading the file just once.

Consider this basic example:

**1.x**

```js
<ReactPDF
  file={file}
  pageIndex={0}
/>
```

**2.x**

```js
<Document file={file}>
  <Page pageIndex={0} />
</Document>
```

## Removed props

## Renamed props

A lot of changes in version 2.x was around callbacks. In version 1.x, callbacks were not very robust. For example, `onPageError` was called in two distinct situations.

|Removed prop|Replaced with prop|Comments|
|---------|------------|--------|
|`onDocumentError`|`onLoadError` in `Document`||
|`onDocumentLoad`|`onLoadSuccess` in `Document`||
|`onPageLoad`|`onLoadSuccess` in `Page`||
|`onPageRender`|`onRenderSuccess` in `Page`||
|`onPageError|`onLoadError` and `onRenderError` in `Page`||