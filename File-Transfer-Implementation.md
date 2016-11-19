# File Transfer Implementation

In order to facilitate the uploading and downloading of manifests and SNC files, this application communicates with a fileserver.

FTP will be used for uploading and downloading files. To allow this, ports 21 and 21, as well as some range of ports above 1023, will need to opened on the server. This should be verified by during the installation process. 

Because files are already associated in the database with the users who uploaded them, it would be redundant to also create ftp users for each application user. To this end, normal application users will share a default ftp user and admins will share an admin account. 

Because the controller is implemented in PHP, FTP commands will be issued through PHP's [FTP Functions](http://php.net/manual/en/ref.ftp.php). 