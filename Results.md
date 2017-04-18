On running the file tcp-variants-comparison.cc for both limited slow start and slow start, following results were obtained-
1. For Slow Start :  
   Flow 0 (10.0.1.1 -> 10.0.2.2)  
     Tx in Bytes : 7160380  
     Rx in bytes : 7075708  
     Throughput = 1.79349 Mbps    


   Flow 1 (10.0.2.2 -> 10.0.1.1)  
     Tx in Bytes : 502012  
     Rx in Bytes : 501284  
     Throughput = 0.127254 Mbps


2. For Limited Slow Start :     
   Flow 0 (10.0.1.1 -> 10.0.2.2)    
     Tx in Bytes : 6773868  
     Rx in bytes : 6728396  
     Throughput = 1.70548 Mbps

  
   Flow 1 (10.0.2.2 -> 10.0.1.1)  
     Tx in Bytes : 475076  
     Rx in Bytes : 474296  
     Throughput = 0.120411 Mbps  



   
    