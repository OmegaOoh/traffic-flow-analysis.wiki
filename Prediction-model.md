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
