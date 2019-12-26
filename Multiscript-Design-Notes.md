## Design Decisions
- Don't use 'variant' as the name for the field alternates as this is already a term in BCP47 and could be confusing
- Fields will have 'alternates' which are a combination of field name, 'form' and BCP47 language tag
- Only valid BCP47 specifiers for language tags (_not_ babel/polyglossia identifiers)
- Arbitrary alternate forms, up to the user, e.g. 'transcription', 'transliteration', 'normalised' etc.
- When reading the bibliography data:
  - form defaults to 'default' if not specified
  - language tag defaults to, in order of precedence, if not specified:
    - language tag determined from `LANGID` field of entry
    - biber option `msslang`
    - (biblatex defaults for `mslang` don't matter when reading the data as the document language and data language(s) are independent)
- When writing .bbl:
  - form/lang are always explicit in the .bbl for multiscript entryfields
  - form/lang of refcontext inherit from global biblatex `msform`/`mslang` options values but can be overridden per-refcontext
  - global `mslang` option derives from document language setting (`\bbl@main@language` or `english`)

## Examples of alternate forms
- default (`Περίοδοι καὶ μαρτύριον τοῦ ἁγίου Βαρνάβα τοῦ ἀποστόλου`)
- transcription (`Periodoi kai martyrion tou agiou Barnaba tou apostolou`)
- translation (`Voyages et martyres de Saint Barnabé, l'apotre`)
- normalised (`Acta Barnabae`/ `Actes de Barnabé`)

## Syntax
### Field based

**Pros** - Everything contained in one entry  
**Cons** - Messy and complex to implement, breaks editor support and import/export of data

- `<field>_<form>_<bcp47tag>`

The '_' separator will be configurable via a biber option.

### Dealing with lists

Lists (especially name lists) need an language tag specifier per list item. This would be possible in an extension of biber's extended name format but this is not backwards compatible with standard bibtex syntax. We could, therefore, use the biber annotation feature:

```
  AUTHOR                                     = {Пушкин, Александр and 徐冰},
  AUTHOR+an:lantags                          = {1="ru-Cyrl";2="zh-Hant"},
  AUTHOR_transliteration_ru-Latn             = {Pushkin, Aleksandr and Xu, Bing},
  AUTHOR_transliteration_ru-Latn+an:langtags = {2="zh-Latn"},
  AUTHOR_transliteration_ru-Grek             = {Πούσκιν, Ἀλεξάντρ and Ξού, Μπίνγκ},
  AUTHOR_transliteration_ru-Grek+an:langtags = {2="zh-Grek"}
```

Annotations can be named and language tag annotations are named using the reserved annotation name `langtags`. The annotation BCP47 tags would override the field tag so:

```
  AUTHOR_transliteration_ru-Latn             = {Pushkin, Aleksandr and Xu, Bing},
  AUTHOR_transliteration_ru-Latn+an:langtags = {2="zh-Latn"}
```

Really means:

```
  AUTHOR_transliteration_ru-Latn             = {Pushkin, Aleksandr and Xu, Bing},
  AUTHOR_transliteration_ru-Latn+an:langtags = {1="ru-Latn";2="zh-Latn"},
```

This way, we have complete information about how to format every part of a list. Normal  fields are a simpler case than this.

## Style interface
### Option 1 (built-in to field presentation macros)
`\printfield` : 
- without option, will print the form of the field defined:
  - by entry option
  - by package loading option
  - by .cfg option
  - by style option 
(the same hierarchy as for other options)
- can take option : `<form>` and `<lang>` 

### Option 2 (general variant switching mechanism)
```
\begin{variant}{translated}{fr}
\printfield{title}
\end{variant}
```

## Citations

One should be to choose how to present citations. For example, if 
authors have names in other scripts, then the citation should display
only the Latin-script name, and in the reference one would display
the Latin-script name followed by the Other-script name:

> …as is mentioned in (Makri-Tsilipakou, 2006) it is important…

but:

> Makri-Tsilipakou [Μακρῆ-Τσιλιπάκου] 2006, Συμφωνία/Διαφωνία: Ἀλληλεγγύη καὶ Ἀντιπαλότητα στὶς Συνομιλίες Γυναικῶν καὶ Ἀντρῶν [Agreement/Disagreement: Solidarity and Adversity in Discussion between Women and Men], Ἰνστιτοῦτο Νεοελληνικῶν Σπουδῶν [Institute of Modern Greek Studies], Θεσσαλονίκη [Thessalonica], 2006.

or the opposite in the text:

> …ὅπως ἀναφέρεται στὴν (Μακρῆ-Τσιλιπάκου, 2006) εἶναι σημαντικὸ ὅτι…

with the same reference:

> Makri-Tsilipakou [Μακρῆ-Τσιλιπάκου] 2006, Συμφωνία/Διαφωνία: Ἀλληλεγγύη καὶ Ἀντιπαλότητα στὶς Συνομιλίες Γυναικῶν καὶ Ἀντρῶν [Agreement/Disagreement: Solidarity and Adversity in Discussion between Women and Men], Ἰνστιτοῦτο Νεοελληνικῶν Σπουδῶν [Institute of Modern Greek Studies], Θεσσαλονίκη [Thessalonica], 2006.
