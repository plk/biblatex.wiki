## Design Decisions
- Fields will have 'variants' which are a combination of field name, 'form' and language.
- BCP47 specifiers for languages (_not_ babel/polyglossia identifiers)
- Arbitrary variant forms, up to the user, e.g. 'transcription', 'transliteration', 'normalised'.
- Form defaults to 'original' if not specified

## Examples of variant forms
- original (`Περίοδοι καὶ μαρτύριον τοῦ ἁγίου Βαρνάβα τοῦ ἀποστόλου`)
- transcription (`Periodoi kai martyrion tou agiou Barnaba tou apostolou`)
- translation (`Voyages et martyres de Saint Barnabé, l'apotre`)
- normalised (`Acta Barnabae`/ `Actes de Barnabé`)

## Syntax
### Field based (option 1)

**Pros** - Everything contained in one entry  
**Cons** - Messy and complex to implement, breaks editor support and import/export of data

- `<field>-<variant>-<lang>` : the most natural
- `<variant>-<lang>-<field>`: maybe easer to implement (?)

### Entry based (option 2)

**Pros** - Consistent with e.g. Related entries mechanism, better compatibility with editors, more readable  
**Cons** - Data spread over multiple entries, more complex implementation for things like inheritance and sourcemaps, variants of fields implemented as separate entries

```
@BOOK{ms1,
  LANGID = {greek},
  VARIANTTYPE = {original},
  VARIANTS = {ms2, ms3, ms4, ms5, ms6},
  TITLE = {Περίοδοι καὶ μαρτύριον τοῦ ἁγίου Βαρνάβα τοῦ ἀποστόλου},
}

@BOOK{ms2,
  LANGID = {greek},
  VARIANTTYPE = {transcribed},
  TITLE = {Periodoi kai martyrion tou agiou Barnaba tou apostolou},
}

@BOOK{ms3,
  LANGID = {greek},
  VARIANTTYPE = {transliteration},
  TITLE = {Periodoi kai martyrion tou agiou Barnaba tou apostolou},
}

@BOOK{ms4,
  LANGID = {french},
  VARIANTTYPE = {translated},
  TITLE = {Voyages et martyres de Saint Barnabé, l'apotre},
}

@BOOK{ms5,
  LANGID = {french},
  VARIANTTYPE = {normalised},
  TITLE = {Actes de Barnabé},
}

@BOOK{ms6,
  LANGID = {latin},
  VARIANTTYPE = {normalised},
  TITLE = {Acta Barnabae},
}
```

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
