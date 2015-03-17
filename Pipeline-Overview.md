Validator.nu makes extensive use of SAX pipelines. When a document is being validated, the main processing loop is in the parser that pulls data from the <code>InputStream</code> and pushes out parse events.

These events are pushed through a pipeline of filters. Then each parse event is repeated to each validator in a chain of side-by-side validators. The parser, the filters and the validators push messages to a SAX <code>ErrorHandler</code>. In the cases of the HTML, XHTML and XML output formats, the <code>ErrorHandler</code> implementation in turn pushes out SAX events corresponding to the generated result document.

==Parser Pipeline==

===HTML Pipeline===

# <code>nu.validator.htmlparser.sax.HtmlParser</code> (in streaming mode)
# <code>nu.validator.xml.WiretapXMLReaderWrapper</code> (feeding each event first to <code>nu.validator.source.LocationRecorder</code>)
# <code>nu.validator.xml.AttributesPermutingXMLReaderWrapper</code>
# Validators

===XML Pipeline===

# <code>nu.validator.gnu.xml.aelfred2.SAXDriver</code>
# <code>nu.validator.xml.IdFilter</code>
# <code>nu.validator.xml.WiretapXMLReaderWrapper</code> (feeding each event first to <code>nu.validator.source.LocationRecorder</code>)
# <code>nu.validator.xml.NamespaceDroppingXMLReaderWrapper</code> (if there are namespaces to be filtered out) 
# <code>nu.validator.xml.AttributesPermutingXMLReaderWrapper</code>
# <code>nu.validator.servlet.RootNamespaceSniffer</code> (if schema was left to autodetect)
# Validators

==Validator Chain==

All (schema-based and non-schema-based) validators have to implement <code>com.thaiopensource.validate.Validator</code>. Non-schema-based checkers inherit from <code>org.whattf.checker.Checker</code> and are wrapped in <code>org.whattf.checker.jing.CheckerValidator</code> to implement the required interface.

When more than one schema is specified, the corresponding validators are chained using <code>com.thaiopensource.relaxng.impl.CombineValidator</code>.

==Output Pipeline==

# <code>nu.validator.messages.MessageEmitterAdapter</code> (implements <code>ErrorHandler</code>)
# <code>nu.validator.messages.MessageEmitter</code>

===HTML and XHTML===

# <code>nu.validator.messages.XhtmlMessageEmitter</code> (extends <code>MessageEmitter</code>)
# <code>nu.validator.htmlparser.sax.HtmlSerializer</code> (HTML) / <code>nu.validator.htmlparser.sax.XmlSerializer</code> (XHTML)
# <code>java.io.OutputStream</code>

===XML===

# <code>nu.validator.messages.XmlMessageEmitter</code> (extends <code>MessageEmitter</code>)
# <code>nu.validator.htmlparser.sax.XmlSerializer</code>
# <code>java.io.OutputStream</code>

===JSON===

# <code>nu.validator.messages.JsonMessageEmitter</code> (extends <code>MessageEmitter</code>)
# <code>nu.validator.json.JsonHandler</code>
# <code>java.io.OutputStream</code>

===GNU===

# <code>nu.validator.messages.GnuMessageEmitter</code> (extends <code>MessageEmitter</code>)
# <code>java.io.OutputStream</code>

===Text===

# <code>nu.validator.messages.TextMessageEmitter</code> (extends <code>MessageEmitter</code>)
# <code>java.io.OutputStream</code>
