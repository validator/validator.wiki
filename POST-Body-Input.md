To use [[Web Service Interface|Validator.nu as a Web service]] by POSTing an entity body, the client issues an HTTP request either to <code>https://validator.nu/</code> or <code>https://html5.validator.nu/</code> using the POST method. The document to check is included as the entity body of the request. The <code>Content-Type</code> request header must be used to communicate the MIME type of the entity body. [[Common Input Parameters|Common parameters]] are encoded as query string parameters.

Only <code>&</code> is supported as a query parameter separator. <code>;</code> is not supported.

Percent-encoded octets in the query string must decode to UTF-8.

==See also==
*[[Web Service Interface]]
