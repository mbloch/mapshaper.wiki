### Introduction

Mapshaper's web interface is useful for simplifying polygon and polyline datasets interactively. It can display point features but not edit them. Eventually, the web interface will include more of the features of the [command line tool](https://github.com/mbloch/mapshaper/wiki/Command-Reference).

### Using the web interface

The latest version of the web interface is online at [www.mapshaper.org](http://www.mapshaper.org).

The mapshaper distribution includes the script `mapshaper-gui`, which starts a Node web server on localhost and loads mapshaper in a browser at the address `http://localhost:5555`. The `--port` option runs mapshaper on a different port.

All processing is done in the browser. Your data stays private, even when using the public website.

### Browser support

Mapshaper works in recent versions of Chrome, Firefox, Internet Explorer and Opera. If you encounter out-of-memory errors while editing a large file, try Firefox, which has been used successfully with Shapefiles larger than 1GB.

Exporting is not supported in Safari.

### Importing Shapefile attribute data

To import Shapefile attributes, drag the .dbf file onto the browser window. If you choose GeoJSON or TopoJSON output, the attribute data will be exported in the properties member of each feature. Currently, the web interface only supports importing ascii text. You can use the command line interface to import .dbf files with many different text encodings.
