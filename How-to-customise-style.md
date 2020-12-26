Markdown.Avalonia enable apply style to elements rendered in markdown.
You can set style to ``MarkdownScrollViewer.Styles`` to change it.

## Sample
``` xml
<!--
    xmlns:md="clr-namespace:Markdown.Avalonia;assembly=Markdown.Avalonia"
    xmlns:ctxt="clr-namespace:ColorTextBlock.Avalonia;assembly=ColorTextBlock.Avalonia"
-->

<md:MarkdownScrollViewer>
    <md:MarkdownScrollViewer.Styles>
        <Style Selector="ctxt|CTextBlock.Heading1">
            <Setter Property="Foreground" Value="AliceBlue"/>
            <Setter Property="Background" Value="DarkBlue"/>
        </Style>

        <Style Selector=".Blockquote ctxt|CTextBlock.Heading1">
            <Setter Property="FontSize" Value="13"/>
        </Style>
    </md:MarkdownScrollViewer.Styles>

    # Heading1

    ## Heading2

    The quick brown fox jumps over the lazy dog.

    > #blockquote
    > p>. and enhance syntax
</md:MarkdownScrollViewer>
```

## Pages by elements

* [Blockquote](How-to-customise-style-Blockquote)
* [Code](How-to-customise-style-Code)
* [Header](How-to-customise-style-Headers)
* [Horizontal Rules](How-to-customise-style-HorizontalRules)
* [Hyperlink](How-to-customise-style-Hyperlink)
* [Image](How-to-customise-style-Image)
* [List](How-to-customise-style-List)
* Note
* [Table](How-to-customise-style-Table)

## Simple way to check style

If you use visualstudio, [AvaloniaforVisualStudio](https://marketplace.visualstudio.com/items?itemName=AvaloniaTeam.AvaloniaforVisualStudio) show you effect of style.

![vs](img/ViewOnVisualStudio.png)