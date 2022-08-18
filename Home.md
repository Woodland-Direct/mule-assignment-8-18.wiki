Welcome to the mule-assignment-8-18 wiki!


# create a mule application that can do the following
GET request with parameters to find contacts by using salesforce account record id log out the results in JSON format
POST request to create a new customer record in NS (no credentials required just setup the flow and end with the ns component call)
SCHEDULED cron job once a day at 3:15PM EST to run a SOQL query convert that payload into JSON and log out the value
SELECT Id,
	(
		SELECT Id
		FROM Notes
	),
	CloseDate, Type, IsWon, IsClosed
FROM Opportunity


# sf developer account will be provided for testing

# submit the final exported JAR file and any other relevant files to this repo via a pull request