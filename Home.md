# This is a wiki for Assignment #GP4 in CO365
## Weekly Progress

### Week 1 : Theoretical analysis of REM and RED
<pre>
* Selection of project topic and discussion with the mentor about the project plan. 
* Thorough reading of the paper: "REM: Active Queue Management (http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=923940)". 
* Comparison between the theoretical aspects of RED and REM - measurement of congestion, how the congestion is measured in the probability function. 
* Identified the differences and similarities between the two AQMs.  
</pre>

### Week 2 : Understanding the ns-2 code of REM
<pre>
* Made a note of the different parameters used with their initial values.
* Went through the methods implemented in ns-2.
</pre> 

### Week 3 : Header file for REM in ns-3
<pre>
* Discussion with mentor on getting started with ns-3 for implementation of AQMs.
* Created a header file in ns-3 for REM taking RED and PIE as references.
</pre>

### Week 4 : cc file for REM in ns-3
<pre>
Implementation of the following functions:
* GetTypeId
* InitializeParams
* DoEnqueue
* DropEarly
* RunUpdateRule
* CheckConfig

</pre>

### Week 5 : Changes in cc file, example
<pre>
* Implementation of all the methods.
* Added an example file for REM.
</pre>

### Week 6 : Test Suite for REM
<pre>
* Created a test suite for REM and debugging.
* Added a documentation file for REM.
* Code clean up.
</pre>

### Todo List
<pre>
To Review:
* GetTypeId, InitializeParams, DoEnqueue, DropEarly and RunUpdateRule functions in rem-queue-disc.cc
* rem-example.cc
* rem-queue-disc-test-suite.cc
</pre>