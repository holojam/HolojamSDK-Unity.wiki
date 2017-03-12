# Before You Begin

This tutorial covers an installation of Holojam from start to finish, using Holojam's Vive module (installed by default). The end result is two players with Vive headsets, seeing and interacting with each other in the same room at the same time.

### Required Hardware

You will need two Vive-ready Windows machines. Additionally, you will need a router. Holojam has been tested on a variety of devices, however at the moment we only officially support [this model](goo.gl/ED8emb).

### Network Setup

For optimal performance, we recommend broadcasting over 5Ghz. Registering each PC individually on the network (giving each PC a static IP address) makes it easy to remember IP addresses later and won't break configurations down the road.

If you're working with backpack Vives, connect wirelessly. Otherwise, wiring the machines to the router with ethernet cables is preferred.

If you run into problems:
- Disable any firewalls on this network, or anti-virus software.
- Make this network your only connection.
- Restart your machine.

# Getting Started

### Project

_For the purposes of this tutorial, I will assume you are using one of the Vive machines as a development machine with the Unity editor installed, and it is connected to a monitor at all times._

Install the Holojam Unity SDK ([see the readme](https://github.com/holojamvr/HolojamSDK-Unity/blob/master/README.md)) in a new Unity project, along with the SteamVR plugin. Go ahead and open the demo scene (_Holojam -> Demo -> Scenes -> ViveDemo_). You will see:

- The `Holojam` prefab
- The `HolojamViveModule` prefab
- Two players (`Player1` and `Player2`)

The `Holojam` prefab always needs to be in the scene when using the Holojam SDK. It contains multiple components and provides useful status information:
- At all times, it displays a list of all the Actors (players) in the scene.
- During play mode, it displays the objects being synchronized as well as the data flow coming in and going out.

The `HolojamViveModule` prefab contains a suite of helpful tools for working with the Vive within Holojam.

Players in Holojam are represented using the Actor class. An Actor is a generic container for a user, regardless of the device they are using to connect. The demo scene contains two Actors by default, using the `Actor Avatar` component. The `Actor Avatar` component is an example extension of the base `Actor` class provided in the SDK.

As long as you have two Actors somewhere in the scene, Holojam will index them automatically, link each headset and take care of rendering their avatar representations. You can add as many Actors as you want, and Holojam will scale to the number of users. Just make sure to set each Actor's build index to a unique number so you know which player you're developing for.

We recommend you set 'Run In Background' in the Unity editor player settings to **true**, so that changing focus to another application will not cause the headsets to stop synchronizing.

### Integrating Your Vive

Let's get your Vive connected. First, drag in the `[CameraRig]` prefab from the SteamVR plugin into the demo scene. We recommend setting the 'Size' option (Under the `Steam VR_Play Area` component) to 'Calibrated'.

Click on the `HolojamViveModule` object in the scene.
- Under the `ViveModule` component, drag the `[CameraRig]` object to the 'Camera Rig' field.
- Under `Vive Calibrator`, drag the `[CameraRig]` object to the 'Centroid' field.

Finally, click the 'Configure' button under the `ViveModule` component. If you've done everything right so far, you should see the following message logged in the console:
`Holojam.Vive.ViveModule: Configure successful!`

This step connects your Vive and its two controllers to the Holojam network so that it can be synchronized across all the players.

### The Holojam Relay

The Holojam Relay application routes Holojam data across the network. Get a copy running on your development machine, then press play in the Unity editor.

Click on the `Holojam` object in the scene. Under the `Client` component, you should see three objects (the Vive headset and the two controllers) being sent and received across the Holojam network.

### Vive Room Setup

Do your room setups for both Vives as normal. However, make sure that the arrow overlaying the room in the last stage of the setup is **pointing in the same direction** for both machines.

### Putting it All Together

Now we're going to make a build. On the `HolojamViveModule` object under the `Vive Build Toggler` component, set 'Master Client Build' to false.

If you haven't changed any of the other default settings so far, you're good to go. Just in case, on the `Holojam` object under the `Build Manager` component, ensure that 'Preview Mode' is unchecked. Also ensure that under the `Configuration` component, 'Config File Path' is `./HolojamConfig.xml`.

Make a Windows build. In the same directory as the build, create a new file called `HolojamConfig.xml`. The SDK contains an example file, `SampleConfig.xml`, in the `Holojam` folder. Go ahead and copy the contents of that file into `HolojamConfig.xml`.

The configuration file is where you set the build index (unique identifier) of each Vive machine, as well as the IP of the Holojam Relay. Holojam will look for this file in the same directory of the build by default. You can continue to make and distribute new builds to each computer while keeping this file the same.

Distribute the build to both machines.
- On the first machine, set the `BuildIndex` option in the configuration file to '1'.
- On the second machine, set the `BuildIndex` option in the configuration file to '2'.

On both machines, set the `RelayIP` option in the configuration file to the IP address of the machine where you are running the Holojam Relay app. For the purposes of this tutorial, we'll be running it on the player one machine, alongside the Unity editor.

### Testing the Builds

Now we're going to test both builds by using the Unity editor as a spectator. On the `HolojamViveModule` object under the `Vive Build Toggler` component, set 'Master Client Build' to true. This will disable the `[CameraRig]` prefab so we can spectate in the editor, and allow another build to run on the same machine alongside the editor.

Run both builds, one on each machine. Press play in the editor. If everything is working, you should see packets routing through the Holojam Relay application and two player heads being synchronized in the scene via the `Actor Avatar` objects. `Player1` and `Player2` should both be tracked.

### Vive Room Calibration

Unless you did the room setup exactly the same on both Vive machines, the player positions are probably a little bit off. You can correct this using Holojam's Vive calibration tool.

With both builds and the Unity editor running, select the `HolojamViveModule` object and set 'Can Calibrate' under the `Vive Calibrator` component to **true**.

Now, inside each Vive, connect a single controller. Take both controllers, hold them in the same place, and press the grip buttons. The Vives are now calibrated to the same shared space.