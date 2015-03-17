To use [the checker as a Web service](Web service interface "wikilink")
via GET, the client issues an HTTP request with a URL for an existing
checker instance such as `http://validator.w3.org/nu/` or
`https://validator.nu/` or `https://html5.validator.nu/`  using the GET
method. The URL (`http` or `https`.) of the document to check is encoded
as a query string parameter called `doc`.
[Commonparameters](Common input parameters "wikilink") are also encoded
as query string parameters.

Only `&` is supported as a query parameter separator. `;` is not
supported.

Percent-encoded octets in the query string must decode to UTF-8.

###See also
-   [Web service interface](Web service interface "wikilink")

