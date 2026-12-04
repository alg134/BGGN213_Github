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

     [1] -0.2378202  0.2792948  0.8092475  1.0937866  1.8982674  0.8121833
     [7]  1.3080083 -0.3306209  0.3431171  0.9088744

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

     [1]  1.53490737  1.90871885  2.66170035  3.35286901  2.97111822  2.65350378
     [7]  2.35184386  3.53698186  3.88105285  1.90967703  3.32316573  0.02717923
    [13]  3.29110312  4.51602679  3.01232149  3.84733250  2.44586086  4.07516209
    [19]  5.11588191  2.24467090  3.89559739  2.27501448  2.48963837  1.78870789
    [25]  1.07407860  2.96004152  2.19867956  2.01910988  2.99759412  2.52903984
    [31] -3.89455849 -2.51291787 -3.52287326 -4.41066838 -1.99470821 -2.54020404
    [37] -2.36367881 -1.12582903 -3.21871303 -2.51433411 -1.55969668 -2.30283695
    [43] -4.15559039 -2.40943139 -2.10834391 -2.34481638 -4.32799474 -2.40639295
    [49] -2.68323816 -2.46902836 -4.62075487 -3.46807755 -1.95339132 -3.52120269
    [55] -3.00886916 -1.56323777 -2.22359434 -2.60520958 -4.55664204 -1.89651370

``` r
z <- cbind(x=x, y=rev(x))
z
```

                    x           y
     [1,]  1.53490737 -1.89651370
     [2,]  1.90871885 -4.55664204
     [3,]  2.66170035 -2.60520958
     [4,]  3.35286901 -2.22359434
     [5,]  2.97111822 -1.56323777
     [6,]  2.65350378 -3.00886916
     [7,]  2.35184386 -3.52120269
     [8,]  3.53698186 -1.95339132
     [9,]  3.88105285 -3.46807755
    [10,]  1.90967703 -4.62075487
    [11,]  3.32316573 -2.46902836
    [12,]  0.02717923 -2.68323816
    [13,]  3.29110312 -2.40639295
    [14,]  4.51602679 -4.32799474
    [15,]  3.01232149 -2.34481638
    [16,]  3.84733250 -2.10834391
    [17,]  2.44586086 -2.40943139
    [18,]  4.07516209 -4.15559039
    [19,]  5.11588191 -2.30283695
    [20,]  2.24467090 -1.55969668
    [21,]  3.89559739 -2.51433411
    [22,]  2.27501448 -3.21871303
    [23,]  2.48963837 -1.12582903
    [24,]  1.78870789 -2.36367881
    [25,]  1.07407860 -2.54020404
    [26,]  2.96004152 -1.99470821
    [27,]  2.19867956 -4.41066838
    [28,]  2.01910988 -3.52287326
    [29,]  2.99759412 -2.51291787
    [30,]  2.52903984 -3.89455849
    [31,] -3.89455849  2.52903984
    [32,] -2.51291787  2.99759412
    [33,] -3.52287326  2.01910988
    [34,] -4.41066838  2.19867956
    [35,] -1.99470821  2.96004152
    [36,] -2.54020404  1.07407860
    [37,] -2.36367881  1.78870789
    [38,] -1.12582903  2.48963837
    [39,] -3.21871303  2.27501448
    [40,] -2.51433411  3.89559739
    [41,] -1.55969668  2.24467090
    [42,] -2.30283695  5.11588191
    [43,] -4.15559039  4.07516209
    [44,] -2.40943139  2.44586086
    [45,] -2.10834391  3.84733250
    [46,] -2.34481638  3.01232149
    [47,] -4.32799474  4.51602679
    [48,] -2.40639295  3.29110312
    [49,] -2.68323816  0.02717923
    [50,] -2.46902836  3.32316573
    [51,] -4.62075487  1.90967703
    [52,] -3.46807755  3.88105285
    [53,] -1.95339132  3.53698186
    [54,] -3.52120269  2.35184386
    [55,] -3.00886916  2.65350378
    [56,] -1.56323777  2.97111822
    [57,] -2.22359434  3.35286901
    [58,] -2.60520958  2.66170035
    [59,] -4.55664204  1.90871885
    [60,] -1.89651370  1.53490737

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
    1 -2.809445  2.762953
    2  2.762953 -2.809445

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 58.10978 58.10978
     (between_SS / total_SS =  88.9 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

> Q. How do you get at the main clustering result (i.e. the “clustering
> vector”) ? (a.k.a “membership vector or”cluter”)

``` r
k$cluster
```

     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

``` r
k$center
```

              x         y
    1 -2.809445  2.762953
    2  2.762953 -2.809445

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

    K-means clustering with 4 clusters of sizes 11, 19, 11, 19

    Cluster means:
              x         y
    1 -3.384459  1.783360
    2  3.330085 -2.476542
    3  1.783360 -3.384459
    4 -2.476542  3.330085

    Clustering vector:
     [1] 3 3 2 2 2 2 3 2 2 3 2 3 2 2 2 2 2 2 2 2 2 3 2 3 3 2 3 3 2 3 1 4 1 1 4 1 1 4
    [39] 1 4 4 4 4 4 4 4 4 4 1 4 1 4 4 1 4 4 4 4 1 1

    Within cluster sum of squares by cluster:
    [1] 13.77121 21.92908 13.77121 21.92908
     (between_SS / total_SS =  93.2 %)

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
