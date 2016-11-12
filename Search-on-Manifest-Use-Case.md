## ***Search on Manifest***
Primary Author: Justin Renneke  
Secondary Reviewer: Matt Sommer
 
### Description
A user will choose to search the site's database for datasets and corresponding SNC files using keywords. The manifest will be searched for these keywords.
 
### Primary Actors
For a search on manifest operation, the following users have been identified:  
 1. Researchers
 1. Students
 1. Data scientists
 1. System Admins
 
### Functional Requirements
1. Ability to validate the user.
2. Ability to accept a string as user input and to initialize a search after user clicks a “search” button.
1. Ability to clean user input and use prepared statements to protect against SQL injection attacks
1. Ability to take said string and search a database of manifests and their contents on the server.
1. Ability to return and display the SNC files and datasets that the manifest points to back to the user session for viewing.
1. Ability to reorder returned data for display by standardsVersion, id, creator, and dateCreated as enumerated in the manifest file.


### Non-Functional Requirements:
1. Redirect to login page if user validation fails
1. The search function should appear to be responsive and start to return results within the first few seconds, at a minimum
1. If a search finds no matches, notify the user that the search has failed to find matches
1. The search function should not modify the data in any way to preserve data integrity
1. The system will be built using a mixture of HTML, MySQL, and PHP and/or JavaScript because that is what the team is familiar with, and will be constrained by the capabilities of those technologies.

### User Requirements:
* A user requires the ability to search the repository for datasets and corresponding SNC files using keywords.
 
### System Requirements:
1. The system is required to be hosted on a local server or via a cloud services platform such as Amazon Web Services or Microsoft Azure. This server should be compatible with the technologies the system is built upon (i.e. a web server).
1. The system requires a network or internet connection. This connection must have enough bandwidth to handle the traffic of a large number of concurrent users and it must have a backup connection in case of primary connection failure. If a cloud service is used, these things are assumed to be provided.
1. The user will require a device capable of accessing the host network or internet and capable of running a web application to access the site.
1. The server must have adequate hardware to operate the system including enough CPU, memory, and storage capacity to process simultaneous searches of a large database.
1. The system will require a RDBMS platform such as MySQL to manage backend database storage of data.
1. The importance of the data stored on the system will require that the system have multiple data backups, preferably offsite. This is assumed to be in place if using a cloud service.
1. The system will require a backup power supply in case of power failure. This is assumed to be in place if using a cloud service.
