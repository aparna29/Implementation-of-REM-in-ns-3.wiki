## Project Overview

* **Project**: Implementation of Random Exponential Marking (REM) in ns-3
* **Students**: Aparna R. Joshi, Isha Tarte, Navya R. S. 
* **Mentors**: Mohit P. Tahiliani
* **Abstract**: REM is an active queue management algorithm like Random Early Detection (RED), but differs in the following aspects: 1. the way congestion is measured, and 2. how the measured congestion is related to the dropping probability. REM is implemented in ns-2, and this project aims to implement it in ns-3.
* **References**: 
1.  REM: Active Queue Management, Link: http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=923940
2.  ns-2 code: (../ns-2.35/queue/rem{.h, .cc})

## Weekly Progress

### 23 - 27 Feb 2017 : Theoretical analysis of REM and RED
<pre>
* Selection of project topic and discussion with the mentor about the project plan. 
* Thorough reading of the paper: "REM: Active Queue Management (http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=923940)". 
* Comparison between the theoretical aspects of RED and REM - measurement of congestion, how the congestion is measured in the probability function. 
* Identified the differences and similarities between the two AQMs.  
</pre>

### 28 Feb - 6 Mar 2017 : Understanding the ns-2 code of REM
<pre>
* Made a note of the different parameters used with their initial values.
* Went through the methods implemented in ns-2.
</pre> 

### 7 Mar - 10 Mar 2017 : Header file for REM in ns-3
<pre>
* Discussion with mentor on getting started with ns-3 for implementation of AQMs.
* Created a header file in ns-3 for REM taking RED and PIE as references.
</pre>