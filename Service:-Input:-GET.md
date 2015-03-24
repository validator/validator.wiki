To use [[the checker as a Web service|Service: HTTP interface]]
via GET:
* The client issues an HTTP request with a URL for an existing
checker instance such as `http://validator.w3.org/nu/` or
`https://validator.nu/` or `https://html5.validator.nu/`
* The request uses the GET method.
* The URL of the document to check is encoded as a query string
  parameter called "`doc`".
* [[Other parameters|Service: Common parameters]] are also encoded
  as query string parameters.

Only "`&`" is supported as a query parameter separator. "`;`" is not
supported.

Percent-encoded octets in the query string must decode to UTF-8.

See also: [[Web service interface|Service: HTTP interface]]