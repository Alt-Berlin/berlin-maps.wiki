## Export Vector Data from Mapbox Studio

Mapbox Studio allows to export vector data sources in the MBTiles format:

- Open or create new source project (note: don't use a style project)
- Save project
- Go to Settings and click Export to MBTiles
- Download and save the exported data

The resulting file is an SQLite database that includes the vector data.

## Decode Vector Data in MBTiles Format

MBTiles files can be read with the `sqlite3` tool (preinstalled on Mac OS X).

```
$ sqlite3 test.mbtiles 
SQLite version 3.8.5 2014-08-15 22:37:57
Enter ".help" for usage hints.
sqlite> .tables
geocoder_data  grid_key       grids          keymap         metadata     
grid_data      grid_utfgrid   images         map            tiles        
```

The MBTiles database contains vector data if the format specifier returns `pbf` (i.e. [Protocol Buffers](https://developers.google.com/protocol-buffers/?hl=en)):

```
sqlite> select value from metadata where name = "format";
pbf
```

Use the following steps to export vector data:
- `.dump images`, then choose a tile ID to export (e.g. "f93dd1408623fbc191025a00e057a338")
- Use this tile ID to extract the zipped PBF data into a file 
```
sqlite3 de.mbtiles "select quote(images.tile_data) from images where images.tile_id = 'f93dd1408623fbc191025a00e057a338';" | cut -d "'" -f2 | xxd -r -p > tile_data.zip
```