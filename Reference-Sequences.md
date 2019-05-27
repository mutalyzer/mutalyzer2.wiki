*We strongly recommend the use of genomic reference sequences containing proper annotation for optimal use of Mutalyzer's capabilities to generate descriptions for all transcripts and protein isoforms of the gene(s) affected by the sequence variation.*

Mutalyzer accepts the following reference sequences:

1. **GenBank files**

GenBank records (e.g., `NG_007400.1`) are specified by a GenBank accession
number (`NG_007400`) and a version number (`.1`). Omission of the version
number automatically results in selection of the most recent version of that
record. In case of outdated versions, Mutalyzer will issue a warning.
Alternatively, the unique _GenInfo identifier_ (gi) of the reference sequence
(e.g., 4506864) can be used with or without the letters _gi_.

Mutalyzer does not accept GenBank records containing no sequence (e.g.
chromosomal reference sequence identifiers referring to contig accession
numbers) or files larger than 10 MB. Mutalyzer also accepts user-defined files
in GenBank format, including slices of chromosomal reference sequences. These
files are specified by unique UD identifiers, which are returned by Mutalyzer
after upload (See the [Reference File Loader](Reference-Loader) section for
more information).


2. **LRG files**

Locus Reference Genomic (LRG) files containing uniquely and stable reference
DNA sequences along with all relevant transcript and protein sequences
essential to the description of gene variants (see the
[LRG website](http://www.lrg-sequence.org/) for more information). LRG files
are based on [NCBI](http://www.ncbi.nlm.nih.gov/)'s
[RefSeqGene](http://www.ncbi.nlm.nih.gov/RefSeq/RSG/) project and created in
collaboration with the community of research and diagnostic labs,
[LSDB](http://grenada.lumc.nl/LSDB_list/) curators and mutation consortia. LRG
files are specified by the prefix "LRG_" followed by a number (e.g., `LRG_1`).
The LRG website lists existing LRG sequences and has an FTP site for
downloading LRGs. To maintain LRG stability, Mutalyzer's Reference File Loader
does not accept user-defined LRG files.


The [Human Genome Sequence Variation Society (HGVS)](http://www.hgvs.org/)
recommends the use of LRGs or RefSeqGene reference sequences in gene variant
databases and clinical reports. The quality of chromosomal reference sequence
has been improved, but [Bio-IT's interview with Deanna Church](http://www.bio-itworld.com/2013/4/22/church-on-reference-genomes-past-present-future.html) about the past, present and future of the
reference genome illustrates that the next human genome build hg20 (GRCh38)
(release planned in early August) will not solve all remaining challenges.