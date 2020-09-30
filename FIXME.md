Different FIXME to do in jcerti1516e

### Table of contents

1. [The README and build.xml are not coherent for the names of following demos:](#readmeBuild)

2. [Demos below need to be checked.](#checkDemos)
 * [2.1. StringFddName](#StringFddName)
 * [2.2. VariableArray](#VariableArray)
 * [2.3. FixedArray](#FixedArray)
 * [2.4. FixedRecord](#FixedRecord)
 * [2.5. MinEvokeMCUAV](#MinEvokeMCUAV)
 ## <a name="readmeBuild"></a>1. The README and build.xml are not coherent for the names of following demos:
 
README        | build.xml
 --------------- | -------------
 oneTARrtig-run     |  oneTAR_RTI
 MinEvokeMCUAVSend1516e-run | UAVSend_1516e_MinEvokeMCUAV
 UAVSend1516eString-run |  UAVSend_1516e_StringFddName
 UAVReceive1516eString-run |  UAVReceive_1516e_StringFddName
 UAVSend1516e-run | --
 UAVReceive1516e-run | -
 
 
 
 ## <a name="checkDemos"></a> 2. Demos below need to be checked.
 
 All them work when the rtig is launched by hand, but have some errors when the rtig is launched automatically by the first federate. Warning: this is not a necessary feature, and is not prioritary.
 
### <a name="StringFddName"></a> 2.1. Federation with UAVReceive_1516e_StringFddName (Receive) and UAVSend_1516e_StringFddName (Send):

* a. Receive is launched before Send: OK
* b. Send is launched before Receive : the rtig is launched, but a exception is raised in Receiver (Error [RTIinternalError](https://github.com/hla-certi/jcerti1516e/wiki/Error-Messages))
    
  ### <a name="VariableArray"></a>  2.2. Federation with UAVReceive_1516e_VariableArray  and UAVSend_1516e_VariableArray:

* a. Receive is launched before Send: the rtig is launched, but a exception is raised in Send (Error [RTIinternalError](https://github.com/hla-certi/jcerti1516e/wiki/Error-Messages), UavSend.java:146 and UavSend.java:327)
* b. Send is launched : Error ["Connection to RTIA failed"](https://github.com/hla-certi/jcerti1516e/wiki/Error-Messages), UavSend.java:127 and UavSend.java:327)
     
 ### <a name="FixedArray"></a>  2.3. Federation with UAVReceive_1516e_FixedArray and UAVsend_1516e_FixedArray:

* a. Receive is launched before Send: the rtig is launched, but a exception is raised in Send (Error [RTIinternalError](https://github.com/hla-certi/jcerti1516e/wiki/Error-Messages), UavSend.java:140 and UavSend.java:320)
* b. Send is launched : Error ["Connection to RTIA failed"](https://github.com/hla-certi/jcerti1516e/wiki/Error-Messages), UavSend.java:121   and UavSend.java:320)

  ### <a name="FixedRecord"></a>    2.4. Federation with UAVReceive_1516e_FixedRecord and UAVSend_1516e_FixedRecord:

* a. Receive is launched before Send: the rtig is launched, but a exception is raised in Send (Error [NameNotFound](https://github.com/hla-certi/jcerti1516e/wiki/Error-Messages))
* b. Send is launched : (Error [NameNotFound](https://github.com/hla-certi/jcerti1516e/wiki/Error-Messages), UavSend.java:382,  UavSend.java:161 and UavSend.java:314)
    
      

      
 

