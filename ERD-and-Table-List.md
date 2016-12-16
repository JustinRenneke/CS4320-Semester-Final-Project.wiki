# ERD
![ERD](http://imgur.com/a/L8GS6.png)
# Table List

Authored by: Jakob Daugherty and Scott Wolcott  
Reviewed by: Justin Renneke and Matt Sommer

### person
The **Person** table will have columns for name, email, and phone number, as well as a uniqueId primary key. This table is for all people references in creator fields. This table exists so that contact information can be updated without altering other tables. Not all people represented in the **Person** table are users.

### user_info
The **User** table represents people who have access to this interface. It has columns for foreign key referencing the primary key of the **Person** table, username, account email, and hashed password. 
####Possible Drawbacks
* Security concerns not assessed.  

### manifest
The **Manifest** table will have columns indicating the user who created it, time and date of creation, links to the dataset, and a unique ID, which will serve as primary key and be used in the cross-reference table. Simply put, each row in the **Manifest** table represents a dataset, who uploaded it, and when. More specifically, the **Manifest** table represents the elements of the [OCDX Manifest Specification](https://github.com/OCDX/OCDX-Specification/blob/master/docs/manifest.may23.3pm.json) that will be searchable through this interface. The **Manifest** table is linked to the person table by a foreign key dependency. 

####Possible Drawbacks
* With this specification, only the uploader of a manifest, and not the creator of the original dataset, will searchable.

Additional files will be associated with a Manifest by directory stucture, i.e. they will be stored in folders with the name of the manifest. 