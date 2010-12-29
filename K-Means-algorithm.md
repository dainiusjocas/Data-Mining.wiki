This page describes what are the purposes and usage details of ruby implementation of K-Means algorithm.
Purpose
Algorithm is used for clustering datasets. Cluster in this case means set of tuples that are more related one to another than to any other tuples that are in other clusters. Dataset is a set of tuples. Sometimes is good to have dataset divided into strongly related subsets (e.x. two types of cars grouped into sport cars or SUVs). In this case clustering can be useful if you don't have time to assign class to every car - just cluster all cars by mass, size, horsepowers into two clusters and you have all your cars divided into two groups from which one is probably consisted of sport cars and another is consisted of SUVs.
Usage of program
To run program you need some preparation:
* to prepare your dataset;
* decide where to write results;
* how many clusters do you need;
* what is the beast way to measure distance between to tuples;
