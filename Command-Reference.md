This documentation applies to version 0.2.0-pre of mapshaper's command line tool. Version 0.1.18 docs are [here](https://github.com/mbloch/mapshaper/wiki/Command-Reference). Run `mapshaper -v` to check your version.

### Introduction

You can use the `mapshaper` script to transform one or more Shapefile, GeoJSON or [TopoJSON](https://github.com/mbostock/topojson/wiki) files.

**Example:**  Import states.shp, fix minor topology errors, simplify to 10%, export a GeoJSON file named states.json
```bash
$ mapshaper -i states.shp auto-snap -simplify 10% -o format=geojson
```

**Example:**  Import counties.shp, aggregate counties to states, export a Shapefile named states.shp
```bash
$ mapshaper -i counties.shp -dissolve CTY_FIPS -o states.shp
$ mapshaper -i counties.shp -dissolve CTY_FIPS name=states # same result
```

**Example:**  Get information about a GeoJSON file named usa.json
```bash
$ mapshaper -i usa.json -info
```

You can find more advanced examples [here](#Advanced_examples).

### Usage

```bash
Usage: mapshaper -i input-file(s) [input-options] [command [command-options]] ...
       mapshaper -help|encodings|version
```

Commands consist of a command name preceded by a hyphen and followed by a list of options. Options can take one of three forms:

- Flags (e.g. `-o bbox`),
- Name/value pairs with optional `=` separator (e.g. `-o format=geojson` `-o format geojson`)
- Values (e.g. `-i *.shp` `-simplify 2%` )

### Shared options

These options apply to multiple commands

`name=` Rename the layer (or layers) targeted by a command. Applies to `-dissolve` `-lines` `-innerlines`.

`target=` Specify the layer or layers targeted by a command. Takes the name of a layer, the array index of a layer, or a comma-separated list of layer names or indices. Names may contain the `*` wildcard. Applies to all commands that operate on layers, including `-o`.

`no-replace` `+` Retain the target layer(s) of a command instead of replacing with the output of the command. Use together with the `name=` option to assign a name to the new layer(s). Applies to `-dissolve` `-lines` `-innerlines` `-split`.


### -i (input)

Takes a list of one or more files. Input files can be Shapefile, GeoJSON or TopoJSON.

By default, multiple input files are processed separately, as if running `mapshaper` multiple times with the same set of commands. `merge-files` and `combine-files` change this behavior.

`merge-files` Merge features from multiple input files into as few layers as possible.

`combine-files` Import multiple files to separate layers with shared topology. Useful for generating a single TopoJSON file containing multiple geometry objects.

`auto-snap`     Snap together vertices within a small distance threshold. This option is intended to fix minor coordinate misalignments in adjacent polygons. The snapping distance is 0.0025 of the average segment length.

`snap-interval=`    Specify snapping distance in source units.

`precision=`     Round all coordinates to a specified precision. Useful for reducing the size of GeoJSON files.

**Example:** Round coordinates of an unprojected Shapefile to the nearest 1/100 degree.

```bash
mapshaper -i countries_wgs84.shp precision=0.01
```

**Shapefile input**

`encoding=<name>`	Specify encoding used for reading .dbf files. Defaults to 7-bit ascii. If the `encoding` option is omitted and a .dbf file contains data outside of the ascii range, `mapshaper` prints an error message and halts. Some common encodings include: utf8 (all languages), latin1 (Western European languages), big5 (traditional Chinese), gb2312 (simplified Chinese), shiftjis (Japanese), koi8r (Russian).

Mapshaper converts type PolygonM, PolygonZ, PolylineM and PolylineZ Shapefiles to Polygon and Polyline Shapefiles.

**TopoJSON input**

Each named geometry object of a TopoJSON input file is processed as a separate layer.


### -o (output)

Output data to a file. Takes an optional argument giving the name of a file or directory. Mapshaper appends a suffix to output files if it detects a naming conflict, to avoid overwriting existing files.

If the `-o` command is omitted, mapshaper generates output using default options (unless the `-info` command is used).

`format=shapefile|geojson|topojson` Specify output format. By default, the input format is used.

`cut-table`  Detach attribute data from shapes and save as a JSON file.

`bbox`  Add bbox property to TopoJSON or GeoJSON output.

`bbox-index`  Export a JSON file containing bounding boxes of each output layer.

**TopoJSON output**

`id-field=`  Name of the data field to use for the `id` property of TopoJSON geometry objects. This would generally be used together with the `cut-table` option.

`quantization=`     Specify TopoJSON quantization as the maximum number of differentiable points along either dimension. Equivalent to the `--q1/--post-quantization` option of Mike Bostock's [topojson](https://github.com/mbostock/topojson/wiki/Command-Line-Reference#quantization) program. By default, mapshaper applies quantization equivalent to 0.02 of the average segment length.

`no-quantization`  Export TopoJSON without quantization. Coordinates are encoded at full precision instead of using lossy delta encoding.

`topojson-precision=`	Set TopoJSON quantization as a fraction of the average segment length.

**Example:**   Convert all the Shapefiles in one directory into GeoJSON files in a different directory.

```bash
mapshaper -i shapefiles/*.shp -o geojson/ format=geojson
```

### -simplify

Simplify polyline and polygon layers. Optional argument: percentage of removable points to retain. 

These commands are equivalent: `-simplify 4%` `-simplify p=0.04`

The default simplification method is a modification of Visvalingam simplification: points located at the vertex of more acute angles are preferentially removed, for a smoother appearance.

`dp` `rdp`	Use Douglas-Peucker simplification (a.k.a. Ramer-Douglas-Peucker). Simplified lines remain within a specified distance of original lines. Good for thinning dense vertices but tends to form spikes at high simplification.

`visvalingham`   Use Visvalingam simplification. Polylines are simplified by iteratively removing the point that forms the least-area triangle with two adjacent points.

`pct=` `p=` Proportion of removable points to retain. Accepts values from 0 (maximum simplification) to 1 (no simplification).

`interval=` `i=`	Simplification resolution in linear units. Uses meters when simplifying unprojected datasets in 3D space (see `cartesian` option below), otherwise uses same units as the source data.

`cartesian`  By default, mapshaper simplifies decimal degree coordinates in 3D space. The `cartesian` option treats decimal lat,lng coordinates as planar coordinates.

`keep-shapes`   Prevent polygon features from disappearing at high simplification. For multipart features, mapshaper preserves the part with the largest original bounding box.

`no-repair`	By default, mapshaper rolls back simplification along pairs of intersecting line segments by re-introducing removed points until either the intersection disappears or there are no more points to add. This option disables intersection repair.

**Examples**

Simplify counties.shp using the default algorithm, retaining 10% of removable vertices.

```bash
mapshaper  -i counties.shp -simplify 10% -o
```

Simplify states.shp with Douglas-Peucker using a 100 meter threshold.

```bash
mapshaper -i states.shp -simplify dp interval=100 -o simplified/
```

### -each

Apply a JavaScript expression to each feature in a layer. Data properties are available as local variables. Additional feature-level properties are available as read-only properties of the `$` object.

- `$.area` Area of polygon feature, after any simplification is applied
- `$.originalArea` Area of polygon feature without simplification
- `$.centroidX` X-coord of centroid (uses largest part of multipart features)
- `$.centroidY` Y-coord of centroid
- `$.partCount` 1 for single-part features, >1 for multi-part features, 0 for null features
- `$.id` Numerical id of the feature (0-indexed)
- `$.isNull` True if feature has null geometry
- `$.bounds` Bounding box as array [xmin, ymin, xmax, ymax]
- `$.width` Width of bounding box
- `$.height` Height of bounding box
- `$.properties`  Data properties (also available as local variables) (read/write)

Note: Geometric properties are calculated using planar geometry, except for areas of unprojected polygons, which are calculated using spherical geometry in units of square meters.

**Examples:** 

Create two fields
`mapshaper -i counties.shp -each "STATE_FIPS=COUNTY_FIPS.substr(0, 2), AREA=$.area"`

Delete two fields
`mapshaper -i states.shp -each "delete STATE_NAME, delete GEOID"`

Rename a field
`mapshaper -i states.shp -each "STATE_NAME=NAME, delete NAME"`

Print the value of a field to the console
`mapshaper -i states.shp -each "console.log(NAME)"`

Assign a new data record to each feature
`mapshaper -i states.shp -each "$.properties = {FID: $.id}"`


### -filter <expression>

Apply a boolean JavaScript expression to each feature, removing features that evaluate to false. Uses the same execution environment as `-each`.
  
### -join <file>

Join attribute data from a .dbf file or comma, tab or pipe-delimited text file.

`keys`	 Names of two fields to use as join keys, separated by a comma. The key field from the destination table is followed by the key field from the source table.

`fields`	 Optional comma-separated list of fields to copy from the external table. If `fields` is absent, all fields except the key field are copied.

Mapshaper tries to identify numerical columns in delimited text files and automatically convert the data from strings to numbers. Adding a `:str` suffix to a field name prevents string-to-number conversion. This is useful for FIPS codes, postal codes and such.

**Example:** Copy data from a csv file to the attribute table of a Shapefile by matching values from the *STATE_FIPS* field of the Shapefile and the *FIPS* field of the csv file. (The ':str' suffix prevents FIPS codes from being converted to numbers.)

```bash
mapshaper -i states.shp -join demographics.txt keys=STATE_FIPS,FIPS:str
```

### -dissolve

Aggregate shapes in a polygon layer using a data field, or aggregate all shapes if no field is given.

`sum-fields=`	Fields to sum when dissolving (comma-sep. list).
          
`copy-fields=`	Fields to copy when dissolving (comma-sep. list). Copies values from the first feature in each group of dissolved features.

### -merge-layers

Merge layers with compatible geometry types and attribute fields.

### -fields

Filter and rename data fields. Takes the names of fields to retain in the output table as a comma-separated list. To rename a field from A to B, use the assignment operator: B=A.

**Example:** Retain two fields, rename one from STATE_FIPS to FIPS

`mapshaper -i states.shp -fields FID,FIPS=STATE_FIPS`


### -split

Splits features into multiple layers based on the values in a data field. Split-apart layers are exported as separate files (Shapefile, GeoJSON) or as separate named objects in a single file (TopoJSON), unless `-merge-layers` is used to recombine the layers.

### -split-on-grid

Split features into separate a layer using a grid of cols,rows cells. Useful for dividing a large dataset into smaller files that can be loaded dynamically into an interactive map. Use `-o index` to export a file containing the name and bounding box of the shapes in each file. Empty cells are removed from the output.

### -subdivide

Recursively divide a layer using a boolean JS expression. The expression is first evaluated against all features in the layer. If true, the features are spatially partitioned either vertically or horizontally, according to whether the aggregate bounding box is relatively tall or wide. See example below.

Subdivide expressions can call several functions that operate on a group of features. The `sum()` function takes a feature-level expression as an argument and returns the summed result after applying the expression to each feature in the group. Similar functions include `min()` `max()` `average()` and `median()`.

**Example:**  Aggregate census tracts into groups of less than 1,000,000 population and less than 100 sq km in area.

```bash
mapshaper -subdivide "sum('POPULATION') >= 1000000 && sum('$.area') > 1e8" \
-dissolve sum-fields=POPULATION -o merge-layers tract_groups.shp -i census_tracts.shp
```

### -innerlines

Create a polyline layer consisting of shared boundaries with no attribute data.

**Example:** Extract the boundary between two states.

```bash
mapshaper -i states.shp -filter "STATE=='OR' || STATE=='WA'" -innerlines -o
```

### -lines

Convert polygons to topological boundaries. With no argument, external (unshared) boundaries are attributed as TYPE 0 and internal (shared) boundaries are TYPE 1. Giving a field name adds an intermediate level of hierarchy at TYPE 1, with the lowest-level internal boundaries set to TYPE 2. Giving a comma-sep. list of fields adds additional levels of hierarchy.

Generate a collection of boundary lines classified as TYPE 0, 1 and 2 for national, state and county boundaries.

```bash
mapshaper -i counties.shp -lines STATE_FIPS -o boundaries.shp
```

### -info

Print information about the current state of your dataset. Useful for listing the field names of an attribute table.

### -version

Print mapshaper version.

### -verbose

Print verbose messages, including the time taken by each processing step.


### Advanced examples

You can perform complex transformations using a sequence of commands.

**Example:**  Generate a tract-level Shapefile of populated areas by aggregating census blocks with non-zero population.

```bash
mapshaper -i tabblock2010_36_pophu.shp \
  -each "TRACT=BLOCKID10.substr(0,11)" \
  -filter "POP10 > 0" \
  -dissolve TRACT sum-fields=POP10 -o
```

**Example:**  From a county-level Shapefile, generate a TopoJSON file containing county, state and national boundaries.

```bash
mapshaper -i counties.shp \
  -dissolve STATE_FIPS + name=states \
  -join state-data.csv STATE_FIPS,FIPS:str \
  -dissolve target=states + name=usa \
  -o format=topojson usa.json
```