# Multiscript wish list

## Variant of a field

A field must have some variants
- biblatex/biber must have an extensible mechanism to define variant
- some standard variant:
  - original (`Περίοδοι καὶ μαρτύριον τοῦ ἁγίου Βαρνάβα τοῦ ἀποστόλου`)
  - transcription (`Periodoi kai martyrion tou agiou Barnaba tou apostolou`)
  - translation (`Voyages et martyres de Saint Barnabé, l'apotre`)
  - normalised (`Acta Barnabae`/ `Actes de Barnabé`)


## Syntaxis

- `<field>-<variant>-<lang>` : the most natural
- `<variant>-<lang>-<field>`: maybe easer to implement (?)

## Style interface

`\printfield` : 
- without option, will print the form of the field defined:
  - by entry option
  - by package loading option
  - by .cfg option
  - by style option 
(the same hierarchy as for other option)
- can take option : `<variant>` and `<lang>` 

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
