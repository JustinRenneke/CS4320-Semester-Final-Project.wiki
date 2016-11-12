## ***Browse Manifest***
Primary Author: Scott Wolcott  
Secondary Reviewer: Jakob Daugherty
### Description

Having searched for a keyword (see ***Search on Manifest*** use case), manifests containing that
keyword, and associated SNC files will be displayed with a brief description of said files. Simply put,
this use case displays the output of the query performed in the ***Search on Manifest*** use case of the
Manifest and SNC tables. These results will be displayed using a **QueryResultClass**.

### Functional Requirements

1. "Date Uploaded" will be differentiating factors for multiple sets of SNC files for the same data set.
Date Uploaded is a required column in the SNC table. See ***Generate/Upload Manifest*** use case.

### Technical Requirements

1. Button for "Download" for each dataset and SNC files. This button will call the *DownloadInfo*
method of the SystemClass

2. Sorting options (by date, by relavence). Users should be able to sort by any column value.
Buttons/links for sorting should call the *SortResults* method of the SystemClass, which will sort the
existing query results and redisplay them using the **QueryResultClass**. 

### Primary Actors

1. Researchers

2. Students

3. Data scientists

4. System admins In this use case, all actors have the same prividges, so they will be modelled as
one actor and require only the **UserClass** superclass.

### Pre Conditions

1. User has searched for manifests. This use case is only concerned with displaying and
manipulating results of a query that has already been performed in the ***Search on Manifest*** use
case.

### Main Success Scenario

All datasets whose manifests contained searched keywords and corresponding SNC files are
displayed with options to view and test files. That is, the success state of the 
***Search on Manifest*** use case has been displayed using the the **QueryResultClass** 
and the results are sortable using *SortResults* method of the **SystemClass**.

### Failed End Condition

No manifests were found and thus none are displayed.

### Trigger

***Search on Manifest*** use case reaches successful end condition.

### Dependent Use Cases

  * ***Search on Manifest***