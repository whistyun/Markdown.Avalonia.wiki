## Abstract

Blockquote are created as Border which has 'Blockquote' class.

![](img/blockquotee-structure.png)

## Example

### Style 
```xml
<!--
    xmlns:ctxt="clr-namespace:ColorTextBlock.Avalonia;assembly=ColorTextBlock.Avalonia"
-->

<Style Selector="Border.Blockquote">
    <Setter Property="BorderBrush" Value="Red" />
    <Setter Property="Background" Value="Pink" />
    <Setter Property="BorderThickness" Value="4,12,8,16"/>
    <Setter Property="CornerRadius" Value="20"/>
</Style>

```

### Markdown

```md
> ## heading in blockquote
> some tex in blockquote
> * listitem1
> * listitem2
```

### View

![view](img/BlockquoteView.png)
