To use [[the checker as a Web service|Service: HTTP interface]]
by form-based file upload:

* The client issues an HTTP request to an instance of the checker Web service
  such as `https://validator.nu/` or `https://html5.validator.nu/` or
  `http://validator.w3.org/nu/`.
* The request uses the POST method with an `multipart/form-data`
  entity body (`application/x-www-form-urlencoded` is not supported).
* [[Common parameters|Service: Common parameters]] are encoded
  as form fields
* The document to check is included as the value of a file upload
  field called `file`.
* **The `file` field must be the last field in the submission.**

Since the `Content-Type` supplied by browsers for the uploaded file is
unreliable, the client-supplied `Content-Type` is overridden with a
synthetic `Content-Type` if the filename is supplied *and* it has a
well-known extension. The well-known extensions are `html`, `htm`,
`xhtml`, `xht`, `atom`, `rng`, `xsl`, `xml` and `dbk`.

The parameter field values must decode as UTF-8.

See also: [[Service: HTTP interface]]