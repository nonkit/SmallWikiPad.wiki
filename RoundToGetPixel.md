# RoundToGetPixel
Use following workaround to avoid GetPixel issue on browser with Silverlight environment.
```
x = GraphicsWindow.MouseX
y = GraphicsWIndow.MouseY
If silverlight Then
  x = Math.Round(x)
  y = Math.Round(y)
EndIf
color = GraphicsWindow.GetPixel(x, y)
SB_ColorWorkaround()
```
## See Also
* [SilverlightFlag](SilverlightFlag)
* [SkipAlpha](SkipAlpha)
## Other Resources
* [Small Basic Known Issue: 26992 - GraphicsWindow.GetPixel(X, Y) Doesn’t Work Properly If X Or Y Has after the Decimal Point in Remote](http://social.technet.microsoft.com/wiki/contents/articles/26992.small-basic-known-issue-26992-graphicswindow-getpixel-x-y-doesnt-work-properly-if-x-or-y-has-after-the-decimal-point-in-remote.aspx) (TechNet Wiki)