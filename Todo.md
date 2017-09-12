# High priority
- [x] Permanent links
- [x] Mobile: search bar blocks the building name in side panel.
- [ ] Add map labels.  `get_lang(data, 'label')` should be displayed on the map.  This is generally one word, usually name + `\n` + R-number.
- [ ] UI stuff
  - [ ] When a building is highlighted, remove all other building outlines (the darker border is not enough).  Probably add a "clear" function that is called before each new highlight operation.
- [ ] About page: when about is clicked, sidebar opens with some basic information.  (+ link to wiki)  Or, when first navigating to the page (or nothing selected), have a sidebar with some standard info?


# Medium priority

- [ ] Work out the optimal UI
 - [X] Scrolling when side panel is open. (concelled)
 - [x] When selecting a non-building from the search box, it should open side-nav (maybe same for buildings?)
   - [ ] When side panel is open, fitting buildings/groups of buildings to screen doesn't work well.  It fits to whole screen, not only the part not covered by sidebar.
- [X] Official names of all buildings on OSM (how to get without using Aalto map though?) (good enough)
- [ ] Add entrance information to frontend.  Entrance information exists in JSON already and could be somehow presented.  Not sure how.  Also not sure
- [ ] Ability to drop a marker and send a link with that.  Use case: want to tell someone "The room is exactly at this marker's location within päälafka".  Use geohash?

# Wishlist, varying priorities
- [X] Sort items in the search list.  Put buildings first, the units, then services and other.
- [X] All eating places on map
- [X] Opening hours of all building, restaurants, libraries (good enough - always in progress)
- [ ] Static building list.  For lookups without javascript. (jinja2 template)
- [ ] opening_hours.js: parse opening hours and make some good use of them.  But how?


# Low priority
- [ ] Permanent URL that includes multiple buildings?  Use case: a festival is happening, they want to make a custom group that they can link.
- [ ] Changing language
- [ ] Don't link js from all over
- [ ] More reliable way of linking OSM objects than OSM IDs.  Handle missing IDs more gracefully.
- [ ] Student village features
- [ ] Indoor mapping