[Return to Tutorials](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki/Tutorials)

In this tutorial, you'll create Mercury Messages that run over a Network.

We're going to be building off of the scene from Tutorial 1. While not required, we recommend having completed Tutorial 1 prior to this tutorial.

# [Photon Unity Networking (PUN)](https://www.photonengine.com/pun)

PUN is the third party networking API supported by Mercury. Mercury has built in functionalities that make using PUN 2, the latest version of the PUN API, easy to use.

## Create Photon Account

In order to use PUN 2, you must create a free Photon account. This can be done by going to `Sign In` on Photon's website found [here](https://assetstore.unity.com/packages/tools/network/pun-2-free-119922).

## Create A Photon Application

Once your account has been made, we have to create a new Photon Application for the Tutorial to run on. Go to `DashBoard > Your Applications > Create A New App`.

For this application we want to use the following settings:

* `Photon Type`:
    * `Photon PUN`, since we will be using Photon PUN 2 for the tutorial.
* `Name`:
    * `Mercury Tutorial 5` (or any other name you want!)
* `Description`:
    * We do not need a description for this application. You may add one here if you choose to do so.
* `Url`:
    * We do not need a url for this application.

Once you click create, you will be able to see your application on the Photon Dashboard. Save the Application's `App ID` as we will need it for linking Unity to the PUN Application.

## Download PUN 2 Package

Next, PUN 2 must be downloaded and added to your Unity project. To do so, please download the PUN 2 package found [here](https://assetstore.unity.com/packages/tools/network/pun-2-free-119922). This package can also be downloaded through the Unity Asset Store by searching `PUN 2 - Free`.

Once imported into the project, the Photon Setup Wizard will appear and ask for your `App Id` which was saved from the previous step. Enter this into the Wizard and click `Setup Project`.

If the Photon Setup Wizard does not appear, it can be found by going into `Window > Photon Unity Networking > PUN Wizard`.

Now that the application is linked, it is time to start using Mercury and Photon!

# Connect Scene to Photon

We must add some additional code to use the application we created on the Photon Dashboard. Open `T5_SceneController.cs` (this script is the same script from Tutorial 1).

In the `T5_SceneController.cs` script perform the following changes:

* We need add the following directives:

```C#
using Photon.Pun;
using Photon.Realtime;
```

* We need to connect to Photon using the AppId. Add the following line of code to the `Start` function:

```C#
PhotonNetwork.ConnectUsingSettings();
```

* We need access to Photon callbacks when connecting and disconnecting to our application. Change the extended class for the script to now say:

```C#
public class T5_SceneController : MonoBehaviourPunCallbacks
```

* When we connect to the Photon application, Photon first attempts to connect to an existing "room". We want to ensure that our scene is synced with the room's scene if we are able to connect. Add the following method:

```C#
public override void OnConnectedToMaster()
{
    PhotonNetwork.AutomaticallySyncScene = true;
    PhotonNetwork.JoinRandomRoom();
}
```

* If no room exists, we need to create a room and join. Add the following method:

```C#
public override void OnJoinRandomFailed(short returnCode, string message)
{
    int randomRoomNumber = Random.Range(0, 1000);
    RoomOptions roomOptions = new RoomOptions();
    roomOptions.IsVisible = true;
    roomOptions.IsOpen = true;
    roomOptions.MaxPlayers = (byte)5; // Or whatever you want

    PhotonNetwork.CreateRoom("Room" + randomRoomNumber, roomOptions);
}
```

# Send Networked Messages

To send networked messages, we must revisit our MmMetadataBlock to add a few parameters.

* In the `MmMetadataBlock` for our `MmInvoke`, we must use the `MmSelectedFilter` flag which in this case we use `MmSelectedFilter.All`. Additionally, we must use the `MmNetworkFilter.Network` flag to indicate that our message should be networked. MmInvoke should now look like:

```C#
_myRelayNode.MmInvoke(MmMethod.SetActive, active, new MmMetadataBlock(MmLevelFilter.Child, MmActiveFilter.All, MmSelectedFilter.All, MmNetworkFilter.Network));
```

* Attach the `T5_SceneController.cs` script to our SceneController.

* We add the `MmNetworkResponderPhoton.cs` script to our SceneController. You should see a `PhotonView` automatically added to the SceneController. This script makes the SceneController the sender and receiver of networked Mercury messages.

