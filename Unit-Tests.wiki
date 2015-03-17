Validator.nu has various places for unit tests.

==html5lib Tokenizer Tests==

The tokenizer of the Validator.nu HTML Parser is tested using the [https://github.com/html5lib/html5lib-tests/tree/master/tokenizer tokenizer tests] hosted by the html5lib project. <code>nu.validator.htmlparser.test.TokenizerTester</code> is the test harness.

==html5lib Tree Builder Tests==

The tree builder of the Validator.nu HTML Parser is tested using the [https://github.com/html5lib/html5lib-tests/tree/master/tree-construction tree construction tests] hosted by the html5lib project. <code>nu.validator.htmlparser.test.TreeTester</code> is the test harness.

==html5lib Encoding Tests==

The meta sniffer of Validator.nu HTML Parser used to be tested using the [https://github.com/html5lib/html5lib-tests/tree/master/encoding encoding tests] hosted by the html5lib project. <code>nu.validator.htmlparser.test.EncodingTester</code> is the test harness. ''However, both the tests and the code are out of sync with the spec.''

==WHATTF Schema Tests==

Some aspects of the validation layer are tested using the test suite the WHATTF HTML5 schemas. <code>org.whattf.syntax.Driver.java</code> is the test harness. ''These tests were written when HTML5 still had the concept strict inline / structured inline / block. Also the tests elicit more than one error per test file. The test have not been properly updated to test newer aspects of the HTML5 spec.''

==Full-stack tests==

There is a [[validator-tester.py|test harness]] for [[Full-Stack Tests|full-stack]] (well, full-stack with JSON output—not HTML output) testing.


