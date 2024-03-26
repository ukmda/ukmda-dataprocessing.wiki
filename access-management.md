# Access Management

## Essentials
* each Site is allocated a unique AWS IAM user eg Tackley, Bath.
* each Camera at the site is allocated a unique unix user eg tackley_nw, bath_s.

At runtime, ukmon-pitools and ukmon-live connect to our server using their ssh key to obtain an AWS key which can be used to upload data. The keys are not stored locally on the client, and are unique to each Site. 

## Onboarding a New Camera
To onboard a camera we need the following:
* Site name eg Tackley
* Pointing direction eg NW
* RMS ID eg UK001L
* Unique ssh public key for the station (the ukmon.pub file).

We also ask for the operator's name and email address for communication purposes. 

This information is entered into the User Management tool which:
* If the site is new, creates an IAM user, grants permissions and creates an AWS Key.
* Creates a unique unix ID for the camera by joining the site and pointing direction with an underscore. 
* Copies the ssh public key to the  unix ID's `authorized_users` file and creates some other configuration and initialisation data for the camera.
* Adds or updates an entry in the `cameradetails` table in DynamoDB. 

## Moving or Updating a Camera
This can be done via the User Management tool. 

## Key Expiry
To maintain security all keys are rolled periodically. This is done via a batch script that runs at 11:02 each morning identifying keys that are older than a preset threshold. These keys are then revoked and replaced, and the new keys made available to the cameras at that site. 

## Dormant Sites
Sites or cameras that have not uploaded for more than 90 days are considered dormant, and are disabled and keys revoked. Should the camera come back online later, it must be re-onboarded. 