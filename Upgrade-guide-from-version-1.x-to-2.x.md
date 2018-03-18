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