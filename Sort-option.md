# ```sort```  

sort is the main function of TAPES. It will prioritise variants and generate reports.

## INPUT  
```-i``` or ```--input```
The input file will always be an ANNOVAR annotated file. It can be either:
 - A vcf file (multi or single sample)
 - A txt (tab separated) or csv (comma separated) file (ANNOVAR does not keep genotyping data in those format but you can use TAPES to annotate you original vcf files to the format of your liking)

## OUTPUT 
```-o``` or ```--output```
The output file can be:
- a txt (tab separated) or csv (comma separated) accompanied by an xlsx file
- a folder containing either multiple txt (tab separated) or csv (comma separated) files.

## EXAMPLES 
```python tapes.py sort -i /path/to/annotated_file.vcf -o /path/to/output.txt ``` for txt+xlsx output  
```python tapes.py sort -i /path/to/annotated_file.vcf -o /path/to/output.csv ``` for csv+xlsx output  
```python tapes.py sort -i /path/to/annotated_file.vcf -o /path/to/output/ ``` for folder csv output  
```python tapes.py sort -i /path/to/annotated_file.vcf -o /path/to/output/ --tab ``` for folder txt output  

## OPTIONS
  
