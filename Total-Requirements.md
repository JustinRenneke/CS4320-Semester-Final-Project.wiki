#Total Requirements

##Primary Actors
For a search on manifest operation, the following users have been identified:  
 1. Researchers
 1. Students
 1. Data scientists
 1. System Admins

##Functional Requirements
1. Use API for external security to validate user credentials. 
2. Input field for searching
1. Able to clean user input and use prepared statements to protect against SQL injection attacks
1. Ability to return and display the SNC files and datasets that the manifest points to back to the user session for viewing.
1. Ability to reorder returned data for display by standardsVersion, id, creator, and dateCreated as enumerated in the manifest file.
4. Each selected manifest has the option to choose between downloading the dataset or the SNC files with the dataset
6. Able to check the integrity of the downloaded datasets
7. Able to download selected datasets and allow user to choose the save location
8. Able to compress multiple files into one Zip file.
9. Have a maximum number of dataset for downloading at a time to avoid the overload/attack of server. 
1. The system will have a place to accept the link to the dataset in the server database
1. The the user interface will have buttons labeled "Generate Manifest" and "Upload
Manifest"
4. When upload the datasets, each dataset has the option to upload with/without SNC
6. Have a limitation on maximum number and size of files for uploading at a time to avoid the overload/attack of the server.
7. Able to restrict the format of the uploaded file and scan the safety of the file to avoid the virus and XSS injection. 
8. Able to generate and record the hash value of uploaded file to verify the integrity of the uploaded files. 
9. Check file name to avoid duplicate name and give the options to allow the user to rename the file or automatically rename the file.
11. Users has the option to provide the contact information when uploading the dataset.

