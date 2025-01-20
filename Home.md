## Request a Feature

Write an email to the maintainer (<jeanmathieupotvin@ununoctium.dev>), or open a [new issue](https://github.com/jeanmathieupotvin/transltr/issues/new) to request a feature.

## Miscellaneous TODOs

1. Build a dedicated website for the package with `pkgdown`, and publish it to <https://transltr.ununoctium.dev>.
2. Write a comprehensive introductory RMarkdown vignette before version `1.0.0` is released.

## Incoming Changes

### Return Value of `translate()`

`translate()` should most likely return the underlying source text when the requested `lang` is not available, with a warning.

`translate()` could get a new argument `return = c("null", "source", "placeholder", "error")` to control what is returned.