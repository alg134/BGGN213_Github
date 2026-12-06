# class 06 R functions
Alexis Guzman

- [Background](#background)
- [A first function](#a-first-function)
- [A DNA Sequence Generator](#a-dna-sequence-generator)
  - [Optional Format Switch](#optional-format-switch)
  - [Connecting our Findings](#connecting-our-findings)

## Background

All functions in R have at least 3 things:

- a *name* (we pick this and use it to call the function)
- input *arguments* (one or more comma separated inputs)
- the *body*

## A first function

Let’s write a function to add some numbers:

``` r
add <- function(x,y=0){x+y}
```

We can terst it out

``` r
add(1,100)
```

    [1] 101

``` r
add(c(1,2,10),100)
```

    [1] 101 102 110

``` r
add(100)
```

    [1] 100

Function Arguments can be *required* or *optional*. This just means they
have a default fallback value that is used if the user does not supply
one (like our `y` input above)

What if I wanted to run our `add()` function on three inputs?

``` r
add <- function(x,y=0,z=0) {x+y+z}
```

``` r
add(1,100,10)
```

    [1] 111

**Side-note**: R has the ability to take any number of inputs that you
don’t have to spell out like our `x`, `y`, and `z` via `...`

We can explicitly output or **return** a value from a function with the
special function `return()`. It’s often a good idea to use this even
though we might not need it.

## A DNA Sequence Generator

Write a wee function to generate random nucleotide sequences of a user
specified length.

A useful function to get us started here is the base R `sample()`
function.

``` r
sample(x=1:10, size=1)
```

    [1] 2

Let’s make a random di-nucleotide sequence

``` r
sample(c("A","T","G", "C"), size =5, replace=T)
```

    [1] "A" "G" "C" "C" "C"

This is our working “snipet” of code that does what we want so let’s
make it a function!!!

``` r
generate_dna <- function(seqlength=25) {sample(c("A","T","G", "C"), size =seqlength, replace=T)}
```

You can call it without anything or you can put a desired number/length.

``` r
generate_dna(6)
```

    [1] "G" "C" "A" "G" "T" "G"

### Optional Format Switch

At the minute our lovely function returns like this “T” “T” “T” “A” “T”
“A” i.e. a multi-element character vector with one nucleotide per
element of the vector.

We may want it to look like this “TTTATA”, which will likely be more
useful.

A base R function that might help us here is `paste()`

``` r
paste(c("T", "T", "T", "A", "T", "A"), collapse = "")
```

    [1] "TTTATA"

``` r
generate_dna <- function(seqlength=25) {n <-sample(c("A","T","G", "C"), size =seqlength, replace=T)
paste(n, collapse ="")}
```

``` r
generate_dna()
```

    [1] "GGAATGTACTGGGAAATAGACCTCG"

We want to allow the user to pick the format, for this we can use a T/F
kind of input argument…use `if(){}`

``` r
generate_dna <- function(seqlength=25, fasta=T) {
  
  n <-sample(c("A","T","G", "C"), size =seqlength, replace=T)
  cat("Hello...") 
  
  if(fasta) {
    cat("...is it me you're look for...") 
    n <- paste(n, collapse ="")
  }
  return(n)
}
```

``` r
generate_dna(6,fasta=T)
```

    Hello......is it me you're look for...

    [1] "GCTGAT"

This just prints Hello…(unless you put `return()` at the end of the
second part)

``` r
x <- generate_dna(6,fasta=F)
```

    Hello...

``` r
x
```

    [1] "C" "T" "G" "G" "T" "T"

We want FASTA format like the rest of the world uses…

> len6 AGTCAT

Use `\n` to format as FASTA! Add a carrot `>` too just before “len.”

``` r
generate_dna <- function(seqlength=25, fasta=T) {
  
  n <-sample(c("A","T","G", "C"), size =seqlength, replace=T)
  
  
  if(fasta) {
  id <- paste(">len",seqlength, sep="")
    n <- paste(n, collapse ="")
    
    cat(id,sep="\n", n)
  }
  return(n)
}
```

``` r
x <- generate_dna(6)
```

    >len6
    TCTTGG

> Q. Write a function called `generate_protein()` that makes random
> peptide sequences of a user specified length in FASTA format?

``` r
aa <- c("A", "R", "N", "D", "C", "Q", "E", "G", "H", "I", 
                 "L", "K", "M", "F", "P", "S", "T", "W", "Y", "V") 
```

``` r
generate_protein <- function(seqlength=20, fasta=T) {
  
  n <-sample(c("A", "R", "N", "D", "C", "Q", "E", "G", "H", "I", 
                 "L", "K", "M", "F", "P", "S", "T", "W", "Y", "V") , size =seqlength, replace=T)
  
  if(fasta) {
  id <- paste(">len",seqlength, sep="")
    n <- paste(n, collapse ="")
    
    cat(id,sep="\n", n)
  }
  return(n)
}
```

``` r
x <- generate_protein(10)
```

    >len10
    AQDAWFMYIL

> Q. User our new `generate_protein` function to make a series of random
> protein sequences ranging from 6 to 13 amino acids in length

``` r
x <- generate_protein(6)
```

    >len6
    ICGTIC

``` r
x <- generate_protein(7)
```

    >len7
    IQTMREI

``` r
x <- generate_protein(8)
```

    >len8
    AQFKVNFR

``` r
for(i in 6:13) {
  x <- generate_protein(i)
}
```

    >len6
    WDKALS
    >len7
    AKIINDV
    >len8
    DDWKACDC
    >len9
    YKHACQKYF
    >len10
    MQRPIMEFHS
    >len11
    IFWAKDQDYYH
    >len12
    SSDQKQQVDHCQ
    >len13
    AEALMAEENSCDE

Another very R specific way to do this is with the `sapply()` function.
This is easier than having to put curly wirlies.

``` r
sapply(6:13, generate_protein)
```

    >len6
    RHKRYQ
    >len7
    RCCICEF
    >len8
    CEKWRRAE
    >len9
    WCTNPMWQC
    >len10
    YCPKDRENID
    >len11
    TLKQSHGPPAQ
    >len12
    NCYWMVPIMGCC
    >len13
    MQMTGHQHEVPPV

    [1] "RHKRYQ"        "RCCICEF"       "CEKWRRAE"      "WCTNPMWQC"    
    [5] "YCPKDRENID"    "TLKQSHGPPAQ"   "NCYWMVPIMGCC"  "MQMTGHQHEVPPV"

> Q. Are these sequences unique in nature. To test this we will BLASTp
> all of them against the nr database

| Length | % Cov | % Id  | Unique |
|--------|-------|-------|--------|
| 6      | 100   | 100   | No     |
| 7      | 100   | 85.71 | Yes    |
| 8      | 88    | 100   | Yes    |
| 9      | 78    | 100   | Yes    |
| 10     | 80    | 87.50 | Yes    |
| 11     | 91    | 80    | Yes    |

> Q. At which seq length do your randomly generated peptides start to
> look unique?

> A. At 7 amino acids!

> Q. Why are very short random peptides always found in nr?

> A. There are 20 amino acids. For a peptide length N, the total number
> of unique combos is 20^N. As the length of the peptide increases, the
> number of combos increases!Thus, you are more likely to match the if
> you have less possible combos!

### Connecting our Findings

> Q. What do you think this minimum length is and why might it be a bad
> design choice for the immune system to present very short peptides?

> A. I think the minimum length is 7 (at least for my results, it may be
> more like 9 if we look at our overall class results) because if the
> immune system needs to be able to distinguish between self vs
> non-self, it needs to be able to recognize specific/unique peptides.
> As mentioned before, the more amino acids, the more unique! This is a
> bad design because any peptides shorter than this 1) may lack certain
> binding residues that could lead to premature detachmentand 2) would
> likely increase the risk of autoimmune responses (the immune cells
> attacking their own cells)
