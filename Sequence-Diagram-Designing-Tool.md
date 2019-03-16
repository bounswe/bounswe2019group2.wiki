This is a short tutorial on easily creating sequence diagrams.<br>

sequencediagram.org has an easy to use structure for diagram creation.<br>

You should basically type simple commands to build your diagram. Commands are shown in the diagram in the order. you type them.<br>

Simple commands you may need for a basic sequence diagram:<br>
1. title X : Makes the title "X".
2. activate X: Activates lifetime of an entity(in this case X). Should use "deactivate" to end its lifetime.
3. X->Y:message : Draws a simple line from X to Y to depict a message. 
4. X-->Y:message: Draws dashed lines from X to Y to show the message.
5. ```alt case1 commands``` <br> ```else case2 commands``` <br> ```end```: This is a fragment structure, in order to depict conditional structures.<br>
6. Comments: use # in the beginning of the line. <br>
That's all we may need for building the sequence diagrams of our UML design! <br>


Short example:
![example](https://user-images.githubusercontent.com/29640736/54475433-597cdb00-4802-11e9-9a2c-054c0b1fe556.png)

