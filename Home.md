# This is a wiki for Assignment #GP4 in CO365
## Weekly Progress

### Week 1 : Theoretical analysis of REM and RED (February 23 - 28, 2017)
- Selection of project topic and discussion with the mentor about the project plan. 
- Thorough reading of the paper: "[REM: Active Queue Management](http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=923940)". 
- Comparison between the theoretical aspects of RED and REM - measurement of congestion, how the congestion is measured in the probability function. 
- Identified the differences and similarities between the two AQMs.  

### Week 2 : Understanding the ns-2 code of REM (March 1 - 7, 2017)

- Made a note of the different parameters used with their initial values.
- Went through the methods implemented in ns-2.


### Week 3 : Header file for REM in ns-3 (March 8 - 14, 2017)

- Discussion with mentor on getting started with ns-3 for implementation of AQMs.
- Created a header file in ns-3 for REM taking RED and PIE as references.

### Week 4 : cc file for REM in ns-3 (March 15 - 21, 2017)
Implementation of the following functions:
- GetTypeId
- InitializeParams
- DoEnqueue
- DropEarly
- RunUpdateRule
- CheckConfig


### Week 5 : Changes in cc file, example, test suite for REM (March 22 - 28, 2017)
- Implementation of all the methods.
- Added an example file for REM.
- Created a test suite for REM and debugging.
- Added a documentation file for REM.
- Code clean up.

### Todo List

To Review:
- GetTypeId, InitializeParams, DoEnqueue, DropEarly and RunUpdateRule functions in rem-queue-disc.cc
- rem-example.cc
- rem-queue-disc-test-suite.cc

## Summary
Successfully completed the implementation of REM in ns-3

### List of files modified:
- `src/traffic-control/examples/wscript`
- `src/traffic-control/wscript`

### List of files newly added:
- `src/traffic-control/model/rem-queue-disc.cc`
- `src/traffic-control/model/rem-queue-disc.h`
- `src/traffic-control/examples/rem-example.cc`
- `src/traffic-control/test/rem-queue-disc-test-suite.cc`
- `src/traffic-control/doc/rem.rst`