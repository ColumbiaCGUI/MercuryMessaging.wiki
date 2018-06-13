[Return to Tutorials](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki/Tutorials)

![Basic scene layout with 3 objects.](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki/Images/Tutorial2/Tutorial2.png)

In this tutorial, we'll explore some basic routing options with Mercury Messaging.

Mercury Messages are highly customizable. Both in terms of payload of the message and routing capabilities.

# Messaging Routing: [MmMetadataBlock](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_metadata_block.html)
Messages contain a MetadataBlock which defines a number of variables used by Relay Nodes in routing decisions.
* Level flag: In the relay node’s routing table, other relay nodes can be either “child” or “parent,” with responders always designated as “self.”  Can include one or more of: 
   * Children
   * Self 
   * Parents
* Active flag: This specifies whether a message should be passed to active components only or also to disabled components (assuming that the application supports enabling and disabling components). Supports:
   * ActiveOnly
   * All 
* Selected flag: It enables the programmer to define one or more components as selected and pass messages only
to those components. Basic MmRelayNodes don't use this for routing. The [MmRelaySwitchNode](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_relay_switch_node.html), described in [Tutorial 6](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki/Tutorial-6:-Switch-Nodes-and-Advanced-Routing), allows only one of the children of the relay node to be selected at a given time and passes messages to only that selected child. Supported values:
   * SelectedOnly
   * All
* Mercury tags. Are an enumerated set of application-specific flags. 
   * By default, messages are assigned the “everything” tag and are propagated to all responders without paying attention to this flag. Setting this flag to anything other than the default value allows the programmer to limit responders to those that have the matching tag assigned in the routing table.
* Network flag. This allows programmers to easily specify whether messages should be propagated across network connections, if any. Supports:
   * LocalOnly
   * NetworkOnly
   * Both

# Scene set-up
* To get started, open up the Tutorial2_Base scene.
* The scene contains 3 objects: a Cube, Cylinder, and Sphere.
   * Start by adding a MmRelayNode to each item (select each item, then **Add Component**, then type MmRelayNode).
* Now we'll want to set up the Mercury hierarchy. The cube will be the parent of the Cylinder, which in turn is a parent of the Sphere.
   * Select the cube
   * Press the "+" button in the routing table, and then drag-and-drop the Cylinder GameObject onto the empty behavior field for the newly created row. 
   * You should see that the name field is taken from the GameObject name automatically. Additionally, the item is labeled a "Child" level item. 
       * You can change the name if you want.
   * Now select the Cylinder, create a new entry in the routing table, and drag-and-drop the sphere GameObject into the behavior field.
   * Great! You've set up the relationships in the Mercury hierarchy.
* Next, we'll need to add some MmBaseResponders to the Cube and Sphere.
    * Select each GameObject, then **Add Component**, then type MmBaseResponder.

# Message invocation
Now let's create a script that can send a message through the relay node to it's children.

* In your project folder, create a new C# script. Let's name this "T2_SceneController.cs." Open the file to edit.
* Add this component to the cylinder object.
* Open the script in an editor.
* Add the "using MercuryMessaging;" directive to the top of the file, under the current list of directives.
* Since this script isn't an MmResponder, let's get a handle to the MmRelayNode on the same object.
* Create a member variable in the script to store the relay node. 
* Also, create two member variables to store our current state, per direction.

```
MmRelayNode _myRelayNode;
bool activeUp = true;
bool activeDown = true;
```

* Your `Start` function should look like this:

```
        public void Start () {
            _myRelayNode = GetComponent<MmRelayNode>();
        }
```

* Let's add a few lines in the Update method to handle input. 
   * If the space bar is pressed, a message will be sent to this object's childrens' relay nodes. 
   * If the enter button is pressed, a message will be sent to this object's parents' relay nodes.
Your update method should look like this:
```
        void Update () {
            if(Input.GetKeyDown(KeyCode.Space))
            {
                activeUp = !activeUp;
                _myRelayNode.MmInvoke(MmMethod.SetActive, activeUp);
            }
            else if(Input.GetKeyDown(KeyCode.Return))
            {
                activeDown = !activeDown;
                _myRelayNode.MmInvoke(MmMethod.SetActive, activeDown);
            }
         }
```

This uses the default routing block provided by Mercury. 

# Test Scene
We're ready to test.

* Go back to your Unity scene and press Play.
* Once the scene is started: 
   * Press the space bar to toggle the Sphere in the scene.
   * Press the enter button to toggle the Cube in the scene.

With the code we have, we'll run into certain issues.
* We can only affect the child object, the Sphere.
* We also can't turn it back on.
   * This is because we didn't specify a metadata block. We're relying on the default one, which sends a message to "self" and "children" level responders and relay nodes. Additionally, it routes only to objects whose GameObjects are enabled. Obviously, once we've sent a SetActive:false message, the GameObject will be off and the next call won't execute on it by default.

Let's fix that.

# The Metadata Block
We'll want to add a metadata block to each MmInvoke.
In both calls, we'll want to make sure we set the ActiveFilter parameter to true.


```
        void Update () {
            if(Input.GetKeyDown(KeyCode.Space))
            {
                activeUp = !activeUp;
                _myRelayNode.MmInvoke(MmMethod.SetActive, activeUp,
                   new MmMetadataBlock(MmLevelFilter.Child, MmActiveFilter.All));
            }
            else if(Input.GetKeyDown(KeyCode.Return))
            {
                activeDown = !activeDown;
                _myRelayNode.MmInvoke(MmMethod.SetActive, activeDown,
                   new MmMetadataBlock(MmLevelFilter.Parent, MmActiveFilter.All));
            }
         }
```

# Test Again
Let's test again.

* Go back to your Unity scene and press Play.
* Once the scene is started: 
   * Press the space bar to toggle the Sphere in the scene.
   * Press the enter button to toggle the Cube in the scene.

Now toggling is working properly.

Awesome, you have explored basic routing!

In the [next tutorial](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki/Tutorial-3:-Creating-your-own-Mercury-responders) you'll create your own responders.