## Configurable variables in the algorithm files 
-   **Algorithm Files** :   
    -       Forming_pairs_delay_algo.py 
            Forming_pairs_delay_algo_specific_rides.py
-   The files, each, has following variables to change algorithm behaviour
    -    **pool_window_time1** = 5 (Pool window size in minutes)
    -    **pool_window_time2** = 10 (Pool window size in minutes)
    -    **tripWindow_start_time** = "2016-04-23 00:00:00" (Starting time range to analyze trips)
    -    **tripWindow_end_time** = "2016-04-23 23:59:59" (Ending time range to analyze trips)
    -    **delay_factor_percent** = 20 (Delay factor as a percent to apply for ride-sharing constraints)
    -    **Average_speedinmiles** = 22 (Calculated by taking average speed of each month's trips' data : January 2016 - June 2016)
    -    **random_pool_Ids** = list(range(4262000, 4300000)) (Assign a unique pool id for the pools formed. To analyze for different trip start and end window, use a different pool range)
    -   #### Laguardia Airport Co-ordinates
        -    source_latitude_min = 40.7714
        -    source_latitude_max = 40.7754
        -    source_longitude_max = -73.8572
        -    source_longitude_min = -73.8875

## Results
-   Pool Window : 5 mins ( 3 graphs ) 

-   Pool Window : 7 mins ( 3 graphs)

-  Pool Window: 10 mins (3 graphs)

-  Extrapolation graphs

-  Variation of delay

 - Impact of intersection points in computation time
 
-  Impact of x % of passengers willing to ride-share



