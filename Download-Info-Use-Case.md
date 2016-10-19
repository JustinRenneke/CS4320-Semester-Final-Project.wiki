#***Download-Info***
Primary Author: Will Morrison  
Secondary Reviewer: Justin Renneke

## Description
When a user has found a dataset or SNC files they are interested in, they can opt to download it
onto their local machine. They can choose to download just the dataset or the SNC files with the
dataset.

##Primary Actors:
1. Researcher
2. Students
3. Data scientists
4. System admins  

##Functional:
1. Able to validate the users.
2. Able to browse/search manifest.
3. Able to select one or multiple datasets.
4. Each selected dataset has the option to choose between download the dataset or the SNC files with the dataset
5. Able to check the integrity of the datasets before downloading
6. Able to check the integrity of the downloaded datasets
7. Able to download selected datasets and allow user to choose the save location
8. Able to compress multiple files into one Zip file.
9. Have a maximum number of dataset for downloading at a time to avoid the overload/attack of server. 
10. Provide alternative download methods

##Non-Functional:
1. Use hash value to check the integrity of the datasets before. If the current hash value of the dataset is different from the last correct modifying/uploading hash record, then system gives a warning.
2. Use hash value to check the integrity of the downloaded datasets. If the hash value is different from the hash value of the same datasets on the server, then system gives a warning.
3. If multiple datasets are selected for downloading, these datasets will be downloaded as one Zip file.
4. Allow one user to download up to 1000 datasets at a time.
5. Allow direct web browser download, FTP, BT, dropbox, google drive. 

##User Requirements:
1. Allow users to download dataset and SNC from server.

##System Requirements:	
1. Internet/Network Connection  
  * A strong network connection with an enough bandwidth to handle the traffic of a reasonable number of users upload or download at the same time.
  * A backup internet connection in case the primary connection is down.
2. Website
  * A simple, straightforward interface for Researcher, students, data scientist and system admin.
  * A domain for users easy to remember.
3. Server
  * A server with sufficient computer power and storage for running of the system. 
  * A server can be hosted locally or in the cloud like amazon AWS, Microsoft Azure. 
  * The server should be compatible with the technologies the system is built upon. i.e. if hosted on a local network, this should be a web server capable of handling HTML, RDBMS, etc.
  * The user will require a device capable of accessing the host network or internet and capable of running a web application to access the site.
