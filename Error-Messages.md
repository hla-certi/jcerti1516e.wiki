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

4. **Message**: "Connection to RTIA failed"
<a name="connectionToRtia"></a>
```console
      [java] Exception in thread "main" hla.rti1516e.exceptions.RTIinternalError: Connection to RTIA failed. libRTI: Network Read Error
      [java]     at certi.rti1516e.impl.CertiRtiAmbassador.connect(CertiRtiAmbassador.java:304)
      [java]     at certi.rti1516e.impl.CertiRtiAmbassador.connect(CertiRtiAmbassador.java:334)
      [java]     at certi1516e.EvokeMCmin.UavSend.runFederate(UavSend.java:120)
      [java]     at certi1516e.EvokeMCmin.UavSend.main(UavSend.java:292)
 ```
*When*: launching a first federate  
*Reason*: the federate does not use the executeRTIG() method  
*Solution*: launch the rtig process before launching the federate



