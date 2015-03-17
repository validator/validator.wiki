Validator.nu can be called as a Web service. Input and output modes can
be chosen completely orthogonally. Responses and requests can be
optionally compressed (independently of each other).

(Please use the Web service API reasonably. See the [Terms of
Service](https://about.validator.nu/#tos).)

Input Modes
-----------

For most Web service use cases, you should probably POST the document as
the HTTP entity body.

### Implemented

-   Document [URL as a GET parameter](GET Input "wikilink"); the service
    retrieves the document by URL over HTTP or HTTPS.
-   Document [POSTed as the HTTP entity
    body](POST Body Input "wikilink"); parameters in query string as
    with GET.
-   Document [POSTed as a `textarea` value](Textarea Input "wikilink").
-   Document [POSTed as a form-based file
    upload](Form Upload Input "wikilink").

### Not Implemented

-   Document in a `data:` URI as a GET parameter.
-   `application/x-www-form-urlencoded`

Output Modes
------------

When using Validator.nu as a Web service back end, the
[XML](XML Output "wikilink") and [JSON](JSON Output "wikilink") output
formats are recommended for forward compatibility. The available JSON
tooling probably makes consuming JSON easier. The XML format contains
XHTML elaborations that are not available in JSON. Both formats are
streaming, but streaming XML parsers are more readily available. XML
cannot represent some input strings faithfully.

### Implemented

-   HTML with microformat-style `class` annotations (default output;
    should not be assumed to be forward-compatibly stable).
-   XHTML with microformat-style `class` annotations (append
    `&out=xhtml` to URL; should not be assumed to be forward-compatibly
    stable).
-   [XML](XML Output "wikilink") (append `&out=xml` to URL).
-   [JSON](JSON Output "wikilink") (append `&out=json` to URL).
-   [GNU error format](GNU Output "wikilink") (append `&out=gnu` to
    URL).
-   Human-readably plain text (append `&out=text` to URL; should not be
    assumed to be forward-compatibly stable for machine parsing—use the
    GNU format for that).

### Not Implemented

-   Relaxed-compatible (lacks a spec)
-   Unicorn-compatible (hoping that Unicorn changes instead)
-   W3C Validator-compatible SOAP (legacy)
-   EARL (not implemented; domain modeling mismatch)

Compression
-----------

Validator.nu supports compression in order to save bandwidth.

### Request Compression

Validator.nu supports HTTP request compression. To use it, compress the
request entity body using gzip and specify `Content-Encoding: gzip` as a
*request* header.

### Response Compression

Validator.nu supports HTTP response compression. Please use it. Response
compression is orthogonal to the input methods and output formats.

The standard HTTP gzip mechanism is used. To indicated that you prepared
to handle gzipped responses, include the `Accept-Encoding: gzip` request
header. When the header is present, Validator.nu will gzip compress the
response. You should also be prepared to receive an uncompressed,
though, since in the future it may make sense to turn off compression
under heavy CPU load.

Sample Code
-----------

There a [sample Python
program](https://about.validator.nu/html5check.py) that shows how to
deal with compression and redirects. (It may not be exemplary Python,
though.)

CORS Example
------------

You can also hit the API using
[CORS](https://developer.mozilla.org/en-US/docs/HTTP_access_control)
over AJAX. [Basic example using
jQuery](https://gist.github.com/gists/3902535).

Sample Messages
---------------

There are [documents for provoking different message
types](http://hsivonen.com/test/moz/messages-types/).

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  No message                 [HTML](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Fno-message.html)      [XHTML](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Fno-message.html&out=xhtml)      [XML](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Fno-message.html&out=xml)      [JSON](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Fno-message.html&out=json)      [GNU](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Fno-message.html&out=gnu)      [Text](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Fno-message.html&out=text)
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  
  -------------------------- ---------------------------------------------------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------
  Info                       [HTML](https://validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Finfo.svg)                   [XHTML](https://validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Finfo.svg&out=xhtml)                   [XML](https://validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Finfo.svg&out=xml)                   [JSON](https://validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Finfo.svg&out=json)                   [GNU](https://validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Finfo.svg&out=gnu)                   [Text](https://validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Finfo.svg&out=text)
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  

  Warning                    [HTML](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Fwarning.html)         [XHTML](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Fwarning.html&out=xhtml)         [XML](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Fwarning.html&out=xml)         [JSON](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Fwarning.html&out=json)         [GNU](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Fwarning.html&out=gnu)         [Text](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Fwarning.html&out=text)
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  

  Error (precise location)   [HTML](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Fprecise-error.html)   [XHTML](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Fprecise-error.html&out=xhtml)   [XML](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Fprecise-error.html&out=xml)   [JSON](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Fprecise-error.html&out=json)   [GNU](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Fprecise-error.html&out=gnu)   [Text](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Fprecise-error.html&out=text)
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  

  Error (range location)     [HTML](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Frange-error.html)     [XHTML](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Frange-error.html&out=xhtml)     [XML](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Frange-error.html&out=xml)     [JSON](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Frange-error.html&out=json)     [GNU](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Frange-error.html&out=gnu)     [Text](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Frange-error.html&out=text)
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  

  Fatal                      [HTML](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Ffatal.xhtml)          [XHTML](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Ffatal.xhtml&out=xhtml)          [XML](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Ffatal.xhtml&out=xml)          [JSON](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Ffatal.xhtml&out=json)          [GNU](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Ffatal.xhtml&out=gnu)          [Text](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2Ffatal.xhtml&out=text)
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  

  IO                         [HTML](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2F404.html)             [XHTML](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2F404.html&out=xhtml)             [XML](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2F404.html&out=xml)             [JSON](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2F404.html&out=json)             [GNU](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2F404.html&out=gnu)             [Text](https://html5.validator.nu/?doc=http%3A%2F%2Fhsivonen.com%2Ftest%2Fmoz%2Fmessages-types%2F404.html&out=text)
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------


