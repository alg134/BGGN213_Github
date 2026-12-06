# class11: AlphaFold Structure Prediction
Alexis Guzman

- [Background](#background)
- [HIV-Pr Monomer](#hiv-pr-monomer)
  - [1. Read All Model AF2 Files](#1-read-all-model-af2-files)
  - [2. RMSD](#2-rmsd)
  - [3. RMSF per residue](#3-rmsf-per-residue)
  - [5. Score residue conservation](#5-score-residue-conservation)

## Background

We ran AlphaFold2 from
[colabfold](https://colab.research.google.com/github/sokrypton/ColabFold/blob/main/AlphaFold2.ipynb#scrollTo=kOblAo-xetgx)

We will: 1. Read all model AF2 files 2. Calculate RMSD between all
models 3. Calculate RMSF between all residues of all models 4. Examine
AF2 scores pLDDT and PAE 5. Calculate residue conservation scores for
all residues

## HIV-Pr Monomer

We get a zip archive file from colabfold that I have moved and unzipped
in my project directory

### 1. Read All Model AF2 Files

``` r
model_dir <- "hivprmonomer"
```

``` r
pdb_files <- list.files(model_dir, pattern= ".pdb", full.names=T)
pdb_files
```

    [1] "hivprmonomer/test_5b519_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb"
    [2] "hivprmonomer/test_5b519_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb"
    [3] "hivprmonomer/test_5b519_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb"
    [4] "hivprmonomer/test_5b519_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb"
    [5] "hivprmonomer/test_5b519_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb"

``` r
library(bio3d)

pdbs <- pdbaln(pdb_files, fit=T, exefile="msa")
```

    Reading PDB files:
    hivprmonomer/test_5b519_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb
    hivprmonomer/test_5b519_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    hivprmonomer/test_5b519_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb
    hivprmonomer/test_5b519_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb
    hivprmonomer/test_5b519_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: hivprmonomer/test_5b519_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 2   name: hivprmonomer/test_5b519_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 3   name: hivprmonomer/test_5b519_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 4   name: hivprmonomer/test_5b519_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 5   name: hivprmonomer/test_5b519_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb 

### 2. RMSD

``` r
rd <- rmsd(pdbs)
```

    Warning in rmsd(pdbs): No indices provided, using the 90 non NA positions

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)

pheatmap(rd)
```

![](class11_files/figure-commonmark/unnamed-chunk-5-1.png)

### 3. RMSF per residue

``` r
rf <- rmsf(pdbs$xyz)

plot(rf, type = "h")
```

![](class11_files/figure-commonmark/unnamed-chunk-6-1.png)

``` r
plot(pdbs$b[1,], typ="l")
points(pdbs$b[2,], typ="l", col="pink")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="purple")
```

![](class11_files/figure-commonmark/unnamed-chunk-7-1.png)

### 5. Score residue conservation

``` r
aln_file <- list.files(model_dir, pattern = "a3m", full.names=T)

aln_file
```

    [1] "hivprmonomer/test_5b519.a3m"

``` r
aln <- read.fasta(aln_file[1], to.upper = T )
```

    [1] " ** Duplicated sequence id's: 101 **"

``` r
s <- conserv(aln)
```

``` r
plot(s, typ="h")
```

![](class11_files/figure-commonmark/unnamed-chunk-11-1.png)

``` r
consensus(aln, cutoff=0.9)$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "-" "G" "-" "D" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-"

``` r
#library(bio3dview)

#view.pdbs(pdbs)
```
