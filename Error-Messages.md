The errors bellow appeared in the cited situations. If an error appears in a new situation, or is a new error, please report to cardoso@isae.fr.

 
1. **Message**: 
`error: unmappable character for encoding ASCII`  
*When*: compiling jcerti, or running a jcerti demo  
*Solution*: Open a terminal, and type the command  
```console
export JAVA_TOOL_OPTIONS=-Dfile.encoding=UTF8
```
