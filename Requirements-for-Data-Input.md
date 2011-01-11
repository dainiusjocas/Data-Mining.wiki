This page will describe how data input file should be prepared for clustering with our applications.

In genaral, data should be simple text and the way it should be formated is very similar to CSV (Comma Separated Values) because all the values should be separated with comma. Name and type of the file has no special requirements but it should be supported at least by Your OS.

**NOTE: You must not use spaces to separate values!**

==Structure of file

* In the first line of file you should write the names of the attributes of tuples (Names can be choosen freely);
* In the second line you should write types of the attributes of tuples (application supports two types of data: "Nominal", "Numeric");
* In all other lines you should write your data: one line - one tuple.

**NOTE: the order of names and types of attributes of tuples should be the same as they are in the tuples. Othervise program wiil not work!** 

==Example

This example shows how 3D data should be written into file.

```text
x,y,z
Numeric,Numeric,Numeric
0,0,0
1,2,3
1,1,1
2,2,2
```
