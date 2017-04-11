## Week 1:

* Read the RFC 2581 - TCP Congestion Control  
* Read the RFC 3742 - Limited Slow-Start for TCP with Large Congestion Windows
* Compared and differentiated the original slow start algorithm with the limited slow start algorithm

___

## Week 2:

* Identified the part of the code which implements slow start algorithm in ns-3  
* Identified the part of the code which implements slow start algorithm and limited slow start algorithm in ns-2  
* Understood that we have to implement a new method for limited slow start in the file /src/internet/model/tcp-congestion-ops.cc  

___

## Week 3:

* Read through all the documentation of ns-3 related to our project.
* Understood the coding style, naming, C++ language features and file layouts.
* Found out how to add extra attributes in the code. 
* Understood the main difference between implementation of slow start and its variants in ns3 and ns2 : 
     In ns2, a main method for limited slow start has been written, which is used to various tcp types like Tcp New Reno in their classes.
     Whereas, in ns3, a slow start method is written for each of the tcp variants seperately and not inherited.
* So, we will be first writing a method for limited slow start for tcp New Reno, which is the default Tcp type set in ns3.

___

## Week 4:

* enter updates here...


___
