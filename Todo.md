# High priority
- [x] Permanent links
- [x] Mobile: search bar blocks the building name in side panel.
- [ ] Add map labels.  `get_lang(data, 'label')` should be displayed on the map.  This is generally one word, usually name + `\n` + R-number.
- [ ] UI stuff
  - [ ] Don't hide map when a building is selected.  Can we re-allow scrolling here?
  - [ ] When a building is highlighted, remove all other building outlines (the darker border is not enough)
  - [ ] Create highlight/unhighlight functions, to abstract the labeling.  Three modes: unhighlight(if needed), highlight=selected, highlight=shown (default)
- [ ] When first navigating to the page (or nothing selected), have a sidebar with some standard info.


# Medium priority
- [ ] Work out the optimal UI
 - [ ] Scrolling when side panel is open.
 - [x] When selecting a non-building from the search box, it should open side-nav (maybe same for buildings?)
   - [ ] When side panel is open, fitting buildings/groups of buildings to screen doesn't work well.  It fits to whole screen, not only the part not covered by sidebar.
- [ ] Official names of all buildings on OSM (how to get without using Aalto map though?)
- [ ] Update Aalto organizational information
  - [ ] Building for each department/school (currently some taken from department's sites, any free source of this info?)
  - [ ] Other major units which should be labeled?
  - [ ] For departments, somehow label "primary" offices?
- [ ] Resolve the "physical location" vs "organization" issue.  Make sure this is consistent in the data and UI.


# Wishlist, varying priorities
- [ ] Sort items in the search list.  Put buildings first, the units, then services and other.
- [ ] All eating places on map
- [ ] Opening hours of all building, restaurants, libraries
- [ ] Add entrance information to frontend.
- [ ] Static building list.  For lookups without javascript. (jinja2 template)
- [ ] Guidance page that describes the site and how to navigate at Aalto.
- [ ] opening_hours.js: parse opening hours and make some good use of them.  But how?

# Low priority
- [ ] Permanent links to multiple buildings, with overlays of the names?  Something that can be saved and used on other sites, e.g. "this festival uses these buildings".
- [ ] Changing language
- [ ] Don't link js from all over
- [ ] More reliable way of linking OSM objects than OSM IDs.  Handle missing IDs more gracefully.
- [ ] Student village features
- [ ] Indoor mapping