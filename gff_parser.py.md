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

| locus tags | gene product names | ... |
|------------|--------------------|---------------|
| Ga0186179_10000011 | pre-mRNA-processing factor 8 | ... |
| Ga0186179_10000031 | pre-mRNA-splicing helicase BRR2 | ... |
| Ga0186179_10570661 | hypothetical protein | ... |
| Ga0186179_10570911 | hypothetical protein | ... |
<br>


#### Locus-Attribute Map File

A tab-separated file that contains:

* 1st column - locus tags; this should correspond to the `locus_tag` attribute found in the 9th column of the GFF file
* 2nd column - Value of attribute to be added to column 9 of the GFF file
* 3rd column and onward - information on these column(s) are ignored 

The headers below are just for clarity but the actual file MUST NOT contain any header. An example is shown below.

| locus tags | attribute value | ... |
|------------|-----------------|-----|
| Ga0186179_10000011 | COG5178 | ... |
| Ga0186179_10000022 | COG4102 | ... |
| Ga0186179_10000091 | COG5267 | ... |
| Ga0186179_10000201 | COG1134 | ... |

<br>


### Subcommands

#### `compare_id_and_loc_tags`

Compares the `ID` and the `locus_tag` attributes of the GFF file and prints out the values and indices/row numbers that aren't matching. This subcommand was used to check if there was a correct correspondence between the `ID` and `locus_tag` attributes in the GFF files that we were working with.
<br>

Inputs:
* GFF File - path to GFF file
<br>

Usage:

    $   ./gff_parser.py compare_id_and_loc_tags <GFF File>
<br>


Example:

    $   ./gff_parser.py compare_id_and_loc_tags ./path/to/126305.assembled.gff
<br>

Example output:

|       | locus_tags | ids |
|-------|------------|-----|
| 3 | Ga0186368_1000032 | Ga0186368_1000033 |
| 7 | Ga0186368_1000053 | Ga0186368_1000054 |
| 14 | Ga0186368_1000112 | Ga0186368_1000113 |
| 17 | Ga0186368_1000132 | Ga0186368_1000133 |
<br>


#### `check_prod_name`

Given a file with a list of `locus_tags`, find the associated gene product names in the product name file.

Inputs:
* Product Name File - path to Product Name File
* Identifier File - a tab-separated file containing the locus_tag (or whatever identifier)
* Left Column Number - column number of the locus_tag (or whatever identifier) in the Product Name File
* Right Column Number - 

`gff_parser.py check_prod_name <GFF FILE>`
<br><br>

#### `parse_col7`

If column 7 is formatted as +1 and -1 for forward and reverse strands, respectively, `parse_col7` can be used to transform this to + and - accordingly. Some tools (e.g. Geneious) do not accept +1 and -1 as values for column 7, thus, this subcommand was created.

**Inputs**:
* GFF File - path to GFF file
* Output File Prefix - prefix of the output file to be generated
<br>

**Usage**:

    $   ./gff_parser.py parse_col7 <GFF File> <Output File Prefix>
<br>

**Example**:

Given the input GFF table below, you can convert column 7 (strand) of the GFF file from -1 and 1 to - and +, respectively, the command below.

Input GFF:
<br>

| seqname | source | feature | start | end | score | strand | frame | attribute |
|---------|--------|---------|-------|-----|-------|--------|-------|-----------|
| Ga0186368_100002 | Prodigal | CDS | 1 | 2415 | . | 1 | 0 | locus_tag=Ga0186368_1000021 |
| Ga0186368_100003 | Prodigal | CDS | 164 | 1738 | . | -1 | 0 | locus_tag=Ga0186368_1000031 |
| Ga0186368_100004 | Prodigal | CDS | 81 | 2504 | . | -1 | 0 | locus_tag=Ga0186368_1000041 |
<br>

Command:
<br>

    $   ./gff_parser.py parse_col7 ./path/to/126305.assembled.gff 126305_modified_1
<br>

Output GFF:
<br>

| seqname | source | feature | start | end | score | strand | frame | attribute |
|---------|--------|---------|-------|-----|-------|--------|-------|-----------|
| Ga0186368_100002 | Prodigal | CDS | 1 | 2415 | . | + | 0 | locus_tag=Ga0186368_1000021 |
| Ga0186368_100003 | Prodigal | CDS | 164 | 1738 | . | - | 0 | locus_tag=Ga0186368_1000031 |
| Ga0186368_100004 | Prodigal | CDS | 81 | 2504 | . | - | 0 | locus_tag=Ga0186368_1000041 |
<br>


#### `add_prod_name_to_id`

This subcommand primarily does two things:
1. Appends to the value of the `locus_tag` attribute the associated gene product name found in the Product Name File (see above).
2. Replaces the `ID` attribute class by class called `Name` and store the attribute value described in (1) in this new attribute class.

This subcommand was created for the purpose of readability of the annotations once uploaded in the Geneious software.

Inputs: 
* GFF File - path to GFF file
* Product Name File - path to the locus tag to gene product name mapping
* Output File Prefix - prefix of the output file to be generated
<br>

Usage:

    $   ./gff_parser.py add_prod_name_to_id <GFF File> <Product Name File> <Output File Prefix>
<br>

Example:

    $   ./gff_parser.py add_prod_name_to_id \
    >   126305_modified_1_PARSE_COL7.gff \
    >   126305.assembled.product_names
    >   126305_modified_2
<br>

Example output:
* `126305_modified_2_ID_w_PROD_NAME.gff`


#### `add_attribute`

This subcommand does the following:
1. Looks for rows in the GFF file with the locus_tags in the 1st column of the locus-attribute map file without the attribute class.
2. Adds the attribute class label to the rows without it yet.
3. Adds the attribute value found in the 2nd column of the locus-attribute map file to the GFF file.

Inputs:
* GFF File - path to GFF file
* Locus-Attribute Map File - path to the locus-attribute map file
* Attribute Class - Attribute class label to add/append
* Output File Prefix - prefix of the output file to be generated
<br>

Usage:

    $   ./gff_parser.py add_attribute <GFF File> <Locus-Attribute Map File> <Attribute Class> <Output File Prefix>
<br>

Example:

    $   ./gff_parser.py add_attribute \
    >   126305_modified_2_ID_w_PROD_NAME.gff \
    >   126305.assembled.COG \
    >   Annot_tag \
    >   126305_modified_3
<br>

Example output:
* `126305_modified_3_w_ADDED_ATTR.gff`