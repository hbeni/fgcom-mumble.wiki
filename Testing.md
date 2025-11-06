This is a brief testing guide.

# Normal client testing
Prerequisites is a mumble client with FGCom-mumble plugin installed and activated and a java runtime.
For installation instructions please see: https://github.com/hbeni/fgcom-mumble#install--setup-for-the-client  
Grab the latest release here: https://github.com/hbeni/fgcom-mumble/releases

We will be using a mumble server, hosting the FGCom-mumble bots for this, so this is also needed.
There should be a test server running on `fgcom.hallinger.org`.

1. **Start your mumble client**   
   Your mumble client chat window should have messages starting with "FGCOM-Mumble" showing. If this is not the case: verify you installed and activated (checkbox needs a tick!) the plugin. After the fist start of mumble after installing, you might need a restart of our mumble client.
2. **Join the test server**, then **join the channel** `fgcom-mumble`.
   
3. **Start the java RadiGUI**.  
  The RadioGUI is a jar-packaged FGCom-mumble client application and can be retrieved from the release page.  
  Once started, adjust your callsign (top left), pick a suitable location and hit the "connect" button. The red indicator should turn green.

4. **Verify your connection**
  The mumble chat window should now have printed a new message, stating that a client connected to its port (`16661` by default).  
  If there is a _FGCOM-Status_-bot running in the channel, click on its user comment bubble and it will tell you where the statuspage is.  
  Go to the site and look for your callsign. It should turn up after a few seconds - if it takes longer then a minute, something is wrong.  
  When you see your callsign there, you can also see your tuned frequencies, which should match the ones you have in the RadioGUI.

At this point you verified your basic setup :partying_face: :fireworks: 

5. **Conduct a Radio echo test**
  If there is a _FGCOM-Recorder_-bot running in the channel, you can try a echo test:
  In RadioGUI, tune the frequency `910.00` (enter into the right standby field, then transfer to the active one, like in bendix king radio).  
  Press and hold the PTT button, and say something funny for some seconds.  
  If all is well, a replay bot will spawn at your position and radio back to you what you have said - now you know you can be heard and also you hear others.

All is done now. You can fully participate using the RadioGUI.  
While RadioGUI is already fun, you probably want to fly with a plane. If you use FlightGear, you need to install the FGCom-mumble flightgear addon and then start flightgear. It should automatically connect to the mumble-plugin (which should be visible in the mumble chat window, like described above). Note that the radios in flightgear need to be powered on and be serviceable, because FGCom-mumble simlates electric outtakes.




------------------------------
# Local-only testing (advanced)

Prerequisite is a running murmur server >= 1.4.0, a java runtime and the installed plugin.
For infos on how to compile mumble and murmur, see the page [Compiling-mumble-1.4.0-plugin-branch-from-krzmbrzl-on-a-debian-testing-(bullseye)-system](https://github.com/hbeni/fgcom-mumble/wiki/Compiling-mumble-1.4.0-plugin-branch-from-krzmbrzl-on-a-debian-testing-(bullseye)-system), as well as mumbles documentation.
Compiling/Install instructions for the plugin are in our [projects Readme](https://github.com/hbeni/fgcom-mumble/blob/master/README.md).

Since the 0.8.0 release, you can install mumble and the plugin into a dedicated virtual machine, which greatly simplifies the installation.
You just need to enable accepting remote messages in the `fgcom-mumble.ini` (placed in your homedir, see the projects readme) and tell flightgear to send the messages there in FGFS Addons config settings dialog.

***
## Local test setup

First start two mumble instances by invoking from a terminal: `mumble -m`.
The plugin will report the instance's UDP server port to mumbles chat window, which you will need later.
Usually the first instance listens on port *16661* and the second on *16662*.
Join the `fgcom-mumble` channel. Your mumble should now report "plugin handling activated" (into the chat window again).

Then start two instances of the radioGUI: `java -jar fgcom-mumble-radioGUI-0.7.0/FGCom-mumble-radioGUI.jar`.
Set them up, most importantly:
- Visit the Menu *RadioGUI / Options* dialog page and adjust the "Plugin UDP Port" to the values reported from mumble.

If you are satisfied, hit the "Connect" button in the lower left corner. Your mumble instances should now report that a connection was received.
If you want to play around with location, you should first pick locations next to each other, and be sure to have height set to at least several feet above the surface (VHF range is mostly limited by height!)

If you now hit the PTT button of any radio, you should be able to receive the transmission (ie your voice).
If not, follow the trouble shooting hints in the [projects Readme](https://github.com/hbeni/fgcom-mumble/blob/master/README.md) and revisit the plugin state of the mumble instances (look at the chat windows, look at mumble client comments)

***
## Echotest

If the server supports it (ie. it is running an instance of the recorder bot + a bot manager in the background) you may try the echo bot:
- tune the frequency `911.00` and start talking (press PTT)
- As soon as you release PTT, the server should spawn a fresh replaybot directly on top of your location, playing once what you have just said.