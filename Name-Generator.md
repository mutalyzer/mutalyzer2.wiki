# Mutalyzer Name Generator Help

The Name Generator aims to assist users, who are not familiar with all the
details of the HGVS [standard human sequence variant nomenclature](https://varnomen.hgvs.org/),
to construct variant descriptions.
A form collects the separate components of a [VariantDescriptions variant description].

The initial form containing only [reference sequence](Reference-Sequences)-related
fields is extended upon data entry. The _Gene symbol_ and _Transcript_ variant
fields are optional in combination with reference sequence records containing
unambiguous annotation of a single gene, transcript or protein. In multi-gene
records they are also optional when gene product-independent position numbering
is used (e.g. _Sequence Type:_ genomic or mitochondrial DNA).

All information entered appears as a link in HGVS format under the header
_Constructed HGVS Name_.

Clicking this link will subsequently submit the variant description to the
[Name Checker](Name-Checker), which will reconstruct the variant sequence
according to the information provided and name it according to the HGVS
standard human sequence variant nomenclature.

### Example
- _Reference_:
  - _Reference:_ AL449423.14
  - _Sequence Type:_ Coding DNA
  - _Gene symbol:_ CDKN2A
  - _Transcript:_ 1
- Variant 1:
  - _Mutation Type:_ Substitution
  - _Start Position:_ 112
  - _Deleted Sequence:_ C
  - _Inserted Sequence:_ T

- Constructed HGVS Name
  - Please click the link to check with the Name Checker
[AL449423.14(CDKN2A_v001):c.112C>T](https://mutalyzer.nl/name-checker?description=AL449423.14(CDKN2A_v001):c.112C%3ET)

**Known issue**

The Name Generator uses JavaScript to generate the Constructed HGVS Name while
you enter data. In Internet Explorer changing the Sequence Type in the
selection list may not lead to an instantaneous update of the Constructed HGVS
Name. The update will occur when additional data are entered.