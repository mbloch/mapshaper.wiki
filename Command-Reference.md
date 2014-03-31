
This documentation applies to version 0.1.18 of mapshaper's command line tool. Run `mapshaper -v` to check your version.

### Usage

```bash
mapshaper [options] [file ...]
```

Input files can be Shapefile, GeoJSON or [TopoJSON](https://github.com/mbostock/topojson/wiki) files.

By default, multiple input files are processed separately, as if running `mapshaper` multiple times with the same set of options. `--merge-files` and `--combine-files` change this behavior ([see below](Command-Reference#merging)).

### Output

`-o` Specify name of output file or directory. Mapshaper appends a suffix to output files if it detects a naming conflict, to avoid overwriting existing files.

`-f` `--format` Specify output format (shapefile, geojson or topojson).

`--cut-table`  Detach attribute data from shapes and save as a JSON file.

**Example:**   Convert all the Shapefiles in one directory into GeoJSON files in a different directory.

```bash
mapshaper shapefiles/*.shp -o geojson/ -f geojson
```

### Information

`-v` Print mapshaper version.

`--verbose` Print verbose messages, including the time taken by each processing step.

`--info` Print information instead of exporting files. Information is gathered after any processing commands are applied to the input file or files.

**Example**

Output from `mapshaper --info countyp010.shp`

```
Input: countyp010.shp (shapefile)
Bounds: -179.1473399999999, 17.67439566600018, 179.7784800000003, 71.38921046500008
Topological arcs: 12,966
Line intersections: 0
Geometry: polygon
Records: 3,641 (with null geometry: 0)
Data table:
  Field       First value
  AREA         0.00239414645731
  COUNTY      'Jefferson Parish'
  FIPS        '22051'
  STATE       'LA'
  STATE_FIPS  '22'

```


### Shapefiles

`--encoding`	Text encoding used for reading and writing .dbf files. Defaults to 7-bit ascii. If the `--encoding` option is omitted and a .dbf file contains data outside of the ascii range, `mapshaper` prints an error message and halts. Some common encodings include: utf8 (all languages), iso88591/latin1 (Western European languages), big5 (traditional Chinese), gb2312 (simplified Chinese), shiftjis (Japanese), koi8r (Russian).

`--encodings`	Print all the text encodings that mapshaper supports.

**Note:** Mapshaper converts type PolygonM, PolygonZ, PolylineM and PolylineZ Shapefiles to Polygon and Polyline Shapefiles.

### TopoJSON files

`--id-field`  Name of the data field to use for the `id` property of TopoJSON geometry objects. This would generally be used together with the `--cut-table` option.

`--quantization`     Specify TopoJSON quantization as the maximum number of differentiable points along either dimension. Equivalent to the `--q1/--post-quantization` option of Mike Bostock's [topojson](https://github.com/mbostock/topojson/wiki/Command-Line-Reference#quantization) program.

`--no-quantization`  Export TopoJSON without quantization. Coordinates are encoded at full precision instead of using lossy delta encoding.

`--topojson-precision`	Set TopoJSON rounding precision as a fraction of the average segment length. This overrides the default encoding precision of 0.02 of avg. segment length.

**Note:** Each named geometry object of a TopoJSON input file is processed as a separate layer.

### Simplification

`--dp` `--rdp`	Use Douglas-Peucker simplification (a.k.a. Ramer-Douglas-Peucker). Simplified lines remain within a specified distance of original lines. Good for thinning dense vertices but tends to form spikes at high simplification.

`--visvalingam`   Use Visvalingam simplification. Polylines are simplified by iteratively removing the point that forms the least-area triangle with two adjacent points.
 
`--modified`	A modified version of Visvalingam simplification. Points located at the vertex of more acute angles are preferentially removed, for a smoother appearance. This is mapshaper's default simplification method.

`-p` `--pct`	Proportion of removable points to retain. Accepts values from 0 (maximum simplification) to 1 (no simplification).

`-i` `--interval`	Simplification resolution in linear units. Uses meters when simplifying lat,lng datasets in 3D space (see `--cartesian` option below), otherwise uses same units as the source data.

`--cartesian`  By default, mapshaper simplifies decimal degree coordinates in 3D space. Using `--cartesian` treats decimal lat,lng coordinates as planar coordinates.

`--keep-shapes`   Prevent polygon features from disappearing at high simplification. For multipart features, mapshaper preserves the part with the largest original bounding box.

`--no-repair`	By default, mapshaper rolls back simplification along pairs of intersecting line segments by re-introducing removed points until either the intersection disappears or there are no more points to add. This option disables intersection repair.

**Examples**

Simplify counties.shp with the default algorithm, retaining 10% of removable vertices, export as TopoJSON.

```bash
mapshaper -p 0.1 -f topojson -o counties_simple.json counties.shp
```

Simplify states.shp with Douglas-Peucker using a 100 meter threshold.

```bash
mapshaper --dp -i 100 states.shp -o states_simple.shp
```

### Snapping and rounding

`--auto-snap`     Snap together points within a small distance threshold. This option is intended to fix minor coordinate misalignments in adjacent polygons. The snapping distance is 0.0025 of the average segment length.

`--snap-interval`    Specify snapping distance in source units.

`--precision`     Round all coordinates to a specified precision on import. Useful for reducing the size of GeoJSON files.

**Example:** Round coordinates of an unprojected source file to the nearest 1/100 degree.

```bash
mapshaper --precision 0.01 countries_wgs84.shp -f geojson
```

### Data field calculations

`--expression` `-e`   Create/update/delete data fields using one or more JavaScript expressions. Data properties are available as local variables. Additional feature-level properties are available as read-only properties of the `$` object. `$.properties` is readable and writable.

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

**Note:** Geometric properties are calculated using planar geometry.

**Examples:** 

Add two fields
`mapshaper --expression "STATE_FIPS=COUNTY_FIPS.substr(0, 2), AREA=$.area" counties.shp`

Delete two fields
`mapshaper --e "delete STATE_NAME, delete GEOID" states.shp`

Rename a field
`mapshaper --e "STATE_NAME=NAME, delete NAME" states.shp`

Print the value of a field to the console
`mapshaper --e "console.log(NAME)" states.shp`

Assign a new data record to each feature
`mapshaper --e "$.properties = {FID: $.id}" states.shp`


### Filtering

`--filter`	Apply a boolean JavaScript expression to each feature, removing features that evaluate to false. Uses the same execution environment as `--expression`.
  
`--postfilter`	A second filter operation performed later in the sequence of operations.

### Joining

`--join`	Join attribute data from a .dbf file or comma, tab or pipe-delimited text file.

`--join-keys`	 Names of two fields to use as join keys, separated by a comma. The key field from the destination table is followed by the key field from the source table.

`--join-fields`	 Optional comma-separated list of fields to copy from the external table. If `--join-fields` is absent, all fields except the key field are copied.

**Note:** Mapshaper tries to identify numerical columns in delimited text files and automatically convert the data from strings to numbers. Adding a `:str` suffix to a field name prevents string-to-number conversion. This is useful for FIPS codes, postal codes and such.

**Example:** Copy data from a csv file to the attribute table of a Shapefile by matching values from the *STATE_FIPS* field of the Shapefile and the *FIPS* field of the csv file. (The ':str' suffix prevents FIPS codes from being converted to numbers.)

```bash
mapshaper --join demographics.txt --join-keys STATE_FIPS,FIPS:str states.shp
```


### Polygon aggregation

`--dissolve`	Dissolve polygons based on the values in a field. Generates multiple dissolved layers if passed a comma-separated list of fields.

`--sum-fields`	Fields to sum when dissolving  (comma-sep. list)
          
`--copy-fields`	Fields to copy when dissolving (comma-sep. list). Copies values from the first feature in each group of dissolved features.

### Splitting

`--split`	Splits features into multiple layers based on the values in a data field. Split-apart layers are exported as separate files (Shapefile, GeoJSON) or as separate named objects in a single file (TopoJSON), unless the `--merge-layers` option is also provided.
      
`--split-on-grid` Split features into separate layers using a grid of cols,rows cells. Useful for dividing a large dataset into smaller files that can be loaded dynamically into an interactive map. Also exports an index file containing the name and bounding box of each cell. Empty cells are removed from the output.

`--subdivide`	Recursively divide a layer using a boolean JS expression. The expression is first evaluated against all features in the layer. If true, the features are spatially partitioned either vertically or horizontally, according to whether the aggregate bounding box is relatively tall or wide. See example below.

Subdivide expressions can call several functions that operate on a group of features. The `sum()` function takes a feature-level expression as an argument and returns the summed result after applying the expression to each feature in the group. Similar functions include `min()` `max()` `average()` and `median()`.

**Example:**  Aggregate census tracts into groups of less than 1,000,000 population and less than 100 sq km in area.

```bash
mapshaper --subdivide "sum('POPULATION') >= 1000000 && sum('$.area') > 1e8" \
--dissolve --sum-fields POPULATION --merge-layers -o tract_groups.shp census_tracts.shp
```

### Merging

`--merge-files`		Merge features from multiple input files into a single layer.

`--combine-files`	Import multiple files to separate layers with shared topology. Useful for generating a single TopoJSON file containing multiple geometry objects.

`--merge-layers`	Merge multiple layers into a single layer after other operations are performed (see [order of operations](Command-Reference#order-of-operations))

### Boundary classification

`--lines`	Convert polygons to topological boundaries. With no argument, external (unshared) boundaries are attributed as TYPE 0 and internal (shared) boundaries are TYPE 1. Giving a field name adds an intermediate level of hierarchy at TYPE 1, with the lowest-level internal boundaries set to TYPE 2. Giving a comma-sep. list of fields adds additional levels of hierarchy.

`--innerlines`	Create a polyline layer consisting of shared boundaries with no attribute data.

**Examples** 

Generate a collection of boundary lines classified as TYPE 0, 1 and 2 for national, state and county boundaries.

```bash
mapshaper counties.shp --lines STATE_FIPS -o boundaries.shp
```

Extract the border between two states.

```bash
mapshaper --filter "STATE=='OR' || STATE=='WA'" --innerlines states.shp
```


### Order of operations

Operations are performed in the following sequence:

1. File merge/combine
2. Coordinate rounding and snapping
3. Topology identification
4. Table join
5. Simplification
6. Filter
7. Expression calculation
8. Split
9. Subdivide
10. Dissolve
11. Post-filter
12. Boundary classification
13. Merge layers
14. Split-on-grid

You can take advantage of the order of operations to perform several tasks at once.

**Example**

Generate a tract-level Shapefile of populated areas by aggregating Census blocks with non-zero population.

```bash
mapshaper --expression "TRACT=BLOCKID10.substr(0,11)" --filter "POP10 > 0" \
--dissolve TRACT --sum-fields POP10 tabblock2010_36_pophu.shp
```
