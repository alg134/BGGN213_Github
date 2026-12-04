# Lab 15: Using AWS
Alexis Guzman
2026-11-08

\##Definitions nano: a very basic text editor pwd: print working
directory ls: list files and directories cd: change directory rm:
remove(i.e. delete) cp: copy files or directories
`cp SOURCE DESTINATION` mv: move files or directories
`mv SOURCE DESTINATION` less: view files (scrollable) q (quit/exit)

KEY = “bggn213_alexis.pem” SERVER = ssh -i “bggn213_alexis.pem”
ubuntu@ec2-34-222-196-35.us-west-2.compute.amazonaws.com

ssh -i \$KEY \$SERVER scp -i \$KEY \$SERVER:~/work/results.tsv

> Q1. What does the star character accomplish in gunzip \*.faa.gz
> command here? The star character will only select files that end with
> faa.gz

> Q2. How many sequences are in this mouse.1.protein.faa file? 57005

> Q3. What happens if you run the above head command without the \>
> mm-first.fa part? The output will be displayed on the terminal instead
> of saving it as a file!

> Q4. What happens if you were to use two ‘\>’ symbols (i.e. \>\>
> mm-first.fa)? It will append the output to the mm-first.fa instead of
> overwriting it. If mm-first.fa already exists, the new output will be
> added to the end of the file.

> Q5. How would you determine how many sequences are in the mm-second.fa
> file? Use grep! 95 sequences counted.

> Q6. Reading from your results in R how many alignments did we generate
> statistics for in total?

``` r
res <- read.delim("results.tsv", header = F)

colnames(res) <- c("qseqid", "sseqid", "pident", "length", "mismatch", "gapopen", "qstart", "qend", "sstart", "send", "evalue", "bitscore")

nrow(res)
```

    [1] 52447

> Q7. Using ggplot2 package make a histogram of the bitscore values.
> What do you notice here? What are the number 6 summary statistics of
> these bitscore values?

``` r
library(ggplot2)
ggplot(res, aes(x=bitscore))+
  geom_histogram(bins=30, fill="magenta", color="black")+
  labs(title="Histogram of BLAST Bitscores", x="Bitscore", y="Frequency") +
  theme_classic()
```

![](class15_files/figure-commonmark/unnamed-chunk-2-1.png)

``` r
summary(res$bitscore)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
       26.2   184.0   225.0   223.3   266.0   897.0 

A lot of alignments hav an average/median bitscore is about 220, which
is kinda low because we want higher!

> Q8. From a new plot determine if there is a straightforward
> relationship between precent identity (pident) and bitscore (bitscore)
> for the alignments we generated

``` r
ggplot(res, aes(x=pident, y=bitscore))+
  geom_point(color="skyblue")+
  labs(title="Bitscore vs Percent Identity", x="Percent Identity", y="Bitscore") +
  theme_classic()
```

![](class15_files/figure-commonmark/unnamed-chunk-4-1.png)

``` r
cor(res$pident, res$bitscore)
```

    [1] 0.4597778

> Q9. Finally, generate the following plot associated with the trend
> line.

``` r
ggplot(res, aes(x=pident * length, y=bitscore))+
  geom_point(color="skyblue", alpha=0.25, size=1)+
  geom_smooth(method="lm", se=F, color="red")+
  labs(title="Bitscore vs Percent Identity x Alignment Length", x="Percent Identity x Alignment Length", y="Bitscore") +
  theme_classic(base_size = 14)
```

    `geom_smooth()` using formula = 'y ~ x'

![](class15_files/figure-commonmark/unnamed-chunk-6-1.png)

> Q10. Can you generate a similar plot with -log(evalue) on the y-axis?
> Why do we typically work with -log values in this case? Note that an
> E-value of exactly 0 gives Inf here, so those points will be dropped
> from your plot.

``` r
res_q10 <- res[res$evalue > 0 & !is.infinite(res$evalue), ]

ggplot(res_q10, aes(x=pident * length, y= -log(evalue))) +
  geom_point(color="skyblue", alpha=0.25, size=1) +
  geom_smooth(method="lm", se = F, color="red") +
  labs(title="-Log(E-value) vs Percent Identity x Alignment Length", x="Percent Identity x Alignment Length", y="-Log(E-value") +
  theme_classic(base_size = 14)
```

    `geom_smooth()` using formula = 'y ~ x'

![](class15_files/figure-commonmark/unnamed-chunk-7-1.png)
