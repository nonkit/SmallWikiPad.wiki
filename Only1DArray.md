# Only1DArray
Use only 1D arrays (not 2D or more).  Because 2D or more arrays don't  work properly in Visual Basic code generated with {"[Graduate](Graduate)"} command.
## Sample Code
{{
shp = shape[i](i)
shp["x"](_x_)(_x_) = shp["x"](_x_)(_x_) + deltaX
shp["y"](_y_)(_y_) = shp["y"](_y_)(_y_) + deltaY
shape[i](i) = shp
}}
instead of
{{
shape[i](i)(i)["x"](_x_)(_x_) = shape[i](i)(i)["x"](_x_)(_x_) + deltaX
shape[i](i)(i)["y"](_y_)(_y_) = shape[i](i)(i)["y"](_y_)(_y_) + deltaY
}}
----