The errors bellow appeared in the cited situations. If an error appears in a new situation, or is a new error, please report to cardoso@isae.fr.

 
1. **Message**: 
`error: unmappable character for encoding ASCII`  
*When*: compiling jcerti, or running a jcerti demo  
*Solution*: Open a terminal, and type the command  
```console
export JAVA_TOOL_OPTIONS=-Dfile.encoding=UTF8
```
2.  **Message**:
`xml ...`  _FIXME_ put the whole message.  
*When*: compiling certi  
*Solution*: You need do install libxml2-dev


3. **Message**:
`CERTI RTIG aborted with a Network Error: [Cannot bind UDP SocketAddress already in use].`  
*When*: launching the rtig  
*Solution*:  check the number of the rtig proces `ps -ax | grep rtig` and kill it.

4. **Message**: "RTIinternalError: Connection to RTIA failed"
<a name="connectionToRtia"></a>
```console
      [java] Exception in thread "main" hla.rti1516e.exceptions.RTIinternalError: Connection to RTIA failed. libRTI: Network Read Error
      [java]     at certi.rti1516e.impl.CertiRtiAmbassador.connect(CertiRtiAmbassador.java:304)
      [java]     at certi.rti1516e.impl.CertiRtiAmbassador.connect(CertiRtiAmbassador.java:334)
      [java]     at certi1516e.EvokeMCmin.UavSend.runFederate(UavSend.java:120)
      [java]     at certi1516e.EvokeMCmin.UavSend.main(UavSend.java:292)
 ```
This exception can be raised in different situations  
*When*: launching a first federate   
*Reasons*: 1. the rtig was not launched, or 2. the rtig was launched but the CERTI variables were not correctly set.    
*Solution*: If needed, kill the rtig, source certi/share/scripts/myCERTI_env.sh and launch the rtig process (before launching the federate). 

Remark: jcerti provides the executeRTIG() method that allow the federate to launch the rtig. See demo
[FixedArray](https://github.com/hla-certi/jcerti1516e/blob/br_jcerti1516e/src_test/certi1516e/FixedArray/UavReceive.java).  

5. **Message**: "RTIinternalError"
<a name="RTIinternalError"></a>
```console
      [java] Exception in thread "main" hla.rti1516e.exceptions.RTIinternalError:
      [java]     at certi.rti1516e.impl.CertiRtiAmbassador.translateException(CertiRtiAmbassador.java:4171)
      [java]     at certi.rti1516e.impl.CertiRtiAmbassador.processRequest(CertiRtiAmbassador.java:3948)
      [java]     at certi.rti1516e.impl.CertiRtiAmbassador.joinFederationExecution(CertiRtiAmbassador.java:792)
      [java]     at certi1516e.StringFddName.UavReceive.runFederate(UavReceive.java:169)
      [java]     at certi1516e.StringFddName.UavReceive.main(UavReceive.java:305)
```
*When*:   TBD  
*Reason*:  TBD  
*Solution*: TBD. 


6. **Message**: "NameNotFound"
<a name="NameNotFound"></a>
```console      
      [java] Exception in thread "main" hla.rti1516e.exceptions.NameNotFound: IntegerAttribute
      [java]     at certi.rti1516e.impl.CertiRtiAmbassador.translateException(CertiRtiAmbassador.java:4144)
      [java]     at certi.rti1516e.impl.CertiRtiAmbassador.processRequest(CertiRtiAmbassador.java:3948)
      [java]     at certi.rti1516e.impl.CertiRtiAmbassador.getAttributeHandle(CertiRtiAmbassador.java:3362)
      [java]     at certi1516e.FixedRecord.UavReceive$MyFederateAmbassador.initialize(UavReceive.java:368)
      [java]     at certi1516e.FixedRecord.UavReceive.runFederate(UavReceive.java:183)
      [java]     at certi1516e.FixedRecord.UavReceive.main(UavReceive.java:315)
 ```
*When*: Running a federate  
*Reason*: The atribute or class name is not described in the FDD or FED file  
*Solution*: Fix the FDD or FED file.


