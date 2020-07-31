# Visual Scene Maker - Developers manual

## Setting up the development environment

- The suggested IDE for working with the VSM is [IntelliJ Idea](https://www.jetbrains.com/idea/).
- IntelliJ should come bundled with JDK 11, which is required for working with VSM. If it doesn't, install the JDK from [here](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html) or your preferred package repository.
- Clone the VSM repository using `git clone https://github.com/SceneMaker/VisualSceneMaker.git` .

## Compiling and running

- The VSM uses `gradle` as its build tool. In the project root folder, you can find the build file `build.gradle`. IntelliJ should detect this automatically.
- Navigate to the gradle tool window. You should see the `VisualSceneMaker` gradle project, with a list of tasks. You can build a Java executable of the Visual Scene Maker with the task `Tasks -> build -> build`. 
![gradle build task location](images/gradle_task.png)
- The VSM executable is located in the folder `build->libs` 
![VSM jar location](images/gradle_jar_location.png)
- You can create a Run Configuration in IntelliJ. In the menu bar at the top, navigate to `Run -> Edit Configurations`. Press the `+` button in the top left of the window and select `JAR Application`. On the right, set the `Path to JAR` option to the location of the executable created above, e.g. `/path/to/repo/VSM/build/libs/VisualSceneMaker-4.0.1-master-5b94704-dirty.jar`.  
Alternatively you can find the jar in the file tree and right click->launch
![jar run configuration](images/intellij_run_config.png)
- You can now execute the VSM by selecting this run configuration in the drop down menu at the top and pressing the run button.

### running with extended logging
To keep the console output clean VSM does not ouput all log messages by default. The log level can be increased for Debugging via the environment variable `LOG_LEVEL`. Available options are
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

TODO

## Maintaining the Documentation

We maintain the documentation of Visual Scene Maker through Wiki pages of the main code repository (<https://github.com/SceneMaker/VisualSceneMaker/wiki>).

The documentation language is hence MarkDown: <https://daringfireball.net/projects/markdown/syntax>

The suggested way for adding significant contributions (text, images, and other binary stuff) to the documentation is by cloning the wiki on your local computer, editing everything locally, and the commit/push back to the repository.

    git clone https://github.com/SceneMaker/VisualSceneMaker.wiki.git
    cd VisualSceneMaker.wiki
    mkdir images # if needed
    ... edit your stuff, add images
    git pull
    git add images newpage.md
    git commit -m 'added tons of docs'
    git push

The suggested tool for editing MarkDown is Visual Studio Code (<https://code.visualstudio.com/>) plus the markdownlint extension (<https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint>).
