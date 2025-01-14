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

You will see something like this:

![Screenshot from 2024-10-01 17-32-34](https://github.com/user-attachments/assets/aaeb7cbd-8c0a-4bdf-b98f-ed4bd1aab183)


This one can take up to 2.5 hours to finish

## 5. Flagging assets

This corresponds to the script `scripts/flagging_assets.py` that it will create
some flags for the observations that are going to be use for filtering.

## 6. Create the sampler assets

This is the filtering step and dates formatting to create the assets
that will be run with the LEAFtoolbox sampler.

## 7. Run the sampler

For each asset and for each satellite product, we will have to run this
script. It can take days to run the LEAFT-toolbox sampler over the
1000 observations we have on each of the assets. 

Sometimes, after long hours the API or process can stop. The script is
created in such way that it will re-take the process where it was left.
You will see something like this:

![image](https://github.com/user-attachments/assets/98178194-313e-4b38-8e38-32483e4e8c84)



