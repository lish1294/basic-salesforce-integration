# basic-salesforce-integration
Using postman to retrieve a salesforce record, transform the data, and simulate POST to external. 

These are the details on the collection of requests in postman: 

RETRIEVE SALESFORCE RECORD
GET /services/data/vXX.X/query
Authenticates with Salesforce OAuth.
Executes a SOQL query.
Retrieves Contact and related Account information.

MAP SALESFORCE FIELDS (JAVASCRIPT) 
Extracts the Contact.
Renames fields.
Creates destinationPayload.
Saves expected values in collection variables.

OUTPUT: Destination JSON
Send Contact to Postman Echo
POST https://postman-echo.com/post
Reads {{destinationPayload}}.
Sends the JSON payload.
Echo returns the received data.

Output: Echo response
