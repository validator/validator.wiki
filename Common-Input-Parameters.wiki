Validator.nu accepts the following parameters regardless of input method. How these parameters are communicated depends on the input method.

Validator.nu has a generic facet at <code>https://validator.nu/</code> and an (X)HTML5 facet at <code>https://html5.validator.nu/</code>. Some parameters apply only to the generic facet. All parameters listed here are optional.

==Parameters for both the generic and HTML5 facets==

===<code>out</code>===

{| class="wikitable"
|-
! align="left" | Value
! align="left" | Format
|-
| ''none''
| HTML
|-
| <code>xhtml</code>
| XHTML
|-
| <code>xml</code>
| [[XML Output|XML]]
|-
| <code>json</code>
| [[JSON Output|JSON]]
|-
| <code>gnu</code>
| [[GNU Output|GNU error format]]
|-
| <code>text</code>
| Human-readable text (not for machine parsing)
|}

===<code>showsource</code>===

The only supported value is <code>yes</code> which means that source is shown (if supported by the output format).

===<code>level</code>===

The only supported value is <code>error</code> which means that only errors and non-document errors are reported. That is, informative messages ''including warnings'' are not reported.

===<code>nsfilter</code>===

Space-separated list of XML namespace URIs. Elements (and their children) and attributes in those namespaces are  filtered out between the XML parser and the validation layer. The filtered elements participate in ID uniqueness checking. The filter doesn’t apply to HTML parser.

==Parameters for the generic facet only==

===<code>schema</code>===

This parameter takes a space-separated list of schema IRIs (<code>http</code> or <code>https</code>). The schemas can be RELAX NG 1.0 schemas, Schematron 1.5 schemas or identifiers for built-in non-schema-based checkers.

===<code>laxtype</code>===

The only supported value is <code>yes</code> which means that RFC 3023 character encoding defaults are disrespected and <code>text/html</code> is accepted as an XML MIME type.

===<code>parser</code>===

{| class="wikitable"
|-
! align="left" | Value
! align="left" | Meaning
|-
| ''none''
| Choice of HTML or XML parser is based on <code>Content-Type</code>. HTML parser configuration is based on doctype. XML parser does not load external entities.
|-
| <code>xml</code>
| XML parser, will not load external entities
|-
| <code>xmldtd</code>
| XML parser, will load external entities
|-
| <code>html</code>
| HTML parser, configuration is based on doctype.
|-
| <code>html5</code>
| HTML parser in the HTML5 mode.
|-
| <code>html4</code>
| HTML parser insisting on HTML 4.01 Strict doctype and emitting additional HTML 4 errors that are not HTML5 errors.
|-
| <code>html4tr</code>
| HTML parser insisting on HTML 4.01 Transitional doctype and emitting additional HTML 4 errors that are not HTML5 errors.
|}

==Format-Specific Parameters==

These parameters are specific to only some output formats.

===<code>asciiquotes</code>===

The only supported value is <code>yes</code> which means that ASCII quotes and apostrophes will be substituted for the Unicode smart quotes. This parameter only applies with <code>out=text</code> and <code>out=gnu</code>. The output may still contain Unicode characters in general.

===<code>callback</code>===

When this parameter is present, its value is taken to be the name of a JavaScript callback function to which the JSON object is given as an argument. This parameter only applies with <code>out=json</code>. The value must not be a JavaScript reserved word.

==See also==
*[[Web Service Interface]]
