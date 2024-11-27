## Disclaimer

This file is not a formal roadmap for the package. It only highlights what could (and should) be done in the future, **in no preferred order**. If you are
interested in becoming a contributor, then you are at the right place. Please send an email to the maintainer (<jeanmathieupotvin@ununoctium.ca>) to have a chat about it.


## Changes

### Return values of `translate()`, and lower-level mechanisms

Should it return `NULL` (the current state), or the underlying source text when the requested `lang` is not available?


## Improvements

### Translate the package

It is obvious that the package should be translated in as many languages as possible. It should further use itself to expose these translations to the user.

### BCP47

- Implement native support of recursive default values (backwards).
  - This would increase portability, robustness, and cross-language compatibility.
  - Example: Requested `lang` is `fr-ca-utf8`.
    1. `translate()` (and lower-level mechanisms) first check if a corresponding translation matches. If there is one, return it.
    2. Otherwise, look for a `fr-ca` translation. If there is one, return it.
    3. Otherwise, look for a `fr` translation. If there is one, return it.
    4. Return an error, or `NULL` (depending on the invoked function).

### Formatting values

All `format()` methods of the package rely on `format_vector()`. The latter is not optimal and should be rewritten. It needs a cleaner implementation
that better handles values of length-1.





