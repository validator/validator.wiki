==The <code>Main</code> Class==

Validator.nu has its own <code>main()</code> method in a class called <code>nu.validator.servlet.Main</code>. This makes makes debugging and isolated deployment an order of magnitude easier than doing XML situps to make application server load the right bits.

The <code>main()</code> method does the following thing:

# Initializes log4j
# Instantiates <code>VerifierServletTransaction</code> to trigger its static initializer early.
# Instantiates Jetty.
# Sets up an HTTP or AJP13 connector.
# Builds a servlet [[#The_Filters|filter]] chain.
# Adds the servlet to the server.
# Starts the server.

If you want to run the servlet in a larger application server, the only mandatory step you need to take care of before the servlet loads is initializing log4j. The [[#The_Filters|filter]] chain is optional (but without it some non-core features do not work; see below).

==The Servlet==

Validator.nu is encapsulated in one servlet: <code>nu.validator.servlet.VerifierServlet</code>. This servlet handles the generic facet, the HTML5 facet and the parsetree facet and does URI dispatching and decides which controller class to instantiate. 

Servlets are by default required to be re-entrant, so for programming convenience the servlet instantiates controller object whose lifetime is limited to one HTTP request.

==The Filters==

Some non-core features are implemented as servlet filters. These features are inbound and outbound gzip compression, support for HTML form-based file uploads and textarea-based input and limiting the input data size before performing decompression and before performing form POST decoding.

The filter from outer (closer to container) to inner (closer to the servlet) are:

===<code>org.mortbay.servlet.GzipFilter</code>===

Implements response compression.

===<code>nu.validator.servletfilter.InboundSizeLimitFilter</code>===

This filter throws a <code>nu.validator.io.StreamBoundException</code> if the request entity body is too large. This filter throttles the input for <code>nu.validator.servletfilter.InboundGzipFilter</code> and <code>nu.validator.servlet.MultipartFormDataFilter</code>. If those filters are not in use and the servlet container makes sure that POSTed content is really limited by <code>Content-Length</code> if present, this one isn’t needed, either.

===<code>nu.validator.servletfilter.InboundGzipFilter</code>===

Implements request decompression.

===<code>nu.validator.servlet.MultipartFormDataFilter</code>===

Implements support for HTML form-based file upload and textarea input by exposing these to the servet as if the document were POSTed straight as the entity body.

==The Controllers==

===<code>VerifierServletTransaction</code>===

The bulk of the Validator.nu UI controller and random glue that holds it all together is in <code>nu.validator.servlet.VerifierServletTransaction</code>. This is probably the ugliest class in Validator.nu; UI-related code tends to be uglier than back end code and the class has grown organically over time.

Most of the initialization of Validator.nu is performed in the static initializer of this class. The default <code>Main</code> triggers early initialization by instantiating this class once before starting the HTTP server.

===<code>Html5ConformanceCheckerTransaction</code>===

This is a subclass of <code>VerifierServletTransaction</code> that tweaks the overall behavior just enough to implement the HTML5 facet of Validator.nu.

===<code>ParseTreePrinter</code>===

This is the controller for parsetree.validator.nu.

