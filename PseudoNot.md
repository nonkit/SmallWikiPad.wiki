# PseudoNot
Use an array Not instead of operation Not.  Because Small Basic doesn't have the operation Not.
```
Not = "False=True;True=False;"
gameOver = "False"
While Not[gameOver](gameOver)
  PlayGame()
EndWhile
```
This is an exception of [CamelVar](CamelVar).
## See Also
* [ArrayInit](ArrayInit)
* [CamelVar](CamelVar)
## Other Resources
* [Small Basic: Condition](http://social.technet.microsoft.com/wiki/contents/articles/24709.small-basic-condition.aspx) (TechNet Wiki)
----