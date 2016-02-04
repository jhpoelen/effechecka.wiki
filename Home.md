Welcome to the effechecka wiki!

Effechecka is a service that builds taxonomic checklists given spatial, taxonomic or trait constraints. 

## Components
Effechecka consists of four components:

1. [Effechecka Web Page](https://github.com/effechecka/effechecka.github.io). Interfaces with users. Technologies used include html, css, javascript, npm, and leaflet. Hosted at http://effechecka.org .
1. [Effechecka Web Service](https://github.com/jhpoelen/effechecka). The service allows to request and retrieve checklists. Technologies include scala, spray-can. Hosted on a server generously provided iDigBio. 
1. [Apache Cassandra](http://cassandra.apache.org). Used to store requests and checklists. Hosted on a server generously provided iDigBio. For more information about the Web API see: Effechecka [[API]].
1. [Apache Spark](http://spark.apache.org) + [iDigBio Spark Job](https://github.com/idigbio-api-hackathon/idigbio-spark). Used to sift through large occurrence archives to collect and store requested checklists. Hosted on a server generously provided iDigBio. 

As of Jan 2016, the Web Service, Cassandra and Apache Spark run in a [Apache Mesos](http://apihack-c18.idigbio.org:5050) cluster with [Marathon](http://apihack-c18.idigbio.org:8082/). Some [cluster notes](https://github.com/gimmefreshdata/freshdata/wiki/cluster-notes) for setup notes and [marathon job config](https://github.com/jhpoelen/effechecka/blob/master/marathon.json) to show how to launch a long running task in a cluster.

![](https://raw.githubusercontent.com/jhpoelen/effechecka/master/assets/checklistGenerationProcess.dot.png)


## similar projects
### Map of Life
[Map of Life](http://mol.org) [[1](http://dx.doi.org/10.1016/j.tree.2011.09.007)], aka MappingLife, provides a tool called [Species by location or Species List Tool](http://map.mol.org/lists). The technology stack is Google App Engine (proprietary), Google Earth Engine (proprietary) and CartoDB (proprietary cloud service built on PostGIS). Map of Life data statistics indicate that it contains a bunch of occurrence data  (~380M records, ~930k species, includes GBIF, eBird as well as other [data sources](http://mol.org/about/data-stats)). Taxon names seem to be *linked to wikipedia by name*, not sure about links to taxonomic web resources. 

Taxon lists can be generated from a point/radius and a short lists of higher taxonomic ranks: Birds, "NA" Freshwater Fishes, "NA" Reptiles, Amphibians and Mammals. For some reason, GBIF is not included in the search results. Also, the result can be downloaded as a csv file. It wasn't clear whether the service can be invoked programmatically using a web data api. 

At time of writing, the GitHub repository at https://github.com/MapofLife seems to have a variety of repositories with ranging activity levels (e.g. https://github.com/MapofLife/vernacular-names seems to be active (last commit in June 2015), while others like https://github.com/MapofLife/MOL haven't seen any activity for about a year (last commit in May 2014). 

[1] Jetz, W., McPherson, J.M. & Guralnick, R.P., 2012. Integrating biodiversity distribution knowledge: toward a global map of life. Trends in Ecology & Evolution, 27(3), pp.151–159. Available at: http://dx.doi.org/10.1016/j.tree.2011.09.007 .

## Vascan by Canadensis
The Vescan allows for creating checklists of by plant groups, regions (restricted to Canada, Greenland or Saint Pierre and Miquelon), and habits (e.g. vine, scrub, tree).

See http://data.canadensys.net/vascan/checklist . 

## eBird Places
Provides bird species list for given administrative area http://ebird.org/ebird/places?yr=all&m= .

## iNaturalist places
Provides a species guide for a specific location. http://www.inaturalist.org/places .

