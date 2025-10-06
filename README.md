# Big-Data-Inspection---NYC-Taxi-Trips

The data I am using is February Taxi Data. [Download Data](https://clarksonmsda.org/datafiles/taxi_trips/trip_data_2.csv.zip).

The dataset was imported using open() that read one line at a time. Except for the question where field names i.e. the column headers had to be extracted, next() was used to skip over the header row and start from the second row.

1. What datetime range does your data cover?  How many rows are there total?  
  The data covers datetime from 2013-02-01 00:00:00 to 2013-02-28 23:59:59. The datetime was converted into UnixTime and the comparison was done to find the maximum and minimum in the dataset. 
  
    There are 13990176 rows in total. However, I put a NYC boundary on my data ((40.50 <= pickup_lat <= 40.92), (-74.05 <= pickup_lon <= -73.70), (40.50 <= dropoff_lat <= 40.92) and (-74.05 <= dropoff_lon <= -73.70)) and I got a total of 13,677,210 records accounted for.

** The answers for question 2,3 and 4 are mentioned in the table below.**

2. What are the field names?  Give descriptions for each field.
3. Give some sample data for each field.
4. What MySQL data types / len would you need to store each of the fields?
  a. int(xx), varchar(xx),date,datetime,bool, decimal(m,d)

| Field | Description | Sample Data| MySQL Data Type |
| :--- | :---: | :---: | :---: |
| medallion | Unique Taxi ID | 4003B8478418FEC5D761E2F37602769B | VARCHAR(32) |
| hack_license | Taxi Driver License Number | 0B766F1054A5C16D86BC023858BD8143 | VARCHAR(32) |
| vendor_id | Data Collection Technology Provider ID | CMT | VARCHAR(3) |
| rate_code | Taxi Fare Structure based on Location | 1 | INT |
| store_and_fwd_flag | Indicates if the trip data was held in the vehicle's memory before being sent to the vendor | N | BOOLEAN |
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
A NYC boundary was used to filter out the data because some of the coordinates were way outside of NYC and the geojson plot was not easily capturable in a screenshot. However, we can tweak the boundary coordinates to include records that include coordinates outside of NYC. The caveat to this is that the geographic boundary is very close to the boundary used. If the boundary were to be changed, we can expect the geographic range to increase as well.

    Geographic Range:   
    Minimum Latitude: 40.50  
    Maximum Latitude: 40.92   
    Minimum Longitude: -74.05   
    Maximum Longitude: -73.70  
![Project Screenshot](./Images/geojson.jpeg)


6. What is the average overall computed trip distance? (You should use Haversine Distance)
   a. Draw a histogram of the trip distances binned anyway you see fit.  
   There are two ways distances can be calculated through our dataset. First, there is a column called trip distance that measures the distance travelled (odometer distance) by the taxi. Second is the Haversine distance which is the displacement measure of the pickup and dropoff location. The Haversine distance should be less than the Odometer Distance and was supported by the results. The Average Overall Trip Distance (Odomoeter Distance) is 2.74 miles while the average Haversine Distance was 1.97 miles.
![Project Screenshot](./Images/Haversine_Distance_Histogram.jpeg)

  This Histogram shows the frequency of passengers based on their haversine distance covered. The Y-axis is scaled in millions. The histogram shows that most of the trips (around 3.6 million trips) were between 1 and 2 Haversine Miles. The histogram is roght skewed showing how most the trips are short (0-5 Haversine Miles) and comparatively fewer travelling more than 5 Haversine Miles. This histogram only includes trips inside the aforementioned NYC boundary. Thus, there could be trips travelling more than what the histogram shows if the boundary is increased.

7. What are the distinct values for each field? (If applicable)

    | Categorical Column | Distinct Values | Maximum| 
    | :--- | :---: | :---: |
    | Trip Time | 0 | 10800 |
    | Trip Distance | 0 | 100 |


8. For other numeric types besides lat and lon, what are the min and max values?  
  There are two other numeric columns: Trip Time and Trip Distance.

    | Numeric Column | Distinct Values | Count of Distinct Values| 
    | :--- | :---: | :---: |
    | Vendor ID | VTS, CMT | 2 |
    | Rate Code | 0, 5, 6, 79, 2, 7, 3, 210, 28, 4, 1, 221 | 12 |
    | Store and FWD Flags | N, Y | 2 |
    | Passenger Count | 0, 1, 2, 3, 4, 5, 6, 129, 7, 9, 8, 208 | 12 |

    Note: The passenger count of 129 and 208 are probably data entry errors.


9. Create a chart which shows the average number of passengers each hour of the day. (X axis should have 24 hours)
  ![Histogram Original](./Images/Histogram_Original.jpeg)

    The average passenger count per taxi based on hour of the day seem to gradually increase starting in the evening till early morning. Then it seems to go down during the morning. The surge during evenings and night is most likely due to people travlling together for events and dinners. And the decrease in the morning is most likely due to people commuting alone for work. 

10. Create a new CSV file which has only one out of every thousand rows.  
    One of every 1000 records were taken in the reduced dataset. The reduced dataset now has 13990 rows.

11. Repeat step 9 with the reduced dataset and compare the two charts.
    ![Histogram Reduced](./Images/Histogram_Reduced.jpeg) 
    The histogram of the reduced dataset is more noisy compared to the original dataset. The selected records in the reduced dataset however follow a similar trend as the average passenger count during the evenings till early morning is comparatively higher than hours till 4 PM. 
