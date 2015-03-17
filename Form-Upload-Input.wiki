To use [[Web Service Interface|Validator.nu as a Web service]] by form-based file upload:

* the client issues an HTTP request either to <code>https://validator.nu/</code> or <code>https://html5.validator.nu/</code>

* the request uses the POST method with an <code>multipart/form-data</code> entity body

* [[Common Input Parameters|common parameters]] are encoded as form fields

* the document to check is included as the value of a file upload field called <code>file</code>

* '''the <code>file</code> field must be the last field in the submission'''

Since the <code>Content-Type</code> supplied by browsers for the uploaded file is unreliable, the client-supplied <code>Content-Type</code> is overridden with a synthetic <code>Content-Type</code> if the filename is supplied ''and'' it has a well-known extension. The well-known extensions are <code>html</code>, <code>htm</code>, <code>xhtml</code>, <code>xht</code>, <code>atom</code>, <code>rng</code>, <code>xsl</code>, <code>xml</code> and <code>dbk</code>. 

The parameter field values must decode as UTF-8.

==See also==
*[[Web Service Interface]]
