# Lab 19: Pertussis and the CMI-PB project
Alexis Guzman

- [Background](#background)

## Background

\##Investigating pertussis cases by year

> Q1. Assign the CDC pertussis case number data to a data frame called
> cdc and use ggplot to make a plot of cases numbers over time. To this
> plot add a line for the introduction of the first pertussis vaccine in
> 1946.

``` r
library(ggplot2)
library(readr)
cdc <- read_csv("pertussis.csv")
```

    Rows: 104 Columns: 3
    ── Column specification ────────────────────────────────────────────────────────
    Delimiter: ","
    chr (1): Status
    dbl (1): Year
    num (1): Cases

    ℹ Use `spec()` to retrieve the full column specification for this data.
    ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
baseplot <- ggplot(cdc) +
  aes(Year, Cases) +
  geom_line() +
  geom_vline(xintercept=1946, color="blue") + 
  geom_vline(xintercept = 1992, color = "red", linetype = "dashed") + 
  geom_vline(xintercept = 2005, color = "darkgreen", linetype = "dashed") + 
  geom_vline(xintercept = 1999, color = "magenta", linetype = "dashed") +
  labs(title="Pertussis Cases by Year (1922-2025", x="Year", y="Number of Cases")
print(baseplot)
```

![](Lab19_files/figure-commonmark/unnamed-chunk-1-1.png)

\##A tale of two vaccines (wP & aP)

> Q2. What do you notice about case numbers around these events?

In 1946, introduction of wP effectively helped lower the number of
cases. In 1992, aP seems to do good at first but then cases sharply rise
a few years after the booster is rolled out in 2005. 1999 is my birth
year and seems like cases around that time were slowly beginning to
rise.

> Q3. Describe in your own words what happened after the introduction of
> the aP vaccine? Do you have a possible explanation for the observed
> trend? Discuss this with your classmates and/or instructor.

After the intro of the aP vaccine in 1992, we see a slight increase in
the number of cases and then after 2005 we see an even bigger increase
in cases. This might be because 1) the aP vaccine is just not as
effective as the wP vaccine and 2) immunity has decreased over time and
3) different strains have come about over time, 4) more sensitive PCR
testing and 5) vaccination hesitancy especially after the controversial
documentary.

\##Exploring CMI-PB data

The CMI-PB project aims to help answer this big question by making data
about the immune response to Pertussis booster (PB) shots available.

The project website returns data via a JSON format API that we can read
with the help of the **jsonlite** package.

I can install this package with `install.packages("jsonlite")`

``` r
library(jsonlite)

subject <- read_json("https://www.cmi-pb.org/api/v5_1/subject", simplifyVector = TRUE)

head(subject, 8)
```

      subject_id infancy_vac biological_sex              ethnicity
    1          1          wP         Female Not Hispanic or Latino
    2          2          wP         Female Not Hispanic or Latino
    3          3          wP         Female                Unknown
    4          4          wP           Male Not Hispanic or Latino
    5          5          wP           Male Not Hispanic or Latino
    6          6          wP         Female Not Hispanic or Latino
    7          7          wP         Female     Hispanic or Latino
    8          8          wP         Female Not Hispanic or Latino
                    race year_of_birth date_of_boost      dataset
    1              White    1986-01-01    2016-09-12 2020_dataset
    2              White    1968-01-01    2019-01-28 2020_dataset
    3              White    1983-01-01    2016-10-10 2020_dataset
    4              Asian    1988-01-01    2016-08-29 2020_dataset
    5              Asian    1991-01-01    2016-08-29 2020_dataset
    6              White    1988-01-01    2016-10-10 2020_dataset
    7 More Than One Race    1981-01-01    2016-11-07 2020_dataset
    8              White    1985-01-01    2019-02-25 2020_dataset

> Q4. How many aP and wP infancy vaccinated subjects are in the dataset?

``` r
table(subject$infancy_vac)
```

    aP wP 
    87 85 

> Q5. How many Male and Female subjects/patients are in the dataset?

``` r
table(subject$biological_sex)
```

    Female   Male 
       112     60 

> Q6. What is the breakdown of race and biological sex (e.g. number of
> Asian females, White males etc…)?

``` r
table(subject$race, subject$biological_sex)
```

                                               
                                                Female Male
      American Indian/Alaska Native                  0    1
      Asian                                         32   12
      Black or African American                      2    3
      More Than One Race                            15    4
      Native Hawaiian or Other Pacific Islander      1    1
      Unknown or Not Reported                       14    7
      White                                         48   32

\##Side-Note: Working with dates

``` r
library(lubridate)
```

    Attaching package: 'lubridate'

    The following objects are masked from 'package:base':

        date, intersect, setdiff, union

``` r
today()
```

    [1] "2026-12-06"

``` r
today() - ymd("2000-01-01")
```

    Time difference of 9836 days

``` r
today() - mdy("05-12-2002")
```

    Time difference of 8974 days

``` r
today() - dmy("14-12-1999")
```

    Time difference of 9854 days

``` r
time_length( today() - ymd("2000-01-01"),  "years")
```

    [1] 26.9295

> Q7. Using this approach determine (i) the average age of wP
> individuals

``` r
library(lubridate)
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
# Calculate age in days using today's date and year of birth
subject$age <- today() - ymd(subject$year_of_birth)

wp <- subject %>% filter(infancy_vac == "wP")
mean(time_length(wp$age, "years"))
```

    [1] 37.57555

``` r
# Or view the 6-number summary:
summary(time_length(wp$age, "years"))
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      23.93   33.93   35.93   37.58   40.93   58.93 

> Q7. (ii) the average age of aP individuals

``` r
ap <- subject %>% filter(infancy_vac == "aP")
mean(time_length(ap$age, "years"))
```

    [1] 28.82485

``` r
# Or view the 6-number summary:
summary(time_length(ap$age, "years"))
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      23.93   27.93   28.93   28.82   29.93   35.93 

> Q7. (iii) are they significantly different?

``` r
t.test(time_length(wp$age, "years"), time_length(ap$age, "years"))
```

        Welch Two Sample t-test

    data:  time_length(wp$age, "years") and time_length(ap$age, "years")
    t = 12.918, df = 104.03, p-value < 2.2e-16
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
      7.407351 10.094058
    sample estimates:
    mean of x mean of y 
     37.57555  28.82485 

Yes, they are statistically significantly different. In the reference
dataset, the t-test yields a (p)-value of (6.81 ^{-19}) (well below (=
0.05)). This makes biological and historical sense because the US
switched from whole-cell (wP) to acellular (aP) pertussis vaccines in
1996, meaning wP-primed individuals are older than aP-primed
individuals.

> Q8. Determine the age of all individuals at time of boost?

``` r
int <- ymd(subject$date_of_boost) - ymd(subject$year_of_birth)
age_at_boost <- time_length(int, "year")
head(age_at_boost)
```

    [1] 30.69678 51.07461 33.77413 28.65982 25.65914 28.77481

> Q9. With the help of a faceted boxplot or histogram (see below), do
> you think these two groups are significantly different?

``` r
ggplot(subject) +
  aes(time_length(age, "year"),
      fill=as.factor(infancy_vac)) +
  geom_histogram(show.legend=FALSE) +
  facet_wrap(vars(infancy_vac), nrow=2) +
  xlab("Age in years")
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](Lab19_files/figure-commonmark/unnamed-chunk-14-1.png)

Yes, based off these histograms, these groups are clearly different!
Theres a clear difference in the average age as well as the distribution
of ages across both groups. The aP group on average appears to have
younger individuals ranging from 24-36 years. The wP group has an
average around 37 with individuals ranging from 24-59 years.

\##Joining multiple tables

``` r
# Complete the API URLs...
specimen <- read_json("https://www.cmi-pb.org/api/v5_1/specimen", simplifyVector = TRUE) 
head(specimen)
```

      specimen_id subject_id actual_day_relative_to_boost
    1           1          1                           -3
    2           2          1                            1
    3           3          1                            3
    4           4          1                            7
    5           5          1                           11
    6           6          1                           32
      planned_day_relative_to_boost specimen_type visit
    1                             0         Blood     1
    2                             1         Blood     2
    3                             3         Blood     3
    4                             7         Blood     4
    5                            14         Blood     5
    6                            30         Blood     6

``` r
titer <- read_json("https://www.cmi-pb.org/api/v5_1/plasma_ab_titer", simplifyVector = TRUE) 
head(titer)
```

      specimen_id isotype is_antigen_specific antigen        MFI MFI_normalised
    1           1     IgE               FALSE   Total 1110.21154       2.493425
    2           1     IgE               FALSE   Total 2708.91616       2.493425
    3           1     IgG                TRUE      PT   68.56614       3.736992
    4           1     IgG                TRUE     PRN  332.12718       2.602350
    5           1     IgG                TRUE     FHA 1887.12263      34.050956
    6           1     IgE                TRUE     ACT    0.10000       1.000000
       unit lower_limit_of_detection
    1 UG/ML                 2.096133
    2 IU/ML                29.170000
    3 IU/ML                 0.530000
    4 IU/ML                 6.205949
    5 IU/ML                 4.679535
    6 IU/ML                 2.816431

To make sense of this data and be able to ask questions that use data
from multiple databases I need to “merge” or “join” the `subject` and
`specimen` together

> Q10. Complete the code to join specimen and subject tables to make a
> new merged data frame containing all specimen records along with their
> associated subject details:

``` r
library(dplyr)

meta <- inner_join(specimen, subject)
```

    Joining with `by = join_by(subject_id)`

``` r
dim(meta)
```

    [1] 1503   14

``` r
head(meta)
```

      specimen_id subject_id actual_day_relative_to_boost
    1           1          1                           -3
    2           2          1                            1
    3           3          1                            3
    4           4          1                            7
    5           5          1                           11
    6           6          1                           32
      planned_day_relative_to_boost specimen_type visit infancy_vac biological_sex
    1                             0         Blood     1          wP         Female
    2                             1         Blood     2          wP         Female
    3                             3         Blood     3          wP         Female
    4                             7         Blood     4          wP         Female
    5                            14         Blood     5          wP         Female
    6                            30         Blood     6          wP         Female
                   ethnicity  race year_of_birth date_of_boost      dataset
    1 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    2 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    3 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    4 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    5 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    6 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
             age
    1 14949 days
    2 14949 days
    3 14949 days
    4 14949 days
    5 14949 days
    6 14949 days

> Q11. Now using the same procedure join meta with titer data so we can
> further analyze this data in terms of time of visit aP/wP, male/female
> etc.

``` r
titer <- read_json("https://www.cmi-pb.org/api/v5_1/plasma_ab_titer", simplifyVector = TRUE) 
head(titer)
```

      specimen_id isotype is_antigen_specific antigen        MFI MFI_normalised
    1           1     IgE               FALSE   Total 1110.21154       2.493425
    2           1     IgE               FALSE   Total 2708.91616       2.493425
    3           1     IgG                TRUE      PT   68.56614       3.736992
    4           1     IgG                TRUE     PRN  332.12718       2.602350
    5           1     IgG                TRUE     FHA 1887.12263      34.050956
    6           1     IgE                TRUE     ACT    0.10000       1.000000
       unit lower_limit_of_detection
    1 UG/ML                 2.096133
    2 IU/ML                29.170000
    3 IU/ML                 0.530000
    4 IU/ML                 6.205949
    5 IU/ML                 4.679535
    6 IU/ML                 2.816431

``` r
abdata <- inner_join(meta, titer)
```

    Joining with `by = join_by(specimen_id)`

``` r
dim(abdata)
```

    [1] 61956    21

> Q12. How many specimens (i.e. entries in abdata) do we have for each
> isotype?

``` r
table(abdata$isotype)
```

      IgE   IgG  IgG1  IgG2  IgG3  IgG4 
     6698  7265 11993 12000 12000 12000 

> Q. How many antigens are in the dataset?

``` r
table(abdata$antigen)
```

        ACT   BETV1      DT   FELD1     FHA  FIM2/3   LOLP1     LOS Measles     OVA 
       1970    1970    6318    1970    6712    6318    1970    1970    1970    6318 
        PD1     PRN      PT     PTM   Total      TT 
       1970    6712    6712    1970     788    6318 

``` r
ggplot(abdata) + 
  aes(MFI_normalised, antigen) +
  geom_boxplot()
```

![](Lab19_files/figure-commonmark/unnamed-chunk-20-1.png)

\##Examine IgG Ab titer levels

> Q13. Complete the following code to make a summary boxplot of Ab titer
> levels (MFI) for all antigens:

``` r
igg <- abdata |> filter(isotype == "IgG")
head(igg)
```

      specimen_id subject_id actual_day_relative_to_boost
    1           1          1                           -3
    2           1          1                           -3
    3           1          1                           -3
    4           2          1                            1
    5           2          1                            1
    6           2          1                            1
      planned_day_relative_to_boost specimen_type visit infancy_vac biological_sex
    1                             0         Blood     1          wP         Female
    2                             0         Blood     1          wP         Female
    3                             0         Blood     1          wP         Female
    4                             1         Blood     2          wP         Female
    5                             1         Blood     2          wP         Female
    6                             1         Blood     2          wP         Female
                   ethnicity  race year_of_birth date_of_boost      dataset
    1 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    2 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    3 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    4 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    5 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    6 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
             age isotype is_antigen_specific antigen        MFI MFI_normalised
    1 14949 days     IgG                TRUE      PT   68.56614       3.736992
    2 14949 days     IgG                TRUE     PRN  332.12718       2.602350
    3 14949 days     IgG                TRUE     FHA 1887.12263      34.050956
    4 14949 days     IgG                TRUE      PT   41.38442       2.255534
    5 14949 days     IgG                TRUE     PRN  174.89761       1.370393
    6 14949 days     IgG                TRUE     FHA  246.00957       4.438960
       unit lower_limit_of_detection
    1 IU/ML                 0.530000
    2 IU/ML                 6.205949
    3 IU/ML                 4.679535
    4 IU/ML                 0.530000
    5 IU/ML                 6.205949
    6 IU/ML                 4.679535

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen) +
  geom_boxplot()
```

![](Lab19_files/figure-commonmark/unnamed-chunk-21-1.png)

> Q. Is there a difference between aP and wP folks?

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen, col=infancy_vac) +
  geom_boxplot()
```

![](Lab19_files/figure-commonmark/unnamed-chunk-22-1.png)

> Q14. What antigens show differences in the level of IgG antibody
> titers recognizing them over time? Why these and not others? To help
> address this question you can modify your simple boxplot code above to
> facet by visit (i.e. a proxy for the time of sample collection) and
> limit the x-axis to 0-75 MFI units.

FIM2/3 and PT antigens seem to show the biggest differences! The others
do not/show steadier levels! I think these 2 particular antigens show
significant differences over time because they are both h key targets in
the wP and aP vaccines! PT does seem to wane faster. Factors such as
cross-reactivity, antigen structure and stability may contribute to why
the other antigens don’t show significant differences.

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen) +
  geom_boxplot() + 
    xlim(0,45) +
  facet_wrap(vars(visit), nrow=2)
```

    Warning: Removed 17 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Lab19_files/figure-commonmark/unnamed-chunk-23-1.png)

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen, col=infancy_vac) +
  geom_boxplot() + 
    xlim(0,75) +
  facet_wrap(vars(visit), nrow=2) +
  xlim(c(0,45))
```

    Scale for x is already present.
    Adding another scale for x, which will replace the existing scale.

    Warning: Removed 17 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Lab19_files/figure-commonmark/unnamed-chunk-24-1.png)

> Q15. Filter to pull out only two specific antigens for analysis and
> create a boxplot for each. You can chose any you like.

``` r
igg |>
  filter(antigen %in% c("FHA", "OVA")) |>
  filter(visit %in% c(1:8)) |>
  ggplot() +
    aes(x= MFI_normalised, 
        y=antigen,
        col=infancy_vac) +
  xlim(c(0,20)) +
  geom_boxplot(show.legend = F) +
  facet_wrap(vars(visit), nrow=2) +
  theme_bw()
```

    Warning: Removed 45 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Lab19_files/figure-commonmark/unnamed-chunk-25-1.png)

``` r
igg |>
  filter(antigen %in% c("FIM2/3", "OVA")) |>
  filter(visit %in% c(1:8)) |>
  ggplot() +
    aes(x= MFI_normalised, 
        y=antigen,
        col=infancy_vac) +
  xlim(c(0,20)) +
  geom_boxplot(show.legend = F) +
  facet_wrap(vars(visit), nrow=2) +
  theme_bw()
```

    Warning: Removed 63 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Lab19_files/figure-commonmark/unnamed-chunk-26-1.png)

``` r
igg |>
  filter(antigen %in% c("DT", "OVA")) |>
  filter(visit %in% c(1:8)) |>
  ggplot() +
    aes(x= MFI_normalised, 
        y=antigen,
        col=infancy_vac) +
  xlim(c(0,20)) +
  geom_boxplot(show.legend = F) +
  facet_wrap(vars(visit), nrow=2) +
  theme_bw()
```

![](Lab19_files/figure-commonmark/unnamed-chunk-27-1.png)

``` r
igg |>
  filter(antigen %in% c("PRN", "OVA")) |>
  filter(visit %in% c(1:8)) |>
  ggplot() +
    aes(x= MFI_normalised, 
        y=antigen,
        col=infancy_vac) +
  xlim(c(0,20)) +
  geom_boxplot(show.legend = F) +
  facet_wrap(vars(visit), nrow=2) +
  theme_bw()
```

    Warning: Removed 7 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Lab19_files/figure-commonmark/unnamed-chunk-28-1.png)

``` r
igg |>
  filter(antigen %in% c("PT", "OVA")) |>
  filter(visit %in% c(1:8)) |>
  ggplot() +
    aes(x= MFI_normalised, 
        y=antigen,
        col=infancy_vac) +
  xlim(c(0,20)) +
  geom_boxplot(show.legend = F) +
  facet_wrap(vars(visit), nrow=2) +
  theme_bw()
```

    Warning: Removed 8 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Lab19_files/figure-commonmark/unnamed-chunk-29-1.png)

``` r
igg |>
  filter(antigen %in% c("TT", "OVA")) |>
  filter(visit %in% c(1:8)) |>
  ggplot() +
    aes(x= MFI_normalised, 
        y=antigen,
        col=infancy_vac) +
  xlim(c(0,20)) +
  geom_boxplot(show.legend = F) +
  facet_wrap(vars(visit), nrow=2) +
  theme_bw()
```

![](Lab19_files/figure-commonmark/unnamed-chunk-30-1.png)

> Q16. What do you notice about these two antigens time courses? What
> other antigens follow this trend of FIM2/3 and why?

Some antigen levels clearly rise over time and far exceed those of OVA
like FIM2/3. FIM2/3 antigen levels peak around visit 7!

Other antigens that follow the trend of FIM2/3 are: PT and PRN. They
also appear to peak at visit 5-7 and then decline. This trend appears
similar for both wP and aP subjects.

> Q17. Do you see any clear difference in aP vs. wP responses?

It’s a bit hard to tell, but there are times when wP antigen seems to be
a bit higher over time across all antigens! It’s unclear if this is
statistically significant. There are times when the level in aP vs wP
look comparable though!

``` r
abdata |> 
  filter(dataset == "2021_dataset") |> 
  filter(isotype == "IgG") |>
  filter(antigen == "PT") |>
  ggplot() +
    aes(x=planned_day_relative_to_boost,
        y=MFI_normalised,
        col=infancy_vac,
        group=subject_id) +
    geom_point() +
    geom_line() +
    geom_vline(xintercept=0, linetype="dashed") +
    geom_vline(xintercept=14, linetype="dashed") +
  labs(title="2021 dataset IgG PT",
       subtitle = "Dashed lines indicate day 0 (pre-boost) and 14 (apparent peak levels)")
```

![](Lab19_files/figure-commonmark/unnamed-chunk-31-1.png)

\##Obtaining CMI-PB RNASeq data

``` r
url <- "https://www.cmi-pb.org/api/v2/rnaseq?versioned_ensembl_gene_id=eq.ENSG00000211896.7"

rna <- read_json(url, simplifyVector = TRUE) 

#meta <- inner_join(specimen, subject)
ssrna <- inner_join(rna, meta)
```

    Joining with `by = join_by(specimen_id)`

> Q18. Make a plot of the time course of gene expression for IGHG1 gene
> (i.e. a plot of visit vs. tpm).

``` r
ggplot(ssrna) +
  aes(visit, tpm, group=subject_id) +
  geom_point() +
  geom_line(alpha=0.2)
```

![](Lab19_files/figure-commonmark/unnamed-chunk-33-1.png)

> Q19.Change your last plot to use x axis of
> planned_day_relative_to_boost and filter to include only days less
> than 100. What do you notice about the expression of this gene
> (i.e. when is it at it’s maximum level)?

``` r
ggplot(ssrna) +
  aes(planned_day_relative_to_boost, tpm, group=subject_id) +
  geom_point() +
  xlim(c(0,100)) +
  geom_line(alpha=0.2)
```

    Warning: Removed 58 rows containing missing values or values outside the scale range
    (`geom_point()`).

    Warning: Removed 58 rows containing missing values or values outside the scale range
    (`geom_line()`).

![](Lab19_files/figure-commonmark/unnamed-chunk-34-1.png)

> Q20. Does this pattern in time match the trend of antibody titer data?
> If not, why not? What peaks first gene expression or antibody levels?

No, this pattern in time does not match the trend of antibody titer
data. In this plot, tpm peaks around day 6 or 7, whereas in the previous
plot, we don’t see a peak until 13 days after. This shows us that gene
expression peaks first and then the antibody levels increase.
