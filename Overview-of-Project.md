# Welcome to the ns-3-dev-git-limited-slow-start wiki!

## Project Overview
* Project - Implementation of Limited Slow Start in ns-3
* Students - Shruti Singala,Saranya,Neha.M
* Mentors - Mohit P. Tahiliani , Ankit Deepak
* Abstract - 

>Limited Slow-Start is an optional mechanism for limiting the number of segments by which the congestion window is increased for one window of data during slow-start, to improve performance of TCP connections with large congestion windows.


## Overview of Slow Start

## Overview of Limited Slow Start
>It is an optional modification to the slow start algorithm of TCP. It is proposed for a better performance of TCP  when the congestion window is large. The existing slow start algorithm might result in thousands of packet drops for TCP connections with large congestion windows(thousands or tens of thousands of MSSs(maximum segment size of the sender)). This happens because for a congestion window of that size each round trip time adds thousands of segments to the current size and the network can't handle that huge burst of packets. These huge number of drops will result in unnecessary retransmit timeouts. The TCP connection will enter into congestion avoidance phase and end up with a very small window size. It will take a huge number of round trip times for the TCP connection to recover its old congestion window size thus resulting in poor performance.
To solve this problem limited slow start uses an additional parameter called "max_ssthresh" along with "ssthresh" parameter of the original slow start algorithm. 
It modifies the slow start algorithm only when the congestion window "cwnd" value is greater than "max_ssthresh".   
  i.e    if cwnd <=max_ssthresh
          cwnd = cwnd + 1MSS for every ACK (same as in original slow start algorithm) 
      
 when    max_ssthresh < cwnd <= ssthresh the congestion window is increased by at most max_ssthresh/2 per rtt during slow start phase   
          
