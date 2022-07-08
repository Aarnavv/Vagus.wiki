This chapter, contains the description, purpose and picture of all the Components of Vagus.


### 1. Cross Button

**Description** : The cross button or, the the revert button or, the stop button is a part of one of the most basic functionalities of this website. It gives the user a chance to restart the whole algorithm _from scratch_. Once it has been pressed, **Nothing** the user has added on their own remains on the screen. This includes all wall nodes, bomb node, all weight nodes, and any other options selected in the [advanced]control-panel. 

**Purpose** : It is the cross buttons responsibility to _revert_ Vagus [the website] to its original state, ie. a state in which the start and end nodes exist in their default location, a state where no wall nodes, weight nodes or bomb node is placed, a state where all the preferences of the user has vanished.

**Picture or representation** : 

![image](https://user-images.githubusercontent.com/85366995/177929445-98f0bebc-9d7e-4d00-b620-ce11a67ca28c.png)


### 2. Previous Button 

**Description** : The previous button or, the back button is part again of one of the most basic functionalities of Vagus. It gives the user a chance to remove the visualisation of the algorithm while keeping all the other components of the website intact. This means, after pressing the previous button, the website removes all the _visited_ and _path_ nodes without altering the other components like wall, weight, bomb node.

**Purpose** : To allow the user to remove just the visualisation of the algorithm.

**Picture or representation** : 

![image](https://user-images.githubusercontent.com/85366995/177930469-d88b9ddf-6eb9-4b33-a382-2a83cc4aa11d.png)

### 3. Run Button

**Description** : The Run button or, play button true to its name, runs a selection algorithm against the graph [hexboard] and all the components present on the hexboard. However, the main issue over here is that for the Run button to work properly, an algorithm _must_ be selected. Without this, it is not possible for this button to work and an error message will be displayed, asking the user to select an algorithm. This button is also part of the basic functionalities of the website. 

**Purpose** : To allow the user to visualise an algorithm based on the customizations done on the headboard or graph.

**Picture or representation** : 

![image](https://user-images.githubusercontent.com/85366995/177931448-de1a332f-71d1-4aea-a433-f83d15c32cc7.png)

### 4. Hex 

**Description** : The hex also referred to as the node, is the smallest functional unit of Vagus. It is also perhaps the most important component since it controls the outcome of algorithms. 

The hex thus, has a few "avatars" or "skins" : 
- Start node
- Bomb node 
- Visited node 
- Path node 
- End node 
- Wall node 
- Weight node 
- Hover node 
- Normal node

These skins are important however, to know them right now is not that important. In due course of time, while reading this page all these skins will be explained and given a meaning. 

**Purpose** : The purpose of the hex, is to represent a single functional unit that can be tweaked by the user. Furthermore, in Vagus "node" and "hex" are used interchangeably because to the user this looks like a hex, to the computer it is just one of the many nodes it has to work with. 

**Picture or representation** : 

![image](https://user-images.githubusercontent.com/85366995/177934064-f57a0d83-93e6-4f60-98e8-1997e371a0b3.png)

### 5. Hexboard

**Description** : The hexboard or the graph [formally] is where all the hex's are seated. It is like the canvas which holds the hexes and essentially houses all of them.

**Purpose** : The hexboard helps to connect individual components [hexes] to eachother to create meaningful patterns because, it has the capability to store connections, house bombs, assign weights and build walls.

**Picture or representation** : 

![image](https://user-images.githubusercontent.com/85366995/177955894-9e38a71a-a791-44c9-92d6-e175de3a012d.png)

### 6. Hover Hex

**Description** : By default, it is colored with [#1B8BCD] and signifies a hex the cursor is currently on.

**Purpose** : To signify the current selected hex or node

**Picture or Representation** : 

![image](https://user-images.githubusercontent.com/85366995/177962398-674442de-90a4-4d98-82be-62916fe42591.png)

### 7.0 && 7.1 End node 

**Description** : The end node or stop node is the "destination", final point till _which the path_ has to do. Generally in this project, we signify the End node as [E] standing for End.

To move this from one hex to another, one can just click on it once. This sets the property of the End node to moveable. Then, clicking on any other hex will move the End node there.

**Purpose** : Representation of the destination on the Graph.

**Picture or representation** : 

![image](https://user-images.githubusercontent.com/85366995/177991196-e226fbb2-93f5-42e6-ba9e-8b60a2b54386.png)

### 8.0 && 8.1 Bomb Node 

**Description** : The bomb node, or bomb,is _an intermediate destination_ that a path **has** to go over before joining the start node to the end node.
A real-life example would be an Uber pool algorithm, which stops at different places on route in between two points.

To add a bomb node [only one can be added], go under "addableNodes" and then click "bombNode.io". Then clicking on any hex it will turn into a bomb. 
To remove a bomb node one can just click on the hex hosting bomb node and then poof! it vanishes.

**Purpose** : To help simulate how algorithms handle multiple stops in the same path.

**Picture or Representation** : 

![image](https://user-images.githubusercontent.com/85366995/177990814-7e3c6876-3c88-48e6-bb55-f186034bf912.png)

### 9.0 && 9.1 Wall Node

**Description** : The wall node or simply wall is a blocker. A _blocker_ is essentially a hex which does not allow a path to go through it. Quite true to its name, the wall node will act as a wall between the Start node and the End node.

To add a wall node, simply go under the "addableNodes" folder and select wallNode.io. Then, any hex subsequently pressed on will turn into a wall. 
To remove a wall node, just tap on an existing wall node hex.

**Purpose** : to remove hexes from the hexboard [graph] and also create mezes and simulate unpenetrable objects in real life.

**Picture or representation** : 

![image](https://user-images.githubusercontent.com/85366995/177989060-3abe895e-1a9b-4d50-9777-af004f3c1b1f.png)

### 10.0 && 10.1 Weight Node 

**Description** : The weight node or simply a weight, helps increase the _cost_ of movement over a hex. Now imagine this to be a traffic light. The weight node can in theory signify almost anything that _costs_ more than the usual. A traffic light, bad roads or even protests. This makes algorithms react differently again, because they might choose to go through or totally ignore these. In this context, a weight acts as a "deterrent", something which makes one **not** take a path.

To add a weight node, simply go under the "addableNodes" folder and select weightNode.io. Then, any hex subsequently pressed on will turn into a weight. 
To remove a weight node, just tap on an existing weight node hex.

**Purpose** : To act as an influencer in terms of "exploration" of paths. It helps the algorithms take more informed decisions.

**Picture or representation** : 

![image](https://user-images.githubusercontent.com/85366995/177990642-d431e29c-06bc-47d4-8c6e-f97819b7aa33.png)

### 11.0 && 11.1 Start Node 

**Description** : Signifies the Starting point of the path, or from where the path is support to start calculating a route to the next destination.

**Purpose** : Helps signify the starting point. 

**Picture or representation** : 

![image](https://user-images.githubusercontent.com/85366995/177991388-f48a0151-e86f-405f-81a2-08ded769253d.png)

### 12. Folder

**Description** : This is a part of the command palette, it helps to group or "categorise" all the functionalities. They are by default expanded however, clicking on them makes them contract which makes the options under them disappear.

The types of Folders in Vagus are : 
1. algorithms : Contains a list of files having the types of algorithms possible which can be used run on the hex board.            
2. addableNodes : Contains a list of files having the addable nodes [wall,weight,bomb] which can be added to the hexboard.
3. mazes : Contains a list of files having the mazes that the website can draw on the hex board.
4. speeds : Contains a list of files having which allow the user to change the speed at which an algorithm can evaluate paths.
5. legend : Contains a list of icons and their associated meaning. 

**Picture or representation** : 

![image](https://user-images.githubusercontent.com/85366995/177995126-b80d42e0-4c89-451f-9809-be9843916010.png)

### 13. File 

**Description** : Files are contained inside folders. Each file is like a "choice". Clicking on a file allows the user to leverage the possibilities which that file brings with itself.

**Picture or representation** : 

![image](https://user-images.githubusercontent.com/85366995/177994978-41c34a2e-7af0-4c31-b013-21de1051acf8.png)

### 14. Command Palette

**Description** : Contains all the settings required to configure the hexboard and its actions.

**Picture or representation** : 

![image](https://user-images.githubusercontent.com/85366995/177995644-d1fa5a87-2920-458c-9cf7-61c92e6c25e5.png)

With this, we come to and end of the components in the website. After this, the next chapter helps the user control the actions, folders and files using videos and pictures to make this more interactive.

_Thankyou :)_
