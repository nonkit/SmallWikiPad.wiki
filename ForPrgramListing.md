# ForProgramListing
Define LT and AMP to avoid breaking program list around HTML tags and character references for Program Listing server.
```
CRLF = Text.GetCharacter(13) + Text.GetCharacter(10)
LT = "<"
AMP = "&"
buf = LT + "html>" + CRLF
buf = buf + LT + "body>" + CRLF
```
```
buf = buf + LT + "p>Copyright " + AMP + "copy; 2016 Nonki." + LT + "/p>" + CRLF  
```
## See Also
* [UpperConst](UpperConst)
----