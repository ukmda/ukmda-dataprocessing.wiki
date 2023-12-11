# Issues with the Daily Report

## Camera marked "unknown" in the report
The most likely cause is that the mapping from RMS ID to station name is missing in `$DATADIR/consolidated/camera-details.csv`. 
This file is populated by the User Management tool which uploads it to the S3 bucket in `s3://ukmda-shared/consolidated/`. The data are also pushed into a DynamoDB table `camdetails` in the eu-west-2 region in the `ukmda` account.

If entries are missing from the table or file, they can be manually added to either. However, make sure that you synchronise the file to your PC before making any subsequent changes via the User Admin tool. 

