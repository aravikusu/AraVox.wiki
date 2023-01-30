AraVox was born to handle a specific use-case I often find myself in: starting projects with friends but the only one who can code or use Godot Engine (and has that interest to begin with) being me. Since I mostly create text-heavy games such as RPG's, it created a scenario where I wasn't necessarily in-charge of the world building or writing dialogue, and that meant a certain disconnect happened when my friends sent me notes for how they wanted a conversation to go.

I would get notes that would always have different formatting, sometimes just scatterbrained thoughts.

```
X should say this.
Y Should then respond...

On line 4 X should have red text here, and it should shake...
On the "goodbye" should be random between two options: "See ya", "Later"
...
...
...
```

These notes told me how to implement things... but I would always have to clean all this up and properly format it. This was fine... but it took too long. All the manual labor, not just for fixing things up, but also to adjust things when eventual changes came in.

So I started thinking about how to improve this situation. There is an already existing (and fantastic) addon for Godot already: [Dialogue Manager](https://github.com/nathanhoad/godot_dialogue_manager). I first thought to use this addon due to its ease of use and easy to understand syntax. But it didn't fix my main problem: I'm the only one in Godot on my projects, so I still need to format and interpret my friends' intentions correctly. This is what I wanted away from. So with this, and possibly because I thought it'd be a fun project, I created AraVox.

AraVox has one goal: To ensure that a writer can fully write everything with the help of defined easy-to-use functions and data and then have the game generate it as the writer intended. While the syntax is different, the concept is not too dissimilar from [handlebars](https://github.com/handlebars-lang/handlebars.js).

If you have this problem AraVox is for you. Otherwise you should probably just stick to Dialogue Manager.