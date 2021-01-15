# Writing an SSI plugin

Since many years, the Visual Scene Maker is used in conjunction with SSI (<https://hcm-lab.de/projects/ssi/>) for many research projects. SSI is specialised in reading data from sensors (Eye trackers, Kinect, heart-rate monitors, ...) and infer metrics useful for social interactions.

In this document, we explain how to write a plugin in order to read data incoming from SSI and use them inside VSM projects.

The communication is based on the exchange of discrete XML messages over UDP datagrams. The following subsections illustrate how to create an SSI project sending XML messages and the coresponding VSM plugin and project receiveing them.

## Sending from SSI

SSI projects are defined as _piplines_ which take data from _sensors_, modify such data through _transformers_, and finally use those data in _consumers_.

The information outputed by SSI can be either:
* **continuous streams** of high-frequency sampled data, passed from component to component through the use of **pins**;
* or discrete **events**, published thorough **addresses**.

_(For a comprehensive documentation on SSI, pleasee, refer to the official documentation page: <https://rawgit.com/hcmlab/ssi/master/docs/index.html>.
)_

The following toy project sends over the network:
* mouse `<x,y>` coordinates as continuous streams and
* mouse clicks and discrete events.

Since the network communication is technically all based on events, the coordinates stream is in fact at a certain point converted into high-frequency events.

Here follows the SSI project pipeline:

```
<?xml version="1.0" ?>
<pipeline ssi-v="1">

	<!-- Plug-ins -->
	<register>		
		<load name="mouse"/>
		<load name="graphic"/>
		<load name="signal"/>
		<load name="ioput"/>
	</register>

	<!-- Mouse Sensor
		Creates a "mouse" sensor that is providing both a "pos" pin for streaming coordinates data
		and a "click@mouse" address for click events -->
	<sensor create="Mouse:mouse" option="mouse" sr="50.0" mask="1" event="true" address="click@mouse">
		<output channel="cursor" pin="pos"/>
	</sensor>
	
	<!-- Down sampling 
		Keeps only every n'th sample in the input stream.
	-->
	<transformer create="DownSample" keep="3">
		<input pin="pos" frame="9"/>
		<output pin="pos-down"/>
	</transformer>
	
	<!-- Energy (Feature)
		For each dimension in the input stream calculate energy within a moving window ( = frame + delta).	
	-->
	<transformer create="Energy">
		<input pin="pos" frame="0.1s" delta="400ms"/>
		<output pin="pos-energy"/>
	</transformer>

	<!-- Moving Average (Filter)
		Calculates the moving average for a window of 5 seconds.
	-->
	<transformer create="MvgAvgVar" win="5.0" format="1">
		<input pin="pos" frame="0.1s"/>
		<output pin="pos-avg"/>
	</transformer>
	
	
	<!-- Visualization 	-->
	<consumer create="SignalPainter:plot" title="RAW" size="10.0">
		<input pin="pos" frame="0.2s" />
	</consumer>
	<consumer create="SignalPainter:plot-ex" title="DOWN" size="10.0">
		<input pin="pos-down" frame="0.2s" />
	</consumer>		
	<consumer create="SignalPainter:plot-ex" title="ENERGY" size="10.0">
		<input pin="pos-energy" frame="0.2s" />
	</consumer>		
	<consumer create="SignalPainter:plot-ex" title="AVG" size="10.0">
		<input pin="pos-avg" frame="0.2s" />
	</consumer>
	<!-- Visuaization of Events -->
	<object create="EventMonitor:monitor" title="EVENTS">
		<listen address="@" span="10.0s"/>
	</object>

	<!-- Decoration -->
	<object create="Decorator" icon="true" title="Pipeline">
		<area pos="0,0,400,600">console</area>
		<area pos="400,0,400,300">plot</area>
		<area pos="400,300,600,300" nv="1" nh="3">plot-ex*</area>
		<area pos="400,600,600,300">monitor</area>
	</object>


	<!--
		Converting the mouse coordinates (pin "pos") to events.
	-->
	<consumer create="StringEventSender" address="coords@mouse" mean="false">
		<input pin="pos" frame="1s"/>
	</consumer>

	<!--
	    Writing information to Network Sockets.
		It writes all the events associated to the @mouse address.
	-->
	<object 
		create="SocketEventWriter" 
		url="udp://$(vsmurl)"
		type="0" 
		osc="false" 
		xml="true" 
		cdata="true"
		reltime="true">
		<listen address="@mouse"/>
	</object>

</pipeline>
```

Copy this pipeline into a file and call it, for example, `MousePipelineWithEventWriter.pipeline`.

The pipeline contains a variable with the url of the destination interface. Hence, create a file called `MousePipelineWithEventWriter.pipeline-config` and define there the variable. For example:

```
vsmurl = 192.168.2.108:2222
```

Put the IP address of the machine where you are going to run VSM, and run the SSI pipeline. You can specify `localhost` if VSM will run on the same machine.

![SSI Mouse Data Pipeline](images/extensions/SSI-mouse-pipeline.png)


## Receiving data in a VSM plugin

First of all, be sure you are confident on how to create an extension for VSM. If not, please refer first to the dedicated wiki page: [Writing an Extension](Writing-an-Extension).

In this example, we will write a Plugin (not an Executor), which is able to receive the data from SSI and store the values in project variables. The name of this example plugin will be `MindBotSSIPlugin`.

Our custom SSI plugin will be defined as an extension of the existing general-purpose plugin named `SSIRunTimePlugin`, which is defined in the `ssi` package.
Hence, when defining the `build.gradle` for your new extension, remember to add the proper dependency:

```txt
...

dependencies {
    testCompile group: 'junit', name: 'junit', version: '4.12'
    compile project(":core")
    compile project(":plugins:extensionAPI")
    compile project(":plugins:ssi")
}
```

Now define the new plugin in a file `MindBotSSIPlugin.java`:

```java
package de.dfki.vsm.xtension.mindbotssi;

import de.dfki.vsm.model.project.PluginConfig;
import de.dfki.vsm.runtime.project.RunTimeProject;
import de.dfki.vsm.xtension.ssi.SSIRunTimePlugin;
import de.dfki.vsm.xtension.ssi.event.SSIEventArray;
import de.dfki.vsm.xtension.ssi.event.SSIEventEntry;
import de.dfki.vsm.xtension.ssi.event.data.SSIEventData;

/**
 * @author Fabrizio Nunnari
 */
public final class MindBotSSIPlugin extends SSIRunTimePlugin {

    // Construct SSI plugin
    public MindBotSSIPlugin(
            final PluginConfig config,
            final RunTimeProject project) {
        super(config, project);

    }

    // Launch SSI plugin
    @Override
    public void launch() {
        mLogger.message("Launching MindBotSSI Plugin...");
        super.launch();
    }

    // Unload SSI plugin
    @Override
    public void unload() {
        super.unload();

        // Print some information
        mLogger.message("MindBotSSI Plugin unloaded.");
    }

    // Handle SSI event array
    @Override
    public void handle(final SSIEventArray array) {
        // Print some information
        mLogger.message("Got SSI message array of size " + array.size());
        for (final SSIEventEntry event_entry : array.list()) {
            final SSIEventData data = event_entry.getData();
            // Imagine the event was produced from address "coords@mouse" or "click@mouse"
            mLogger.message(" - sender: " +  event_entry.getSender() + // "mouse"
                    "\t event: " + event_entry.getEvent() + // "coords"
                    "\t from: " + event_entry.getFrom() + // an integer number (?)
                    "\t type: " + event_entry.getType() + // TUPLE for coords, or EMPTY for clicks
                    "\t state: " + event_entry.getState() +  // "continued" for streamed coords and clicks down, or "completed" for clicks up.
                    "\t data: " + data);

            String sender = event_entry.getSender() ;
            String event = event_entry.getEvent() ;

            if (sender.equals("mouse") && event.equals("coords")) {
                assert event_entry.getType().equals("STRING") ;
                String data_str = data.toString() ;
                // Format, e.g.: 0.249269,0.507675;0.249269,0.507675;0.249269,0.507675;0.249269,0.507675;0.249269,0.507675;0.249269,0.507675;0.249269,0.507675;0.249269,0.507675
                String[] coords = data_str.split(";") ;
                // Split the last element
                String[] last_coords_str = coords[coords.length - 1].split(",") ;
                assert last_coords_str.length == 2 ;
                float x = Float.parseFloat(last_coords_str[0]) ;
                float y = Float.parseFloat(last_coords_str[1]) ;
                mLogger.message("Most recent Mouse coords: \t" + x + "\t" + y);

                mProject.setVariable("ssi_mouse_x", x);
                mProject.setVariable("ssi_mouse_y", y);

            } else if (sender.equals("mouse") && event.equals("click")) {
                assert event_entry.getType().equals("STRING") ;
                assert data == null ; // Mouse clicks bring no data
                String state = event_entry.getState() ;
                if (state.equals("continued")) {
                    mLogger.message("Mouse Click DOWN");
                } else if (state.equals("completed")) {
                    mLogger.message("Mouse Click UP. Duration: " + event_entry.getDur());
                } else {
                    assert false;
                }
            }

        }
    }
}
```

It works like this:
* SSI sends events through the `SocketEventWriter` component
* The event can be a list of mouse `<x,y>` coordinates (address `coords@mouse`) or a click (address `click@mouse`).
* Each time an event is received, the method `public void handle(final SSIEventArray array)` is invoked, containing possibly more events packed together.
* Each event can be an update on the coordinates, or a mouse "click".
  * The mouse coordinates is in fact a list of all the coordinates buffered between two events;
    * The event `data` is indeed a list of `x,y` pairs separated by a semi-column `;`
    * The extracted most-recent coordinates are imposed as project variables named `ssi_mouse_x` and `ssi_mouse_y`;
  * The mouse click event indicates that the mouse button is pressed or released;
    * Click events contain no data;
    * Presses and releases can be discriminated by looking the event `state` field.
    * In this example, mouse clicks are not visible in the project. When a click is received, you can invoke your own private method in the Java code, or transfer this information in an additional project variable, as you prefer.

## Setting up a VSM project

* Open a new project and add a `MindBotPlugin` device.
* Configure the "Handler Listening" host and port (`hlhost` and `hlport`);
  * Beware, the host must be set to the IP address of the interface receiving the data. You can use `localhost` if SSI is running on the same computer together with VSM.

![VSM project configuration for receiving mouse coordinates from SSI](images/extensions/VSM-mouse-ssi-receiver-config.png)

_srhost/port and slhost/port are used for sending messages, but we don't use them in this example project._

* Now add a couple of test states to your project and, more importantly, define the global variables that will hold the most recent moouse coordinates: `ssi_mouse_x` and `ssi_mouse_y`. They must be of type Float.

![VSM project receiving the SSI mouse data](images/extensions/VSM-ReceivingSSImouseData.png)

At this point, by running the project you will see a continuous update of the two variables bringing the mouse coordinates.
