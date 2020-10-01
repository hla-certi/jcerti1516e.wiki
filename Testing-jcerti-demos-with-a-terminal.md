### Table of contents

1. [Testing jcerti in one computer using HLA 1516](#testingJcerti1516)
  * [a. One federate using TAR, the rtig is launched by the user ](#oneFederate)
  * [b. One federate using TAR, the rtig is launched automatically by the federate ](#oneFederateRTI)
  * [c. A Sender and a Receiver Federates using TAR, the createFederation service uses a String](#twoFederatesString)
  * [d. Other jcerti tests in build.xml](#otherJcertiTests)

2. [Testing jcerti in one computer using HLA 1.3](#testingJcerti13)

## <a name="testingJcerti1516"></a>1. Testing jcerti in one computer (localhost) using HLA 1516

In src_test/certi1516e there some tests with one or two federates, using NER or TAR time management, etc.

**Important**: Make sure the XML file with the information from the FOM (objects and attributes) is in $HOME/pthla/hla1516e/certi4-0.0/share/federations, or add the the directory where the XML is to $CERTI_FOM_PATH, as explained 
[here](https://wiki.eecs.berkeley.edu/icyphy-hla/Main/CERTI#Where_does_the_RTIG_seek_for_the_FED_file_or_XML_file.3F).

### <a name="oneFederate"></a>a. One federate using TAR, the rtig is launched by the user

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

### <a name="oneFederateRTI"></a>b. One federate using TAR, the rtig is launched automatically by the federate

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
The output in the terminal (bellow) is almost the same as in [previous case](#oneFederate), but now there is another step "0" where the rtig is lauched by the federate; notice that step 9 also kills the launched rtig:
```console 
     (...)
     [java] INFOS:      0. Launches the RTI
     [java] 
     [java] sept. 24, 2020 10:44:52 PM certi1516e.OneFederateTAR.OneFederateTARrti runFederate
     [java] INFOS:      1. Get a link to the RTI
(...)
    [java] INFOS:      9 Disconect from the rti and kill the RTIG (if launched by this federate.
```

### <a name="twoFederatesString">c. A Sender and a Receiver Federates using TAR, the createFederation service uses a String.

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

Notice in the message in the terminal, that the federate tries to launch a rtig, but  it will use the one launched by the user. If you kill the rtig before launching the first federate, then the federate successfully launches the rtig.


```console
     (...)
     [java] INFOS:      0. Launches the RTI
     [java] 25041 ttys001    0:00.01 rtig
     [java] WARNING : Expected to launch a new RTIG, but one is running already. We will use this one. To launch a new RTIG with the test, kill the process before launch the test.
     (...)
     [java] INFOS:      9 Disconect from the rti
     [java] The rtig cannot be killed by this federate since it did not created it.
```

### <a name="otherJcertiTests"></a>d. Other jcerti tests in build.xml

In a terminal, launch the rtig. In another terminal, type:
```console
cd path-to-jcerti/jcerti
ant -DtimeStep=2   -DupdateTime=1 -Dlookahead=0.5 the-test
```
Where "the-test" can be the one of the tests below. For the tests with 2 federates, you need to open 2 terminals, as explained in [1.c.](#twoFederatesString).

1. src_test/integrationTests:
	* unitary tests: ExecuteRTIG, Connect, TAR_UrlFddName, CreateFederation_StringFddNam, CreateFederation_UrlFddName, JoinFederation_StringFddName,  JoinFederation_UrlFddName, ResignFederation_StringFddName,  ResignFederation_UrlFddName, DestroyFederation_StringFddName, DestroyFederation_URLFddName.
	* tests with 2 federates: TAR_StringFddName, TAR_UrlFddName, NMR_StringFddName, NMR_UrlFddName, NMR_StringFddName

Remark: The rtig can also be launched by the first federate. In this case, does not launch the rtig by hand.

2. src_test/certi1516e:
    * tests with one federate: 
        * a. oneTAR_RTI: rtig launched by the user or by the federate
        * b. oneTAR-run: only if rtig is launched by the user. This federate does not launch the rtig. 
    * tests with 2 federates (open the terminals as explained in [1.c.](#twoFederatesString)), OK if the rtig is launched by the user or by the federate:
        * a. (UAVReceive_1516e_StringFddName, UAVSend_1516e_StringFddName); 
        * b. (UAVReceive_1516e_UrlFddName, UAVSend_1516e_UrlFddName); 
        * c. (UAVReceive_1516e_Flex, UAVSend_1516e_Flex). 
    * tests with 2 federates (open the terminals as explained in [1.c.](#twoFederatesString)), OK only if the rtig is launched by the user; otherwise the following exceptions are raised:
        * a. (UAVReceive_1516e_VariableArray, UAVSend_1516e_VariableArray);  pb with 2nd federate, see "Variable Array and FixedArray" in [issue 3](https://github.com/hla-certi/jcerti1516e/issues/3).
        * b. (UAVReceive_1516e_FixedArray, UAVSend_1516e_FixedArray);  pb with 2nd federate, see "Variable Array and FixedArray" in [issue 3](https://github.com/hla-certi/jcerti1516e/issues/3).
        * c. (UAVReceive_1516e_FixedRecord, UAVSend_1516e_FixedRecord);  error NAME_NOT_FOUND,
        see "FixedRecord" in [issue 3](https://github.com/hla-certi/jcerti1516e/issues/3).
        * d. (UAVReceive_1516e_MinEvokeMCUAV, UAVSend_1516e_MinEvokeMCUAV):  the error [Connection to RTIA failed](https://github.com/hla-certi/jcerti1516e/wiki/Error-Messages) is expected since the rtig must be launched before the first federate.
        

## <a name="testingJcerti13"></a>2.Testing jcerti in one computer using HLA 1.3

* Open three terminals. If you did not source myCERTI_env.sh in your $HOME/bash_profile (~/.bashrc on Linux), run in each terminal the command:

```console
source $HOME/pthla/hla1516e/certi-tools/share/scripts/myCERTI_env.sh
```

* Go to the first terminal and execute the middleware RTIG:
```console  
  rtig 
```
The following message appears:
```console
CERTI RTIG 4.0.0 - Copyright 2002-2018  ONERA & ISAE-SUPAERO
(...)
CERTI RTIG up and running ...
```

* Go to second terminal and type (don't press ENTER!):
```console
  cd $HOME/pthla/jcerti
  ant UAVReceive-run 
```
The following messages appear in the terminal (don't press ENTER!):
```console
     (...)
     [java]         UAV-RECEIVE
     [java]      1. Get a link to the RTI
     [java]      2. Create federation - nofail
     [java]      3. Join federation
     [java]      4. Initialize Federate Ambassador
     [java]      5 Press Enter to Launch Federation (Sync Point)
```
* Go to third terminal and type
```console
  cd path-to-jcerti/jcerti
  ant UAVSend-run
```
The following messages appear in the terminal:
```console
     (...)
     [java]         UAV-SEND
     [java]      1. Get a link to the RTI
     [java] AVERTISSEMENT: Throwing exception: FEDERATION_EXECUTION_ALREADY_EXISTS
     [java] sept. 25, 2020 2:13:47 PM certi.UavSend runFederate
     [java] AVERTISSEMENT: Can't create federation. It already exists.
     [java]      2. Create federation - nofail
     [java]      3. Join federation
     (...)
     [java]      5. Set time management configuration (Regulator with lk=0.1 and Constrained)
     [java]      5 Wait for creator to Launch Federation (Sync Point) 
```
Now go back to the second terminal and press Enter. The synchronization point is achieved and the simulation starts.

```console
     [java]      6 RAV Loop
     [java]      6.1 TAR with time=1.0
     [java] Discover: HAF
     [java]      6.2 RAV with time=0.2
     [java]      --> Attribute: text 2
     [java]      --> Attribute: 3.1415927
     [java]      6.3 TAG with time=1.0
     (...)
```
