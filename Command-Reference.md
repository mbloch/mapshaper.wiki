This documentation applies to version 0.3.0 of mapshaper's web interface.

### Introduction

Mapshaper's web interface is useful for simplifying polygon and polyline datasets interactively. It also supports [command line editing](https://github.com/mbloch/mapshaper/wiki/Command-Reference) via a built-in console. 

### Using the web interface

The latest version of the web interface is online at [www.mapshaper.org](http://www.mapshaper.org).

The mapshaper distribution includes the script `mapshaper-gui`, which starts a Node web server on localhost and loads mapshaper in a browser at the address `http://localhost:5555`. Use the `--port` option to run mapshaper on a different port.

All processing is done on the client side. Your data stays private, even when using the public website.

### Importing Shapefile attribute data

To import Shapefile attributes, drag the .dbf file onto the browser window.

If an error message appears warning about an unkown text encoding, you will have to re-import your file, after specifying the correct text encoding in mapshaper's import options dialog. For example, for a file in the Big-5 encoding, you would enter `encoding=big5`.

### Browser support

Mapshaper works in recent versions of Chrome, Firefox, Internet Explorer and Opera. If you encounter out-of-memory errors while editing a large file, try Firefox, which has been used successfully with Shapefiles larger than 1GB.

Exporting is not supported in Safari.