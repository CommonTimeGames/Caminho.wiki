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

Here, we add our first node. Note the three important properties that get set here:
* **name**: A unique name for our node. When moving from node to node, Caminho looks for nodes by name.
* **text**: This identifies our node as a Text Node, and indicates what text should be shown to the user.
* **next**: This identifies what node Caminho should visit next. Again, nodes are identified by name.
* **start**: This tells Caminho that our dialogue should start with this node. Only one node should have this property.

    