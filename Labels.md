**Labels** are the simplest widget. They display a single line of text.

A label can be made from any `Text` instance, like `TranslatableText` or `LiteralText`.

**Example:**
```java
WLabel label = new WLabel(new TranslatableText("block.minecraft.stone"));
root.add(label, 0, 0, 4, 1);
```

> TODO: Add screenshot

## Aligning labels

The text of a label is on the left side by default. You can use `WLabel.setAlignment()` to change the alignment to `CENTER` or `RIGHT`.

```java
label.setAlignment(Alignment.CENTER);
```

> TODO: Add screenshot

## Colors

The color of a label changes depending on the darkmode setting of LibGui. You can tweak your labels light and dark colors using `WLabel.setColor()` and `WLabel.setDarkmodeColor()`. The darkmode color can be disabled using `WLabel.disableDarkmode()`.

```java
label.setColor(0xFF0000).setDarkmodeColor(0x0000FF);
```

> TODO: Add screenshot