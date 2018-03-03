Now that we've learned some key concepts, let's jump right into writing some dialogue.

## Dialogue Files

Like Caminho itself, Caminho dialogue files are written in Lua. If you've never written in Lua before, don't worry - it's easier than it looks!

Let's start with a simple dialogue file:

**hello.lua**
```lua
require('dialogue')

local d = Dialogue:new()
  
d:add{name="a", text="Hello, World!", next="b", start=true}
d:add{name="b", text="Welcome to Caminho!", next="c"}
d:add{name="c", text="Good bye!"}

return d
```
Let's examine this file line by line:

```lua
require('dialogue')
```

This first line is always required. It imports Caminho's classes and methods, which we'll use to create dialogue data.

```lua
local d = Dialogue:new()
```

Next, we create a new Dialogue object. When loading our file, Caminho loads this object into memory, and uses it to run our dialogues.
```lua
d:add{name="a", text="Hello, World!", next="b", start=true}
```

Here, we add our first node. Note the four important properties that get set here:
* **name**: A unique name for our node. When moving from node to node, Caminho looks for nodes by name.
* **text**: This identifies our node as a Text Node, and indicates what text should be shown to the user.
* **next**: This identifies what node Caminho should visit after this node, when we call Continue().
* **start**: This tells Caminho that our dialogue should start with this node. Only one node should have this property.

The name of this node is "a", it will show the text "Hello, World", and the node following it is node "b"
```lua
d:add{name="b", text="Welcome to Caminho!", next="c"}
```
Here, we define node "b". It will show the text "Welcome to Caminho!", and the node following it is node "c". Starting to see a pattern here?
```lua
d:add{name="c", text="Good bye!"}
```
Here, we define node "c". It will show the text "Good bye!" No node is defined in **next**, so after this node, Caminho will end the conversation.
```lua
return d
```
This last line is always required; when this file is read, this last line returns our dialogue to Caminho's loader so it can be processed.

## The Simulator

Now that we've written our dialogue, let's try it in the Simulator. The Simulator lets us test dialogue files outside a game, making sure they behave as expected.

In this example, we are going to use the Lua simulator:

    $ lua run.lua hello.lua 

    Loaded dialog 'hello.lua', package 'default'
    [Text] Hello, World!
    Press ENTER to continue...

    [Text] Welcome to Caminho!
    Press ENTER to continue...

    [Text] Good bye!
    Press ENTER to continue...

    Complete!

The simulator steps from node to node as we expect, starting at "a" ("Hello, World!"), moving to "b" ("Welcome to Caminho"), and finishing at "c" ("Good bye!")

## Running Our Dialogue

So now you've written an awesome game, and all that's left is to add character dialogue. It's time to integrate Caminho into our game code. This example is in Lua, but the syntax is very similar across runtimes:

```lua
require('caminho')

local c = Caminho:new()

function Update(delta)
  if isPressed(Action.Talk) then
    c:Start{name=“hello”}
  elseif isPressed(Action.Continue) then
    c:Continue()
  elseif isPressed(Action.Cancel) then
    c:End()
  end
end

function Draw(delta)
  if c.status == "active" and c.current.node.text then
    DrawText(c.current.node.text)
  end
end
```
    