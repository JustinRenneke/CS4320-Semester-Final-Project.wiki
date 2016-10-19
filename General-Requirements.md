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

##Non-Functional Requirements:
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


