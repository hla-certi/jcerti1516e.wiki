### Table of contents

1. [Introduction](#introduction)   
1.1. [CERTI environment variables](#certiEnv)  
1.2. [Eclipse: Using the same CERTI environment variables for the whole Java project](#eclipseFromTerminal)
2. [Setting environment variable in Eclipse (for one demo)](#settingEclipse)  
2.1. [Creating the jcerti project](#createAproject)  
2.2. [Setting the CERTI environment variables](#settingEnv)  
2.3. [Running a configuration](#running)


## <a name="introduction"></a>1. Introduction

There are two set of tests in jcerti:
* junit tests: path-to-jcerti/test,
* Java application tests: path-to-jcerti/src_test/certi1516e and path-to-jcerti/src_test/integrationTests<sup>[1](#footnoteIntegrationTests)</sup>.

The tests in path-to-certi/src_test can be run in a [terminal](https://github.com/hla-certi/jcerti1516e/wiki/Testing-jcerti-demos), with the command `ant`, or using Eclipse.

### <a name="certiEnv"></a>1.1. CERTI environment variables

The environment variable names needed for CERTI are: CERTI_HOME, CERTI_FOM_PATH<sup>[1](#footnoteCertiFomPath)</sup>,
PATH. For a MacOS, you need also LD_LIBRARY_PATH and DYLD_LIBRARY_PATH. If the federate will run in a computer *C1* different from the one where the rti is running, you need to set CERTI_HOST to *C1* (see [testing CERTI in 2 computers](https://wiki.eecs.berkeley.edu/icyphy-hla/Main/CERTI#Testing_CERTI_1516E_in_two_computers9)).

For setting the value of all CERTI environment variables, execute this command in a terminal:
```console
source path-to-certi_home/share/scripts/myCERTI_env.sh
```

Where `path-to-certi_home` is `$HOME/pthla/hla1516e/certi-tools` if you used the script [build-certi1516e.sh](https://github.com/icyphy/ptII/blob/master/org/hlacerti/build-certi1516e.sh).

### <a name="eclipseFromTerminal"></a>1.2. Eclipse: Using the same CERTI environment variables for the whole Java project

For the best of my knowledgement, there is no way to globally set environment variables in Eclipse (in a Mac at least).
However, you can have the set of all CERTI environment variables for the whole Java project by launching Eclipse in a terminal where you previously sourced myCERTI_env.sh:

```console
cd path-to-certi-source
source path-to-certi_home/share/scripts/myCERTI_env.sh
/Applications/Eclipse.app/Contents/MacOS/eclipse &
```
For running any demo, select the Java file in the Package Explorer, right-click on the file, choose Run as/ Java Application.
For example, if you select src_test.certi1516e.OneFederateTAR.OneFederateTARrti.java, the result appears in the Eclipse terminal is depicted in this  [figure](#output).

**Remark:** This solution is very simple, but has a drawback; if you change even one CERTI environment variable (CERTI_FOM_PATH, or worst, CERTI_HOME), then you need to close Eclipse, and repeat the procedure (source myCERTI_env.sh in a terminal, and launch Eclipse from the same terminal). This is not a user-friendly procedure if you are changing the code for example. In this case you may need to set the variables for one demo as presented in the sequel.

Make sure you have all needed libraries: Select jcerti in the Package Explorer, right-click, choose Build Path/ Configure Build Path. If you do not have the ones in this [figure](#libraries), add them.

<a name="libraries">
<figure>
  <img src="https://raw.githubusercontent.com/wiki/hla-certi/jcerti1516e/images/librairies.png" width="400" alt="" />
  <figcaption> </figcaption>
</figure>

## <a name="settingEclipse"></a>2. Setting environment variables in Eclipse (for one demo)

If your project is already created, skip the [item 2.1.](#createAproject).

### <a name="createAproject"></a>2.1. Create the jcerti project

Open Eclipse. Select the menu `File/New/ Java Project`. The [New Java Project](#createAproject2) window pops out:  choose a name for the project, here jcerti1516e, unset `Use default location`, and browse the source code of jcerti. Click `Finish`.

<a name="createAproject2">
<figure>
<img src="https://raw.githubusercontent.com/wiki/hla-certi/jcerti1516e/images/createAproject2.png" width="400" alt="" />
<figcaption> </figcaption>
</figure>

### <a name="settingEnv"></a>2.2. Setting the CERTI environment variables

In the Package Explorer, select `src_test.integrationTests.StringFddName.CreateFederation.java` and do a right click. The following
[window](#runConfiguration) pops-out:

<a name="runConfiguration">
<figure>
<img src="https://raw.githubusercontent.com/wiki/hla-certi/jcerti1516e/images/runConfiguration.png" width="600" alt="" />
<figcaption> </figcaption>
</figure>


Select `Run as/ Run configurations`. The following [window](#newConfiguration) pops out; chose `Java Application`, then click on the icon  `New Configuration`.

<a name="newConfiguration">
<figure>
<img src="https://raw.githubusercontent.com/wiki/hla-certi/jcerti1516e/images/newConfiguration.png" width="500" alt="" />
<figcaption> </figcaption>
</figure>

The following
[window](#newConfiguration)
pops-out:

<a name="settingTestName">
<figure>
<img src="https://raw.githubusercontent.com/wiki/hla-certi/jcerti1516e/images/settingTestName.png" width="500" alt="" />
<figcaption> </figcaption>
</figure>

Click on the tab Environment,  select the New button, and fill the fields Name and Value for each CERTI environement variable as represented in this [figure](#newEnvVariable).
For example:

```
Name: CERTI_HOME
Value: /Users/j.cardoso/logiciels/CERTIversions/branchMac/certi-toolsMac
```
Click on OK button, then on Apply Button. 

<a name="newEnvVariable">
<figure>
<img src="https://raw.githubusercontent.com/wiki/hla-certi/jcerti1516e/images/newEnvVariable.png" width="500" alt="" />
<figcaption> </figcaption>
</figure>

Add all the environement variables listed [here](#certiEnv). For the variables to which you add a folder, you need to add `:${env_var:var-name}`. Below the value for var-name=PATH.

```
Name: PATH
Value: /Users/j.cardoso/logiciels/CERTIversions/branchMac/certi-toolsMac/bin:${env_var:PATH}
```
After adding all the environement variables, click the Run button.

### <a name="running"></a>2.3. Running a demo
First of all, select a Java file in the Package Explorer, e.g., src_test.certi1516e.OneFederateTAR.OneFederateTARrti.java, and add a configuration.
There are two ways for running a demo:
1. Menu Run/ Run configurations, choose the configuration name for the demo you want to run, and press the Run button, or
2. Select the Java file in the Package Explorer, right-click on the file, choose Run as/ Java Application.


[Here](#output) the output for a configuration of OneFederateTARrti.java. Notice the message "WARNING : Expected to launch a new RTIG...": Indeed, an rtig was launched by the user before run the demo. If you kill the rtig process, only  the message "Function execute RTIG" (with black letters) appears.

<a name="output">
<figure>
<img src="https://raw.githubusercontent.com/wiki/hla-certi/jcerti1516e/images/output.png" width=550" alt="" />
<figcaption> </figcaption>
</figure>

___
<a name="footnoteIntegrationTests">1</a>: Some tests in `path-to-jcerti/src_test/integrationTests` are the same as in the junit tests in `path-to-jcerti/test`, but they can be run as a Java Application.

<a name="footnoteCertiFomPath">2</a>: The path printed when executing   `myCERTI.sh` is only the one in `share/federations`. You need to add the folders that contains your FDD or FED files. Check with `echo $CERTI_FOM_PATH` the one you already exported.
