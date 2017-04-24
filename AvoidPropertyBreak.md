# AvoidPropertyBreak
Use following workaround to avoid property break issue on browser with Silverlight environment.
```
If silverlight Then ' on browser environment
  Program.Delay(msWait)
EndIf
GraphicsWindow.PenWidth = pw
```
FontName and FontSize are also needed this workaround.
## See Aldo
* [SilverlightFlag](SilverlightFlag)
## Other Resources
* [Small Basic Known Issue: 21694 - Font and Pen Width Change Earlier in Remote](http://social.technet.microsoft.com/wiki/contents/articles/21694.small-basic-known-issue-21694-font-and-pen-width-change-earlier-in-remote.aspx) (TechNet Wiki)
----