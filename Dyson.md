## General description
   
Dyson indoor air quality is a unique dataset of 6 million indoor air quality sensors measuring particulate matter (PM2.5 and PM10), volatile organic compounds, and nitrogen dioxide. Dyson indoor air quality sensor data are available at high resolution throughout the US, Singapore, and Australia. 


### Factors to consider when using database (for research)

As the sensors are unevenly distributed throughout the country, they should be combined into a regular spatiotemporal data cube. An approach to this is using a k-nearest neighbors (kNN) model. The kNN builds the model using the raw data points and outputs a fine-grained regular grid in which each point is the average of the k closest raw points. A larger k outputs a smoother model but also hides local peaks. A Gaussian kernel also can be used to compute the distances.


## Use cases and companion methods

- Can be used to determine smoke exposure <!-- @Ricardo we do not have references for this, just the wildfires project. Should I hide this section?  -->


## Variable categories 

- Data quality metrics (e.g., absolute completeness, sensor error loss, practical completeness)
- Air quality metrics (e.g., 95th percentile exposure, number and duration of exceedances of recommended levels, number and duration of exposure events) 
- Air compounds (e.g., PM10 and PM2.5 concentrations, volatile organic compounds and NO2 index)


<!-- ## Limitations -->


<!-- ## Related publications / Literature -->


<!-- ## Data access -->

<!-- @Ricardo, I couldn't find a website or anything. How did we get access to this database? -->

## SporeData data dictionaries

- sddatadictionaries/Dyson_air_and_data_quality_metrics.pdf

<!-- ## References -->

