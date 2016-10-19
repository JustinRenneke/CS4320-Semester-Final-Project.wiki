#Table List

Authored by: Jakob Daugherty and Scott Wolcott  
Reviewed by: Justin Renneke and Matt Sommer

##Dataset
The **Dataset** table will have columns indicating the user who created it, time and date of creation, links to the dataset, and a unique ID, which will serve as primary key and be used in the cross-reference table. Simply put, each row in the **Dataset** table represents a dataset, who uploaded it, and when.

##SNC
The **SNC** table will have columns linking SNC files, who created/uploaded them, and the time and date of creation/upload, as well as a unique id. 

##DSxSNC
The **DSxSNC** table, or Dataset-SNC cross-reference table associates Datasets with SNC files. The reason for this is because some files will be data analysis scripts which may be associated with more than one dataset, and datasets may have many files associated with them. By using a cross-reference table, user will be able to link new SNC files to existing datasets, or new datasets to existing SNC files, without any redundant uploads. For this purpose, in addition to foreign keys from the **Dataset** and **SNC** tables, the **DSxSNC** table will have columns for user and time/date, so that users can track these associates. 