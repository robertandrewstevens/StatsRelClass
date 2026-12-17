Module 2: Basic Statistics
================
Robert A. Stevens
2025-12-22

``` r
# import packages
library(tidyverse)
```

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ dplyr     1.1.4     ✔ readr     2.1.5
    ## ✔ forcats   1.0.0     ✔ stringr   1.5.1
    ## ✔ ggplot2   3.5.1     ✔ tibble    3.2.1
    ## ✔ lubridate 1.9.3     ✔ tidyr     1.3.1
    ## ✔ purrr     1.0.2     
    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ dplyr::filter() masks stats::filter()
    ## ✖ dplyr::lag()    masks stats::lag()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
# import data
samples_version_1 <- read_csv("samples_version_1.csv")
```

    ## Rows: 16 Columns: 10
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## dbl (10): Sample_1, Sample_2, Sample_3, Sample_4, Sample_5, Sample_6, Sample...
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
# import data
samples_version_2 <- read_csv("samples_version_2.csv")
```

    ## Rows: 160 Columns: 3
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## dbl (3): Sample, Number, Value
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
# import data
battery_life <- read_csv("battery_life.csv")
```

    ## Rows: 15 Columns: 2
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## dbl (2): Battery, Life
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

## Module Topics

- Drawing valid statistical conclusions

- Central limit theorem and sampling distribution of the mean

- Basic probability concepts

- Types of data and measurement scales

- Data collection methods

- Techniques for assuring data accuracy and integrity

- Descriptive statistics

- Probability distributions

## The Stat Family

![](The_Stat_Family.jpg)

“63% of all statistics are made up.” – Anon

![](population_and_sample.png)

- **Population** is the entire area of interest

- **Sample** is a subset of the population

- The key question to ask is: “How representative is this sample?”

When dealing with any data set, always ask, “What is the population and
what is the sample?”

And the more of the population we sample, the less uncertainty we have
in the results; or, conversely and more commonly, the less we sample of
the population, the more uncertainty we have in the results.

## Dewey Defeats Truman

![](Dewey_Defeats_Truman.jpg)

Anyone remember this (from your history class – not personally)?

## Random Subset

- There are all kinds of sampling approaches, for example:
  - Simple random sampling
  - Systematic random sampling
  - Split node random sampling
  - Stratified sampling

The key factor is defining the “frame” – the characteristic that defines
the population. In the “Dewey Defeats Truman” scenario, the frame was
the phone book, and in those days mainly wealthy Republicans had phones,
so they were over represented in the sample.

![](population_and_sample_2.png)

Like professionals in many other fields, statisticians like to call the
same things by different names and different things by the same name
(how many definitions are there for “force” or “power” or “is”?).

$`\mu`$ = Population Mean Parameter

$`\sigma`$ = Population Standard Deviation Parameter

X-bar = Sample Mean Statistic

s = Sample Standard Deviation Statistic

Population: “It’s all Greek to me”

## Example

Sample = 1000

Population = 280 million

Sampling happens every day.

If you are a couch potato, your whole life is affected by Nielsen
ratings, which are determined by a sample of TV viewers.

Statistical inference allows us to make statements about the population
using the sample data.

## Enumerative vs. Analytic Studies

Enumerative Sample - Now Population - Now

Analytic Sample - Now Population - Future

*Enumerative Studies answer questions about populations that consist of
a finite set of identifiable units. In the product reliability context,
these units may be in service in the field or they may be stored in
boxes in a warehouse. Typically, the statistical study is conducted by
selecting a random sample from the population, carefully evaluating the
units in the sample, and then making an inference about the population
at large.*

*Analytic Studies answer questions about processes that generate units
or other output over time. Again, in the reliability context, interest
might center on the life distribution of electric motors that will be
produced, in the future, by a particular production process.*

Source: Meeker and Escobar, *Statistical Methods for Reliability Data*,
p. 16

Most reliability studies are Analytic, and a lot can change from the
time the study was conducted to the time the population exists.

As Deming points out, it is possible, in an enumerative problem, to
reduce errors of sampling to any specified level. In contrast, in an
analytic problem, it is impossible to compute the risk of making a wrong
decision. This is one reason why control charts are preferred for
analytic studies, instead of hypothesis testing.

## Sample Data

``` r
time <- c(6, 2, 3, 3, 4, 5)
time
```

    ## [1] 6 2 3 3 4 5

Data from “3.8 Sample Statistics (Mean, Range, Standard Deviation, and
Median)” (p. 81-84)

Descriptive Statistics

First select Basic Statistics/Tables from the Statistics menu and use
the Descriptive statistics option.

Descriptive Statistics: Quick Tab

Click the “Variables” button and select the variable Time. Then click
the “Summary: Descriptive statistics” button

## Default = N, Mean, Min, Max, Std. Dev.

``` r
summary(time)
```

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ##   2.000   3.000   3.500   3.833   4.750   6.000

``` r
mean(time)
```

    ## [1] 3.833333

Mean = 3.83 (page 82)

``` r
sd(time)
```

    ## [1] 1.47196

Standard Deviation = 1.472 (page 83)

Descriptive Statistics: Advanced Tab

Select “Median” and “Variance” and click “Summary: Descriptive
statistics” or just “Summary”

``` r
var(time)
```

    ## [1] 2.166667

Variance = 2.167 (page 83)

``` r
median(time)
```

    ## [1] 3.5

Median = 3.5 (page 84)

Table 3.3 Ten Random Samplings from a Normal PDF Where $`\mu`$ = 6 and
$`\sigma`$ = 2

``` r
samples_version_1
```

    ## # A tibble: 16 × 10
    ##    Sample_1 Sample_2 Sample_3 Sample_4 Sample_5 Sample_6 Sample_7 Sample_8
    ##       <dbl>    <dbl>    <dbl>    <dbl>    <dbl>    <dbl>    <dbl>    <dbl>
    ##  1     2.99     7.88     9.8      6.86     4.55     4.87     5.31     7.17
    ##  2     6.29     6.72     4.04     4.76     5.19     8.03     7.73     5.04
    ##  3     2.65     5.88     4.82     6.14     8.75     9.14     8.9      4.64
    ##  4    10.1      7.65     5.07     3.24     4.52     5.71     6.9      2.42
    ##  5     5.31     7.76     2.18     8.55     3.18     6.8      4.64    10.4 
    ##  6     5.84     7.61     6.91     3.35     2.45     5.03     6.65     4.17
    ##  7     2.17     7.07     4.18     4.08     7.95     7.52     2.86     6.87
    ##  8     4.13     5.67     8.96     7.48     7.28     9.29     8.15     8.28
    ##  9     7.29     8.93     8.89     5.32     3.42     7.91     8.26     6.6 
    ## 10     5.2      4.94     7.09     3.82     7.43     5.96     6.31     4.46
    ## 11     5.8      7.17     7.09     5.79     5.8      6.98     8.64     7.08
    ## 12     5.39     2.33     3.9      4.45     6.45     6.94     1.67     6.97
    ## 13    10        3.62     5.68     5.19     7.72     7.77     7.49     4.06
    ## 14     9.29     7.16     7.18     5.57     3.53     7.12     6.14    10.0 
    ## 15     4.74     9.39     7.17     4.42     7.69     3.71     2.98     2.2 
    ## 16     5.19     7.98     2.36     7.74     5.98     9.91     7.11     5.18
    ## # ℹ 2 more variables: Sample_9 <dbl>, Sample_10 <dbl>

Here is a much bigger data set. There are two ways of analyzing it in
Statistica.

## Data in Statistica Format - Method 1

The first method is to keep the data in its original format. That is,
one column for each sample.

First select Basic Statistics/Tables from the Statistics menu and use
the Descriptive statistics option.

Select ALL variables (Sample 1, Sample 2 … Sample 10)

``` r
summary(samples_version_1)
```

    ##     Sample_1         Sample_2        Sample_3        Sample_4    
    ##  Min.   : 2.170   Min.   :2.330   Min.   :2.180   Min.   :3.240  
    ##  1st Qu.: 4.588   1st Qu.:5.827   1st Qu.:4.145   1st Qu.:4.335  
    ##  Median : 5.350   Median :7.165   Median :6.295   Median :5.255  
    ##  Mean   : 5.774   Mean   :6.735   Mean   :5.957   Mean   :5.423  
    ##  3rd Qu.: 6.540   3rd Qu.:7.790   3rd Qu.:7.173   3rd Qu.:6.320  
    ##  Max.   :10.110   Max.   :9.390   Max.   :9.800   Max.   :8.550  
    ##     Sample_5        Sample_6        Sample_7        Sample_8     
    ##  Min.   :2.450   Min.   :3.710   Min.   :1.670   Min.   : 2.200  
    ##  1st Qu.:4.272   1st Qu.:5.897   1st Qu.:5.143   1st Qu.: 4.388  
    ##  Median :5.890   Median :7.050   Median :6.775   Median : 5.890  
    ##  Mean   :5.743   Mean   :7.043   Mean   :6.234   Mean   : 5.969  
    ##  3rd Qu.:7.495   3rd Qu.:7.940   3rd Qu.:7.835   3rd Qu.: 7.103  
    ##  Max.   :8.750   Max.   :9.910   Max.   :8.900   Max.   :10.360  
    ##     Sample_9       Sample_10    
    ##  Min.   :2.540   Min.   :2.420  
    ##  1st Qu.:5.268   1st Qu.:4.758  
    ##  Median :5.755   Median :6.010  
    ##  Mean   :5.877   Mean   :6.296  
    ##  3rd Qu.:6.442   3rd Qu.:7.747  
    ##  Max.   :8.950   Max.   :9.920

``` r
rbind(samples_version_1, colSums(samples_version_1), colMeans(samples_version_1))
```

    ## # A tibble: 18 × 10
    ##    Sample_1 Sample_2 Sample_3 Sample_4 Sample_5 Sample_6 Sample_7 Sample_8
    ##       <dbl>    <dbl>    <dbl>    <dbl>    <dbl>    <dbl>    <dbl>    <dbl>
    ##  1     2.99     7.88     9.8      6.86     4.55     4.87     5.31     7.17
    ##  2     6.29     6.72     4.04     4.76     5.19     8.03     7.73     5.04
    ##  3     2.65     5.88     4.82     6.14     8.75     9.14     8.9      4.64
    ##  4    10.1      7.65     5.07     3.24     4.52     5.71     6.9      2.42
    ##  5     5.31     7.76     2.18     8.55     3.18     6.8      4.64    10.4 
    ##  6     5.84     7.61     6.91     3.35     2.45     5.03     6.65     4.17
    ##  7     2.17     7.07     4.18     4.08     7.95     7.52     2.86     6.87
    ##  8     4.13     5.67     8.96     7.48     7.28     9.29     8.15     8.28
    ##  9     7.29     8.93     8.89     5.32     3.42     7.91     8.26     6.6 
    ## 10     5.2      4.94     7.09     3.82     7.43     5.96     6.31     4.46
    ## 11     5.8      7.17     7.09     5.79     5.8      6.98     8.64     7.08
    ## 12     5.39     2.33     3.9      4.45     6.45     6.94     1.67     6.97
    ## 13    10        3.62     5.68     5.19     7.72     7.77     7.49     4.06
    ## 14     9.29     7.16     7.18     5.57     3.53     7.12     6.14    10.0 
    ## 15     4.74     9.39     7.17     4.42     7.69     3.71     2.98     2.2 
    ## 16     5.19     7.98     2.36     7.74     5.98     9.91     7.11     5.18
    ## 17    92.4    108.      95.3     86.8     91.9    113.      99.7     95.5 
    ## 18     5.77     6.74     5.96     5.42     5.74     7.04     6.23     5.97
    ## # ℹ 2 more variables: Sample_9 <dbl>, Sample_10 <dbl>

By default, the sub-sample size, mean, minimum, maximum and standard
deviation are calculated for each sample.

## Data in Statistica Format - Method 2

``` r
samples_version_2
```

    ## # A tibble: 160 × 3
    ##    Sample Number Value
    ##     <dbl>  <dbl> <dbl>
    ##  1      1      1  2.99
    ##  2      1      2  6.29
    ##  3      1      3  2.65
    ##  4      1      4 10.1 
    ##  5      1      5  5.31
    ##  6      1      6  5.84
    ##  7      1      7  2.17
    ##  8      1      8  4.13
    ##  9      1      9  7.29
    ## 10      1     10  5.2 
    ## # ℹ 150 more rows

Only the first 10 of 160 values are shown

The second method requires reformatting the data so that on column
identifies the sample and another contains the value of the
measurements. A third column is shown to identify where the data came
from for traceability, but it is not used in the analysis.

First select Basic Statistics/Tables from the Statistics menu and use
the Breakdown & one-way ANOVA option.

Now you need to specify two variables:

Dependent variable = the measurement values

Grouping variable = the sample ID

Click “Summary: Table of statistics”

``` r
samples_version_2 %>%
  group_by(Sample) %>%
  summarize(
    Mean = mean(Value),
    N = n(),
    StdDev = sd(Value)
)
```

    ## # A tibble: 10 × 4
    ##    Sample  Mean     N StdDev
    ##     <dbl> <dbl> <int>  <dbl>
    ##  1      1  5.77    16   2.41
    ##  2      2  6.74    16   1.86
    ##  3      3  5.96    16   2.30
    ##  4      4  5.42    16   1.59
    ##  5      5  5.74    16   1.97
    ##  6      6  7.04    16   1.69
    ##  7      7  6.23    16   2.19
    ##  8      8  5.97    16   2.38
    ##  9      9  5.88    16   1.42
    ## 10     10  6.30    16   2.14

By default, the sub-sample size, mean, and standard deviation are
calculated for each sample.

## Variable versus Attribute Data

Variable Data

Attribute Data

Variable data is often described as *quantitative* data. It is
information rich. That is, you learn a lot from relatively few samples
of the population, say 30. Unfortunately, this type of data often
requires expensive gages to obtain measurements and time to take the
measurements.

Attribute data is often described a *qualitative* data. It is
information poor. That is, you need a very large number of samples of
the population, say more than 100, to learn anything. This type of data
is common because the measurements are cheap and fast to obtain.

The challenge is to change from attribute data measurements to variable
data measurements. This is often a Measure problem is Six Sigma.

## Levels of Measurement

1.  Nominal: Nominal data have no order and thus only gives names or
    labels to various categories

2.  Ordinal: Ordinal data have order, but the interval between
    measurements is not meaningful

3.  Interval: Interval data have meaningful intervals between
    measurements, but there is no true starting point (zero)

4.  Ratio: Ratio data have the highest level of measurement

    - Ratios between measurements as well as intervals are meaningful
      because there is a starting point (zero)

*The experimental (scientific) method depends on physically measuring
things. The concept of measurement has been developed in conjunction
with the concepts of numbers and units of measurement. Statisticians
categorize measurements according to levels. Each level corresponds to
how this measurement can be treated mathematically. Nominal comes from
the Latin root nomen meaning name. Nomenclature, nominative, and nominee
are related words. Gender is nominal. (Gender is something you are born
with, whereas sex is something you should get a license for.)*

*Example 1 – Colors: To most people, the colors: black, brown, red,
orange, yellow, green, blue, violet, gray, and white are just names of
colors. To an electronics student familiar with color-coded resistors,
this data is in ascending order and thus represents at least ordinal
data. To a physicist, the colors: red, orange, yellow, green, blue, and
violet correspond to specific wavelengths of light and would be an
example of ratio data.*

*Example 2 – Temperatures: What level of measurement a temperature is
depends on which temperature scale is used. Specific values:*

| °C    | °F  | K      | °R     |
|:------|:----|:-------|:-------|
| 0.0   | 32  | 273.15 | 491.69 |
| 100.0 | 212 | 373.15 | 671.67 |
| -17.8 | 0   | 255.40 | 459.67 |

*where C refers to Celsius (or Centigrade before 1948); F refers to
Fahrenheit; K refers to Kelvin; R refers to Rankine. Only Kelvin and
Rankine have zeroes (starting point) and ratios can be found. Celsius
and Fahrenheit are interval data; certainly order is important and
intervals are meaningful. However, a 180° dashboard is not twice as hot
as the 90° outside temperature (Fahrenheit assumed)! Rankine has the
same size degree as Fahrenheit but is rarely used.*

*Although ordinal data should not be used for calculations, it is not
uncommon to find averages formed from data collected which represented
Strongly Disagree,…, Strongly Agree! Also, averages of nominal data (zip
codes, social security numbers) are rather meaningless!*

<http://www.andrews.edu/~calkins/math/webtexts/stat01.htm#LEVELS>

## Choice of Statistical Techniques

“As mentioned earlier, the choice of a statistical technique is a
complex issue, which should not be reduced to a cookbook approach. With
this caveat, we have suggested appropriate techniques for different data
analysis situations in Tables 1 and 2. They are meant to be a framework,
and are intended as general guidelines. They should not be applied
rigidly in all situations. It would be desirable to try more than one
way of analyzing the data, whenever possible.”

<http://www.unesco.org/webworld/idams/advguide/Chapt1_5.htm>

Note that I have bolded a few techniques. These are one that we will be
working with later. You should be aware of the types of data you should
analyze with these techniques as well as the types of data you should
not analyze. If you have the other types of data, try the other
techniques.

## Pop Quiz

Classify the following: cause, part number, number of claims, Machine
Use Periods (MUPs), Failures Per Machine (FPM), Cost Per Machine (CPM)

| Type      | Nominal | Ordinal | Interval | Ratio |
|:----------|:--------|:--------|:---------|:------|
| Attribute |         |         |          |       |
| Variable  |         |         |          |       |

Attribute data: Any data measurements that are not quantified on an
infinitely divisible numeric scale. Includes items like counts,
proportions, ratios, or percentage of a characteristics, (i.e. sex, loan
forms, department attendance, etc.) that have measurements like pass or
fail, leak or no leak, small, medium, or large, go or no go tests. Can
also be and is referred to as attribute data. The opposite of variable
data. Variable data type have real numbers in the measurement like 2.34,
2.55, etc. (i.e., data that can be measured on a continuous scale).

Source:
<http://www.sixsigmaspc.com/dictionary/discreteattributedata.html>

Variable data: Any data measurements that are quantified on an
infinitely divisible numeric scale. Includes items like lengths,
diameters, temperatures, electrical measurements, or hours, (i.e. blue
print specifications, electrical specifications, etc.) that have
measurements like 2.34, 2.55, etc. The opposite of Discrete or Attribute
data. These data types measure items like pass or fail, leak or no leak,
small, medium, or large, go or no go tests.

Source: <http://www.sixsigmaspc.com/dictionary/variabledata.html>

Attribute Data: Attribute data is the lowest level of data. It is purely
binary in nature. Good or Bad, Yes or No. No analysis can be performed
on attribute data. Attribute data must be converted to a form of
Variable data, called discrete data, in order to be counted or useful.
It is commonly misnamed discrete data.

Source: <http://www.isixsigma.com/dictionary/Attribute_Data-95.htm>

## Distributions

There are many distributions that are useful for modeling data. Above
are the ones available in Crystal Ball. We will only cover the most
popular: Normal, Binomial and Poisson.

Note: the continuous distributions, often used for Variables data, are
represented with solid Probability Density Functions (PDFs); and the
discrete distributions, often used for Attribute data, are represented
with vertical bars.

## Normal Description

The normal distribution describes many natural phenomena such as IQs,
people’s heights, the inflation rate, or errors in measurements. It is a
continuous probability distribution.

The parameters for the normal distribution are mean and standard
deviation.

There are three conditions underlying the normal distribution:

1.  Some value of the unknown variable is the most likely (the mean of
    the distribution)

2.  The unknown variable could as likely be above or below the mean
    (symmetrical about the mean)

3.  The unknown variable is more likely to be close to the mean than far
    away

    - Of the values of a normal distribution, approximately 68% are
      within one standard deviation of the mean

In Statistica, use the Probability Distribution Calculator at the bottom
of the Statistics Menu.

Compare to Figure 7.1 Normal PDF and Figure 7.2 Normal CDF.

## Z-Transform

Compare to 7.3 Example 7.1 Normal Distributions

The Z-Transform transforms any Normal distribution to a Standard Normal
Distribution, that is, one with mean 0 and standard deviation of 1.

## Binomial Description:

The binomial distribution describes the number of successes in a fixed
number of trials, such as the number of heads in 10 flips of a coin or
the number of defective parts among 50 items. It is a discrete
probability distribution.

The parameters for the binomial distribution are probability and trials.

There are three conditions underlying the binomial distribution:

1.  For each trial, there are two possible outcomes, success or failure

2.  The trials are independent

    - What happens in the first trial does not affect the second trial,
      and so on

3.  The probability of success remains the same from trial to trial

Compare to Figure 7.4 Binomial PDF

Compare to Figure 7.5 Binomial CDF

Poisson Description:

The Poisson distribution describes the number of times an event occurs
in a given interval, such as the number of telephone calls per minute or
the number of errors per page in a document. It is a discrete
probability distribution.

The parameter for the Poisson distribution is rate.

There are three conditions underlying the Poisson distribution:

1.  The number of possible occurrences in any unit of measurement is not
    limited to a fixed number

2.  The occurrences are independent

    - The number of occurrences in one unit of measurement does not
      affect the number of occurrences in other units

3.  The average number of occurrences must remain the same from unit to
    unit

Compare to Figure 7.6 Poisson PDF

Compare to Figure 7.7 Poisson CDF

Compare to Figure 7.14 Chi-square PDF for various degrees of freedom

The key results are the values of the different Chi-square distributions
that capture 90% of the area under the curve:

- df = 2, Chi^2 = 4.61

- df = 10, Chi^2 = 15.99

- df = 20, Chi^2 = 28.41

- df = 50, Chi^2 = 63.17

We will use these in hypothesis tests that involve the Chi-square
distribution.

Compare to Figure 7.15 t PDF for various degrees of freedom

The key results are the values of the different t distributions that
capture 90% of the area under the curve:

- df = 1, t = 3.08

- df = 5, t = 1.48

- df = 20, t = 1.33

- df = 50, t = 1.30

We will use these in hypothesis tests that involve the t distribution.

Compare to Figure 7.14 F PDF for various degrees of freedom

The key results are the values of the different F distributions that
capture 90% of the area under the curve:

- df1 & df2 = 2, F = 9.00

- df1 & df2 = 10, F = 2.32

- df1 & df2 = 20, F = 1.79

- df1 & df2 = 40, F = 1.51

We will use these in hypothesis tests that involve the F distribution.

## Central Limit Theorem

D = Any Distribution

N = Normal Distribution

In random sampling from a arbitrary population with mean  and standard
deviation , the distribution of X-bar when n is large is approximately
normal, with mean  and standard deviation /sqrt(n).

Because of this, you will see “sqrt(n)” appear many times in this class.

Note: the word “central” does not imply convergence to an average value;
it means that it is central to the field of statistics.

## Sampling Distribution

It is unlikely that we would get a sample mean of 2.5, if in fact the
population mean was 3.4.

Therefore, we reject the hypothesis that  = 3.4.

“Unlikely?” - How unlikely are the results? This is the significance
level ().

## Monte Carlo Simulation

Random Variables

Simulation Program

Response Distribution

*The Central Limit Theorem in action!*

**Abstract**

Tolerance Design is the science of predicting the variation in system
performance caused by variations in component values or the environment.
This article shows how Monte Carlo simulation can be applied to predict
and improve the quality of a system before even one prototype has been
built. Using these methods allows new products to be developed rapidly
and introduced with fewer unexpected problems. The case study in this
article is a simple analog circuit. The analytical methods and
optimization process may be successfully applied to any engineering
problem where a transfer function can be derived.

## Practical Application

Measurement System Criteria

| % Error  | R^2         | Rating       |
|:---------|:------------|:-------------|
| 0 - 10   | 0.90 - 1.00 | Excellent    |
| 11 - 20  | 0.80 - 0.89 | Adequate     |
| 21 - 30  | 0.70 - 0.79 | Marginal     |
| 30 - 100 | 0.00 - 0.69 | Unacceptable |

MS = Measurement System

We usually rely on 1 reading from a measurement system to estimate our
input or output variable values.

An easy way to reduce measurement system error is to average 2 or more
readings.

## Normal Distribution

Most widely used distribution in Statistics, because it fits data for
many natural phenomenon: physical, mechanical, electrical, chemical,
etc. It also inspired the title of the controversial – and fatally
flawed – book The Bell Curve.

Here are just a few applications:

- Capacity variation of electrical condensers

- Tensile strength of aluminum alloy sheet

- Monthly temperature variation

- Penetration depth of steel specimens

- Rivet-head diameters

- Electrical power consumption in a given area

- Electrical resistance

- Gas molecules velocities

- Wear

- Noise generator output voltage

- Wind velocity

- Hardness

- Chamber pressure from firing ammunition

## Probability Density Function (PDF)

$`\mu`$ = Mean

$`\sigma`$ = Standard Deviation

The normal distribution is defined by its Probability Density Function
(PDF). Think of this as the probability of a variable being equal to a
specific value. It is actually more complicated than that, but do not
worry about it.

**Warnings:**

- Symmetric

- - \< Values \< +

Here are 3 Normal distributions with the same mean (10), but different
standard deviations (1, 2 and 3).

If you were producing a part that had a target value of 10, which
distribution would you rather have?

For this distribution, if you wanted to outsource it and had to give
tolerances to a supplier, where would you set them?

## The Normal Distribution

                                      THE
                                     NORMAL
                                 LAW OF ERROR
                               STANDS OUT IN THE
                             EXPERIENCE OF MANKIND
                            AS ONE OF THE BROADEST
                          GENERALIZATIONS OF NATURAL
                        PHILOSOPHY  IT SERVES AS THE
                       GUIDING INSTRUMENT IN RESEARCHES
                    IN THE PHYSICAL AND SOCIAL SCIENCES AND
                   IN MEDICINE AGRICULTURE AND ENGINEERING 
             IT IS AN INDISPENSABLE TOOL FOR THE ANALYSIS AND THE          
    INTERPRETATION OF THE BASIC DATA OBTAINED BY OBSERVATION AND EXPERIMENT

by W.J. Youden \[Amstat News, p. 44\]

The Normal distribution is useful for modeling many naturally occurring
quantities.

- 3 conditions:
  - Most likely value
  - Symmetrical
  - More likely near mean than far
- Examples:
  - Portfolio returns
  - Process performance

## Estimation of Parameters

When estimating parameters on any kind, you might hear about “MLEs” or
“Maximum Likelihood Estimates”. These represent the combination of
parameter estimates that maximize the likelihood function. For the
normal distribution, there are 2 parameter estimates – Mean and StDev –
so the likelihood function can be represented as a surface that looks
like a mountain. And the combination of Mean and StDev that maximizes
the likelihood function is the peak of that mountain.

## Measures of Central Tendency

``` r
battery_life
```

    ## # A tibble: 15 × 2
    ##    Battery  Life
    ##      <dbl> <dbl>
    ##  1       1   1.6
    ##  2       2   2.2
    ##  3       3   2.5
    ##  4       4   3.1
    ##  5       5   3.1
    ##  6       6   3.2
    ##  7       7   3.3
    ##  8       8   3.4
    ##  9       9   3.4
    ## 10      10   3.5
    ## 11      11   3.7
    ## 12      12   3.8
    ## 13      13   4.1
    ## 14      14   4.3
    ## 15      15   4.7

Sample of 15 of the 40 battery life data values.

``` r
life_sum <- sum(battery_life$Life)
life_sum
```

    ## [1] 49.9

``` r
life_n <- length(battery_life$Life)
life_n
```

    ## [1] 15

``` r
life_mean <- life_sum / life_n
life_mean
```

    ## [1] 3.326667

``` r
mean(battery_life$Life)
```

    ## [1] 3.326667

- Mean (a.k.a. Average): (Sum of Observations) / (Number of
  Observations)
  - = 3.33

``` r
median(battery_life$Life)
```

    ## [1] 3.4

- Median: Middle number = 50th Percentile
  - If even number of observations, take average of two middle values
  - = 3.40

``` r
get_mode <- function(x) {
  ux <- unique(x)
  ux[which.max(tabulate(match(x, ux)))]
}

get_mode(battery_life$Life)
```

    ## [1] 3.1

- Mode: Most common value
  - If a tie occurs, Excel picks the lowest; Statistica does not report
    anything
  - = 3.10

## Measures of Variability

``` r
battery_life$x_mean = battery_life$Life - life_mean
battery_life$x_mean2 = battery_life$x_mean^2
battery_life
```

    ## # A tibble: 15 × 4
    ##    Battery  Life  x_mean  x_mean2
    ##      <dbl> <dbl>   <dbl>    <dbl>
    ##  1       1   1.6 -1.73   2.98    
    ##  2       2   2.2 -1.13   1.27    
    ##  3       3   2.5 -0.827  0.683   
    ##  4       4   3.1 -0.227  0.0514  
    ##  5       5   3.1 -0.227  0.0514  
    ##  6       6   3.2 -0.127  0.0160  
    ##  7       7   3.3 -0.0267 0.000711
    ##  8       8   3.4  0.0733 0.00538 
    ##  9       9   3.4  0.0733 0.00538 
    ## 10      10   3.5  0.173  0.0300  
    ## 11      11   3.7  0.373  0.139   
    ## 12      12   3.8  0.473  0.224   
    ## 13      13   4.1  0.773  0.598   
    ## 14      14   4.3  0.973  0.947   
    ## 15      15   4.7  1.37   1.89

The same sample of 15 of the 40 battery life data values.

``` r
x_mean2_sum <- sum(battery_life$x_mean2)
x_mean2_sum
```

    ## [1] 8.889333

``` r
x_mean2_sum / (life_n - 1)
```

    ## [1] 0.6349524

``` r
life_var <- var(battery_life$Life)
life_var
```

    ## [1] 0.6349524

- Variance: sum\[(Value - Mean)^2\]/(n - 1)
  - = 0.63

``` r
sqrt(life_var)
```

    ## [1] 0.796839

``` r
sd(battery_life$Life)
```

    ## [1] 0.796839

- Standard Deviation: Square Root of Variance
  - = 0.80

``` r
min(battery_life$Life)
```

    ## [1] 1.6

``` r
max(battery_life$Life)
```

    ## [1] 4.7

``` r
life_range <- range(battery_life$Life)
life_range
```

    ## [1] 1.6 4.7

``` r
life_range[2] - life_range[1]
```

    ## [1] 3.1

- Range: Maximum Value - Minimum Value
  - = 3.10

**Why do we use Standard Deviation instead of Variance? Units!**

Statistica Analysis

Statistics \> Basic Statistics/Tables \> Descriptive Statistics

## Statistica Results

- Mean = 3.33

- Median = 3.40

- Mode = “Multiple” and “Frequency of Mode” is blank, because there are
  two values (3.1 and 3.4) that occur twice in the sample.

- Variance = 0.63

- Std. Dev. = 0.80

- Range = 3.10

## Example: Battery Life Data

- 40 observations of battery lives (years)
  - Mean $`\mu`$ = 3.4 years
  - Standard Deviation $`\sigma`$ = 0.7 years

Probability Density Function Plot for mean = 3.4 years and standard
deviation = 0.7 years.

## Cumulative Distribution Function (CDF)

For a continuous random variable, the probability that it is exactly
equal to a specific value is infinitesimal.

It is easier to find the probability that it is less than or equal to a
specific value.

CDF = Probability that a random variable (X) is less than or equal to a
specific value (x), i.e., the area under the PDF curve to the left of
the value.

Here is the CDF plot for the battery life data distribution.

The value of the integral from 0 to X is plotted for all values of X in
the range from 1 to 6 – well almost.

## Normal PDF and CDF

The main point is that sometimes it is difficult to work with the PDF,
so we work with the CDF.

Also, there are times we want to know the values from the CDF to answer
questions, so you should know its relationship to the PDF.

## Example

- For the Battery Life data:

  - Mean $`\mu`$ = 3.4
  - Standard Deviation $`\sigma`$ = 0.7

- The warranty period is 3 years, i.e., x = 3

- Estimate of the proportion of batteries failing during the warranty
  period

  - P(X \< 3) = ?

## Z-Transform

But we do not know calculus! What do we do now? Z-Transform.

General form: Z = (X - )/

This transform produces a value from a normal distribution with $`\mu`$
= 0 and $`\sigma`$ = 1.

The value indicates how far the number is from the mean in units of
standard deviations.

For example, if Z = 2, that would say that the number in question is 2
standard deviations away from the mean.

By using this method, we can calculate the CDF based on  and 

The task is to determine the area under the normal PDF curve that is to
the left of 3.

Do this by calculating Z-Transform:

Z = (x - )/ = (3.0 - 3.4) / 0.7 = -0.571

Can now calculate the area below 3 using the standard normal CDF.

This is the plot of the Standard Normal Cumulative Distribution
Function, i.e., N(0, 1).

The values are what you find in most, maybe all, statistics textbooks.

Variation is everywhere, even in statistics textbooks; they often report
different values for the Standard Normal CDF.

This can be a cause of confusion for statistics students and also a
cause for mistakes when doing homework or tests – yet another reason not
to like statistics.

## Z-Transform

Where do we get the probabilities? I recommend Statistica’s Probability
Distribution Calculator:

Statistics \> Probability Calculator \> Distributions Distribution = “Z
(Normal)” X: -0.517 (not to be confused with the “X” in formula; enter
the value for “Z” in the menu’s field labeled “X”) mean: 0 st.dev.: 1

Click “Compute”

Returning to the battery life example, the fraction failing less than or
equal to 3 years can be determined by using the following:

P(X \< 3) = P(Z \< -0.571) = 0.284

You do not need to use the Standard Normal distribution ( = 0,  = 1);
you can use the battery life data distribution directly ( = 3.4,  =
0.7). You should be familiar with the Standard from of the Normal
distribution, however, because it is used in many other places in this
class.
