Welcome to the jcerti1516e wiki!

JCERTI is the Java API for CERTI. In this repo, JCERTI is compliant with DoD HLA 1.3 and with IEEE 1516-v2010 or 1516E (Evolved). CERTI is an Open Source HLA RTI, written in C++, see [its official website.](http://savannah.nongnu.org/projects/certi)

As at the moment (Sept, 22, 2020), the master repo in the [JCERTI official website](http://git.savannah.gnu.org/cgit/certi/jcerti.git) is compliant only with DoD HLA 1.3. The repo here is the same as branch  [br_jcerti1516e](http://git.savannah.gnu.org/cgit/certi/jcerti.git/log/?h=br_jcerti1516e).

More information about CERTI and JCERTI can be found [here](https://wiki.eecs.berkeley.edu/icyphy-hla/Main/CERTI).

For running some small  demos shipped with jcerti, go directly 
[here](https://github.com/hla-certi/jcerti1516e/wiki/Testing-jcerti-demos).  
Some error messages are reported [here]().

CERTI and jcerti allow for different configurations.
In this  [figure](#allFederates1computer), the whole federation and the rtig are running in one computer. The dotted line indicates that the rtig can be automatically launched by a Java federate. In this [figure](#aFederatePerComputer),
the same federation is running over 4 computers: the rtig is launched by the user on host1 and each federate run in a different computer.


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