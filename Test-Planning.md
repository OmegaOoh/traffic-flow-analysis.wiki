# Objective
The test is to find and identify functional errors in the implementation of the API endpoint, function, and UI Component. It is to ensure that the application satisfies its functional requirements.

# Scope of Testing
## API Endpoints:
- `/count`,`/count/<vehicle_type>` Predict the number of vehicles on the road: tests for return data structure and error handling
- `/flow` Predicts traffic flow on the road: tests for return data structure and error handling
- `/desc/*` Obtain the data from the database and process for descriptive statistics: tests for return data structure. 

## Web UI
- Verify that the Chart visualization is rendered and that the data is correctly fetched.
- Verify that all choices for the API exploration form are correct
    - Option for vehicle type
    - Option for time
    - Option for Weather Condition
- Verify that the frontend can call the Backend server correctly 

## Unit Testing
- Unit Test implemented to verify correctness of individual functions on both frontend and backend, of which focus on internal logic.

## Frontend Pre-processing Logic:
- Verify that the frontend can generate the time option correctly
- Verify that the frontend can generate color for the chart without duplication and with the correct number of colors
- Verify that the frontend can format time from the option to the RFC3339 format with GMT + 7


# Test Scenarios
## Web UI
### Home Page
- Users view the line chart to see traffic flow and vehicle counts over time.
  - [UI_HomePage_01](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.ync6ulqhtrmw) - Verify Vehicle Count Line Chart
  - [UI_HomePage_02](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.yzt905nvb073) - Verify Traffic Flow Line Chart
- Users view the pie chart to see the distribution of different weather conditions
  - [UI_HomePage_03](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.p1hm8wrfz0o4) - Verify Weather Condition Pie Chart
### Explore Page
- Users select the time in the exploration form.
  - [UI_ExplorePage_01](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.unrw7jgrtr7i) - Verify that the selectable times are correct
  - [UI_ExplorePage_02](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.lc6d4c32mukb) - Verify that the Time shown on the card changes when the user chooses it from the combobox
- Users select the weather condition in the exploration form.
  - [UI_ExplorePage_03](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.s47pd9aj35w) - Verify that the selectable weather conditions are correct
  - [UI_ExplorePage_04](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.s2w5tkfoe6se) - Verify that the Weather shown on the card changes when the user chooses it from the combobox
- Users select the vehicle type in the exploration form.
  - [UI_ExplorePage_05](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.1eirmbd4pa06) - Verify that the selectable vehicle types are correct
  - [UI_ExplorePage_06](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.z4ut8ql9rve7) - Verify that the vehicle type shown on the card changes when the user chooses it from the combobox
- Users submit the exploration form to get prediction results.
  - [UI_ExplorePage_07](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.b00o1x6pz12j) - Verify that the API endpoint is properly configured when the user submits the  exploration form
- Users observe the prediction result displayed on the card after submitting the form. 
  - [UI_ExplorePage_08](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.fibydgff65za) - Verify that the result from the backend is displayed on the card after submitting the form

## API Calls
- request `/count` endpoint
   - [API_Count_01](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.5yrmzg9mz1kh) - All Attributes Valid
   - [API_Count_02](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.jsgcm8cro8xi) - Invalid Time
   - [API_Count_03](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.xglv9bbrspij) - Invalid Weather
   - [API_Count_04](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.43vcnnd4fckx) - Use `GET` method
- request `/count/<vehicle_type>` endpoint
   - [API_Count_05](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.r147h68bb2uj) - All Attributes Validr
   - [API_Count_06](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.y76ndprkooqq) - Invalid VehicleType
- request `/flow` endpoint
   - [API_Flow_01](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.z2x25xrmvm35) - All Attributes Valid
- request `/desc/vehicle` endpoint
    - [API_Desc_Vehicle_01](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.tl0mah7mvq2h) - Call `/desc/vehicle`
    - [API_Desc_Vehicle_02](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.r88wihfms14) - Call `/desc/vehicle?day_of_week=1`
    - [API_Desc_Vehicle_03](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.k2n78iho0h1v) - Call `/desc/vehicle?day_of_week=7`
    - [API_Desc_Vehicle_04](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.hc76ovfccoe9) - Call `/desc/vehicle?day_of_week=0`
    - [API_Desc_Vehicle_05](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.ihppkxexau05) - Call `/desc/vehicle?day_of_week=8`
- request `/desc/flow` endpoint
    - [API_Desc_Flow_01](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.479n4purot64) - Call `/desc/flow`
    - [API_Desc_Flow_02](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.6xoqy9yb44tx) - Call `/desc/flow?day_of_week=1`
    - [API_Desc_Flow_03](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.oly1z2odh7a3) - Call `/desc/flow?day_of_week=7`
    - [API_Desc_Flow_04](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.tc0iux1nflbk) - Call `/desc/flow?day_of_week=0`
    - [API_Desc_Flow_05](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.rwc5f56l8nrf) - Call `/desc/flow?day_of_week=8`
    
- request `/desc/weather` endpoint
    - [API_Desc_Weather](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.cftfoqka79hb) - Call `/desc/flow`

## [Unit Tests](https://docs.google.com/document/d/17WPjNUxA1eznaQhPG70QD-GeqX_x-CL42t37b3b-EmQ/edit?tab=t.9xw7q7ns9ob)


