#ERD
![ERD](http://i.imgur.com/Pz3KOLD.png)
#Table List

Authored by: Jakob Daugherty and Scott Wolcott  
Reviewed by: Justin Renneke and Matt Sommer

##Person
The **Person** table will have columns for name, email, and phone number, as well as a uniqueId primary key. This table is for all people references in creator fields. This table exists so that contact information can be updated without altering other tables. Not all people represented in the **Person** table are users.

##User
The **User** table represents people who have access to this interface. It has columns for foreign key referencing the primary key of the **Person** table, username, account email, and hashed password. 
####Possible Drawbacks
* Security concerns not assessed. 
##Manifest
The **Manifest** table will have columns indicating the user who created it, time and date of creation, links to the dataset, and a unique ID, which will serve as primary key and be used in the cross-reference table. Simply put, each row in the **Manifest** table represents a dataset, who uploaded it, and when. More specifically, the **Manifest** table represents the elements of the [OCDX Manifest Specification](https://github.com/OCDX/OCDX-Specification/blob/master/docs/manifest.may23.3pm.json) that will be searchable through this interface. The **Manifest** table is linked to the person table by a foreign key dependency. 

####Possible Drawbacks
* With this specification, only the uploader of a manifest, and not the creator of the original dataset, will searchable.
* With this specification, only the title of the manifest, and not the name of the dataset are searchable.  

##SNC
The **SNC** table will have columns linking SNC files, who created/uploaded them, and the time and date of creation/upload, as well as a unique id. The **SNC** table is linked to the **Person** table by a foreign key dependency. 

##DSxSNC
The **DSxSNC** table, or Dataset-SNC cross-reference table associates Datasets with SNC files. The reason for this is because some files will be data analysis scripts which may be associated with more than one dataset, and datasets may have many files associated with them. By using a cross-reference table, user will be able to link new SNC files to existing datasets, or new datasets to existing SNC files, without any redundant uploads. For this purpose, in addition to foreign keys from the **Dataset** and **SNC** tables, the **DSxSNC** table will have columns for creator and time/date, so that users can track these associates. 