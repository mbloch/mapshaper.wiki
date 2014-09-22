This documentation applies to version 0.2.6 of mapshaper's command line tool. Version 0.1.18 docs are [here](https://github.com/mbloch/mapshaper/wiki/v0.1-Command-Reference). Run `mapshaper -v` to check your version.

## Introduction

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

- Flags, shown below like this: `bbox` and used like this: `-o bbox`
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


## Command Reference

##### Common options

These options are used by multiple commands

`name=` Rename the layer (or layers) targeted by a command.

`target=` Specify the layer or layers targeted by a command. Takes the name of a layer, the array index of a layer, or a comma-separated list of layer names or indices. Names may contain the `*` wildcard.

`no-replace` `+` Retain the target layer(s) of a command instead of replacing with the output of the command. Use together with the `name=` option to assign a name to the new layer(s).


### -i (input)

Input one or more Shapefiles, GeoJSON files or TopoJSON files.

The `-i` command is assumed if `$ mapshaper` is followed by an input filename.

By default, multiple input files are processed separately, as if running mapshaper multiple times with the same set of commands. `merge-files` and `combine-files` change this behavior.

Each named geometry object of a TopoJSON input file is imported as a separate layer.

```bash
mapshaper combine-files shapefiles/*.shp -o map.json format=topojson
```
Mapshaper does not fully support M and Z type Shapefiles. The M and Z data is lost when these files are imported. 

**Options**

`<files>|-` File or files to input (space-separated list). Use `-` to import TopoJSON or GeoJSON from `/dev/stdin`.

`merge-files` Merge features from multiple input files into as few layers as possible.

`combine-files` Import multiple files to separate layers with shared topology. Useful for generating a single TopoJSON file containing multiple geometry objects.

`auto-snap`     Snap together vertices within a small distance threshold. This option is intended to fix minor coordinate misalignments in adjacent polygons. The snapping distance is 0.0025 of the average segment length.

`snap-interval=`    Specify snapping distance in source units.

`precision=`     (Deprecated) Round all coordinates to a specified precision, e.g. `0.001`. It is recommended to set coordinate precision on export, using `-o precision=`.

`no-topology`  Skip topology identification to speed up processing of large files. For use with commands like `-filter` that don't require topology.

`encoding=`	Specify encoding used for reading .dbf files. Defaults to 7-bit ascii. If the `encoding=` option is omitted and a .dbf file contains data outside of the ascii range, mapshaper prints an error message and halts. Some common encodings include: utf8 (all languages), latin1 (Western European languages), big5 (traditional Chinese), gb2312 (simplified Chinese), shiftjis (Japanese), koi8r (Russian).

`id-field=` Import Topo/GeoJSON "id" values to this data field.

**Example** 

```bash
# Input a Shapefile with text data in the latin1 encoding and round the coordinates for GeoJSON output.
mapshaper countries_wgs84.shp encoding=latin1 precision=0.01 -o format=geojson
```

### -o (output)

Save edited content to a file or files. By default, Mapshaper appends a suffix to output files if it detects a naming conflict, to avoid overwriting existing files.

If the `-o` command is omitted, mapshaper generates output using default options, except when the `-info` command is used.

**Options**

`<file>|<directory>|-`  Name of output file or directory. Use `-` to export TopoJSON or GeoJSON to `/dev/stdout`.

`format=shapefile|geojson|topojson` Specify output format. If the `format=` option is missing, Mapshaper tries to infer the format from the output filename. If no filename is given, Mapshaper uses the input format.

`force`  Let output files overwrite existing files if there is a name conflict, instead of renaming.

`cut-table`  Detach attribute data from shapes and save as a JSON file.

`drop-table`  Remove attribute data from output.

`id-field=`  Specify a data field to use as the "id" property of GeoJSON features and TopoJSON geometries.

`bbox`  Add bbox property to TopoJSON or GeoJSON output.

`bbox-index`  Export a JSON file containing bounding boxes of each output layer.

`precision=`     Round all coordinates to a specified precision, e.g. `0.001`. Useful for reducing the size of GeoJSON files.

`quantization=`     Specify TopoJSON quantization as the maximum number of differentiable points along either dimension. Equivalent to the `--q1/--post-quantization` option of Mike Bostock's [topojson](https://github.com/mbostock/topojson/wiki/Command-Line-Reference#quantization) program. By default, mapshaper applies quantization equivalent to 0.02 of the average segment length.

`no-quantization`  Export TopoJSON without quantization. Coordinates are encoded at full precision instead of using lossy delta encoding.

`topojson-precision=`	Set TopoJSON quantization as a fraction of the average segment length.

Other options `target=`

**Example:**   Convert all the Shapefiles in one directory into GeoJSON files in a different directory.

```bash
mapshaper shapefiles/*.shp -o output/ format=geojson
```

### -simplify

Mapshaper supports Douglas-Peucker simplification and two kinds of Visvalingam simplification.

Douglas-Peucker (a.k.a. Ramer-Douglas-Peucker) produces simplified lines that remain within a specified distance of the original line. It is effective for thinning dense vertices but tends to form spikes at high simplification.

Visvalingam simplification iteratively removes the least important point from a polyline. The importance of points is measured using a metric based on the geometry of the triangle formed by each non-endpoint vertex and the two neighboring vertices. The `-visvalingam` option uses the "effective area" metric--points forming smaller-area triangles are removed first.

Mapshaper's default simplification method uses Visvalingam simplification but modifies the area metric by underweighting the effective area of points at the vertex of more acute angles, resulting in a smoother appearance.

When working with multiple polygon and polyline layers, the `-simplify` command is applied to all of the layers.

**Options**

`<percentage>` Percentage of removable points to retain. Accepts values in the range `0%-100%` or `0-1`.

`dp` `rdp`	Use Douglas-Peucker simplification.

`visvalingam`   Use Visvalingam simplification with the "effective area" metric.

`interval=`	 Specify simplification resolution in linear units as an alternative to the `<percentage>` option. Uses meters when simplifying unprojected datasets in 3D space (see `cartesian` option below), otherwise uses the same units as the source data.

`cartesian`  By default, mapshaper simplifies decimal degree coordinates in 3D space. The `cartesian` option treats decimal lat,lng coordinates as planar coordinates.

`keep-shapes`   Prevent polygon features from disappearing at high simplification. For multipart features, mapshaper preserves the part with the largest original bounding box.

`no-repair`	By default, mapshaper rolls back simplification along pairs of intersecting line segments by re-introducing removed points until either the intersection disappears or there are no more points to add. This option disables intersection repair.

**Examples**
```bash
# Simplify counties.shp using the default algorithm, retaining 10% of removable vertices.
mapshaper counties.shp -simplify 10% -o

# Use Douglas-Peucker simplification with a 100 meter threshold.
mapshaper states.shp -simplify dp interval=100 -o simplified/
```

### -each

Apply a JavaScript expression to each feature in a layer. Data properties are available as local variables. Additional feature-level properties are available as read-only properties of the `$` object.

Options:`<expression>` `target=`

**Properties of `$`**

All layer types
- `$.id` Numerical id of the feature (0-based)
- `$.properties`  Data properties (also available as local variables) (read/write)

Point layers
- `$.coordinates` An array of [x, y] coordinates with one or more members, or null (read/write)

Polygon layers
- `$.area` Area of polygon feature, after any simplification is applied
- `$.originalArea` Area of polygon feature without simplification
- `$.centroidX` X-coord of centroid (uses largest part of multipart features)
- `$.centroidY` Y-coord of centroid

Polygon and polyline layers
- `$.partCount` 1 for single-part features, >1 for multi-part features, 0 for null features
- `$.isNull` True if feature has null geometry
- `$.bounds` Bounding box as array [xmin, ymin, xmax, ymax]
- `$.width` Width of bounding box
- `$.height` Height of bounding box

Note: Geometric properties are calculated using planar geometry, except for the area of unprojected polygons, which is calculated using spherical geometry in units of square meters.

**Examples**

```bash
# Create two fields
mapshaper counties.shp -each "STATE_FIPS=COUNTY_FIPS.substr(0, 2), AREA=$.area"

# Delete two fields
mapshaper states.shp -each "delete STATE_NAME, delete GEOID"

# Rename a field
mapshaper states.shp -each "STATE_NAME=NAME, delete NAME"

# Print the value of a field to the console
mapshaper states.shp -each "console.log(NAME)"

# Assign a new data record to each feature
mapshaper states.shp -each "$.properties = {FID: $.id}"
```

### -filter

Apply a boolean JavaScript expression to each feature, removing features that evaluate to false. Uses the same execution environment as [`-each`](#-each).

Options: `<expression>` `target=`

  
### -join

Join attribute data from a .dbf file or comma, tab or pipe-delimited text file.

Mapshaper tries to identify numerical columns in delimited text files and automatically convert the data from strings to numbers. Adding a `:str` suffix to a field name prevents string-to-number conversion. This is useful for FIPS codes, postal codes and such.

`<file>`  File containing data records.

`keys=`	 Names of two fields to use as join keys, separated by a comma. The key field from the destination table is followed by the key field from the source table.

`fields=`	 Optional comma-separated list of fields to copy from the external table. If `fields=` option is absent, all fields except the key field are copied.

`where=`  Use a JS expression to filter records from the source table.

Other options: `encoding=` `target=`

**Example**

Copy data from a csv file to the attribute table of a Shapefile by matching values from the *STATE_FIPS* field of the Shapefile and the *FIPS* field of the csv file. (The ':str' suffix prevents FIPS codes from being converted to numbers.)

```bash
mapshaper states.shp -join demographics.txt keys=STATE_FIPS,FIPS:str
```

### -dissolve

Aggregate shapes in a polygon layer using a data field, or aggregate all shapes if no field is given.

`<field>`  Name of a data field to dissolve on.

`sum-fields=`	Fields to sum when dissolving (comma-sep. list).
          
`copy-fields=`	Fields to copy when dissolving (comma-sep. list). Copies values from the first feature in each group of dissolved features.

Other options: `name=` `+` `target=`

```bash
# Example: Aggregate county polygons to states.
mapshaper counties.shp -dissolve STATE -o states.shp
```

### -clip

(Experimental) Use the polygons in the clip layer to clip polygons in the target layer(s). Takes the filename or layer id of the clip polygons.

`<file|layer>` File or layer containing clip polygons

Other options: [`name` `+` `target` ](#common-options)

```bash
# Example: Clip a polygon layer using another polygon layer.
mapshaper usa_counties.shp -clip land-area.shp -o
```

### -erase

(Experimental) Use the polygons in the erase layer to erase polygons in the target layer(s). Takes the filename or layer id of the erase polygons.

`<file|layer>` File or layer containing erase polygons

Other options: [`name` `+` `target` ](#common-options)

```bash
# Example: Erase a polygon layer using another polygon layer.
mapshaper usa_counties.shp -erase lakes.shp -o
```

### -explode

Divide each multi-part feature into several single-part features.

Options: `target=`

### -merge-layers

Merge layers with compatible geometry types and attribute fields.

Options: `name=` `target=`

### -filter-fields

Filter and rename data fields. Takes the names of fields to retain in the output table as a comma-separated list. To rename a field from A to B, use the assignment operator: B=A.

Options: `<field(s)>` `target=`

```bash
# Example: Retain two fields, rename one from STATE_FIPS to FIPS
mapshaper states.shp -filter-fields FID,FIPS=STATE_FIPS
```

### -innerlines

Create a polyline layer consisting of shared boundaries with no attribute data.

Options: `name=` `+` `target=`

```bash
# Example: Extract the boundary between two states.
mapshaper states.shp -filter "STATE=='OR' || STATE=='WA'" -innerlines -o
```

### -lines

Convert polygons to topological boundaries. With no argument, external (unshared) boundaries are attributed as TYPE 0 and internal (shared) boundaries are TYPE 1. Giving a field name adds an intermediate level of hierarchy at TYPE 1, with the lowest-level internal boundaries set to TYPE 2. Giving a comma-sep. list of fields adds additional levels of hierarchy.

`<field(s)>` (Optional) comma-separeated list of attribute fields.

Other options: `name=` `+` `target=`

```bash
# Example: Classify national, state and county boundaries.
mapshaper counties.shp -lines STATE_FIPS -o boundaries.shp
```

### -split

Splits features into multiple layers based on the values in a data field. Split-apart layers are exported as separate files (Shapefile, GeoJSON) or as separate named objects in a single file (TopoJSON), unless `-merge-layers` is used to recombine the layers.

`<field>`  Name of an attribute field

Other options: `+` `target=`

### -split-on-grid

Split features into separate a layer using a grid of cols,rows cells. Useful for dividing a large dataset into smaller files that can be loaded dynamically into an interactive map. Use `-o bbox-index` to export a file containing the name and bounding box of the shapes in each file. Empty cells are removed from the output.

`<cols,rows>`  Size of the grid, e.g. `-split-on-grid 12,10`

Other options: `target=` 

### -subdivide

Recursively divide a layer using a boolean JS expression. The expression is first evaluated against all features in the layer. If true, the features are spatially partitioned either vertically or horizontally, according to whether the aggregate bounding box is relatively tall or wide. See example below.

Subdivide expressions can call several functions that operate on a group of features. The `sum()` function takes a feature-level expression as an argument and returns the summed result after applying the expression to each feature in the group. Similar functions include `min()` `max()` `average()` and `median()`.

Options: `<expression>` `target=`

**Example:**
```bash
# Aggregate census tracts into groups of less than 1,000,000 population and less than 100 sq km in area.
mapshaper -subdivide "sum('POPULATION') >= 1000000 && sum('$.area') > 1e8" \
-dissolve sum-fields=POPULATION -o merge-layers tract_groups.shp -i census_tracts.shp
```

### -info

Print information about the current state of your dataset. Useful for listing the field names of an attribute table.

```bash
# Example: Get information about an unknown GeoJSON or TopoJSON dataset
mapshaper mystery_file.json -info
```

### -version

Print mapshaper version.

### -verbose

Print verbose messages, including the time taken by each processing step.

### -h (help)

Print usage tips and a list of commands.

`<command>` Show options for a single command, e.g. `mapshaper -h join`.
