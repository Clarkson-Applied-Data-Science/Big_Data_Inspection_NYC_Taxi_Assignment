# Big-Data-Inspection---NYC-Taxi-Trips

The data I am using is [February Taxi Data](https://clarksonmsda.org/datafiles/taxi_trips/trip_data_2.csv.zip).

1. What datetime range does your data cover?  How many rows are there total?  
  The data covers datetime from 2013-02-01 00:00:00 to 2013-02-28 23:59:59. There are 13990176 rows in total.

2. What are the field names?  Give descriptions for each field.
3. Give some sample data for each field.
4. What MySQL data types / len would you need to store each of the fields?
  a. int(xx), varchar(xx),date,datetime,bool, decimal(m,d)

| Field | Description | Sample Data| MySQL Data Type |
| :--- | :---: | :---: | :---: |
| medallion | -- | 4003B8478418FEC5D761E2F37602769B | VARCHAR(32) |
| hack_license | -- | 0B766F1054A5C16D86BC023858BD8143 | VARCHAR(32) |
| vendor_id | -- | CMT | VARCHAR(3) |
| rate_code | -- | 1 | INT |
| store_and_fwd_flag | -- | N | CHAR(1) |
| pickup_datetime | Passenger Pickup Time (ET) | 2013-02-08 19:31:25 | DATETIME |
| dropoff_datetime | Passenger Dropoff Time (ET) | 2013-02-08 19:46:23 | DATETIME |
| passenger_count | Number of passenegers in that trip | 1 | INT |
| trip_time_in_secs | Time taken for the trip in seconds | 897 | INT |
| trip_distance | Distance covered in the trip in miles | 3.30 | DECIMAL(4,2) |
| pickup_longitude | Longitude at the point of passenger pickup | -73.987282 | DECIMAL(9,6) |
| pickup_latitude | Latitude at the point of passenger pickup| 40.743042 | DECIMAL(9,6) |
| dropoff_longitude | Longitude at the point of passenger dropoff | -74.010284 | DECIMAL(9,6) |
| dropoff_latitude | Latitude at the point of passenger dropoff | 40.703964 | DECIMAL(9,6) |



5. What is the geographic range of your data (min/max - X/Y)?
Plot this (approximately on a map)  
Geographic Range:   
Minimum Latitude: 40.50  
Maximum Latitude: 40.92   
Minimum Longitude: -74.05   
Maximum Longitude: -73.70  
![Project Screenshot](./Images/geojson.jpeg)


6. What is the average overall computed trip distance? (You should use Haversine Distance)
   a. Draw a histogram of the trip distances binned anyway you see fit.  
   The Average Overall Trip Distance is 2.74 miles.

7. What are the distinct values for each field? (If applicable)

8. For other numeric types besides lat and lon, what are the min and max values?  
  There are two other numeric columns: Trip Time and Trip Distance.

| Numeric Column | Minimum | Maximum| 
| :--- | :---: | :---: |
| Trip Time | 0 | 10800 |
| Trip Distance | 0 | 100 |

9. Create a chart which shows the average number of passengers each hour of the day. (X axis should have 24 hours)
  ![Histogram Original](./Images/Histogram_Original.jpeg)

10. Create a new CSV file which has only one out of every thousand rows.  
The reduced dataset now has 13990 rows.

11. Repeat step 9 with the reduced dataset and compare the two charts.
    ![Histogram Reduced](./Images/Histogram_Reduced.jpeg)  
