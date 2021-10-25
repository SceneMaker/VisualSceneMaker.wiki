The objective is to display a GUI button during an interaction with an virtual agent and get the information that this button has been pressed into the scene flow. The button press then could be used with the the Sceneflow to trigger an reaction of some sort.

 
## 1. In the project.xml and the class GUIExecutor and git it a name, e.g. "GUIManager". Then, add below a button feature to the list the GUIManager features.


```xml
<Plugin type="device" name="GUIManager" class="de.dfki.vsm.xtension.gui.GUIExecutor" load="true">
    <Feature key="S3_Okay_button" val="1200,1000,24,Proceed,Approval,userInput"/>
</Plugin>
 ```
> ### Format of the button feature feature 
```xml
<Feature key="name_of_feature" val="(position_on_the_screen),(Name appear on the button),(click_event_lable),(variable_assigned_to_assisng_click_event)"/>
```

 ## 2. Then add the below xml line in the Agent field in project.xml 

```xml
<Agent name="Okay" device="GUIManager">
      <Feature key="show" val="S3_Okay_button"/>
    </Agent>
```

Now you have created a button property in project protect property manager. It is time to use that in one of your scene flow

 ## 2. Creating a super node with button input 

1. Create a super Node (i.e S1) and name it accordingly. Example node name: User;presses;Proceed;Button
2. Navigate inside this super node, and then create a basic Node (i.e N10) and set it as start node. Then press + sign under "Edit Command Execution" field for the node.
3. Enter these commands: 
```userInput = ""```
```PlayAction("[Okay show]") ```
Initialize the userInput variable which will store the action value. Then PlayAction will execute the command to show the button
4. Then create another super node (i.e S7) and connect N10 to S7. S7 is a waiting state in the automata, meaning inside the super node create a basic node with a self connected node with a timeout edge (i.e 1000ms). This will loop in until the exit condition is met. 
5. Create another node (i.e N14) and then connect S7 with this node with an Interruptive edge and add the exit condition as: ```userInput == "Approval"```
6. Add N14 a command Execution by clicking + under "Edit Command Execution" and enter ```PlayAction("[Okay hide]")```

Congratulations, you have connected a super note which waits for a user input (button click) which can be integrated into your scene flow.

Additionally, you could use a css style sheet to edit the format of the button. Create a folder inside the directory where your project.xml is located and name it as css. Thereafter, place your style sheet inside css folder.  
