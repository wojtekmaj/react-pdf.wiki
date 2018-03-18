* Installing react-file-viewer along React-PDF may result in errors and/or inability to use either.

## pdf.js-dependent

React-PDF is highly dependent on a super awesome library [pdf.js](http://mozilla.github.io/pdf.js) by Mozilla. However, pdf.js is not supporting PDFs in its full glory, so several things might not work.

* You might get a warning message `Warning: Knockout groups not supported.` every time the page is rendered. See [pdf.js #3136](https://github.com/mozilla/pdf.js/issues/3136).
* You might get a warning message `Warning: TT: undefined function: 23` or similar when using SVG rendering mode.
* You might get a warning message `The provided value 'moz-chunked-arraybuffer' is not a valid enum value of interface XMLHttpRequestResponseType.` on Google Chrome. See [pdf.js #6306](https://github.com/mozilla/pdf.js/issues/6306).
