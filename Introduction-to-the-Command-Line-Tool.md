The `mapshaper` command line program is an alternative to GIS software for performing common map making tasks like simplifying polygons, editing attribute data, joining external data tables, dissolving, clipping and erasing polygon layers, and more. 

Mapshaper can read and write Shapefile, GeoJSON and [TopoJSON](https://github.com/mbostock/topojson/wiki) files.


**Command line syntax**

```
mapshaper [-i] input-file(s) [input-options] [-command [command-options]] ...
mapshaper -h [command]
mapshaper -encodings|version
```

Starting with version 0.2.0, mapshaper accepts a sequence of processing commands. Each command consists of a command name preceded by `-` and followed by a list of options. The initial input command `-i` can be omitted.

Options can take one of three forms:

- Flags, shown in the [command reference](https://github.com/mbloch/mapshaper/wiki/Command-Reference) like this: `bbox` and used like this: `-o bbox`
- Name/value pairs with `=` separator, shown like this: `format=` and used like this: `-o format=geojson`
- Values, shown like this: `<percentage>` and used like this: `-simplify 10%`

**Working with layers**

Most of mapshaper's commands apply to layers of data features. A layer is a collection of features with the same geometry type and a consistent set of data properties (or no data properties). Mapshaper supports polygon, polyline and point layers. For all of these types, a single feature may contain one geometric shape, multiple shapes, or no shapes (i.e. null geometry).

The simplest way to use mapshaper is to edit a single layer of features. For example, you can simplify a polygon dataset like this:

```bash
mapshaper counties.shp -simplify 20% -o counties2.shp
```

Version 0.2 adds support for working with multiple layers. The following example shows how to import a layer of province boundaries, create a second layer consisting of just the shared boundaries, simplify the geometry and save both layers as GeoJSON files. In this example, the `-innerlines` command is invoked with two options: `+`, which creates a new layer instead of replacing the target layer, and `name=lines`, which renames the new layer. The output is two files, `out/provinces.json` and `out/lines.json`.
```bash
mapshaper provinces.shp -simplify 20% -innerlines + name=lines -o format=geojson out/
```

When importing TopoJSON files, mapshaper treats each named object as a separate layer. The next example shows how to import a TopoJSON file containing an object named `states`, extract the feature for Hawaii and save it as a GeoJSON file. In this example, invoking `-filter` with `target=states` applies the filter command to the layer named `states`. Invoking `-o` with the option `target=states` tells mapshaper to export just the `states` layer. Without the `target=` option, mapshaper would export all of the layers from the original TopoJSON file as separate GeoJSON files.

```bash
mapshaper usa.topojson -filter "STATE == 'HI'" target=states -o hawaii.json format=geojson target=states
```

**More examples**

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
