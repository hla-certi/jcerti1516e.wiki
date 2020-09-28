The errors bellow appeared in the cited situations. If an error appears in a new situation, or is a new error, please report to cardoso@isae.fr.

 
1. **Message**: 
`error: unmappable character for encoding ASCII`  
*When*: compiling jcerti, or running a jcerti demo  
*Solution*: Open a terminal, and type the command  
```console
export JAVA_TOOL_OPTIONS=-Dfile.encoding=UTF8
```
2.  **Message**:
`CERTI RTIG aborted with a Network Error: [Cannot bind UDP SocketAddress already in use].`  
*When*: launching the rtig  
*Solution*:  check the number of the rtig proces `ps -ax | grep rtig` and kill it.

3. **Message**:
`xml ...`  _FIXME_ put the whole message.  
*When*: compiling certi  
*Solution*: You need do install libxml2-dev


