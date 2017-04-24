# ArrayInit
Use following notation
```
param = "col=10;row=10;text=Hello World!;"
TextWriteAt()
```
instead of
```
param = ""
param["col"](_col_) = 10
param["row"](_row_) = 10
param["text"](_text_) = "Hello World!"
TextWriteAt()
```
for array initialization in order to let code shorter.
## See Also
* [ParamByArray](ParamByArray)
## Other Resources
* [Small Basic: Array Basics](http://social.technet.microsoft.com/wiki/contents/articles/15062.small-basic-array-basics.aspx)
----