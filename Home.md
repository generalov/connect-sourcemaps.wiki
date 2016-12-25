There are two suggested ways to link source maps to the output. The first requires server support to add a HTTP header and the second requires an annotation in the source.

The HTTP header should supply the source map URL reference as:

```
SourceMap: <url>
```

Note: previous revisions of this document recommended a header name of `X-SourceMap`. This is now deprecated; "SourceMap" is now expected.

The generated code may include a line at the end of the source, with the following form:

Language   | Annotation
---------- | -------------------------------
JavaScript | `//# sourceMappingURL=<url>`
CSS        | `/*# sourceMappingURL=<url> */`

Note: The prefix for this annotation was initially `//@` however this conflicts with Internet Explorer's Conditional Compilation and was changed to `//#`. It is reasonable for tools to also accept `//@` but `//#` is preferred.

I have checked `X-SourceMap` header support in several browsers.

Browser      | SourceMap | X-SourceMap | External | Inline
------------ | --------- | ----------- | -------- | ------
Firefox 50.1 | No        | JavaScript  | Yes      | Yes
Chrome 50    | Yes       | Yes         | Yes      | Yes
Chromium 55  | Yes       | Yes         | Yes      | Yes

Firefox 50.1 [supports][1] "X-SourceMap" header for JavaScript files only. The "X-SourceMap" header for CSS files is not supported. The "SourceMap" header is not supported at all.

Google Chrome 50 and Chromium 55 DevTools supports both `X-SourceMap` and `SourceMap` headers for JavaScript and CSS.

If file changing is not applicable it seems a solution may be to append a `//# sourceMappingURL=<url>` comment to a content of files dynamically on some kind of web server middleware or http proxy.

[1]: https://github.com/mozilla/gecko/search?utf8=%E2%9C%93&q=x-sourcemap
