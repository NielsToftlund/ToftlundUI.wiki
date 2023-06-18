## Examples
![image](https://github.com/NielsToftlund/ToftlundUI/assets/47137207/91f32707-d5a9-4667-86bd-4c23caf56636)
```xml   
<Window xmlns:MyNamespace="clr-namespace:ToftlundUI;assembly=ToftlundUI"/>
<Grid>
	<MyNamespace:StatusBar
		Name="ccStatus"
		Maximum="100" 
		Value="46" 
		Minimum="0" 
		TextOnStatusBar="Text on the progressbar" 
		Foreground="#9C27B0" 
		ShowTimeEstimate="True"
		ShowProgressNumber ="True"
	/>
</Grid>
```


## Properties

| Properties | Description |
|---|---|
| Foreground | Gets or sets a brush of the progressbar |
| Maximum | Gets or sets the highest possible value of the progress. |
| Minimum | Gets or sets the lowest possible value of the progress. |
| Name | Gets or sets the identifying name of the element. The name provides a reference so that code-behind, such as event handler code, can refer to a markup element after it is constructed during processing by a XAML processor. |
| ShowProgressNumber | Gets or sets a value indicating to show the progress in text on the progressbar |
| ShowTimeEstimate | Gets or sets a value indicating to show the time remaining on the progressbar |
| TextOnStatusBar | Gets or sets the text shown inside the progressbar |
| Value | Gets or sets the value of the progress. |

