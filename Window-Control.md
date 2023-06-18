## Examples
![image](https://github.com/NielsToftlund/ToftlundUI/assets/47137207/c674038b-751d-4f17-964e-84d6a2ae5546)
```xml   
<Window xmlns:MyNamespace="clr-namespace:ToftlundUI;assembly=ToftlundUI"/>
<Grid>
	<MyNamespace:WindowControls 
		Background="White"
		OnMouseOverForeground="Red"
		Name="TitleBar"  
		Title="Window Control" 
		Icon="TestIcon.ico" 
		IconOnTaskbar="False" 
		VPNaddress="203.0.113.0" 
		ToggleWindowOnTop="True" 
		RemoveMaximizeRestore="False" 
	/>
		
        <!--Background="White"-->
        <!--OnMouseOverBackground="Green"-->
        <!--OnMouseOverCloseBackground="Green"-->
        <!--Foreground="Blue"-->
        <!--AlertForeground="DeepPink"-->
</Grid>
```


## Properties
| Properties | Description |
|---|---|
| AlertForeground |  |
| Background |  |
| Foreground |  |
| Icon |  |
| IconOnTaskbar |  |
| Name |  |
| OnMouseOverBackground |  |
| OnMouseOverCloseBackground |  |
| OnMouseOverForeground |  |
| RemoveMaximizeRestore |  |
| Title |  |
| ToggleWindowOnTop |  |
| VPNaddress |  |

## Methods
| Methods | Description |
|---|---|
| ConnectionStatus | Gets the stataus of connections (Updates connection icon) returns (NoConnection, Connected, VpnConnection, LostVpnConnection) |
