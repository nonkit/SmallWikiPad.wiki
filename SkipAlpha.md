#  SkipAlpha
Use following workaround to skip alpha blending in color on browser with Silverlight environment.  GraphicsWindow.GetColorFromRGB(), GraphicsWindow.GetRandomColor() GraphicsWindow.GetPixel(), GraphicsWindow.BackgroundColor, GraphicsWindow.BrushColor and GrahicsWindow.PenColor have this issue.
```
color = GraphicsWindow.BrushColor
SB_ColorWorkaround()
' then use color as "#rrggbb" format
Sub SB_ColorWorkaround
   ' Small Basic | Color workaround for Silverlight
   ' param color
   ' return color
   If Text.GetLength(color) = 9 Then
     color = "#" + Text.GetSubTextToEnd(color, 4)
   EndIf
EndSub
```
## Other Resources
* [Small Basic Known Issue: 23257 - GraphicsWindow Color Operations And Properties Return Alpha Blending Colors in Remote](http://social.technet.microsoft.com/wiki/contents/articles/23257.small-basic-known-issue-23257-graphicswindow-color-operations-and-properties-return-alpha-blending-colors-in-remote.aspx) (TechNet Wiki)
----