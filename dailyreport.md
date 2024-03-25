# Issues with the Daily Report

## Camera marked "unknown" in the report
The most likely cause is that the mapping from RMS ID to station name is missing in the `camdetails` DynamoDB table. 
This is populated by the User Management tool. If entries are incorrect, run the user management tool and make changes through that. Changes made in the table are immediately saved into the database. 
