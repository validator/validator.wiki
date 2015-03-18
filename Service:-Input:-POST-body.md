To use [the checker as a Web service](Web service interface "wikilink")
by POSTing an entity body, the client issues an HTTP request with a URL
for an existing checker instance such as `http://validator.w3.org/nu/`
or `https://validator.nu/` or `https://html5.validator.nu/` using the POST
method. The document to check is included as the entity body of the
request. The `Content-Type` request header must be used to communicate
the MIME type of the entity body.
[Common parameters](Common input parameters "wikilink") are encoded as query
string parameters.

Only `&` is supported as a query parameter separator. `;` is not
supported.

Percent-encoded octets in the query string must decode to UTF-8.

#### See also
-   [Web service interface](Web service interface "wikilink")
