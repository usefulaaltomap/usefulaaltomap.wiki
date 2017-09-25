# How to contribute to usefulaaltomap

# Summary
* Mainly contribute to OpenStreetMap where possible: names, opening hours, walking paths, etc.
* Add Aalto organizational units to our data, also Aalto building number, building notes, etc
* Make to print and fill out: http://usefulaaltomap.fi/files/atlas-1.pdf

# Contribute to OpenStreetMap

OpenStreetMap is an international community project to map the world.
Our primary data comes from there, and we encourage everyone to
contribute to it there.  However, OSM is already very detailed in the
Helsinki region, so it can be hard to find something to contribute to.  Most data which is not somehow Alto-specific should go into OSM, not our map.

Data about actual real-world objects (something that physically exists
in a fixed location and is verifiable) should go into OSM.  Logical organizations, for
example departments, should be in our data (though there are some OSM tags for this...).  Things like rooms are a
good question: there are some indoor mapping initiatives, but they
don't seem to be very developed yet.  We will just see what happens.

Please contribute to OSM responsibly.  Never copy from any other maps or material: only use what you find on the ground or know from local knowledge.

The following are the most important OSM tags for us:
```
name
name:fi
name:en                   # don't use int_name anymore
name:sv
addr:housenumber
addr:street
level:                    # floor of POIs  Note: 0=ground level, 1=one up
opening_hours             # Ex: Mo-Fr 08:30-20:00
                          # Ex: Mo-Th 11:00-15:00; Fr 11:00-14:00
                          # Ex: Mo-Th 11:00-15:00; Fr 11:00-14:00; Jul Mo-Fr 11:00-14:00
loc_name: 
building:levels:          # Height of building.  Fully underground and roof don't count.
building=university       # indicating this is a University building  (remove amenity=university)
entrance=yes              # with entrances, addr:housenumber=1A, addr:street=Otakaari.  At least primary ones.
entrance=main
```
Possibly useful tags:
```
alt_name: name1;name2     # can be used for local names, but ones below are preferable
old_name:
official_name:            # If what is written on maps is different from official.
short_name:
layer:                    # Layer for bridge, etc. crossings.
#(not usually needed: addr:postcode, addr:city, addr:country) 
```

Instructions for tagging anything else (non-buildings) can be found in the OSM wiki.  Let's try to have all walking paths, bike racks, primary entrances, possibly main internal corridors.  Where it is relevant, opening hours are nice to have.  All of the key student village places (which have an actual location and are verifiable in local material, and there's a good reason to have them marked separately).  There is no minimum notability in OSM, so anything that actually exists and is verifiable can be mapped (but let's try to keep it useful and consistent).

* http://wiki.openstreetmap.org/wiki/WikiProject_Finland
* The main OSM site has an online editor that guides you through the process: https://www.openstreetmap.org/


## Custom OSM tags
We want to use standard openstreetmap tags as much as possible, but we have some we are focusing on.

Note: the git repo has some JOSM presets for these.

### Rooms
We tag important rooms like classrooms.  We are focusing on the public ones, but anything is fair game.
```
room=class         # I have just used room=class so far.
name=              # Whatever name is: "U9", "T4", "Name", "U9 Nokia"
ref=               # Room number.  I try to get this for all rooms too, it's more useful
level=1            # floor number minus one
access=university  # Usually put this for all rooms.  Would be access=private for things in a non-public space.
```

### Printers
I try to map the public secureprint printers so far: public meaning ones which general students could use without walking into a place which is primarily for a limited group of people.  Other printers could still be added with access=private.
```
amenity=printer       # Basic OSM tag
printer=secureprint   # We only capture printers with this
name=                 # Always (or usually) nothing
ref=                  # Room number, or closest room
level=                # Floor minus 1
access=university     # if it wouldn't be strange for a student to use it
access=private        # if it is in a organizational unit's own space and location shouldn't be in the default lists
description=          # Details on printer, like how to find it 
```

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
