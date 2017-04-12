## Week 1:
### (01/03/17 to 07/03/17) 
* Read the RFC 2581 - TCP Congestion Control  
* Read the RFC 3742 - Limited Slow-Start for TCP with Large Congestion Windows
* Compared and differentiated the original slow start algorithm with the limited slow start algorithm

___

## Week 2:
### (08/03/17 to 14/03/17)
* Identified the part of the code which implements slow start algorithm in ns-3  
* Identified the part of the code which implements slow start algorithm and limited slow start algorithm in ns-2  
* Understood that we have to implement a new TCP class for limited slow start in the file /src/internet/model/tcp-congestion-ops.cc  

___

## Week 3:
### (15/03/17 to 21/03/17)
* Read through all the documentation of ns-3 related to our project.
* Understood the coding style, naming, C++ language features and file layouts.
* Found out how to add extra attributes in the code. 
* Understood the main difference between implementation of slow start and its variants in ns3 and ns2 : 
     In ns2, a main method for limited slow start has been written, which is used to various tcp types like Tcp New Reno in their classes.
     Whereas, in ns3, a slow start method is written for each of the tcp variants seperately and not inherited.
* So, we will be first writing a method for limited slow start for tcp New Reno, which is the default Tcp type set in ns3.

___

## Week 4:
### (22/03/17 to 28/03/17)
* Coded


___

## Week 5:
### (29/03/17 to 04/04/17)
* Built ns-3 code for fifth.cc and tcp-variants-comparison.cc


___

## Week 6:
### (05/04/17 to 11/04/17)
* Generated gnuplots for fifth.cc


___

## Week 7:
### (12/04/17 to 18/04/17)
* Will enter updates soon


___
