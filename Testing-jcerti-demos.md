### Table of contents

1. [One federate using TAR, the rtig is launched by the user ](#oneFederate)
2. [One federate using TAR, the rtig is launched automatically by the federate ](#oneFederateRTI)
3. [A Sender and a Receiver Federates using TAR, the createFederation service uses a String](twoFederatesString)

## <a name="testingJcerti"></a>Testing jcerti in one computer (localhost) using HLA 1516

In src_test/certi1516e there some tests with one or two federates, using NER or TAR time management, etc.

**Important**: Make sure the XML file with the information from the FOM (objects and attributes) is in $HOME/pthla/hla1516e/certi4-0.0/share/federations, or add the the directory where the XML is to $CERTI_FOM_PATH, as explained 
[here](https://wiki.eecs.berkeley.edu/icyphy-hla/Main/CERTI#Where_does_the_RTIG_seek_for_the_FED_file_or_XML_file.3F).

### <a name="oneFederate"></a>One federate using TAR, the rtig is launched by the user 

See src_test/certi1516e/OneFederateTAR/OneFederateTAR/OneFederateTAR.java with uav.xml.

* Open two terminals. If you did not source myCERTI_env.sh in your $HOME/bash_profile (~/.bashrc on Linux), run in each terminal the command:

```console
source $HOME/pthla/hla1516e/certi-tools/share/scripts/myCERTI_env.sh
```

Notice that after running myCERTI_env.sh, $CERTI_HOST=localhost

* Go to the first terminal and execute the middleware RTIG:
```console  
  rtig 
```
The following message appears:
```console
CERTI RTIG 4.0.0 - Copyright 2002-2018  ONERA & ISAE-SUPAERO
This is free software ; see the source for copying conditions. There is NO
warranty ; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

CERTI RTIG up and running ...
```

* Go to second terminal and type
```console
  cd $HOME/pthla/jcerti
  ant -DtimeStep=2   -DupdateTime=1 -Dlookahead=0.5 oneTAR-run
```
The following message appears in the terminal:

```console
Buildfile: /Users/j.cardoso/logiciels/jcerti/br_jcerti1516e/jcerti/build.xml

build:

create-jar:

test-clean:
   [delete] Deleting directory /Users/j.cardoso/logiciels/jcerti/br_jcerti1516e/jcerti/build/class_test
   [delete] Deleting directory /Users/j.cardoso/logiciels/jcerti/br_jcerti1516e/jcerti/build/report_test

(...)
 warning: [deprecation] createFederationExecution(String,URL) in CertiRtiAmbassador has been deprecated
(...)
     [java] INFOS:      1. Get a link to the RTI
(...)
     [java] sept. 24, 2020 10:06:56 PM certi1516e.OneFederateTAR.OneFederateTAR runFederate
     [java] INFOS:      6.1 TAR with time = 2.0
     [java] sept. 24, 2020 10:06:56 PM certi1516e.OneFederateTAR.OneFederateTAR$MyFederateAmbassador timeAdvanceGrant
     [java] INFOS:      6.2 TAG with time = 2.0
     [java] sept. 24, 2020 10:06:57 PM certi1516e.OneFederateTAR.OneFederateTAR runFederate
(...)
     [java] INFOS:      7 Resign federation execution
     [java] sept. 24, 2020 10:07:10 PM certi1516e.OneFederateTAR.OneFederateTAR runFederate
     [java] INFOS:      8 Destroy federation execution - nofail
     [java] sept. 24, 2020 10:07:10 PM certi1516e.OneFederateTAR.OneFederateTAR runFederate
     [java] AVERTISSEMENT: Federation destroyed by this federate
     [java] sept. 24, 2020 10:07:10 PM certi1516e.OneFederateTAR.OneFederateTAR runFederate
     [java] INFOS:      9 Disconect from the rti

BUILD SUCCESSFUL
Total time: 17 seconds
```

### <a name="oneFederateRTI"></a> One federate using TAR, the rtig is launched automatically by the federate

See src_test/certi1516e/OneFederateTAR/OneFederateTARrti/OneFederateTARrti.java with uav.xml.

Check if there is a rtig running:
```console  
  ps -ax | grep rtig 
```
If there is a rtig running, kill it: 
```console  
  pkill rtig 
```
In a terminal, go to jcerti directory and run the federate:
```console  
  cd path-to-jcerti/jcerti
  ant -DtimeStep=2   -DupdateTime=1 -Dlookahead=0.5 oneTAR_RTI
```
The output in the terminal is almost the same, but now there is another step "0"; notice that step 9 also kills the launched rtig:
```console 
     (...)
     [java] INFOS:      0. Launches the RTI
     [java] 
     [java] sept. 24, 2020 10:44:52 PM certi1516e.OneFederateTAR.OneFederateTARrti runFederate
     [java] INFOS:      1. Get a link to the RTI
(...)
    [java] INFOS:      9 Disconect from the rti and kill the RTIG (if launched by this federate.
```

### <a name="twoFederatesString">A Sender and a Receiver Federates using TAR, the createFederation service uses a String. 

See src_test/certi1516e/StringFddName (UavReceive.java and UavSend.java).

* Open three terminals. In the first one, launch the rtig:
```console  
  rtig 
```
* Go to second terminal and type
```console
  cd path-to-jcerti/jcerti
  ant -DtimeStep=2   -DupdateTime=1 -Dlookahead=0.5 UAVSend_1516e_StringFddName
```
Don't press Enter yet!

* Go to third terminal and type
```console
  cd path-to-jcerti/jcerti
  ant -DtimeStep=2   -DupdateTime=1 -Dlookahead=0.5 UAVReceive_1516e_StringFddName
```

Now go back to the second terminal and press Enter. The simulation starts.

Notice in the message in the terminal, that the federate tries to launch a rtig, but the it will use the one launched by the user. If you kill the rtig before launching the first federate, then the federate successfully launches the rtig.


```console
     (...)
     [java] INFOS:      0. Launches the RTI
     [java] 25041 ttys001    0:00.01 rtig
     [java] WARNING : Expected to launch a new RTIG, but one is running already. We will use this one. To launch a new RTIG with the test, kill the process before launch the test.
     (...)
     [java] INFOS:      9 Disconect from the rti
     [java] The rtig cannot be killed by this federate since it did not created it.

```