
# Reference File Loader Help
Most gene variant databases will use RefSeqGene or RefSeq transcript records as
[reference sequences](Reference-Sequences).

The Reference File Loader allows users to use reference files, which are not
present in GenBank, or add information about alternative transcripts or
proteins or additional genes contained within or derived from the reference
sequence to an existing GenBank file. Users can upload their own reference
sequence file in GenBank Flat file format, retrieve the genomic sequence of a
gene with its flanking regions, or specify a chromosomal range for use as a
reference sequence. Mutalyzer checks whether the file is in valid GenBank Flat
file format. If so, Mutalyzer stores the file locally and returns a unique
number the UD identifier that can be used with all different forms of the
Mutalyzer [Name Checker](Name-Checker), [Syntax Checker](Syntax-Checker) and
the [Name Generator](Name-Generator).

Users are encouraged to limit their use of the Reference File Loader by
submitting annotation updates and corrections of existing GenBank files
following [these instructions](http://www.ncbi.nlm.nih.gov/Genbank/update.html).

## Reference File Loader options

### The reference sequence file is a local file
Browse to locate your GenBank Flat file with a .gb extension (e.g.
`U14680modified.gb`) and press the submit button.

### The reference sequence file can be found at the following URL
Enter the URL of the website, where the GenBank Flat file with a .gb extension
can be found (e.g. !http://MyServer/U14680modified.gb) and press the submit
button.

### Retrieve part of the reference genome for a ([HGNC](http://www.genenames.org/)) gene symbol
This option retrieves part of the chromosomal reference sequence from the 
genome build used by Entrez Gene for the gene and organism specified. The
organism name should not contain any spaces (e.g., use homo_sapiens, human or
man). Please note that the genome build used may change without notification! 
For other builds, use option 4 below.

**Input:**
- _Gene symbol_: BRCA1
- _Organism name_:  man
- _Number of 5' flanking nucleotides_: 5000
- _Number of 3' flanking nucleotides_: 2000

### Retrieve a range of a chromosome

Use of NC_accession numbers without version number will result in retrieval of the latest version from Entrez Nucleotide.  Select the reverse orientation if you wish to retrieve genomic sequences comparable to the corresponding RefSeq Gene records for genes encoded by the reverse strand.

**Input:**
- _Chromosome Accession Number_: NC_000011.9
- _Start Position_: 111952571
- _Stop Position_: 111968518
- _Orientation_: Forward


## Mutalyzer output for all options

_Your reference sequence was uploaded successfully. You now can use mutalyzer_
_with the following accession number as reference: `UD_127955523176`_
_Download this reference sequence._

The unique UD identifiers are generated using time stamps. Mutalyzer caches
these records, which increases the performance of nomenclature checks including
those initiated by the [LOVD](http://www.lovd.nl/) Mutalyzer module. Mutalyzer
will store metadata about the loading process. This prevents recurrent
downloads of the same chromosomal slice from the NCBI. The advantage for the
user is that the same unique UD identifier will be returned when reloading the
same sequence. In addition, the metadata allow automatic retrieval of the same
sequence in case the cache would be emptied accidentally.

The Reference File Loader uses JavaScript to change the form depending on the
selected option. In Internet Explorer, forms may not be displayed correctly.
Adding Mutalyzer to your trusted sites is one option to solve this.
