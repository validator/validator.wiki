To use [[the checker as a Web service|Service: HTTP interface]]
via GET:

* Issue an HTTP request with a URL for an existing checker instance
  such as `http://validator.w3.org/nu/` or `https://validator.nu/`.
* Use the GET method for the request.
* Include the URL of the document as a query-string parameter named "`doc`".
* Encode [[other parameters|Service: Common parameters]] as query-string
  parameters.

Only "`&`" is supported as a query parameter separator. "`;`" is not
supported.

Percent-encoded octets in the query string must decode to UTF-8.

See also: [[Service: HTTP interface]]