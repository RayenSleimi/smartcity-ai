# SmartCity AI measure catalog

The 57 visible measures are grouped by subject. The 28 hidden detail measures supply the smaller line on each card. The model defines every expression here.

## fact_collisions

### Crashes

~~~dax
Crashes = SUM(fact_collisions[collision_count])
~~~

### People injured

~~~dax
People injured = SUM(fact_collisions[persons_injured])
~~~

### People killed

~~~dax
People killed = SUM(fact_collisions[persons_killed])
~~~

### Pedestrians injured

~~~dax
Pedestrians injured = SUM(fact_collisions[pedestrians_injured])
~~~

### Cyclists injured

~~~dax
Cyclists injured = SUM(fact_collisions[cyclists_injured])
~~~

### Motorists injured

~~~dax
Motorists injured = SUM(fact_collisions[motorists_injured])
~~~

### Mappable crashes

~~~dax
Mappable crashes = CALCULATE([Crashes], KEEPFILTERS(fact_collisions[is_mappable] = TRUE())) + 0
~~~

### Injury crashes

~~~dax
Injury crashes = CALCULATE([Crashes], KEEPFILTERS(fact_collisions[has_injuries] = TRUE())) + 0
~~~

### Fatal crashes

~~~dax
Fatal crashes = CALCULATE([Crashes], KEEPFILTERS(fact_collisions[has_fatalities] = TRUE())) + 0
~~~

### Injury crash share

~~~dax
Injury crash share = DIVIDE([Injury crashes], [Crashes])
~~~

### Mappable share

~~~dax
Mappable share = DIVIDE([Mappable crashes], [Crashes])
~~~

### Unknown borough crashes

~~~dax
Unknown borough crashes = CALCULATE([Crashes], KEEPFILTERS(dim_borough[borough_key] = 0)) + 0
~~~

### Injured per 100 crashes

~~~dax
Injured per 100 crashes = DIVIDE([People injured] * 100, [Crashes])
~~~

### Detail 1-3 (card detail)

mappable

~~~dax
Detail 1-3 = IF(ISBLANK([Mappable share]), "—", FORMAT([Mappable share], "0.0%") & " mappable")
~~~

### Detail 1-4 (card detail)

pedestrians injured

~~~dax
Detail 1-4 = IF(ISBLANK([Pedestrians injured]), "—", FORMAT([Pedestrians injured], "#,0") & " pedestrians injured")
~~~

### Detail 4-1 (card detail)

unknown borough

~~~dax
Detail 4-1 = IF(ISBLANK([Unknown borough crashes]), "—", FORMAT([Unknown borough crashes], "#,0") & " unknown borough")
~~~

### Detail 4-2 (card detail)

cyclists injured

~~~dax
Detail 4-2 = IF(ISBLANK([Cyclists injured]), "—", FORMAT([Cyclists injured], "#,0") & " cyclists injured")
~~~

### Detail 4-3 (card detail)

fatal crashes

~~~dax
Detail 4-3 = IF(ISBLANK([Fatal crashes]), "—", FORMAT([Fatal crashes], "#,0") & " fatal crashes")
~~~

### Detail 4-4 (card detail)

injury crashes

~~~dax
Detail 4-4 = IF(ISBLANK([Injury crashes]), "—", FORMAT([Injury crashes], "#,0") & " injury crashes")
~~~

## fact_taxi_trips

### Trips

~~~dax
Trips = SUM(fact_taxi_trips[trip_count])
~~~

### Trip amount

Signed total of recorded amounts including zero and negative entries, in USD.

~~~dax
Trip amount = SUM(fact_taxi_trips[total_amount])
~~~

### Fares

~~~dax
Fares = SUM(fact_taxi_trips[fare_amount])
~~~

### Tips

~~~dax
Tips = SUM(fact_taxi_trips[tip_amount])
~~~

### Mean amount

~~~dax
Mean amount = DIVIDE([Trip amount], [Trips])
~~~

### Mean fare

~~~dax
Mean fare = DIVIDE([Fares], [Trips])
~~~

### Mean tip

~~~dax
Mean tip = DIVIDE([Tips], [Trips])
~~~

### Trip miles

~~~dax
Trip miles = SUM(fact_taxi_trips[distance_miles])
~~~

### Mean miles

~~~dax
Mean miles = DIVIDE([Trip miles], [Trips])
~~~

### Mean minutes

~~~dax
Mean minutes = AVERAGE(fact_taxi_trips[duration_minutes])
~~~

### Pickup zones

~~~dax
Pickup zones = DISTINCTCOUNT(fact_taxi_trips[pickup_zone_key])
~~~

### Dropoff zones

~~~dax
Dropoff zones = DISTINCTCOUNT(fact_taxi_trips[dropoff_zone_key])
~~~

### Taxi days

~~~dax
Taxi days = DISTINCTCOUNT(fact_taxi_trips[date_key])
~~~

### Trips per active day

~~~dax
Trips per active day = DIVIDE([Trips], [Taxi days])
~~~

### Peak trips

~~~dax
Peak trips = CALCULATE([Trips], KEEPFILTERS(dim_time[is_peak_hour] = TRUE())) + 0
~~~

### Peak share

~~~dax
Peak share = DIVIDE([Peak trips], [Trips])
~~~

### Reported passengers

Excludes trips with unknown passenger counts.

~~~dax
Reported passengers = SUM(fact_taxi_trips[passenger_count])
~~~

### Missing passenger counts

~~~dax
Missing passenger counts = COUNTBLANK(fact_taxi_trips[passenger_count]) + 0
~~~

### Passenger completeness

~~~dax
Passenger completeness = DIVIDE([Trips] - [Missing passenger counts], [Trips])
~~~

### Negative amounts

~~~dax
Negative amounts = CALCULATE([Trips], KEEPFILTERS(fact_taxi_trips[total_amount] < 0)) + 0
~~~

### Zero amounts

~~~dax
Zero amounts = CALCULATE([Trips], KEEPFILTERS(fact_taxi_trips[total_amount] == 0)) + 0
~~~

### Zone pairs

~~~dax
Zone pairs = COUNTROWS(SUMMARIZE(fact_taxi_trips, fact_taxi_trips[pickup_zone_key], fact_taxi_trips[dropoff_zone_key]))
~~~

### Detail 1-1 (card detail)

active days

~~~dax
Detail 1-1 = IF(ISBLANK([Taxi days]), "—", FORMAT([Taxi days], "#,0") & " active days")
~~~

### Detail 1-2 (card detail)

per trip

~~~dax
Detail 1-2 = IF(ISBLANK([Mean amount]), "—", FORMAT([Mean amount], "$#,0.00") & " per trip")
~~~

### Detail 2-1 (card detail)

in peak hours

~~~dax
Detail 2-1 = IF(ISBLANK([Peak share]), "—", FORMAT([Peak share], "0.0%") & " in peak hours")
~~~

### Detail 2-2 (card detail)

mean fare

~~~dax
Detail 2-2 = IF(ISBLANK([Mean fare]), "—", FORMAT([Mean fare], "$#,0.00") & " mean fare")
~~~

### Detail 2-3 (card detail)

total miles

~~~dax
Detail 2-3 = IF(ISBLANK([Trip miles]), "—", FORMAT([Trip miles], "#,0") & " total miles")
~~~

### Detail 2-4 (card detail)

with passenger data

~~~dax
Detail 2-4 = IF(ISBLANK([Passenger completeness]), "—", FORMAT([Passenger completeness], "0.0%") & " with passenger data")
~~~

### Detail 3-1 (card detail)

distinct pairs

~~~dax
Detail 3-1 = IF(ISBLANK([Zone pairs]), "—", FORMAT([Zone pairs], "#,0") & " distinct pairs")
~~~

### Detail 3-2 (card detail)

minutes per trip

~~~dax
Detail 3-2 = IF(ISBLANK([Mean minutes]), "—", FORMAT([Mean minutes], "0.00") & " minutes per trip")
~~~

### Detail 3-3 (card detail)

miles per trip

~~~dax
Detail 3-3 = IF(ISBLANK([Mean miles]), "—", FORMAT([Mean miles], "0.00") & " miles per trip")
~~~

### Detail 3-4 (card detail)

mean tip

~~~dax
Detail 3-4 = IF(ISBLANK([Mean tip]), "—", FORMAT([Mean tip], "$#,0.00") & " mean tip")
~~~

### Detail 6-1 (card detail)

baseline mean

~~~dax
Detail 6-1 = IF(ISBLANK([Mean amount]), "—", FORMAT([Mean amount], "$#,0.00") & " baseline mean")
~~~

## fact_traffic

### Readings

~~~dax
Readings = SUM(fact_traffic[observation_count])
~~~

### Road links

~~~dax
Road links = DISTINCTCOUNT(fact_traffic[road_link_key])
~~~

### Mean speed

Arithmetic mean of all readings in mph including zero.

~~~dax
Mean speed = AVERAGE(fact_traffic[speed_mph])
~~~

### Mean travel seconds

~~~dax
Mean travel seconds = AVERAGE(fact_traffic[travel_time_seconds])
~~~

### Zero readings

~~~dax
Zero readings = CALCULATE([Readings], KEEPFILTERS(fact_traffic[is_zero_speed] = TRUE())) + 0
~~~

### Zero share

~~~dax
Zero share = DIVIDE([Zero readings], [Readings])
~~~

### Moving speed

~~~dax
Moving speed = CALCULATE([Mean speed], KEEPFILTERS(fact_traffic[speed_mph] > 0))
~~~

### Detail 5-1 (card detail)

zero readings

~~~dax
Detail 5-1 = IF(ISBLANK([Zero readings]), "—", FORMAT([Zero readings], "#,0") & " zero readings")
~~~

### Detail 5-2 (card detail)

mean travel seconds

~~~dax
Detail 5-2 = IF(ISBLANK([Mean travel seconds]), "—", FORMAT([Mean travel seconds], "0.0") & " mean travel seconds")
~~~

### Detail 5-3 (card detail)

mph above zero only

~~~dax
Detail 5-3 = IF(ISBLANK([Moving speed]), "—", FORMAT([Moving speed], "0.00") & " mph above zero only")
~~~

### Detail 5-4 (card detail)

readings at zero mph

~~~dax
Detail 5-4 = IF(ISBLANK([Zero readings]), "—", FORMAT([Zero readings], "#,0") & " readings at zero mph")
~~~

## Demand scenario

### Demand change

One demand change at a time. No selection defaults to zero.

~~~dax
Demand change = DIVIDE(SELECTEDVALUE('Demand scenario'[Change], 0), 100)
~~~

### Scenario trips

~~~dax
Scenario trips = ROUND([Trips] * (1 + [Demand change]), 0)
~~~

### Trip difference

~~~dax
Trip difference = [Scenario trips] - [Trips]
~~~

### Scenario amount

Constant average amount per trip. Scales observed dollars before rounding trip counts.

~~~dax
Scenario amount = [Trip amount] * (1 + [Demand change])
~~~

### Amount difference

~~~dax
Amount difference = [Scenario amount] - [Trip amount]
~~~

### Scenario miles

~~~dax
Scenario miles = [Trip miles] * (1 + [Demand change])
~~~

### Detail 6-2 (card detail)

demand change

~~~dax
Detail 6-2 = IF(ISBLANK([Demand change]), "—", FORMAT([Demand change], "+0%;-0%;0%") & " demand change")
~~~

### Detail 6-3 (card detail)

scenario miles

~~~dax
Detail 6-3 = IF(ISBLANK([Scenario miles]), "—", FORMAT([Scenario miles], "#,0") & " scenario miles")
~~~

### Detail 6-4 (card detail)

scenario total

~~~dax
Detail 6-4 = IF(ISBLANK([Scenario amount]), "—", FORMAT([Scenario amount], "$#,0") & " scenario total")
~~~

## Metric selector

### Metric name

~~~dax
Metric name = SELECTEDVALUE('Metric selector'[Metric], "Taxi trips")
~~~

### Selected count

~~~dax
Selected count = SWITCH([Metric name], "Crashes", [Crashes], "People injured", [People injured], "Injury crashes", [Injury crashes], [Trips])
~~~

### Daily benchmark

Arithmetic mean of daily totals over selected days with records.

~~~dax
Daily benchmark = AVERAGEX(ALLSELECTED(dim_date[day_of_month]), [Selected count])
~~~

### Busiest date

~~~dax
Busiest date = VAR DaysWithData = FILTER(ADDCOLUMNS(VALUES(dim_date[full_date]), "@N", [Selected count]), NOT ISBLANK([@N]))
VAR Winner = TOPN(1, DaysWithData, [@N], DESC, dim_date[full_date], ASC)
RETURN IF(ISEMPTY(Winner), BLANK(), FORMAT(MAXX(Winner, dim_date[full_date]), "dd MMM"))
~~~

### Busiest hour

~~~dax
Busiest hour = VAR HoursWithData = FILTER(ADDCOLUMNS(VALUES(dim_time[hour_label]), "@N", [Selected count]), NOT ISBLANK([@N]))
VAR Winner = TOPN(1, HoursWithData, [@N], DESC, dim_time[hour_label], ASC)
RETURN CONCATENATEX(Winner, dim_time[hour_label], "")
~~~

### Peak date count

~~~dax
Peak date count = MAXX(VALUES(dim_date[full_date]), [Selected count])
~~~

### Peak hour count

~~~dax
Peak hour count = MAXX(VALUES(dim_time[hour_label]), [Selected count])
~~~

### Hour share

~~~dax
Hour share = DIVIDE([Selected count], CALCULATE([Selected count], ALLSELECTED(dim_time[hour_label])))
~~~

### Days with records

~~~dax
Days with records = COUNTROWS(FILTER(VALUES(dim_date[full_date]), NOT ISBLANK([Selected count])))
~~~

### Detail 7-1 (card detail)

Name of the selected metric

~~~dax
Detail 7-1 = [Metric name]
~~~

### Detail 7-2 (card detail)

days with data

~~~dax
Detail 7-2 = IF(ISBLANK([Days with records]), "—", FORMAT([Days with records], "#,0") & " days with data")
~~~

### Detail 7-3 (card detail)

on that date

~~~dax
Detail 7-3 = IF(ISBLANK([Peak date count]), "—", FORMAT([Peak date count], "#,0") & " on that date")
~~~

### Detail 7-4 (card detail)

in that hour

~~~dax
Detail 7-4 = IF(ISBLANK([Peak hour count]), "—", FORMAT([Peak hour count], "#,0") & " in that hour")
~~~
