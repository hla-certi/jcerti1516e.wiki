## <a name="testingJcerti"></a>Testing jcerti in one computer (localhost) using HLA 1516

jcerti provides some tests with one or two federates, using NER or TAR time management, etc.

**Important**: Make sure the XML file with the information from the FOM (objects and attributes) is in $HOME/pthla/hla1516e/certi4-0.0/share/federations, or add the the directory where the XML is to $CERTI_FOM_PATH, as explained 
[here](https://wiki.eecs.berkeley.edu/icyphy-hla/Main/CERTI#Where_does_the_RTIG_seek_for_the_FED_file_or_XML_file.3F).

### One federate using TAR 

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