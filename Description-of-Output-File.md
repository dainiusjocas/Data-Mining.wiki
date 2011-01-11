This page describes output file of our clustering application.

In general, output file is formated very similar to the input [[file|Requirements for Data Input]], but has some differences. The output also depends on which algorithm you are using but for both algorithms the beginning of the document is the same.

##Common part

Common part for both k-means and dbscan algorithms is at the begining of the output file in the following order:

* In the first line there are names of the attributes of tuples given in the input file;
* In the second line there are types of the attributes of the tuples given in the input file;
* In next lines there are tuples where their values are separated with comma **but there are one comma more than in the line of names or types**. The reason of this is that after this comma is written another number which is the identifier of cluster. 

Identifiers of clusters are numbers starting from 0 to the ```[number_of_clusters]``` parameter minus 1 you provided to the program.

##K-means

With k-means algorithm at the end of the file three blocks of additional information in the following order.

* In the first block there are sizes of clusters described. E.g. ```Cluster number 2 has 7 elements```.
* In the second block there are description of mean values of every cluster. E.g. ```Mean values of cluster nr 3 is 15.643 35.500 43.357 ```. If type of attribute of tuple if "Numeric" then the mean value is some float number and if the type is "Nominal" then the mean value is the most frequent value of cluster.
* In the third block there is the information about the execution time of the clustering. E.g. ```Duration of execution of algorithm was 0.062263 seconds```.

##DBSCAN 

With dbscan algorithm at the end of the file you get two blocks of information in the following order.

* In the first block there are sizes of clusters described. E.g. ```Cluster number 2 has 7 elements```. NOTE: Cluster nr 0 always contains outlier tuples.
* In the second block there is the information about the execution time of the clustering. E.g. ```Duration of execution of algorithm was 0.062263 seconds```.