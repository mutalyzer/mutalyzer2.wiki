The user specifies a reference sequence record and a variant using the
[Name Generator](Name-Generator) or the [Name Checker](Name-Checker) interface.
The Name Generator builds the complete variant description for the Name Checker
(e.g., Mutalyzer uses this input to perform the nomenclature check in the
following steps: 

1) Retriever: retrieves reference sequence records from the
[NCBI](http://www.ncbi.nlm.nih.gov/) or [LRG](http://www.lrg-sequence.org/)
websites. 

2) Reference sequence parser: extracts sequence and annotation from reference
sequence records.

3) [Syntax Checker](Syntax-Checker): context-free parser using the complete
sequence variant description to check whether the syntax is correct according
to [standard HGVS sequence variant nomenclature](https://varnomen.hgvs.org/) .

4) [Name Checker](Name-Checker): the core nomenclature checker using the
complete sequence variant description to check whether it is correct according
to standard HGVS sequence variant nomenclature.
