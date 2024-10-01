## 0. Clone the repository

## 1. Setup the envinronment

You will need pipenv for this one.

```
pipenv shell
```
## 3. Download the initial data

First script to run will be `download_data.py` as [described in the readme](https://github.com/ronnyhdez/reclaimed_sites_ab#0-download-data)

## 4. Export Assets to Google Earth Engine (GEE)

For this step, we are going to use the data downloaded, filter
according to the description in the README and export each of
the assets. 

```
python3 scripts/export_layers.py
```

This one can take up to 2.5 hours to finish

## 5. Flagging assets



