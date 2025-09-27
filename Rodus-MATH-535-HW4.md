Rodus MATH 534 HW4
================
Harry Rodus
2025-09-28

- [Q2: How many rows are available in the Measurements table of the
  Smith College Wideband Auditory Immittance
  database?](#q2-how-many-rows-are-available-in-the-measurements-table-of-the-smith-college-wideband-auditory-immittance-database)
- [Q3: Identify what years of data are available in the flights table of
  the airlines
  database.](#q3-identify-what-years-of-data-are-available-in-the-flights-table-of-the-airlines-database)
- [Q4.1: How many domestic flights flew into Dallas-Fort Worth (DFW) on
  May 14,
  2015?](#q41-how-many-domestic-flights-flew-into-dallas-fort-worth-dfw-on-may-14-2015)
- [Q4.2: Of all the destinations from Chicago O’Hare (ORD), which were
  the most common in
  2015?](#q42-of-all-the-destinations-from-chicago-ohare-ord-which-were-the-most-common-in-2015)
- [Q4.3: Which airport had the highest average arrival delay time in
  2015?](#q43-which-airport-had-the-highest-average-arrival-delay-time-in-2015)
- [Q4.4: How many domestic flights came into or flew out of Bradley
  Airport (BDL) in
  2015?](#q44-how-many-domestic-flights-came-into-or-flew-out-of-bradley-airport-bdl-in-2015)
- [Q4.5: List the airline and flight number for all flights between LAX
  and JFK on September 26th,
  2015.](#q45-list-the-airline-and-flight-number-for-all-flights-between-lax-and-jfk-on-september-26th-2015)
- [5a: How many female subjects are there in total across all
  studies?](#5a-how-many-female-subjects-are-there-in-total-across-all-studies)
- [5b: Find the average absorbance for participants for each study,
  ordered by highest to lowest
  value.](#5b-find-the-average-absorbance-for-participants-for-each-study-ordered-by-highest-to-lowest-value)
- [5c: Write a query to count all the measurements with a calculated
  absorbance of less than
  0.](#5c-write-a-query-to-count-all-the-measurements-with-a-calculated-absorbance-of-less-than-0)
- [6: The following open-ended question may require more than one query
  and a thoughtful response. Based on data from 2013 only, and assuming
  that transportation to the airport is not an issue, would you rather
  fly out of JFK, LaGuardia (LGA), or Newark (EWR)? Why or why not? Use
  the dbConnect_scidb function to connect to the airlines
  database.](#6-the-following-open-ended-question-may-require-more-than-one-query-and-a-thoughtful-response-based-on-data-from-2013-only-and-assuming-that-transportation-to-the-airport-is-not-an-issue-would-you-rather-fly-out-of-jfk-laguardia-lga-or-newark-ewr-why-or-why-not-use-the-dbconnect_scidb-function-to-connect-to-the-airlines-database)
- [I would likely fly out of JFK over LGA or EWR since based on the
  above query, JFK has the lowest amount of flight count at 108,151
  compared to EWR’s 111,486 and LGA’s 108,151 flights. While not the
  largest difference, I feel like choosing the airline with the lowest
  amount of flights will be better to fly out of without any potential
  delays.](#i-would-likely-fly-out-of-jfk-over-lga-or-ewr-since-based-on-the-above-query-jfk-has-the-lowest-amount-of-flight-count-at-108151-compared-to-ewrs-111486-and-lgas-108151-flights-while-not-the-largest-difference-i-feel-like-choosing-the-airline-with-the-lowest-amount-of-flights-will-be-better-to-fly-out-of-without-any-potential-delays)

install.packages(“dplyr”) library(dplyr)

## Q2: How many rows are available in the Measurements table of the Smith College Wideband Auditory Immittance database?

install.packages(“RMariaDB”) library(RMariaDB) con \<- dbConnect(
MariaDB(), host = “scidb.smith.edu”, user = “waiuser”, password =
“smith_waiDB”, dbname = “wai” ) class(dbGetQuery(con, “SHOW TABLES”))

Measurements \<- tbl(con, “Measurements”) class(Measurements) \# \[1\]
“tbl_MySQLConnection” “tbl_dbi” “tbl_sql”  
\# \[4\] “tbl_lazy” “tbl”

## Q3: Identify what years of data are available in the flights table of the airlines database.

install.packages(“tidyverse”) install.packages(“mdsr”)
library(tidyverse) library(mdsr) library(RMariaDB) con \<-
dbConnect_scidb(“airlines”)

## Q4.1: How many domestic flights flew into Dallas-Fort Worth (DFW) on May 14, 2015?

con \<- dbConnect_scidb(“airlines”) sql_query \<- ” SELECT COUNT(\*)
FROM flights WHERE dest = ‘DFW’ AND year = 2015 AND month = 5 AND day =
14 ” dbGetQuery(con, sql_query) \# 737

## Q4.2: Of all the destinations from Chicago O’Hare (ORD), which were the most common in 2015?

con \<- dbConnect_scidb(“airlines”) sql_query \<- ” SELECT dest,
COUNT(\*) AS flight_count FROM flights WHERE origin = ‘ORD’ AND year =
2015 GROUP BY dest ORDER BY flight_count DESC LIMIT 10; ”
dbGetQuery(con, sql_query) \# LGA was the most common at 10,492 flights,
with LAX at 8720 and DFW at 8384 following after.

## Q4.3: Which airport had the highest average arrival delay time in 2015?

con \<- dbConnect_scidb(“airlines”) sql_query \<- ” SELECT dest,
AVG(arr_delay) AS AverageArrivalDelay FROM flights WHERE Year = 2015
GROUP BY dest ORDER BY AverageArrivalDelay DESC LIMIT 1; ”
dbGetQuery(con, sql_query) \# STC has the highest average arrival delay
time at 21.622 minutes.

## Q4.4: How many domestic flights came into or flew out of Bradley Airport (BDL) in 2015?

con \<- dbConnect_scidb(“airlines”) sql_query \<- ” SELECT COUNT(\*) AS
total_domestic_flights FROM flights WHERE (origin = ‘BDL’ OR dest =
‘BDL’) AND Year = 2015 ” dbGetQuery(con, sql_query) \# 41,025 domestic
flights came into or flew out of BDL in 2015.

## Q4.5: List the airline and flight number for all flights between LAX and JFK on September 26th, 2015.

con \<- dbConnect_scidb(“airlines”) sql_query \<- ” SELECT COUNT(\*)
FROM flights WHERE origin = ‘LAX’ AND dest = ‘JFK’ AND DATE(date) =
‘2015-09-26’ ” dbGetQuery(con, sql_query)

## 5a: How many female subjects are there in total across all studies?

library(RMariaDB) db \<- dbConnect( MariaDB(), user = “waiuser”,
password = “smith_waiDB”, host = “scidb.smith.edu”, dbname = “wai” )
female_subjects_count \<- db\$gender == “Female”
print(female_subjects_count)

## 5b: Find the average absorbance for participants for each study, ordered by highest to lowest value.

average_absorbance_per_participant_per_study \<- df %\>%
group_by(study_id, participant_id) %\>% summarise(average_absorbance =
mean(absorbance, na.rm = TRUE)) %\>% ungroup()

average_absorbance_per_study \<-
average_absorbance_per_participant_per_study %\>% group_by(study_id)
%\>% summarise(overall_average_absorbance = mean(average_absorbance,
na.rm = TRUE)) %\>% ungroup() %\>%
arrange(desc(overall_average_absorbance))

print(average_absorbance_per_study)

## 5c: Write a query to count all the measurements with a calculated absorbance of less than 0.

measurements_tbl \<- tbl(db, “measurements”)

count_negative_absorbance \<- measurements_tbl %\>%
filter(calculated_absorbance \< 0) %\>% summarise(count = n()) %\>%
collect()

print(count_negative_absorbance\$count)

## 6: The following open-ended question may require more than one query and a thoughtful response. Based on data from 2013 only, and assuming that transportation to the airport is not an issue, would you rather fly out of JFK, LaGuardia (LGA), or Newark (EWR)? Why or why not? Use the dbConnect_scidb function to connect to the airlines database.

con \<- dbConnect_scidb(“airlines”) sql_query \<- ” SELECT dest,
COUNT(\*) AS flight_count FROM flights WHERE year = 2015 GROUP BY dest
ORDER BY flight_count DESC LIMIT 100; ” dbGetQuery(con, sql_query)

# I would likely fly out of JFK over LGA or EWR since based on the above query, JFK has the lowest amount of flight count at 108,151 compared to EWR’s 111,486 and LGA’s 108,151 flights. While not the largest difference, I feel like choosing the airline with the lowest amount of flights will be better to fly out of without any potential delays.
