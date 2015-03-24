This method—POSTing a document as the HTTP entity body of a request—is the
**recommended way** to use the checker
[[Web-service interface|Service: HTTP interface]].

To use this method to check a document:
* Issue an HTTP request with a URL for an existing checker
  instance such as  `http://validator.w3.org/nu/` or `https://validator.nu/`.
* Use the POST method for the request.
* Include the document to check as as the entity body of the request.
* Include the `Content-Type` request header to communicate the MIME
  type of the entity body; e.g., `Content-type: text/html; charset=utf-8`.
* Encode [[common parameters|Service: Common parameters]] as query-string
  parameters; that is, just as you would with a [[GET request|Service: Input: GET]].

Only "`&`" is supported as a query-parameter separator. "`;`" is not
supported.

Percent-encoded octets in the query string must decode to UTF-8.

### Examples

The following are simple examples using the `curl` command.

To check the file `FILE.html` and get the checker results in
[[GNU error format|Output: GNU]]:
```
curl -H "Content-Type: text/html; charset=utf-8" \
    --data-binary @FILE.html \
    http://validator.w3.org/nu/?out=gnu
```
To check the file `/Users/foo/FILE.html` and get the checker results as
[[JSON|Output: JSON]]:
```
curl -H "Content-Type: text/html; charset=utf-8" \
    --data-binary @/Users/foo/FILE.html \
    http://validator.w3.org/nu/?out=json
```

See also: [[Service: HTTP interface]]