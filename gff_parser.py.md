## `gff_parser.py`

A custom script for parsing and inspecting GFF files. For some of the subcommands of this script, files are expected to be formatted in a specific manner. See the [File Format]() section below to know about these specifications.
<br><br>


### File Formats

#### GFF File

The GFF file is expected to contain the nine columns described <a href="https://asia.ensembl.org/info/website/upload/gff.html#:~:text=The%20GFF%20(General%20Feature%20Format,identical%20to%20GFF%20version%202.">here</a>.

Subcommand specific formatting

* `parse_col7` - If column 7 is formatted as +1 or -1 and you need it formatted as + or - instead, use this subcommand.
* `add_prod_name_to_id` - Column 9 must contain an attribute named `locus_tag` and must start with the attribute `ID`
* `add_attribute` - Column 9 must contain an attribute named `locus_tag`
<br>


#### Product Name File

A tab-separated file that contains:

* 1st column - locus tags; this should correspond to the `locus_tag` attribute found in the 9th column of the GFF file
* 2nd column - gene product names; these are the predicted gene names of the annotations 
* 3rd column and onward - information on these column(s) are ignored 

The headers below are just for clarity but the actual file MUST NOT contain any header. An example is shown below.

| locus tags | gene product names | other details |
|------------|--------------------|---------------|
| Ga0186179_10000011 | pre-mRNA-processing factor 8 | KO:K12856 |
| Ga0186179_10000031 | pre-mRNA-splicing helicase BRR2 | KO:K12854 |
| Ga0186179_10570661 | hypothetical protein | Hypo-rule applied |
| Ga0186179_10570911 | hypothetical protein | Hypo-rule applied |
<br>


### Subcommands

1. `compare_id_and_loc_tags`

Description: Print the non-matching IDs and LOCUS_TAGs in the 9th column of the GFF file.

Usage:

`gff_parser.py compare_id_and_loc_tags <GFF FILE>`

2. `check_prod_name`

Description: 

Usage:

`gff_parser.py check_prod_name <GFF FILE>`



3. `parse_col7` - 
4. `add_prod_name_to_id` - 



TO BE CONTINUED
