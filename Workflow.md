# TAPES Workflow
Here you can find an example for workflow starting from a __*multi-sample VCF*__ file and a fresh [ANNOVAR download](http://annovar.openbioinformatics.org/en/latest/user-guide/download/)

First use:  
```python tapes.py db -s -A /path/to/annovar/```  
To determine the ANNOVAR folder.  

Then:  
```python tapes.py db -b --acmg```  
To download necessary databases (this might take some time).  

Then:  
```python tapes.py annotate -i /path/to/multi-sample.vcf -o /path/to/annotated.vcf --acmg```  
To annotate the original vcf.

Then either: 
* ```python tapes.py sort -i /path/to/annotated.vcf -o /path/to/output/ --tab --acmg```  
To prioritise the annotated vcf and generate the main output.  
  
**or**  
   
* ```python tapes.py sort -i /path/to/annotated.vcf -o /path/to/output/ --tab --acmg --by_gene --by_sample --disease cancer --enrichr --list "TP53 BRCA1 BRCA2 PTEN KRAS"```   
To prioritise the annotated vcf, generate the main output and other few secondary reports


