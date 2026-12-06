# class05:data viz with ggplot
Alexis Guzman (A69046992)

- [Background](#background)
  - [Comparing Base Graphics with
    ggplot](#comparing-base-graphics-with-ggplot)
- [Gene Expression Plot](#gene-expression-plot)
- [Setup some example plots](#setup-some-example-plots)
- [Use patchwork to combine them
  here:](#use-patchwork-to-combine-them-here)
  - [The GapMinder data](#the-gapminder-data)

## Background

Today we are going to lean all about the **ggplot2** package in R.

There are tons of graphics packages in R. These include “base R
graphics” (like the `plot()` function we used last day) and add on
packages like **ggplot2**

### Comparing Base Graphics with ggplot

We can use the in-build data frame `cars` to play with plotting:

``` r
head(cars,6)
```

      speed dist
    1     4    2
    2     4   10
    3     7    4
    4     7   22
    5     8   16
    6     9   10

``` r
plot(cars)
```

![](CLASS5Q_files/figure-commonmark/unnamed-chunk-2-1.png)

Now with ggplot: First I need to install the package with
`install.packages()`

> I do not want to run `install.packages("ggplot2")` in my new quarto
> document as this will result in me re-installing the package every
> time I render my report.

Every time I want to use a function from a given package, I need to load
it up with a `library()` call

``` r
library(ggplot2)
ggplot(cars)
```

![](CLASS5Q_files/figure-commonmark/unnamed-chunk-3-1.png)

Every ggplot needs 3 things:

- the **data**: (data.frame we want to plot from)
- the **aesthetics** (how the columns of the input map to the plot)
- the **geom** (how you want the plot drawn, points, lines, etc)

``` r
ggplot(data=cars) + 
  aes(x=speed,y=dist) +
  geom_point() + geom_smooth(method="lm", se=F) +
  theme_bw() +  
  labs(x="Speed (MPH)", y= "Stopping Distance (ft)", title = "Silly Plot of Stopping Distances")
```

    `geom_smooth()` using formula = 'y ~ x'

![](CLASS5Q_files/figure-commonmark/unnamed-chunk-4-1.png)

## Gene Expression Plot

Read the data from online:

``` r
url <- "https://bioboot.github.io/bimm143_S20/class-material/up_down_expression.txt"
genes <- read.delim(url)
head(genes)
```

            Gene Condition1 Condition2      State
    1      A4GNT -3.6808610 -3.4401355 unchanging
    2       AAAS  4.5479580  4.3864126 unchanging
    3      AASDH  3.7190695  3.4787276 unchanging
    4       AATF  5.0784720  5.0151916 unchanging
    5       AATK  0.4711421  0.5598642 unchanging
    6 AB015752.4 -3.6808610 -3.5921390 unchanging

``` r
ggplot(genes) +
  aes(x=Condition1, y=Condition2) +
  geom_point()
```

![](CLASS5Q_files/figure-commonmark/unnamed-chunk-6-1.png)

> Q. How many genes are in this dataset?

``` r
nrow(genes)
```

    [1] 5196

``` r
ncol(genes)
```

    [1] 4

> Q. How many genes are upregulated?

``` r
table(genes$State)
```

          down unchanging         up 
            72       4997        127 

``` r
sum(genes$State == "up")
```

    [1] 127

> Q. What percentage of genes are downregulated?

``` r
72/5196 * 100 
```

    [1] 1.385681

``` r
n.total <- nrow(genes)
n.down <- sum(genes$State == "down")

n.down/n.total * 100
```

    [1] 1.385681

``` r
ggplot(genes) +
  aes(x=Condition1, y=Condition2, col=State) +
  geom_point() + scale_colour_manual( values=c("blue","magenta","purple") ) + labs(x="Control(no drug)", y="Drug Treatment", title="Gene Expression Changes Upon Drug Treatment", subtitle="GLP-1 Inhibitor from Novo") + 
  theme_grey() 
```

![](CLASS5Q_files/figure-commonmark/unnamed-chunk-12-1.png)

We can install extra packages with `install.packages()` like theme
packages for Spongebob colors or actually useful ones like **patchwork**
for combining plots:

# Setup some example plots

``` r
library(patchwork)
p1 <- ggplot(mtcars) + geom_point(aes(mpg, disp))
p2 <- ggplot(mtcars) + geom_boxplot(aes(gear, disp, group = gear))
p3 <- ggplot(mtcars) + geom_smooth(aes(disp, qsec))
p4 <- ggplot(mtcars) + geom_bar(aes(carb))
```

# Use patchwork to combine them here:

``` r
(p1 | p2 | p3) /
      p4
```

    `geom_smooth()` using method = 'loess' and formula = 'y ~ x'

![](CLASS5Q_files/figure-commonmark/unnamed-chunk-14-1.png)

``` r
ggplot(genes) +
  aes(x=Condition1, y=Condition2, col=State) +
  geom_point() + scale_colour_manual( values=c("blue","magenta","purple") ) + labs(x="Control(no drug)", y="Drug Treatment", title="Gene Expression Changes Upon Drug Treatment", subtitle="GLP-1 Inhibitor from Novo") + 
  theme_grey() + facet_wrap(~State)
```

![](CLASS5Q_files/figure-commonmark/unnamed-chunk-15-1.png)

## The GapMinder data

The gapminder dataset is rather famous and has lots of stuff we can plot
;)

``` r
# File location online
url <- "https://raw.githubusercontent.com/jennybc/gapminder/master/inst/extdata/gapminder.tsv"

gapminder <- read.delim(url)
```

> Q. How many data entries are there in this dataset?

``` r
nrow(gapminder)
```

    [1] 1704

> Q. How many countries are in this dataset?

``` r
length(unique(gapminder$country))
```

    [1] 142

Have a wee peek:

``` r
head(gapminder)
```

          country continent year lifeExp      pop gdpPercap
    1 Afghanistan      Asia 1952  28.801  8425333  779.4453
    2 Afghanistan      Asia 1957  30.332  9240934  820.8530
    3 Afghanistan      Asia 1962  31.997 10267083  853.1007
    4 Afghanistan      Asia 1967  34.020 11537966  836.1971
    5 Afghanistan      Asia 1972  36.088 13079460  739.9811
    6 Afghanistan      Asia 1977  38.438 14880372  786.1134

``` r
ggplot(gapminder) + 
  aes(gdpPercap, lifeExp, col= continent) +
  geom_point() 
```

![](CLASS5Q_files/figure-commonmark/unnamed-chunk-20-1.png)

Break out a facet per con

``` r
ggplot(gapminder) + 
  aes(gdpPercap, lifeExp, col= continent) +
  geom_point() + 
  facet_wrap(~continent)
```

![](CLASS5Q_files/figure-commonmark/unnamed-chunk-21-1.png)

Histograms of”

``` r
ggplot(gapminder) + 
  aes(lifeExp, fill=continent) + 
  geom_histogram()
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](CLASS5Q_files/figure-commonmark/unnamed-chunk-22-1.png)

``` r
ggplot(gapminder) + 
  aes(lifeExp, fill=continent) + 
  geom_boxplot()
```

![](CLASS5Q_files/figure-commonmark/unnamed-chunk-23-1.png)
