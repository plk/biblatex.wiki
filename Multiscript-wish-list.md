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