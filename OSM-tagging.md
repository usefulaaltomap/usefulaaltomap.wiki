This page describes the tags we support in OpenStreetMap (both what we process, and what we try to add).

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

# Standard OSM tags
Of course use standard OSM tags as much as possible, and as completely as possible

Instructions for tagging anything else (non-buildings) can be found in the OSM wiki.  Let's try to have all walking paths, bike racks, primary entrances, possibly main internal corridors.  Where it is relevant, opening hours are nice to have.  All of the key student village places (which have an actual location and are verifiable in local material, and there's a good reason to have them marked separately).  There is no minimum notability in OSM, so anything that actually exists and is verifiable can be mapped (but let's try to keep it useful and consistent).

* http://wiki.openstreetmap.org/wiki/WikiProject_Finland
* The main OSM site has an online editor that guides you through the process: https://www.openstreetmap.org/



## Buildings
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


# Custom OSM tags
We want to use standard openstreetmap tags as much as possible, but we have some we are focusing on (below)

Note: the git repo has some JOSM presets for these.

## General
### `usefuaaltomap:show`

Overrides the UsefulAaltoMap logic to cause the the object to appear/not appear on the map.  Example use case: a non-public service entrance which would normally not appear on UsefulAaltoMap, but someone has requested appear.
```
usefulaaltomap:show
                   =yes    # always show
                   =no     # never show
                   (unset) # Use default logic
```

### `usefulaaltomap:id`

For some objects (e.g. rooms), IDs (for URLs) are automatically created from building + name/ref/other data.  Sometimes, however, an object should have a more simpler permanent ID.  For example, lecture room T1 should be "T1", not "T-T1" or "T-C202".  This can be used to override the standard logic when it is not flexible enough (or when the proper ID is not derivable from other data.  We don't use the tag `ref` because we aren't guaranteed to match with refs (also, we use refs for room numbers, which are the more unique identifiers)
```
usefulaaltomap:id
                 =<id>
                 (unset)   # Use default logic
```

### `usefulaaltomap:uid`
(Under consideration) This will be a "Human unique ID", which is what people might be expected to use in daily conversation/announcements about this object.  This may overlap .  Over time, we may develop logic to allow this to be combined with `usefulaaltomap:id`, and/or.
```
usefulaaltomap:uid
                 =<name>    # Use this for the "Unique ID:" display
                 (unset)    # currently undefined...
```

## Rooms
We tag important rooms like classrooms.  We are focusing on the public ones (where general students can walk without it being weird), but anything is fair game.  Private (where a arbitrary person walking would be unusual) should only be mapped with consent of the inhabitants.  http://wiki.openstreetmap.org/wiki/Key:room
```
room=class         # I have just used room=class so far.
name=              # Whatever name is: "U9", "T4", "Name", "U9 Nokia"
ref=               # Room number.  I try to get this for all rooms too, it's more useful
level=0            # floor number minus one.  Explicit zero if floor 1, unlike OSM standards.
access=university  # Usually put this for all rooms.  Would be access=private for things in a non-public space.
```

## Printers
I try to map the public secureprint printers so far: public meaning ones which general students could use without walking into a place which is primarily for a limited group of people.  Other printers could still be added with access=private (same criteria as above).  http://wiki.openstreetmap.org/wiki/Tag:amenity%3Dprinter
```
amenity=printer       # Basic OSM tag
printer=secureprint   # We only capture printers with this
name=                 # Always (or usually) nothing
ref=                  # Room number, or closest room
level=0               # Floor minus 1.  Explicit zero if floor 1, unlike OSM.
access=university     # if it wouldn't be strange for a student to use it
access=private        # if it is in a organizational unit's own space and location shouldn't be in the default lists
description=          # Details on printer, like how to find it 
```
