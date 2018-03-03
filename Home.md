Welcome to the Caminho wiki!

If you’ve ever made an RPG, visual novel, or adventure game, you know that coding character dialogue can be a pain. The logic, often scenario-specific, is difficult to abstract, and can quickly complicate your code base.

Caminho solves this problem by separating dialogue logic from your game code entirely. Caminho handles traversing complex dialogue trees, while reporting back to your game engine what the user should see at a given moment (text, etc).

This approach has some nice advantages:
* Dialogues can be updated without recompiling.
* Dialogues can be tested and debugged outside your game.
* Game code (even your entire engine) can be refactored and replaced without disturbing your content.

It’s important to note that Caminho does not handle any UI rendering (such as showing dialogue windows). That is still the responsibility of your game code. Caminho merely presents content to your game engine, such as the text to be displayed.

That being said, some of the runtime platforms (such as Caminho-Unity) may include examples of how dialogue UI could be displayed.

Let’s delve into how Caminho works, then try writing some dialogues ourselves!
