# How to Build and Deploy the Code

## Prerequisites
To maintain, build and deploy the code you will need the following: 

* Familiarity with Bash shell scripts. 
* A Mac, Linux or Windows 10/11 desktop. If you're using Windows you will also need Windows Subsystem for Linux v2 (WSL2) enabled.
* Programming experience in Python with knowledge of pandas, numpy and matplotlib.
* Access to our AWS account - contact [me](mailto:markmcintyre99@googlemail.com) and I will provide you with the keys you require.
* An SSH key for our server - again, contact me to arrange this. Please create a dedicated SSH key pair and send me the public half. 
* Python miniconda installed locally. 
* A local environment capable of running ansible.

Note that if you're using WSL2, its ok for miniconda to be installed under Windows only though installing under both WSL2 and Win is helpful. 

If any of the above is Greek to you, feel free to ask me for more information. Your learning curve is going to be steeper but more interesting and fun! 

## Set up Local Environment
install miniconda as explained [here](https://docs.anaconda.com/free/miniconda/miniconda-install/).

Run the following steps in a suitable local folder (for example `c:\dev\`)
``` bash
git clone https://github.com/ukmda/ukmda-dataprocessing.git
conda create -n ukmon-shared python=3.8
conda activate ukmon-shared
git install -r ukmda-dataprocessing/archive/requirements.txt
conda install cartopy 
```
Notes:
* Cartopy must be installed from Conda as there's no pypi build that is compatible. 
* I recommend creating the Python env under both WSL2 and Windows to provide maximum flexability. So you'd need to run the last four steps above in a Bash shell as well as in Powershell or CMD. 

## Structure of the Code
As noted [elsewhere](repository-contents.md), the code for the Archive data processing and calculations are all held in the `archive` folder. 

To build and test the code you will need to create some local environment variables. 

TODO: more to come here

## Deployment
There are two parts to the code 

### AWS Components Deployed via Terraform
AWS infrastructure (storage, servers, databases, etc) and serverless processes (Lambda, ECS, ECR etc) are deployed via terraform. 

To deploy these you must have Terraform version 1.6.5 installed locally, as well as a local AWS profile named `ukmon-shared`  configured with an AWS Key and Secret. You should then be able to change to the `archive\terraform\ukmda` folder and run `terraform plan` and `terraform apply` as needed. You will *not* be able to deploy to the `mjmm` account. However the assets in this account will be moved to the`ukmda` account in 2024. 

### Unix components
The unix and python scripts are deployed to an Amazon Linux server using ansible. 

Assuming you have followed the earlier instructions to create a local build environment you should be able to test most of the python code and bash scripts locally. 
