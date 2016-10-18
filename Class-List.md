#Class List
Authored by: Wenqiang Bo and Justin Renneke  
Reviewed by Scott Wolcott

**userClass** {  
userId:Int  
userName:String  
userEmail:String  
userHomepage:String  
userCategory:String  
lastLoginDate:String  
passwordHash: String  
isActive:Bool  
Description:String  
associatedProjects: String  
}
 
**userListClass**{  
userListID:Int  
userListName:String  
userList:hashmap<userClass>  
Description:String  
}
 
**DataSetClass** {  
DataSetId:Int  
DataSetName:String  
DataSet  
SNC  
Description:string  
Permission:Int  
Hash:String  
UploadDate:String  
CreateBy:String  
ModifyDate:String  
LastModifiedBy:String  
}
 
**ManifestClass** {  
standardVersions: String  
Creator: String  
ManifestID:Int  
dateCreated: DateTime  
ManifestName:String  
DataSets: hashmap<DataSetClass>  
Comment:String  
AssociatedManifest: String  
AssociatedSNC: String  
}

**SNC**{  
Scripts  
Notebooks  
ConfigFiles  
}
 
 
**SystemClass** {  
CurrentUser: userClass  
CurrentTime:String  
UserLists:hashmap<userListClass>  
 
*Login()  
CreateNewUser()  
DeleteUser()  
AssociateProjects()  
AssociateSNCToManifest()  
AssociateDatasetToManifest()  
UploadDataSet()  
DownloadInfo()  
Save()  
BrowseManifest()  
SearchOnManifest()  
ContributeToExistingDataset()  
CreateGenericJupyterHubInstance()  
CreateSpecificJupyterHubInstance()  
GenerateUploadManifest()  
SpawnJHInstance()  
SortResults()*  
}

**QueryResultClass**{  
Manifests:hashmap<ManifestClass>  

*DisplayResults();*  
}
