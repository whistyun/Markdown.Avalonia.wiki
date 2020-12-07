## Abstract

Horizontal Rules is rendered used by `Markdown.Avalonia.Controls.Rule`.

## Example

### style 
```xml
<!--
    xmlns:mdctl="clr-namespace:Markdown.Avalonia.Controls;assembly=Markdown.Avalonia"
-->
<Style Selector="mdctl|Rule.Single">
    <Setter Property="Foreground" Value="Red"/>
</Style>

<Style Selector="mdctl|Rule.TwoLines">
    <Setter Property="SingleLineWidth" Value="2"/>
    <Setter Property="Foreground" Value="Green"/>
</Style>

<Style Selector="mdctl|Rule.Bold">
    <Setter Property="BoldLineWidth" Value="12"/>
    <Setter Property="Foreground" Value="Blue"/>
</Style>

<Style Selector="mdctl|Rule.BoldWithSingle">
    <Setter Property="SingleLineWidth" Value="2"/>
    <Setter Property="LineMargin" Value="6"/>
    <Setter Property="BoldLineWidth" Value="4"/>
</Style>
```

### markdown

```md
single line
 ---
two lines
 ===
bold line
***
bold with single
___

```

### view

![view](img/RulesView.png)

## Support Styles

* BoldLineWidth
* Foreground
* LineMargin
* Margin
* SingleLineWidth
