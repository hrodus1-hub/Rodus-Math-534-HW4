Rodus MATH 534 HW4
================
Harry Rodus
2025-09-28

- [Q2: How many rows are available in the Measurements table of the
  Smith College Wideband Auditory Immittance
  database?](#q2-how-many-rows-are-available-in-the-measurements-table-of-the-smith-college-wideband-auditory-immittance-database)
- [\[1\] “tbl_MySQLConnection” “tbl_dbi”
  “tbl_sql”](#1-tbl_mysqlconnection-tbl_dbi-tbl_sql)
- [\[4\] “tbl_lazy” “tbl”](#4-tbl_lazy-tbl)
  - [Q3: Identify what years of data are available in the flights table
    of the airlines
    database.](#q3-identify-what-years-of-data-are-available-in-the-flights-table-of-the-airlines-database)
  - [Q4.1: How many domestic flights flew into Dallas-Fort Worth (DFW)
    on May 14,
    2015?](#q41-how-many-domestic-flights-flew-into-dallas-fort-worth-dfw-on-may-14-2015)
- [737](#737)
  - [Q4.2: Of all the destinations from Chicago O’Hare (ORD), which were
    the most common in
    2015?](#q42-of-all-the-destinations-from-chicago-ohare-ord-which-were-the-most-common-in-2015)
- [LGA was the most common at 10,492 flights, with LAX at 8720 and DFW
  at 8384 following
  after.](#lga-was-the-most-common-at-10492-flights-with-lax-at-8720-and-dfw-at-8384-following-after)
  - [Q4.3: Which airport had the highest average arrival delay time in
    2015?](#q43-which-airport-had-the-highest-average-arrival-delay-time-in-2015)
- [STC has the highest average arrival delay time at 21.622
  minutes.](#stc-has-the-highest-average-arrival-delay-time-at-21622-minutes)
  - [Q4.4: How many domestic flights came into or flew out of Bradley
    Airport (BDL) in
    2015?](#q44-how-many-domestic-flights-came-into-or-flew-out-of-bradley-airport-bdl-in-2015)
- [41,025 domestic flights came into or flew out of BDL in
  2015.](#41025-domestic-flights-came-into-or-flew-out-of-bdl-in-2015)
  - [Q4.5: List the airline and flight number for all flights between
    LAX and JFK on September 26th,
    2015.](#q45-list-the-airline-and-flight-number-for-all-flights-between-lax-and-jfk-on-september-26th-2015)
  - [6: The following open-ended question may require more than one
    query and a thoughtful response. Based on data from 2013 only, and
    assuming that transportation to the airport is not an issue, would
    you rather fly out of JFK, LaGuardia (LGA), or Newark (EWR)? Why or
    why not? Use the dbConnect_scidb function to connect to the airlines
    database.](#6-the-following-open-ended-question-may-require-more-than-one-query-and-a-thoughtful-response-based-on-data-from-2013-only-and-assuming-that-transportation-to-the-airport-is-not-an-issue-would-you-rather-fly-out-of-jfk-laguardia-lga-or-newark-ewr-why-or-why-not-use-the-dbconnect_scidb-function-to-connect-to-the-airlines-database)
- [I would likely fly out of JFK over LGA or EWR since based on the
  above query, JFK has the lowest amount of flight count at 108,151
  compared to EWR’s 111,486 and LGA’s 108,151 flights. While not the
  largest difference, I feel like choosing the airline with the lowest
  amount of flights will be better to fly out of without any potential
  delays.](#i-would-likely-fly-out-of-jfk-over-lga-or-ewr-since-based-on-the-above-query-jfk-has-the-lowest-amount-of-flight-count-at-108151-compared-to-ewrs-111486-and-lgas-108151-flights-while-not-the-largest-difference-i-feel-like-choosing-the-airline-with-the-lowest-amount-of-flights-will-be-better-to-fly-out-of-without-any-potential-delays)

``` r
install.packages("dplyr", repos = "http://cran.us.r-project.org")
```

    ## Installing package into 'C:/Users/Neku/AppData/Local/R/win-library/4.5'
    ## (as 'lib' is unspecified)

    ## package 'dplyr' successfully unpacked and MD5 sums checked

    ## Warning: cannot remove prior installation of package 'dplyr'

    ## Warning in file.copy(savedcopy, lib, recursive = TRUE): problem copying
    ## C:\Users\Neku\AppData\Local\R\win-library\4.5\00LOCK\dplyr\libs\x64\dplyr.dll
    ## to C:\Users\Neku\AppData\Local\R\win-library\4.5\dplyr\libs\x64\dplyr.dll:
    ## Permission denied

    ## Warning: restored 'dplyr'

    ## 
    ## The downloaded binary packages are in
    ##  C:\Users\Neku\AppData\Local\Temp\RtmpEd7sIC\downloaded_packages

``` r
install.packages("gtsummary", repos = "http://cran.us.r-project.org")
```

    ## Installing package into 'C:/Users/Neku/AppData/Local/R/win-library/4.5'
    ## (as 'lib' is unspecified)

    ## package 'gtsummary' successfully unpacked and MD5 sums checked
    ## 
    ## The downloaded binary packages are in
    ##  C:\Users\Neku\AppData\Local\Temp\RtmpEd7sIC\downloaded_packages

``` r
install.packages("dbplyr", repos = "http://cran.us.r-project.org")
```

    ## Installing package into 'C:/Users/Neku/AppData/Local/R/win-library/4.5'
    ## (as 'lib' is unspecified)

    ## package 'dbplyr' successfully unpacked and MD5 sums checked
    ## 
    ## The downloaded binary packages are in
    ##  C:\Users\Neku\AppData\Local\Temp\RtmpEd7sIC\downloaded_packages

``` r
library(dplyr)
```

    ## 
    ## Attaching package: 'dplyr'

    ## The following objects are masked from 'package:stats':
    ## 
    ##     filter, lag

    ## The following objects are masked from 'package:base':
    ## 
    ##     intersect, setdiff, setequal, union

``` r
library(gtsummary)
library(dbplyr)
```

    ## 
    ## Attaching package: 'dbplyr'

    ## The following objects are masked from 'package:dplyr':
    ## 
    ##     ident, sql

## Q2: How many rows are available in the Measurements table of the Smith College Wideband Auditory Immittance database?

``` r
install.packages('RMariaDB', repos = "http://cran.us.r-project.org")
```

    ## Installing package into 'C:/Users/Neku/AppData/Local/R/win-library/4.5'
    ## (as 'lib' is unspecified)

    ## package 'RMariaDB' successfully unpacked and MD5 sums checked

    ## Warning: cannot remove prior installation of package 'RMariaDB'

    ## Warning in file.copy(savedcopy, lib, recursive = TRUE): problem copying
    ## C:\Users\Neku\AppData\Local\R\win-library\4.5\00LOCK\RMariaDB\libs\x64\RMariaDB.dll
    ## to
    ## C:\Users\Neku\AppData\Local\R\win-library\4.5\RMariaDB\libs\x64\RMariaDB.dll:
    ## Permission denied

    ## Warning: restored 'RMariaDB'

    ## 
    ## The downloaded binary packages are in
    ##  C:\Users\Neku\AppData\Local\Temp\RtmpEd7sIC\downloaded_packages

``` r
library(RMariaDB)
con <- dbConnect(
  MariaDB(), host = "scidb.smith.edu",
  user = "waiuser", password = "smith_waiDB", 
  dbname = "wai"
)
class(dbGetQuery(con, "SHOW TABLES"))
```

    ## [1] "data.frame"

``` r
Measurements <- tbl(con, "Measurements")
class(Measurements)
```

    ## [1] "tbl_MySQLConnection" "tbl_dbi"             "tbl_sql"            
    ## [4] "tbl_lazy"            "tbl"

# \[1\] “tbl_MySQLConnection” “tbl_dbi” “tbl_sql”

# \[4\] “tbl_lazy” “tbl”

## Q3: Identify what years of data are available in the flights table of the airlines database.

``` r
install.packages("tidyverse", repos = "http://cran.us.r-project.org")
```

    ## Installing package into 'C:/Users/Neku/AppData/Local/R/win-library/4.5'
    ## (as 'lib' is unspecified)

    ## package 'tidyverse' successfully unpacked and MD5 sums checked
    ## 
    ## The downloaded binary packages are in
    ##  C:\Users\Neku\AppData\Local\Temp\RtmpEd7sIC\downloaded_packages

``` r
install.packages("mdsr", repos = "http://cran.us.r-project.org")
```

    ## Installing package into 'C:/Users/Neku/AppData/Local/R/win-library/4.5'
    ## (as 'lib' is unspecified)

    ## package 'mdsr' successfully unpacked and MD5 sums checked
    ## 
    ## The downloaded binary packages are in
    ##  C:\Users\Neku\AppData\Local\Temp\RtmpEd7sIC\downloaded_packages

``` r
library(tidyverse)
```

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ forcats   1.0.1     ✔ readr     2.1.5
    ## ✔ ggplot2   4.0.0     ✔ stringr   1.5.2
    ## ✔ lubridate 1.9.4     ✔ tibble    3.3.0
    ## ✔ purrr     1.1.0     ✔ tidyr     1.3.1

    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ dplyr::filter() masks stats::filter()
    ## ✖ dbplyr::ident() masks dplyr::ident()
    ## ✖ dplyr::lag()    masks stats::lag()
    ## ✖ dbplyr::sql()   masks dplyr::sql()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
library(mdsr)
library(RMariaDB)
con <- dbConnect_scidb("airlines")
```

## Q4.1: How many domestic flights flew into Dallas-Fort Worth (DFW) on May 14, 2015?

``` r
con <- dbConnect_scidb("airlines")
sql_query <- "
SELECT COUNT(*)
FROM flights
WHERE dest = 'DFW'
  AND year = 2015
  AND month = 5
  AND day = 14
"
dbGetQuery(con, sql_query)
```

    ##   COUNT(*)
    ## 1      737

# 737

## Q4.2: Of all the destinations from Chicago O’Hare (ORD), which were the most common in 2015?

``` r
con <- dbConnect_scidb("airlines")
sql_query <- "
SELECT dest, COUNT(*) AS flight_count
FROM flights
WHERE origin = 'ORD'
  AND year = 2015
GROUP BY dest
ORDER BY flight_count DESC
LIMIT 10;
"
dbGetQuery(con, sql_query)
```

    ##    dest flight_count
    ## 1   LGA        10492
    ## 2   LAX         8720
    ## 3   DFW         8384
    ## 4   SFO         8156
    ## 5   BOS         7240
    ## 6   ATL         7104
    ## 7   MSP         6955
    ## 8   DCA         6495
    ## 9   DEN         6120
    ## 10  MKE         5274

# LGA was the most common at 10,492 flights, with LAX at 8720 and DFW at 8384 following after.

## Q4.3: Which airport had the highest average arrival delay time in 2015?

``` r
con <- dbConnect_scidb("airlines")
sql_query <- "
SELECT dest, AVG(arr_delay) AS AverageArrivalDelay
FROM flights
WHERE Year = 2015
GROUP BY dest
ORDER BY AverageArrivalDelay DESC
LIMIT 1;
"
dbGetQuery(con, sql_query)
```

    ##   dest AverageArrivalDelay
    ## 1  STC              21.622

# STC has the highest average arrival delay time at 21.622 minutes.

## Q4.4: How many domestic flights came into or flew out of Bradley Airport (BDL) in 2015?

``` r
con <- dbConnect_scidb("airlines")
sql_query <- "
SELECT COUNT(*) AS total_domestic_flights
FROM flights
WHERE
(origin = 'BDL' OR dest = 'BDL') 
AND Year = 2015 
"
dbGetQuery(con, sql_query)
```

    ##   total_domestic_flights
    ## 1                  41025

# 41,025 domestic flights came into or flew out of BDL in 2015.

## Q4.5: List the airline and flight number for all flights between LAX and JFK on September 26th, 2015.

``` r
con <- dbConnect_scidb("airlines")
sql_query <- "
SELECT COUNT(*)
FROM flights
WHERE origin = 'LAX'
  AND dest = 'JFK'
  AND year = 2015
  AND month = 9
  AND day = 26
"
dbGetQuery(con, sql_query)
```

    ##   COUNT(*)
    ## 1       30

## 6: The following open-ended question may require more than one query and a thoughtful response. Based on data from 2013 only, and assuming that transportation to the airport is not an issue, would you rather fly out of JFK, LaGuardia (LGA), or Newark (EWR)? Why or why not? Use the dbConnect_scidb function to connect to the airlines database.

``` r
con <- dbConnect_scidb("airlines")
sql_query <- "
SELECT dest, COUNT(*) AS flight_count
FROM flights
WHERE year = 2015
GROUP BY dest
ORDER BY flight_count DESC
LIMIT 100;
"
dbGetQuery(con, sql_query)
```

    ##     dest flight_count
    ## 1    ATL       379498
    ## 2    ORD       313514
    ## 3    DFW       260615
    ## 4    DEN       214135
    ## 5    LAX       212435
    ## 6    SFO       162136
    ## 7    IAH       159910
    ## 8    PHX       159744
    ## 9    LAS       145900
    ## 10   MSP       122751
    ## 11   SEA       121292
    ## 12   MCO       120028
    ## 13   DTW       118311
    ## 14   BOS       118012
    ## 15   EWR       111486
    ## 16   CLT       109895
    ## 17   LGA       108151
    ## 18   SLC       105957
    ## 19   JFK       102094
    ## 20   BWI        94105
    ## 21   MDW        88497
    ## 22   DCA        80617
    ## 23   FLL        79419
    ## 24   SAN        76414
    ## 25   MIA        75280
    ## 26   PHL        72106
    ## 27   TPA        69062
    ## 28   DAL        65633
    ## 29   HOU        56758
    ## 30   BNA        52047
    ## 31   PDX        51634
    ## 32   STL        51272
    ## 33   HNL        46937
    ## 34   OAK        46325
    ## 35   AUS        46092
    ## 36   MSY        42472
    ## 37   MCI        42212
    ## 38   SJC        41686
    ## 39   SMF        40830
    ## 40   SNA        40733
    ## 41   CLE        37801
    ## 42   IAD        37282
    ## 43   RDU        34896
    ## 44   MKE        32477
    ## 45   SAT        32410
    ## 46   RSW        29127
    ## 47   IND        27935
    ## 48   SJU        26529
    ## 49   CMH        26371
    ## 50   PIT        26251
    ## 51   PBI        24320
    ## 52   OGG        22461
    ## 53   CVG        21944
    ## 54   ABQ        21003
    ## 55   BUR        20657
    ## 56   BDL        20512
    ## 57   JAX        19750
    ## 58   ONT        19721
    ## 59   BUF        18416
    ## 60   OMA        18253
    ## 61   OKC        17786
    ## 62   ANC        17233
    ## 63   RIC        16998
    ## 64   TUS        16429
    ## 65   MEM        16287
    ## 66   TUL        15288
    ## 67   RNO        14154
    ## 68   BHM        13660
    ## 69   CHS        13026
    ## 70   ELP        13021
    ## 71   BOI        12819
    ## 72   PVD        12157
    ## 73   KOA        12080
    ## 74   GRR        11767
    ## 75   LIT        11467
    ## 76   LIH        11427
    ## 77   SDF        11043
    ## 78   GEG        10333
    ## 79   ORF        10286
    ## 80   XNA        10224
    ## 81   MSN         9966
    ## 82   PSP         9661
    ## 83   LGB         9553
    ## 84   DAY         9425
    ## 85   DSM         9098
    ## 86   ICT         8795
    ## 87   SAV         8200
    ## 88   ALB         8193
    ## 89   ROC         8184
    ## 90   HPN         8179
    ## 91   MAF         8123
    ## 92   BTR         7827
    ## 93   JAN         7752
    ## 94   FAT         7674
    ## 95   TYS         7593
    ## 96   COS         7489
    ## 97   CID         7366
    ## 98   GSO         7329
    ## 99   GSP         7172
    ## 100  PNS         7012

# I would likely fly out of JFK over LGA or EWR since based on the above query, JFK has the lowest amount of flight count at 108,151 compared to EWR’s 111,486 and LGA’s 108,151 flights. While not the largest difference, I feel like choosing the airline with the lowest amount of flights will be better to fly out of without any potential delays.
