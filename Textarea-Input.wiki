To use [[Web Service Interface|Validator.nu as a Web service]] by POSTing a text field, the client issues an HTTP request either to <code>https://validator.nu/</code> or <code>https://html5.validator.nu/</code> using the POST method with an <code>multipart/form-data</code> entity body. (<code>application/x-www-form-urlencoded</code> is ''not'' supported.) [[Common Input Parameters|Common parameters]] are encoded as form fields. The document to check is included as the value of a form field called <code>content</code>. The <code>content</code> field must be the last field in the submission.

The request should set the <code>parser</code> parameter explicitly. <code>Content-Type</code> is synthetized by selecting <code>text/html</code> or <code>application/xml</code> depending on the <code>parser</code> value and clamping the  <code>charset</code> MIME type parameter to <code>utf-8</code>).

All field values including the document source must decode as UTF-8.

==See also==
*[[Web Service Interface]]
