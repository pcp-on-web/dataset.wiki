To the propose of merging both datasets Helmsted and Leipzig Professor Catalog we execute the following tasks:

To perform this task it was required first to align both ontologies.
The full property alignment is available at https://docs.google.com/spreadsheets/d/1fQ3n50U2yRLyvEBAMbKUHgtBbb6Bk3dSKhDcNS0qv6o/edit?usp=sharing.
Ater the alignment, the properties and/or classes with equal names or without alignment were automatically shifted to a new namespace (http://purl.org/pcp-on-web/ontology#).
Therefore, it was required to create the properties/classes without alignment from Helmsted dataset because the ontology was not publicly available accessible. 

Few properties and classes were renamed in order to standardize the use of English, or to made their names express better its use the full list of created and/or renamed properties and classes are given below:
 
### Properties

| Original  | Renamed |
| ------------- | ------------- |
|http://uni-helmstedt.h### ab.de/cph/model/dedicatee    | http://purl.org/pcp-on-web#dedicatedTo     |
|http://uni-helmstedt.hab.de/cph/model/documentBody | http://purl.org/pcp-on-web#faculty          |
|http://uni-helmstedt.hab.de/cph/model/gratulant    | http://purl.org/pcp-on-web#well-wisher      |
|http://uni-helmstedt.hab.de/cph/model/lecture      | http://purl.org/pcp-on-web#lecturer         |
|http://uni-helmstedt.hab.de/cph/model/page         | http://purl.org/pcp-on-web#folio            |
|http://uni-helmstedt.hab.de/cph/model/forename_lat | http://purl.org/pcp-on-web#latinForename    |
|http://uni-helmstedt.hab.de/cph/model/surname_lat  | http://purl.org/pcp-on-web#latinSurname     |
|http://uni-helmstedt.hab.de/cph/model/hasMatrikel  | http://purl.org/pcp-on-web#hasEnrollment    |

### Classes

| Original  | Renamed |
| ------------- | ------------- |
|http://uni-helmstedt.hab.de/cph/model/Course    | http://purl.org/pcp-on-web#Lecture     |
