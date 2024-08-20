# Introduction
This document provides a high level explanation into how we collect and process the meteor data.  There are two parts to the document
1. How we gather data from the cameras.
2. How we process that data on the server.

A high-level diagram of both parts of the workflow is available [here](https://github.com/ukmda/ukmda-dataprocessing/blob/master/archive/README.md), and may provide some additional insight. 


## Gathering the Data

Each morning each station runs a ukmon-specific script after the main RMS data processing and upload has completed. This script uploads data to our cloud storage as follows:

* The critical science files - FTPdetect, platepars_all_recalibrated.json and .config - are uploaded to an area reserved for correlation and solving. These are the only files we currently use for scientific analysis. 
* Images and videos are uploaded directly to our Archive website. Image data is only used for display on the website, and so it saves both money and space to upload it directly to the website. 
* The KMLs are uploaded to both the data store and website, where they're used to display coverage maps on the website. 
* Lastly, the flux, calibration and data quality report files and the UFO-compatible CSV files are uploaded to an Archive area in our datastore. We don't currently use any of these files but may do so in the future. 

This may sound complicated but its aim is simple: to upload files to where they are needed, without unnecessary duplication and without having to move them around later, both of which increase the cost of cloud storage. 

Take a look at the function `uploadOneFileUKMon` [here](https://github.com/markmac99/ukmon-pitools/blob/main/uploadToArchive.py) if you'd like to know more about where the data goes to. 

## Processing the Data

Data processing is triggered by a batch job `cronjobs/nightlyJob.sh` that runs 150 minutes after dawn in the central UK (Oxford). The batch logs to Cloudwatch the local syslog, and to file in `prod/logs` on the server. Additionally, the previous night's log is copied to the website.  The batch process automatically adjusts its own start time each day so as to keep pace with sunrise. 

The batch loads the last three days' worth of science data and performs a correlation to find matched events. The last three days are always rescanned so that we capture any late-uploading cameras. The correlator uses an adaptation the WMPL model explained in [this](https://academic.oup.com/mnras/article/491/2/2688/5626361) paper published in MNRAS in 2020. The mathemetics is identical, but we have adapted it to be a two-stage process:
*  First, all detections for the last three days are scanned for potential matches. 
   * Detections are a candidate match if the events are within a ten second window and the cameras' fields of view overlap. Within each group of potential matches, each pairing of stations is subjected to intersecting-planes and lines-of-sight analysis to determine if the pairing is physically realistic. For example the meteor must be travelling downwards in an approximately straight line, with realistic speed and acceleration, and at a realistic height. If after these checks, there are still at least two viable stations in the group, it is marked as a candidate grouping. 
   *  The number of checks goes up rapidly with the number of potential matches in a group. For example a two-station group would require one check, whereas a five-station group would require ten, and a ten station group would require 90! 
   * Candidate groups that pass the test are saved to disk in Python pickle format for later processing. 
   * This stage of correlation is compute-intensive as it must load and scan all available data for three days, which could amount to tens of thousands of observations. It is therefore run on a 16-core server that is started for the job and stopped immediately afterwards to reduce cost.

*  Once candidate groups have been identified the second stage correlator is initiated. 
   *  Each group can be analysed independently but there may be more than 1000 groups, so a parallel compute approach is employed using Amazon Elastic Container Service (ECS) and a Docker image `trajsolver` that has been built containing the Correlator.  
   *  The candidates are randomly divided into bunches of twenty, and for each bunch, a container is launched in ECS. The container loads the pickle files saved earlier and performs the full Monte-Carlo analysis on each one. Many, possibly even all, may fail to be solved at this stage. This is normal. 
   *  When a container has finished processing its candidate groups, it pushes any successful solutions directly to the website and to the shared datastore. This triggers an AWS Lambda function that uses another container `GetExtraFilesV2` to create the orbit webpage and additional files required for that page. 
   *  The containers use Fargate serverless compute, and are started on-demand and destroyed automatically once complete. During busy meteor showers, as many as 2000 containers may be launched, each making use of 4GB of memory and 4 cores, ie a of around 8,000 cores and 8TB memory. Nevertheless, the cost is generally less than $5 per day. 

### Consolidating the Data
Once the correlator has completed, the data are consolidated into three main sets of files: 
* A combined trajectory database `processed_trajectories.json` is created. Each correlator instance creates its own database which must be merged back into the master copy so that future runs are aware of all solutions. 
* The single-station data are consolidated in `matches/single` and `matches/singlepq` in a format similar to the UFO format CSV but adding extra columns for shower, image filename and a datestamp. These extra columns are created by a Lambda function `ftpToUkmon` that is triggered when a station uploads the FTPdetectInfo file. 
* The matched events output by the solver are consolidated in in `matches/matched` and `matches/matchedpq`   

Both datasets are stored in CSV and Apache parquet format. The Parquet versions are used to generate the reports. The CSV versions are used to populate a mariadb database and some of the downloadable CSV reports available on the website. 

Matched data consolidation can be compute intensive, and so if the number of solutions is large then the calculation server is restarted and used to consolidate the data. 

### Reports
After correlation and consolidation, a summary report is generated and posted to Groups.io and various scripts are run to generate reports by day, month, year, station and shower, and to update the list of fireballs. Data are also extracted in CSV format suitable for ingestion by UFO Orbit, and the website search index is updated. To aid with management of the network, reports are also generated showing camera field of view overlap and camera upload times, to identify cameras with upload problems, and to explain the daily cost of operating the system. All this information is then published on the Archive website. 

The report generation is not compute intensive and is run on a 2-core server with 1GB memory. This server also serves as a management server. 

Diagrams of the process can be seen [here](https://github.com/ukmda/ukmda-dataprocessing/blob/master/archive/README.md)

### APIs and Data Access
Data can be downloaded in CSV format from the website. However there are also a number of APIs which are documented on the website. These use AWS's API Gateway and Lambda functions to retrieve data. The majority of the APIs are created using AWS SAM. 

* fetchECSV: allows the consumer to download a single-station detection in ECSV format  
* getLiveImages: allows the consumer to download images from the livestream. Also used by the Livestream function on the website  
* matchPickle: allows the consumer to download the solution for a matched set of events, in Python Pickle format
* searchArchive: this is used by the Search function on the website.  
* fireballApi: allows the consumer to download any FF, FR, platepar or .config files we have that match a given date/time. This function also has a PUT method that allows the upload of a fireball solution in zip form, provided the user has an API key. The zip file should contain the trajectory pickle a folder `jpgs` containing any images (jpg or png) and a folder `mp4s` containing any videos (mp4 or mov). 

### Languages Used
* The batch is a Unix Bash shell script, which runs various other shell scripts. 
* Data marshalling, preparation and post-processing is mainly done in Bash shell scripts. 
* Data processing, report generation and lambda functions are written in Python, called from the bash scripts as needed. The python code is all in `ukmon_pylib` except for the WMPL library which is installed from my fork in GitHub.
* Most of the Lambda functions and all the APIs are generated using AWS SAM, though two lambdas are simple enough to generate directly using Terraform. 
* All infrastructure is created with Terraform: S3 storage, VPC networking, EC2 servers, ECS cluster, API Gateway, DNS domain, DynamoDB tables, security, user permissions and roles, triggers, monitoring, alerting and logging. 
