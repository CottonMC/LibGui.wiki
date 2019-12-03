Sometimes you need a widget that isn't available in out of the box.
You can use custom widget types to create customized versions of stock widgets or create completely new ones.

## Extending `WWidget`
Below is a basic widget class skeleton.

```java
public class WMyWidget extends WWidget {
    @Override
    public boolean canResize() {
        return true; // set to false if you want a static size
    }

    @Environment(EnvType.CLIENT)
    @Override
    public void paintBackground(int x, int y, int mouseX, int mouseY) {
        // This is the most important method of a custom widget, where you decide how it'll look.
    }
}
```

To that skeleton, you can add painting code and input handlers.

## Painting your widget
The main utility class is `ScreenDrawing`, which can be used to draw various shapes and images on the screen.

### Textures
```java
public class WMyWidget extends WWidget {
    private static final Identifier TEXTURE = new Identifier("mymod", "textures/gui/my_widget.png");
    // ...
    @Environment(EnvType.CLIENT)
    @Override
    public void paintBackground(int x, int y, int mouseX, int mouseY) {
        // If you want the whole texture
        ScreenDrawing.texturedRect(x, y, width, height, TEXTURE, 0xFFFFFFFF);

        // or for partial textures:
        ScreenDrawing.texturedRect(x, y, width, height, TEXTURE, u1, v1, u2, v2, 0xFFFFFFFF);
        // u1, v1, u2, v2 are fractions of the texture dimensions, so for example for the top half (u: 0-1, v: 0-0.5):
        ScreenDrawing.texturedRect(x, y, width, height, TEXTURE, 0f, 0f, 1f, 0.5f, 0xFFFFFFFF);

        // the 0xFFFFFFFF is the color in ARGB format, which in this case is white
    }
}
```