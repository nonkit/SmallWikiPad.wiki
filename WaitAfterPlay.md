# WaitAfterPlay
Wait after Sound.PlayXXXAndWait() on browser with Silverlight environment.  Because these operations don't wait on browser environment.
```
delay = "first=30;BellRing=1950;Chime=2780;Chimes=810;Click=200;"
Sound.PlayBellRingAndWait()
If silverlight Then
  Program.Delay(delay["first"](_first_) + delay["BellRing"](_BellRing_))
EndIf
```
## See Also
- [SilverlightFlag](SilverlightFlag)
## Other Resources
- [Small Basic Known Issue: 25471 - Sound.PlayXXXAndWait() Does Not Wait in Remote](http://social.technet.microsoft.com/wiki/contents/articles/25471.small-basic-known-issue-25471-sound-playxxxandwait-does-not-wait-in-remote.aspx) (TechNet Wiki)
----