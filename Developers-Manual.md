# Visual Scene Maker - Developers manual

## Setting up the development environment

- The suggested IDE for develop the VSM is [IntelliJ Idea](https://www.jetbrains.com/idea/).
- IntelliJ comes bundled with JDK 11 (tested on v2020.2), which is required for working with VSM. To simply install the JDK, for example to develop with another editor, you can get it [here](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html).
- Clone the VSM repository using `git clone https://github.com/SceneMaker/VisualSceneMaker.git`.
- Open the project directory from IntelliJ .

The VSM uses `gradle` as its build tool. In the project root folder, you can find the build file `build.gradle`. IntelliJ detects this automatically and downloads all the needed dependencies at first build.

## Building a new release

- Update the version of the release in:
  - `build.gradle`
  - `src/main/resources/res/version.ini`
  - Please, follow rules as in [Semantic Versioning](https://semver.org/) and [Managing releases in a repository](https://docs.github.com/en/github/administering-a-repository/managing-releases-in-a-repository).
- Navigate to the gradle tool window (tiny elefant icon). From the `VisualSceneMaker` gradle project, follow the hierarchy of Tasks and locate `Tasks -> build -> build`.
  - ![gradle build task location](images/gradle_task.png)
- _Double click_ to start the building process.
- The VSM executable is located in the folder `build->libs`
  - ![VSM jar location](images/gradle_jar_location.png)

## Running from within the editor

- You can create a Run Configuration in IntelliJ. In the menu bar at the top, navigate to `Run -> Edit Configurations...`. Press the `+` button in the top left of the window and select `JAR Application`. On the right, set the `Path to JAR` option to the location of the executable created above, e.g. `/path/to/repo/VSM/build/libs/VisualSceneMaker-4.0.1-master-5b94704-dirty.jar`.
  - ![jar run configuration](images/intellij_run_config.png)
- You can now execute the VSM by selecting this run configuration in the drop down menu at the top and pressing the run button.

### Troubleshooting

In case of a java.lang.UnsupportedClassVersionError upon importing the project the Gradle JVM needs to be set to Java 11 under Gradle settings: `Preferences... -> Build, Execution, Deployment --> Build Tools -> Gradle -> Gradle JVM`.

![grade settings](images/GradleSettings.jpg)


### Running with extended logging

To keep the console output clean VSM does not ouput all log messages by default. The log level can be increased for Debugging via the environment variable `LOG_LEVEL`. Available options are:
- OFF
- SEVERE
- WARNING
- INFO
- CONFIG
- FINE
- FINER
- FINEST
- ALL


## Writing an Extension for Visual Scene Maker

To create an extension for VSM please create a new gradle subproject in `plugins`, add it to `settings.gradle` (`include 'plugins:<name>`) and `build.gradle` (in dependencies: `compile project(":plugins:<yourname>")`). This is important to track dependencies, as extensions can introduce a lot of dependencies to the project.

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

The methods launch and unload will be called when the extension is started. Use them to set up any background services you may need, such as network connections, external programs to communicate with or sensors.

The execute method will be called when your plugin gets activated by the scenescript. The passed activity will provide `getName()` and `getActor()` which will return which activity has been activated and which character(instance of your extension) has activated it.
TODO more information about the activities

## Maintaining the Documentation

We maintain the documentation of Visual Scene Maker through Wiki pages of the main code repository (<https://github.com/SceneMaker/VisualSceneMaker/wiki>).

The documentation language is hence MarkDown: <https://daringfireball.net/projects/markdown/syntax>

The suggested way for adding significant contributions (text, images, and other binary stuff) to the documentation is by cloning the wiki on your local computer, editing everything locally, and the commit/push back to the repository.

    git clone https://github.com/SceneMaker/VisualSceneMaker.wiki.git
    cd VisualSceneMaker.wiki
    ...
    # For example, to add local stuff
    git pull
    mkdir images  # if needed
    # ... edit your stuff, add images
    git add images newpage.md
    git commit -m 'added tons of docs'
    git push

The suggested tool for editing MarkDown is Visual Studio Code (<https://code.visualstudio.com/>) plus the markdownlint extension (<https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint>).

# Additional resources

- [SceneMaker Master's Thesis (2009)](resources/Scenemaker\-Msc\-Thesis\-Mehlmann.pdf)
  - contains overview of the architecture and the motivation behind certain design choices
  - since it is 11 years old at this point, the technical details have changed at various points, e.g. small changes in the SceneScript language

- [SceneMaker paper (2011)](resources/SceneMaker.pdf)

- [VisualSceneMaker paper (2011)](resources/VisualSceneMaker.pdf)

