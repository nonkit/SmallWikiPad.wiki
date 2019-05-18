[Small Basic Coding Pattern](Small-Basic-Coding-Pattern) > SBO Pattern > SplitArray

# SplitArray

For Small Basic Online v1.0 public preview (SBO 1.0), such as `SBO_SplitParam` is needed after array initialization with **ArrayInit** pattern.
```
param = "col=10;row=10;text=Hello World;"
SBO_SplitParam()
TextWriteAt()
```
Because SBO 1.0 doesn't initialize variable `param` above as an array but a text. 

# See Also
- [ArrayInit](ArrayInit)

# Other Resources
- [SBO_SplitParam](https://gist.github.com/nonkit/abf5b28e0ca38772c9467dff3bb796d3) (GitHub Gist)
