# Using Link Discovery for Instance Matching

## Task Description
In this task, we use the Link Discovery Framework Limes [1] to align instances from both data sets, the Leipzig Professor Catalog and Helmsted.
The aim was to merge resource instances from Helmsted and Leipzig that refer to the same person.
In order to do that, we run the Limes framework using two configurations.
The first, using acceptance at 0.8, and, the second at 0.5 (configuration file [2]).
Both setups used instances for Person with the following attributes: name (rdfs:label), surname and forename.
The algorithm used was the unsupervised version of "wombat simple."


## Results

### The configuration with the highest acceptance rate (0.8) had the following result [3]:

<http://aditus.catalogus-professorum.org/lipsiensium/person/heinrichmatthiasheinrichs>	<http://uni-helmstedt.hab.de/cph/person/13084>	0.8164965809277261

That means that the instance leipzig:heinrichmatthiasheinrichs match the instance helmstedt:13084 in ~0.81.
Following, we manually checked the two instances, concluding that they both refer to different persons, see below.

leipzig:heinrichmatthiasheinrichs
<http://purl.org/pcp-on-web#surname> "Heinrichs"^^<http://www.w3.org/2001/XMLSchema#string> ;
<http://purl.org/pcp-on-web#forename> "Heinrich Matthias" ;
<http://www.w3.org/2000/01/rdf-schema#label> "Heinrich Matthias Heinrichs" .

helmstedt:13084
<http://uni-helmstedt.hab.de/cph/person/13084> <http://www.w3.org/2000/01/rdf-schema#label> "Andreas Heinrich Matthias" .
<http://uni-helmstedt.hab.de/cph/person/13084> <http://uni-helmstedt.hab.de/cph/model/forename> "Andreas Heinrich" .
<http://uni-helmstedt.hab.de/cph/person/13084> <http://uni-helmstedt.hab.de/cph/model/surname> "Matthias" .

As can be seen above, the instance can not refer to the same person as the surname and forename are not the same.

### The configuration with the lowest acceptance rate (0.5) had 1683 instances with acceptance rate above 0.5.

Analyzing manually the result, we did not find any instance that could be potentially aligned.

We also tried a full match using acceptance rate '1', but there was no instance of a person in both data sets that exactly match one another [6].

[1] http://aksw.org/Projects/LIMES.html

[2] https://github.com/pcp-on-web/helmstedt-leipzig-dataset/blob/master/dataset-aligment/spec.xml

[3] https://github.com/pcp-on-web/helmstedt-leipzig-dataset/blob/master/dataset-aligment

[4] https://github.com/pcp-on-web/helmstedt-leipzig-dataset/blob/master/dataset-aligment/professor_catalog_verynear_result.nt

[5] https://github.com/pcp-on-web/helmstedt-leipzig-dataset/blob/master/dataset-aligment/professor_catalog_near_result.nt

[6] https://github.com/pcp-on-web/helmstedt-leipzig-dataset/blob/master/dataset-aligment/professor_catalog_exact_result.nt

