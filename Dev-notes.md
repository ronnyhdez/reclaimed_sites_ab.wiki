# Webpage

There is a specific branch for this: gh-pages
There is no `docs/` directory output for rendered sites. 
Everything is rendered to gh-pages branch.
Must be done with command `quarto publish gh-pages --no-browser` (Always with no browser flag)

# GEE authentication

Documentation is [here](https://developers.google.com/earth-engine/guides/auth)
Once the token is obtained and approved, quarto renders output without any problem.
The leaftoolbox modules must be imported **after** importing ee module and the authentication steps

# Libraries

The environment is setup with `pipenv`
Run always `pipenv shell` before working on repo.

# Convert qmd to jupyter

```
quarto convert basics-jupyter.ipynb # converts to qmd
quarto convert basics-jupyter.qmd   # converts to ipynb
```

# Add data files with git LFS

Data files are in the `data/` folder. All of them are `.pkl` files.

1. * If git LFS not installed: `git lfs install`
1. * To track files: `git lfs track "*.psd"`
1. * Stage changes: `git add .gitattributes` and `git add data/`
1. * Commit changes: `git commit -m ...` 
1. * Push changes: `git push`

The push is going to take a bit of time, given the size of the files.

# Checking assets

Sometimes the project assets can grow too much, so it's necessary to
check the existing assets. This can be done in python with:

```
import ee

# Initialize the Earth Engine API
ee.Initialize()

def list_gee_assets(asset_path='users/ronnyale'):
    """Lists all assets under a specified GEE asset path."""
    assets = ee.data.listAssets({'parent': asset_path}).get('assets', [])
    for asset in assets:
        print(f"ID: {asset['id']} | Type: {asset['type']}")

# Replace 'users/ronnyale' with your GEE username or specific asset folder
list_gee_assets('projects/ee-ronnyale/assets')
```

## Deleting assets

If there are some assets that need to be deleted
given that there are too many batches, it can
be done with:

```
deleted_assets = []
for i in range(0, 700, 20):
    asset_path = f'projects/ee-ronnyale/assets/_temp_batch_S2_{i}'
    print(f'Deleting asset: {asset_path}')
    try:
        ee.data.deleteAsset(asset_path)
        deleted_assets.append(asset_path)
    except Exception as e:
        print(f'Failed to delete {e}')

print(deleted_assets)

for i in range(1, 20):
    asset_path = f'projects/ee-ronnyale/assets/reservoirs_batch_{i}'
    print(f'We are deleting the asset: {asset_path}')
    try:
        ee.data.deleteAsset(asset_path)
    except Exception as e:
        print(f'Failed to delete {e}')
```