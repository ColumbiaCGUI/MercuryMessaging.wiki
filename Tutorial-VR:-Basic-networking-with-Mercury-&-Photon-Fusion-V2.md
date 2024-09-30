[Return to Tutorials](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki/Tutorials)

In this tutorial, you'll create Mercury Messages that run over a Network.

We're going to be building off of the scene from Tutorial 1. While not required, we recommend having completed Tutorial 1 prior to this tutorial.

# [Photon Fusion 2](https://doc.photonengine.com/fusion/current/fusion-intro)

Fusion 2 is the third party networking API supported by Mercury as well. Mercury has built in functionalities that make using Fusion 2, the latest version of the Fusion API, easy to use.

## Create Photon Account

In order to use Fusion 2, you must create a free Photon account. This can be done by going to `Sign In` on Photon's website found [here](https://assetstore.unity.com/packages/tools/network/photon-fusion-267958).

## Create A Photon Application

Once your account has been made, we have to create a new Photon Application for the Tutorial to run on. Go to `DashBoard > Your Applications > Create A New App`.

For this application we want to use the following settings:

* `Photon Type`:
    * `Photon Fusion`, since we will be using Photon Fusion 2 for the tutorial.
* `Name`:
    * `Mercury Tutorial VR` (or any other name you want!)
* `Description`:
    * We do not need a description for this application. You may add one here if you choose to do so.
* `Url`:
    * We do not need a url for this application.

Once you click create, you will be able to see your application on the Photon Dashboard. Save the Application's `App ID` as we will need it for linking Unity to the PUN Application.

## Download Fusion 2 Package

Next, Fusion 2 must be downloaded and added to your Unity project. To do so, please download the Fusion 2 package found [here](https://assetstore.unity.com/packages/tools/network/photon-fusion-267958). This package can also be downloaded through the Unity Asset Store by searching `Photon Fusion`.

Once imported into the project, the Photon Fusion Hub will appear and ask for your `Fusion App Id` which was saved from the previous step. Enter this into the Hub and exit Fusion Hub.

If the Photon Fusion Hub does not appear, it can be found by going into `Window > Tools > Fusion > Fusion Hub`.

Now that the application is linked, it is time to start using Mercury and Photon Fusion!

# Connect Scene to Photon

First, we should create a game object as manager to use Photon Fusion: create an empty game object named Manager under the scene `Assets > MercuryMessaging > Tutorials > TutorialVR > TutorialVR.unity`. 

Then attach the script named "NetworkManager.cs" and "ConnectionManager.cs" under Assets folder to this created empty game object. These two scripts files are only examples for `Assets > Scene > VRTutorial` and we can modify it on needs. 

Next, attach the "RunnerPrefab" from `Assets > Prefabs` to the NetworkManager as public variables. You can find "PlayerPrefab" and "Speaker" prefab under Prefabs folder. 

![RunnerPrefab example](https://github.com/ColumbiaCGUI/MercuryMessaging/blob/xichen0418/Assets/Pictures/RunnerPrefab.png)

After setting these up, we must add some additional code to use the application we created on the Photon Dashboard. Create and Open `T5_fusion_controller.cs` under SceneController (replace the script named T5_SceneController from Tutorial 1).

In the `T5_fusion_controller.cs` script perform the following changes:

* We need add the following directives:

```C#
using Fusion;
```

* We need to connect to Photon using the AppId. Add the following line of code to the `Start` function:


* We need access to Photon callbacks when connecting and disconnecting to our application. Change the extended class for the script to now say:

```C#
public class T5_fusion_controller: NetworkBehaviour
```

* In the network manager we used before, it will help us connect and join the room based on the room ID text from the TMPInputField inside ConnectionManager section and we only need to care about button input to the system. Go to `Assets > Samples > XR Interaction Toolkit > 2.5.4 > Starter Assets` and make sure you added "RightPrimary" to "XRI Default Input Actions" (we will use button 'A' on Oculus controller to trigger user input). Change the Update function for the script to now say:

```C#
 void Update()
    {
        networkRunner = networkObject.Runner;
        if(networkRunner==null)
        {
            return;
        }
        if(networkRunner.IsRunning== false)
        {
            return;
        }
        if (turnOffAction.triggered)
        {
            active = !active;
            _myRelayNode.MmInvoke(
                MmMethod.SetActive,
                active,
                new MmMetadataBlock(MmLevelFilter.Child, MmActiveFilter.All, MmSelectedFilter.All, MmNetworkFilter.Network)
            );
            _myRelayNode.MmInvoke(
                MmMethod.SetActive,
                !active,
                new MmMetadataBlock(MmLevelFilter.Parent, MmActiveFilter.All, MmSelectedFilter.All, MmNetworkFilter.Network)
            );
        }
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
