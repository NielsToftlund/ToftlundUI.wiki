## Examples
![image](https://github.com/NielsToftlund/ToftlundUI/assets/47137207/1bf436c2-db2d-45a3-b944-ace9ae383af7)
```xml   
<Window xmlns:MyNamespace="clr-namespace:ToftlundUI;assembly=ToftlundUI"/>
<Grid>
	<MyNamespace:IPv4Address
		Name="Ip4adresse"
		BorderBrush="Black" 
		BorderThickness="1" 
		CornerRadius="4" 
		IPaddress="127.1.1.1" 
	/>
</Grid>
```

## Properties

| Properties | Description |
|---|---|
| BorderBrush | Gets or sets the Brush that draws the outer border color. |
| BorderThickness| Gets or sets the relative Thickness of a Border. |
| CornerRadius| Gets or sets a value that represents the degree to which the corners of a Border are rounded. |
| IPaddress | Gets or sets the IP 4 Address |
| Name | Gets or sets the identifying name of the element. The name provides a reference so that code-behind, such as event handler code, can refer to a markup element after it is constructed during processing by a XAML processor. |

