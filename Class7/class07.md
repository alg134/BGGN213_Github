# class07 Machine Learning
Alexis Guzman

- [Background](#background)
- [K-means clustering](#k-means-clustering)
- [Hierarchical Clustering](#hierarchical-clustering)
- [Principal Component Analysis
  (PCA)](#principal-component-analysis-pca)
  - [Data Import](#data-import)
- [Please Help PCA!!!](#please-help-pca)

## Background

Today we’ll explore some unsupervised machine learning methods that are
very popular in bioinformatics, including clustering and dimensionality
reduction methods.

## K-means clustering

The main function in “base R” for K-means is called `kmeans()`

Before going too deep, let’s make up some data to cluster where we know
what the answer should be. For this, we can use the `rnorm()` function

``` r
rnorm(10)
```

     [1] -0.31191737  0.99721762 -1.37104196 -1.23133703  1.67375598  0.99910488
     [7]  0.74251670 -0.06352372  1.79843829 -0.81914708

``` r
hist(rnorm(10000))
```

![](class07_files/figure-commonmark/unnamed-chunk-2-1.png)

> Q. Return 30 numbers centered at +3 and another 30 centered at -3

``` r
x <- c(rnorm(30, mean=3), 
       rnorm(30, mean=-3))
x
```

     [1]  1.8594114  3.0609643  5.6445118  2.6023501  3.3005576  2.9465760
     [7]  2.6629388  2.8595868  1.3194752  1.4114978  2.1985125  0.2221002
    [13]  1.1335649  2.6703195  4.4089937  1.9901597  4.3444021  2.6476538
    [19]  4.2206406  4.0728186  1.6666123  4.6209306  2.6358998  2.8014229
    [25]  3.2311251  2.4765322  3.4544622  2.0781121  3.1271664  3.5078616
    [31] -3.6211746 -4.0245116 -2.9305808 -3.7050352 -4.0385412 -1.8387711
    [37] -0.8072304 -3.1892562 -2.2213218 -3.1710658 -4.1125513 -3.2427354
    [43] -3.6499735 -2.6502121 -0.6657289 -1.6489878 -2.2041747 -4.8864250
    [49] -2.8751775 -3.7354890 -2.9177951 -3.1959594 -2.3698464 -2.6088924
    [55] -3.7054755 -2.0485367 -1.4380672 -1.9957916 -3.3983091 -1.7877965

``` r
z <- cbind(x=x, y=rev(x))
z
```

                   x          y
     [1,]  1.8594114 -1.7877965
     [2,]  3.0609643 -3.3983091
     [3,]  5.6445118 -1.9957916
     [4,]  2.6023501 -1.4380672
     [5,]  3.3005576 -2.0485367
     [6,]  2.9465760 -3.7054755
     [7,]  2.6629388 -2.6088924
     [8,]  2.8595868 -2.3698464
     [9,]  1.3194752 -3.1959594
    [10,]  1.4114978 -2.9177951
    [11,]  2.1985125 -3.7354890
    [12,]  0.2221002 -2.8751775
    [13,]  1.1335649 -4.8864250
    [14,]  2.6703195 -2.2041747
    [15,]  4.4089937 -1.6489878
    [16,]  1.9901597 -0.6657289
    [17,]  4.3444021 -2.6502121
    [18,]  2.6476538 -3.6499735
    [19,]  4.2206406 -3.2427354
    [20,]  4.0728186 -4.1125513
    [21,]  1.6666123 -3.1710658
    [22,]  4.6209306 -2.2213218
    [23,]  2.6358998 -3.1892562
    [24,]  2.8014229 -0.8072304
    [25,]  3.2311251 -1.8387711
    [26,]  2.4765322 -4.0385412
    [27,]  3.4544622 -3.7050352
    [28,]  2.0781121 -2.9305808
    [29,]  3.1271664 -4.0245116
    [30,]  3.5078616 -3.6211746
    [31,] -3.6211746  3.5078616
    [32,] -4.0245116  3.1271664
    [33,] -2.9305808  2.0781121
    [34,] -3.7050352  3.4544622
    [35,] -4.0385412  2.4765322
    [36,] -1.8387711  3.2311251
    [37,] -0.8072304  2.8014229
    [38,] -3.1892562  2.6358998
    [39,] -2.2213218  4.6209306
    [40,] -3.1710658  1.6666123
    [41,] -4.1125513  4.0728186
    [42,] -3.2427354  4.2206406
    [43,] -3.6499735  2.6476538
    [44,] -2.6502121  4.3444021
    [45,] -0.6657289  1.9901597
    [46,] -1.6489878  4.4089937
    [47,] -2.2041747  2.6703195
    [48,] -4.8864250  1.1335649
    [49,] -2.8751775  0.2221002
    [50,] -3.7354890  2.1985125
    [51,] -2.9177951  1.4114978
    [52,] -3.1959594  1.3194752
    [53,] -2.3698464  2.8595868
    [54,] -2.6088924  2.6629388
    [55,] -3.7054755  2.9465760
    [56,] -2.0485367  3.3005576
    [57,] -1.4380672  2.6023501
    [58,] -1.9957916  5.6445118
    [59,] -3.3983091  3.0609643
    [60,] -1.7877965  1.8594114

``` r
plot(z)
```

![](class07_files/figure-commonmark/unnamed-chunk-4-1.png)

``` r
k <- kmeans(z, centers = 2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1  2.839239 -2.822847
    2 -2.822847  2.839239

    Clustering vector:
     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

    Within cluster sum of squares by cluster:
    [1] 68.86003 68.86003
     (between_SS / total_SS =  87.5 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

> Q. How do you get at the main clustering result (i.e. the “clustering
> vector”) ? (a.k.a “membership vector or”cluter”)

``` r
k$cluster
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

``` r
k$center
```

              x         y
    1  2.839239 -2.822847
    2 -2.822847  2.839239

> Q. Make a result figure showing our data colored by cluster membership
> and for bonus points, add the cluster centers in a different color.

``` r
plot(z, col =  k$cluster)
points(k$centers, col = "orange", pch=15, cex=2)
```

![](class07_files/figure-commonmark/unnamed-chunk-8-1.png)

> Q. Run K-means again and cluster into 4 groups and show the results
> figure as above

``` r
k4 <- kmeans(z, centers = 4)
k4
```

    K-means clustering with 4 clusters of sizes 30, 7, 10, 13

    Cluster means:
              x         y
    1 -2.822847  2.839239
    2  1.432839 -3.387499
    3  3.215058 -3.668756
    4  3.307439 -1.868104

    Clustering vector:
     [1] 4 3 4 4 4 3 4 4 2 2 2 2 2 4 4 4 4 3 3 3 2 4 3 4 4 3 3 2 3 3 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 68.860031  5.769320  4.146436 19.599025
     (between_SS / total_SS =  91.1 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

``` r
plot(z, col =  k4$cluster)
points(k4$centers, col = "magenta", pch=15, cex=2)
```

![](class07_files/figure-commonmark/unnamed-chunk-10-1.png)

> Q. Run kmeans with different values of `centers` between 1 and 10

``` r
ans <- NULL

for(i in 1:10) {
  #cat(i, "\n")
  k <- kmeans(z,centers = i)
  ans <- c(ans,k$tot.withinss)
}
```

``` r
plot(ans, typ="l")
```

![](class07_files/figure-commonmark/unnamed-chunk-12-1.png)

## Hierarchical Clustering

The main function for Hierarchical Clustering in base R is called
`hclust()`

This function does not take our “raw” data directly, rather you must
provide it with a “distance matrix” computed from your data

``` r
d <- dist(z) 
hc <- hclust(d)
hc
```

    Call:
    hclust(d = d)

    Cluster method   : complete 
    Distance         : euclidean 
    Number of objects: 60 

``` r
plot(hc)
abline(h=8, col="red")
```

![](class07_files/figure-commonmark/unnamed-chunk-14-1.png)

We can “cut” our tree at a given height to yield groupings
(i.e. clusters). In R we do this with the `cutree()`

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

We can also run `cutree()` with `k=2` instead of a given `h=` height
value

``` r
grps <- cutree(hc, k=2)
grps
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

> Q. Make a results figure of our data `z` colored by our Hierarchical
> Clustering results:

``` r
plot(z, col=grps)
```

![](class07_files/figure-commonmark/unnamed-chunk-17-1.png)

## Principal Component Analysis (PCA)

Here we play with some silly data on the unhealthy eating habits of
folks from the UK

### Data Import

``` r
url <- "https://tinyurl.com/UK-foods"
x <- read.csv(url, row.names = 1)
x
```

                        England Wales Scotland N.Ireland
    Cheese                  105   103      103        66
    Carcass_meat            245   227      242       267
    Other_meat              685   803      750       586
    Fish                    147   160      122        93
    Fats_and_oils           193   235      184       209
    Sugars                  156   175      147       139
    Fresh_potatoes          720   874      566      1033
    Fresh_Veg               253   265      171       143
    Other_Veg               488   570      418       355
    Processed_potatoes      198   203      220       187
    Processed_Veg           360   365      337       334
    Fresh_fruit            1102  1137      957       674
    Cereals                1472  1582     1462      1494
    Beverages                57    73       53        47
    Soft_drinks            1374  1256     1572      1506
    Alcoholic_drinks        375   475      458       135
    Confectionery            54    64       62        41

``` r
barplot(as.matrix(x), beside= F, col=rainbow(nrow(x)))
axis(4)
```

![](class07_files/figure-commonmark/unnamed-chunk-19-1.png)

A plot that is somewhat useful is `pairs()`

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](class07_files/figure-commonmark/unnamed-chunk-20-1.png)

For a heatmap, we can use **pheatmap** package and install it with
“install.packages()”

``` r
library(pheatmap)
pheatmap( as.matrix(x) )
```

![](class07_files/figure-commonmark/unnamed-chunk-21-1.png)

## Please Help PCA!!!

The main function in “base R” for PCA is called `prcomp()`

For this function, we’ll want to take the transpose of our data so we
can analyze the foods

Adding t in the front switches the category of foods to the top and
countries on the side.

``` r
pca <- prcomp (t (x) )
pca
```

    Standard deviations (1, .., p=4):
    [1] 3.241502e+02 2.127478e+02 7.387622e+01 3.175833e-14

    Rotation (n x k) = (17 x 4):
                                 PC1          PC2         PC3          PC4
    Cheese              -0.056955380  0.016012850  0.02394295 -0.694538519
    Carcass_meat         0.047927628  0.013915823  0.06367111  0.489884628
    Other_meat          -0.258916658 -0.015331138 -0.55384854  0.279023718
    Fish                -0.084414983 -0.050754947  0.03906481 -0.008483145
    Fats_and_oils       -0.005193623 -0.095388656 -0.12522257  0.076097502
    Sugars              -0.037620983 -0.043021699 -0.03605745  0.034101334
    Fresh_potatoes       0.401402060 -0.715017078 -0.20668248 -0.090972715
    Fresh_Veg           -0.151849942 -0.144900268  0.21382237 -0.039901917
    Other_Veg           -0.243593729 -0.225450923 -0.05332841  0.016719075
    Processed_potatoes  -0.026886233  0.042850761 -0.07364902  0.030125166
    Processed_Veg       -0.036488269 -0.045451802  0.05289191 -0.013969507
    Fresh_fruit         -0.632640898 -0.177740743  0.40012865  0.184072217
    Cereals             -0.047702858 -0.212599678 -0.35884921  0.191926714
    Beverages           -0.026187756 -0.030560542 -0.04135860  0.004831876
    Soft_drinks          0.232244140  0.555124311 -0.16942648  0.103508492
    Alcoholic_drinks    -0.463968168  0.113536523 -0.49858320 -0.316290619
    Confectionery       -0.029650201  0.005949921 -0.05232164  0.001847469

We can see how well our PCs are doing:

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 3.176e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

``` r
library(ggplot2)
```

Let’s make our main PC plot results figure:

``` r
ggplot(pca$x) + 
  aes(PC1,PC2) + 
  geom_point(col= c("orange", "red", "blue", "darkgreen")) 
```

![](class07_files/figure-commonmark/unnamed-chunk-25-1.png)

> Q7. Complete the code below to generate a plot of PC1 vs PC2. The
> second line adds text labels over the data points. \# Create a data
> frame for plotting df \<- as.data.frame(pca$x)
> df$Country \<- rownames(df)

``` r
# Create a data frame for plotting
df <- as.data.frame(pca$x)
df$Country <- rownames(df)

# Plot PC1 vs PC2 with ggplot
ggplot(pca$x) +
  aes(x = PC1, y = PC2, label = rownames(pca$x)) +
  geom_point(size = 3) +
  geom_text(vjust = -0.5) +
  xlim(-270, 500) +
  xlab("PC1") +
  ylab("PC2") +
  theme_bw()
```

![](class07_files/figure-commonmark/unnamed-chunk-26-1.png)

> Q8. Customize your plot so that the colors of the country names match
> the colors in our UK and Ireland map and table at start of this
> document.

``` r
df <- as.data.frame(pca$x)
df$Country <- rownames(df)

# Plot PC1 vs PC2 with ggplot
ggplot(pca$x) +
  aes(x = PC1, y = PC2, label = rownames(pca$x)) +
  geom_point(size = 3) +
  geom_text(color =c("orange", "red", "blue", "darkgreen"), vjust = -0.5) +
  xlim(-270, 500) +
  xlab("PC1") +
  ylab("PC2") +
  theme_bw() 
```

![](class07_files/figure-commonmark/unnamed-chunk-27-1.png)

Finally, lets plot the variable “loadings”i.e. how the original
variables contribute to the PC1

``` r
ggplot(pca$rotation) + 
  aes(PC1, rownames(pca$rotation)) +
  geom_col()
```

![](class07_files/figure-commonmark/unnamed-chunk-28-1.png)

Conclusion: Ireland eats lots of potatoes and fresh fruit! For religious
reasons, some folks in Northern Ireland don’t drink.

We can also see the observations/foods with high negative scores that
push the other countries to the left side of the plot (including
Fresh_fruit and Alcoholic_drinks). Wales, England and Scotland sit
towards the negative PC1 axis.

> Q9: Generate a similar ‘loadings plot’ for PC2. What two food groups
> feature prominantely and what does PC2 maninly tell us about?

``` r
ggplot(pca$rotation) + 
  aes(PC2, rownames(pca$rotation)) +
  geom_col()
```

![](class07_files/figure-commonmark/unnamed-chunk-29-1.png)

The two prominent food groups here are soft drinks and alcoholic
beverages! PC2 tells us more about drinks specifically, so beverage
preference! Overall, soda dominates! If we look back at our PC1 vs PC2
plot, we can see that Scotland sits the highest on the PC2 y-axis. This
means that Scotland consumes a disproportionately higher amount of soft
drinks and alcoholic drinks compared to the rest of the UK.
