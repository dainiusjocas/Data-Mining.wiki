This page will explain you how to use k-means algorithm implementation.
Basically you can run application by typing into shell command:
```text
ruby main.rb [input_file] [output_file] k_means [number_of_clusters] [distance_level]
```
Where:
* [input_file] - the file where you keep the tuples for clustering. P.S. About the structure of the file there will be another page.
* [output_file] - file where you'll get clusterized dataset. About structure of the output file there will be another wiki page.
* k-means - the name of algorithm
* [number_of_cluster] - number how many clusters you want to have. Minimum is 1.
* [distance_level] - number which tells the program what kind of distance to count (e.g. 1 - manhatann, 2 - euclidean, and so on)