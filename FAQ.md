## 1. Where the rtig looks for the FDD or FED file? 

The rtig seeks for the FDD or FED file in this order:

* In the directory where it was launched
* in the $CERTI_HOME/share/federations directory
* In all the directories appended to $CERTI_FOM_PATH. Put all the  FDD or FED files in a folder myFEDfiles and do:

```console
export CERTI_FOM_PATH=path-to-myFEDfiles:$CERTI_FOM_PATH
```
A good idea is put in the .bash_profile (macOS) or .bashrc (Linux), the following commands in *this order*:  
```console
source path-to-CERTI_HOME/share/scripts/myCERTI_env.sh
export CERTI_FOM_PATH=path-to-myFEDfiles:$CERTI_FOM_PATH
```

## 2. Why the rtig or rtia sometimes deadlocks? 

This may happen when running just one federation but it's quite unsual. However, it happens  when launching several batches of test using Ptolemy (around 1 out of 60). 
See [issue #57773: ](https://savannah.nongnu.org/bugs/?57773)
Possible deadlock in RTIA, possibly related to <NM_Synchronization_Point_Achieved>.  
A way to find the cause is have a batch of test using JCERTI tests. 

##  3. toURI.toURL or String in service createFederationExecution?  
_Or Running a federation with 1 or more computers:_ 

Up to commit 43ed97d4cd@br_jcerti1516e, a federation run successfully only if all federates were in a same computer. The reason is that the service createFederationExecution uses toURI.toURL. Indeed, Java API asks for toURI.toURL but CERTI uses String. Two new methods were implemented createFederationExecution(String executionName, String fddName) and joindFederationExecution that allows the federation execution over a network.
FIXME: talk about modules also

_For developers:_

* When using toURI.toURL: must declare an object RTIAmbassador
Used in: 
src_test/certi1516e: UavReceive, UavReceiveEvokeMCmin, UavSend, UavSendEvokeMCmin.
src_test/integrationTests: CreateFederation, TAR (Receiver, Send)
test/IntegrationTestsJunit: CreateFederation, DestroyFederation, JoinFederation, NMR (Receiver, Send), ResignFederation, TAR (Receiver, Send).
See remark 'Testing if a RTIG is running'.
* When using String: the corresponding message is CreationFederationExecution_V2.java. Must declare an object CertiRtiAmbassador (src.certi.rti.impl. CertiRtiAmbassador.java)
Used in: 
src_test/certi1516e: all files, except: UavReceive.java, UavReceiveEvokeMCmin, UavSendEvokeMCmin. See remark R1 for OneFederateTARrti.java
src_test/integrationTests: all files, except: ExecuteRTIG/ExecuteRTTIGTest
test/IntegrationTestsJunit: only in NMR and NMRstringFDD 

## 4. Testing if a RTIG is running 

An effective way (but not efficient) to check if a RTIG is running, is try to launch it, and check for the error message  
`CERTI RTIG aborted with a Network Error: [Cannot bind UDP SocketAddress already in use]`.  
The advantage is it is platform independent.

A more efficient way (but platform dependent) is launch a process `ps -ax | grep rtig`, whic is case senstive. This is the way it is implemented by now. Moreover, if there is another process with "rtig" in the name, it will consider that there is a process running, even if the rtig was not launched. It was the case for the federate launched by OneFederateTARrtig.java...

FIXME: ps -ax | grep rtig need to be replaced by "ps -ax | grep -i rtig". 
The "grep -w rtig" find the exact pattern, but  it is case sensitive.




