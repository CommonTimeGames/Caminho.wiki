Now that we've learned some key concepts, let's jump right into writing some dialogue.

Like Caminho itself, Caminho dialogue files are written in Lua. If you've never written in Lua before, don't worry - it's easier than it looks! Just follow the examples closely.

Let's start with a simple dialogue file:

**hello.lua**

    require('dialogue')

    local d = Dialogue:new()
  
    d:add{name="a", text="Hello, World!", next="b", start=true}
    d:add{name="b", text="Welcome to Caminho!", next="c"}
    d:add{name="c", text="Good bye!"}

    return d



    
