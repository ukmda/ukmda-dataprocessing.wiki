# Introduction
This document provides a high level explanation into how we collect and process the meteor data.  There are two parts to the document
1. How we gather data from the cameras.
2. How we process that data on the server.

A high-level diagram of both parts of the workflow is available [here](https://github.com/ukmda/ukmda-dataprocessing/blob/master/archive/README.md), and may provide some additional insight. 


## Gathering the Data

Each morning each station runs a ukmon-specific script after the main RMS data processing and upload has completed. This script uploads data to our cloud storage as follows:

* First the critical science files - FTPdetect, platepars_all and config file - are uploaded to an area reserved for correlation and solving. These are the only files we currently use for scientific analysis. 
* Images and videos are uploaded directly to our Archive website. Image data is only used for display on the website, and so it saves both money and space to upload it directly to the website. 
* The KMLs are uploaded to both the data store, where they're used for evaluating potential overlaps, and website, where they're used to display coverage maps. 
* The UFO-compatible CSV file is also uploaded to the data store, though this file is no longer used. 
* Lastly, some other files are uploaded to an Archive area in our datastore. This includes flux reports, calibration reports, and data quality reports. We don't currently use any of these files but may do so in the future. 

This may sound complicated but its aim is simple: to upload files to where they are needed, without unnecessary duplication and without having to move them around later, both of which increase the cost of cloud storage. 

Take a look at the function `uploadOneFileUKMon` [here](https://github.com/markmac99/ukmon-pitools/blob/main/uploadToArchive.py) if you'd like to know more about where the data goes to. 

## Processing the Data

Data processing is triggered by a batch job `cronjobs/nightlyJob.sh` that runs 150 minutes after dawn in the central UK (Oxford). The batch logs to both Cloudwatch and the local syslog, and the logging data can be viewed in both locations. Additionally, the previous night's log is copied to the website.  The batch process also automatically adjusts its own start time each day so as to keep pace with sunrise. 

The batch loads the last three days' worth of uploaded data and performs a correlation to find matched events. The last three days are always rescanned so that we capture any late-uploading cameras. The correlator uses an adaptation the WMPL model explained in [this](https://academic.oup.com/mnras/article/491/2/2688/5626361) paper published in MNRAS in 2020. The mathemetics is identical, but we have adapted it to be a two-stage process:
*  First, all detections for the last three days are scanned for potential matches. Within each group of potential matches, each pairing of stations is subjected to intersecting-planes and lines-of-sight analysis to determine if the pairing is physically realistic. For example the meteor must be travelling downwards in an approximately straight line, with realistic speed and acceleration, and at a realistic height. If after these checks, there are still at least two viable stations in the group, it is marked as a candidate grouping.  
This stage of correlation is compute-intensive and must load all available data to search for groups. It is therefore run on a 16-core server that is started for the job and stopped immediately afterwards to reduce cost.

*  Once the candidate groups have been identified the second stage correlator is initiated. Each group can be analysed independently but there may be more than 1000 groups, so a parallel compute approach is employed. To enable this, a Docker image has been built containing the Correlator. The candidates are randomly divided into groups of twenty, and for each group, a container is launched in ECS to run the Monte-Carlo simulations. If a candidate group can be solved within tolerances, the results are immediately pushed to our S3 datastore where a Lambda function is triggered that generates a webpage with graphs and summary information.  
The containers use Fargate serverless compute, and are started on-demand and destroyed automatically once complete. During busy meteor showers, as many as 2000 containers may be launched, each making use of 4GB of memory and 4 cores, ie a of around 8,000 cores and 8TB memory. 

### Reports
Once the correlator has completed, a summary report is generated and posted to Groups.io. After that, various scripts are run to generate reports by day, month, year, station and shower, and to update the list of fireballs. Data are also extracted in CSV format suitable for ingestion by UFO Orbit, and the search index is updated. To aid with management of the network, reports are also generated showing camera field of view overlap, camera upload times, and the daily cost of operating the system. All this information is then published on the Archive website. 

The report generation is not compute intensive and is run on a 2-core server with 1GB memory. This server also serves as a management server. 

Diagrams of the process can be seen [here](https://github.com/ukmda/ukmda-dataprocessing/blob/master/archive/README.md)

