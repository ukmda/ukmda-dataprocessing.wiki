# Access Management

## Onboarding a New Camera
To onboard a camera we need the following:
* Site name eg Tackley
* Ppinting direction eg NW
* RMS ID eg UK001L
* Unique ssh public key for the station (the ukmon.pub file).

We also ask for the operator's name and email address for communication purposes. 

The following is then set up:
* A new AWS IAM User is created for each `site`  - for example Tackley.
* An AWS Key/Secret pair is created for each `site`
* A new Unix user is created for each `camera` - for example tackley_nw.
* The SSH key is added to the `authorized_users` file for the unix user.

At runtime, ukmon-pitools and ukmon-live connect to our server using their ssh key to obtain an AWS key which is then used to upload data. This allows us to issue temporary AWS keys on a needs basis.

