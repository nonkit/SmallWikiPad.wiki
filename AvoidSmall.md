# AvoidSmall
Use following workaround to avoid drawing rectangle/ellipse smaller issue on browser with Silverlight environment.
```
GraphicsWindow.PenWidth = pw
If silverlight Then ' on browser environment
  GraphicsWindow.DrawRectangle(x - pw / 2, y - pw / 2, width + pw, height + pw)
Else ' on desktop environment
  GraphicsWindow.DrawRectangle(x, y, width, height)
EndIf
```
## See Also
* [SilverlightFlag](SilverlightFlag)
## Other Resources
* [Small Basic Known Issue: 21691 - Rectangle and Ellipse Become Smaller in Remote](http://social.technet.microsoft.com/wiki/contents/articles/21691.small-basic-known-issue-21691-rectangle-and-ellipse-become-smaller-in-remote.aspx) (TechNet Wiki)