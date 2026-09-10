These recipes use React-PDF 11. Configure the [PDF.js worker](https://github.com/wojtekmaj/react-pdf#configure-pdfjs-worker) in the same module as your viewer and import the text and annotation styles you need. Install `react-error-boundary` for these examples, or use your own Error Boundary.

## Display single page

```js
import { Suspense } from 'react';
import { ErrorBoundary } from 'react-error-boundary';
import { Document, Page } from 'react-pdf';

import samplePDF from './test.pdf';

export default function Test() {
  return (
    <ErrorBoundary fallback={<p>Could not load PDF.</p>}>
      <Suspense fallback={<p>Loading PDF…</p>}>
        <Document file={samplePDF}>
          <Page pageNumber={1} />
        </Document>
      </Suspense>
    </ErrorBoundary>
  );
}
```

## Display all pages

Please note that this approach may cause performance issues.

```js
import { Suspense, useState } from 'react';
import { ErrorBoundary } from 'react-error-boundary';
import { Document, Page } from 'react-pdf';

import samplePDF from './test.pdf';

export default function Test() {
  const [numPages, setNumPages] = useState(null);

  function onDocumentLoadSuccess({ numPages }) {
    setNumPages(numPages);
  }

  return (
    <ErrorBoundary fallback={<p>Could not load PDF.</p>}>
      <Suspense fallback={<p>Loading PDF…</p>}>
        <Document
          file={samplePDF}
          onLoadSuccess={onDocumentLoadSuccess}
        >
          {Array.from(
            new Array(numPages),
            (el, index) => (
              <Page
                key={`page_${index + 1}`}
                pageNumber={index + 1}
              />
            ),
          )}
        </Document>
      </Suspense>
    </ErrorBoundary>
  );
}
```

## Display single page with navigation

```js
import { Suspense, useState } from 'react';
import { ErrorBoundary } from 'react-error-boundary';
import { Document, Page } from 'react-pdf';

import samplePDF from './test.pdf';

export default function Test() {
  const [numPages, setNumPages] = useState(null);
  const [pageNumber, setPageNumber] = useState(1);

  function onDocumentLoadSuccess({ numPages }) {
    setNumPages(numPages);
    setPageNumber(1);
  }

  function changePage(offset) {
    setPageNumber(prevPageNumber => prevPageNumber + offset);
  }

  function previousPage() {
    changePage(-1);
  }

  function nextPage() {
    changePage(1);
  }

  return (
    <>
      <ErrorBoundary fallback={<p>Could not load PDF.</p>}>
        <Suspense fallback={<p>Loading PDF…</p>}>
          <Document
            file={samplePDF}
            onLoadSuccess={onDocumentLoadSuccess}
          >
            <Page pageNumber={pageNumber} />
          </Document>
        </Suspense>
      </ErrorBoundary>
      <div>
        <p>
          Page {pageNumber || (numPages ? 1 : '--')} of {numPages || '--'}
        </p>
        <button
          type="button"
          disabled={pageNumber <= 1}
          onClick={previousPage}
        >
          Previous
        </button>
        <button
          type="button"
          disabled={pageNumber >= numPages}
          onClick={nextPage}
        >
          Next
        </button>
      </div>
    </>
  );
}
```

## Highlight text on the page

```js
import { Suspense, useCallback, useState } from 'react';
import { ErrorBoundary } from 'react-error-boundary';
import { Document, Page } from 'react-pdf';

import samplePDF from './test.pdf';

function highlightPattern(text, pattern) {
  return text.replace(pattern, (value) => `<mark>${value}</mark>`);
}

export default function Test() {
  const [searchText, setSearchText] = useState('');

  const textRenderer = useCallback(
    (textItem) => highlightPattern(textItem.str, searchText),
    [searchText]
  );

  function onChange(event) {
    setSearchText(event.target.value);
  }

  return (
    <>
      <ErrorBoundary fallback={<p>Could not load PDF.</p>}>
        <Suspense fallback={<p>Loading PDF…</p>}>
          <Document file={samplePDF}>
            <Page
              pageNumber={1}
              customTextRenderer={textRenderer}
            />
          </Document>
        </Suspense>
      </ErrorBoundary>
      <div>
        <label htmlFor="search">Search:</label>
        <input type="search" id="search" value={searchText} onChange={onChange} />
      </div>
    </>
  );
}
```

## Display interactive Table of Contents

Note that this example is nearly identical to the next one. `onItemClick` can be used in `Document` and `Outline` components.

```js
import { Suspense, useState } from 'react';
import { ErrorBoundary } from 'react-error-boundary';
import { Document, Outline, Page } from 'react-pdf';

import samplePDF from './test.pdf';

export default function Test() {
  const [pageNumber, setPageNumber] = useState(1);

  function onItemClick({ pageNumber: itemPageNumber }) {
    setPageNumber(itemPageNumber);
  }

  return (
    <ErrorBoundary fallback={<p>Could not load PDF.</p>}>
      <Suspense fallback={<p>Loading PDF…</p>}>
        <Document file={samplePDF}>
          <Outline onItemClick={onItemClick} />
          <Page pageNumber={pageNumber || 1} />
        </Document>
      </Suspense>
    </ErrorBoundary>
  );
}
```

## Handle internal links

Note that this example is nearly identical to the previous one. `onItemClick` can be used in `Document` and `Outline` components.

```js
import { Suspense, useState } from 'react';
import { ErrorBoundary } from 'react-error-boundary';
import { Document, Outline, Page } from 'react-pdf';

import samplePDF from './test.pdf';

export default function Test() {
  const [pageNumber, setPageNumber] = useState(1);

  function onItemClick({ pageNumber: itemPageNumber }) {
    setPageNumber(itemPageNumber);
  }

  return (
    <ErrorBoundary fallback={<p>Could not load PDF.</p>}>
      <Suspense fallback={<p>Loading PDF…</p>}>
        <Document
          file={samplePDF}
          onItemClick={onItemClick}
        >
          <Page pageNumber={pageNumber || 1} />
        </Document>
      </Suspense>
    </ErrorBoundary>
  );
}
```
