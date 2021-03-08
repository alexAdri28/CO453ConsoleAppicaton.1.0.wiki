# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.
## Features Stage 1
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
The input and output should accept numbers that include the decimal point, and this app can use the fact that 1.0 miles is exactly 5280 feet.
## Features Stage 2
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input miles and convert it to feet.
3. Input feet and convert it to miles
4. Input miles and convert it to metres
This app can use the fact that 1.0 miles contains 1609.34 metres
## Features Stage 3
The Application should:
1. Output a heading with the name of the application and the name of the programmer.
2. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
3. Prompt the user to select which unit to convert to (Miles, feet or Metres)
4. Convert the from distance entered into the to distance using the selected units.
5. Output the distance in the to distance units.     
6. A Mobile Phone App version of the converter
## Design: UML Activity Diagram
### Stage 1
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/AD_MilesToFeet.jpg)
### Stage 3
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
## Design: UML Class Diagram (10 Marks)
*The student should add a Class diagram of the completed App01 here*
![App01 Class Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01%20VS%20Class%20Diagram.jpg)
This diagram was created in Visual Studio, but it is a feature that must be added during installation (Visual Studio Page).  The relationships (associations) must be added using the toolbox.  In doing that it adds more code to your classes.  Visual Paradigm is better.

## Console Testing: ScreenShots (16 Marks)
![Screen Shot](https://github.com/alexAdri28/CO453ConsoleAppicaton.1.0/blob/master/ConsoleAppProject/Images/App01%20terminal.png)
## Unit Testing (24 Marks)
![Unit Testing](https://github.com/alexAdri28/CO453ConsoleAppicaton.1.0/blob/master/ConsoleAppProject/Images/test%20app%2001%20sc.png)

*This screenshot needs replacing by the students own unit testing*
## Web App ScreenShots (16 Marks)
*A screenshot of the Web App version of the distance converter should be placed here*
## Testing: Black Box (30 Marks)

## Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 1.0 | 5280 | 5280 | ok |
| 02 | Miles to Feet | miles = 2.0 | 10560 |10560  | pk|
| 03 | Feet to Miles | feet = 5280 | 1.0 |  1.0 |ok |
| 04 | Feet to Miles | feet = 10560 | 2.0 | 2.0 | ok|
| 05 | Miles to Metres | miles = 1.0 | 1609.34 |1609.34  |ok |
| 06 | Miles to Metres | miles = 1.0 | 3218.69 | 3218.69 | ok|
| 07 | Metres to Miles | metres = 1609.34 | 1.0 | 1.0 |ok |
| 08 | Miles to Metres | metres = 3218.69 | 2.0 | 2.0 | ok|
| 09 | Metres to Feet | metres = 1.0 | 3.28084 | 3.28084  |ok |
| 10 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56168  |ok |
| 11 | Feet to Metres | feet = 3.28084 | 1.0 | 1.0 | ok|
| 12 | Feet to Metres | feet = 6.56168 | 2.0 |   2.0| ok|

## Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message | error message was display | |
| 02 | Invalid unit | choice = 55 | Error Message |error message was display  | |
| 03 | Invalid number | choice = "miles" | Error Message | error message was display | |
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. In order to improve this application we can do a drop-down list so we can have more options when you pick up the units that we need to convert.
2. another improvement is that we can create validations rules where we can put the limitations therefore the application will be more accurate when converting the units 
3. you can app-accessibility feature in the web and mobile version, therefore, people who have difficulties can enter their unit and covert it this will allow the app to be more flexible for every people.
4. we could add code security restriction therefore cant modified the code that we have put on the application.
5. we could add a privacy policy  this is important for ownership a project and it can take legal actions.
