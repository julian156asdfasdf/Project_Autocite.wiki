Welcome to the Project_Autocite wiki!


### Parsing of files

 - Download files and put raw files (minus graphics) in one folder. Processing occurs from these files. Name?
 - Write a function that reads the raw files and (i) recursively input the tex files into a single file for processing (ii) gather the bibtex information (RAW/)
 - Bibtex information can be in bbl and bib files. Record how many articles have either or both. The most likely outcome is to write a function which extract (a) the bibtex key (\cite{key}),(b) author list (c) title. and store it in a convenient text format.
 - The outcome is each raw file is processed into a (i) flattened tex file and (ii) a list of all references. This will be the input for the next processing step which constructs the training data (/EXTRACTED)
 - Next processing step will probably save data in something like /DATA.


## optional

 - Perhaps write out statistics about how many entries there are in each step to see if pruning is too aggressive.

tabulate

```python
data = {'header1': ['bob', 'lis'], 'age': [14, 16]}
import tabulate
s = tabulate.tabulate(data, headers='keys')
print(s)
with open("output.txt", 'w') as f:
   f.write(s)
```


beware of natbib!

\cite
\citep
\citet

https://www.overleaf.com/learn/latex/Natbib_citation_styles