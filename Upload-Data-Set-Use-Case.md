#***Upload-Data-Set***
Primary Author: Wenqiang Bo  
Secondary Reviewer: 
##Primary Actors:
1. Researcher
2. Students
3. Data scientists
4. System admins

##Functional:
1. Able to validate the user
2. Allow to upload/link one or multiple dataset
3. Allow user to select one or multiple datasets from local
4. When upload the datasets, each dataset has the option to upload with/without SNC
5. Have backend version control for the scripts
6. Have a limitation on maximum number and size of files for uploading at a time to avoid the overload/attack of the server.
7. Able to restrict the format of the uploaded file and scan the safety of the file to avoid the virus and XSS injection. 
8. Able to generate and record the hash value of uploaded file to verify the integrity of the uploaded files. 
9. Check file name to avoid duplicate name and give the options to allow the user to rename the file or automatically rename the file.
10. Able to add comments to the uploaded dataset.
11. Users has the option to provide the contact information when uploading the dataset.
12. When uploading the dataset, user can set the expiration data and who can access it and what the access level is.
13. When uploading the dataset, user can set a password for protecting the datasets or private sharing.

##Non-Functional:
1. Allow one user to upload up to 1000 datasets at a time.
2. If there is a dataset with the same name in the database and user choose to automatically fix the conflict, then add current time and date at the end of the new file’s name.
3. Set single file’s maximum size to 4GB. Because some user might be using a 32bit system, therefore the maximum size of a file for these system is 4GB. A file larger than 4GB will be impossible for these users to download.
4. Filter out any files in the format of .exe ,.bat

##User Requirements:
* Allow users to upload/link datasets to the server for sharing.
System Requirements:
* The same as the system requirements of ***Download-Info***
