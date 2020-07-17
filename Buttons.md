**Buttons** are everywhere in Minecraft: in the title screen, the pause menu, and — you guessed it — LibGui screens!

There are two types of buttons: the plain and simple `WButton`, and the switch-like `WToggleButton`.

## Regular buttons ([`WButton`][WButton])
`WButton` represents a normal Minecraft-style button that runs code when you click it.

```java
WButton button = new WButton(new LiteralText("Hello, world!"));
button.setOnClick(() -> {
    // This code runs on the client when you click the button.
    System.out.println("Button clicked!");
});
```

> TODO: Add screenshot

Note that buttons are always 20 pixels high.

### Adding an icon

Since LibGui 2.2.0, buttons can also have small icons drawn on them.
Currently, icons can be a texture ([`TextureIcon`][TextureIcon]) or an item ([`ItemIcon`][ItemIcon]).

```java
// Paints a sandstone block as the button's icon:
button.setIcon(new ItemIcon(new ItemStack(Items.SANDSTONE)));
```

> TODO: Add screenshot

## Toggle buttons ([`WToggleButton`][WToggleButton])

> TODO: Add toggle button documentation

[WButton]: https://cottonmc.github.io/docs/libgui/io/github/cottonmc/cotton/gui/widget/WButton.html
[TextureIcon]: https://cottonmc.github.io/docs/libgui/io/github/cottonmc/cotton/gui/widget/icon/TextureIcon.html
[ItemIcon]: https://cottonmc.github.io/docs/libgui/io/github/cottonmc/cotton/gui/widget/icon/ItemIcon.html
[WToggleButton]: https://cottonmc.github.io/docs/libgui/io/github/cottonmc/cotton/gui/widget/WToggleButton.html