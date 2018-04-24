Set `script: true` in `.travis.yml`.

Replace `DESCRIPTION` with this:

```
Package: bcbioBase
Title: TRAVIS BIOCONDUCTOR CACHE
Description: TRAVIS BIOCONDUCTOR CACHE
Version: 0.0.9000
Depends:
    R (>= 3.4),
    SummarizedExperiment
Imports:
    BiocGenerics,
    Biostrings,
    GenomeInfoDb,
    GenomicRanges,
    IRanges,
    S4Vectors
```
