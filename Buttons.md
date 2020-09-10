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

When adding a button to a panel you must provide a width so that it renders correctly:
```java
// Widget, X, Y, Width, Height
root.add(button, 20, 20, 200, 20);
```

Result:<br>
![Picture of the resulting button.](https://i.imgur.com/cL373fs.png)

Note that buttons are always 20 pixels high.

### Adding an icon

Since LibGui 2.2.0, buttons can also have small icons drawn on them.
Currently, icons can be a texture ([`TextureIcon`][TextureIcon]) or an item ([`ItemIcon`][ItemIcon]).

```java
// Paints a sandstone block as the button's icon:
button.setIcon(new ItemIcon(new ItemStack(Items.SANDSTONE)));
```
Result:<br>
![Picture of the resulting button with a sandstone icon.](https://i.imgur.com/YSDeOg3.png)

## Toggle buttons ([`WToggleButton`][WToggleButton])

`WToggleButton` represents a simple button to toggle between two states.  By default it renders as an on/off switch, but you can provide two `Texture`s or `Identifier`s for its active and non-active states respectively.

```java
WToggleButton toggleButton = new WToggleButton(new LiteralText("This is a toggle button."));
toggleButton.setOnToggle(on -> {
    // This code runs on the client when you toggle the button.
    System.out.println("Toggle button toggled to " + (on ? "on" : "off"));
});
```

Result:<br>
![Picture of the resulting toggle button.](https://i.imgur.com/1m2bkMH.png)

Toggle buttons are always 18 pixels by 18 pixels in size.

[WButton]: https://cottonmc.github.io/docs/libgui/io/github/cottonmc/cotton/gui/widget/WButton.html
[TextureIcon]: https://cottonmc.github.io/docs/libgui/io/github/cottonmc/cotton/gui/widget/icon/TextureIcon.html
[ItemIcon]: https://cottonmc.github.io/docs/libgui/io/github/cottonmc/cotton/gui/widget/icon/ItemIcon.html
[WToggleButton]: https://cottonmc.github.io/docs/libgui/io/github/cottonmc/cotton/gui/widget/WToggleButton.html