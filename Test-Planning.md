# Objective
To find and identify functional error and integration problems in the implementation of the API endpoint, function, and UI Component. The test is to ensure the functional requirements of the application are satisfied by the applications.

# Scope of Testing
## API Endpoints:
- `/count`,`/count/<vehicle_type>` Predict the number of vehicles on the road: tests for return data structure and error handling
- `/flow` Predicts traffic flow on the road: tests for return data structure and error handling
- `/density` Predicts traffic flow on the road: tests for return data structure and error handling
- `/desc/*` Obtain the data from the database and process for descriptive statistics: tests for return data structure. 

## Web UI:
- Verify that the Chart visualization is rendered and correctly fetches the data.
- Verify that all choices for API exploration form are correct
    - Option for vehicle type
    - Option for time
    - Option for Weather Condition
- Verify that frontend can call Backend server correctly 

## Frontend Pre-processing Logic:
- Verify that frontend can generate time option correctly
- Verify that frontend can generate color for chart without duplication and with correct number of colors
- Verify that frontend can format time from option to RFC3339 format with GMT + 7


# Test Scenarios
- 

# Test Case
- 


