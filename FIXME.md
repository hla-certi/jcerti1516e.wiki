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
* b. Send is launched before Receive : the rtig is launched, but a exception is raised in Receiver ([Error Message 1](#mesg1))
    
  ### <a name="VariableArray"></a>  2.2. Federation with UAVReceive_1516e_VariableArray  and UAVSend_1516e_VariableArray:

* a. Receive is launched before Send: the rtig is launched, but a exception is raised in Send ([Error Message 1](#mesg1), UavSend.java:146 and UavSend.java:327)
* b. Send is launched : ([Error Message 2](#mesg2), UavSend.java:127 and UavSend.java:327)
     
 ### <a name="FixedArray"></a>  2.3. Federation with UAVReceive_1516e_FixedArray and UAVsend_1516e_FixedArray:

* a. Receive is launched before Send: the rtig is launched, but a exception is raised in Send ([Error Message 1](#mesg1), UavSend.java:140 and UavSend.java:320)
* b. Send is launched : ([Error Message 2](#mesg2), UavSend.java:121   and UavSend.java:320)

  ### <a name="FixedRecord"></a>    2.4. Federation with UAVReceive_1516e_FixedRecord and UAVSend_1516e_FixedRecord:

* a. Receive is launched before Send: the rtig is launched, but a exception is raised in Send ([Error Message 3](#mesg3))
* b. Send is launched : ([Error Message 3](#mesg3), UavSend.java:382,  UavSend.java:161 and UavSend.java:314)
    
 ### <a name="MinEvokeMCUAV"></a>     2.5. Federation with UAVReceive_1516e_MinEvokeMCUAV and UAVSend_1516e_MinEvokeMCUAV
* Same message whatever the federate is launched first: Send ([Error Message 2](#mesg2)) or  Receive ([Error Message 2](#mesg2), with UavReceive.java:141 and UavReceive.java:300).
      
<a name="mesg1"></a>
```console
      Error Message 1:
      [java] Exception in thread "main" hla.rti1516e.exceptions.RTIinternalError:
      [java]     at certi.rti1516e.impl.CertiRtiAmbassador.translateException(CertiRtiAmbassador.java:4171)
      [java]     at certi.rti1516e.impl.CertiRtiAmbassador.processRequest(CertiRtiAmbassador.java:3948)
      [java]     at certi.rti1516e.impl.CertiRtiAmbassador.joinFederationExecution(CertiRtiAmbassador.java:792)
      [java]     at certi1516e.StringFddName.UavReceive.runFederate(UavReceive.java:169)
      [java]     at certi1516e.StringFddName.UavReceive.main(UavReceive.java:305)
```

<a name="mesg2"></a>
```console
      Error Message 2:
      [java] Exception in thread "main" hla.rti1516e.exceptions.RTIinternalError: Connection to RTIA failed. libRTI: Network Read Error
      [java]     at certi.rti1516e.impl.CertiRtiAmbassador.connect(CertiRtiAmbassador.java:304)
      [java]     at certi.rti1516e.impl.CertiRtiAmbassador.connect(CertiRtiAmbassador.java:334)
      [java]     at certi1516e.EvokeMCmin.UavSend.runFederate(UavSend.java:120)
      [java]     at certi1516e.EvokeMCmin.UavSend.main(UavSend.java:292)
 ```
<a name="mesg3"></a>
```console
      Error Message 3:
      [java] Exception in thread "main" hla.rti1516e.exceptions.NameNotFound: IntegerAttribute
      [java]     at certi.rti1516e.impl.CertiRtiAmbassador.translateException(CertiRtiAmbassador.java:4144)
      [java]     at certi.rti1516e.impl.CertiRtiAmbassador.processRequest(CertiRtiAmbassador.java:3948)
      [java]     at certi.rti1516e.impl.CertiRtiAmbassador.getAttributeHandle(CertiRtiAmbassador.java:3362)
      [java]     at certi1516e.FixedRecord.UavReceive$MyFederateAmbassador.initialize(UavReceive.java:368)
      [java]     at certi1516e.FixedRecord.UavReceive.runFederate(UavReceive.java:183)
      [java]     at certi1516e.FixedRecord.UavReceive.main(UavReceive.java:315)
 ```

      
 

