# Basics

## Introduction

### What an element is?

Elements are basic building blocks for the game. They represent the [_ViewModel_](ViewModel) in the [MVVM pattern](MVVM pattern). In the game world it can be a player, weapon, menu screen or any other game entity. Element holds only the data associated with the game’s entity. For example, _Player_ element could contain information about player’s properties like health, running speed, obtained weapons or actions; Shoot, TakeDamage or Die.

![](https://dl.dropboxusercontent.com/u/75445779/uFrame_wiki/Screenshot_90.png)

Technically, an _Element_ is a node defined in the graph that contains informations used to create _ViewModel_ and _Controller_ classes.

![](https://dl.dropboxusercontent.com/u/75445779/uFrame_wiki/node_to_code_generation.png)

Elements in itself doesn’t contain any logic. They are also completely game engine independent meaning that they have no knowledge of Unity related elements like game objects or components.

Each element can be represented in the game world through a [View](Views). _View_ is a _MonoBehaviour_ that will take the data from the element and represent it in the game. For example, it’ll play the die animation when the player’s health reaches zero.

### What is it for?

You can use it to model the game world entities with their attributes and actions even before making any Unity related stuff. They’ll be later represented visually in the game.

## Designer

### Designer Overview

#### Creating New Elements

You can add new elements to any [_Subsystem_](Subsystems) graph. To add an element, right-click on the canvas and select _Add Element_.

![](https://dl.dropboxusercontent.com/u/75445779/uFrame_wiki/Screenshot_91.png)

#### Editing Elements

You can add new attributes (Properties, Collections and Commands) with the “+” button. Each attribute has a name and a type. For commands the type is the command’s argument type.

You can double click on the Element’s header to go into the Element graph. Some nodes and connections can be added only there.

![](https://dl.dropboxusercontent.com/u/75445779/uFrame_wiki/Screenshot_92.png)

### Element Attributes

#### Properties

Properties are like a C# class properties but more powerfull. When changed, they can invoke [_State Machine_](Reactive State Machines) transitions and [_Computed Properties_](Computed Properties). (Read more in the [Code section](#code)).

You can select the property type from a list:

![](https://dl.dropboxusercontent.com/u/75445779/uFrame_wiki/Screenshot_93.png)

or you can drag another element, [Type Reference](Type References), [Enum](Enums) or [StateMachine](StateMachine) to use its type:

![](https://dl.dropboxusercontent.com/u/75445779/uFrame_wiki/Screenshot_94.png)

Linking a property to a view can make it a [Scene Property](Scene Properties)

Use them to define entity’s features like health, damage, etc.

#### Collections

Collections can store multiple elements of the same type like multiple menu screens that can be displayed/hidden on demand.

![](https://dl.dropboxusercontent.com/u/75445779/uFrame_wiki/Screenshot_95.png)

You can subscribe to changes in the collections and execute custom actions when an element is added/removed from the list.

#### Commands

Commands allow to change data inside an element. If player gets damage, the _TakeDamage_ command can be executed to descrease the player’s health. Usually, the _ViewModel_ data should not be changed directly but only through the use of the defined commands. There are however use cases where VMs data can be changed directly from the _View_ (through bindings) or by [_Services_](Services).

[link to an example]

The actual implementation of the command is not stored inside the _ViewModel_ but inside its [controller](Controllers). When a ViewModel’s command gets called, it executes the command’s implementation defined in the controller. The controller then changes the _ViewModel_ data what next triggers [bindings](Bindings) defined in the _View_.

![](https://dl.dropboxusercontent.com/u/75445779/uFrame_wiki/uFrame_MVVM_flow.png)

### Linking Elements Together

**How to link elements together?**

Hover over the Element’s header or any of it’s attributes/commands. You’ll see a black arrow. Click the arrow and while holding the mouse button, move the end of the connection line to the enter point of other diagram node.

![](https://dl.dropboxusercontent.com/u/75445779/uFrame_wiki/Screenshot_96.png)

**What does it mean to link an element?**

It really depends on what node types are linked with the element.

I you make a connection from a property to another node then the node’s type will become type of the property. The same is true for _Collections_.

You can think of a _Collection_ as a `IList<nodeType>`. In fact, collections as well as properties and commands are implemented in a more advanced way. You can read about it [here](some page with detailed explanation how properties, collections and commands are implemented).

If you make a connection from a _Command_ to another node, then the command will accept a parameter of a type of that node. 

The only exception is special Command Node, allows you to redesign command class using the diagram. This allows you to define properties and collections right on the diagram.

### Context Menu

* Element header
  * **Rename**

    Renames the node. Such a rename will cause changes in the generated code, after you hit save and compile. uFrame will take care about designer files, but sometimes you will have to fix you code
  * **Open**

    Open nodes source code in external editor. You choose to open non-editable designer files or editable _ViewModel_ and _Controller_ files.
  * **Hide**

    Allows to hide nodes that you don’t want to be on the diagram. You can restore node by clicking on the canvas and selecting node from the _Show Item_ -> _<Graph Name>_ menu. It is important to note, that Hide is not the same as Remove, as Node still present in the system and you can show it in any graph, which supports corresponding node type.   
* Element’s Property/Collection/Command
  * **Delete**
  * **Move Up**
  * **Move Down**
* Element’s Link head
  * **Disconnect**
* Canvas
  * **Add new node**
  * **Show Item**

## Code

### How elements are represented in the code?
After creating an _Element_, setting its properties and recompiling, uFrame will create two editable files: _{ElementName}ViewModel_ and _{ElementName}Controller_.

Each of those files is empty by default and is intended to by filled with implementation by the user.

Each file inherits from a base class (_{ElementName}ViewModeBase_ and _{ElementName}ControllerBase_ respectively) that conteins all the data represented by the _Element_ node in the designer (the graph) and MVVM methods.

### ViewModel

[_ViewModel_](ViewModel) is a class where all the data associated with a game entity is kept. You can also implement there [Computed Properties](Computed Properties), initialize [State Machines](Reactive State Machines), implement your own serialization methods  and define any other methods you need.

### Controller

[_Controller_](Controller) is created along with the _ViewModel_ and it’s responsible for implementing logic behind the _ViewModel_. Any command that is specified in the graph _Element_ will be implemented here.

[Add example code]

# Advanced

## Properties

(use cases, ..)

## Collections

(use cases, ..)

## Commands

(use cases, ..)

## Inheritance

You can connect two elements together to make one of the inherit all attributes from the other one. In the example below, _SettingsScreen_ Element will contain the _IsActive_ property and _Close_ command of its parent _SubScreen_.

![](https://dl.dropboxusercontent.com/u/75445779/uFrame_wiki/Screenshot_97.png)

## Code
Generated code (behind the scenes).
All elements defined in the designer will be converted to C# code after hitting the _Save & Compile_ button. uFrame will split the code into editable files (classes) which can be edited by the user and non-editable which should not be edited. The non-editable files will be regenerated after each assembly reload (recompilation).

For more info see the topic [uFrame File Structure](uFrame File Structure).

# Tips
How to organize elements

# FAQ

# Troubleshooting

# Archive

# Contribute
If you have any suggestions regarding this page, please create an issue and describe the change you would like to suggest.
