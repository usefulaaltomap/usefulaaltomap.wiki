This page contains notes about code development.

# Basics

There is one `compile.py` script which transforms the YAML+OSM data into a data.json.  From then on, it's just a static site.

* `make refresh` - forces a re-download from OSM.  This is only needed when you change the OSM data you use.
* `make` - regenerate `data.json`.  This is the normal way to test things
* `make deploy HOST=$hostname` - shortcut to rsync the relevant files to the server.

# Environment and basic generation
Setup the Python environment:
```
virtualenv -p python3 env
source env/bin/activate
pip install -r requirements.txt
```
Do the generation of the data:
```
make refresh     # only if new OSM data is needed, otherwise use a local cache
make             # generate the data (data.json)
python -m http.server   # start Python's built in web server to view
# Open your browser and go to http://127.0.0.1:8000/
```

Other notes:
* When using Git Bash on Windows, you may need to set: export PYTHONIOENCODING="utf_8"
* 
