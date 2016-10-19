#General Requirements
Compiled and Edited by Scott Wolcott
##Primary Actors
For a search on manifest operation, the following users have been identified:  
 1. Researchers
 1. Students
 1. Data scientists
 1. System Admins

##Functional Requirements
1. General security features, including:
  * User credentials validated via API to external login system.
  * Rate limiting on uploads and downloads
  * Able to clean user input and use prepared statements to protect against SQL injection attacks 
  * Able to restrict the format of the uploaded file and scan the safety of the file to avoid the virus and XSS injection.
2. Graphical User Interface providing, at various stages:
  * Search Field
  * Generate Manifest, Upload Manifest, Download, and Sort buttons
  * Search Results
1. Creation features including:
  * A file server to host uploaded files
  * The option to upload with/without SNC
  * The option to link existing files without upload
  * Check file name to avoid duplicate name and give the options to allow the user to rename the file or automatically rename the file.
  * The option to provide the contact information when uploading the dataset.
  * Able to generate and record the hash value of uploaded file to verify the integrity of the uploaded files. 
1. Browse features including:
  * Ability to reorder returned data for display by standardsVersion, id, creator, and dateCreated as enumerated in the manifest file.
  * Ability to return and display the SNC files and datasets that the manifest points to back to the user session for viewing.
1. Download features including:
  * Each selected manifest has the option to choose between downloading the dataset or the SNC files with the dataset
  * Able to check the integrity of the downloaded datasets
  * Able to download selected datasets and allow user to choose the save location

##Non-Functional Requirements
1. Redirect to login page if user validation fails
1. The system will be built using a mixture of HTML, MySQL, and PHP and/or JavaScript because that is what the team is familiar with, and will be constrained by the capabilities of those technologies.
1. Use hash value to check the integrity of the datasets before. If the current hash value of the dataset is different from the last correct modifying/uploading hash record, then system gives a warning.
2. Use hash value to check the integrity of the downloaded datasets. If the hash value is different from the hash value of the same datasets on the server, then system gives a warning.
3. If multiple datasets are selected for downloading, these datasets will be downloaded as one Zip file.
4. Allow one user to download up to 1000 datasets at a time.
5. Allow direct web browser download, FTP, BT, dropbox, google drive.
1. The user must be able to upload multiple files to a dataset at once
2. The user can rename files being uploaded and system checks for invalid characters (* , ; . ...etc.) and SQL injections
3. The system records the date and time added for each file uploaded
1. If the user does not have a complete manifest, then the system will display an error and no files will be generated/uploaded.

##User Requirements:
* A user requires the ability to search the repository for datasets and corresponding SNC files using keywords.
 1. Allow users to download dataset and SNC from server.
* Ability for user to upload files to an existing dataset by searching datasets with SHA1 code
Assuming completion of the Upload Data Set function, the user would be required to click the "Create Manifest" or "Upload Manifest" button on screen. This will produce either a file explorer, or various text areas, wherein the user will input the required information. Being either a manifest file to upload or completed text areas that will be compiled and saved as a manifest file.
* Allow users to upload/link datasets to the server for sharing.

##System Requirements:
1. The system is required to be hosted on a local server or via a cloud services platform such as Amazon Web Services or Microsoft Azure. This server should be compatible with the technologies the system is built upon (i.e. a web server).
1. The system requires a network or internet connection. This connection must have enough bandwidth to handle the traffic of a large number of concurrent users and it must have a backup connection in case of primary connection failure. If a cloud service is used, these things are assumed to be provided.
1. The user will require a device capable of accessing the host network or internet and capable of running a web application to access the site.
1. The server must have adequate hardware to operate the system including enough CPU, memory, and storage capacity to process simultaneous searches of a large database.
1. The system will require a RDBMS platform such as MySQL to manage backend database storage of data.
1. The importance of the data stored on the system will require that the system have multiple data backups, preferably offsite. This is assumed to be in place if using a cloud service.
1. The system will require a backup power supply in case of power failure. This is assumed to be in place if using a cloud service.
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
1. The system Internet Connection must be sufficient to handle upload and download of files of many users at once
2. The system must have an accessible GUI for users to easily search and add datasets and files
3. The system must have a storage system in place to keep a backup of all stored data and information
The system will be required to have access to a database system for storing manifests.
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