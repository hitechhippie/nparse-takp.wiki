## Original Wiki
This is a fork of nParse for TAKP.  See here for the main nParse wiki:  https://github.com/nomns/nparse/wiki

## The TAKP EverQuest Client
Logs for the TAKP client are written directly into the main TAKP EQ folder (no "Logs" or "logs" subdirectory).  Select your main EQ folder in nParse to find the logs.

## TAKP Unique Features
In addition to the features described at the original wiki, this fork adds the following changes:
  1. A 'Select EQ Character Log' option to the nparse system tray menu to select which character log to follow/parse
  2. Mappings to the TAKP "spells_en.txt" spells file instead of the P99/Titanium "spells_us.txt" file
  3. TAKP/PoP-era accuracy of spell timings and null value handling in the spells parser
  3. Tons of map_keys updates to align with TAKP client strings and log triggers

## Running
If not using a pre-packaged Windows binary, the code can be ran directly with python.  In addition to a functional python installation, nparse-takp requires the 'Requests' and 'PyQT5' Python packages.  Python packages can be installed with pip:

```
pip install requests
pip install pyqt5
```

The release can then be ran with python:
```
cd (nparse-takp directory)
python nparse.py
```