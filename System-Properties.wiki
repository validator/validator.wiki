Validator.nu reads these Java system properties (set with the <code>-D</code> JVM command line switch).

==<code>nu.validator.servlet.log4j-properties</code>==

Path to log4j config when the <code>nu.validator.servlet.Main</code> is used for bootstrapping.

==<code>nu.validator.servlet.presetconfpath</code>==

Path to schema preset configuration file (<code>presets.txt</code>).

==<code>nu.validator.servlet.cachepathprefix</code>==

Path to the local entity cache (<code>local-entities/</code>). (This is where local copies of schemas and DTDs are kept.)

==<code>nu.validator.servlet.cacheconfpath</code>==

Path to the configuration file that declared locally cached entities (<code>entity-map.txt</code>).

==<code>nu.validator.servlet.version</code>==

The version number to send in HTTP <code>User-Agent</code>.

==<code>nu.validator.servlet.service-name</code>==

The name of the service (shown in the HTML UI).

==<code>org.whattf.datatype.lang-registry</code>==

URI (http or file) to the IANA language tag registry.

==<code>nu.validator.servlet.about-page</code>==

URI of the about page. (Linked from the HTML UI; must be reachable from a browser.)

==<code>nu.validator.servlet.style-sheet</code>==

URI of the style sheet. (Linked from the HTML UI; must be reachable from a browser.)

==<code>nu.validator.servlet.script</code>==

URI of the UI script. (Linked from the HTML UI; must be reachable from a browser.)

==<code>nu.validator.spec.microsyntax-descriptions</code>==

URI (http or file) to the microsyntax description wiki page.

==<code>nu.validator.spec.html5-load</code>==

URI (http or file) to the HTML 5 spec (dereferenced by the validator at startup).

==<code>nu.validator.spec.html5-link</code>==

URI of the HTML 5 spec. (Linked from the HTML UI; must be reachable from a browser.)

==<code>nu.validator.servlet.max-file-size</code>==

Number of bytes that the validator is willing to consume.

==<code>nu.validator.xml.promiscuous-ssl</code>==

Set to <code>true</code> to turn off SSL/TLS certificate trust checking.
