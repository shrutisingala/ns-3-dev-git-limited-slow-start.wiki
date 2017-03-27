# Welcome to the ns-3-dev-git-limited-slow-start wiki!

## Project Overview
* Project - Implementation of Limited Slow Start in ns-3
* Students - Shruti Singala,Saranya,Neha.M
* Mentors - Mohit P. Tahiliani , Ankit Deepak

### Abstract
Limited slow start is a variant of the slow start mechanism (which is implemented in ns-3). It has been proposed by Sally Floyd as an experimental algorithm in RFC 3742. It is a optional mechanism for limiting the number of segments by which the congestion window is increased for one window of data during slow-start, in order to improve performance for TCP connections with large congestion windows. When slow-start results in a large increase in the congestion window in one round-trip time, a large number of packets might be dropped in the network. This can result in unnecessary retransmit timeouts for the TCP connection. The TCP connection could end up in the congestion avoidance phase with a very small congestion window, and could take a large number of round-trip times to recover its old congestion window. This is where limited slow start can come into picture, limiting the increase of congestion window thereby not too many packets at one go.
Our project is aimed at implementing limited slow start in ns-3. 

## Overview of Slow Start

Slow Start is one of the four congestion control algorithms. It should be used by TCP sender to control the amount of outstanding data being injected into the network. According to RFC 2581, during slow start, a TCP increments cwnd by at most SMSS bytes for each ACK received that acknowledges new data.Whereas RFC 5681 recommends that TCP implementations increase cwnd, per cwnd += min (N, SMSS), where N is the number of previously unacknowledged bytes acknowledged in the incoming ACK. Slow start ends when cwnd exceeds ssthresh or when congestion is observed. The initial value of ssthresh MAY be arbitrarily high, but it may be reduced in response to congestion.



## Overview of Limited Slow Start
It is an optional modification to the slow start algorithm of TCP. It is proposed for a better performance of TCP  when the congestion window is large. The existing slow start algorithm might result in thousands of packet drops for TCP connections with large congestion windows(thousands or tens of thousands of MSSs(maximum segment size of the sender)). This happens because for a congestion window of that size each round trip time adds thousands of segments to the current size and the network can't handle that huge burst of packets. These huge number of drops will result in unnecessary retransmit timeouts. The TCP connection will enter into congestion avoidance phase and end up with a very small window size. It will take a huge number of round trip times for the TCP connection to recover its old congestion window size thus resulting in poor performance.
To solve this problem limited slow start uses an additional parameter called "max_ssthresh" along with "ssthresh" parameter of the original slow start algorithm. 


It modifies the slow start algorithm only when the congestion window "cwnd" value is greater than "max_ssthresh"     
  i.e      if cwnd <= max_ssthresh
  
            cwnd = cwnd + MSS (sender's maximum segment size) for every ACK arrived (same as in original slow start algorithm)  
      
 when    max_ssthresh < cwnd <= ssthresh 
    the congestion window is increased by at most ((max_ssthresh)/2) per rtt  during limited slow start   
This is done as follow:  
        For each arriving ACK in slow-start:    
      If (cwnd <= max_ssthresh)  
        cwnd += MSS;  
            else  
           K = int(cwnd/(0.5 max_ssthresh));  
           cwnd += int(MSS/K);  

i.e   During limited slow start,  
          cwnd is increased by 1/K MSS(sender's maximum segemnt size) for each ACK arrived  where K = int(cwnd/(0.5     max_ssthresh)) when it satisfies  the following condition: 

                max_ssthresh < cwnd <= ssthresh    
  
 Limited slow start takes log(max_ssthresh) rtts to reach a cwnd of max_ssthresh and
 
        log(max_ssthresh) + (cwnd - max_ssthresh)/(max_ssthresh/2) rtts for a 'cwnd' greater than max_ssthresh   
         
## Differences between Slow Start and Limited Slow Start

* Slow Start compares cwnd with only one parameter, i.e., ssthresh whereas Limited Slow Start compares it with two parameters, namely, ssthresh and max_ssthresh.
* Slow Start increases cwnd by 1 MSS(sender's Maximum Segment Size) when cwnd < ssthresh, on receiving every ACK, whereas in Limited Slow Start cwnd is increased in the same fashion as Slow Start when cwnd < max_ssthresh, but is increased by 1/K times MSS when cwnd > max_ssthresh and cwnd < ssthresh. 


###References

1. RFC 2581 - TCP Congestion Control
2. RFC 3742 - Limited Slow-Start for TCP with Large Congestion Windows

