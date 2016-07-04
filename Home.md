Welcome to the Business-Logic-Service wiki!

# Business-Logic-Service
Business Logic Service implements all the logics  and get requests that are used in this application. This service has connection with Storage-Service and gets all the information asked by the user and send it to user-service. It uses Rest technologies and JSON type messages. It also has connection with Process-Centric layer. It takes external-data from storage and passes them to the Process-Centric service after obtaining meaningful information. It also make comparison of the current weight and expected weight(coming from external service) and decides the new goal and send this information to Process-Centric layer to set a new goal. 

# Operations

https://immense-mountain-93541.herokuapp.com/

* introsde/user/getGoals - get all goals from storage layer
* introsde/user/getQuote - get random quote from storage layer
* introsde/user/getDetail - get user details from storage layer
* introsde/user/getBmi/{weight}/{height} - get bmi and other related data from storage layer
* introsde/user/goalId/{goalId} - get goal by id from storage layer
* introsde/user/getLifeStatus - get all life status data from storage layer
* introsde/user/getLS/{lsId} - get life status by id from storage layer
* introsde/user/compare - this operation takes user's life status information and also Bmi information from storage service. It compares the data and obtain useful new data such as extra/missing weight and bmi.


# Example JSON result of /introsde/user/getGoals
`[{"idGoal":1,"goalName":"Lose","goalValue":"12","measureType":"Kg"},{"idGoal":2,"goalName":"Sleep","goalValue":"8","measureType":"Hours"},{"idGoal":3,"goalName":"Run","goalValue":"12","measureType":"Km"}]`

# To run the code
go to the folder in your terminal and run 
`ant start`

