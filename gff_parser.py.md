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

**Inputs**:
* GFF File - path to GFF file
<br>

**Usage**:

    $   ./gff_parser.py compare_id_and_loc_tags <GFF File>
<br>


**Example**:

Given the GFF below, you can find the entries in which the `ID` and `locus_tag` don't match.

    $   ./gff_parser.py compare_id_and_loc_tags ./path/to/126305.assembled.gff
<br>

Input GFF:

| seqname | source | feature | start | end | score | strand | frame | attribute |
|---------|--------|---------|-------|-----|-------|--------|-------|-----------|
| Ga0186368_100001 | HMMER | rRNA | 1 | 2901 | . | - | . | ID=Ga0186368_100001.1;Name=23S rRNA. Bacterial LSU;Type=23S rRNA. Bacterial LSU;locus_tag=Ga0186368_1000011;product=23S rRNA. Bacterial LSU; |
| Ga0186368_100002 | Prodigal | CDS | 1 | 2415 | . | + | 0 | ID=Ga0186368_100002.1;conf=99.99;gc_cont=0.624;locus_tag=Ga0186368_1000021;partial_gene=no start; |
| Ga0186368_100003 | Prodigal | CDS | 164 | 1738 | . | - | 0 | ID=Ga0186368_100003.1;conf=99.99;gc_cont=0.655;locus_tag=Ga0186368_1000031; |
| Ga0186368_100003 | Prodigal | CDS | 2115 | 2822 | . | + | 0 | ID=Ga0186368_100003.3;conf=90.78;gc_cont=0.590;locus_tag=Ga0186368_1000032; |
| Ga0186368_100004 | Prodigal | CDS | 81 | 2504 | . | - | 0 | ID=Ga0186368_100004.1;conf=99.99;gc_cont=0.646;locus_tag=Ga0186368_1000041; |
| Ga0186368_100005 | Prodigal | CDS | 1 | 276 | . | - | 0 | ID=Ga0186368_100005.1;conf=84.78;gc_cont=0.543;locus_tag=Ga0186368_1000051;partial_gene=no start; |
| Ga0186368_100005 | Prodigal | CDS | 263 | 2494 | . | - | 0 | ID=Ga0186368_100005.2;conf=100.00;gc_cont=0.549;locus_tag=Ga0186368_1000052; |
| Ga0186368_100005 | GeneMark | CDS | 2606 | 2701 | . | - | 0 | ID=Ga0186368_100005.4;locus_tag=Ga0186368_1000053; |
<br> 

Example output:

In the printed output, the index starts counting from 0. Thus the values 3 and 7 actually refer to the 4th and 8th rows.

| index | locus_tags | ids |
|-------|------------|-----|
| 3 | Ga0186368_1000032 | Ga0186368_1000033 |
| 7 | Ga0186368_1000053 | Ga0186368_1000054 |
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
| Ga0186368_100006 | Prodigal | CDS | 252 | 2462 | . | 1 | 0 | ID=Ga0186368_100006.1;conf=99.99;gc_cont=0.606;locus_tag=Ga0186368_1000061; |
| Ga0186368_100020 | Prodigal | CDS | 1556 | 2377 | . | -1 | 0 | ID=Ga0186368_100020.3;conf=100.00;gc_cont=0.669;locus_tag=Ga0186368_1000202;partial_gene=no stop; |
| Ga0186368_100021 | Prodigal | CDS | 69 | 2093 | . | -1 | 0 | ID=Ga0186368_100021.1;conf=99.99;gc_cont=0.606;locus_tag=Ga0186368_1000211; |
<br>

Command:
<br>

    $   ./gff_parser.py parse_col7 ./path/to/126305.assembled.gff 126305_modified_1
<br>

Output GFF:
<br>

| seqname | source | feature | start | end | score | strand | frame | attribute |
|---------|--------|---------|-------|-----|-------|--------|-------|-----------|
| Ga0186368_100006 | Prodigal | CDS | 252 | 2462 | . | + | 0 | ID=Ga0186368_100006.1;conf=99.99;gc_cont=0.606;locus_tag=Ga0186368_1000061; |
| Ga0186368_100020 | Prodigal | CDS | 1556 | 2377 | . | - | 0 | ID=Ga0186368_100020.3;conf=100.00;gc_cont=0.669;locus_tag=Ga0186368_1000202;partial_gene=no stop; |
| Ga0186368_100021 | Prodigal | CDS | 69 | 2093 | . | - | 0 | ID=Ga0186368_100021.1;conf=99.99;gc_cont=0.606;locus_tag=Ga0186368_1000211; |
<br>


#### `add_prod_name_to_id`

This subcommand primarily does two things:
1. Appends to the value of the `locus_tag` attribute the associated gene product name found in the Product Name File (see above).
2. Replaces the `ID` attribute class by class called `Name` and stores the attribute value described in (1) in this new attribute class.

This subcommand was created for the purpose of readability of the annotations once uploaded in the Geneious software.

**Inputs**: 
* GFF File - path to GFF file
* Product Name File - path to the locus tag to gene product name mapping
* Output File Prefix - prefix of the output file to be generated
<br>

**Usage**:

    $   ./gff_parser.py add_prod_name_to_id <GFF File> <Product Name File> <Output File Prefix>
<br>

**Example**:

Given the GFF file and gene product name file below, you can include the gene name in the GFF attribute column as shown.

Input GFF:
<br>

| seqname | source | feature | start | end | score | strand | frame | attribute |
|---------|--------|---------|-------|-----|-------|--------|-------|-----------|
| Ga0186368_100006 | Prodigal | CDS | 252 | 2462 | . | + | 0 | ID=Ga0186368_100006.1;conf=99.99;gc_cont=0.606;locus_tag=Ga0186368_1000061; |
| Ga0186368_100020 | Prodigal | CDS | 1556 | 2377 | . | - | 0 | ID=Ga0186368_100020.3;conf=100.00;gc_cont=0.669;locus_tag=Ga0186368_1000202;partial_gene=no stop; |
| Ga0186368_100021 | Prodigal | CDS | 69 | 2093 | . | - | 0 | ID=Ga0186368_100021.1;conf=99.99;gc_cont=0.606;locus_tag=Ga0186368_1000211; |
<br>

Input product name file:
<br>

| locus tag | gene product name | ... |
|-----------|-----------|-----|
| Ga0186368_1000061 | elongation factor G | ... |
| Ga0186368_1000202 | solute carrier family 24 (sodium/potassium/calcium exchanger), member 2 | ... |
| Ga0186368_1000211 | phospholipase A-2-activating protein | ... |
<br>

    $   ./gff_parser.py add_prod_name_to_id \
    >   126305_modified_1_PARSE_COL7.gff \
    >   126305.assembled.product_names
    >   126305_modified_2
<br>

Output GFF:
A file named: `126305_modified_2_ID_w_PROD_NAME.gff`
<br>

| seqname | source | feature | start | end | score | strand | frame | attribute |
|---------|--------|---------|-------|-----|-------|--------|-------|-----------|
| Ga0186368_100006 | Prodigal | CDS | 252 | 2462 | . | + | 0 | Name=Ga0186368_1000061_elongation factor G;conf=99.99;gc_cont=0.606;locus_tag=Ga0186368_1000061; |
| Ga0186368_100020 | Prodigal | CDS | 1556 | 2377 | . | - | 0 | Name=Ga0186368_1000202_solute carrier family 24 (sodium/potassium/calcium exchanger), member 2;conf=100.00;gc_cont=0.669;locus_tag=Ga0186368_1000202;partial_gene=no stop; |
| Ga0186368_100021 | Prodigal | CDS | 69 | 2093 | . | - | 0 | Name=Ga0186368_1000211_phospholipase A-2-activating protein;conf=99.99;gc_cont=0.606;locus_tag=Ga0186368_1000211; |
<br>


#### `add_attribute`

This subcommand does the following:
1. Looks for rows in the GFF file with the locus_tags in the 1st column of the locus-attribute map file without the attribute class.
2. Adds the attribute class label to the rows without it yet.
3. Adds the attribute value found in the 2nd column of the locus-attribute map file to the GFF file.

**Inputs**:
* GFF File - path to GFF file
* Locus-Attribute Map File - path to the locus-attribute map file
* Attribute Class - Attribute class label to add/append
* Output File Prefix - prefix of the output file to be generated
<br>

**Usage**:

    $   ./gff_parser.py add_attribute <GFF File> <Locus-Attribute Map File> <Attribute Class> <Output File Prefix>
<br>

**Example**:
Given the following input files, you can add a new attribute class to the GFF file as demonstrated below.

Input GFF:

| seqname | source | feature | start | end | score | strand | frame | attribute |
|---------|--------|---------|-------|-----|-------|--------|-------|-----------|
| Ga0186368_100006 | Prodigal | CDS | 252 | 2462 | . | + | 0 | Name=Ga0186368_1000061_elongation factor G;conf=99.99;gc_cont=0.606;locus_tag=Ga0186368_1000061; |
| Ga0186368_100020 | Prodigal | CDS | 1556 | 2377 | . | - | 0 | Name=Ga0186368_1000202_solute carrier family 24 (sodium/potassium/calcium exchanger), member 2;conf=100.00;gc_cont=0.669;locus_tag=Ga0186368_1000202;partial_gene=no stop; |
| Ga0186368_100021 | Prodigal | CDS | 69 | 2093 | . | - | 0 | Name=Ga0186368_1000211_phospholipase A-2-activating protein;conf=99.99;gc_cont=0.606;locus_tag=Ga0186368_1000211; |
<br>

Input Locus-Attribute Map File:

| locus tag | gene product name | ... |
|-----------|-----------|-----|
| Ga0186368_1000061 | COG0480 | ... |
| Ga0186368_1000211 | COG0530 | ... |
| Ga0186368_1000211 | COG2319 | ... |
<br>

    $   ./gff_parser.py add_attribute \
    >   126305_modified_2_ID_w_PROD_NAME.gff \
    >   126305.assembled.COG \
    >   Annot_tag \
    >   126305_modified_3
<br>

Output GFF:

A file named: `126305_modified_3_w_ADDED_ATTR.gff`. 

The attribute class will only be added to entries in the GFF file with matches in the mapping file; since the Ga0186368_1000202 `locus_tag` do not correspond to any `locus_tag` in the mapping file, the attribute class will not be added to it. 

For `locus_tags` in the mapping file that map to multiple attribute values, both values are appended to the GFF file. This is the case for the 3rd entry in the GFF file. The Ga0186368_1000211 `locus_tag` matches with two entries in the mapping file, thus, both attribute values are placed.
<br>

| seqname | source | feature | start | end | score | strand | frame | attribute |
|---------|--------|---------|-------|-----|-------|--------|-------|-----------|
| Ga0186368_100006 | Prodigal | CDS | 252 | 2462 | . | + | 0 | Name=Ga0186368_1000061_elongation factor G;conf=99.99;gc_cont=0.606;locus_tag=Ga0186368_1000061;Annot_tag=COG0480 |
| Ga0186368_100020 | Prodigal | CDS | 1556 | 2377 | . | - | 0 | Name=Ga0186368_1000202_solute carrier family 24 (sodium/potassium/calcium exchanger), member 2;conf=100.00;gc_cont=0.669;locus_tag=Ga0186368_1000202;partial_gene=no stop; |
| Ga0186368_100021 | Prodigal | CDS | 69 | 2093 | . | - | 0 | Name=Ga0186368_1000211_phospholipase A-2-activating protein;conf=99.99;gc_cont=0.606;locus_tag=Ga0186368_1000211;Annot_tag=COG0530,COG2319 |
<br>