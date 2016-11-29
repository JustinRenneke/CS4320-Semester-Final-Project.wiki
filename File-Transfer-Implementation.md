# File Transfer Implementation

Two methods have been considered for implementing the upload and download of files.  

### Plan A  
In order to facilitate the uploading and downloading of manifests and SNC files, this application communicates with a fileserver.

FTP will be used for uploading and downloading files. To allow this, ports 21 and 21, as well as some range of ports above 1023, will need to opened on the server. This should be verified by during the installation process. 

Because files are already associated in the database with the users who uploaded them, it would be redundant to also create ftp users for each application user. To this end, normal application users will share a default ftp user and admins will share an admin account. 

Because the controller is implemented in PHP, FTP commands will be issued through PHP's [FTP Functions](http://php.net/manual/en/ref.ftp.php). 

### Plan B
Since this system requires a robust and scale-able file-serving solution, and external, 3rd-party fileserver may be the best solution. Since that is beyond the scope of this project, a proof-of-concept implementation using PHP will be implemented to demonstrate the functionality of the system. 

When a manifest is being generated, the user selected file to be uploaded will be checked for size using the *$_FILES['upfile']['size']* attribute, and uploaded using the *move_uploaded_file($_FILES['userfile']['tmp_name'], $uploadfile)* function. 