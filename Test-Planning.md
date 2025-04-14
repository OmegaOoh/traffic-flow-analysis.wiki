# Objective
To find and identify functional error and integration problems in the implementation of the API endpoint, function, and UI Component. The test is to ensure the functional requirements of the application are satisfied by the applications.

# Scope of Testing
## API Endpoints:
- `/count`,`/count/<vehicle_type>` Predict the number of vehicles on the road: tests for return data structure and error handling
- `/flow` Predicts traffic flow on the road: tests for return data structure and error handling
- `/density` Predicts traffic flow on the road: tests for return data structure and error handling
- `/desc/*` Obtain the data from the database and process for descriptive statistics: tests for return data structure. 

## Web UI
- Verify that the Chart visualization is rendered and that the data is correctly fetched.
- Verify that all choices for the API exploration form are correct
    - Option for vehicle type
    - Option for time
    - Option for Weather Condition
- Verify that the frontend can call the Backend server correctly 

## Frontend Pre-processing Logic:
- Verify that the frontend can generate the time option correctly
- Verify that the frontend can generate color for the chart without duplication and with the correct number of colors
- Verify that the frontend can format time from the option to the RFC3339 format with GMT + 7


# Test Scenarios
## Web UI
### Home Page
- Users view the line chart to see traffic flow and vehicle counts over time.
  - [UI_HomePage_01](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ?tab=t.ync6ulqhtrmw) - Verify Vehicle Count Line Chart
  - [UI_HomePage_02](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ?tab=t.yzt905nvb073) - Verify Traffic Flow Line Chart
- Users view the pie chart to see the distribution of different weather conditions
  - [UI_HomePage_03](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ?tab=t.lc6d4c32mukb) - Verify Weather Condition Pie Chart
### Explore Page
- Users select the time in the exploration form.
  - [UI_ExplorePage_01](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ?tab=t.unrw7jgrtr7i) - Verify that the selectable times are correct
  - [UI_ExplorePage_02](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/tab=t.lc6d4c32mukb) - Verify that the Time shown on the card changes when the user chooses it from the combobox
- Users select the weather condition in the exploration form.
  - [UI_ExplorePage_03](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ?tab=t.s47pd9aj35w) - Verify that the selectable weather conditions are correct
  - [UI_ExplorePage_04](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ?tab=t.s2w5tkfoe6se) - Verify that the Weather shown on the card changes when the user chooses it from the combobox
- Users select the vehicle type in the exploration form.
  - [UI_ExplorePage_05](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.1eirmbd4pa06) - Verify that the selectable vehicle types are correct
  - [UI_ExplorePage_06](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.z4ut8ql9rve7) - Verify that the vehicle type shown on the card changes when the user chooses it from the combobox
- Users submit the exploration form to get prediction results.
- Users observe the prediction result displayed on the card after submitting the form. 

## Frontend interactions with API endpoint
- Frontend request `/desc/*` endpoint only when users first open (or refresh) the site.
- Frontend request `/count` endpoint when users submit the exploration form to predict vehicle count without a specific type.
- Frontend request `/count/<vehicle_type>` endpoint when users submit the exploration form to predict vehicle count with a type specified.
- Frontend request `/flow` endpoint when users submit the exploration form to predict traffic flow.
- Frontend request `/density` endpoint when users submit the exploration form to predict the density of the traffic.


