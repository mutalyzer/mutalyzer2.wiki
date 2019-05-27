The [Name Checker](https://mutalyzer.nl/check) is most convenient when checking
a few sequence variants, which have been described using correct HGVS syntax.
If you are not familiar with that you might try the
[Variant Description Extractor Exercise](Description-Extractor-Exercise) and
the [Name Generator Exercise](Name-Generator-Exercise) first. A description
made by the [Name Generator](https://mutalyzer.nl/nameGenerator) can be
submitted to the Name Checker to provide additional information about the
variant and the reference sequence annotation. It also allows you to change and
check descriptions fast, once you get a feeling for it. We will start with the
well-annotated SDHD RefSeqGene reference sequence `NG_012337.1`.

1. **Submit the variant `NG_012337.1:c.274G>T` by pasting it into the
submission box and pressing the submit button.**

Which warning is displayed? Is it consistent with the legend shown?

2. **Specify the SDHD transcript by adding it behind the RefSeq accession
number between parentheses and check again.**

Which type of variant descriptions do you see?

See the Name Checker output section in the [Name Checker Help](Name-Checker)
for a detailed description of all the information provided. Check the
[Variant Descriptions](Variant-Descriptions) if you do not understand all
descriptions.

Mutalyzer displays a raw variant description below the submit button. Which
position is shown in this description? The sequence below it corresponds to a
slice of the reference sequence forward strand; the second one is the variant
sequence forward strand. The nucleotides affected by the change are shown in
the middle flanked by 25 nucleotides on each side.

3. **Downstream of the variant nucleotide are 3 C's. Check the description for
a deletion of the first one using the format c.<position>del, where <position>
should be substituted by the position number.**

Is the description returned by Mutalyzer the same?

Mutalyzer will apply the rules of the
[standard human sequence variant nomenclature](https://varnomen.hgvs.org/) and
correct any entry accordingly when possible.

4. **Click on the Affected transcript link of the SDHD gene.**

Is the raw variant position the same?

Look at the protein description. Does it correspond to the protein predicted
from the variant coding sequence? What is the size of the predicted variant
protein compared to the reference?

5. **Locate the c. position of the last nucleotide of exon 2. Check a deletion
of this nucleotide and the first nucleotide of exon 3.**

Which warnings are displayed?

How long is the deletion?

What is the predicted protein effect?

### Why version numbers matter

6. **Submit these descriptions to see the importance of a version number:
`NM_000787.3:c.61A>G` and `NM_000787.2:c.61A>G`.**

Compare the CDS annotation of the corresponding files `NM_000787.3` and 
`NM_000787.2` to see why Mutalyzer gives a different result.

How does `NM_000787.3:c.61A>G` compare to `NM_000787.2:c.19A>G`?

### Incomplete annotation warnings
7. **Submit `AB026906.1:c.274A>T`.**

Which error is displayed?

8. **Change the c. position to that of the nucleotide downstream of the stop
codon and check the description.**

Which warning is displayed? Is it consistent with the Exon and CDS information shown?
