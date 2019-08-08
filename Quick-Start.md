# Quick Start (Choose a starting point)

## Unannotated VCF file

### I just want to use the necessary ANNOVAR annotations for TAPES sorting
 - ```python tapes.py db -s -A /path/to/annovar/```  
 - ```python tapes.py db -b --acmg --assembly hg19```
 - ```python tapes.py annotate -i /path/to/file.vcf -o /path/to/output.vcf --acmg –a hg19```
### I want to customise the ANNOVAR annotations used
 - See detailed instructions on [Database Management](https://github.com/a-xavier/tapes/wiki/Database-Management#full-database-management) and [Custom annotations](https://github.com/a-xavier/tapes/wiki/Annotate-option#full-annotations-and-db_vcfjson)

## VEP or ANNOVAR annotated file
 ### I want to sort and prioritise my annotated VCF file
 - ```python tapes.py sort -i /to/annotated/file.vcf –o /to/output/folder/ --tab```
 ### I want to re-analyse TAPES main report
 - ```python tapes.py analyse -i /to/main/report.txt –o /to/output/report.txt –-single_option```


