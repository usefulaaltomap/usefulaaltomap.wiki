# How to contribute to usefulaaltomap

# Summary
* Mainly contribute to OpenStreetMap where possible: names, opening hours, walking paths, etc.
* Add Aalto organizational units to our data, also Aalto building number, building notes, etc
* Make to print and fill out: http://usefulaaltomap.fi/files/atlas-1.pdf

# Contribute to OpenStreetMap

See [[OSM Tagging]]

# Contribute to our data

Our data is stored in .yml (YAML) files.  For the most part, open up and follow the examples.  Note that indents matter.  The .yml file includes all objects that should be on the map.  Many objects are just an `osm: $osm_id` link, which says take the data/outline from OSM.  When information is listed in our data, it takes precedence over the openstreetmap data.

The key data tags are below.  Everything is optional and comes from OSM if not here.  Try to add to OSM primarily.
```
  - id: cs                             # Some unique identifier, a string.  Either id or name *must* be specified.
    name:                              # Most common name.  Defaults to fi,en,sv in that order.
    name_fi:                           # Names in different languages.  All optional
    name_en:
    name_sv:
    aliases: ['T', 'Subway Building']  # Other things this is called
    osm: 91227662                      # The OpenStreetMap object ID.
    osm_meta: rel=NNNN                 # OSM element that has the names and other metadata
                                       # Note: if the OSM element is not a "way", you must include the element type: node=12365 or rel=12365.
    latlon: [NN.NNNN, NN.NNNN]         # Latitude and longitude (default: take from OSM), usually left off for buildings.
    outline: [[A,B], [C,D], ...]       # Outline of building (default: from OSM), usually left ouff
    children:                          # Things that are inside this location.  Each inner object has same format as this.
      - name: Paniikki
        type: room
```

To find an OSM id, go to openstreetmap.org.  On the left side, you can find a "layers" selection, add "map data".  Select the object you and you can find the OSM id in the data that comes up (at the very top in the title).

* https://github.com/usefulaaltomapfi/usefulaaltomap/blob/master/otaniemi.yml
