## Examples
```xml   
<Window xmlns:MyNamespace="clr-namespace:ToftlundUI;assembly=ToftlundUI"/>
   <Grid>

<MyNamespace:StatusBar Grid.Row="1" x:Name="ccStatus"  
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
| Minimum| Gets or sets the lowest possible value of the progress. |
| ShowProgressNumber | Gets or sets a value indicating to show the progress in text on the progressbar |
| ShowTimeEstimate | Gets or sets a value indicating to show the time remaining on the progressbar |
| TextOnStatusBar | Gets or sets the text shown inside the progressbar |
| Value | Gets or sets the value of the progress. |

