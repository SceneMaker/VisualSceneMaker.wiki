# Visual Scene Maker - Developers manual

## Setting up the development environment

- The suggested IDE for develop the VSM is [IntelliJ Idea](https://www.jetbrains.com/idea/).
- IntelliJ comes bundled with JDK 11 (tested on v2020.2), which is required for working with VSM. To simply install the JDK, for example to develop with another editor, you can get it [here](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html).
- Clone the VSM repository using `git clone https://github.com/SceneMaker/VisualSceneMaker.git`.
- Open the project directory from IntelliJ .

The VSM uses `gradle` as its build tool. In the project root folder, you can find the build file `build.gradle`. IntelliJ detects this automatically and downloads all the needed dependencies at first build.

## Building a new release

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

For instructions on how to write an extension, please see the dedicated manual: [Writing an Extension](Writing-an-Extension.md)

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
