# AvoidTurtleInHandler
Use
```
Turtle.Show()
GraphicsWindow.KeyDown = OnKeyDown
While "True"
  If keyDown Then
    If key = "R" Then
      Turtle.TurnRight()
    EndIf
    keyDown = "False"
  Else
    Program.Delay(200)  ' for reducing server load
  EndIf
EndWhile
Sub OnKeyDown
  key = GraphicsWindow.LastKey
  keyDown = "True"
EndSub
```
instead of
```
Turtle.Show()
GraphicsWindow.KeyDown = OnKeyDown
Sub OnKeyDown
  If GraphicsWindow.LastKey = "R" Then
    Turtle.TurnRight()
  EndIf
EndSub
```
## Other Resources
- [Small Basic Known Issue: 25669 - Turtle Operations in Event Handlers Cause Browser Hang Up in Remote](http://social.technet.microsoft.com/wiki/contents/articles/25669.small-basic-known-issue-25669-turtle-operations-in-event-handlers-cause-browser-hang-up-in-remote.aspx) (TechNet Wiki)
----