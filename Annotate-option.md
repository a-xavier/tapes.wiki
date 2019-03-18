# ```annotate```
annotate will use ANNOVAR to annotate a vcf file using a simplified command line.

If you have not already, you should read the entry about [database management](https://github.com/a-xavier/tapes/wiki/Database-Management) first. 

### Input file 
```-i``` ```--input```
TAPES will accept vcf, bcf, gzipped bcf and bgzipped vcf as input files for the ```annotate``` option
### Output file
```-o``` ```--output```
TAPES allow to output either annotated csv (comma separated), txt (tab separated) or vcf files. 

## Simplified annotation  
To annotate a vcf files using just the necessary annotation for TAPES, then run:  
```python tapes.py annotate -i /path/to/variant_file.bcf -o /path/to/annotated_file.vcf --amcg```

The ```--acmg``` tag will only use the [necessary annotations](https://github.com/a-xavier/tapes/wiki/Necessary-Annotations) for TAPES.

## Full annotations and db_vcf.json
If you want to annotate your files with other annotations, open the file **db_vcf.json** with any editor. It will show every databases detected in your annovar folder. Replace "**NO**" by "**YES**" for the databases you wish to use for annotation.   
Then run:  
```python tapes.py annotate -i /path/to/variant_file.vcf -o /path/to/annotated_file.vcf ```

## OPTIONS
TODO FINISH

