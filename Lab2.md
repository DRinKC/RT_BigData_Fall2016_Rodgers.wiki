# Lab Assignment #2
## Transformations and Actions for Spark

This lab involves using Spark to write two transformations and two actions on a given input text file. The input file has a sentence per line. The program maps each line to the character length of that line. It then filters out length values that are less than 11 characters long, and then samples 5 randomly without replacement. Finally, it outputs the sum of these values. 

Here is the diagram to better understand the workflow of the program:

[[https://github.com/DRinKC/RT_BigData_Fall2016_Rodgers/blob/master/Lab2/Lab2Diagram.png]]

This diagram shows the general importance of being able to filter a text file based on a given parameter, sampling that filtered data and performing an action. This simplified use case can be applied more generally to research that involves analyzing large amounts of raw data that probably requires some sort of filter/sampling process before it can be analyzed in a certain way.