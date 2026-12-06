# Lab 17: Population Scale Analysis
Alexis Guzman
2026-11-30

``` r
population <- read.table("https://bioboot.github.io/bggn213_S19/class-material/rs8067378_ENSG00000172057.6.txt", header = TRUE)
head(population)
```

       sample geno      exp
    1 HG00367  A/G 28.96038
    2 NA20768  A/G 20.24449
    3 HG00361  A/A 31.32628
    4 HG00135  A/A 34.11169
    5 NA18870  G/G 18.25141
    6 NA11993  A/A 32.89721

``` r
summary(population)
```

           sample           geno          exp        
     Length   :462   Length   :462   Min.   : 6.675  
     N.unique :462   N.unique :  3   1st Qu.:20.004  
     N.blank  :  0   N.blank  :  0   Median :25.116  
     Min.nchar:  7   Min.nchar:  3   Mean   :25.640  
     Max.nchar:  7   Max.nchar:  3   3rd Qu.:30.779  
                                     Max.   :51.518  

``` r
#Sample size of each genotype
table(population$geno)
```

    A/A A/G G/G 
    108 233 121 

``` r
#Median expression level of each genotype
inds2 <- population$geno == "A/A"
summary(population[inds2,])
```

           sample           geno          exp       
     Length   :108   Length   :108   Min.   :11.40  
     N.unique :108   N.unique :  1   1st Qu.:27.02  
     N.blank  :  0   N.blank  :  0   Median :31.25  
     Min.nchar:  7   Min.nchar:  3   Mean   :31.82  
     Max.nchar:  7   Max.nchar:  3   3rd Qu.:35.92  
                                     Max.   :51.52  

``` r
inds3 <- population$geno == "A/G"
summary(population[inds3,])
```

           sample           geno          exp        
     Length   :233   Length   :233   Min.   : 7.075  
     N.unique :233   N.unique :  1   1st Qu.:20.626  
     N.blank  :  0   N.blank  :  0   Median :25.065  
     Min.nchar:  7   Min.nchar:  3   Mean   :25.397  
     Max.nchar:  7   Max.nchar:  3   3rd Qu.:30.552  
                                     Max.   :48.034  

``` r
inds <- population$geno == "G/G"
summary(population[inds,])
```

           sample           geno          exp        
     Length   :121   Length   :121   Min.   : 6.675  
     N.unique :121   N.unique :  1   1st Qu.:16.903  
     N.blank  :  0   N.blank  :  0   Median :20.074  
     Min.nchar:  7   Min.nchar:  3   Mean   :20.594  
     Max.nchar:  7   Max.nchar:  3   3rd Qu.:24.457  
                                     Max.   :33.956  

``` r
#Boxplot
boxplot(exp ~ geno, data = population, notch = TRUE)
```

![](Lab17-Part-2_files/figure-commonmark/unnamed-chunk-3-1.png)

> Q. What could you infer from the relative expression value between A/A
> and G/G displayed in this plot? A: Based off this boxplot, I can infer
> that A/A expression levels are slightly higher compared to A/G. A/G
> seems to be the intermediate genotype.

> Q. Does the SNP effect the expression of ORMDL3? A: The SNP does seem
> to slightly affect expression of ORMDL3 but I think a test for
> statistical significance is needed. I also think it might affect
> different populations differently. It seems like Latinx populations
> are more affected by this particular SNP compared to other ethnic
> populations.
