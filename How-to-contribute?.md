In this section, we introduce the different ways on how you can contribute to the ROS-Mobile project. There are basically three different options: You can become a full project member, you add own nodes and make a pull request or you can simply state some improvement suggestions which helps us to improve ROS-Mobile further. Each of the options requires a different level of commitment. 

## Table of Contents 
* [Become a Project Member](#projectMember) <br/> 
* [Add your own Nodes](#addOwnNodes) <br/> 
* [Make Improvement Suggestions](#suggestions) <br/> 


<a name="projectMember"/>

## Become a Project Member
If you think that this is a really nice project, you have some free time and you are quite good with Java and ROS, then you might want to join our project team as a full member. Feel free to contact us: <br/> 
<br/> 
rosmobile.info(at)gmail.com



<a name="addOwnNodes"/>

## Add your own Nodes
If you like to add your own nodes to the app and contribute them to the project, we recommend the following procedure:<br/>
* Fork the repository to your own GitHub account by hitting the fork button at the upper right corner.
* Add your own Node by adding a new folder named _nodename_ in the _app/src/main/java/com/schneewittchen/rosandroid/widgets folder. This will be your node folder which contains the main classes and functionalities. Add to your node folder the five java classes: _NodeNameData_, _NodeNameDetailVH_, _NodeNameNode_, _NodeNameView_, _WidgetNodeNameEntity_ <br/> 
You can easily orientate yourself on already existing nodes when creating the individual classes.
* Add to the _app/src/main/res/layout_ folder a _widget_detail_nodename.xml_ for defining required details for visualization and control which have to be set by the user itself. Again, we recommend to orientate yourself on already existing .xml files when creating the detail layout.
* Add into the array list _widget_names_ from the _app/src/main/res/values/widgets.xml_ a new item NodeName and possible other resources required by your node.
* Compile everything and your node should appear in the selection list in the Details Tab of the app. If something does not work as expected, please first check if you did all the naming conventions correctly, they are case sensitive.
* Create a pull request to our master branch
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

