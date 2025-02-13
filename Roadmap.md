## Support of Multiple Languages

The package should support many languages using its mechanisms. This would be a good example/tutorial.

## Support of BCP47 

Implement native support of default values stemming from `BCP47` and other standards.

```r
tr <- Translator$new()
tr$set_native_languages(bcp47("en"))  # Same as tr$set_native_languages(en = "English")
```

Default values should also be allowed recursively. This is best illustrated with an example. Suppose the requested language is `fr-ca-utf8`.

1. `Text$get_translation()` first checks if a corresponding translation is available.
     * If there is one, it returns it. Otherwise, it proceeds to step 2.
2. `Text$get_translation()` checks if a `fr-ca` translation is available.
     * If there is one, it returns it. Otherwise, it proceeds to step 3.
3. `Text$get_translation()` checks if a `fr` translation is available.
     * If there is one, it returns it. Otherwise, it proceeds to step 4.
4. `Text$get_translation()` returns `NULL` (depending on the invoked function).

## Update Mechanisms

Implement a mechanism that automatically updates existing Translator and translations files. It could be named `snapshot()` and would become the main interface of the package.

The first call to `snapshot()` creates a Translator object and exports it with `translator_write()`.

Further calls to `snapshot()` perform the following tasks­.

1. It reads previous files with `translator_read()`.
2. It calls `find_source()`, and updates the `Translator` object it returns with information (and translations) stemming from the `Translator` object of step 1.
3. It calls `report()` to report changes.
4. It writes new files with `translator_write()` and returns the new `Translator` object.

This could be done interactively, prompting the user to call `update_accept()` to proceed to step 4 or call `update_reject()` to abort.

## Text Normalization

`normalize()` needs to be as fast as possible and should be rewritten in C entirely. This would be a good opportunity to introduce features such as 
string interpolation and conditional plural forms (like what `gettextf()`, and `ngettext()` do, but in a terser way).

A syntax would be required. See below for an example.

```r
# At compile time.
translate("I ate {{n}} banana{s;n}.", n = 1L)  # find_source() extracts "I ate <placeholder:n> banana<plural:s;variable:n>."

# At runtime.
translate("I ate {{n}} banana{{s;n}}.", n = 1L)               # Outputs "I ate 1 banana."
translate("I ate {{n}} banana{{s;n}}.", n = 2L, lang = "fr")  # Outputs "J'ai mangé 2 bananes."

# Leave text as is.
translate("I ate {{{n\t}}} banana{{s;n}}.", n = 1L)  # find_source() extracts "I ate n\t banana<plural:s;variable:n>."
```

## Faster Hashing Algorithms

Use a faster hashing/identification algorithm. Using a quicker specialized hashing C library such as `xxhash` is preferable. `digest` is too slow when the intent is to hash character strings.

A new user option (`transltr.algorithm`) could be introduced at the same time.

## Native Support of Existing PO and POT files

Implement a conversion mechanism to convert `gettext` files (PO, and POT files) to `Translator`. This would likely be a set of functions: `po_read()`, `po_convert()`, and `as_translator()`.

## Immutable Objects

Evaluate whether Text and Translator objects should be immutable (after being created).

## Specialized (Lighter) R Parser

Design an R parser/engine that specializes in detecting calls to `translate()` and `Translator$translate()` (directly in the source code) and parsing them as `call` objects. Replace `find_source_exprs()` and other related functions by this new engine.

This would free `transltr` from its dependency on package `utils` and increase the performance of `find_source()`.

## Caching

`normalize()` is a costly operation. In normal circumstances, its inputs are static at runtime (the source text won't change) and therefore, its outputs can theoretically be cached. This would dramatically improve performance. Below is a proposal.

1. Whenever `normalize()` is called, it hashes the input text (as is) with `xxhash` (for speed).
2. A new function `is_cached(hash = "")` checks whether there is a *cache hit*.
   * If there is a *hit*, the cached output is returned with no further computation with a new `cache_get(hash = "")` function.
   * If there is a *miss*, `normalize()` proceeeds as usual, and cache its output with a new `cache_set(hash = "", value = "")` function.
3. The output of `normalize()` is returned as usual.

The cache would be an environment (in memory), where names correspond to hashes of (raw) text inputs and values are the corresponding outputs of `normalize()`.

This cache would be introduced as a private member of class `Translator`, persisted on disk as an RDA file, and loaded via `translator_read()`. Each cache miss would trigger a rewrite of this object.

Implementing a cache requires `xxhash` (other options would likely be too slow). See subsection [Faster Hashing Algorithms](https://github.com/jeanmathieupotvin/transltr/wiki/Future-Improvements/#faster-hashing-algorithms).