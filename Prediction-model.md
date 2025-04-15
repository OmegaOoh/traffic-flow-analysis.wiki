# Prediction model
This application consist of 5 prediction model
|model|Error(MSE)|
|-|-|
|Number of car prediction model| ~ 14.05|
|Number of motorcycle prediction model| ~ 2.184|
|Number of heavy vehicle prediction model| ~ 0.497|
|Total number vehicle prediction model| ~ 17.55|
|Traffic flow prediction model| ~ 34.62|

# Selected algorithms
Every model is using Gated Recurrent Unit algorithms to construct and train prediction model. Since traffic flow and number of car are highly depend on time of the day, therefore GRU algorithms that predict value from the pattern of the data in time-series are fit with the purpose of this application

# Parameter
Every model take 2 value as a parameter
|Parameter|Description|
|-|-|
|time| Time in the day every 30 minute from 0:00 - 23.30 calculate by hour + (minute / 60)|
|Weather| Integer value that map to weather condition range from 0-3|

# Model construction
Model are construct and train by [Python notebook](../tree/main/notebook/model_construction)