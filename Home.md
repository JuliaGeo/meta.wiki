JuliaGeo is an organization that contains a number of related Julia projects for manipulating, querying, and processing geospatial geometry data.

# Existing Libraries:

## Wrappers for C Libraries:
- [LibGEOS.jl](https://github.com/JuliaGeo/LibGEOS.jl) ([might be renamed to GEOS.jl](https://github.com/JuliaGeo/LibGEOS.jl/issues/10)) is a wrapper to GEOS for performing geospatial operations on vector geometries
- [Proj4.jl](https://github.com/FugroRoames/Proj4.jl) is a wrapper to PROJ.4 for performing cartographic projections (currently under the ownership of [FugroRoames](https://github.com/FugroRoames/))
- [RasterIO.jl](https://github.com/wkearn/RasterIO.jl) is a wrapper to GDAL for reading and writing geospatial raster datasets (currently owned by [Will](https://github.com/wkearn))
- OGR.jl (currently up-for-grabs from [OGR_Wrapper](https://github.com/meggart/OGR_Wrapper)) is a wrapper to GDAL/OGR for reading and writing vector datasets (auto-generated wrapper using Clang by [Fabian](https://github.com/meggart/))

## Native Julia libraries
- [Geodesy.jl is a julia package for working with points defined in different coordinate systems, with support for LLA/ENU/ECEF currently.
- Shapefile.jl is a julia package that parses in ESRI Shapefiles.
- GeoJSON.jl is a julia package that provides utilities for encoding and decoding GeoJSON formatted data

## Related Projects:
- NetCDF.jl
- GMT.jl
- OpenStreetMap.jl

# How to get Involved
Here's a set of guidelines if you

1. want to develop your own package (and make it more widely known)
2. want to register your package under the JuliaGeo organization
3. are interested in helping out, but don't know where to begin
4. have questions for how a given package should work
5. would like to join the JuliaGeo organization
6. have an event/initiative/etc you'd like to share/announce