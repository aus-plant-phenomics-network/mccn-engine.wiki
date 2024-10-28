## Introduction 

XY or YX ordering is a known problem in GIS - i.e. some CRS use Lat/Long (YX) while others use Long/Lat. The suggested option by [PROJ](https://proj.org/en/9.5/faq.html#why-is-the-axis-ordering-in-proj-not-consistent) is to inspect the WKT info given a CRS. 

## Transformation 

If using `pyproj.Transform`, the ordering of X and Y will be determined authomatically from CRS info, but users can constrain the output to always return xy: 

```
The axis order may be swapped if the source and destination CRS’s are defined as having the first coordinate component point in a northerly direction (See PROJ FAQ on [axis order](https://proj.org/faq.html#why-is-the-axis-ordering-in-proj-not-consistent)). You can check the axis order with the [pyproj.crs.CRS](https://pyproj4.github.io/pyproj/stable/api/crs/crs.html#pyproj.crs.CRS) class. If you prefer to keep your axis order as always x,y, you can use the always_xy option when creating the [pyproj.transformer.Transformer](https://pyproj4.github.io/pyproj/stable/api/transformer.html#pyproj.transformer.Transformer).
```
## Using `odc` package 

