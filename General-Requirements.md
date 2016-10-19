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



