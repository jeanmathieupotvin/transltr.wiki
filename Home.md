## Request a Feature

Write an email to the maintainer (<jeanmathieupotvin@ununoctium.dev>), or open a [new issue](https://github.com/jeanmathieupotvin/transltr/issues/new) to request a feature.

## Miscellaneous TODOs

1. Write a comprehensive introductory RMarkdown vignette before version `1.0.0` is released.

## Experimental Changes

### Return Value of `translate()`

`translate()` should (maybe?) return the underlying source text when there is no translations for `lang`, with a warning.

`translate()` could get a new argument `return = c("null", "source", "placeholder", "error")` to control what is returned.