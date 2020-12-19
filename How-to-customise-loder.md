## Abstract

`Markdown.Avalonia.Markdown` class has `BitmapLoader` property and `HyperlinkCommand` property.

`BitmapLoader` property is `Markdown.Avalonia.Utils.IBitmapLoader` type allow customise how to load bitmap.

`HyperlinkCommand` property is `ICommand` type  allow customise action when user click hyperlink.

## Sample

**Xaml**  
```xml
<!-- xmlns:md="clr-namespace:Markdown.Avalonia;assembly=Markdown.Avalonia" -->

<Window.Resources>
    <local:MyBitmapLoader x:Key="myImageLoader"/>
    <local:MyLinkCommand x:Key="myLinkCommand"/>
</Window.Resources>

...

<md:MarkdownScrollViewer>
    <md:MarkdownScrollViewer.Engine>
        <md:Markdown
            BitmapLoader="{StaticResource myImageLoader}"
	        HyperlinkCommand="{StaticResource myLinkCommand}"
            />
    </md:MarkdownScrollViewer.Engine>
</md:MarkdownScrollViewer>
```

**MyBitmapLoader.cs**  
```cs
// using Markdown.Avalonia.Utils;

public class MyBitmapLoader : IBitmapLoader
{
    // local file root path, the default is current directory.
	public string AssetPathRoot { set; private get; }

    // The url of the image described in markdown is passed to urlTxt as it is.
    // relative path remains relative path, absolute path remain absolute path.
	public Bitmap Get(string urlTxt)
	{
		// load any image.
		// If you return null, Markdown.Avalonia considers it a load failure
		// and displays an alternative error image.
		return null;
	}
}
```

**MyLinkCommand.cs**  
```cs
public class MyLinkCommand : ICommand
{
	public event EventHandler CanExecuteChanged;

	public bool CanExecute(object parameter) => true;

    // parameter is only string.
    // The url described in markdown is passed to parameter as it is.
    // relative path remains relative path, absolute path remain absolute path.
	public void Execute(object parameter)
	{
		var urlTxt = (string)parameter;

		Markdown.Avalonia.Utils.DefaultHyperlinkCommand.GoTo("http://example.com");
	}
}
```