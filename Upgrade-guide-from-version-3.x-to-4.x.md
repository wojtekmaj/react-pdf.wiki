## Non-worker version is gone

Due to Mozilla's changes in PDF.js, it was no longer possible to create a component that works reliably while keeping workers disabled. Therefore, if you used `entry.noworker` before, you'll have to make necessary updates. Instructions for specific bundlers (Webpack, Parcel, Browserify and others) are to be found in README.

## setOptions are now replaced by `options` prop

Previously, to pass additional options to PDF.js, you'd need to write:

```js
import { setOptions } from 'react-pdf';

setOptions({
  cMapUrl: 'cmaps/',
  cMapPacked: true,
});
```

Now, to set the same options, you simply pass the `options` object to `Document` component like so:

```js
const options = {
  cMapUrl: 'cmaps/',
  cMapPacked: true,
};

// (...)

<Document
  file="myFile.pdf"
  options={options}
/>
```

Please note that this creates additional possibilities, like setting different options for different `Document` instances.