To use [[the checker as a Web service|Service: HTTP interface]]
by POSTing a text field:

* The client issues an HTTP request either to an existing checker instance
  such as `https://validator.nu/` or `https://html5.validator.nu/` or
  `http://validator.w3.org/nu/`.
* The request uses the POST method with an `multipart/form-data` entity body
  (`application/x-www-form-urlencoded` is *not* supported).
* [[Common parameters|Service: Common parameters]] are encoded as form
  fields.
* The document to check is included as the value of a form field called `content`.
* **The `content` field must be the last field in the submission.**

The request should set the `parser` parameter explicitly. `Content-Type`
is synthetized by selecting `text/html` or `application/xml` depending
on the `parser` value and clamping the `charset` MIME type parameter to
`utf-8`).

All field values including the document source must decode as UTF-8.

See also: [[Web service interface|Service: HTTP interface]]
