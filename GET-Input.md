To use [Validator.nu as a Web service](Web Service Interface "wikilink")
via GET, the client issues an HTTP request either to
`https://validator.nu/` or `https://html5.validator.nu/` using the GET
method. The IRI (`http` or `https`.) of the document to check is encoded
as a query string parameter called `doc`. [Common
parameters](Common Input Parameters "wikilink") are also encoded as
query string parameters.

Only `&` is supported as a query parameter separator. `;` is not
supported.

Percent-encoded octets in the query string must decode to UTF-8.

See also
--------

-   [Web Service Interface](Web Service Interface "wikilink")

