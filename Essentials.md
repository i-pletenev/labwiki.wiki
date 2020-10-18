# About tools that are must-know for any bioinformatician

## Contents

## Pandas & bioinformatics
**Pandas DataFrames** are superhelpful for data analysis in Python. However, for bioinformatician it would be very nice if Pandas:
1. Could work with _file formats_ common for bioinformatics like **bed**, **bigwig**, **gtf** etc.
2. Had a notion of a **genomic interval** like _bedtools_

And luckily for you there are plenty Python packages out there that add this essential functionality to Pandas

Tool | Purpose | Homepage
---  |  ---    |---
`pybedtools` | Wraps `bedtools` to use within Python. Allows fast conversion between DataFrame and its own BedTool format | https://daler.github.io/pybedtools/
`bioframe` | 