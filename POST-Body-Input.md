To use [Validator.nu as a Web service](Web Service Interface "wikilink")
by POSTing an entity body, the client issues an HTTP request either to
`https://validator.nu/` or `https://html5.validator.nu/` using the POST
method. The document to check is included as the entity body of the
request. The `Content-Type` request header must be used to communicate
the MIME type of the entity body. [Common
parameters](Common Input Parameters "wikilink") are encoded as query
string parameters.

Only `&` is supported as a query parameter separator. `;` is not
supported.

Percent-encoded octets in the query string must decode to UTF-8.

See also
--------

-   [Web Service Interface](Web Service Interface "wikilink")

