Welcome to the jcerti1516e wiki!

## Introduction
JCERTI is the Java API for CERTI. In this repo, JCERTI is compliant with DoD HLA 1.3 and with IEEE 1516-v2010 or 1516E (Evolved). CERTI is an Open Source HLA RTI, written in C++, see [its official website.](http://savannah.nongnu.org/projects/certi)  

As at the moment (Sept, 22, 2020), the master repo in the [JCERTI official website](http://git.savannah.gnu.org/cgit/certi/jcerti.git) is compliant only with DoD HLA 1.3. The repo here is the same as branch  [br_jcerti1516e](http://git.savannah.gnu.org/cgit/certi/jcerti.git/log/?h=br_jcerti1516e).

## Installing certi on Linux or Mac
You need to install CERTI **_before_** installing jcerti!
[Here](https://wiki.eecs.berkeley.edu/icyphy-hla/Main/CERTI) you can find how install CERTI, run the billard demo, and other information.

## Installing jcerti on Linux or Mac

The instructions here are for $HOME/pthla/, but you can change the directory.

```console
cd $HOME/pthla/
git clone -b br_ptII_berkeley https://git.savannah.nongnu.org/git/certi/jcerti.git
cd jcerti
ant
```

The file jcerti.jar is at $HOME/pthla/jcerti/build/jar. 

## Running jcerti demos
You can find [here](https://github.com/hla-certi/jcerti1516e/wiki/Testing-jcerti-demos-with-a-terminal) how to run some jcerti demos in a terminal, and   [here](https://github.com/hla-certi/jcerti1516e/wiki/Running-jcerti-demos-with-Eclipse) using Eclipse.

## Error messages
Some error messages are reported [here](https://github.com/hla-certi/jcerti1516e/wiki/Error-Messages).

## Distributed simulation
CERTI and jcerti allow for different configurations.
In this  [figure](#allFederates1computer), the whole federation and the rtig are running in one computer. The dotted line indicates that the rtig can be automatically launched by a Java federate. The instructions for running this configuration are 
[here](https://wiki.eecs.berkeley.edu/icyphy-hla/Main/CERTI#Testing_CERTI_in_one_computer_.28localhost.29).

In this [figure](#aFederatePerComputer),
the same federation is running over 4 computers: the rtig is launched by the user on host1 and each federate run in a different computer. The instructions for running this configuration are 
[here](https://wiki.eecs.berkeley.edu/icyphy-hla/Main/CERTI#Testing_CERTI_in_two_computers).

<a name="allFederates1computer">
<figure>
  <img src="https://raw.githubusercontent.com/wiki/hla-certi/jcerti1516e/images/CERTIoneComputer.png" width="400" alt="" />
  <figcaption> </figcaption>
</figure>

<a name="aFederatePerComputer">
<figure>
  <img src="https://raw.githubusercontent.com/wiki/hla-certi/jcerti1516e/images/CERTIdifferentComputers.png" width="400" alt="" />
  <figcaption></figcaption>
</figure>


[comment]: <> ( [[images/CERTIoneComputer.png]] )

## Ptolemy federates

The Ptolemy-HLA co-simulation framework (called hlacerti in Ptolemy tree) leverages two open source tools: Ptolemy II and HLA/CERTI. It allows to distribute the execution of a Ptolemy model by using the HLA standard (implemented by jcerti), and is a easy way to produce a HLA federate in a Federation. For more information about the HLA-PTII co-simulation framework
see [here](https://wiki.eecs.berkeley.edu/icyphy-hla/Main/HomePage). Ptolemy-HLA demos are in $PTII/org/hlacerti in the development tree. 

