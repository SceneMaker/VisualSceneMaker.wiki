# Visual Scene Maker - How to write an extension

This sub-section of the developer's manual is dedicated on how to write extensions for Visual Scene Maker

## Basics

To create an extension for VSM, you should create a new gradle subproject in `plugins`.
Creating a sub-project means creating subdirectory `<pluginname>` with the following structure:

```
/plugins/
  pluginname/
    build.gradle
    lib/
    src/
      main/
        java/
          de/
            dfki/
              vsm/
                xtension/
                  pluginname/
                    MyExecutor.java
                    ... other java files
                    submodule/
                      ... other java files
```

(Pssst! Use this: `mkdir -p src/main/java/de/dfki/vsm/xtension/`)

where the `build.gradle` file looks like:

```
plugins {
    id 'java'
}

group 'de.dfki'
version '4.0.1'

sourceCompatibility = 11
// But if you develop a plugin that has to run also on Android, use this:
// sourceCompatibility = 1.8

repositories {
    mavenCentral()
}
dependencies {
    //
    // These are always needed
    testImplementation group: 'junit', name: 'junit', version: '4.12'
    implementation project(":plugins:extensionAPI")
    implementation project(":core")

    //
    // Other dependencies
    // https://mvnrepository.com/artifact/org.json/json
    implementation group: 'org.json', name: 'json', version: '20171018'

    // If the dependency is a jar, put it in a `lib` directory under the plugin folder
    implementation files("lib/morestuff.jar")
}
```

Then, add entries to `settings.gradle` (`include 'plugins:<pluginname>'`) and `build.gradle` (in dependencies: `implementation project(":plugins:<pluginname>")`). This is important to track dependencies, as extensions can introduce a lot of dependencies to the project.

Inside your subproject create a class that extends the class `ActivityExecutor`. Your IDE or compiler will ask you to implement the following methods.

```java
package de.dfki.vsm.xtension.charamelWs;

import de.dfki.vsm.runtime.activity.AbstractActivity;
import de.dfki.vsm.runtime.activity.executor.ActivityExecutor;

public class test extends ActivityExecutor {
    @Override
    public String marker(long id) {
        return null;
    }

    @Override
    public void execute(AbstractActivity activity) {

    }

    @Override
    public void launch() {

    }

    @Override
    public void unload() {

    }
}
```

The method `launch()` is called when a project is started (e.g., users click _play_ in the GUI). Use it to set up any background services you may need, such as network connections, external programs to communicate with or sensors.

The method `unload()` is invoked when a project is stopped (e.g., users click _stop_ in the GUI). Use it to free any resource you eventually allocated with _launch_.

The method `execute()` is called when your plugin gets activated by the scenescript. The `activity` parameter will provide `getName()` and `getActor()` which will return which activity has been activated and which character (instance of your extension) has activated it.
TODO more information about the activities

### RunTime plugins

There is also the possibility to define plugins by extending class `RunTimePlugin` (which is the superclass of `ActivityExecutor`). This kind of plugin must implement all of the above methods with the exception of `execute()`.
It means that RunTime plugins are not reactive to Agents' actions.
This kind of plugins are normally used to implement other kind of communication mechanisms (keyboard listeners, network listeners, ...) which can still read and set project variables at run time, but do not need the presence of agents.

Example:

    public final class KeyRunTimePlugin extends RunTimePlugin implements ExportableProperties, ExportableCompletion {
        ...
    }

## Execution dynamics

The method execute is invoked one or more times when a sentence is found inside a scene.

For example, consider:

```
scene @@ SceneBye
Anna: Bye [playAnim anim=wave]. Stay well, and hope to see [playAnim anim=point_forward] you soon.
```

1. The sentence is broken at punctuations and `execute()`called for each fragment.

   For example, with the previous sentence, the `execute`would be invoked **three** times and the following code:

   ```java
   public void execute(AbstractActivity activity) {
       mLogger.message("Agent '" + activity.getActor() + "' said: " + activity.getText());
   }
   ```

   would print:

   ```text
   Agent Anna said: Bye $7.
   Agent Anna said: Stay well,
   Agent Anna said: and hope to see $8 you soon.
   ```

As you can see, every accurrence of a command `[...]` has been substituted with a marker, whose format is decided in the `String marker(long id)` method. Every time a command is found, VSM invokes the marker with an incremental `id`.

## Plugin available fields

From the `ActivityExecutor` you have access to a couple of useful members:

```java
    // The runtime player
    protected final RunTimePlayer mPlayer;
    // The activity scheduler
    protected final ActivityScheduler mScheduler;
```

In adition, since `ActivityExecutor` is subclass of `RunTimePlugin`, you can also access:

```java
    // The system logger
    protected final LOGDefaultLogger mLogger = ... ;
    // The runtime project
    protected final RunTimeProject mProject;
    // The plugin's configuration
    protected final PluginConfig mConfig;
```

E.g., for logging stuff on the console, you can use:

    mLogger.{message | success | warning | failure} ()




## Hello World Extension

_This section is a copy from the <http://scenemaker.dfki.de> site and must be reviewed._

VisualScene Maker allows programmers to extend its functionality by creating new extensions. These extensions can range from simply printing a text in the console, to adding behavior to a robot.

To add a new extension in VSM, firstly, we need to add a new package to the `de.dfki.vsm.xtension`. Usually the name of the package is related to the name of the plugin we want to create, for example, if we are creating a new extension for the Baxter robot, our package path would look something similar to this: `de.dfki.vsm.xtension.baxter`.

The next step is to create a new Java class. This class must extend `ActivityExecutor` class. This would be the entry point to our extension. The class `ActivityExecutor` is an abstract class, which means that our newly created Java class needs to fulfill the contract establish by `ActivityExecutor`. This contract compel/forces us to define four functionalities:

1.  An identifier to our extension.

        public String marker(long id)

    Every time a new action is dispatched to our plugin, a new identifier is assigned to the action. This identifier is usually implemented as a concatenation of the custom string (usually '$') and the parameter id: return "$"+id;

2.  How to launch an external application.

        public void launch()

    Usually, our extension will communicate with external applications (eg., virtual characters, robots, a remote server, http server). These applications are usually not running all the time, and instead of executing them manually (starting the server, double click an GUI application, etc.), VSM execute them automatically for us. Before using our extension, VSM calls the `launch` function. In this function we define how we can start the external application. Have in mind that we have to explictely wait in the launch method until the external application is fully running before VSM executes any action.

3.  How to stop the external application.

        public void unload()
    
    Once VSM stops the execution, we should close the external application that was started by the launch method. In this function we specify how to kill it.

4.  What to do once an action (activity) arrives.

        public void execute(AbstractActivity activity)
        
    Every time an action to our extension is referenced, it goes throw the `execute` method. Therefore, inside this method, we implement what to do with received action.

Note: If your extension does not rely on any external application, the methods `launch` and `unload` are not necessary to implement. You can just leave them with an empty body.

## Creating an Echo extension

_This section is a copy from the <http://scenemaker.dfki.de> site and must be reviewed._

In this tutorial you will create your first extension. This extension is quite simple, it basically outputs on the console everything what the agent says.
Let's beging!

### Setting up our extension

First of all, we need to create the package structure for our extension. Therefore, in your favourite IDE, go to the folder `src/de/dfki/vsm/xtension` and create a new package called: `echo`. From now on, all the classes that we create related to our extension should go inside this package.

Next, we need to create the main class, responsible of executing our agent's actions. Inside the `echo` package, create a new class called: `EchoExecutor`. To really indicate that this class is going to execute the agent's commands, we need to specify it by extending from the class `ActivityExecutor`.

### Creating a blueprint

When we write in our IDE, that we extend from `ActivityExecutor`, our IDE will suggest us to implement the missing methods.

Our class should look something similar to this:

```java
package de.dfki.vsm.xtension.echo;

import de.dfki.vsm.model.project.PluginConfig;
import de.dfki.vsm.runtime.activity.AbstractActivity;
import de.dfki.vsm.runtime.activity.executor.ActivityExecutor;
import de.dfki.vsm.runtime.project.RunTimeProject;

public class EchoExecutor   extends ActivityExecutor {
    public EchoExecutor(PluginConfig config, RunTimeProject project) {
        super(config, project);
    }

    @Override
    public String marker(long id) {
        return null;
    }

    @Override
    public void execute(AbstractActivity activity) {

    }

    @Override
    public void launch() {

    }

    @Override
    public void unload() {

    }
}
```

Great! Now we have a blueprint for our amazing extension.

### Making it work!

We are almost finished with our extension. The next step is to implement the neccesary methods to make our agent do things. First of all, we need to implement the `marker` method. This method sets a marker for every action the extension receives. In our case, we want to identify every activity with a token and the unique identifier of the action. Ex.: `$1`, identifies the first activity. This logic is implemented with the following code:

```java
@Override
    public String marker(long id) {
        return "$" + id;
    }
```

Finally, comes the interesting part. Showing the text on the console. For that, we need to implement the logic of what the agent would do everytime he executes a new activity, inside the `execute` method

```java
@Override
    public void execute(AbstractActivity activity) {
        System.out.println("Agent " + activity.getActor() + " said: " + activity.getText());
    }
```

Compile and execute:

If you are using Netbeans as your IDE, you just need to click those two buttons: `compile` and `run`. Otherwise you need to execute the ant tasks: `build` and `exec`
Thats it! Our extension is now ready to receive activities and show them on the console

### Testing our extension

Now that we have finished with the implementation, it is time to see our agent in action. For that, we need to create a project that uses our newly created extension and an agent.

Create a new project. You can name it as you want, for this tutorial we named it `Echo Sample`. After the VSM workspace is opened, save the project in your filesystem. Now, we are able to customize the project using the `Project Settings` window.

1. Go to devices on the left panel and select the `Echo Executor` in the Dropdown.
2. Add a name to the device: `Echo` and press **Add Device**
3. Select the newly created device on the left pane and press right click. When the pop up menu appears, press **Add new agent**.
4. Double click the `Agent1` and name it `Agent007` for example.
5. Close the project editor.

The project configuration editor should look like this:

![Property Editor](images/extensions/config.png)

### Modeling in VSM

Lets model the behavior to our agent. The model is really simple, just to illustrate the use of our agent. 

1. Create two nodes connected by a Timeout edge if 1000ms
2. Add a new scene using the plus button in the scene script editor
3. Add a new scene
4. Drag the newly created scene to the end node (N2)
5. Save and Run

Everything should look like the following picture.

![Running Echo Example](images/extensions/runningEcho.png)

After running, if you check the console log in your IDE you should see something like:

   Agent Agent007 said: My name is SceneMaker,
   Agent Agent007 said: VisualScene Maker.

Congratulations! You have just finished your first VisualScene Maker extension.

## Autocompletion

_This section is a copy from the <http://scenemaker.dfki.de> site and must be reviewed._

Since the last releases, VSM supports the autocompletion feature within the scene script editor window. This feature is not available for all extensions. To activate it, it is neccesary to indicate that the extension supports autocompletation and it is also mandatory to provide a method with all the available options.

### Specifying that the extension supports autocompletion

To specify that an extension provides autocompletion features, the Executor class must implement the interface `ExportableCompletion`. Ex:

```java
public class DecadExecutor extends ActivityExecutor implements ExportableCompletion
{
    ...
}
```

It is mandatory to implmement the contract defined by the `ExportableCompletion` interface. This interface only has one method:

    public List<String> getExportableActions(){...}

As you can see, this method returns a list of strings. Such a list, should contain all the options available for the extension. The implementation of this method could vary depending on how we obtain the options.
For example, **Stickman**, provides a public method which returns a list of all the animations that Stickman can perform. If we don't have such functionality from the agent rendering application, we can hardcoded build such a list.

The following snippet is a class part of the DECAD Executor that retrieves all the animations from DECAD server, parses it and adds it on the list which it is ultimately returned.

```java
package de.dfki.vsm.xtension.decad.properties;

import de.dfki.vsm.util.extensions.ExportableCompletion;
import de.dfki.vsm.util.log.LOGDefaultLogger;
import de.dfki.vsm.xtension.decad.commands.AnimationsListCommand;
import de.dfki.vsm.xtension.decad.commands.DecadCommand;
import org.jetbrains.annotations.NotNull;
import org.json.JSONArray;

import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

public class ExportAnimations implements ExportableCompletion {
    private final LOGDefaultLogger mLogger = LOGDefaultLogger.getInstance();

    @Override
    public List<String> getExportableActions() {
        try {
            return getAnimationListFromServer();
        } catch (InterruptedException | IOException e) {
            mLogger.message("Could not load animations from server");
        }
        return new ArrayList<>();
    }

    private ArrayList<String> getAnimationListFromServer() throws InterruptedException, IOException {
        JSONArray jsonAnimation = fetchAnimationsFromServer();
        return convertJsonArrayToArrayList(jsonAnimation);
    }

    @NotNull
    private ArrayList<String> convertJsonArrayToArrayList(JSONArray jsonAnimation) {
        ArrayList<String> animations = new ArrayList<>();
        for (int i = 0; i < jsonAnimation.length(); i++) {
            animations.add(jsonAnimation.getString(i));
        }
        return animations;
    }

    @NotNull
    private JSONArray fetchAnimationsFromServer() throws IOException, InterruptedException {
        DecadCommand animationList = new AnimationsListCommand();
        animationList.execute();
        String animationsResponse = animationList.getResponse();
        return new JSONArray(animationsResponse);
    }
}
```

## How to show the parameters of an extension in the property editor

_This section is a copy from the <http://scenemaker.dfki.de> site and must be reviewed._


VSM supports to list all the parameters(properties) of a plugin in the property editor, which makes it convenient for users to set the values of required parameters. 
In this tutorial we will use the plugin "ReetiExecutor" as an example to introduce how to achieve this function.

In principle, in order to expose parameters, a plugin must implement the `ExportableProperties` and of course implement its methods. in practice, to avoid cluttering the code of the main Plugin class, it is more practical to create a new class containing all the definitions of the properties, and then bridge to it.

The interface ExportableProperties contains the methods to provide the properties of the decive and the properties of the agent, which needs to be implemented by our plugin.

```java
public interface ExportableProperties {
    // return properties of the decive
    Map<ProjectProperty, ProjectValueProperty> getExportableProperties();
    // return properties of the agent
    Map<ProjectProperty, ProjectValueProperty> getExportableAgentProperties();
}
```

`ProjectProperty` is used to store the name of a property.

```java
public class ProjectProperty {

    // description of the current property
    private final String description;   
    // name of the current property
    String name;                        
    // specify whether the property is necessary or not
    boolean required;

    public ProjectProperty(String name, boolean required){
        this.name = name;
        this.required = required;
        this.description = "";
    }

    public ProjectProperty(String name ){
        this.name = name;
        this.required = false;
        this.description = "";
    }

    public ProjectProperty(String name, String description){
        this.name = name;
        this.description = description;
        this.required = false;
    }

    public ProjectProperty(String name, boolean required, String description){
        this.name = name;
        this.description = description;
        this.required = required;
    }

    ...

}
```

`ProjectValueProperty` is used to store the default value of a property.

```java
public class ProjectValueProperty implements PropertyValue {

    ...

    // used by SelectableRenderer
    private final ArrayList<String> options;
    // type of the value: STRING, LIST, BOOLEAN, NUMERIC, FILEPATH 
    ValueTYPE type;
    // the defalut value
    Object defaultValue;
    // specify different input forms
    ValueRenderable renderer;

    ...

    public ProjectValueProperty(ValueTYPE type, Object defaultValue, 
                                ValueRenderable renderer){
        this.type = type;
        this.defaultValue = defaultValue;
        this.renderer = renderer;
        this.required = false;
        this.options = new ArrayList<>();
        this.renderer.setValueProperty(this);
    }

    public ProjectValueProperty(ValueTYPE type, Object defaultValue, 
                                ValueRenderable renderer, boolean required){
        this.type = type;
        this.defaultValue = defaultValue;
        this.renderer = renderer;
        this.required = required;
        this.options = new ArrayList<>();
        this.renderer.setValueProperty(this);
    }

    public ProjectValueProperty(ValueTYPE type, Object defaultValue, 
                                ValueRenderable renderer, boolean required, 
                                ArrayList<String> options){
        this.type = type;
        this.defaultValue = defaultValue;
        this.renderer = renderer;
        this.required = required;
        this.renderer.setValueProperty(this);
        this.options = options;
    }

    ...
}
```

In this example, we implement `ExportableProperties` and override the methods `getExportableProperties()` and `getExportableAgentProperties()` using `ReetiExecutor`.

```java
public class ReetiExecutor extends ActivityExecutor implements ExportableProperties {

    ...

    private ReetiProjectProperty reetiProjectProperty = new ReetiProjectProperty();

    ...

    @Override
    public Map<ProjectProperty, ProjectValueProperty> getExportableProperties() {
        return reetiProjectProperty.getExportableProperties();
    }

    @Override
    public Map<ProjectProperty, ProjectValueProperty> getExportableAgentProperties() {
        return reetiProjectProperty.getExportableAgentProperties();
    }
}
```

The class `ReetiProjectProperty` is used to input the values of ProjectProperty and ProjectValueProperty in the map. We add "lhost" for the device into the following code.

```java
public class ReetiProjectProperty implements ExportableProperties {
    HashMap<ProjectProperty, ProjectValueProperty> exportableProperties = new HashMap<>();

    public ReetiProjectProperty(){
        ProjectProperty lhost = new ProjectProperty("lhost", true,
            "The address of the computer running VSM ");
        ProjectValueProperty lhostVP = new ProjectValueProperty(ValueTYPE.STRING,
                "127.0.0.1",
                new StringRender());

        exportableProperties.put(lhost, lhostVP);
    }

    @Override
    public Map<ProjectProperty, ProjectValueProperty> getExportableProperties() {
        return exportableProperties;
    }

    @Override
    public Map<ProjectProperty, ProjectValueProperty> getExportableAgentProperties() {
        return null;
    }
}
```

After that, we can find "lhost" in the list of the combobox.

![Property Selection](images/extensions/lhostInCombobox.png)

The properites set in the GUI can be accessed by the plugin through the `mConfig` field of the super class.

```java
public class ReetiExecutor extends ActivityExecutor implements ExportableProperties {

    // ...

    @Override
    public void launch() {

        String listening_hostname = mConfig.getProperty("lhost") ;

        // ...
    }
```
