In this section, we introduce the different ways on how you can contribute to the ROS-Mobile project. There are basically three different options: You can become a full project member, you add own nodes and make a pull request or you can simply state some improvement suggestions which helps us to improve ROS-Mobile further. Each of the options requires a different level of commitment. 

## Table of Contents 
* [Become a Project Member](#projectMember) <br/> 
* [Add your own Nodes/Widgets](#addOwnNodes) <br/> 
* [Make Improvement Suggestions](#suggestions) <br/> 


<a name="projectMember"/>

## Become a Project Member
If you think that this is a really nice project, you have some free time and you are quite good with Java and ROS, then you might want to join our project team as a full member. Feel free to contact us: <br/> 
<br/> 
rosmobile.info(at)gmail.com



<a name="addOwnNodes"/>

## Add your own Nodes / Widgets
If you like to add your own nodes to the app and contribute them to the project, we recommend the following procedure:<br/>
* Fork the repository to your own GitHub account by hitting the fork button at the upper right corner.
* Download the repository to your PC, e.g. using
```
git clone https://github.com/yourUserName/ROS-Mobile-Android.git
```

* Add your own Node/Widget by adding a new folder named _nodename_ in the _app/src/main/java/com/schneewittchen/rosandroid/widgets folder. This will be your node/widget folder which contains the main classes and functionalities. Add to your node folder the four java classes: _NodeNameData_, _NodeNameDetailVH_, _NodeNameView_, _NodeNameEntity_ <br/> 
Therefore, we recommend to simply copy an existing node folder and rename it accordingly.

![](https://github.com/ROS-Mobile/ROS-Mobile-Android/blob/Release-1.2.0/images/ExampleNodes.png)

* Adapt the four java classes:
   * NodeNameData: This class receives the ROS message specified for your node. Here, you have to handle the message and parse it that it fits to your needs, e.g. for visualization purposes. If your node can handle multiple messages, it is required that your _NodeNameData_ class can handle all of them properly.
   * NodeNameDetailVH: This class initializes the Views. In general, you do not change here anything except the class names.
   * NodeNameEntity: This is the class responsible for the instance of your node. Here, you add required parameters which may be specified by the user to handle your node. The parameters each node is required to have are _width_, _height_ and _topic_, where _width_ and _height_ specify the size your node is displayed in the Viz Tab of the app.
   * NodeNameView: This class specifies how the data, which is received and processed by the _NodeNameData_ class, is visualized. 

* Add to the _app/src/main/res/layout_ folder a _widget_detail_nodename.xml_. Again, we recommend to simply copy an existing node file and rename it. In general, none or just a few changes have to be made.

* Finally, add to the array list _widget_names_ from the _app/src/main/res/values/widgets.xml_ a new item _NodeName_ and to the array list _widget_descr_ a short description for your widget. If your app requires further resources, feel free to add them here also.

* Compile everything and your node should appear in the selection list in the Details Tab of the app. If something does not work as expected, please first check if you did all the naming conventions correctly, they are case sensitive.

* If you are satisfied with your node creation and want to share it with the community, create a pull request to our master branch
How to add your branch to our master:

Step 1: Add the remote (original repo that you forked) and call it “upstream”

    git remote add upstream https://github.com/original-repo/goes-here.git

Step 2: Fetch all branches of remote upstream

    git fetch upstream

Step 3: Rewrite your master with upstream’s master using git rebase.

    git rebase upstream/master

Step 4: Push your updates to master. You may need to force the push with “--force”.

    git push origin master --force





<a name="suggestions"/>

## Make Improvement Suggestions
If you found a bug, have a new feature request, require a new Node or more, feel free to add a new issue [here](https://github.com/ROS-Mobile/ROS-Mobile-Android/issues).

