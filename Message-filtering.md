<!-- -*- fill-column: 92 -*- vim: set textwidth=92 : -->

This checker provides various mechanisms to filter out (drop/ignore/suppress)
errors/warnings you don’t care about/don’t want to see/don’t consider to be a problem:

* [Filtering out messages when using the vnu.jar command-line checker]
  * [Using the `--filterfile` option]
  * [Using the `--filterpattern` option]

* [Filtering out messages per request in the network API and Web-based service]
  * [Using the `filterurl` query param]
  * [Using the `filterpattern` query param]

* [Filtering out message globally for your own instance of the checker service]
  * [Using the `resources/message-filters.txt` file]
  * [Using the `--filter-file` option to the build script]
  * [Using the `nu.validator.servlet.filterfile` Java system property]

## Filtering out messages when using the vnu.jar command-line checker

Use the `--filterfile` and `--filterpattern` options to filter out messages emitted by the
command-line checker.

### Using the `--filterfile` option

Use the `--filterfile` command-line option to specify a filename. Each line of the specified
file contains either a regular expression or starts with `#` to indicate the line is a
comment. Any error message or warning message that matches a regular expression in the file
is filtered out (dropped/suppressed).

    java -jar ~/vnu.jar --filterfile ~/my-message-filters.txt FILE.html

### Using the `--filterpattern` option

Use the `--filterpattern` command-line option to specify a regular-expression pattern. Any
error message or warning message that matches the pattern is filtered out
(dropped/suppressed).

    java -jar ~/vnu.jar --filterpattern=".*Unicode Normalization.*" FILE.html

## Filtering out messages per request in the network API and Web-based service

Use the `filterurl` and `filterpattern` query parameters to filter out messages per-request
when using the checker network API or the Web-base checker UI.

### Using the `filterurl` query param

Use the `filterurl` query parameter to specify a URL for a filter file. Each line of the
specified file contains either a regular expression or starts with `#` to indicate the line
is a comment. Any error message or warning message that matches a regular expression in the
file is filtered out (dropped/suppressed).

    curl -s -H 'Content-Type: text/html; charset=utf-8' \
      --data-binary @FILE.html \
      "https://checker.html5.org/?out=json&filterurl=https://example.com/message-filters.txt

### Using the `filterpattern` query param

Use the `filterpattern` query parameter to specify a **percent-encoded**  regular-expression
pattern. Any error message or warning message that matches the pattern is filtered out
(dropped/suppressed).

    curl -s -H 'Content-Type: text/html; charset=utf-8' \
      --data-binary @FILE.html \
      "https://checker.html5.org/?out=json&filterpattern=.*Unicode%20Normalization.*

## Filtering out message globally for your own instance of the checker service

When running your own instance of the checker, use the `resources/message-filters.txt` file
or the `--filter-file` option to the build script or the `nu.validator.servlet.filterfile`
Java system property to filter out messages.

### Using the `resources/message-filters.txt` file

To filter out (drop/ignore/suppress) errors/warnings you don’t care about/don’t want to
see/don’t consider a problem, use the `resources/message-filters.txt` file. Each line of the
file contains either a regular expression or starts with `#` to indicate the line is a
comment. Any error message or warning message that matches a regular expression in the file
is filtered out (dropped/suppressed).

### Using the `--filter-file` option to the build script

Use the `--filter-file` build option to specify a different pathname to override the default
`resources/message-filter.txt` location.

    ./build/build.sh --filter-file=/usr/local/validator/message-filters.txt run

### Using the `nu.validator.servlet.filterfile` Java system property

Use the `nu.validator.servlet.filterfile` Java system property to specify a different
pathname to override the default `resources/message-filter.txt` location.

    java -Dnu.validator.servlet.filterfile=/usr/local/validator/message-filters.txt \
      -cp ~/vnu.jar nu.validator.servlet.Main 8888

[Filtering out messages when using the vnu.jar command-line checker]:
#filtering-out-messages-when-using-the-vnujar-command-line-checker

[Using the `--filterfile` option]:
#using-the---filterfile-option

[Using the `--filterpattern` option]:
#using-the---filterpattern-option

[Filtering out messages per request in the network API and Web-based service]:
#filtering-out-messages-per-request-in-the-network-api-and-web-based-service

[Using the `filterurl` query param]:
#using-the-filterurl-query-param

[Using the `filterpattern` query param]:
#using-the-filterpattern-query-param

[Filtering out message globally for your own instance of the checker service]:
#filtering-out-message-globally-for-your-own-instance-of-the-checker-service

[Using the `resources/message-filters.txt` file]:
#using-the-resourcesmessage-filterstxt-file

[Using the `--filter-file` option to the build script]:
#using-the---filter-file-option-to-the-build-script

[Using the `nu.validator.servlet.filterfile` Java system property]:
#using-the-nuvalidatorservletfilterfile-java-system-property
