# turningpages-with-css

Open [index.html](index.html) to inspect the browser demo.

## Keep the page structure explicit

The opening `<body>` tag is missing in [index.html](index.html), although a closing body tag follows the track and footer links. Browsers normally infer the opening tag; add it explicitly when editing or validating the document so the image track and links have a clearly defined page container. Inspect the resulting DOM before incorporating the component elsewhere.
