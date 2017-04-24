# SilverlightFlag
Use flag **silverlight** to distinguish whether on browser with Silverlight or desktop environment.
```
Sub SB_Workaround
  ' Small Basic | Workaround for Silverlight
  ' returns silverlight - "True" if in remote
  color = GraphicsWindow.GetPixel(0, 0)
  If Text.GetLength(color) > 7 Then
    silverlight = "True"
    msWait = 300
  Else
    silverlight = "False"
  EndIf
EndSub
```
## See Also
* [AvoidSmall](AvoidSmall)
* [AvoidPropertyBreak](AvoidPropertyBreak)
----