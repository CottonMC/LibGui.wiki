LibGui supports light and dark themes for its widgets. Like in vanilla, the light mode is the default setting, but it can be changed globally as well as in a specific GUI.

## Global setting

Go to LibGui's settings screen where there is a toggle button to change between the light and dark modes.

![LibGui settings, showing the dark mode setting](https://github.com/CottonMC/LibGui/assets/6596629/04766a8e-4cd8-4e95-8d6b-4148a7b08c3a)

## Per-screen

The dark mode setting can be overridden for specific GUIs. To force light mode or dark mode, you can override `isDarkMode` in your `GuiDescription` class:

```java
@Override
public TriState isDarkMode() {
    // TRUE to force dark mode, FALSE to force light mode, DEFAULT to use the global setting
    return TriState.TRUE;
}
```