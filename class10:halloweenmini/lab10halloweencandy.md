# lab10:candymini
Alexis Guzman

- [Background](#background)
- [Data Import](#data-import)
- [Exploratory Analysis](#exploratory-analysis)
- [Some Interesting Plots](#some-interesting-plots)
- [Taking a look at pricepercent](#taking-a-look-at-pricepercent)
- [Correlation Analysis](#correlation-analysis)
- [Principal Component Analysis](#principal-component-analysis)
- [Mystery Data Set Analysis](#mystery-data-set-analysis)

## Background

Today is nearly Halloween so let;s get in the mood and analyze some
Halloween candy data from the website 538.

## Data Import

538 make their “match-up” data available as a csv file that we can read
into R:

``` r
candy <- read.csv("candy-data.csv", row.names= 1)
head(candy)
```

                 chocolate fruity caramel peanutyalmondy nougat crispedricewafer
    100 Grand            1      0       1              0      0                1
    3 Musketeers         1      0       0              0      1                0
    One dime             0      0       0              0      0                0
    One quarter          0      0       0              0      0                0
    Air Heads            0      1       0              0      0                0
    Almond Joy           1      0       0              1      0                0
                 hard bar pluribus sugarpercent pricepercent winpercent
    100 Grand       0   1        0        0.732        0.860   66.97173
    3 Musketeers    0   1        0        0.604        0.511   67.60294
    One dime        0   0        0        0.011        0.116   32.26109
    One quarter     0   0        0        0.011        0.511   46.11650
    Air Heads       0   0        0        0.906        0.511   52.34146
    Almond Joy      0   1        0        0.465        0.767   50.34755

> Q1. How many different candy types are in this dataset?

``` r
nrow(candy)
```

    [1] 85

> Q2. How many fruity candy types are in the dataset?

``` r
sum(candy$fruity == 1)
```

    [1] 38

> Q3. What is your favorite candy (other than Twix) in the dataset and
> what is it’s winpercent value?

``` r
candy["Almond Joy", ]$winpercent
```

    [1] 50.34755

> Q4. What is the winpercent value for “Kit Kat”?

``` r
candy["Kit Kat", ]$winpercent
```

    [1] 76.7686

> Q5. What is the winpercent value for “Tootsie Roll Snack Bars”?

``` r
candy["Tootsie Roll Snack Bars", ]$winpercent
```

    [1] 49.6535

> Q6. Is there any variable/column that looks to be on a different scale
> to the majority of the other columns in the dataset?

``` r
library(skimr)
skim(candy)
```

|                                                  |       |
|:-------------------------------------------------|:------|
| Name                                             | candy |
| Number of rows                                   | 85    |
| Number of columns                                | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_   |       |
| Column type frequency:                           |       |
| numeric                                          | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |       |
| Group variables                                  | None  |

Data summary

**Variable type: numeric**

| skim_variable | n_missing | complete_rate | mean | sd | p0 | p25 | p50 | p75 | p100 | hist |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---|
| chocolate | 0 | 1 | 0.44 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| fruity | 0 | 1 | 0.45 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| caramel | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| peanutyalmondy | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| nougat | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| crispedricewafer | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| hard | 0 | 1 | 0.18 | 0.38 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| bar | 0 | 1 | 0.25 | 0.43 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| pluribus | 0 | 1 | 0.52 | 0.50 | 0.00 | 0.00 | 1.00 | 1.00 | 1.00 | ▇▁▁▁▇ |
| sugarpercent | 0 | 1 | 0.48 | 0.28 | 0.01 | 0.22 | 0.47 | 0.73 | 0.99 | ▇▇▇▇▆ |
| pricepercent | 0 | 1 | 0.47 | 0.29 | 0.01 | 0.26 | 0.47 | 0.65 | 0.98 | ▇▇▇▇▆ |
| winpercent | 0 | 1 | 50.32 | 14.71 | 22.45 | 39.14 | 47.83 | 59.86 | 84.18 | ▃▇▆▅▂ |

A: winpercent is scaled differently

> Q7. What do you think a zero and one represent for the
> candy\$chocolate column?

A: Zero represents False or that it’s not a chocolate type of candy. One
represents True or that it is a chocolate type of candy.

## Exploratory Analysis

> Q8. Plot a histogram of winpercent values using both base R and
> ggplot2.

``` r
library(ggplot2)
hist(candy$winpercent)
```

![](lab10halloweencandy_files/figure-commonmark/unnamed-chunk-8-1.png)

``` r
ggplot (candy, aes(winpercent)) + geom_histogram(binwidth = 10, fill = "purple")
```

![](lab10halloweencandy_files/figure-commonmark/unnamed-chunk-8-2.png)

> Q9. Is the distribution of winpercent values symmetrical?

The distribution of winpercent values is not quite symmetrical. We can
see that winpercent values are slightly skewed and there are higher
counts for higher winpercent values.

> Q10. Is the center of the distribution above or below 50%?

The center of distribution is slightly below 50%

``` r
summary(candy$winpercent)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      22.45   39.14   47.83   50.32   59.86   84.18 

> Q11. On average is chocolate candy higher or lower ranked than fruit
> candy?

Higher! Chocolate candy has a winpercent mean of 60.92, and fruity has a
mean of 44.12.

``` r
choc.inds <- as.logical(candy$chocolate)
choc.win <- candy[choc.inds, ]$winpercent
summary(choc.win)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      34.72   50.35   60.80   60.92   70.74   84.18 

``` r
fruity.inds <- as.logical(candy$fruity)
fruity.win <- candy[fruity.inds, ]$winpercent
summary(fruity.win)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      22.45   39.04   42.97   44.12   52.11   67.04 

> Q12. Is this difference statistically significant?

A: Yes, this is statistically significant, the t-test yielded a p-value
of 2.871e-08

``` r
ans <- t.test(choc.win, fruity.win) 
round(ans$p.value,10)
```

    [1] 2.87e-08

## Some Interesting Plots

> Q13. What are the five least liked candy types in this set?

``` r
ord <- order(candy$winpercent, decreasing =  FALSE)
head( candy[ord,c(11,12)], n=5 )
```

                       pricepercent winpercent
    Nik L Nip                 0.976   22.44534
    Boston Baked Beans        0.511   23.41782
    Chiclets                  0.325   24.52499
    Super Bubble              0.116   27.30386
    Jawbusters                0.511   28.12744

> Q14. What are the top 5 all time favorite candy types out of this set?

``` r
ord <- order(candy$winpercent, decreasing = TRUE)
head( candy[ord,c(11,12)], n=5 )
```

                              pricepercent winpercent
    Reese's Peanut Butter cup        0.651   84.18029
    Reese's Miniatures               0.279   81.86626
    Twix                             0.906   81.64291
    Kit Kat                          0.511   76.76860
    Snickers                         0.651   76.67378

> Q15. Make a first barplot of candy ranking based on winpercent values.
> Q16. This is quite ugly, use the reorder() function to get the bars
> sorted by winpercent?

``` r
library(ggplot2)

ggplot(candy) + 
  aes(winpercent, reorder(rownames(candy), winpercent)) +
  geom_col()
```

![](lab10halloweencandy_files/figure-commonmark/unnamed-chunk-15-1.png)

Design my own color vector

``` r
my_cols=rep("purple", nrow(candy))
my_cols[as.logical(candy$chocolate)] = "chocolate"
my_cols[as.logical(candy$bar)] = "brown"
my_cols[as.logical(candy$fruity)] = "red"
```

``` r
ggplot(candy) + 
  aes(winpercent, reorder(rownames(candy), winpercent)) +
  geom_col(fill=my_cols) +
  ylab("")
```

![](lab10halloweencandy_files/figure-commonmark/unnamed-chunk-17-1.png)

``` r
ggsave(filename="barplot.png", height = 10, width = 15, units="cm")
```

![Winpercent of all candies](barplot.png)

> Q17. What is the worst ranked chocolate candy?

A: Charleston Chew

> Q18. What is the best ranked fruity candy?

A: Starbursts

## Taking a look at pricepercent

``` r
library(ggrepel)

ggplot(candy, aes(winpercent, pricepercent, labels=row.names(candy))) + 
  geom_point(col=my_cols) +
  geom_text_repel(col=my_cols, size=3.3, max.overlaps = 5)
```

![](lab10halloweencandy_files/figure-commonmark/unnamed-chunk-19-1.png)

> Q19. Which candy type is the highest ranked in terms of winpercent for
> the least money - i.e. offers the most bang for your buck?

A: Reese’s Miniatures

> Q20. What are the top 5 most expensive candy types in the dataset and
> of these which is the least popular?

Of these 5, the least popular is Nik L Nip!

``` r
ord <- order(candy$pricepercent, decreasing = TRUE)
head( candy[ord,c(11,12)], n=5 )
```

                             pricepercent winpercent
    Nik L Nip                       0.976   22.44534
    Nestle Smarties                 0.976   37.88719
    Ring pop                        0.965   35.29076
    Hershey's Krackel               0.918   62.28448
    Hershey's Milk Chocolate        0.918   56.49050

## Correlation Analysis

``` r
library(corrplot)
```

    corrplot 0.95 loaded

``` r
cij <- cor(candy)
corrplot(cij)
```

![](lab10halloweencandy_files/figure-commonmark/unnamed-chunk-21-1.png)

> Q22. Examining this plot what two variables are anti-correlated
> (i.e. have minus values)?

The two variables that are anti-correlated are fruity and pluribus

> Q23. Use your corrplot result to make a prediction: which variables do
> you expect will have the largest contributions (i.e. loadings) to PC1
> (i.e., drive the most separation between candies along the first
> principal component)?

My prediction: largest contributions are chocolate and fruity! Most
people don’t like chocolately-fruity candies, it’s usually one or the
other

## Principal Component Analysis

``` r
pca <- prcomp(candy, scale=TRUE)
summary(pca)
```

    Importance of components:
                              PC1    PC2    PC3     PC4    PC5     PC6     PC7
    Standard deviation     2.0788 1.1378 1.1092 1.07533 0.9518 0.81923 0.81530
    Proportion of Variance 0.3601 0.1079 0.1025 0.09636 0.0755 0.05593 0.05539
    Cumulative Proportion  0.3601 0.4680 0.5705 0.66688 0.7424 0.79830 0.85369
                               PC8     PC9    PC10    PC11    PC12
    Standard deviation     0.74530 0.67824 0.62349 0.43974 0.39760
    Proportion of Variance 0.04629 0.03833 0.03239 0.01611 0.01317
    Cumulative Proportion  0.89998 0.93832 0.97071 0.98683 1.00000

``` r
ggplot(pca$x) +
  aes(PC1, PC2) +
  geom_point(col=my_cols)
```

![](lab10halloweencandy_files/figure-commonmark/unnamed-chunk-23-1.png)

``` r
# Make a new data-frame with our PCA results and candy data
my_data <- cbind(candy, pca$x)
```

``` r
p <- ggplot(my_data) + 
        aes(x=PC1, y=PC2, 
            size=winpercent/100,  
            text=rownames(my_data),
            label=rownames(my_data)) +
        geom_point(col=my_cols, size = 2) + 
        geom_text_repel(col=my_cols, size=2, max.overlaps = 3) 

p
```

![](lab10halloweencandy_files/figure-commonmark/unnamed-chunk-25-1.png)

> Q24. Complete the code to generate the “Halloween Candy PCA Space Map”
> above. Be sure to have legible labels along with a plot title and
> subtitle:

``` r
p + geom_text_repel(size=2, col=my_cols, max.overlaps = 7)  + 
  theme(legend.position = "none") +
  labs(title="“Halloween Candy PCA Space Map”",
       subtitle= "Colored by type: chocolcate bar (brown), chocolate (chocolate), fruity (red), other (purple) ",
       caption = "Data from 538")
```

![](lab10halloweencandy_files/figure-commonmark/unnamed-chunk-26-1.png)

> Q25. Complete the code to generate the loadings plot above. What
> original variables are picked up strongly by PC1 in the positive
> direction? Do these make sense to you? Where did you see this
> relationship highlighted previously?

The variables picked up strongly by PC1 in the positive direction are
fruity, pluribus and hard! Yes, this makes sense because these variables
are typically closely associated with one another. We saw this also in
our corrplot and PC1 vs PC2 plot above.

``` r
ggplot(pca$rotation) +
  aes(PC1, reorder(rownames(pca$rotation),PC1)) +
  geom_col() +
  ylab("")
```

![](lab10halloweencandy_files/figure-commonmark/unnamed-chunk-27-1.png)

> Q26. Based on your exploratory analysis, correlation findings, and PCA
> results, what combination of characteristics appears to make a
> “winning” candy? How do these different analyses (visualization,
> correlation, PCA) support or complement each other in reaching this
> conclusion?

A winning candy is: chocolate, bar, caramel, nougat, and wafer because
all of these are closely associated with pricepercent and winpercent!

## Mystery Data Set Analysis

``` r
# Read a mystery 3D dataset - what could it be?
m <- read.csv("mystery.csv")
head(m)
```

         x    y    z
    1 40.6 28.3 -1.1
    2 40.1 30.4 -1.1
    3 40.7 31.1 -1.1
    4 42.0 30.4 -1.1
    5 43.5 28.3 -1.1
    6 37.5 28.3 14.5

``` r
library(scatterplot3d)
scatterplot3d(m)
```

![](lab10halloweencandy_files/figure-commonmark/unnamed-chunk-29-1.png)

> Q27. Hmm… can you tell what the mystery dataset represents from this
> 3D plot? Hint: It is something that goes well with chocolate in
> Barry’s opnion.

This represents tea and caramel (in his opinion!). But you can’t really
tell.

> Q28. What percentage of the total variance is captured by the first
> two principal components together? Does this seem like enough to get a
> meaningful 2D representation of a 3D object?

``` r
# Step 1: Compute the covariance matrix
cij <- cov(m)
cij
```

                 x           y           z
    x 2036.5727580 134.9131571  -0.2923907
    y  134.9131571 761.6970573   0.0343026
    z   -0.2923907   0.0343026 553.4070615

``` r
# Step 2: Eigen decomposition of the covariance matrix
ans <- eigen(cij)

eigenval <- ans$values   # variance captured by each PC
eigenvec <- ans$vectors  # the new axes (principal components)

# How much variance does each PC capture?
round(cumsum(eigenval) / sum(eigenval) * 100, 2)
```

    [1]  61.18  83.49 100.00

61.18% and 83.49%! No this does not seem like enough to represent a 3D
object, because we can’t really tell what the objects are.

``` r
# Step 3: Project data onto the top 2 eigenvectors
scores <- as.matrix(m) %*% eigenvec[, 1:2]

# Set some colnames for easier plotting
colnames(scores) <- c("PC1", "PC2")
```

``` r
# Verify with prcomp() - note no scaling needed here
p <- prcomp(m)
summary(p)
```

    Importance of components:
                               PC1     PC2     PC3
    Standard deviation     45.2846 27.3418 23.5246
    Proportion of Variance  0.6118  0.2230  0.1651
    Cumulative Proportion   0.6118  0.8349  1.0000

``` r
ggplot(p$x) +
  aes(PC1, PC2) +
  geom_point(size=2, col="steelblue", alpha=0.5) +
  labs(title="Mystery dataset: PCA projection",
       subtitle="3D structure recovered in 2D") +
  theme_bw()
```

![](lab10halloweencandy_files/figure-commonmark/unnamed-chunk-34-1.png)

> Q29. What is the mystery dataset? Does it make sense that PCA was able
> to recover a recognizable 2D view from 3D data? What has been “lost”
> in the reduction from 3D to 2D?

The mystery dataset is a teapot!!!! And yes it does make sense that we
were able to recover a recognizable 2d view! The spatial data has been
lost!

> Q30. Do the results from prcomp() match your manual eigen
> decomposition? The scores may differ in sign (direction) — this is
> normal and does not affect interpretation. Why do you think this is?

Yes, the results match. It’s normal for the scores to differ in
sign/direction because that’s just the spatial aspect or rotation! The
actual values don’t change.
