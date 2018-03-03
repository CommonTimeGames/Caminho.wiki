Now that we've learned some key concepts, let's jump right into writing some dialogue.

Like Caminho itself, Caminho dialogue files are written in Lua. If you've never written in Lua before, don't worry - it's easier than it looks!

Let's start with a simple dialogue file:

**hello.lua**

    require('dialogue')

    local d = Dialogue:new()
  
    d:add{name="a", text="Hello, World!", next="b", start=true}
    d:add{name="b", text="Welcome to Caminho!", next="c"}
    d:add{name="c", text="Good bye!"}

    return d

Let's examine this file line by line:

    require('dialogue')

This first line is always required. It imports Caminho's classes and methods, which we'll use to create dialogue data.

    local d = Dialogue:new()

Next, we create a new Dialogue object. When loading our file, Caminho loads this object into memory, and uses it to run our dialogues.

    d:add{name="a", text="Hello, World!", next="b", start=true}

Here, we add our first node. Note the four important properties that get set here:
* **name**: A unique name for our node. When moving from node to node, Caminho looks for nodes by name.
* **text**: This identifies our node as a Text Node, and indicates what text should be shown to the user.
* **next**: This identifies what node Caminho should visit after this node, when we call Continue().
* **start**: This tells Caminho that our dialogue should start with this node. Only one node should have this property.

The name of this node is "a", it will show the text "Hello, World", and the node following it is node "b"

    d:add{name="b", text="Welcome to Caminho!", next="c"}

Here, we define node "b". It will show the text "Welcome to Caminho!", and the node following it is node "c". Starting to see a pattern here?

    d:add{name="c", text="Good bye!"}

Here, we define node "c". It will show the text "Good bye!" No node is defined in **next**, so after this node, Caminho will end the conversation.

    return d

This last line is always required; when this file is read, this last line returns our dialogue to Caminho's loader so it can be processed.



    