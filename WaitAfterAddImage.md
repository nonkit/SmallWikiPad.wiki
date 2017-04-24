# WaitAfterAddImage
Wait after Shapes.AddImage() to avoid zoom/rotate center issue on browser with Silverlight environment.
```
img = Shapes.AddImage(imageName)
If silverlight Then
  Program.Delay(msWait)
EndIf
Shapes.Zoom(img, scale, scale)
Shapes.Move(img, x, y)
```
## See Also
* [SilverlightFlag](SilverlightFlag)
## Other Resources
* [Small Basic Known Issue: 24270 - Shape Image is Not Zoomed Nor Rotated from Center in Remote](http://social.technet.microsoft.com/wiki/contents/articles/24270.small-basic-known-issue-24270-shape-image-is-not-zoomed-nor-rotated-from-center-in-remote.aspx) (TechNet Wiki)
----