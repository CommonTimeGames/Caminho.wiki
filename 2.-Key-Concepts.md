## What are Nodes? ##

At its heart, Caminho is a node-based dialogue system.

To use it, first you create a dialogue file that defines one or more _nodes_. 

A _node_ contains:
* Useful content (such as text to be displayed)
* A link to another node.

Caminho loads your dialogue file and follows these links from node to node, presenting the node content to your game engine at each step. That’s it!

For example, let’s examine this simple dialogue:
    
`(1) “Hello, World!” 
    ->  (2) “Welcome to Caminho!” 
        -> (3) “Good bye!”`

This dialogue contains three nodes, in sequential order:

**1) Hello, World!**
* Caminho starts here. 
* This is a Text Node, which will instruct your game engine to show a block of text to the user.
* It is linked to node (2).
* When you call Continue(), Caminho will travel to  Node (2).
	
**2) Welcome to Caminho**
* This is also a Text Node.
* It is linked to node (3).
* When you call Continue(), Caminho will travel to Node (3).
	
**3) Good bye!** 
* This is - you guessed it - another Text Node.
* However, this is the last node in the sequence. 
* When you call Continue(), Caminho will end the dialogue.

To express this more succinctly in code:

    c = Caminho:new()

    c:Start{name=“hello”}
    print(c.current.text) -> — ‘Hello, World!’

    c:Continue()
    print(c.current.text) -> — ‘Welcome to Caminho!’

    c:Continue()
    print(c.current.text) -> — ‘Have a nice day!’

    c:Continue()
    print(c.current.text) -> — ‘nil’

Note that the dialogue did not have to end with node (3). We could have added yet another node (4) , or even linked back to node (1) to form a cycle. (In that case, the dialogue would continue forever, until we call End()). Caminho is pretty flexible - it will happily travel from node to node until it runs out of nodes entirely.

There are only three rules to observe when creating a dialogue file:

* Each node can be linked to at most one other node.
* If Caminho reaches a node with no other links, that is the end of the dialogue.
* One of the nodes must be the start node.

There are a few exceptions to these rules, but we’ll talk about that later.

## Context

Each instance of the Caminho engine maintains a _context_. A context is a dictionary of key-value pairs that can hold information that your game might be interested in.

For example, if your game has a romance subplot, you might need to need to track the level of affection a character has for the player. You could increment this value when the player does something nice, and decrement this value when the player does something mean.

    c = Caminho:new()
    c.context.affection = 0

    -- Give the character a flower
    c.context.affection = c.context.affection + 1

    -- Give the character a slimy frog
    c.context.affection = c.context.affection - 1 

When writing dialogues, you can use nodes to check, set and change context values.

You can also change context values from your game code. For example, if you hit the character with a stick, their affection value might decrease. For more information on how to do this, check the wiki for your particular runtime (Caminho-Unity, for example)

## Node Types

Caminho provides a variety of Nodes you can use to implement your dialogue and character logic.

**Text Node** - This node instructs your game engine to display a block of text to the user. 

**Multi-Choice Node** - Like a Text Node, this displays a block of text to your user. However, this also presents the user with one or more choices. Each choice can be linked to a different node to continue the dialogue.

When Caminho is at a Multi-Choice node, you must pass the selected choice to Continue(). For example, to choose the first option, choose Continue(1). To choose the second option, choose Continue(2). If you do not supply a value, Caminho will not advance the dialogue.

**Wait Node** - This node instructs the Caminho engine to wait for a specified number of seconds, then automatically continue.

**Event Node** - This node does nothing on its own, but signals your game code that something interesting has happened. It’s up to your game code to do something useful with this event, then call Continue() to continue the dialogue. 

This is most often used to call a method in your native runtime (C++, C#, Java, etc) 

**Set Value** - This node is used to set a value in the current dialogue context.

**Increment Value** - This node is used to increment a value in the current dialogue context. The value must be numeric.

**Decrement Value** - This node is used to decrement a variable in the current dialogue context. The value must be numeric.

**Function Node** - This node allows you to execute some code in the Caminho engine. The code executed can do a variety of useful things, including:

* Modify/inspect context variables
* Determine which node should be visited next

**Error Node** - If something goes wrong with script execution
(syntax error, etc), the conversation will be ended, and the Error Node will be posted, with details about what went wrong.
