The `mapshaper` command line program is an alternative to GIS software for performing common map making tasks like simplifying polygons, editing attribute data, joining external data tables, dissolving, clipping and erasing polygon layers, and more. 

Mapshaper can read and write Shapefile, GeoJSON and [TopoJSON](https://github.com/mbostock/topojson/wiki) files.


### Command line syntax ###

Mapshaper accepts a sequence of processing commands. Each command consists of a command name prefixed with a hyphen and followed by a list of command options. (The initial input command name `-i` is optional.)

Example
```bash
# Read a Shapefile, simplify using Douglas-Peucker, output as GeoJSON
mapshaper -i provinces.shp -simplify dp 20% -o format=geojson out.json
```

Command options can take one of three forms:

  - Values, like `provinces.shp` and `20%` in the above example

  - Flags, like `dp`

  - Name/value pairs, like `format=geojson`

### Working with layers ###

Most of mapshaper's commands apply to layers of data features. A layer is a collection of features with the same geometry type and a consistent set of data properties (or no data properties). Mapshaper supports polygon, polyline and point layers. For all of these types, a single feature may contain one geometric shape, multiple shapes, or no shapes (i.e. null geometry).

The simplest way to use mapshaper is to import a single layer of features, edit it, and save to a file:

```bash
mapshaper counties.shp -filter "$.isNull === false" -o counties_notnull.shp
```

Version 0.2.0 introduced support for multiple layers. The following example shows how to import a layer of province boundaries, create a second layer consisting of just the shared boundaries, simplify the geometry and save both layers as GeoJSON files. In this example, the `-innerlines` command is invoked with two options: `+`, which creates a new layer instead of replacing the target layer, and `name=lines`, which renames the new layer. The output is two files, `out/provinces.json` and `out/lines.json`.
```bash
mapshaper provinces.shp \
  -simplify 20% \
  -innerlines + name=lines \
  -o format=geojson out/
```

When importing TopoJSON files, mapshaper treats each named object as a separate layer. The next example shows how to import a TopoJSON file containing an object named `states`, extract the feature for Hawaii and save it as a GeoJSON file. In this example, invoking `-filter` with `target=states` applies the filter command to the layer named `states`. Invoking `-o` with the option `target=states` tells mapshaper to export just the `states` layer. Without the `target=` option, mapshaper would export all of the layers from the original TopoJSON file as separate GeoJSON files.

```bash
mapshaper usa.topojson \
  -filter "STATE == 'HI'" target=states \
  -o hawaii.json format=geojson target=states
```


### More examples ###

You can perform complex transformations using a sequence of commands.

Example: Generate a tract-level Shapefile of populated areas by aggregating census blocks with non-zero population.
```bash
mapshaper tabblock2010_36_pophu.shp \
  -each "TRACT=BLOCKID10.substr(0,11)" \
  -filter "POP10 > 0" \
  -dissolve TRACT sum-fields=POP10 \
  -o
```

Example: Starting with a county-level Shapefile, generate files for state and national boundaries.
```bash
mapshaper counties.shp \
  -dissolve STATE_FIPS name=states \
  -dissolve + name=usa \
  -o
```
